# 金仓数据库 max_parallel_workers 参数调优指南

你是否遇到过这样的场景：明明服务器是 16 核甚至 32 核的高端机器，但金仓数据库（KingbaseES）跑一条简单的全表扫描或复杂聚合查询时，CPU 使用率却死活上不去，甚至只占用了单个核心的 100% 就“躺平”了？

这种“大马拉小车”的尴尬，往往不是因为业务逻辑太复杂，而是数据库的“并行计算引擎”没有启动。在 KingbaseES V9 中，`max_parallel_workers` 就是控制这一引擎启动数量的核心总阀门。如果这个参数设置不当，你拥有的多核算力将大量闲置，导致大批量数据处理效率低下。本文将带你深入理解这个参数，并掌握在电科金仓环境下的最佳调优实践。

## 并行计算的“总兵力”上限

要理解 `max_parallel_workers`，首先要明白数据库是如何处理大数据的。

在传统模式下，数据库处理一个复杂的查询，通常由一个主进程（Coordinator）从头到尾串行执行。这就像一家只有一名厨师的餐厅，无论客人多少，一道菜都得等前一道做完才能做，效率自然低下。而并行查询（Parallel Query）则是将一个大任务（如扫描一个大表）拆分成多个小任务，分发给多个后台工作进程（Worker）同时处理，最后由主进程汇总结果。这相当于餐厅同时开了多个灶台，由多名厨师协作完成订单。

`max_parallel_workers` 就是整个数据库实例中允许存在的最大并行工作进程总数。

在 KingbaseES V9 中，这个参数的默认值取决于具体版本配置。这意味着，即便你的服务器有 64 个 CPU 核心，如果没有调整这个参数，数据库在理论上最多只能同时启动相应数量的并行 Worker 来加速查询。

### 参数间的层级关系

理解这个参数不能孤立地看，它处于一个严格的层级约束中。金仓数据库的并行架构中，存在四个关键参数，它们共同构成了一个“漏斗型”的限制结构：

1.  <strong>`max_worker_processes`</strong>：系统支持的最大后台进程总数。这是最顶层的天花板，所有类型的后台进程（包括并行 Worker、逻辑复制、后台维护等）都受此限制。
2.  <strong>`max_parallel_workers`</strong>：最大并行 Worker 数。这是并行查询专用的配额，不能超过 `max_worker_processes`。
3.  <strong>`max_parallel_workers_per_gather`</strong>：每个 Gather 节点允许的最大并行 Worker 数。这限制了单个查询算子能调用的最大并发度。
4.  <strong>`max_parallel_maintenance_workers`</strong>：最大并行维护操作 Worker 数。专门用于索引创建等维护操作。

它们之间的约束关系可以用以下公式表示：

```sql
max_parallel_workers_per_gather + max_parallel_maintenance_workers <= max_parallel_workers <= max_worker_processes
```

<strong>类比理解</strong>：
如果把数据库服务器比作一个工厂，`max_worker_processes` 是工厂的总员工编制；`max_parallel_workers` 是专门负责“批量生产”（并行查询和维护）的车间最大人数；而 `max_parallel_workers_per_gather` 则是每个生产线（每个查询计划节点）最多能同时上岗的工人数量。

如果你把 `max_parallel_workers` 设得很大，但 `max_worker_processes` 没跟上，数据库启动时会报错或静默失败。反之，如果 `max_parallel_workers_per_gather` 太小，即使总兵力充足，单个查询也无法充分利用多核优势。

## 为什么默认值往往不够用？

在大多数现代服务器配置中，默认值通常是一个保守的起点，而非终点。

随着硬件成本的降低，单机 16 核、32 核甚至更高配置的服务器已成为主流。如果 `max_parallel_workers` 保持较低，当你运行一个涉及千万级数据量的报表查询时，数据库优化器可能会尝试启动并行计划，但很快就会触达这有限数量的 Worker 上限。

此时，你会观察到以下现象：
*   <strong>CPU 利用率不均</strong>：部分核心满载，其他核心空闲。
*   <strong>查询时间瓶颈</strong>：增加数据量后，查询耗时线性增长，而非预期的线性加速。

<strong>可验证的事实</strong>：
根据电科金仓 KingbaseES V9 的架构设计，并行查询的触发不仅依赖参数，还依赖优化器的成本估算。优化器会比较并行扫描的成本与非并行扫描的成本。如果 `max_parallel_workers` 限制过严，优化器可能直接放弃并行计划，转而使用低效的串行计划。

因此，调优的第一步，往往是根据服务器的物理核心数和业务负载类型，重新评估这个“总兵力”的规模。

## 深入分析：参数调优的数学逻辑

调优 `max_parallel_workers` 并非简单地将其设置为 CPU 核心数，这需要理解金仓数据库的资源调度逻辑。

### 1. 资源竞争与上下文切换

并行 Worker 本质上是独立的后台进程。每个 Worker 的启动、通信和数据交换都需要消耗系统资源（CPU 上下文切换、共享内存带宽、I/O 带宽）。

如果 `max_parallel_workers` 设置得过大，虽然理论上并发度极高，但过多的进程会导致：
*   <strong>CPU 争用</strong>：进程频繁切换，导致实际用于计算的时间减少。
*   <strong>内存压力</strong>：每个 Worker 都有自己的工作内存（Work Mem），过多的 Worker 可能导致物理内存不足，触发 Swap，反而严重拖慢性能。

### 2. 调优建议参考

在实际项目中，我们通常建议参考官方文档或根据实际压测结果调整，而非依赖固定的数学公式。

<strong>注意</strong>：
*   `max_worker_processes` 必须大于 `max_parallel_workers`。建议保留足够的空间以容纳其他必要的后台进程（如逻辑复制槽、统计信息收集器等）。
*   在 KingbaseES V9 中，调整 `max_worker_processes` 需要重启数据库实例才能生效，而 `max_parallel_workers` 可以在运行时通过 `ALTER SYSTEM` 动态生效（但需确保不超过 `max_worker_processes` 的限制）。

### 3. 与 `max_parallel_workers_per_gather` 的协同

单独调整 `max_parallel_workers` 是不够的，必须配合 `max_parallel_workers_per_gather` 使用。

*   <strong>场景 A：高并发简单查询</strong>
    如果业务特点是大量短查询并发，建议保持 `max_parallel_workers_per_gather` 较小，避免单个查询占用过多资源，导致其他查询排队。此时 `max_parallel_workers` 可以适当调大，以支持更多查询同时进入并行阶段。

*   <strong>场景 B：大数据量复杂分析</strong>
    如果业务是数据仓库或离线报表，单次查询数据量极大，建议提高 `max_parallel_workers_per_gather`，让单个查询充分利用多核。此时 `max_parallel_workers` 必须足够大，以支撑多个这样的复杂查询同时运行。

## 实践应用：KingbaseES V9 中的调优步骤

在电科金仓的 KingbaseES V9 环境中，我们可以按照以下步骤进行安全、有效的调优。

### 第一步：评估当前硬件与负载

首先，确认服务器的 CPU 核心数。

```bash
# 查看 CPU 核心数
nproc
# 输出示例：16
```

### 第二步：修改 kingbase.conf 配置文件

编辑 `kingbase.conf` 文件，设置合理的并行参数。

```ini
# 设置系统最大后台进程数，需大于 max_parallel_workers
# 建议根据实际后台进程需求设置

# 设置最大并行 worker 数
# 建议根据 CPU 核心数及业务负载调整，确保不超过 max_worker_processes

# 设置每个 Gather 节点的最大并行 worker 数
# 根据业务类型调整，分析型业务可适当调高

# 设置并行维护操作的最大 worker 数
# 建议保留一定资源给维护操作
```

<strong>关键约束检查</strong>：
确保 `max_parallel_workers_per_gather` + `max_parallel_maintenance_workers` <= `max_parallel_workers` <= `max_worker_processes`。逻辑成立。

### 第三步：应用配置并验证

对于 `max_worker_processes`，需要重启数据库生效：

```bash
# 重启数据库服务
sys_ctl restart -D $KINGBASE_DATA
```

对于 `max_parallel_workers` 及其子参数，可以动态生效：

```sql
-- 动态修改并行参数
-- 请根据实际评估值设置
ALTER SYSTEM SET max_parallel_workers = <value>;
ALTER SYSTEM SET max_parallel_workers_per_gather = <value>;
ALTER SYSTEM SET max_parallel_maintenance_workers = <value>;

-- 重新加载配置
SELECT sys_reload_conf();
```

### 第四步：验证并行是否生效

使用 `EXPLAIN (ANALYZE, BUFFERS)` 来查看查询计划，确认并行 Worker 是否被实际使用。

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*)
FROM large_table
WHERE create_time > '2023-01-01';
```

在输出结果中，寻找 `Gather` 或 `Gather Merge` 节点，并查看其 `Workers Planned` 和 `Workers Launched` 字段。

*   如果 `Workers Launched` 为 0，说明并行未启用，需检查 `enable_parallel` 相关开关或数据量是否未达到 `min_parallel_table_scan_size` 阈值。
*   如果 `Workers Launched` 小于 `Workers Planned`，说明受限于 `max_parallel_workers` 或其他资源，未能启动足够的 Worker。

### 第五步：监控与迭代

调优不是一劳永逸的。建议结合金仓数据库的智能运维体系（如 KES OPS 或 KEMCC），监控 CPU 使用率和查询耗时。

*   <strong>如果 CPU 使用率长期低于预期</strong>：尝试提高 `max_parallel_workers` 和 `max_parallel_workers_per_gather`。
*   <strong>如果 CPU 使用率飙升且查询延迟增加</strong>：可能 Worker 过多导致上下文切换开销过大，需适当降低参数值。

## 结语

`max_parallel_workers` 的调优核心在于<strong>平衡</strong>：在充分利用多核算力与避免资源争用之间找到最佳平衡点。通过理解金仓数据库的并行架构层级，结合业务负载特征进行动态调整，你可以让 KingbaseES V9 在高性能数据处理场景中发挥出应有的实力。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体参数设置需结合版本规格、硬件配置及业务负载进行验证。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
