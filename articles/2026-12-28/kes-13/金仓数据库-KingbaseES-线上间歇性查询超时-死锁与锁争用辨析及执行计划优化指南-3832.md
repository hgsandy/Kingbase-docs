# 金仓数据库（KingbaseES）线上间歇性查询超时：死锁与锁争用辨析及执行计划优化指南

线上出现间歇性查询超时，核心在于区分是事务层面的死锁等待（Deadlock Wait）还是资源层面的锁争用（Lock Contention）。在电科金仓（原人大金仓）KingbaseES 环境中，死锁通常表现为事务互相持有对方所需锁并立即回滚，而锁争用则表现为事务长时间阻塞等待锁释放，导致连接池耗尽或超时。解决思路需先通过系统视图定位阻塞源头，区分是行级锁冲突还是索引缺失导致的表级锁升级，随后针对性地优化 SQL 执行计划，减少锁持有时间或避免全表扫描。

## 阻塞源定位与死锁/争用辨析

在 KingbaseES 中，判断超时根源的第一步是查询系统目录视图 `sys_locks` 和 `sys_locking_policies`，结合 `pg_stat_activity` 查看当前活跃会话。若发现多个事务处于 `idle in transaction` 状态且持有锁，需进一步检查 `sys_locks` 中的 `locktype` 和 `mode` 字段。

死锁的典型特征是 KingbaseES 的后台进程 `deadlock checker` 检测到循环等待链，并主动终止其中一个事务以打破僵局。此时，错误日志中会出现 `ERROR: deadlock detected`。若未出现此错误但查询持续超时，则极可能是锁争用。锁争用常见于高并发更新同一行数据（热点行）或大范围事务未提交导致锁无法释放。

实施步骤如下：
1. 开启 `log_lock_waits = on` 和 `log_min_duration_statement = 1000`，记录等待超过 1 秒的锁操作。
2. 执行 SQL：`SELECT pid, wait_event_type, wait_event, query FROM pg_stat_activity WHERE state = 'active' AND query NOT LIKE '%pg_stat_activity%';` 识别当前阻塞的会话。
3. 检查 `sys_locks` 视图，统计 `granted = false` 的记录，分析其持有的锁类型。若为 `RowExclusiveLock` 或 `AccessExclusiveLock` 且持有时间过长，确认为锁争用；若出现循环引用，则为死锁风险区。

适用条件：该诊断方法适用于 KingbaseES V8R6 及以上版本，需具备超级用户或具备 `pg_read_all_stats` 权限的账号。风险提示：在生产高峰期频繁查询 `sys_locks` 可能增加系统开销，建议通过监控平台异步采集数据。

## 针对锁争用的 SQL 执行计划优化

锁争用的本质是事务持有锁的时间过长。优化执行计划的核心目标是缩短事务生命周期，减少锁的粒度。若查询因缺少索引导致全表扫描（Seq Scan），KingbaseES 会获取大量行锁或表级锁，极易引发争用。

首先，使用 `EXPLAIN ANALYZE` 分析超时 SQL 的执行计划。若发现 `Seq Scan` 且 `Filter` 条件复杂，说明索引缺失。在 KingbaseES 中，应创建覆盖索引（Covering Index）或复合索引，确保查询走 `Index Scan` 或 `Bitmap Index Scan`。例如，若查询频繁过滤 `status` 和 `create_time`，应建立 `(status, create_time)` 的复合索引，而非单列索引。

其次，检查是否因事务过大导致锁持有时间过长。将大事务拆分为小事务，或在应用层采用分批提交策略。在 KingbaseES 中，可调整 `deadlock_timeout` 参数，但更关键的是优化 SQL 逻辑，避免在事务中执行非必要的 I/O 操作或复杂计算。

实施步骤：
1. 捕获慢查询日志中的 SQL 模板。
2. 在测试环境执行 `EXPLAIN ANALYZE`，对比有无索引时的 `Execution Time` 和 `Lock Time`（若开启相关统计）。
3. 创建合适索引，并更新统计信息 `ANALYZE table_name;` 确保优化器选择正确路径。
4. 验证执行计划是否稳定使用索引，且锁等待时间显著下降。

适用条件：适用于 DML 操作频繁且存在热点数据的场景。风险提示：索引创建会增加写入开销，需权衡读写比例。若表数据量极大，建议采用分区表（Partitioning）技术，将历史数据隔离，减少锁竞争范围。

## 死锁预防与隔离机制优化

若确认为死锁等待，优化重点在于避免循环等待和减少事务并发度。KingbaseES 默认启用死锁检测，但检测频率有限。预防优于修复，需从应用逻辑和数据库配置两方面入手。

应用层应避免多表更新顺序不一致。例如，事务 A 先更新表 1 再更新表 2，事务 B 先更新表 2 再更新表 1，必然导致死锁。统一更新顺序是消除死锁的最有效手段。在 KingbaseES 中，可尝试调整 `deadlock_timeout` 参数，适当延长检测间隔，减少 CPU 开销，但这不能解决根本问题。

此外，使用 `SELECT ... FOR UPDATE` 时，务必确保在最小必要范围内锁定行。若业务允许，可使用 `SKIP LOCKED` 特性（KingbaseES V8R6+ 支持），让事务跳过已被锁定的行，转而处理其他数据，从而避免阻塞和死锁。

实施步骤：
1. 审查应用代码中涉及多表更新的逻辑，统一加锁顺序。
2. 在 SQL 中使用 `SKIP LOCKED` 替代阻塞式查询，适用于队列处理或并发更新场景。
3. 调整 KingbaseES 的 `max_locks_per_transaction` 参数，确保足够支持事务所需的锁数量，避免因锁表导致的死锁误判。

适用条件：适用于高并发更新同一数据集的场景。风险提示：`SKIP LOCKED` 可能导致数据更新的不均匀性，需评估业务一致性要求。若使用 Oracle 迁移至 KingbaseES，需注意 Oracle 的 `NOWAIT` 与 KingbaseES 的 `SKIP LOCKED` 语义差异，进行代码适配。

## 验收与持续监控

优化后的验收需基于实际业务负载进行压测。在 KingbaseES 环境中，使用 `sysbench` 或自研脚本模拟高并发场景，监控 `pg_stat_activity` 中的阻塞数和 `pg_stat_user_tables` 中的锁等待时间。

验收标准：
1. 间歇性超时现象消失，P99 延迟低于业务阈值。
2. 执行计划稳定，无全表扫描，索引命中率提升。
3. 锁等待时间占比低于总执行时间的 5%。

建立持续监控机制，利用 KingbaseES 的 `sys_stat_statements` 扩展，定期分析高频慢查询。结合 Prometheus + Grafana 监控数据库锁指标，设置告警阈值，确保问题在早期被发现。

风险提示：过度优化可能导致索引碎片化，需定期执行 `REINDEX` 或 `VACUUM FULL`（谨慎使用，需停机或在线工具支持）。此外，KingbaseES 与 MySQL 或 PostgreSQL 在锁机制上虽有相似之处，但具体实现细节不同，迁移后需重新评估执行计划策略，不可直接套用旧经验。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
