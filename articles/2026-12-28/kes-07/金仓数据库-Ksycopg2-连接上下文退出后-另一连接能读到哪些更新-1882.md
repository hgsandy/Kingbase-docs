# 金仓数据库 Ksycopg2 连接上下文退出后，另一连接能读到哪些更新

金仓数据库（KingbaseES）的 Ksycopg2 连接上下文正常退出会提交，异常退出会回滚。本例另一连接在提交后读到 20，异常退出后仍读到 20。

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

本例通过双连接隔离观察事务边界，核心在于区分游标生命周期与连接上下文状态。需隔离游标关闭标记与连接提交动作，避免将内部游标失效误判为事务终止。以独立读取连接的观测值为基准，可验证写连接上下文退出时的隐式提交或回滚机制，确保推理基于可见的数据一致性而非内部状态。

前提假设连接池未复用且自动提交配置固定，影响对隔离级别的推断。需排除网络抖动或驱动版本差异带来的干扰，聚焦于上下文管理器进入与退出的逻辑分支。通过对比正常退出与异常抛出的后续读取结果，可检验事务提交对并发读取可见性的即时影响，确立因果链条。

本例中，正常退出后读取值变更，证明事务已提交并刷新缓存。异常退出后读取值未变，表明回滚生效且未污染其他会话。这种区分度源于上下文管理器对异常堆栈的捕获与处理策略，通过显式关闭标记确认资源释放时机，验证了驱动在异常路径下的状态清理行为符合预期规范。

分析表明，驱动包在上下文退出时依据异常存在与否决定提交或回滚。需验证不同异常类型是否触发相同的清理逻辑，确保资源释放无遗漏。通过多次迭代更新与插入操作，检验主键冲突对事务状态的影响，确认驱动在复杂业务场景下仍能维持连接状态的确定性，为工程实践提供可复现的判断依据。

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
s.execute('create table orders(id int primary key, amount int)')
s.execute('insert into orders values(1,10)')
a.commit()
sql='select amount from orders where id=1'
with a:
    with a.cursor() as w:
        w.execute('update orders set amount=%s where id=%s',(20,1))
        print('inside',w.rowcount,value(s,sql),value(r,sql))
    print('cursor',w.closed,value(r,sql))
print('commit',bool(a.closed),value(r,sql))
try:
    with a:
        s.execute('update orders set amount=90 where id=1')
        print('pending',value(s,sql),value(r,sql))
        raise ValueError('simulate cancellation')
except ValueError:
    print('cancel',value(r,sql))
try:
    with a:
        s.execute('update orders set amount=40 where id=1')
        s.execute('insert into orders values(1,100)')
except ksycopg2.Error as e:
    print(type(e).__name__,value(r,sql))
with a:
    s.execute('update orders set amount=30 where id=99')
    print('missing',s.rowcount)
    s.execute('update orders set amount=30 where id=1')
    print('retry',s.rowcount)
print('final',value(r,sql))
a.close()
b.close()
print('closed',bool(a.closed),bool(b.closed))
```

## 示例的核验基准

本次双连接实验先提交一笔金额为 10 的订单，写连接使用事务上下文，另一个开启自动提交的连接只负责读取同一编号。

写连接在上下文内把金额改为 20，更新计数为 1，同一连接上的另一个游标读到 20，独立读连接此时仍读到 10。

退出内部游标上下文时，该游标的 closed 标记为真，此时尚未离开外层连接上下文，独立读连接再次查询仍得到 10。

正常离开外层上下文后，写连接的关闭标记为假，读连接第一次看到提交后的金额 20。

下一轮在同一写连接把金额改到 90，写方读到 90，独立读连接仍得到 20，随后由 Python 主动抛出 ValueError。

这次异常从连接上下文传到外层后才被捕获，独立读连接重新查询金额为 20，未读到本轮试写的 90。

另开一轮事务先把金额更新为 40，再插入相同主键，捕获的驱动异常类型为 UniqueViolation，读连接复查原订单金额仍为 20。

异常处理后复用写连接，把编号 99 和编号 1 分别作为更新条件，目标金额同为 30，两次读到的 rowcount 依次为 0 和 1。

最后一轮正常退出后，独立读连接读到金额 30，显式关闭两条连接后再读取各自的关闭标记，两者均为真。

## 结果解读

本例通过双连接观测事务隔离效果，写连接在正常退出上下文时提交变更，读连接随即捕获最新值。若异常退出，事务回滚，读连接仍见旧值。此现象验证了自动提交与回滚机制对可见性的影响，需区分上下文退出类型以判断数据一致性状态。

游标关闭标记在内部上下文结束时置真，但外层连接未退出，读连接仍见旧值。这表明游标生命周期独立于连接，关闭游标不触发事务提交。误判游标关闭即代表事务结束，可能导致对数据可见性的错误预期，需明确两者边界。

异常抛出后，读连接未捕获本轮试写值，证明异常回滚生效。若假设异常不触发回滚，则读连接应见新值，但观测结果否定了该假设。通过对比异常前后的读数差异，可检验异常处理逻辑是否正确执行了资源清理与状态重置。

最终显式关闭连接后，标记均为真，确认资源释放彻底。若假设关闭操作无效，则标记应为假，但观测结果相反。此步骤验证了连接池或驱动在显式关闭时的行为，确保无残留连接影响后续实验，需严格遵循关闭规范以维持环境纯净。

## 边界与排错

假设异常导致数据未持久化，复查时应先核对独立连接在异常抛出后的读取结果。若该结果与异常前的稳定值一致，则排除事务已提交的可能。停止判断的条件是确认异常堆栈确实触发了回滚逻辑，且未观察到中间状态的脏读现象。

假设游标关闭不影响连接状态，复查时应先检查连接上下文退出后的关闭标记。若标记为假，则排除连接已自动断开的解释。停止判断的条件是显式关闭操作后标记变为真，且独立连接能读到最新提交的数据，证明资源释放与数据可见性解耦。

假设并发读取存在隔离级别差异，复查时应先比对不同事务内的查询结果。若结果始终滞后于写连接的最新提交，则排除快照不一致的解释。停止判断的条件是多次读取结果稳定，且与显式提交后的值吻合，证明当前隔离级别下读已提交生效。

假设驱动行为符合规范，复查时应先验证异常捕获后的连接复用情况。若复用后能正常执行新事务，则排除连接池损坏的解释。停止判断的条件是最终读取值反映最后一次成功提交，且关闭标记正确，证明异常处理未破坏连接生命周期管理。

## 官方参考资料

[KingbaseES V9R2C16 Ksycopg2 编程接口](https://docs.kingbase.com.cn/cn/KES-V9R2C16/application/client_interface/PYTHON/Ksycopg2/)

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
