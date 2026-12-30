# 金仓数据库执行计划分析：从EXPLAIN到性能调优

你是否有过这样的经历：明明给查询加了索引，SQL 语句跑起来却依然慢如蜗牛？或者在排查系统性能瓶颈时，面对满屏的日志和复杂的统计指标无从下手？

作为数据库内核开发者，我们深知“慢查询”是应用系统中最常见的痛点。很多时候，开发者倾向于盲目增加索引或修改代码，却忽略了数据库内核真正“想”做什么。理解 SQL 的执行计划，就像是拿到了数据库内核的“思维地图”，它能揭示查询是如何被解析、优化并执行的。本文将深入探讨如何利用 KingbaseES 的执行计划分析功能，从表象深入内核，实现精准的 SQL 性能调优。

## 执行计划：数据库的“思维地图”

在数据库的世界里，每一条 SQL 语句在真正执行之前，都会经历一个“规划”阶段。执行计划（Execution Plan）就是这个阶段产生的“蓝图”。它详细描述了数据库引擎将如何访问数据、连接表、排序以及聚合。

### 为什么执行计划至关重要？

执行计划是连接 SQL 语句与物理执行结果的桥梁。你写的 SQL 只是逻辑描述，而执行计划是物理实现。

想象一下，你让一个快递员（数据库内核）去送一份文件（数据）。你只说“送到 A 小区 3 号楼 101 室”（SQL 语句）。快递员可能会选择步行、骑车或者开车，可能会走大路或者抄近道（不同的执行计划）。如果快递员选择了最笨拙的方式（如全表扫描），即使文件很小，送达时间也会很长。

在 KingbaseES V9 中，执行计划分析是 SQL 性能调优的核心手段。它帮助你定位性能问题的根源，比如是否发生了全表扫描、索引是否失效、连接顺序是否最优等。通过分析执行计划，你可以针对性地实施优化手段，而不是盲目猜测。

### EXPLAIN 命令：查看执行计划的最佳方式

在 KingbaseES 中，`EXPLAIN` 命令是查看执行计划最常用且最直接的方式。它的命令格式如下：

```sql
EXPLAIN [option] statement
```

其中，`option` 是可选项，可以组合使用以获取更详细的信息。常见的选项包括：

*   <strong>analyze</strong>：执行命令并显示执行事件（如实际执行时间、行数等）。默认值为 `false`。<strong>注意</strong>：加上 `analyze` 选项会真正执行 SQL 语句。
*   <strong>verbose</strong>：显示附加信息，例如执行计划中每个节点的字段详情。默认值为 `false`。
*   <strong>costs</strong>：显示执行计划的成本估算。默认值为 `true`。
*   <strong>buffers</strong>：展示缓冲区使用情况，包括共享块、本地块和临时读写块。默认值为 `false`，需在启用 `ANALYZE` 后有效。
*   <strong>wal</strong>：展示 WAL 日志压力情况，形式为该语句生成的 WAL 记录条数与字节数。默认值为 `false`，需在启用 `ANALYZE` 后有效。
*   <strong>timing</strong>：显示执行计划的实际时间。默认值为 `true`。
*   <strong>summary</strong>：显示查询级别的汇总信息。默认值为 `true`。
*   <strong>format</strong>：指定执行计划的输出格式，支持 `TEXT`、`XML`、`JSON` 或 `YAML`。默认值为 `TEXT`。

## 深入解析：从成本估算到实际执行

理解执行计划输出，关键在于读懂其中的“成本”和“行为”。

### 成本（Cost）：数据库的“估价”

在执行计划的输出中，你经常会看到 `cost=0.14..8.15` 这样的数字。这里的 `cost` 是查询执行的总代价，通过估计查询执行所需的资源和时间来计算。代价越低，表示查询执行越高效。

这个代价通常分为两部分：
1.  <strong>启动成本（Startup Cost）</strong>：获取第一行数据所需的代价。
2.  <strong>总成本（Total Cost）</strong>：获取所有数据所需的总代价。

数据库优化器会根据统计信息（如表的行数、索引的选择性等）来估算这些成本。优化器的目标就是选择总成本最低的执行计划。

### 实际执行 vs. 计划执行

`EXPLAIN` 和 `EXPLAIN ANALYZE` 有着本质的区别：

*   <strong>EXPLAIN</strong>：系统只生成预期的查询执行计划，<strong>并不实际执行</strong>该语句。这适用于调试和快速查看计划结构，不会改变数据库状态。
*   <strong>EXPLAIN ANALYZE</strong>：系统不仅生成执行计划，还<strong>实际执行</strong>查询，并提供详细的性能数据，包括实际执行时间和行数。

例如，查询一个学生表：

```sql
EXPLAIN SELECT * FROM student WHERE sname='ada';
```

输出可能如下：

```text
Seq Scan on student  (cost=0.00..20.50 rows=4 width=68)
  Filter: (sname = 'ada'::text)
```

这里显示的是全表扫描（Seq Scan），因为 `sname` 字段上没有索引。

如果使用 `EXPLAIN ANALYZE`：

```sql
EXPLAIN ANALYZE SELECT * FROM student WHERE sname='ada';
```

输出将包含实际执行时间：

```text
Seq Scan on student  (cost=0.00..20.50 rows=4 width=68) (actual time=0.006..0.006 rows=0 loops=1)
  Filter: (sname = 'ada'::text)
Planning Time: 0.117 ms
Execution Time: 0.054 ms
```

这里不仅显示了计划，还显示了实际耗时 `0.054 ms`。这对于判断查询是否真的慢至关重要。

<strong>注意</strong>：对于 `INSERT`、`UPDATE`、`DELETE` 等 DML 语句，如果需要使用 `EXPLAIN ANALYZE` 且不希望影响实际数据，可以将其放在事务中并在完成后回滚：

```sql
BEGIN;
EXPLAIN ANALYZE UPDATE student SET ssex=false WHERE sname='ada';
ROLLBACK;
```

## 性能调优实践：以金仓数据库为例

分析执行计划不仅仅是为了看懂输出，更是为了发现问题并解决问题。在 KingbaseES 中，你可以结合多种工具和方法进行调优。

### 1. 索引优化：从全表扫描到索引扫描

最典型的性能问题就是缺乏合适的索引导致全表扫描。

<strong>场景</strong>：在一个包含百万行数据的 `orders` 表中，频繁按 `customer_id` 查询订单。

<strong>问题</strong>：如果没有索引，执行计划会显示 `Seq Scan`，成本极高。

<strong>优化</strong>：创建索引。

```sql
CREATE INDEX idx_orders_customer ON orders(customer_id);
```

再次查看执行计划：

```sql
EXPLAIN SELECT * FROM orders WHERE customer_id = 12345;
```

输出可能变为：

```text
Index Only Scan using idx_orders_customer on orders  (cost=0.29..8.30 rows=1 width=4)
  Index Cond: (customer_id = 12345)
```

这里变成了 `Index Only Scan`（索引仅扫描），成本大幅降低。

<strong>以金仓数据库为例</strong>，其查询优化器基于代价模型，能够自动选择最优执行路径。在 KingbaseES V9 中，优化器支持多种索引类型（如 B-Tree、Hash、GiST、SP-GiST 等），并能根据统计信息动态调整计划。对于复杂查询，优化器还会考虑并行执行（Parallel Query），利用多核 CPU 资源加速查询。

### 2. 缓冲区分析：减少磁盘 I/O

磁盘 I/O 是数据库性能的主要瓶颈之一。通过 `buffers` 选项，你可以分析查询对缓冲区的使用情况。

<strong>命令</strong>：

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM large_table WHERE id > 1000;
```

<strong>输出解读</strong>：

输出会显示 `Shared Hit`、`Shared Read`、`Shared Dirty`、`Shared Written` 等指标。

*   <strong>Shared Hit</strong>：从共享缓冲区中命中的块数。越高越好，说明数据在内存中。
*   <strong>Shared Read</strong>：从磁盘读取的块数。越低越好，说明减少了磁盘 I/O。

<strong>以金仓数据库为例</strong>，KingbaseES 拥有高效的缓冲区管理策略。通过调整 `shared_buffers` 和 `work_mem` 等参数，可以优化缓冲区命中率。例如，增加 `work_mem` 可以让排序和哈希操作在内存中完成，避免临时文件写入磁盘。

<strong>注意</strong>：`work_mem` 是每个排序或哈希操作可用的内存上限量级，不是每个会话或整条查询的固定总内存。一条复杂查询可有多个排序/哈希节点，并发查询及并行 worker 还可能进一步增加总占用。具体行为以对应版本资料为准。

### 3. 使用自动执行计划日志：AUTO_EXPLAIN

在生产环境中，手动分析每一条慢 SQL 是不现实的。KingbaseES 提供了 `AUTO_EXPLAIN` 功能，可以自动记录所有后台 SQL 语句的执行计划。

<strong>配置</strong>：

在 `kingbase.conf` 中启用：

```ini
auto_explain.enable = on
auto_explain.log_min_duration = 1000  # 记录执行时间超过 1000ms 的 SQL 执行计划
auto_explain.log_analyze = on  # 记录实际执行时间
```

这样，当 SQL 执行时间超过阈值时，系统会自动将其执行计划写入日志。运维人员可以定期分析这些日志，发现潜在的慢查询。

<strong>以金仓数据库为例</strong>，KingbaseES 的智能运维体系（KES OPS）提供了可视化管控平台，可以集成 `AUTO_EXPLAIN` 日志，实现慢 SQL 的自动监控和分析。结合性能监控功能，DBA 可以快速定位性能瓶颈。

## 结语

执行计划分析是 SQL 性能调优的“听诊器”，它让你透过现象看本质。从 `EXPLAIN` 的基础使用，到成本估算、缓冲区分析，再到自动日志监控，每一步都旨在帮助你更精准地优化数据库性能。掌握这些技巧，你将不再被慢查询困扰，而是能主动驾驭数据库内核，让数据跑得更快、更稳。

### Q：EXPLAIN 和 EXPLAIN ANALYZE 有什么区别？

A：`EXPLAIN` 只生成执行计划，不实际执行 SQL，速度快，适合调试结构；`EXPLAIN ANALYZE` 会实际执行 SQL 并返回实际执行时间、行数等统计信息，适合性能评估，但会影响数据库状态（除非在事务中回滚）。

### Q：如何优化全表扫描？

A：全表扫描通常是因为缺少索引或索引失效。首先检查 `WHERE` 条件是否有合适的索引；其次，检查统计信息是否过期，可执行 `ANALYZE` 更新统计信息；最后，考虑是否查询数据量过大，是否可以通过分区或归档优化。

### Q：缓冲区命中率低怎么办？

A：缓冲区命中率低意味着频繁发生磁盘 I/O。可以尝试增加 `shared_buffers` 大小，让数据更多驻留内存；检查 `work_mem` 设置，避免排序/哈希操作产生临时文件；优化 SQL 减少返回数据量。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
