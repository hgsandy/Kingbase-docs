# 金仓数据库 Btree 索引创建指南

![文章示意图](https://ewidget.top/media/4af07b04de62a68b1181520a.png)

你是否有过这样的经历：明明给数据库表加了索引，查询却慢得像蜗牛爬？或者，你精心设计了索引，却发现 SQL 执行计划里依然跳过了它，不得不进行全表扫描？

在数据库性能优化的世界里，索引就像是图书目录。如果目录编写得不够精准，或者你使用的查询方式与目录的索引结构不匹配，哪怕目录再厚，你也无法快速找到那本书。对于 KingbaseES 数据库管理员和开发者而言，理解 B-tree 索引的本质及其在 LIKE 模糊查询中的特殊“脾气”，是解决慢查询的第一道关卡。

## 为什么 B-tree 是你的默认首选？

在 KingbaseES 中，当你执行 `CREATE INDEX` 命令时，系统默认创建的索引类型就是 B-tree。这并不是随意的选择，而是因为 B-tree 索引是数据库中最通用、最稳健的数据结构。

你可以把 B-tree 想象成一本按拼音顺序排列的字典。它的核心优势在于<strong>排序</strong>。B-tree 索引会将表项以特定的顺序（默认是升序）存储。这种有序性不仅支持精确的等值查询（`=`），更是范围查询（`<`, `<=`, `>`, `>=`）和排序操作（`ORDER BY`）的加速器。

在 KingbaseES 中，B-tree 索引支持几乎所有常见的数据类型。无论是数字、日期还是字符串，只要你需要进行大小比较或范围查找，B-tree 都是最稳妥的选择。与其他索引类型（如 Hash 索引仅支持等值查询，或 GiST/SP-GiST 等复杂结构）相比，B-tree 在大多数通用场景下都能提供可预测且高效的性能。

然而，很多开发者在使用 B-tree 时，往往只关注了它的“等值”能力，而忽略了它在“前缀匹配”中的独特价值，尤其是在处理 LIKE 模糊查询时。

## B-tree 与 LIKE 模糊查询的“相爱相杀”

许多开发者有一个误区：认为索引对模糊查询（LIKE）完全无效。事实上，B-tree 索引对 LIKE 查询的支持是有严格条件的。

当你在 SQL 中使用 LIKE 表达式时，B-tree 索引的表现取决于通配符 `%` 的位置：

1.  <strong>前缀匹配（支持）</strong>：如果模式以常量开头，例如 `name LIKE 'Jason%'`，B-tree 索引可以有效利用。优化器会将这种查询转换为范围扫描，利用索引的有序性快速定位到以 "Jason" 开头的区域，从而避免全表扫描。
2.  <strong>精确匹配（支持）</strong>：如果模式不包含通配符，例如 `name LIKE 'Jason'`，优化器会将其直接优化为等值查询 `name = 'Jason'`，此时 B-tree 索引的效率极高。
3.  <strong>后缀匹配（不支持）</strong>：如果模式以通配符开头，例如 `name LIKE '%son'`，B-tree 索引<strong>无法使用</strong>。因为 B-tree 是按顺序存储的，它无法快速找到以 "son" 结尾但前缀未知的记录。
4.  <strong>中间匹配（不支持）</strong>：如果模式在中间包含通配符，例如 `name LIKE 'J%son'`，B-tree 索引同样<strong>无法使用</strong>。

这种限制源于 B-tree 的物理结构特性。B-tree 只能高效处理“大于、等于、小于”这类基于顺序的操作。一旦查询条件破坏了前缀的连续性，索引的有序优势便荡然无存。

在 KingbaseES 中，你可以通过 `EXPLAIN ANALYZE` 命令来验证这一点。例如，创建一个名为 `idx_like_test` 的 B-tree 索引后，执行 `SELECT * FROM table WHERE col LIKE 'abc%'`，你会看到执行计划中出现了 `Index Scan`；而执行 `SELECT * FROM table WHERE col LIKE '%abc'` 时，执行计划则会回退到 `Seq Scan`（全表扫描）。

## 深入原理：如何创建“聪明”的 B-tree 索引？

理解了基本原理后，我们需要深入 KingbaseES 的索引创建机制。B-tree 索引不仅仅是创建一个“是/否”的标志，它包含了许多可以定制的选项，这些选项能直接影响查询性能。

### 1. 排序顺序的掌控

默认情况下，B-tree 索引以升序（ASC）存储数据，并将 NULL 值放在最后。但在某些特定场景下，你可能需要降序排列或调整 NULL 值的位置。

KingbaseES 允许你在创建索引时指定排序规则：
*   <strong>ASC / DESC</strong>：指定升序或降序。
*   <strong>NULLS FIRST / NULLS LAST</strong>：控制 NULL 值在排序中的位置。

例如，如果你有一个查询经常按某列降序排列，并且希望 NULL 值排在非空值之后，你可以这样创建索引：

```sql
CREATE INDEX test3_desc_index ON test3 (id DESC NULLS LAST);
```

这种细粒度的控制，使得索引能够完美契合查询的 `ORDER BY` 子句，从而避免数据库在查询执行时进行额外的内存排序（Sort）操作，显著提升性能。

### 2. 智能索引建议：sys_qualstats 插件

在实际生产环境中，手动判断哪些列需要创建索引是一项挑战。KingbaseES 提供了强大的扩展插件 `sys_qualstats`，其中的视图可以帮助 DBA 发现“缺失的索引”。

该插件会分析查询历史，找出那些被频繁查询但尚未建立索引的列组合，并给出索引类型的建议。

```sql
SELECT * FROM sys_qualstats_indexes;
```

返回结果中包含了 `relid`（表名）、`attnames`（建议索引的列）、`possible_types`（适合的索引类型，如 btree, hash, brin 等）以及 `execution_count`（执行次数）。

例如，如果结果显示某表 `t1` 的 `{id}` 列执行了 6 次查询，且建议类型为 `btree`，这就明确提示你需要为该列创建 btree 索引。更进一步，相关视图甚至可以直接生成可执行的 `CREATE INDEX` DDL 语句，极大降低了索引优化的门槛。

## 实践应用：KingbaseES 中的索引最佳实践

在 KingbaseES 的生产环境中，创建 B-tree 索引不仅仅是执行一条 SQL，它涉及从设计到监控的完整闭环。

### 1. 命名规范与可读性

索引的名字虽然可以自由选择，但建议采用有意义的命名规范，如 `idx_table_column`。这不仅有助于团队协作，也方便在后续的慢查询分析中快速定位索引。

### 2. 结合分区表使用

在大规模数据场景中，KingbaseES 支持分区表（Partitioning）。在分区表上创建索引时，索引默认为局部索引。

在 KingbaseES 的 `kdb_partman` 等分区管理工具的使用场景中，索引往往随分区自动创建。例如，在按 ID 范围分区的表中，每个分区都会独立维护一个 B-tree 索引，确保查询能精确下推到特定分区，避免跨分区扫描。

### 3. 迁移与兼容性考量

对于从其他数据库迁移到 KingbaseES 的项目，索引的创建策略需要特别注意兼容性。

*   <strong>Oracle 迁移</strong>：Oracle 中的 B-tree 索引概念与 KingbaseES 高度一致。迁移时，使用金仓数据同步软件（Kingbase FlySync）可以自动迁移索引结构。但需注意，Oracle 中的一些高级索引特性（如位图索引）在 KingbaseES 中可能需要转换为 B-tree 或其他类型，并在迁移后通过 `sys_qualstats` 验证性能。
*   <strong>PostgreSQL 生态兼容</strong>：由于 KingbaseES 兼容 PostgreSQL 生态与语法，其索引创建语法与 PG 几乎一致。对于 PG 用户而言，迁移过程平滑，索引创建命令无需修改即可直接在 KingbaseES 中运行。

### 4. 监控与调优

索引创建后，工作并未结束。你需要通过 KingbaseES 的性能监控工具（如 KES OPS 或内置的系统视图）持续监控索引的使用率。

如果一个 B-tree 索引从未被使用（即 `idx_scan` 为 0），它可能会拖慢 `INSERT`、`UPDATE` 和 `DELETE` 的性能，因为数据库需要在每次写操作时维护索引结构。此时，应评估该索引是否真的必要，或者是否可以通过调整查询逻辑来利用现有的其他索引。

## 结语

B-tree 索引是 KingbaseES 中性能优化的基石，理解其排序特性和对 LIKE 前缀匹配的支持，是写出高效 SQL 的关键。通过合理创建索引、善用 `sys_qualstats` 进行智能诊断，并结合 KingbaseES 的高可用架构与信创适配能力，你可以构建出既快速又稳定的数据库应用。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
