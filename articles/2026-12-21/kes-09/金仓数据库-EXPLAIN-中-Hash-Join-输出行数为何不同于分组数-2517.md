# 金仓数据库 EXPLAIN 中，Hash Join 输出行数为何不同于分组数

在金仓数据库（KingbaseES）的 EXPLAIN 基线计划中，Hash Join 输出 20000 行，聚合后只有 10 组。要判断连接是否放大了明细，应在聚合前比较连接行数和去重后的明细编号数。

## KingbaseES V9R2C16 · Oracle 兼容模式

普通 EXPLAIN 生成计划，不实际执行所分析的语句。

EXPLAIN ANALYZE 会执行所分析的语句并给出运行时数据。

EXPLAIN 的 costs 选项控制是否显示计划的成本估算。

## 机制与前提

本例通过对比哈希连接与聚合阶段的行数差异，揭示连接输出与分组口径的分离机制。观察发现连接阶段行数随重复记录增加，而聚合后组数保持恒定。这种差异表明哈希连接仅负责行扩展，未执行去重逻辑。需隔离连接键分布对聚合基数的影响，确认去重操作发生在聚合节点而非连接阶段。

前提假设连接键唯一性决定分组基数，但本例中归属表存在重复键导致连接放大。推理显示连接输出行数包含重复匹配，而分组结果仅统计唯一键值。需控制归属表主键重复变量，检验去重逻辑是否独立于连接执行。若连接键重复，连接行数将大于去重后的分组数，证明两者计算口径不同。

需要隔离连接策略对行数的影响，确认哈希构建与探测阶段不改变键的唯一性。实验设计应分别记录连接输入输出及聚合输入，验证去重操作仅在聚合节点生效。若连接输出行数变化而分组数不变，说明去重未前置。需排除统计信息偏差，确保分析基于实际执行计划而非估算值。

通过假设连接放大源于重复键，检验聚合节点是否执行去重。若连接行数增加但分组数不变，证明去重逻辑后置。需隔离连接键重复变量，确认分组基数由唯一键决定。本例显示连接输出包含重复行，而分组结果仅统计唯一组。此方法可验证连接与聚合的边界，指导优化器选择合适执行策略。

## 隔离开发库示例

仅在隔离开发库使用脱敏数据和一次性账号，按示例中的环境变量注入连接参数，实验结束后由环境管理员清理测试对象。

```python
import ksycopg2, os, json
def connect():
    e = os.environ
    return ksycopg2.connect(host=e['KES_HOST'], port=e['KES_PORT'], database=e['KES_DB'],
                           user=e['KES_USER'], password=e['KES_PASSWORD'])
def value(cur, sql):
    cur.execute(sql)
    return cur.fetchone()[0]
c=connect()
s=c.cursor()
for sql in ['create table items(id int,owner int)','create table owners(id int,region int)',
            'insert into owners select i,mod(i,10) from generate_series(1,1000) g(i)',
            'insert into items select i,mod(i,1000)+1 from generate_series(1,20000) g(i)',
            'analyze items','analyze owners']:
    s.execute(sql)
def walk(p):
    if p['Node Type'].endswith(('Join','Aggregate')) or p['Node Type']=='Sort':
        print(p['Node Type'],p.get('Strategy','-'),p['Actual Rows'],p['Actual Loops'])
    for child in p.get('Plans',[]): walk(child)
def read():
    def compact(p):
        if p['Node Type'] in ('Hash Join','Sort','Aggregate'):
            print(p['Node Type'][0],p['Actual Rows'],p['Actual Loops'])
        for child in p.get('Plans',[]): compact(child)
    s.execute('analyze owners')
    sql='select o.region,count(*),count(distinct i.id) from items i join owners o on i.owner=o.id group by o.region order by o.region'
    plan=value(s,'explain (analyze,format json) '+sql)
    compact((json.loads(plan) if isinstance(plan,str) else plan)[0]['Plan'])
    s.execute(sql)
    rows=s.fetchall()
    print(sum(x[1] for x in rows),sum(x[2] for x in rows),*[str(r)+'/'+str(n)+'/'+str(d) for r,n,d in rows if r in (0,1)])
    s.execute('select count(*),count(o.id),count(distinct i.id) from items i left join owners o on i.owner=o.id')
    print(*s.fetchone())
read()
s.execute('insert into owners values(1,1)')
read()
s.execute('delete from owners where id=10')
read()
s.execute('delete from owners where region=0')
read()
c.rollback()
c.close()
```

## 示例的核验基准

第二组实验重新生成两万条明细和一千条归属记录，明细编号各不相同，归属表允许同一编号重复出现。

这次分地区同时计算连接行数和去重后的明细编号数，并在每次改变归属表后重新收集统计信息。

基线内连接的哈希连接和排序各输出 20000 行，聚合后有 10 个地区，各地区去重计数之和为 20000。

单独追加一条编号 1、地区 1 的归属记录后，地区 1 的连接行数由 2000 增到 2020，而该地区的明细编号仍只有 2000 个。

此时 Hash Join 输出 20020 行，排序也处理这 20020 行，分组结果却依然只有 10 行。

保留重复记录再删除编号 10 的归属记录，地区 0 匹配到的明细由 2000 条减少到 1980 条。

在这个同时存在漏配和多配的样本中，地区 1 多出的 20 行与地区 0 缺少的 20 行恰好抵消。

内连接恢复到基线的 20000 行，按地区去重再相加只有 19980 个明细编号，少于原始明细总数。

对同一份数据改做左连接，COUNT(*) 为 20020，右表编号非空的有 20000 行，左表明细编号去重后为 20000 个。

左连接总行数与右表编号非空行数相差 20，这部分行在内连接的分组结果中没有对应的匹配记录。

最后删除地区 0 剩余的全部归属记录，内连接输出降到 18020 行，去重明细数为 18000，聚合结果由 10 组变为 9 组。

最后一轮左连接仍输出 20020 行，其中右表编号非空的有 18020 行，未匹配部分扩大到 2000 行。

上述四轮内连接计划中，哈希连接、排序和聚合节点各执行一次，排序输入规模随连接输出变化，分组数只在最后一轮减少。

## 结果解读

本例通过对比哈希连接与聚合节点的输出行数，揭示连接放大与分组收缩的差异。当归属表出现重复记录时，连接输出增加，但去重计数不变，表明连接阶段仅做笛卡尔积式匹配，未涉及唯一性约束。这种差异提示在评估数据膨胀风险时，需区分物理行数与逻辑实体数，避免将连接产生的冗余行误判为业务数据量的真实增长。

观察去重计数与总行数的偏差，可识别因归属记录缺失导致的匹配遗漏。当删除特定归属记录后，连接行数减少，且去重总数随之下降，说明聚合阶段严格依赖连接输入。若仅关注连接行数而忽略去重结果，可能误以为数据完整性未受损，实则部分明细已失去归属关联，这种误判在统计报表中会导致指标虚高或逻辑断层。

左连接场景下，未匹配行数的扩大进一步验证了连接类型对输出规模的影响。内连接过滤掉无归属的明细，而左连接保留所有左表记录，导致输出行数稳定但匹配率波动。通过比较两种连接的去重结果，可判断数据清洗策略的有效性。若左连接去重数远大于内连接，说明存在大量孤立明细，需检查归属关系的维护机制是否完整。

综合四轮实验，哈希连接负责扩大数据规模，聚合节点负责收敛逻辑实体。两者输出的差异反映了数据从物理匹配到逻辑归并的过程。在工程实践中，应分别监控连接输出与聚合结果，以识别数据关联中的异常放大或收缩。这种分析方法有助于定位数据质量问题，确保业务统计口径与底层执行计划的一致性，从而提升查询优化的准确性。

## 边界与排错

本例中哈希连接输出行数与聚合分组数存在差异，需假设连接阶段产生重复或遗漏导致数据膨胀。复查时先检查哈希连接节点的实测行数，确认是否因右表重复键引发笛卡尔积式放大。若连接行数大于左表基数，则排除单纯过滤导致的收缩，转而验证右表主键唯一性约束是否失效。

针对分组数未随连接行数同步变化的现象，假设聚合操作仅对去重后的键值进行计数而非统计物理行。此时应优先查看聚合节点的实际行数，若其等于连接输出但分组数较少，说明去重逻辑在聚合前已生效。通过对比连接输出与聚合输入的一致性，可排除排序节点引入额外重复行的可能性，确认分组口径基于逻辑键而非物理记录。

当删除右表记录导致内连接行数减少且分组数不变时，假设部分左表记录因失去匹配对象而被过滤。复查需聚焦于连接条件匹配率，若连接输出下降但聚合分组数维持原状，表明未匹配行未进入聚合流。通过检验左表主键在右表中的存在性，可排除聚合函数自身计算错误，确认数据流失发生在连接阶段而非聚合阶段。

若左连接显示未匹配行数显著增加，假设右表缺失导致左表记录无法关联。此时应核对左连接输出与右表非空行数的差值，若差值等于左表总数减去匹配数，则验证了外连接保留未匹配行的特性。通过逐步恢复右表记录并观察连接行数回升，可停止判断，确认故障根源在于右表数据完整性而非查询逻辑缺陷。

## 官方参考资料

[KingbaseES V9R2C16 阅读执行计划](https://docs.kingbase.com.cn/cn/KES-V9R2C16/perf/sql-optimization/%E6%89%A7%E8%A1%8C%E8%AE%A1%E5%88%92/%E9%98%85%E8%AF%BB%E6%89%A7%E8%A1%8C%E8%AE%A1%E5%88%92)

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
