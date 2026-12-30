# 金仓数据库 EXPLAIN 中，Hash Join 输出行数为何不同于分组数

在金仓数据库（KingbaseES）的 EXPLAIN 基线计划中，Hash Join 输出 20000 行，聚合后只有 10 组。要判断连接是否放大了明细，应在聚合前比较连接行数和去重后的明细编号数。

## KingbaseES V9R2C16 · Oracle 兼容模式

普通 EXPLAIN 生成计划，不实际执行所分析的语句。

EXPLAIN ANALYZE 会执行所分析的语句并给出运行时数据。

EXPLAIN 的 costs 选项控制是否显示计划的成本估算。

## 机制与前提

本例通过对比哈希连接输出与聚合分组结果，揭示执行计划中不同节点的统计口径差异。需假设连接操作仅负责行级匹配，不改变底层数据的唯一性约束。通过隔离去重逻辑与连接逻辑，可检验分组行数是否受重复键值干扰。若连接输出显著大于去重计数，则表明存在多对一映射，需进一步验证聚合节点前的数据膨胀程度。

前提条件中归属表的重复记录直接影响连接后的行数规模。推理过程应基于连接输出行数与去重明细数的差值，判断是否存在数据放大现象。需控制统计信息收集时机，确保计划估算反映最新数据分布。若差值随重复记录增加而扩大，则说明连接阶段未进行去重，分组阶段的去重操作才是缩小行数的关键。

实验中需隔离归属表主键约束与连接条件的交互影响。假设哈希构建阶段仅依据键值分布，不感知业务逻辑上的唯一性。通过观察不同连接类型下的行数变化，可推断去重操作发生的准确位置。若左连接保留未匹配行，而内连接过滤缺失行，则证明分组聚合发生在连接之后，且仅对匹配成功的行进行统计。

分析方法依赖于对执行计划各节点实际行数的逐层追踪。通过比较哈希连接、排序与聚合节点的输入输出，可定位数据规模变化的转折点。若聚合组数减少而连接行数同步下降，则说明分组依据的键值在连接后发生合并。此过程无需预设故障原因，仅通过观测行数差异与去重计数的相对关系，即可验证连接与聚合的执行顺序及数据流向。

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

本例中哈希连接输出行数反映的是笛卡尔积展开后的物理记录总数，而非业务意义上的唯一实体数量。当右表存在重复键时，连接操作会生成多行副本，导致输出规模膨胀。若将连接行数直接等同于去重后的明细数，会误判数据完整性。需通过聚合节点后的分组数或显式去重计数来校正，避免将物理行膨胀误认为业务数据异常。

排序节点处理的行数与哈希连接输出一致，表明其作用于连接后的中间结果集，而非原始输入。分组节点输出的行数代表去重后的业务维度数量，如地区数。若仅观察排序行数，可能忽略重复键带来的冗余。通过对比排序行数与聚合行数，可识别连接是否引入了重复映射。这种差异揭示了物理执行流与逻辑业务口径之间的脱节，需分别审视。

左连接场景下，总行数包含未匹配的空值行，而右表非空行数仅统计有效关联。内连接去重后的明细数若少于左表总数，说明部分左表记录因右表缺失而丢失。这种漏配现象在去重计数中体现为数值缩减，但在连接行数中可能被多配抵消。需区分连接类型对行数统计的影响，防止将未匹配行误判为有效数据，或忽略数据缺失导致的统计偏差。

排错时应假设连接行数与去重计数不一致源于右表重复或左表缺失。通过逐步删除右表记录并观察聚合行数变化，可验证重复键对连接输出的放大效应。若删除右表某地区记录后，内连接行数下降且聚合组数减少，则证实该地区数据完全缺失。此方法通过控制变量隔离重复与缺失的影响，确保对连接行为和业务数据完整性的判断准确无误。

## 边界与排错

本例中哈希连接输出行数与聚合分组数存在差异，需假设连接阶段引入了重复行导致基数膨胀。复查时应先核对哈希连接节点的实测行数，确认其是否大于去重后的明细标识总数。若连接行数显著高于去重计数，则排除聚合逻辑错误的可能，指向连接操作本身产生了多对一映射。

为排除统计信息滞后导致的估算偏差，需检查执行前是否重新收集了表级统计信息。若统计信息已更新但连接行数仍异常，则排除数据分布误判的解释。此时应聚焦于连接谓词，验证右表主键是否唯一，若右表存在重复键值，则连接必然产生笛卡尔积效应，从而解释行数增加现象。

停止判断的条件是确认连接输出行数等于左表行数乘以右表匹配键的平均重复次数。若实测行数符合该乘积关系，且去重计数未变，则无需进一步排查底层存储结构。反之，若行数与乘积不符，需假设存在隐式类型转换或空值处理异常，继续深入检查执行计划中的过滤节点。

本例显示内连接行数随右表重复记录增加而线性增长，但聚合分组数保持不变。左连接测试中未匹配行数的存在进一步证实右表键值非唯一。工程判断应基于连接输出与去重计数的差值，推断右表存在重复键。此方法可通过构造右表唯一键的反例进行检验，若差值消失则假设成立。

## 官方参考资料

[KingbaseES V9R2C16 阅读执行计划](https://docs.kingbase.com.cn/cn/KES-V9R2C16/perf/sql-optimization/%E6%89%A7%E8%A1%8C%E8%AE%A1%E5%88%92/%E9%98%85%E8%AF%BB%E6%89%A7%E8%A1%8C%E8%AE%A1%E5%88%92)

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
