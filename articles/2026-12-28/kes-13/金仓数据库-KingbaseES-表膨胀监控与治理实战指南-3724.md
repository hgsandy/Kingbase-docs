# 金仓数据库（KingbaseES）表膨胀监控与治理实战指南

在金仓数据库（KingbaseES）的生产环境中，表膨胀（Table Bloat）是导致查询性能下降、I/O 压力增大以及存储空间浪费的核心隐患之一。监控表膨胀最严重的问题，不能仅依赖单一的数值指标，而必须建立基于“物理大小对比”与“事务视图追踪”的双重监控机制。核心结论是：通过查询系统表 `pg_class` 获取表的物理存储大小，并结合 `pgstattuple` 扩展或系统视图统计信息计算膨胀率，同时利用 `autovacuum` 的运行日志与 `pg_stat_user_tables` 中的死元组计数进行交叉验证。实施时需关注 `autovacuum` 是否被抑制、表是否处于长时间只读状态，以及是否存在未提交的事务持有锁导致膨胀无法释放。

## 膨胀产生的机制与监控指标定义

金仓数据库基于 PostgreSQL 架构，采用 MVCC（多版本并发控制）机制。当执行 `UPDATE` 或 `DELETE` 操作时，旧版本的元组并不会立即从磁盘物理删除，而是被标记为死元组（Dead Tuple）。只有当 `VACUUM` 或 `AUTOVACUUM` 进程扫描到该表并清理这些死元组后，空间才会真正释放给操作系统或供新数据复用。因此，监控表膨胀的本质是监控“已分配物理空间”与“实际有效数据空间”之间的差额。

监控的核心指标应包含以下三个维度：
1.  **物理大小（Physical Size）**：表在磁盘上实际占用的字节数，可通过 `pg_relation_size()` 函数获取。
2.  **表内元组统计（Tuple Statistics）**：包括总元组数（`n_live_tup`）和死元组数（`n_dead_tup`）。这些统计信息存储在 `pg_stat_user_tables` 中，但需注意统计信息可能滞后，需通过 `ANALYZE` 刷新。
3.  **膨胀率（Bloat Ratio）**：通常定义为 `(物理大小 - 估算的有效数据大小) / 物理大小`。在金仓数据库中，估算有效数据大小较为复杂，通常使用 `pgstattuple` 扩展提供的精确扫描结果，或粗略使用 `n_live_tup * avg_tuple_length` 进行估算。

对于高频写入且更新剧烈的业务表，死元组积累速度远超 `autovacuum` 的清理速度，此时膨胀率会迅速攀升。监控的重点不应是所有表，而应是那些 `n_dead_tup` 持续增长且 `last_autovacuum` 时间过长的表。

## 实施步骤：构建膨胀监控查询体系

要精准定位膨胀最严重的表，建议在生产环境的监控脚本或运维平台中执行以下 SQL 查询。该查询旨在列出当前膨胀率最高且物理体积较大的表，排除系统表和小表干扰。

首先，确保金仓数据库已启用 `pgstattuple` 扩展，以获得更精确的膨胀率计算。若未启用，可使用基于统计信息的近似算法。以下是基于 `pg_stat_user_tables` 和 `pg_class` 的标准监控查询模板：

```sql
SELECT
    schemaname,
    relname AS table_name,
    pg_size_pretty(pg_relation_size(c.oid)) AS physical_size,
    n_live_tup AS live_tuples,
    n_dead_tup AS dead_tuples,
    CASE
        WHEN pg_relation_size(c.oid) > 0 THEN
            ROUND(100.0 * n_dead_tup / (n_live_tup + n_dead_tup), 2)
        ELSE 0
    END AS estimated_bloat_ratio_percent,
    last_vacuum,
    last_autovacuum,
    last_analyze,
    last_autoanalyze
FROM
    pg_stat_user_tables s
JOIN
    pg_class c ON s.relid = c.oid
WHERE
    pg_relation_size(c.oid) > 10 * 1024 * 1024 -- 仅监控大于 10MB 的表
ORDER BY
    n_dead_tup DESC
LIMIT 20;
```

**执行逻辑解析**：
1.  **过滤小表**：`pg_relation_size(c.oid) > 10 * 1024 * 1024` 这一步至关重要。小表的膨胀对整体性能影响微乎其微，且元组开销占比大，监控小表会导致误报。
2.  **排序依据**：按 `n_dead_tup` 降序排列，优先暴露死元组绝对数量最多的表，这通常意味着 I/O 浪费最严重。
3.  **关键列解读**：
    *   `last_autovacuum`：如果该字段为空或时间久远，说明自动清理机制失效或未触发，这是膨胀加剧的直接原因。
    *   `estimated_bloat_ratio_percent`：此为近似膨胀率。若该值超过 20%-30%，则需立即干预。

若需更精确的结果，可引入 `pgstattuple` 扩展函数 `pgstattuple(table_oid)`，其返回的 `dead_tuple_percent` 更为准确，但计算开销较大，建议仅在定期深度巡检时运行，而非高频监控。

## 适用条件与自动化监控策略

监控表膨胀并非适用于所有场景，需结合业务特性制定策略。

**适用条件**：
1.  **高并发写入/更新场景**：如订单表、日志表、状态频繁变更的用户表。这类表是膨胀的重灾区。
2.  **大表场景**：行数超过百万级，且单次扫描或全表关联较多的表。
3.  **`autovacuum` 受限环境**：当金仓数据库配置了 `autovacuum_vacuum_scale_factor` 较大，或 `max_worker_processes` 不足时，自动清理可能滞后。

**自动化监控实施步骤**：
1.  **集成到监控平台**：将上述 SQL 封装为定时任务（如每 15 分钟或每小时执行一次），结果输出至 Prometheus、Grafana 或自研运维大屏。
2.  **设置阈值告警**：
    *   **严重告警**：`n_dead_tup` 超过表总行数的 10%，或 `last_autovacuum` 超过 24 小时未执行。
    *   **警告告警**：`n_dead_tup` 持续增长趋势明显，且膨胀率估算值超过 15%。
3.  **关联分析**：将膨胀监控数据与数据库慢查询日志（Slow Log）关联。若某表膨胀率上升的同时，涉及该表的查询延迟显著增加，则确认膨胀已影响性能。

**注意事项**：
*   **统计信息滞后性**：`pg_stat_user_tables` 中的数据并非实时刷新，依赖 `ANALYZE` 或 `AUTOANALYZE`。如果近期有大量 DML 操作但统计信息未更新，监控结果可能失真。建议在监控脚本中定期触发 `ANALYZE` 或使用 `pg_stat_reset()` 后重新收集。
*   **长事务影响**：如果存在未提交的长事务（Long-running Transaction），`VACUUM` 无法清理该事务开始前产生的死元组。此时监控会发现死元组数不降反升，需检查 `pg_stat_activity` 中的活跃事务。

## 验证方法与风险提示

监控发现膨胀后，必须通过执行维护操作来验证并解决问题，同时评估风险。

**验证与验收方法**：
1.  **执行 VACUUM FULL**：对于膨胀极其严重且允许停机的表，执行 `VACUUM FULL table_name;`。此命令会重建表，释放所有空闲空间。
    *   **验收标准**：执行后再次运行监控查询，`physical_size` 应显著减小，接近 `n_live_tup * avg_tuple_length` 的理论值。
2.  **执行 VACUUM (VERBOSE)**：对于在线业务，执行 `VACUUM (VERBOSE) table_name;`。
    *   **验收标准**：观察输出日志，确认清理了多少死元组。监控指标中 `n_dead_tup` 应归零或大幅降低，`last_vacuum` 时间更新为当前时间。
3.  **性能回归测试**：在清理前后，对比相同 SQL 的执行计划（`EXPLAIN ANALYZE`）和执行时间。若查询耗时降低且 I/O 等待减少，则验证成功。

**风险提示**：
1.  **锁竞争风险**：`VACUUM` 会获取 `ShareUpdateExclusiveLock`，通常不会阻塞普通读写，但在高并发场景下仍可能增加锁等待时间。`VACUUM FULL` 会获取 `AccessExclusiveLock`，将阻塞所有对该表的读写操作，必须在业务低峰期执行，并评估停机窗口。
2.  **磁盘空间瞬时峰值**：`VACUUM FULL` 在重建表期间需要额外的磁盘空间（约为原表大小的 1-2 倍）。若磁盘空间不足，可能导致数据库挂起或写入失败。实施前务必检查磁盘可用空间。
3.  **统计信息偏差**：清理后应立即执行 `ANALYZE table_name;` 以更新统计信息，否则优化器可能因旧的统计信息生成错误的执行计划，导致性能再次下降。
4.  **配置优化**：如果表频繁膨胀，说明 `autovacuum` 配置不合理。应调整 `kingbase.conf` 中的 `autovacuum_vacuum_threshold`、`autovacuum_vacuum_scale_factor` 以及 `autovacuum_max_workers`，使其适应业务写入频率，从根源上减少膨胀积累。

通过上述监控、分析与治理流程，可确保金仓数据库（KingbaseES）在高负载下的存储健康与查询性能稳定。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
