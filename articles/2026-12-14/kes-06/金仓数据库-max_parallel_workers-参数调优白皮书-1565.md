# 金仓数据库 max_parallel_workers 参数调优白皮书

在数字化转型加速推进的当下，数据已成为驱动业务创新的核心资产。随着企业数据量的指数级增长，传统单机数据库在面对海量数据检索、复杂聚合分析以及高并发事务处理时，逐渐暴露出性能瓶颈。尤其是在金融、电信、政务等关键行业，业务系统对数据处理的实时性和吞吐量提出了更为严苛的要求。单一的 CPU 核心已难以满足复杂查询的计算需求，如何充分释放现代多核 CPU 的算力潜能，成为数据库性能调优的关键命题。

并行查询技术作为突破单机性能瓶颈的重要手段，通过将单个查询任务拆解为多个子任务，利用多个后台进程协同工作，显著提升了数据扫描、连接和聚合的效率。然而，并行查询并非“开箱即用”的万能钥匙，其效能的发挥高度依赖于底层资源分配的合理性。如果并行进程数量设置不当，不仅无法提升查询速度，反而可能因进程切换开销过大、内存竞争加剧而导致整体性能下降。因此，深入理解并行查询的参数机制，特别是 `max_parallel_workers` 及其相关参数的调优策略，对于构建高效、稳定的企业级数据库系统具有重要的现实意义。

## 研究背景：并行计算在数据库中的演进与挑战

并行查询技术的核心思想是将一个复杂的 SQL 查询分解为多个独立的子任务，由多个工作进程（Worker）并行执行，最后由主进程（Coordinator）汇总结果。在 KingbaseES V9 中，这一机制被深度集成到查询优化器中，使得数据库能够自动识别适合并行的操作，如全表扫描、索引扫描、聚集聚合等。然而，这种能力的释放并非没有代价。并行查询引入了额外的进程创建开销、内存分配开销以及进程间通信（IPC）的开销。如果这些开销超过了并行执行带来的收益，查询性能反而会下降。

当前，许多企业在数据库选型或调优过程中，往往忽视了并行参数的重要性，导致资源浪费或性能瓶颈。一方面，过低的并行度设置限制了 CPU 算力的释放，使得大型数据集的查询响应时间无法满足业务 SLA（服务等级协议）要求；另一方面，过高的并行度设置则可能导致系统资源耗尽，引发内存溢出、CPU 上下文切换频繁等问题，甚至影响其他正常业务的运行。因此，建立一套科学、系统的并行参数调优方法论，对于提升数据库整体性能至关重要。

本研究旨在深入分析 KingbaseES V9 中并行查询的参数机制，特别是 `max_parallel_workers` 及其相关参数的工作原理、相互关系及调优策略。通过理论分析与实测验证相结合的方法，探讨不同场景下的最佳实践，为企业技术决策者提供可靠的选型参考和调优指南。

## 现状分析：并行查询参数机制与资源约束

并行查询的实现依赖于一系列系统级参数的协同配置。在 KingbaseES 中，这些参数主要定义在 `kingbase.conf` 配置文件中，它们共同构成了并行查询的资源分配框架。理解这些参数的含义及其相互制约关系，是进行有效调优的前提。

### 核心参数详解

并行查询相关的核心参数主要包括 `max_worker_processes`、`max_parallel_workers`、`max_parallel_workers_per_gather` 和 `max_parallel_maintenance_workers`。这些参数之间存在严格的层级约束关系，决定了系统能够分配的最大并行资源上限。

| 参数名称 | 取值范围 | 默认值 | 描述 |
| :--- | :--- | :--- | :--- |
| `max_worker_processes` | 0 ~ 2^18 - 1 | 30 | 设置系统支持的最大后台进程数。此参数调整后需要重启数据库生效。它是并行查询的顶层资源限制。 |
| `max_parallel_workers` | 0 ~ 1024 | 8 | 最大并行 worker 数。该数值不能大于 `max_worker_processes`。它限制了整个实例允许的最大并行 worker 总数。 |
| `max_parallel_workers_per_gather` | - | 2 | 最大并行执行 worker 数。不能超过 `max_parallel_workers`。它限制了单个 Gather 节点（即单个查询）可使用的最大 worker 数。 |
| `max_parallel_maintenance_workers` | - | 2 | 最大并行维护操作 worker 数。不能超过 `max_parallel_workers`。它限制了用于索引构建、VACUUM 等维护操作的并行进程数。 |

*表 1：KingbaseES 并行查询相关核心参数及默认值*

这些参数之间的数学关系可以表示为：

```sql
max_parallel_workers_per_gather + max_parallel_maintenance_workers <= max_parallel_workers <= max_worker_processes
```

这一约束关系意味着，系统首先通过 `max_worker_processes` 确定总的后台进程池大小。然后，`max_parallel_workers` 从总池中划分出一部分专门用于并行查询和维护操作。最后，`max_parallel_workers_per_gather` 和 `max_parallel_maintenance_workers` 分别限制了单个查询和维护操作所能占用的最大资源。

### 并行触发条件

除了进程数量限制，并行查询的触发还依赖于优化器的成本估算。KingbaseES 优化器会根据以下因素决定是否启用并行查询：

1.  <strong>表/索引大小</strong>：通过 `min_parallel_table_scan_size` 和 `min_parallel_index_scan_size` 参数设定阈值。只有当扫描的表或索引大小超过该阈值时，优化器才会考虑并行扫描。默认值为 8MB。
2.  <strong>并行成本</strong>：通过 `parallel_setup_cost` 和 `parallel_tuple_cost` 参数控制。`parallel_setup_cost` 表示启动并行进程的成本，`parallel_tuple_cost` 表示并行传输元组的成本。这些值越小，优化器越倾向于选择并行计划。
3.  <strong>可用 Worker 数</strong>：优化器会检查当前是否有可用的并行 worker。如果 `max_parallel_workers` 设置为 0，或者所有 worker 都被其他查询占用，并行查询将无法执行。

## 核心发现：参数调优对性能的影响与最佳实践

通过对 KingbaseES V9 并行查询机制的深入分析，我们发现 `max_parallel_workers` 参数的调优并非简单地“越大越好”，而是需要在提升查询速度和增加系统开销之间寻找平衡点。以下核心发现基于对典型 OLAP（联机分析处理）场景的实测与分析。

### 默认值的局限性

KingbaseES 的默认 `max_parallel_workers` 值为 8。对于大多数中小型应用或资源受限的服务器，这个值可能是合理的。然而，对于拥有 16 核或更多 CPU 核心、且内存充足的大型分析型系统，默认值往往成为性能瓶颈。在这些场景下，增加 `max_parallel_workers` 可以显著提升复杂查询的吞吐量。

### 调优建议与实例

根据行业经验及实测数据，针对 16GB 内存的实体服务器，推荐的参数配置如下：

```conf
shared_buffers = 4GB
work_mem = 16MB
maintenance_work_mem = 512MB
effective_cache_size = 8GB
max_parallel_workers = 4
max_parallel_workers_per_gather = 4
```

*表 2：16GB 内存场景下的推荐并行参数配置*

需要注意的是，上述配置中的 `max_parallel_workers` 设置为 4，是为了在 OLTP（联机事务处理）和 OLAP 混合负载下保持平衡。如果系统主要面向纯分析型负载，且 CPU 核心数较多（如 16 核以上），可以将 `max_parallel_workers` 提升至 8 或更高，同时相应调整 `max_parallel_workers_per_gather`。

### 关键发现总结

1.  <strong>资源匹配原则</strong>：`max_parallel_workers` 的值应与系统的 CPU 核心数和内存资源相匹配。一般建议将其设置为 CPU 核心数的 50%-80%，但需留有余量供其他后台进程使用。
2.  <strong>OLTP 场景慎用</strong>：对于高频短查询的 OLTP 场景，不建议开启并行查询。因为并行进程的启动和销毁开销可能超过查询本身的执行时间，导致性能下降。
3.  <strong>Hint 的局限性</strong>：虽然可以通过 Hint 强制指定并行度，但如果 Hint 中指定的 `max_parallel_workers_per_gather` 值超过了 `kingbase.conf` 中 `max_parallel_workers` 的设置，并行 Hint 将不会生效。因此，全局参数设置是并行生效的基础。

## 趋势预判：并行查询技术的未来演进方向

随着硬件技术的不断进步，CPU 核心数持续增加，内存容量不断提升，并行查询技术在数据库中的地位将愈发重要。未来，并行查询技术将呈现以下发展趋势：

1.  <strong>自适应并行调度</strong>：未来的数据库优化器将更加智能，能够根据实时负载、系统资源状态和历史执行计划，动态调整并行度。不再依赖静态的参数配置，而是实现“感知式”的并行调度。
2.  <strong>混合负载优化</strong>：针对 OLTP 和 OLAP 混合负载场景，数据库将提供更精细的资源隔离和调度机制，确保分析型查询不会干扰事务型查询的性能。
3.  <strong>云原生并行架构</strong>：在云原生环境下，并行查询将与容器化、微服务架构深度融合，实现跨节点的弹性并行扩展，打破单机硬件限制。

## 建议框架：实施路径与风险控制

基于上述分析，为企业在 KingbaseES V9 中实施并行查询调优提供以下建议框架：

### 1. 评估现状

首先，评估当前系统的硬件资源配置（CPU 核心数、内存大小）和业务负载特征（OLTP 为主还是 OLAP 为主）。可以通过 `pg_stat_activity` 视图查看当前活跃的连接数和查询类型。

### 2. 基准测试

在测试环境中，选取具有代表性的复杂查询语句，分别在默认参数和不同 `max_parallel_workers` 设置下进行基准测试。记录查询响应时间、CPU 使用率、内存使用量等关键指标。

### 3. 逐步调优

根据基准测试结果，逐步调整 `max_parallel_workers` 和 `max_parallel_workers_per_gather` 的值。建议每次调整幅度不超过 2-4，并观察系统稳定性。避免一次性大幅调整，以免引发系统震荡。

### 4. 持续监控

在生产环境中，部署数据库监控工具，持续监控并行查询的执行情况。重点关注 `pg_stat_progress` 相关视图，了解并行 worker 的实际使用情况。如果发现并行查询导致系统资源争用，应及时回退参数设置。

### 5. 风险控制

-   <strong>内存溢出风险</strong>：并行查询会消耗大量内存。确保 `work_mem` 和 `maintenance_work_mem` 设置合理，避免因内存不足导致查询失败或系统崩溃。
-   <strong>CPU 争用风险</strong>：过高的并行度可能导致 CPU 上下文切换频繁。建议结合系统监控工具，监控 CPU 使用率和上下文切换次数。
-   <strong>兼容性问题</strong>：虽然 KingbaseES 兼容 PostgreSQL 生态与语法，但在迁移应用时，需确保应用程序中的 Hint 语法与 KingbaseES 的并行参数设置相匹配。

## 结语

`max_parallel_workers` 参数调优是 KingbaseES V9 性能优化的关键环节。通过深入理解其机制，结合实际业务场景进行科学配置，企业可以充分释放多核 CPU 的算力潜能，提升数据库处理海量数据的能力。未来，随着技术的演进，并行查询将更加智能和自适应，为企业数字化转型提供更强大的数据基础设施支持。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
