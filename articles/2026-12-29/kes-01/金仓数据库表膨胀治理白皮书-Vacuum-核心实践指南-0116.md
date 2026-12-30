# 金仓数据库表膨胀治理白皮书：Vacuum 核心实践指南

![文章示意图](https://ewidget.top/media/1239242e2be73c9108f3a795.png)

数据库膨胀是关系型数据库在长期运行中不可避免的技术挑战，其核心在于数据库引擎对事务隔离机制的实现方式。在 KingbaseES 数据库中，这一机制主要基于多版本并发控制（MVCC）。与 Oracle 或 MySQL 等利用独立回滚段（Undo Tablespace）存储历史版本不同，KingbaseES 将过去的 MVCC 版本与当前数据存放在同一张表中。这种设计在提升读写性能的同时，也带来了存储空间的“虚高”现象——即表文件物理体积持续增长，但有效数据量并未同步增加。这种现象被称为“表膨胀”。

对于正在进行数据库选型评估的技术决策者而言，理解并治理表膨胀不仅是运维层面的维护任务，更是保障系统长期稳定运行的关键。如果表膨胀得不到及时治理，将直接导致索引扫描效率下降、查询计划器生成次优执行计划，甚至引发严重的 I/O 争用和长事务阻塞。本文将深入剖析 KingbaseES 中 Vacuum 机制的核心原理，系统分析膨胀成因，并提供基于生产环境实测的治理最佳实践。

## 研究背景：MVCC 机制下的膨胀挑战

KingbaseES 兼容 PostgreSQL 生态与语法，其核心事务模型遵循 SQL 标准中的 MVCC 机制。在该机制下，当用户执行 `UPDATE` 或 `DELETE` 操作时，被修改或删除的元组（Tuple）并不会在物理上立即从磁盘文件中移除。相反，这些元组会被标记为“死亡”或“废弃”，但其物理空间依然保留在表中，直到下一次 `VACUUM` 命令被执行。

这种设计的主要目的是保证事务的隔离性。在多用户并发场景下，如果删除操作立即物理移除数据，其他正在读取该数据的事务可能会看到不一致的状态，或者在读取过程中遇到数据突然消失的情况。因此，KingbaseES 允许“死亡元组”继续存在，直到确认没有任何活跃事务需要访问这些历史版本后，才由 `VACUUM` 进程进行回收。

然而，这种机制在实践中带来了显著的挑战。特别是在频繁进行更新（Update-heavy）或大量删除的业务场景中，死亡元组的堆积速度往往远超正常增长。如果不进行周期性的清理，表文件体积会迅速膨胀，导致以下问题：

1.  <strong>扫描性能下降</strong>：全表扫描或索引扫描时，数据库引擎需要遍历更多的无效元组，导致 I/O 吞吐量增加，查询响应时间延长。
2.  <strong>索引膨胀</strong>：索引中也会包含指向死亡元组的指针，导致索引体积增大，缓存命中率降低。
3.  <strong>事务 ID 回卷风险</strong>：长期不回收可能导致事务 ID 耗尽，触发严重的系统级故障。

因此，合理配置和使用 `VACUUM` 命令，成为 DBA 和技术决策者必须掌握的核心技能。

## 现状分析：KingbaseES 膨胀的主要成因

在 KingbaseES 的生产环境中，表膨胀并非单一因素导致，而是由自动清理机制的触发阈值、系统资源瓶颈以及特定的业务架构共同作用的结果。通过分析多个典型案例，我们可以识别出以下主要成因。

### 自动清理（Autovacuum）的触发延迟

KingbaseES 内置了 `autovacuum` 守护进程，旨在自动化执行垃圾回收。然而，其触发机制基于统计阈值，而非实时清理。根据 KingbaseES 的参数配置，默认情况下，只有当表中的死亡元组数量超过以下阈值时，才会触发自动清理：

阈值 = autovacuum_vacuum\_threshold + autovacuum_vacuum\_scale\_factor × reltuples

其中，`autovacuum_vacuum_threshold` 默认为 50，`autovacuum_vacuum_scale_factor` 默认为 0.2。这意味着，当死亡元组数量达到表中存活元组数量的 20% 时，`autovacuum` 才会启动。

<strong>表 1：KingbaseES 默认 Autovacuum 参数与膨胀风险</strong>

| 参数名称 | 默认值 | 含义 | 潜在风险 |
| :--- | :--- | :--- | :--- |
| `autovacuum_vacuum_threshold` | 50 | 基础阈值 | 小表在少量更新后可能频繁触发，大表则容忍度高 |
| `autovacuum_vacuum_scale_factor` | 0.2 | 比例因子 | 当表很大时，允许 20% 的死亡元组存在，可能导致物理膨胀显著 |
| `autovacuum_max_workers` | 3 | 并发工作进程数 | 默认仅 3 个进程，面对海量小表或大表时易出现队列等待 |

在实际场景中，如果业务表非常大（例如数十亿行），20% 的死亡元组可能意味着数 GB 甚至数十 GB 的无效数据堆积。此外，如果 `autovacuum` 进程因资源限制（如 `autovacuum_work_mem` 设置过低或 IO 繁忙）而处理缓慢，死亡元组的清理速度将远低于生成速度，导致表体积持续膨胀。

### 长事务阻塞 Vacuum Freeze

KingbaseES 中的 `VACUUM` 不仅负责回收空间，还负责执行 `Freeze` 操作，即更新元组的状态标志位，以防止事务 ID 回卷。然而，这一过程受到“最老活跃事务”的限制。

如果在数据库中存在长事务（Long-running Transaction），该事务启动时看到的“快照”之前的所有元组版本，都不能被清理。例如，在某案例中，表 `t1` 上存在一个未提交的事务，而表 `t2` 上的 `VACUUM FREEZE` 操作试图清理 `t1` 事务启动之前产生的历史版本。由于 `t1` 事务未释放，`t2` 的 `VACUUM FREEZE` 进程必须等待，导致 `t2` 表无法完成冻结，进而引发潜在的膨胀和事务 ID 风险。

### 分区表与全局索引的并发冲突

在大规模数据仓库或日志系统中，分区表是常见架构。然而，当分区表包含全局分区索引（Global Partitioned Index）时，`VACUUM` 操作会面临特殊的挑战。

实测数据显示，当对多个子分区同时执行 `VACUUM` 时，由于全局索引的全局唯一性，`VACUUM` 进程在清理索引时会产生互斥锁竞争。具体表现为 `ERROR: multiple active vacuums for index`。这种冲突会导致 `VACUUM` 失败或长时间等待，使得死亡元组无法及时回收，加剧分区表的膨胀。

## 核心发现：Vacuum 机制与治理策略

基于 KingbaseES 的架构特性和生产案例，我们总结出以下核心发现。这些发现不仅解释了膨胀的根源，也指明了治理的方向。

### 简单 VACUUM 与 VACUUM FULL 的本质区别

KingbaseES 提供了两种主要的清理方式，其底层机制和影响截然不同。

1.  <strong>普通 VACUUM</strong>：
    *   <strong>机制</strong>：仅回收死亡元组占用的空间，将其标记为“可重用”。
    *   <strong>锁机制</strong>：无需排他锁，可以与表的普通读写操作并行执行。
    *   <strong>空间释放</strong>：默认情况下，回收的空间<strong>不会</strong>归还给操作系统，而是保留在表文件中供后续插入使用。
    *   <strong>适用场景</strong>：日常维护，高频更新表的常规清理。

2.  <strong>VACUUM FULL</strong>：
    *   <strong>机制</strong>：将整个表的内容重写到一个新的磁盘文件中，丢弃所有死亡元组。
    *   <strong>锁机制</strong>：需要获取排他锁（Exclusive Lock），在清理期间阻塞所有读写操作。
    *   <strong>空间释放</strong>：将未使用的空间完全归还给操作系统，显著减小物理文件大小。
    *   <strong>适用场景</strong>：删除或更新了表中绝大部分行（如超过 50%），且允许业务停机的特殊维护窗口。

<strong>表 2：VACUUM 模式对比分析</strong>

| 特性 | 普通 VACUUM | VACUUM FULL |
| :--- | :--- | :--- |
| <strong>空间回收</strong> | 表内复用，不归还 OS | 物理重写，归还 OS |
| <strong>锁粒度</strong> | 轻量级，支持并发读写 | 排他锁，阻塞所有操作 |
| <strong>执行速度</strong> | 较快 | 较慢，I/O 压力大 |
| <strong>对查询计划影响</strong> | 需配合 ANALYZE 更新统计信息 | 同样需 ANALYZE，但物理结构改变显著 |
| <strong>推荐频率</strong> | 高（日常自动） | 低（仅特殊情况） |

### 基于代价的清理延迟与 IO 优化

在高并发生产环境中，`VACUUM` 产生的大量 I/O 流量可能会挤占业务查询的资源，导致性能抖动。KingbaseES 提供了“基于代价的清理延迟”特性，允许 `autovacuum` 进程在检测到系统负载过高时，自动降低清理频率或暂停清理，从而平衡维护任务与业务查询的资源竞争。

### 分区表膨胀的特定处理路径

针对包含全局索引的分区表，直接对子分区并发执行 `VACUUM` 会导致索引锁冲突。有效的治理路径是：
1.  首先对<strong>主分区表</strong>执行 `VACUUM`，这会触发所有子分区的清理且避免全局索引的并发冲突。
2.  若需精细控制或跳过索引清理以加速过程，可使用 `INDEX_CLEANUP` 参数。例如，执行 `VACUUM (INDEX_CLEANUP false) table_name`，跳过索引清理，待表清理完成后，再单独重建或清理索引。

## 趋势预判：自动化与精细化治理

随着数据量的指数级增长和事务复杂度的提升，传统的“人工监控 + 手动清理”模式已难以满足需求。未来的表膨胀治理将呈现以下趋势：

1.  <strong>参数动态自适应</strong>：KingbaseES 正在不断优化 `autovacuum` 的启发式算法，使其能根据表的实际更新频率和死亡元组增长率，动态调整 `scale_factor` 和 `threshold`，减少人工干预。
2.  <strong>I/O 隔离与优先级调度</strong>：通过更精细的资源组（Resource Group）管理，将 `VACUUM` 的 I/O 优先级限制在低优先级队列，确保业务查询的 I/O 带宽不被清理任务抢占。
3.  <strong>可视化与预测性维护</strong>：结合 `pg_stat_all_tables` 等系统视图，建立基于时间序列的膨胀率预测模型。在表膨胀达到阈值前，提前触发清理或优化业务逻辑，从“被动治理”转向“主动预防”。

## 建议框架：可操作的治理最佳实践

为帮助技术决策者构建健壮的数据库治理体系，我们提出以下分层建议框架。

### 1. 监控与诊断层

建立常态化的膨胀监控机制是治理的第一步。建议定期查询系统视图，识别高膨胀率对象。

```sql
SELECT
  schemaname || '.' || relname AS table_name,
  n_dead_tup,
  n_live_tup,
  round(n_dead_tup * 100.0 / (n_live_tup + n_dead_tup), 2) AS dead_tup_ratio
FROM
  pg_stat_all_tables
WHERE
  n_live_tup > 10000 -- 过滤小表噪音
ORDER BY
  dead_tup_ratio DESC
LIMIT 10;
```

*   <strong>关注指标</strong>：`dead_tup_ratio`（死亡元组占比）。当该值超过 20%-30% 时，表明 `autovacuum` 可能滞后或失效。
*   <strong>长事务检测</strong>：定期查询 `sys_stat_activity`，识别运行时间超过阈值（如 1 小时）且状态为 `idle in transaction` 的会话，及时沟通应用团队优化事务逻辑。

### 2. 配置优化层

根据业务特征调整 `autovacuum` 参数，避免“一刀切”的默认配置。

*   <strong>调整 Scale Factor</strong>：对于更新极其频繁的核心表，建议在表级别或数据库级别降低 `autovacuum_vacuum_scale_factor`（例如从 0.2 降至 0.1 或 0.05），以更频繁地触发清理。
*   <strong>增加 Worker 数量</strong>：如果数据库中包含大量小表或需要并行清理的大表，可适当增加 `autovacuum_max_workers`。但需注意，每个 Worker 都会消耗内存和 I/O 资源，建议结合 `autovacuum_work_mem` 综合评估，避免 IO 过载。

### 3. 执行与维护层

*   <strong>避免 VACUUM FULL 滥用</strong>：除非确需释放磁盘空间且能接受停机，否则严禁在生产高峰期使用 `VACUUM FULL`。优先使用普通 `VACUUM` 配合 `ANALYZE`。
*   <strong>分区表特殊处理</strong>：对于带有全局索引的分区表，禁止并发清理子分区。应定期执行主表级的 `VACUUM`，或在维护窗口使用 `INDEX_CLEANUP false` 跳过索引清理，随后手动重建索引。
*   <strong>应用层优化</strong>：最根本的治理在于减少死亡元组的产生。建议应用端优化批量更新逻辑，避免“读-改-写”模式下的无效更新；对于确需删除的历史数据，考虑使用归档+物理删除或分区交换（Partition Exchange）等更高效的机制。

## 结语

KingbaseES 中的表膨胀是 MVCC 机制带来的固有特性，而非系统缺陷。通过深入理解 `VACUUM` 的核心原理，区分普通清理与全表重建的适用场景，并结合自动化监控与精细化参数调优，技术决策者可以有效控制膨胀风险，保障数据库的高性能与高可用性。治理表膨胀不仅是一项运维任务，更是数据库架构设计与应用开发协同优化的重要环节。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
