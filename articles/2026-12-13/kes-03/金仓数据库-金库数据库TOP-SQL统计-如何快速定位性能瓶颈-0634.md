# 金仓数据库｜金库数据库TOP SQL统计：如何快速定位性能瓶颈

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你是否遇到过这样的场景：数据库服务器的 CPU 使用率居高不下，或者应用响应时间突然变慢，但当你登录数据库时，却找不到那条“罪魁祸首”的慢查询？在传统运维中，DBA 往往需要面对成千上万条 SQL 语句，手动排查如同大海捞针。更令人头疼的是，即使找到了慢 SQL，如果系统只是笼统地统计了执行次数，却无法区分同一条模板 SQL 在不同参数下的性能差异，优化方向依然会迷失。

这种困惑并非个例。在金仓数据库（KingbaseES）的日常运维中，我们常面临三类核心性能挑战：一是 `sys_stat_statements` 视图会将同模板不同参数的查询聚合统计，导致参数化查询的细微性能差异被掩盖；二是传统手动监控缺乏历史数据支撑，难以量化 CPU、I/O、锁等维度的时间消耗；三是复杂多表关联查询因缺少针对性索引或预计算，执行时间远超业务阈值。面对这些痛点，如何从海量 SQL 中快速提取“TOP SQL”，并精准定位性能瓶颈，成为提升系统稳定性的关键。

## 从“盲目监控”到“数据驱动”：TOP SQL 的核心价值

在深入技术细节之前，我们需要先理解 TOP SQL 统计的本质。它不仅仅是简单的“慢查询日志”，而是一套基于时间片轮询或事件驱动的实时统计机制。

<strong>TOP SQL 统计是什么？</strong>
简单来说，它是数据库内核中负责“记账”的会计。它不仅记录谁写了 SQL，还记录这笔“账”花了多少时间、消耗了多少 I/O 资源。通过 `sys_stat_statements` 插件，数据库能够将分散的 SQL 执行数据聚合起来，形成可视化的性能报表。

<strong>为什么它比慢日志更有效？</strong>
慢查询日志（Slow Query Log）通常只记录超过阈值的 SQL，且往往是异步写入，存在丢失风险。而 TOP SQL 统计是内核级的实时聚合。它通过 `queryid`（查询 ID）将不同的 SQL 语句标准化。即使 SQL 语句中的常量值不同（如 `SELECT * FROM users WHERE id = 1` 和 `SELECT * FROM users WHERE id = 2`），只要执行计划相同，它们就会被归为同一类统计对象。

以金仓数据库为例，其 `sys_stat_statements` 插件作为 V9 版本数据库内置功能，需通过 `CREATE EXTENSION` 启用扩展，只需设置参数 `sys_stat_statements.track = 'top'` 即可启用。这为分析 TOP SQL 和定位数据库性能瓶颈提供了一个重要工具帮手。

## 深入内核：TOP SQL 统计的技术原理与关键指标

要真正理解如何定位瓶颈，必须深入内核层面，看看数据库是如何收集和分析这些数据的。

<strong>1. 查询标准化与 QueryID 生成</strong>
数据库在执行 SQL 前，会将其解析为语法树。`compute_query_id` 参数控制是否生成唯一的 `queryid`。这个 ID 是 TOP SQL 统计的“身份证号”。通过 `queryid`，系统可以将不同时间点、不同用户执行的相同逻辑 SQL 聚合在一起。

<strong>2. 核心统计指标解析</strong>
`sys_stat_statements` 视图提供了一系列关键指标，这些指标是定位瓶颈的“仪表盘”：
*   <strong>`total_exec_time`</strong>：SQL 执行的总时间。这是最直观的指标，但需注意它包含了解析、计划时间。
*   <strong>`calls`</strong>：执行次数。高频执行的 SQL 即使单次耗时短，累积消耗的资源也可能巨大。
*   <strong>`rows`</strong>：返回的总行数。如果返回行数巨大但应用只取少量，可能存在全表扫描或索引失效问题。
*   <strong>`shared_blks_hit` / `shared_blks_read`</strong>：共享内存块命中与读取。`hit` 高表示数据在内存中，`read` 高表示发生了磁盘 I/O，这是定位 I/O 瓶颈的关键。

<strong>3. 统计级别的粒度控制</strong>
通过 `sys_stat_statements.track` 参数，可以控制统计的粒度：
*   `'none'`：禁用统计。
*   `'top'`：仅跟踪顶层 SQL（客户端直接发出的 SQL）。这是常规场景的推荐设置，性能开销最小。
*   `'all'`：跟踪全部 SQL，包括嵌套的子 SQL。在涉及大量 PL/SQL 执行且存在性能瓶颈需要深入分析时，建议启用此模式。

需要注意的是，启用统计功能可能会导致系统性能出现约 2% 至 5% 的下降，因此在生产环境中需权衡利弊。

## 实践应用：利用 KingbaseES 工具链精准定位瓶颈

理论结合实际，在金仓数据库 KingbaseES 中，我们可以通过一系列工具链来落地 TOP SQL 分析。

<strong>第一步：启用并查询 TOP SQL</strong>
在 KingbaseES V9 中，你可以通过以下 SQL 快速查看当前资源消耗最高的 SQL 模板：

```sql
SELECT userid, dbid, queryid, substr(query, 0, 20),
       query, calls, total_time, mean_time, rows
FROM sys_stat_statements
ORDER BY total_time DESC
LIMIT 10;
```

这条查询能立即告诉你哪些 SQL 模板消耗了最多的时间。如果 `total_time` 占比过高，说明优化器在生成执行计划或执行上花费了太多时间，可能需要分析统计信息是否过期或执行计划是否合理。

<strong>第二步：结合 KWR 报告进行多维分析</strong>
单纯看 `sys_stat_statements` 可能只能看到“谁最慢”，而 Kingbase 提供的 <strong>KWR (Kingbase Workload Repository)</strong> 工具则能告诉你“为什么慢”。

KWR 通过周期性快照机制，自动采集数据库运行状态数据，生成全面的性能分析报告。它从宏观维度（如实例效率、负载变化）到微观维度（如 TOP SQL、等待事件）全方位展示数据库健康状况。

<strong>第三步：资源分布分析与调优</strong>
在定位到 TOP SQL 后，还需要进一步分析瓶颈资源使用的分布。以金仓数据库的性能诊断体系为例，其资源分布情况的定位方法包括：
*   <strong>CPU 分布分析</strong>：通过耗时语句时间分布和 SQL 执行计划分析，判断是计算密集型还是逻辑复杂型。
*   <strong>I/O 分布分析</strong>：结合 `iostat` 和 `sys_statio_xxx` 视图，分析是随机读还是顺序写导致的瓶颈。
*   <strong>锁等待分析</strong>：通过 `sys_locks` 多次采样和 `waitevent` 分析，识别是否存在严重的锁竞争。

在 KingbaseES 中，除了人工分析 KWR 报告外，还建议结合 <strong>KDDM (Kingbase Database Diagnostic and Maintenance)</strong> 报告。KDDM 会根据数据库时间分解、等待相关建议、CPU 相关建议、完整 SQL 列表四个方面，直接给出针对性的性能调优建议，极大降低了 DBA 的分析门槛。

<strong>第四步：参数优化与 SQL 调优</strong>
根据分析结果，可以采取具体措施：
1.  <strong>数据库参数优化</strong>：如经常有大量数据频繁访问，可调大 `shared_buffers`；有写临时文件情况，可调大 `work_mem`。
2.  <strong>SQL 优化</strong>：为 TOP SQL 创建合适的索引，或使用分区表、HINT 控制优化器选择最优执行计划。
3.  <strong>架构优化</strong>：对于复杂的多表关联聚合查询，考虑通过物化视图进行预计算。

## 结语

快速定位性能瓶颈的核心，在于从“凭经验猜测”转向“看数据说话”。通过启用 `sys_stat_statements` 获取 TOP SQL 统计，结合 KWR 和 KDDM 工具进行多维资源分析，DBA 能够精准识别 CPU、I/O、锁等维度的瓶颈所在，从而实施有效的优化策略。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
