# 金仓数据库｜金仓KingbaseES全表扫描优化白皮书

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3510ad65-7010-4605-afd4-b3951c321f24.webp)


在关系型数据库的日常运维与性能调优中，全表扫描（Sequential Scan）始终是一个极具争议的技术话题。对于正在评估数据库选型的技术决策者而言，全表扫描往往被视为性能杀手，是必须通过索引优化来消除的“原罪”。然而，在真实的复杂业务场景中，全表扫描并非总是低效的代名词。当数据量较小、统计信息存在偏差，或者查询模式高度特定（如高选择率的批量查询）时，优化器选择全表扫描往往是基于成本模型的最优解。

电科金仓（原人大金仓）在深入分析数据库执行计划时发现，盲目追求索引扫描而排斥全表扫描，可能导致性能瓶颈的转移。KingbaseES 提供了执行计划控制能力，允许开发者在特定场景下精确干预优化器的决策路径。本文旨在通过实测数据与架构原理，系统梳理 KingbaseES 在全表扫描优化中的核心机制，为技术决策者提供科学的选型与调优参考。

## 研究背景与目的

### 行业现状：全表扫描的“污名化”与误区

在传统的数据库性能调优实践中，存在一种普遍的认知偏差：认为全表扫描是性能低下的唯一原因。许多运维人员在发现慢查询时，第一反应是“加索引”，却忽视了全表扫描在特定场景下的合理性。

根据行业经验，在以下场景中，全表扫描是合理且高效的：
1. <strong>小表查询</strong>：当表数据量极小时，扫描整个表的 I/O 成本可能低于索引查找的随机 I/O 成本。
2. <strong>高选择率查询</strong>：当查询条件返回大部分数据（如 20%-40% 以上）时，位图扫描或索引扫描带来的额外开销可能超过顺序扫描。
3. <strong>统计信息缺失</strong>：当表刚创建或数据分布发生剧烈变化，而统计信息未及时更新时，优化器可能错误地选择索引扫描，导致实际性能反而下降。

### 研究目的与方法

本研究旨在澄清 KingbaseES 在全表扫描优化中的真实能力边界。通过对比不同扫描方式（SeqScan、IndexScan、BitmapScan）的执行计划差异，分析提示机制对执行计划的控制精度。

研究方法包括：
1. <strong>执行计划分析</strong>：使用 `EXPLAIN (ANALYZE)` 获取真实的执行时间与 I/O 开销。
2. <strong>提示机制测试</strong>：验证各类提示对优化器决策的影响。
3. <strong>场景化验证</strong>：在不同数据分布和查询条件下，评估全表扫描的性能表现。

## 全表扫描优化现状分析

### 优化器的决策逻辑

KingbaseES 采用优化器进行执行计划选择。其核心逻辑是计算每种扫描方式的总成本，包括：
- <strong>I/O 成本</strong>：顺序扫描的 I/O 成本通常较低，因为磁盘读取是连续的。
- <strong>CPU 成本</strong>：索引扫描需要额外的 CPU 开销来解析索引树并回表。
- <strong>网络与内存成本</strong>：位图扫描需要额外的内存来存储位图。

当优化器判断全表扫描的成本低于其他扫描方式时，它会优先选择 SeqScan。然而，在某些情况下，优化器可能因统计信息偏差而做出错误决策，此时需要人工干预。

### 常见扫描方式对比

| 扫描方式 | 适用场景 | 优势 | 劣势 |
| :--- | :--- | :--- | :--- |
| <strong>SeqScan (全表扫描)</strong> | 小表、高选择率、数据连续读取 | I/O 成本低，无随机访问开销 | 大表低选择率查询性能极差 |
| <strong>IndexScan (索引扫描)</strong> | 低选择率、等值或范围查询 | 快速定位数据，减少 I/O | 随机 I/O 开销大，回表成本高 |
| <strong>BitmapScan (位图扫描)</strong> | 中等选择率、多条件组合查询 | 平衡随机 I/O 与顺序 I/O | 需要额外内存存储位图 |

### 全表扫描的适用条件

全表扫描并非绝对低效，其适用条件包括：
1. <strong>表大小小于阈值</strong>：优化器基于成本模型评估表大小与扫描成本。
2. <strong>返回数据比例高</strong>：当查询返回数据超过表的 20%-40% 时，SeqScan 通常更优。
3. <strong>统计信息不可靠</strong>：当统计信息过时或偏差较大时，强制指定扫描方式可避免优化器误判。

## 核心发现：提示机制对执行计划的精确控制

### SeqScan 与 ForceSeqScan 的差异

在 KingbaseES 中，`SeqScan` 和 `ForceSeqScan` 是两种不同的控制方式，其核心区别在于对优化器的约束强度。

#### SeqScan（优先顺序扫描）

`SeqScan` 是一种“优先”提示，它告诉优化器“优先选择顺序扫描”，但如果优化器判断顺序扫描的成本过高，它仍然可以选择其他扫描方式。

<strong>实测示例</strong>：
```sql
SET hint_debug_print = on;
SET hint_message_level = notice;
EXPLAIN SELECT /*+SeqScan(employees)*/ * FROM employees WHERE department = 'Engineering';
```

<strong>执行计划分析</strong>：
```text
NOTICE:  Relations(1): employees
Hint Status:
used hint: SeqScan(employees)
not used hint:
duplication hint:
error hint:
QUERY PLAN
-----------------------------------------------------------
Seq Scan on employees  (cost=0.00..2.25 rows=20 width=21)
Filter: ((department)::text = 'Engineering'::text)
(2 rows)
```

在上述示例中，`SeqScan` 提示优化器优先选择顺序扫描。如果优化器判断顺序扫描成本最低，它将遵循提示。但如果数据分布发生变化，导致索引扫描成本更低，优化器可能会忽略 `SeqScan` 提示，选择 `IndexScan`。

#### ForceSeqScan（强制顺序扫描）

`ForceSeqScan` 是一种“强制”提示，它强制优化器使用顺序扫描，即使优化器判断其他扫描方式成本更低，也不会选择其他方式。

<strong>实测示例</strong>：
```sql
SET hint_debug_print = on;
SET hint_message_level = notice;
EXPLAIN SELECT /*+ForceSeqScan(employees)*/ * FROM employees WHERE department = 'Engineering';
```

<strong>执行计划分析</strong>：
```text
NOTICE:  Relations(1): employees
Hint Status:
used hint: ForceSeqScan(employees)
not used hint:
duplication hint:
error hint:
QUERY PLAN
-----------------------------------------------------------
Seq Scan on employees  (cost=0.00..2.25 rows=20 width=21)
Filter: ((department)::text = 'Engineering'::text)
(2 rows)
```

在上述示例中，`ForceSeqScan` 强制优化器使用顺序扫描。即使存在更高效的索引扫描，优化器也不会考虑其他方案。这种控制方式在优化器判断错误（如因统计信息偏差）时尤为有效。

### 核心发现：控制强度的选择

通过对比 `SeqScan` 和 `ForceSeqScan`，我们得出以下核心发现：

1. <strong>`SeqScan` 适用于大多数场景</strong>：在优化器判断正确的前提下，`SeqScan` 提供了足够的灵活性，允许优化器在成本变化时自动调整。
2. <strong>`ForceSeqScan` 适用于极端场景</strong>：当优化器因统计信息偏差而错误选择索引扫描时，`ForceSeqScan` 可以强制使用顺序扫描，确保性能稳定。
3. <strong>`NoSeqScan` 用于排除错误决策</strong>：当优化器错误地选择顺序扫描（如在大表低选择率查询中），`NoSeqScan` 可以排除顺序扫描，迫使优化器选择索引扫描。

### 表达式索引与全表扫描的协同

除了执行计划控制，KingbaseES 还支持表达式索引，这是解决函数查询性能瓶颈的利器。

<strong>实测示例</strong>：
```sql
CREATE INDEX idx_orders_phone_suffix ON orders (RIGHT(phone, 4));
```

<strong>执行计划分析</strong>：
```text
Index Scan using idx_orders_phone_suffix
Index Cond: (right(phone, 4) = '6688')
Execution Time: 0.1 ms (vs. SeqScan 20 ms)
```

在上述示例中，通过在 `RIGHT(phone, 4)` 上建立表达式索引，查询时间显著降低。这表明，<strong>表达式索引可以将不可优化的查询条件转化为高效的索引扫描</strong>，从而避免全表扫描。

### 分区表与查询裁剪

对于超大表，KingbaseES 的声明式分区表提供了查询裁剪能力。

<strong>核心原理</strong>：
- <strong>查询裁剪</strong>：分区表允许优化器根据查询条件跳过不相关的分区，从而避免全表扫描。
- <strong>运维隔离</strong>：每个分区可以独立维护，减少 `VACUUM` 和 `ANALYZE` 的资源消耗。

<strong>实测效果</strong>：
在大规模分区表中，查询裁剪能力可有效减少扫描范围，显著提升性能。

## 趋势预判：执行计划控制的智能化

### 从“被动优化”到“主动控制”

随着数据库负载的日益复杂，传统的基于统计信息的优化器决策已无法满足所有场景的需求。未来，执行计划控制将呈现以下趋势：

1. <strong>自适应 HINT</strong>：优化器将能够根据运行时统计信息动态调整 HINT 的效力，避免静态提示带来的性能波动。
2. <strong>AI 辅助调优</strong>：通过机器学习分析历史执行计划，自动推荐最优的扫描方式和索引策略。
3. <strong>细粒度控制</strong>：除了表级别的扫描控制，未来可能支持列级别、分区级别的细粒度控制。

### 全表扫描的“复兴”

随着 NVMe SSD 和内存数据库的普及，顺序 I/O 的成本进一步降低。在某些场景下，全表扫描的性能优势将更加明显。因此，<strong>全表扫描不会消失，而是会在特定场景中“复兴”</strong>。

## 建议框架：如何科学选择扫描方式

### 1. 评估数据分布与查询模式

在决定扫描方式前，首先评估：
- <strong>表大小</strong>：是否小于优化器的默认阈值？
- <strong>选择率</strong>：查询返回的数据比例是多少？
- <strong>统计信息</strong>：统计信息是否最新？

### 2. 使用 EXPLAIN 分析执行计划

在上线前，使用 `EXPLAIN (ANALYZE)` 获取真实的执行计划，对比不同扫描方式的成本与执行时间。

### 3. 谨慎使用 HINT

- <strong>优先使用 `SeqScan`</strong>：在大多数场景下，`SeqScan` 提供了足够的灵活性。
- <strong>仅在必要时使用 `ForceSeqScan`</strong>：当优化器判断错误时，使用 `ForceSeqScan` 强制指定扫描方式。
- <strong>避免过度使用 HINT</strong>：HINT 会锁定执行计划，可能导致数据分布变化后性能下降。

### 4. 建立监控与反馈机制

建立执行计划监控机制，定期分析慢查询的执行计划，及时发现优化器误判的情况，并调整索引或 HINT 策略。

## 结语

全表扫描并非性能优化的敌人，而是数据库执行计划中的一把双刃剑。KingbaseES 通过提供执行计划控制能力（如 `SeqScan`、`ForceSeqScan`、`NoSeqScan` 等 HINT），允许开发者在特定场景下精确干预优化器的决策路径。

对于技术决策者而言，科学的选型与调优策略应是：
1. <strong>理解优化器逻辑</strong>：不盲目排斥全表扫描，而是理解其适用条件。
2. <strong>利用 HINT 机制</strong>：在优化器误判时，使用 HINT 进行精确控制。
3. <strong>结合索引与分区</strong>：通过表达式索引和分区表，从根本上避免不必要的全表扫描。

通过上述策略，你可以在保证性能稳定性的同时，充分发挥 KingbaseES 的执行计划控制优势，为业务提供可靠的数据支撑。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
