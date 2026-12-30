# 金仓数据库如何查看索引？一条SQL命令讲透金仓怎么查 index 表

你在维护金仓数据库时，是否遇到过这样的困惑：明明给某个高频查询字段建了索引，但执行计划里却显示走了全表扫描？或者，当你发现数据库运行一段时间后，磁盘空间莫名减少，你想排查是不是某个表上的索引膨胀或重复索引占用了大量空间？

这类问题在数据库运维中非常常见。索引是数据库性能的“双刃剑”，设计得当能极大加速查询，但管理不善（如冗余索引、无效索引、空间浪费）也会拖慢系统。在金仓数据库中，理解索引的本质并掌握高效的查看手段，是 DBA 和开发者的基本功。该核心 SQL 适用于金仓数据库主流版本。今天，我们就通过一条核心 SQL 命令，讲透金仓数据库如何精准查看索引信息。

## 为什么你需要掌握查看索引的“透视眼”？

想象一下，你正在驾驶一辆赛车（数据库），引擎（CPU）和轮胎（IO）都调校到了极致，但车身却堆满了不必要的货物（冗余索引）。这时候，再好的引擎也跑不出成绩。

索引的本质，是数据库在数据之外构建的一张“目录表”。它通过特定的数据结构（如 B+树、Hash 等），让数据库无需遍历整张表就能快速定位数据。然而，这张“目录”并非越多越好。

在实际项目中，我们经常遇到以下场景：
- <strong>性能瓶颈排查</strong>：查询变慢，需要确认是否命中了索引，或者是否因为索引失效导致全表扫描。
- <strong>空间优化</strong>：数据库磁盘告急，需要找出占用空间最大的索引，评估是否可以重建或清理。
- <strong>健康检查</strong>：系统运行一段时间后，是否存在“死索引”（从未被使用过的索引）或“无效索引”（创建失败或损坏的索引）。

如果仅凭经验猜测，往往效率低下。金仓数据库提供了丰富的系统视图和工具，让你能像拥有“透视眼”一样，清晰看到每一个索引的状态、大小和使用情况。

## 核心 SQL：一条命令看清索引全貌

在金仓数据库中，查询 `sys_index` 和 `sys_class` 系统表是查看索引信息的常用且有效的方式之一。

以下这条 SQL 命令，能一次性告诉你：表名、索引名、是否唯一、表大小、索引大小以及总大小。

```sql
SELECT CONCAT(n.nspname,'.', c.relname) AS table,
       i.relname AS index_name,
       x.indisunique AS is_unique,
       sys_size_pretty(sys_relation_size(x.indrelid)) AS table_size,
       sys_size_pretty(sys_relation_size(x.indexrelid)) AS index_size,
       sys_size_pretty(sys_total_relation_size(x.indrelid)) AS total_size
FROM sys_class c
JOIN sys_index x ON c.oid = x.indrelid
JOIN sys_class i ON i.oid = x.indexrelid
LEFT JOIN sys_namespace n ON n.oid = c.relnamespace
WHERE c.relkind = ANY (ARRAY['r', 't']);
```

### 这条 SQL 到底查了什么？

让我们拆解一下这条命令的关键字段，理解其背后的技术含义：

1.  <strong>`sys_class` 与 `sys_index` 的关联</strong>：
    `sys_class` 存储了数据库中所有关系对象（表、索引等）的基本信息，而 `sys_index` 存储了索引的元数据。通过 `c.oid = x.indrelid`（表 OID 匹配）和 `i.oid = x.indexrelid`（索引 OID 匹配），我们将表和它对应的索引关联起来。这就像是将“产品清单”和“产品说明书”配对。

2.  <strong>`sys_size_pretty` 函数</strong>：
    数据库底层存储的大小通常以字节（Byte）为单位，数字巨大且不易读。`sys_size_pretty` 是金仓提供的便捷函数，它会自动将字节转换为 KB、MB、GB 等人类可读的单位。这避免了手动计算带来的错误，让你一眼就能看出哪个索引“胖”得离谱。

3.  <strong>`indisunique` 字段</strong>：
    这个布尔值字段告诉你，该索引是否用于强制唯一性约束。如果为 `true`，说明这是一个唯一索引，任何插入重复值的操作都会被拒绝。这在数据完整性校验中至关重要。

4.  <strong>`relkind` 过滤</strong>：
    `c.relkind = ANY (ARRAY['r', 't'])` 确保了查询结果只包含普通表（'r'）和分区表（'t'），排除了视图、序列等其他对象，使结果更加精准。

### 更简单的替代方案

如果你只需要快速查看当前数据库中有哪些索引，而不需要详细的尺寸信息，可以使用更简洁的方式：

-   <strong>SQL 视图查询</strong>：
    ```sql
    SELECT * FROM pg_indexes;
    ```
    这是 KingbaseES 提供的标准视图，直接暴露了索引的核心元数据，适合脚本化批量检查。

-   <strong>ksql 工具命令</strong>：
    ```sql
    \di
    ```
    在 `ksql` 命令行客户端中，`\di` 命令能快速列出所有索引的名称和所属表。这在交互式调试时非常高效，但无法直接导出到文件进行后续分析。

## 深入分析：索引状态的“隐藏陷阱”

掌握了基础查询后，我们需要深入挖掘那些容易被忽视的“陷阱”。在金仓数据库的运维实践中，以下几种索引状态需要特别关注。

### 1. 重复索引与冗余成本

很多开发者在优化查询时，倾向于“加索引”而不是“改 SQL”。这导致同一张表上出现多个功能重叠的索引。例如，在字段 `a` 上建立了索引，又在 `(a, b)` 上建立了索引。虽然 `(a, b)` 的前缀索引可以替代单独的 `a` 索引，但数据库并不会自动合并它们。

<strong>后果</strong>：
-   <strong>写入性能下降</strong>：每次 `INSERT` 或 `UPDATE`，数据库不仅要更新表数据，还要更新所有相关的索引结构。冗余索引越多，写入开销越大。
-   <strong>查询优化器困惑</strong>：虽然优化器通常会选择最优索引，但在复杂查询中，过多的候选索引会增加优化器的规划时间，甚至偶尔导致次优选择。

<strong>如何发现</strong>：
通过对比 `index_name` 和底层列定义，可以识别前缀冗余。例如，如果存在 `ind_01 ON tmp (a)` 和 `ind_02 ON tmp (a, b)`，那么 `ind_01` 很可能是冗余的（具体取决于查询模式）。在金仓的某些高级诊断工具中，可以通过分析 `pg_stat_user_indexes` 中的 `idx_scan` 次数，找出长期未被扫描的索引，从而判定其冗余性。

### 2. 无效索引（Invalid Index）

在分布式环境或高并发场景下，执行 `CREATE INDEX CONCURRENTLY` 是创建大表索引的最佳实践，因为它不会锁表。但如果创建过程中断（如网络抖动、超时），索引可能处于 `invalid` 状态。

<strong>后果</strong>：
-   <strong>空间浪费</strong>：无效索引依然占用磁盘空间。
-   <strong>查询失效</strong>：优化器会自动跳过无效索引，导致原本应该走索引的查询被迫回退到全表扫描，性能断崖式下跌。

<strong>如何发现</strong>：
使用以下 SQL 可以精准定位所有无效索引：

```sql
SELECT indisvalid, indexrelid::regclass, indrelid::regclass, sys_get_indexdef(indexrelid)
FROM sys_index
WHERE NOT indisvalid;
```

-   <strong>`indisvalid`</strong>：这是关键标志位。`false` 表示索引无效。
-   <strong>`sys_get_indexdef`</strong>：返回创建该索引的原始 DDL 语句。

<strong>处理建议</strong>：
一旦发现有 `invalid` 状态的索引，应立即 `DROP` 掉它，然后根据业务需求重新创建。在金仓数据库中，建议结合 `CREATE INDEX CONCURRENTLY` 使用，并确保在低峰期执行，以减少对业务的影响。

### 3. 表达式索引的性能突破

很多时候，查询条件不是简单的列值匹配，而是对列进行函数处理，如 `WHERE right(phone, 4) = '6688'`。普通的 B+ 树索引无法直接加速这类查询，因为索引存储的是原始值，而非函数计算后的值。

<strong>金仓的解决方案</strong>：
金仓数据库支持<strong>表达式索引</strong>（Expression Index）。你可以在 `RIGHT`、`LOWER`、`DATE` 等常用表达式上建立索引。

<strong>实战效果</strong>：
在某报表查询场景中，针对手机号后四位检索，普通全表扫描耗时较长。建立表达式索引 `idx_orders_phone_suffix` 后，执行计划显示 `Index Scan using idx_orders_phone_suffix`，`Index Cond: (right(phone, 4) = '6688')`，显著降低查询耗时。

<strong>验证方法</strong>：
通过 `EXPLAIN (ANALYZE)` 查看执行计划，确认是否使用了 `Index Scan` 而非 `Seq Scan`。同时，检查 `pg_stat_user_indexes` 中对应索引的 `idx_scan` 值，确保索引被实际命中。

## 实践应用：金仓数据库中的索引管理最佳实践

理解了原理，如何在金仓数据库的日常运维中落地？以下是基于金仓架构特性的几点建议。

### 1. 建立定期的索引健康检查机制

不要等到业务报警了才去查索引。在金仓的运维体系中，建议将索引检查纳入定期巡检脚本。

<strong>操作步骤</strong>：
1.  <strong>空间 Top N 分析</strong>：每周运行一次“占用空间 Top 10 索引”的查询，识别异常膨胀的索引。
    ```sql
    SELECT schemaname, tablename, indexname, sys_size_pretty(sys_relation_size(indexrelid)) as size
    FROM pg_stat_user_indexes
    ORDER BY sys_relation_size(indexrelid) DESC
    LIMIT 10;
    ```
2.  <strong>扫描次数为零的索引</strong>：找出 `idx_scan = 0` 且创建时间超过一定阈值（如 3 个月）的索引，评估是否可以删除。

### 2. 利用金仓运维管控平台进行可视化监控

对于大型项目，手动执行 SQL 不够高效。金仓数据库配套的 <strong>金仓运维管控平台</strong> 提供了可视化的索引监控能力。

-   <strong>索引使用率仪表盘</strong>：该平台可以展示各表索引的扫描次数和大小变化趋势。
-   <strong>慢 SQL 关联分析</strong>：当发现慢查询时，该平台可以直接关联显示该查询使用的索引情况，帮助 DBA 快速定位是否因索引缺失或失效导致。

这种“工具+脚本”的双轨制，既保证了日常操作的灵活性，又提供了宏观监控的稳定性。

### 3. 兼容性场景下的索引迁移注意

在“去 O”或从 Oracle/MySQL 迁移至金仓的过程中，索引的定义往往需要适配。

-   <strong>Oracle 源端</strong>：Oracle 的索引类型丰富（B-Tree, Bitmap, Function-Based 等）。金仓数据库对 Oracle 的 PL/SQL 和存储过程有良好兼容，具体兼容情况请参考官方文档。但在索引层面，部分 Oracle 特有的位图索引在 OLTP 场景下可能不如 B-Tree 高效。迁移时，建议利用金仓数据迁移工具进行迁移评估，分析源库索引的使用频率和选择性，而非盲目全量迁移。
-   <strong>目标端优化</strong>：迁移完成后，在 KingbaseES 中重新运行 `ANALYZE` 命令，更新统计信息，确保优化器能基于最新的数据分布选择最优索引。

### 4. 避免“过度索引”的陷阱

有些开发者认为“索引越多越好”，这是一个误区。

<strong>金仓的建议</strong>：
-   <strong>写多读少的表</strong>：谨慎添加索引。每增加一个索引，写入成本就会增加。
-   <strong>低选择性字段</strong>：如性别、状态标志等只有几个不同值的字段，建立索引往往无效，因为优化器发现全表扫描更便宜时会直接忽略索引。
-   <strong>监控写入延迟</strong>：如果在金仓数据库中发现 `INSERT/UPDATE` 延迟突然增加，首先检查是否近期新增了过多索引。

## 结语

查看索引，不仅仅是执行一条 SQL，更是理解数据库如何组织数据、优化查询的关键窗口。在金仓数据库中，通过 `sys_index` 视图、`ksql` 工具以及金仓运维管控平台，你可以全方位掌握索引的健康状况。记住，<strong>最好的索引不是最多的索引，而是最精准、最高效的索引。</strong>

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
