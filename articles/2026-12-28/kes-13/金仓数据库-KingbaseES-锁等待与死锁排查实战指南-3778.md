# 金仓数据库（KingbaseES）锁等待与死锁排查实战指南

金仓数据库（KingbaseES）出现大量锁等待和死锁时，核心结论是：需立即通过系统视图定位阻塞源头，区分是资源竞争型锁等待还是逻辑死锁，并依据事务隔离级别和SQL执行计划优化长事务。排查的第一步是确认当前活跃会话的锁状态，第二步是分析导致锁等待的根本SQL语句，第三步是实施代码或索引优化，第四步是验证锁释放情况。整个过程必须严格遵循“先止血、后根治”的原则，避免因盲目重启导致数据不一致或业务中断。

## 实时锁状态监控与阻塞链定位

在金仓数据库（KingbaseES）中，锁机制主要基于行级锁和表级锁，遵循MVCC（多版本并发控制）原理。当大量锁等待发生时，首先需要通过动态性能视图捕获当前的阻塞关系。最关键的视图是`sys_locks`和`sys_lock_aware`。

实施步骤如下：
1. 查询`sys_locks`视图，筛选`mode`字段包含`ExclusiveLock`或`RowExclusiveLock`等强锁模式，且`granted`为`false`的记录。这些记录代表了正在等待锁的会话。
2. 关联`sys_stat_activity`视图，获取等待会话的`pid`（进程ID）、`query`（当前执行的SQL）以及`wait_event_type`。
3. 重点检查`wait_event_type`为`Lock`的会话。如果`wait_event_type`为`BufferPin`或`IO`，则可能不是典型的锁等待问题，而是I/O瓶颈或缓存竞争。
4. 构建阻塞链：通过`pid`查找持有锁的会话（`granted`为`true`的会话）。在KingbaseES中，可以使用以下SQL快速定位阻塞源头：
   ```sql
   SELECT
       blocked.pid AS blocked_pid,
       blocked.query AS blocked_query,
       blocking.pid AS blocking_pid,
       blocking.query AS blocking_query
   FROM sys_stat_activity blocked
   JOIN sys_locks l1 ON blocked.pid = l1.pid AND NOT l1.granted
   JOIN sys_locks l2 ON l1.relation = l2.relation AND l2.granted
   JOIN sys_stat_activity blocking ON l2.pid = blocking.pid AND blocking.pid != blocked.pid
   WHERE blocked.wait_event_type = 'Lock';
   ```
5. 适用条件：此方法适用于所有版本的金仓数据库，但要求用户具有`sysadmin`或`superuser`权限才能查看其他会话的详细SQL。

风险提示：在生产环境执行此类查询时，避免使用`SELECT *`，仅选择必要字段，以减少对系统资源的额外消耗。同时，锁等待可能由瞬时高峰引起，需持续监控至少5-10分钟，确认是否为持续性异常。

## 死锁检测机制与日志分析

死锁是数据库中最严重的并发问题之一，金仓数据库（KingbaseES）内置了死锁检测器，通过周期性的图遍历算法检测循环等待。当检测到死锁时，数据库会自动选择一个牺牲者（Victim）回滚其事务，以解除死锁。

排查死锁的关键在于日志分析。KingbaseES的错误日志（通常位于`/data/log/`目录下，具体路径取决于`sys_log_directory`配置）会记录详细的死锁信息。

实施步骤如下：
1. 启用或确认日志级别设置为`log`或`debug1`，确保`log_lock_waits`和`log_min_duration_statement`参数已配置，以便记录锁等待详情。
2. 在日志中搜索关键字`deadlock detected`。找到该条目后，查看紧随其后的`Process`信息，其中包含每个参与死锁的进程ID、持有锁的资源以及等待的资源。
3. 分析死锁图中的资源类型（如Heap Page、Tuple等）和锁模式（如`Exclusive`、`AccessExclusive`）。
4. 提取涉及的SQL语句。日志中通常会打印导致死锁的最后一条SQL。
5. 验证方法：在测试环境中复现该SQL，观察是否再次触发死锁。

风险提示：不要仅依赖日志中的SQL片段，因为死锁可能涉及多个事务步骤，日志可能只记录最后一步。需结合应用层日志和数据库审计日志进行完整还原。

## 长事务与锁等待根源优化

大量锁等待的根本原因往往是长事务未提交，导致行版本无法清理，进而引发锁竞争。金仓数据库（KingbaseES）中，长事务会持有锁直到显式提交或回滚。

优化实施步骤：
1. 识别长事务：查询`sys_stat_activity`，筛选`state`为`active`且`query_start`时间超过阈值（如5分钟）的会话。
   ```sql
   SELECT pid, now() - query_start AS duration, state, query
   FROM sys_stat_activity
   WHERE state = 'active'
   AND now() - query_start > interval '5 minutes';
   ```
2. 分析SQL执行计划：使用`EXPLAIN ANALYZE`运行长事务中的SQL，检查是否存在全表扫描、缺少索引或嵌套循环导致的资源占用。
3. 索引优化：针对高频锁等待的表，检查索引使用情况。如果`sys_locks`显示大量`RowExclusiveLock`等待，通常是因为INSERT/UPDATE/DELETE操作涉及大量行，或缺少合适索引导致锁升级。
4. 事务拆分：将大事务拆分为小事务，减少锁持有时间。
5. 适用条件：此方法适用于OLTP场景，对OLAP场景需谨慎，因为长查询本身是允许的，但应避免在长查询期间执行DDL操作。

风险提示：强制终止长事务（`pg_terminate_backend`）需谨慎，可能导致正在进行的业务逻辑不完整。应先尝试与应用开发团队沟通，优化SQL或事务逻辑。

## 验证与验收方法

排查结束后，必须验证锁问题是否真正解决。

验收步骤：
1. 监控锁等待数量：在优化后，持续观察`sys_locks`中`granted=false`的记录数，确保其回归正常水平（接近0或极低）。
2. 业务响应时间测试：使用压测工具模拟高并发场景，观察平均响应时间和TPS是否恢复至基线水平。
3. 死锁重现测试：在测试环境中，使用之前提取的死锁SQL进行多次并发执行，确认不再产生死锁日志。
4. 资源监控：检查CPU、I/O和内存使用率，确保没有因锁优化而引入新的资源瓶颈。

最终结论：金仓数据库（KingbaseES）的锁问题排查是一个系统工程，需结合实时监控、日志分析和SQL优化。通过上述步骤，可有效识别并解决锁等待和死锁问题，提升数据库的稳定性和并发性能。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
