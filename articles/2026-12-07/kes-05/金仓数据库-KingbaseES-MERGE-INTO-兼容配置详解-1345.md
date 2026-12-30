# 金仓数据库｜KingbaseES MERGE INTO 兼容配置详解

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/cf987bf0-538e-4e90-9b9f-d79bf65d799d.webp)


在处理海量数据同步或实时数仓更新时，你是否曾陷入“先查后更”的逻辑泥潭？

想象一下，你正面临这样的场景：每天凌晨，业务系统产生的新订单数据需要汇入中心数据库。如果目标记录已存在，需要更新库存和状态；如果不存在，则需要作为新订单插入。在传统的 SQL 世界里，你不得不编写复杂的 `IF EXISTS ... THEN UPDATE ELSE INSERT` 逻辑，或者先执行 `SELECT` 查询，再根据结果决定执行 `UPDATE` 还是 `INSERT`。

这种写法不仅代码冗长，而且存在严重的并发安全隐患。在高并发场景下，两个事务可能同时发现记录不存在，从而都执行了插入操作，导致主键冲突。为了解决这个问题，很多开发者不得不引入分布式锁，或者将逻辑上移至应用层，这不仅增加了架构复杂度，还引入了额外的网络开销和延迟。

那么，有没有一种方式，能让数据库在一次扫描中，智能地决定是更新还是插入，并且保证原子性？

## 从“查改分离”到“原子合并”：MERGE 带来的范式转变

MERGE 命令的出现，正是为了解决上述痛点。它的核心逻辑非常直观：根据连接条件，将源数据与目标数据进行比对。匹配上的，执行更新（甚至删除）；匹配不上的，执行插入。

在 KingbaseES 中，MERGE 不仅仅是一个语法糖，它是对底层执行引擎的深度优化。对于 Oracle 迁移用户而言，MERGE 是最具代表性的兼容特性之一。在金仓数据库（原人大金仓）的 Oracle 模式下，MERGE 语法与 Oracle 保持高度一致，这意味着你几乎不需要修改应用代码，就能直接利用这一特性。

对于 MySQL 迁移用户，虽然 MySQL 原生没有 MERGE 语句，但金仓通过内核兼容技术，提供了类似的功能实现，支持 `INSERT ... ON DUPLICATE KEY UPDATE` 等高级语法的平滑过渡。需要注意的是，MySQL 模式下的兼容特性与 Oracle 模式下的 MERGE 语法存在差异，需根据实际模式选择相应的处理方式。

## 深入内核：MERGE 是如何实现“一次扫描”的？

要理解 MERGE 的优势，必须从执行计划层面进行剖析。

传统做法中，`UPDATE` 和 `INSERT` 是两个独立的 DML 操作。如果数据量达到百万级，数据库需要分别扫描索引、锁定记录、生成日志。而 MERGE 命令在执行时，优化器会将其转化为一种特殊的执行算子。

在 KingbaseES 内核中，MERGE 语句的执行流程如下：

1.  <strong>连接评估</strong>：数据库引擎根据 `ON` 子句中的条件，将源表（Source）与目标表（Target）进行连接。
2.  <strong>分支处理</strong>：
    *   对于匹配成功的行，引擎标记为“更新”或“删除”操作。
    *   对于匹配失败的行，引擎标记为“插入”操作。
3.  <strong>原子执行</strong>：在事务提交时，数据库统一执行这些标记的操作。

这种机制的关键在于“一次扫描”。传统方式可能需要多次索引查找，而 MERGE 可以利用哈希连接（Hash Join）或排序合并连接（Merge Join）一次性完成匹配。

以金仓数据库为例，其内核兼容引擎在处理 MERGE 时，会对执行计划进行特殊优化。当源表和目标表都经过索引过滤时，MERGE 能够直接利用索引进行定位，避免全表扫描。示例展示了在 MERGE 中通过 `PARTITION` 关键字指定分区名，实现对特定分区的数据进行 MERGE 操作，进一步缩小扫描范围。

需要注意的是，MERGE 是一个 DML 语句，这意味着它同样遵循 ACID 原则。如果 MERGE 操作中途失败，所有已执行的部分都会通过 ROLLBACK 回滚，保证数据的一致性。

## 实践指南：在 KingbaseES 中高效使用 MERGE

在实际项目中，如何编写高效的 MERGE 语句？我们需要关注语法细节和性能调优。

### 1. 基础语法结构

在 KingbaseES 中，MERGE 的基本语法如下：

```sql
MERGE INTO target_table [AS target_alias]
USING source_table [AS source_alias]
ON (condition)
WHEN MATCHED THEN UPDATE SET ...
WHEN NOT MATCHED THEN INSERT ...;
```

### 2. 实战案例：订单数据同步

假设我们有一个订单表 `orders` 和一个临时数据表 `stg_orders`。我们需要将 `stg_orders` 中的数据合并到 `orders` 中。

```sql
MERGE INTO orders o
USING stg_orders s
ON (o.order_id = s.order_id)
WHEN MATCHED THEN
    UPDATE SET o.status = s.status, o.amount = s.amount
WHEN NOT MATCHED THEN
    INSERT (order_id, customer_id, amount, status)
    VALUES (s.order_id, s.customer_id, s.amount, s.status);
```

在这个例子中，展示了 MERGE 在处理更新逻辑时的基本用法。

### 3. 分区表优化

对于超大规模数据，分区表是常见的选择。金仓数据库支持在 MERGE 中直接指定分区，避免全表扫描。

```sql
MERGE INTO orders PARTITION (p_202310) o
USING stg_orders s
ON (o.order_id = s.order_id)
...
```

通过这种方式，数据库引擎可以跳过其他不相关的分区，显著提升执行效率。

### 4. 权限与约束

使用 MERGE 时，用户需要拥有目标表的 `UPDATE` 和 `INSERT` 权限。如果 `WHEN MATCHED THEN UPDATE` 子句中包含了 `DELETE` 操作，用户还需要拥有 `DELETE` 权限。

此外，MERGE 操作会受到外键约束、唯一性约束等的检查。如果违反约束，整个 MERGE 操作将失败并回滚。

## 兼容性配置：Oracle 与 MySQL 模式的差异

金仓数据库的多模式兼容性是 MERGE 功能发挥价值的关键。

在 <strong>Oracle 模式</strong>下，MERGE 语法与 Oracle 完全一致。你不需要做任何配置，直接迁移 SQL 即可。金仓数据库在 Oracle 模式下，对 PL/SQL 内置包、系统视图、触发器等高级特性提供了高度兼容，确保了应用无感迁移。

在 <strong>MySQL 模式</strong>下，金仓数据库通过初始化参数控制，实现了 MySQL 常用功能的兼容。虽然 MySQL 原生不支持 MERGE，但金仓提供了 `INSERT ... ON DUPLICATE KEY UPDATE` 等替代方案，并在内核层面进行了性能优化。对于熟悉 MySQL 语法的开发者，可以通过配置 `sql_mode` 参数，如 `ONLY_FULL_GROUP_BY`、`ANSI_QUOTES` 等，来适配更严格的 SQL 标准，从而更好地利用金仓的高级特性。

## 结语

MERGE INTO 不仅是一条 SQL 语句，更是一种数据处理的哲学：将“判断”与“执行”合二为一，用数据库的内核能力换取应用的简洁与高效。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
