# 金仓数据库（KingbaseES）业务库CPU持续高负荷的监控定位与优化策略

当金仓数据库（KingbaseES）出现CPU持续高负荷时，核心结论是：CPU飙升通常由两类根本原因导致，一是“连接数过多”引发的上下文切换与资源争用，二是“低效SQL执行”导致的计算密集型负载。要精准定位，必须结合操作系统层面的`top`/`htop`监控与数据库内部的`sys_stat_activity`、`sys_stat_user_tables`等动态视图进行交叉验证。若发现大量空闲或睡眠连接占用CPU资源，优化重点在于连接池调优与连接数限制；若发现活跃会话中特定SQL执行计划异常或全表扫描频繁，优化重点则在于索引优化、SQL重写及统计信息收集。

## 监控指标定位：区分连接风暴与执行瓶颈

定位问题的第一步是剥离操作系统与数据库内部的行为特征。在Linux环境下，使用`top`命令查看金仓数据库进程（如`ksdb`或`kingbase`）的CPU占用率。如果CPU使用率极高且伴随大量的`context switch`（上下文切换），这通常是连接数过多导致的信号。金仓数据库基于PostgreSQL内核，每个连接都会产生一定的内核态开销。

进入数据库内部，执行以下查询以识别活跃会话状态：

```sql
SELECT state, count(*)
FROM sys_stat_activity
GROUP BY state
ORDER BY count(*) DESC;
```

若`idle`（空闲）或`idle in transaction`（事务中空闲）状态的连接数异常庞大（例如超过预期最大连接数的80%），说明问题在于连接管理。这些连接虽然不执行SQL，但维持连接状态、处理心跳包以及频繁的上下文切换会消耗大量CPU。此时，应检查应用侧的连接池配置（如HikariCP、Druid），确认是否未正确关闭连接或最大连接数设置过大。

反之，若活跃连接数正常，但CPU依然高企，需进一步分析活跃SQL。执行以下查询找出Top 10最耗CPU的SQL：

```sql
SELECT query, calls, total_exec_time, mean_exec_time
FROM sys_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

注意：需确保金仓数据库已启用`sys_stat_statements`扩展。如果`mean_exec_time`（平均执行时间）或`total_exec_time`（总执行时间）显著高于业务预期，且`calls`（调用次数）巨大，则明确指向SQL执行效率低下。此时需结合`EXPLAIN ANALYZE`查看执行计划，确认是否存在全表扫描、错误的索引选择或嵌套循环导致的笛卡尔积效应。

## 连接数过多的治理与实施步骤

当确认为连接数过多导致CPU高负荷时，优化核心在于减少不必要的上下文切换和内核资源消耗。

**实施步骤：**

1.  **应用侧连接池调优**：检查应用服务器的数据库连接池配置。确保`maximumPoolSize`（最大连接数）不超过金仓数据库`sys.conf`中`max_connections`设定的合理比例（建议预留20%-30%给后台进程及管理连接）。同时，设置合理的`idleTimeout`和`maxLifetime`，确保空闲连接能被及时回收，避免僵尸连接占用资源。
2.  **数据库侧连接限制**：在金仓数据库中，调整`max_connections`参数。若业务峰值并发明确，可将该值设定在合理范围，避免无限制增长。同时，启用`superuser_reserved_connections`，确保即使连接数打满，管理员仍能登录排查问题。
3.  **会话超时设置**：调整`statement_timeout`和`idle_in_transaction_session_timeout`。强制终止长时间无活动的空闲事务，防止因应用未正确关闭连接而导致的资源泄漏。

**验证方法：**
重启应用或平滑重载数据库配置后，监控`sys_stat_activity`中的`idle`连接比例。若该比例下降至5%以下，且系统CPU使用率恢复正常区间（如低于60%），则优化有效。

**风险提示：**
盲目降低`max_connections`可能导致业务高峰期连接申请被拒，引发`FATAL: sorry, too many clients already`错误。因此，调整前需基于历史峰值数据进行容量评估，并配合应用侧的重试机制。

## 低效SQL执行的深度优化方案

若定位到特定SQL导致CPU高负荷，需从执行计划、索引及统计信息三个维度进行优化。

**技术机制与实施步骤：**

1.  **执行计划分析与改写**：
    使用`EXPLAIN (ANALYZE, BUFFERS)`分析高耗CPU SQL的执行计划。重点关注`Seq Scan`（全表扫描）和`Hash Join`/`Nested Loop`的高成本节点。
    *   若存在全表扫描，需检查WHERE条件字段是否缺乏索引。
    *   若存在嵌套循环导致的数据膨胀，需检查JOIN条件是否选择性差，或尝试改写SQL以优化驱动表选择。
    *   在金仓数据库中，确保使用了合适的索引类型（如B-Tree、GiST等）。对于复杂查询，可考虑使用`FORCE INDEX`提示（若版本支持）或调整查询结构以利用索引覆盖。

2.  **统计信息更新**：
    金仓数据库依赖统计信息生成最优执行计划。若数据分布发生剧烈变化，而统计信息未更新，优化器可能选择错误的执行计划。
    *   执行`ANALYZE table_name;`强制更新相关表的统计信息。
    *   检查`pg_statistic`系统表，确认关键字段的`n_distinct`、`most_common_vals`等分布信息是否准确。

3.  **参数调优**：
    调整金仓数据库的`work_mem`、`shared_buffers`和`effective_cache_size`参数。
    *   `work_mem`影响排序和哈希操作的性能。适当增加`work_mem`可减少磁盘临时文件的使用，提升CPU密集型排序操作的效率。但需注意，`work_mem`是每连接每操作分配的，过高会导致内存溢出。
    *   `shared_buffers`应设置为物理内存的25%-40%，以最大化缓存命中率，减少I/O等待对CPU调度的影响。

**验证/验收方法：**
优化后，再次执行`EXPLAIN ANALYZE`，对比`actual time`和`rows`输出。若执行时间显著降低，且`sys_stat_statements`中该SQL的`mean_exec_time`下降超过50%，则视为优化成功。同时，监控数据库整体CPU使用率，确认是否回落至基线水平。

**风险提示：**
过度增加`work_mem`可能导致OOM（Out of Memory）错误，尤其是在高并发场景下。建议在测试环境中逐步调整，并监控内存使用峰值。此外，频繁执行`ANALYZE`可能带来额外的CPU开销，应结合数据变更频率设定合理的自动分析策略。

## 综合运维建议与长期监控

解决CPU高负荷不仅是单次优化，更需建立长期的监控体系。建议在金仓数据库部署Prometheus + Grafana监控栈，重点监控`sys_stat_activity`中的活跃连接数、慢查询数量、锁等待时间及CPU使用率。设置告警阈值，当CPU使用率持续超过80%超过5分钟，或慢查询数量突增时，立即触发告警。

此外，定期审查数据库架构，评估分库分表或读写分离的必要性。对于超大规模数据，单表索引优化可能触及瓶颈，此时需考虑水平扩展。所有优化操作应在维护窗口进行，并保留执行计划快照，以便回溯对比效果。通过持续监控与迭代优化，可确保金仓数据库在高负荷场景下的稳定性与性能。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
