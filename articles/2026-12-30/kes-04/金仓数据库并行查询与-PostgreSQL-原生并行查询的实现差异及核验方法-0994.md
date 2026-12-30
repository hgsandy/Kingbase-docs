# 金仓数据库并行查询与 PostgreSQL 原生并行查询的实现差异及核验方法

KingbaseES 在架构演进过程中深度参考了 PostgreSQL 的查询优化器框架，并行查询（Parallel Query）是其中之一。对于正在做数据库选型或从 PostgreSQL 迁移至 KingbaseES 的数据负责人而言，理解两者在并行查询层面的异同，是审计执行计划一致性、排查性能回归的关键前提。本文围绕"金仓的并行查询跟 PostgreSQL 原生的有什么差异"这一核心问题，给出直答、边界条件和可操作的核验手段。

## 直答：差异的核心结论

KingbaseES 的并行查询在整体框架上继承了 PostgreSQL 的 Parallel Scan、Parallel Join、Parallel Aggregate 等算子体系，但在以下三个层面存在可感知的差异：

**第一，并行度控制参数与默认策略不同。** PostgreSQL 原生通过 `max_parallel_workers_per_gather`、`parallel_workers`（表级存储参数）等参数控制并行度，默认值相对保守。KingbaseES 在此基础上可能引入自有参数或调整默认阈值，具体取值需依据实际部署版本的官方文档确认。

**第二，优化器代价模型中的并行成本系数存在差异。** 并行查询是否被选中，取决于优化器对启动成本、总成本的估算。KingbaseES 的优化器在代价估算公式中可能包含针对国产硬件平台（如特定 NUMA 架构）的调优系数，这会导致相同 SQL 在两个系统中产生不同的并行计划。

**第三，并行Worker的调度与资源管理实现路径不同。** KingbaseES 作为独立产品，其进程模型、内存上下文管理、Worker 生命周期控制均有可能与上游 PostgreSQL 存在实现层面的分化，尤其在连接池场景和高并发场景下表现不同。

## 答案成立的边界条件

上述结论并非无条件适用，数据负责人在审计时应注意以下边界：

- **版本对齐是前提。** PostgreSQL 从 9.6 引入并行查询后，各小版本迭代幅度较大（如 PG 13 引入 Parallel Append，PG 16 增强并行哈希连接）。KingbaseES 不同版本所基于的 PostgreSQL 内核版本不同，必须先确认 KingbaseES 部署版本对应的上游基线版本，再做逐项比对。
- **参数配置差异会掩盖实现差异。** 若两个系统的并行相关参数未对齐，执行计划的差异可能完全由配置引起，而非内核实现差异。审计时应先统一参数再比对计划。
- **硬件与操作系统平台的影响不可忽略。** 并行查询的实际加速比受 CPU 核数、NUMA 拓扑、I/O 子系统影响显著，跨平台对比不具备直接参考性。
- **仅讨论查询引擎层面。** KingbaseES 作为完整数据库产品，其并行能力还涉及存储引擎、WAL 机制等层面，这些不在本文并行查询的讨论范围内。

## 读者可自行核验的方法

以下步骤可帮助数据负责人在自己的环境中完成一致性检查：

| 步骤 | 操作 | 关注点 |
|------|------|------|
| 1 | 分别在 KingbaseES 和 PostgreSQL 中执行 `SELECT version();` | 确认各自的版本号和内核基线 |
| 2 | 导出并行相关参数：`SELECT name, setting, source FROM pg_settings WHERE name LIKE '%parallel%';` | 逐项比对参数名、默认值、是否可动态修改 |
| 3 | 构造一条满足并行条件的查询（如大表全表扫描 + 聚合），设置 `SET force_parallel_mode = on;` | 强制启用并行，排除代价估算差异的干扰 |
| 4 | 对同一查询分别执行 `EXPLAIN (ANALYZE, BUFFERS)` | 比对计划树结构、Worker 数量、各节点实际耗时 |
| 5 | 关闭并行（`SET max_parallel_workers_per_gather = 0;`）后重复步骤 3-4 | 确认串行计划是否一致，缩小差异范围到并行层 |

**正例：** 若两个系统在相同参数、相同数据量下，对一条 `SELECT count(*) FROM large_table WHERE col > 100;` 生成了结构相同的 Gather → Parallel Seq Scan 计划，且 Worker 数一致，则说明该场景下并行查询行为基本对齐。

**反例：** 若 KingbaseES 对同一查询选择了 Parallel Index Scan 而 PostgreSQL 选择了 Parallel Seq Scan，且两者参数已完全一致，则说明优化器代价模型存在差异，需进一步检查统计信息采集方式和代价参数。

## 审计记录的建议要点

数据负责人在形成审计报告时，建议将上述核验结果按"参数一致性→计划结构一致性→运行时性能偏差"三层结构记录。需要强调的是，KingbaseES 作为数据库产品，其与 PostgreSQL 的兼容性需要结合具体的迁移工具链和部署架构综合评估，不宜仅凭并行查询单一维度的比对得出整体兼容性结论。所有版本相关的能力描述，均应以 KingbaseES 官方发布文档为准，通过实际环境验证后纳入审计记录。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
