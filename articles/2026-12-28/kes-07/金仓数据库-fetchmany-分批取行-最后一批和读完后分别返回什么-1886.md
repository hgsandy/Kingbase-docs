# 金仓数据库 fetchmany 分批取行，最后一批和读完后分别返回什么

金仓数据库（KingbaseES）本例中，fetchmany 每次最多取两行。三行记录依次返回两行、一行，继续取才返回空列表。末批不足两行仍有数据。

## KingbaseES V9R2C16 · Oracle 兼容模式

Ksycopg2 的一个数据库连接对应一个会话。

连接用作上下文管理器时，正常退出提交事务，异常退出回滚事务。

离开连接上下文并不会自动关闭连接，仍需单独关闭。

通过 connection.cursor() 创建的游标在其生命周期内与该连接绑定。

Ksycopg2 支持的连接扩展参数取决于 libkci 库的能力。

Ksycopg2 默认以列表嵌套元组的形式存放结果集。

Ksycopg2 驱动包需要匹配系统架构。

Ksycopg2 是 Python 编程语言的 KingbaseES 数据库适配器。

Ksycopg2 提供了一个简单的连接池接口，使用 Python 实现。

Ksycopg2 提供了 SimpleConnectionPool 和 ThreadedConnectionPool 两个连接池方法。

Ksycopg2 驱动包所支持的 Python 版本应与包名对应。

默认情况下，Ksycopg2 在执行第一个命令时自动开启事务。

## 机制与前提

本例通过连续调用分批获取方法，观察返回序列的长度变化以推断读取状态。首批返回两行，次批返回一行，末批返回空序列，这种递减模式表明游标已遍历至结果集末尾。需隔离行内空值与批次空列表的差异，前者是数据内容，后者是迭代终止信号。通过检查返回列表是否为空，可判断是否还有剩余行，从而避免无效读取。

前提条件中查询语句的排序与过滤逻辑直接影响游标的内部指针位置。本例中按编号升序排列，确保了数据按特定顺序被提取。若改变排序规则或过滤条件，游标的遍历路径将随之改变，进而影响分批读取的分布特征。分析时需确认查询执行后的游标状态，确保后续读取操作基于正确的数据顺序，防止因顺序错乱导致的逻辑误判。

实验设计中需隔离连接上下文与游标生命周期的变量。本例使用独立连接创建游标，确保游标状态不受其他并发操作干扰。通过显式提交或回滚事务，控制数据可见性，排除未提交数据对读取结果的影响。同时，保持查询参数的一致性，避免参数变更导致游标重置或重新执行，从而准确捕捉分批读取过程中的状态变化，保证分析结论的可靠性。

针对本例的推理需通过反例检验其普适性。假设存在大量数据，分批读取可能涉及多次网络往返，此时空列表的出现时机可能受网络延迟影响。若假设游标在客户端缓存全部结果，则分批读取仅涉及内存操作，状态判断逻辑不同。通过对比不同数据量下的行为，可验证当前判断方法的边界条件。仅当数据量适中且网络稳定时，当前基于空列表的判断才具有工程参考价值。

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
a,b=connect(),connect()
b.autocommit=True
s=a.cursor()
r=b.cursor()
s.execute('create table orders(id int primary key, note varchar(40), amount int)')
s.execute("insert into orders values (1,'alpha',10),(2,null,20),(3,'beta',30)")
a.commit()
s.execute('select id,note from orders where id> %s order by id',(0,))
print('columns',*[x[0] for x in s.description])
print('page',s.fetchmany(2),s.fetchmany(2),s.fetchmany(2))
s.execute('select note from orders where id=%s',(2,))
print('null',s.fetchone(),s.fetchone())
s.execute('select note from orders where id=%s',(99,))
print('missing',s.fetchone())
s.execute('select count(*),count(note),sum(amount) from orders where id=%s',(99,))
print('aggregate',s.fetchone(),s.fetchone())
s.execute('select id from orders order by id')
print('first',s.fetchone())
s.execute('select id from orders where id=%s',(3,))
print('replace',s.fetchall())
a.rollback()
a.close()
b.close()
```

## 示例的核验基准

本次游标取数实验另建三笔订单，编号依次为 1、2、3，备注依次为 alpha、空值和 beta，金额分别为 10、20 和 30。

把下界 0 作为参数传入查询，只取编号大于下界的记录并按编号升序排列，从游标的 description 读到列名依次为 id 和 note。

连续三次调用 fetchmany(2)，首批列表中有两个元组，内容分别是编号 1 配 alpha、编号 2 配 None。

第二批只剩编号 3 和备注 beta，第三次读取才得到空列表，实际批次长度依次为 2、1、0。

改为只查编号 2 的备注时，第一次 fetchone 得到只含 None 的单列元组，第二次读取得到 None。

把同一参数换成不存在的编号 99，仍只查备注列，这次首次调用 fetchone 就得到 None。

仍以编号 99 为条件，不分组地查询总行数、备注非空数和金额合计，首次取到的元组依次包含 0、0、None，再读才得到 None。

另一次按编号升序只查编号，取出首行 1 后，未继续读取原查询的剩余两行，在同一游标上改查编号 3。

第二条查询执行后调用 fetchall，列表中只有编号 3 对应的单列元组，没有读到原查询尚未取出的编号 2。

## 结果解读

本例中通过连续调用分批获取接口，观察返回序列的长度变化可推断读取进度。首批返回两行元组，次批仅含一行，末批返回空列表。这种长度递减现象表明游标已遍历至结果集末尾。需区分空列表与包含空值的元组，前者标志物理结束，后者仅为逻辑字段缺失。

列描述信息揭示了查询结构的静态特征，而执行结果反映动态数据状态。编号与备注的组合在首两批中呈现具体值，第三批因无数据而终止。若将空值误判为结束信号，可能导致业务逻辑提前中断。正确识别空列表才是判断游标耗尽的唯一可靠依据，避免混淆字段空值与记录缺失。

聚合查询在条件不匹配时返回统计零值而非空列表，这与普通查询的终止行为存在本质差异。计数与求和函数在零行输入时仍输出默认值，如零或空。若沿用普通查询的空列表判断逻辑，将导致对聚合结果的误读。需针对聚合场景建立独立的校验规则，防止将统计零值误认为数据未返回。

游标状态在重新执行查询后发生重置，此前未读取的行不再保留。新查询覆盖旧结果集，导致原剩余数据不可见。这种覆盖行为要求开发者在切换查询意图时注意上下文清理。若依赖旧游标的残留状态进行后续处理，将引发数据错乱。必须显式管理游标生命周期，确保每次查询从独立状态开始。

## 边界与排错

假设游标状态异常导致批次长度失真，复查时先核对首批返回的元组数量与预期一致，以排除驱动层数据截断的可能。若后续批次长度递减且末批为空，则说明数据已耗尽而非连接中断。停止判断的条件是确认空列表仅出现在所有有效行被提取之后，且无中间断点。

假设行内空值干扰了批量读取逻辑，复查时先检查含空值的元组结构是否完整，以排除解析器错误。若空值表现为None且未引发异常，则说明列数据正常。停止判断的条件是验证空值行仍计入总行数，且不影响后续非空行的获取顺序与完整性。

假设游标被新查询覆盖导致旧数据丢失，复查时先观察新查询结果是否包含旧查询未取出的行，以排除游标状态未重置。若新结果仅含新查询匹配项，则说明旧游标数据已不可用。停止判断的条件是确认未读取的旧行确实未出现在新查询结果中，且无混合数据残留。

假设聚合查询返回空值代表无数据，复查时先核对计数与求和结果是否均为零或空，以排除统计逻辑错误。若结果一致，则说明条件无匹配行。停止判断的条件是验证空值在聚合函数中符合语义，且不影响对数据存在性的正确推断，确保诊断结论可靠。

## 官方参考资料

[KingbaseES V9R2C16 Ksycopg2 编程接口](https://docs.kingbase.com.cn/cn/KES-V9R2C16/application/client_interface/PYTHON/Ksycopg2/)

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
