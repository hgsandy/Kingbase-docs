# 金仓数据库｜KingbaseES 并行查询配置方法

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/b0dad099-3238-4ba6-8b49-d3b45c291081.webp)


当你面对一张包含千万级记录的数据表，执行 `DISTINCT` 去重查询时，是否经历过那种“查询还在跑，咖啡都凉了”的漫长等待？在关系型数据库中，去重操作通常意味着全表扫描和单线程排序，这种串行处理方式在面对海量数据时显得捉襟见肘。你是否曾怀疑是数据库“太慢”，还是自己的 SQL 写得不够优雅？其实，问题往往出在数据库底层对计算资源的利用上。

[并行查询技术](https://www.kingbase.com.cn/news/details_584_22022.html)正是为了解决这一痛点而生。它允许数据库将一个大任务拆分成多个小任务，分配给多个 CPU 核心同时执行。对于数据库用户而言，理解并正确配置并行查询参数，是将硬件性能转化为查询效率的关键。本文将深入解析 KingbaseES 并行查询的配置方法，帮助你摆脱串行查询的性能瓶颈。

## 并行查询的核心概念与原理

要理解并行查询，我们可以将其类比为一个大型物流分拣中心。如果只有一个分拣员（单线程），面对堆积如山的包裹，效率必然低下。而并行查询则是引入了多个分拣员（Worker Processes），他们同时从不同的传送带上收取包裹，进行分类和打包。在数据库内部，这对应着将一条复杂的 SQL 查询分解为多个子任务，由多个工作线程并行执行。

在 KingbaseES 中，当优化器评估某个特定查询时，如果判断并行执行为最优策略，它会生成包含 `Gather` 或 `GatherMerge` 操作节点的查询执行计划。`Gather` 节点标志着并行处理的开始。当查询执行到达该节点时，会话进程会根据配置参数及成本估算，申请一定数量的工作线程（worker processes）。其中，一个特定的 worker 被指定为主工作线程（leader worker），负责协调和汇总其他工作线程的结果。

这种机制并非适用于所有查询。只有当数据量足够大、计算复杂度足够高，且并行执行的开销小于串行执行时，优化器才会选择并行计划。对于小表或简单查询，并行反而可能因为上下文切换和通信开销导致性能下降。因此，合理配置并行参数，是在性能提升与资源消耗之间寻找平衡点。

## 并行查询的关键配置参数

在 KingbaseES 中，并行查询的能力通过 `kingbase.conf` 文件中的几个关键参数进行控制。这些参数构成了并行查询的“资源池”，决定了数据库能调动多少算力。

首先是 `max_worker_processes`，它设置系统支持的最大后台进程数。这个参数决定了数据库整体能创建的工作进程上限，默认值为 8。需要注意的是，调整此参数后需要重启数据库才能生效。它是并行查询的“天花板”，必须足够大以容纳并行查询所需的进程。

其次是 `max_parallel_workers`，即最大并行 worker 数，默认值为 8。这个数值不能大于 `max_worker_processes`。它限制了整个实例中能同时运行的并行查询总数。如果你的业务并发量很高，需要适当调大此值，以避免并行查询因资源不足而退化为串行。

针对单个查询，`max_parallel_workers_per_gather` 参数控制每个 Gather 节点能启动的最大并行执行 worker 数，默认值为 2。这意味着，单个复杂的查询最多可以利用 2 个额外的工作线程加上主线程进行并行处理。对于特别耗时的聚合查询，如 `DISTINCT` 去重，适当调大此值能显著缩短响应时间。

此外，`max_parallel_maintenance_workers` 用于控制最大并行维护操作 worker 数，默认值也为 2。这主要影响 `CREATE INDEX`、`VACUUM` 等维护操作的并行度。这些参数之间的关系是嵌套的：单个查询的并行度受限于 `max_parallel_workers_per_gather`，而所有查询的总并行度受限于 `max_parallel_workers`，最终受限于系统总进程数 `max_worker_processes`。

## 深入分析：DISTINCT 并行查询的实践

以 KingbaseES 为例，其支持 `DISTINCT` 并行查询。在大数据量 `DISTINCT` 去重查询中，如果开启并行查询且表具有足够并行度，数据库可利用多 CPU 核心并行执行，大幅提升执行效率。

我们可以通过一个简单的实验来验证这一效果。首先准备测试数据：

```sql
CREATE TABLE t_distinct (
    id INT,
    category VARCHAR(50),
    value INT
);

INSERT INTO t_distinct
SELECT generate_series(1, 1000000),
       CASE WHEN random() < 0.5 THEN 'A' ELSE 'B' END,
       (random() * 1000)::int;

ANALYZE;
```

接着，我们分别执行串行和并行的 `DISTINCT` 查询。

串行查询配置：
```sql
SET max_parallel_workers_per_gather = 0;
EXPLAIN ANALYZE SELECT DISTINCT category FROM t_distinct;
```

并行查询配置：
```sql
SET max_parallel_workers_per_gather = 2;
EXPLAIN ANALYZE SELECT DISTINCT category FROM t_distinct;
```

在执行计划中，你可以观察到并行查询会包含 `Gather` 节点，并显示 `Workers Planned` 的数量。通过对比两次查询的实际执行时间，你会发现并行查询在大数据量下具有明显优势。这是因为 `HashAggregate` 操作被拆分到多个 worker 上并行执行，每个 worker 处理一部分数据，最后由 leader worker 合并结果。

需要注意的是，并行查询的效果取决于数据分布和查询模式。如果数据倾斜严重，某些 worker 可能处理大量数据而其他 worker 空闲，导致并行效率下降。因此，在执行计划分析时，应关注 `Workers Actual` 和每个 worker 的执行时间是否均衡。

## 在实际项目中如何应用

在真实的生产环境中，配置并行查询需要结合业务特点和硬件资源。以下是一些最佳实践建议。

首先，进行容量规划。在部署 KingbaseES 之前，应根据服务器 CPU 核心数预估 `max_worker_processes` 和 `max_parallel_workers` 的值。一般建议 `max_parallel_workers` 不超过 CPU 核心数的 70%-80%，以预留资源给其他后台进程和系统服务。

其次，动态调整参数。对于 OLAP 类分析查询，可以适当调大 `max_parallel_workers_per_gather`，以充分利用多核性能。对于 OLTP 类高并发查询，则应保持默认值或适当调小，以避免并行查询占用过多资源影响其他事务。KingbaseES 支持运行时修改这些参数（除 `max_worker_processes` 外），无需重启即可生效，便于灵活调整。

第三，结合 `work_mem` 参数优化。并行查询需要更多的内存来存储中间结果。如果 `work_mem` 设置过小，可能导致并行查询因内存不足而回退到串行模式，甚至引发磁盘交换。建议根据并行度调整 `work_mem`，确保每个 worker 都有足够的内存空间。

最后，持续监控与调优。利用 KingbaseES 的[性能监控工具](https://bbs.kingbase.com.cn/knowledge/kes/性能诊断和优化/SQL优化/参数调优/性能优化：监控+参数化查询分析+SQL调优全实战)，观察并行查询的执行计划和实际执行时间。如果发现并行查询频繁回退到串行，或执行时间未显著改善，应检查数据分布、统计信息准确性以及参数配置是否合理。

## 结语

并行查询是提升数据库处理海量数据能力的关键技术，通过合理配置 `max_worker_processes`、`max_parallel_workers` 和 `max_parallel_workers_per_gather` 等参数，可以显著优化 `DISTINCT` 等复杂查询的性能。关键在于根据业务负载和硬件资源进行精细化调整，并持续监控执行效果。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
