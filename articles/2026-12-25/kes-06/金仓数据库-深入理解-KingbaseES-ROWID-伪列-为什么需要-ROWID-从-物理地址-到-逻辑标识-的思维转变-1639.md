# 金仓数据库｜深入理解 KingbaseES ROWID 伪列：为什么需要 ROWID？从“物理地址”到“逻辑标识”的思维转变

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0f0acdae-11ef-4d22-86d5-f89efcdfd8c8.webp)


在处理从 Oracle 迁移至 KingbaseES 的项目中，你是否遇到过这样的困惑：原本依赖物理地址快速定位数据的 SQL 语句，在迁移后突然失效或性能骤降？

在 Oracle 中，`ROWID` 就像是每一行数据的“物理门牌号”，它能让人直接跳过索引，瞬间找到数据。而在 KingbaseES 中，这种机制被重新定义为一种“逻辑唯一标识”。这种从“物理直达”到“逻辑寻址”的转变，往往是开发者在迁移初期最容易踩坑的地方。

本文将深入解析 KingbaseES 中 `ROWID` 伪列的设计原理、实现机制以及在迁移场景下的最佳实践。

## 为什么需要 ROWID？从“物理地址”到“逻辑标识”的思维转变

在传统的数据库认知中，我们习惯认为数据存储在磁盘的某个具体物理块上。Oracle 的 `ROWID` 正是这种思维的产物，它直接记录了数据文件的编号、块号和行号。这就像去图书馆借书，管理员直接告诉你：“书在 A 区 3 排 5 层第 2 本”，你不用查目录，直接跑过去就能拿到。

然而，在现代关系型数据库，尤其是遵循 SQL 标准的 KingbaseES 中，数据的物理存储位置可能会因为维护操作（如 VACUUM、索引重建、数据压缩）而发生变化。如果依然使用物理地址作为主键或唯一标识，一旦数据位置变动，原有的引用就会断裂，导致严重的数据一致性错误。

因此，KingbaseES 引入了 `ROWID` 伪列，但它不再是物理地址，而是一种<strong>逻辑上的唯一标识</strong>。

你可以把它想象成图书馆的“借阅序列号”。无论书被挪到哪个书架，只要它还在库里，这个序列号是固定且唯一的。通过序列号，系统总能找到那本书，而无需关心它此刻躺在哪个架子上。这种设计解耦了“数据是谁”和“数据在哪”，为数据库的高可用、分布式扩展以及数据迁移提供了坚实的基础。

在 Oracle 兼容模式下，KingbaseES 完美复刻了这一概念，使得原有依赖 `ROWID` 的应用代码能够平滑过渡，无需进行大量的底层重构。

## ROWID 伪列的技术原理与内部结构

要真正理解 KingbaseES 的 `ROWID`，我们需要揭开它神秘的面纱，看看它在数据库内部是如何存储和管理的。

### 1. 逻辑唯一标识，而非物理指针

在 KingbaseES 中，`ROWID` 是系统自动为每张表生成的一种隐含列。它不是物理存储在表中的独立字段，而是通过特殊的查询接口暴露出来的逻辑值。

当你查询 `SELECT rowid FROM table_name` 时，你获得的是一串由系统生成的编码。这串编码在数据库内部采用了紧凑的存储方案，实际占用的物理空间非常小。这种紧凑的存储设计，意味着即使在大表中频繁使用 `ROWID` 进行过滤，也不会带来显著的存储开销。

### 2. 内部复合结构：事务、版本与序列

这串编码并非随机生成，它内部包含了一个复合结构，用于精确定位数据版本。根据金仓数据库的技术规范，`ROWID` 是一种系统生成的唯一逻辑标识，其内部结构主要包含以下关键信息：

*   <strong>事务回卷次数</strong>：标识数据在事务中的稳定性。
*   <strong>事务 ID (XID)</strong>：标识数据插入或修改时所属的事务。
*   <strong>事务内元组计数</strong>：标识在当前事务中，该行数据是第几个被插入或修改的。

这种结构使得 `ROWID` 具有<strong>单调递增</strong>的特性。原则上，后插入的数据，其 `ROWID` 值要大于先插入的数据。这一特性对于某些依赖顺序的业务逻辑至关重要。

### 3. 与 PostgreSQL CTID 的本质区别

很多熟悉 PostgreSQL 生态的开发者会问：KingbaseES 不是有 `ctid` 吗？为什么还需要 `ROWID`？

这是一个常见的误区。`ctid` 确实是物理行标识，但在 KingbaseES 基于 MVCC（多版本并发控制）的实现机制下，`UPDATE` 操作会产生新的元组版本，导致 `ctid` 发生变化。这意味着 `ctid` 是不稳定的，不能长期作为业务主键或缓存键使用。

相比之下，KingbaseES 的 `ROWID` 是<strong>稳定</strong>的。除非发生跨分区的特殊更新操作，否则 `ROWID` 在正常业务生命周期内保持不变。它通过内部机制屏蔽了 MVCC 带来的版本变化，为上层应用提供了一个持久、稳定的逻辑标识。

### 4. 索引优化与查询加速

为了提升基于 `ROWID` 的查询性能，KingbaseES 在开启 `ROWID` 功能时，会在内部利用该隐含列进行定位。

这意味着，当你使用 `WHERE rowid = ...` 或 `ORDER BY rowid` 时，数据库引擎可以直接利用内部机制进行快速定位。此外，建议在实际应用中，结合主键或业务索引来进一步优化查询性能。

## 在 KingbaseES 中如何启用与管理 ROWID

在 KingbaseES V9 中，启用和管理 `ROWID` 非常灵活，支持全局参数控制和单表级别配置，满足不同场景的需求。

### 1. 全局启用：default_with_rowid 参数

如果你希望系统上所有新创建的表都自动包含 `ROWID`，可以通过设置 GUC 参数 `default_with_rowid` 来实现。

```sql
-- 开启全局 ROWID 支持
SET default_with_rowid = on;
```

开启后，当你执行 `CREATE TABLE` 时，KingbaseES 会自动在表的首列创建一个类型为 `ROWID` 的隐含列。此时，`ROWID` 的优先级高于 `default_with_oids`（如果两者同时开启，`ROWID` 生效，`OID` 失效）。

### 2. 单表控制：建表与修改

对于特定业务表，你可以在建表时通过 `WITH` 子句显式指定：

```sql
-- 建表时指定 ROWID
CREATE TABLE t_rowid (
    id INT,
    name VARCHAR(50)
) WITH ROWID;
```

对于已经存在的表，也可以通过 `ALTER TABLE` 动态添加 `ROWID`，无需重建表：

```sql
-- 为已有表增加 ROWID
ALTER TABLE t_existing SET WITH ROWID;
```

这种灵活性使得在迁移过程中，可以逐步对关键表启用 `ROWID`，降低一次性改造的风险。

### 3. 使用限制与注意事项

尽管 `ROWID` 功能强大，但在使用时仍需注意以下边界：

*   <strong>只读伪列</strong>：`ROWID` 是系统生成的，<strong>不支持</strong>插入、更新或删除其值。你只能查询它，不能修改它。
*   <strong>运算符限制</strong>：`ROWID` 仅支持关系运算符（`=`、`!=`、`>`、`>=`、`<`、`<=`）。不支持与其他数值进行加减乘除等算术运算。
*   <strong>排序与分组</strong>：支持在 `ORDER BY` 和 `GROUP BY` 中使用，这得益于其单调递增的逻辑特性。
*   <strong>存储过程兼容</strong>：在 PL/SQL 存储过程中，可以通过 `1`、`2` 等位置参数引用 `ROWID`，保持与 Oracle 语法的一致性。

## 迁移实践：从 Oracle 到 KingbaseES 的 ROWID 平滑过渡

在“去 O”或异构数据库迁移项目中，`ROWID` 的处理往往是难点之一。许多 Oracle 应用通过 `ROWID` 进行性能优化或唯一性校验，迁移到 KingbaseES 时，如果处理不当，可能导致性能回退或逻辑错误。

### 场景一：使用 ROWID 进行快速更新

在 Oracle 中，开发者常通过 `ROWID` 进行 `UPDATE` 或 `DELETE`，以绕过索引扫描，直接定位数据。

<strong>在 KingbaseES 中，你可以直接使用 `ROWID` 进行定位更新：</strong>

```sql
-- 在 KingbaseES 中，可以直接使用 ROWID 伪列进行条件过滤
UPDATE target_table
SET status = 'processed'
WHERE rowid IN (
    SELECT rowid
    FROM source_table
    WHERE create_time > '2023-01-01'
);
```

在特定场景下，这种查询方式可提供较好的定位性能。

### 场景二：游标中的 CURRENT OF 模拟

在 Oracle 的 PL/SQL 中，`CURRENT OF` 子句允许你在游标遍历过程中，直接更新或删除当前行，而无需再次查询。KingbaseES 通过 `ROWID` 伪列模拟了这一功能。

<strong>实现思路：</strong>
在 `FOR UPDATE` 游标中，将每一行的 `rowid` 赋值到一个变量中。在后续的 `UPDATE` 或 `DELETE` 语句中，使用该 `rowid` 变量作为定位条件。

```sql
DECLARE
    CURSOR c1 IS SELECT * FROM employees FOR UPDATE;
    v_emp_rowid ROWID;
    emp_rec employees%ROWTYPE;
BEGIN
    OPEN c1;
    LOOP
        FETCH c1 INTO emp_rec;
        EXIT WHEN c1%NOTFOUND;

        -- 获取当前行的 ROWID
        v_emp_rowid := emp_rec.ROWID; -- 假设 ROWID 是隐含列，需通过查询获取或映射

        -- 使用 ROWID 进行当前行更新
        UPDATE employees
        SET salary = salary * 1.1
        WHERE rowid = v_emp_rowid;

        COMMIT; -- 注意：提交会解锁行，需谨慎处理并发
    END LOOP;
    CLOSE c1;
END;
```

> <strong>注意</strong>：在 `FOR UPDATE` 游标中，行在被获取时即被锁定。提交或回滚后，锁释放。由于 KingbaseES 的 `ROWID` 是逻辑标识，它不持有物理锁，因此在使用 `ROWID` 模拟 `CURRENT OF` 时，必须确保在事务提交前，没有其他事务修改了同一行数据，否则可能导致数据覆盖。建议在实际生产环境中，结合 `SELECT ... FOR UPDATE` 和事务控制来保证一致性。

### 场景三：迁移工具中的 ROWID 处理

在使用金仓异构数据同步软件 <strong>Kingbase DTS</strong> 进行实时同步时，`ROWID` 的处理也需特别注意。

Kingbase DTS 基于日志的增量同步机制，能够捕捉源库（如 Oracle）的 `ROWID` 变化，并在目标库（KingbaseES）中通过逻辑映射保持一致性。由于 KingbaseES 的 `ROWID` 是自动生成的逻辑标识，Kingbase DTS 在同步过程中会自动处理这些隐含列的映射，确保数据在迁移后的可追溯性和唯一性。

对于迁移评估，金仓迁移评估工具可以自动扫描源库中依赖 `ROWID` 的 SQL 语句，评估其对目标库 `ROWID` 功能的兼容性，并给出改造建议。

## 结语

KingbaseES 的 `ROWID` 伪列，不仅是对 Oracle 兼容性的简单复刻，更是数据库内核在逻辑唯一标识、MVCC 兼容性与查询性能之间取得的精妙平衡。它让开发者在享受逻辑标识稳定性的同时，无需担心物理存储变化带来的风险。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件、参数配置及版本特性请以金仓数据库官方发布文档为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
