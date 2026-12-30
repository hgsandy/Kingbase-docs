# 金仓数据库 KES ROWID 伪列实战：高效定位物理记录

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1718ae98-07fa-4038-b56e-24642d26d780.webp)


在数据库的日常维护中，你是否遇到过这样的困境：当需要更新或删除某条特定记录时，传统的业务主键（如身份证号、订单号）可能重复，或者通过范围查询定位到的数据量过大，导致性能瓶颈？尤其是在处理海量数据时，开发者往往只能依赖全表扫描或复杂的索引查找，这不仅消耗大量 CPU 资源，还增加了业务逻辑的复杂度。

对于熟悉 Oracle 数据库的开发者来说，ROWID 是一个老朋友。它像是一张快递单上的“物理坐标”，直接指向硬盘上数据的精确位置。然而，当业务从 Oracle 迁移到兼容 PostgreSQL 生态的金仓 KingbaseES（KES）时，许多开发者发现原有的 `ctid` 机制在 MVCC（多版本并发控制）模型下会随着 Update 操作而改变，导致“物理定位”失效。这不仅是语法兼容的问题，更是底层存储机制差异带来的架构挑战。

本文将深入探讨 KingbaseES V9 中的 ROWID 伪列机制，解析其如何在不牺牲 ACID 特性的前提下，提供类似 Oracle 的高效物理定位能力，帮助你在数据迁移和极致性能优化场景中，找到那条“最快”的记录。

## 为什么你需要“物理坐标”？

在关系型数据库中，我们通常通过逻辑主键（Primary Key）来访问数据。主键保证了业务层面的唯一性，但它与数据的物理存储位置没有必然联系。当数据发生页分裂、页合并或碎片整理时，主键对应的物理地址可能会变。

在 Oracle 中，ROWID 是记录元组（Tuple）物理存储位置的伪列。通过 ROWID，数据库可以跳过索引树，直接通过磁盘地址访问数据，这被称为“表访问by ROWID”，是数据库访问数据最快的方式。

但在 KingbaseES 早期版本中，虽然存在 `ctid` 字段用于标记元组在数据页中的位置，但由于 KingbaseES 基于自主可控内核的 MVCC 机制，每次对行执行 `UPDATE` 操作时，数据库并不会真正覆盖原数据，而是插入一条新记录，并将旧记录标记为废弃。这意味着 `ctid` 在更新后会发生变化。

如果你直接依赖 `ctid` 来定位记录，一旦执行更新，原有的定位就会失效。这在处理大规模数据迁移、增量同步或需要精确定位记录进行审计的场景中，是一个巨大的隐患。

## KES ROWID：逻辑标识与物理定位的统一

为了解决这一痛点，KingbaseES V9 引入了兼容 Oracle 模式的 ROWID 伪列机制。这不仅仅是简单的语法兼容，而是对底层存储和事务管理的一次重要增强。

### 什么是 KES 的 ROWID？

在 KingbaseES 中，ROWID 是一个系统自动管理的隐含列，它为表中的每一行记录提供了一个<strong>逻辑上的唯一标识</strong>。

需要注意的是，KES 的 ROWID 并不等同于 Oracle 中纯粹的物理磁盘地址。它是一种基于事务 ID（XID）和事务内计数器构建的逻辑唯一标识。它由数据库内核自动维护，对用户透明，用户无法直接插入、更新或删除 ROWID 的值。

这种设计巧妙地平衡了“稳定性”与“唯一性”。只要记录未被物理删除（Vacuum 清理前），其 ROWID 在逻辑上是稳定的。即使数据在物理存储上发生了迁移（如表空间重组），KES 的 ROWID 引擎也能通过内部映射保持逻辑标识的一致性，或者在需要时通过索引快速重建定位。

### 核心特性解析

1.  <strong>自动创建与隐含列</strong>：
    开启 ROWID 功能后，系统会自动为表增加一个名为 `ROWID` 的隐含列。该列位于表的首列，类型为 `ROWID`。用户不能显式地向该列插入数据，也不能执行 `UPDATE` 或 `DELETE` 操作来修改 ROWID 的值。

2.  <strong>高性能索引</strong>：
    为了加速基于 ROWID 的查询，KingbaseES 会自动为 ROWID 列创建一个<strong>唯一约束的 B-Tree 索引</strong>。这意味着，当你通过 `WHERE rowid = '...'` 进行查询时，数据库可以直接利用这个索引进行唯一性查找，效率极高，避免了全表扫描。

3.  <strong>数据结构与编码</strong>：
    ROWID 类型的数据在数据库中采用内部复合结构存储。其输入输出采用紧凑的编码格式。

    从存储效率来看，虽然 ROWID 通常以一定长度的字符形式展示，但实际物理存储采用变长方案，占用空间通常为 <strong>4 到 18 个字节</strong>。这种紧凑的存储设计极大地减少了索引体积，提升了缓存命中率。

4.  <strong>与 OIDS 的互斥</strong>：
    在早期版本中，PostgreSQL 兼容层通过 `oid` 系统列提供类似功能。KES 引入了 `default_with_rowid` 参数后，`default_with_oids` 参数将失效。如果两个参数同时设置为 `on`，ROWID 的优先级高于 OIDS。这确保了标识体系的一致性，避免歧义。

## 技术原理：ROWID 是如何工作的？

要真正用好 ROWID，必须理解其背后的生成机制。这与传统物理地址有着本质区别。

### 内部复合结构

KES 的 ROWID 并非简单的文件偏移量。根据官方技术文档，ROWID 的内部复合结构包含以下关键信息：

*   <strong>事务回卷次数</strong>：用于标识事务的生命周期状态。
*   <strong>元组插入时的 XID</strong>：即事务 ID，这是 MVCC 机制的核心。
*   <strong>事务内已插入元组的个数</strong>：用于在事务内部唯一标识该行。

这种设计使得 ROWID 具有<strong>事务关联性</strong>。每次新事务启动时，事务内元组计数器会重置。因此，ROWID 的唯一性是全局逻辑唯一，而非绝对的物理磁盘位置唯一。

### 比较操作符支持

KES 为 ROWID 类型提供了完整的比较运算符支持，包括 `=`, `!=`, `>`, `>=`, `<`, `<=`。

在 `WHERE` 子句中，你可以使用表达式对 ROWID 进行比较。比较逻辑遵循高位优先原则：首先比较高阶的事务回卷次数，然后通过事务 XID 进行逻辑大小比较，最后比较事务内元组计数。这种排序规则保证了 ROWID 在逻辑上的有序性，使得范围查询和排序操作成为可能。

### 创建与管理方式

在 KingbaseES V9 中，你可以通过以下三种方式启用 ROWID：

1.  <strong>全局参数开启</strong>：
    在 `kingbase.conf` 或会话级别设置 `default_with_rowid = on`。此后创建的所有新表都将自动包含 ROWID 列。
    ```sql
    SET default_with_rowid = on;
    CREATE TABLE t_rowid (id INT, name VARCHAR(50));
    -- 此时 t_rowid 表自动拥有 ROWID 隐含列
    ```

2.  <strong>建表时指定</strong>：
    在 `CREATE TABLE` 语句中通过 `WITH` 子句指定。
    ```sql
    CREATE TABLE t_rowid_spec (id INT, name VARCHAR(50)) WITH ROWID;
    ```

3.  <strong>对已有表添加</strong>：
    使用 `ALTER TABLE` 为已存在的表启用 ROWID。
    ```sql
    ALTER TABLE t_existing SET WITH ROWID;
    ```

## 实战应用：在迁移与高性能场景中使用 ROWID

理解原理后，我们来看看在实际项目中，如何巧妙地利用 ROWID 解决具体问题。

### 场景一：Oracle 到 KES 的平滑迁移

对于从 Oracle 迁移到 KingbaseES 的系统，Oracle 代码中大量存在基于 `ROWID` 的优化逻辑，例如：
```sql
-- Oracle 典型代码：利用 ROWID 进行快速更新
UPDATE employees
SET salary = salary * 1.1
WHERE rowid = :bind_var;
```

在 KES 中，由于 ROWID 是逻辑标识而非物理地址，直接替换可能导致语义偏差。但在 KES 兼容模式下，你可以通过以下步骤实现无缝衔接：

1.  <strong>启用兼容模式</strong>：确保目标库开启 Oracle 兼容模式。
2.  <strong>验证 ROWID 存在性</strong>：在迁移前，使用 KES DMS（Kingbase Data Migration System）对源库进行扫描，识别所有使用 `ROWID` 的 SQL 语句。
3.  <strong>代码适配</strong>：
    *   如果原逻辑仅用于<strong>唯一性去重</strong>或<strong>快速定位</strong>，在 KES 中可以直接使用 `ROWID` 伪列，因为 KES 已为其建立了唯一 B-Tree 索引，性能表现优异。
    *   如果原逻辑依赖于 ROWID 的<strong>物理稳定性</strong>（即假设 ROWID 不变），需要审查业务逻辑。在 KES 中，只要记录未被物理删除，逻辑 ROWID 在事务视角下是稳定的。

### 场景二：模拟 CURRENT OF 子句

在 PL/SQL 编程中，`CURRENT OF` 子句常用于游标更新，确保更新的是当前游标指向的那一行。然而，在某些复杂的游标场景下（如未使用 `FOR UPDATE` 锁定），直接获取当前行位置可能较难。

你可以利用 ROWID 伪列来模拟这一行为，实现精确定位：

```sql
-- 在 KingbaseES 中利用 ROWID 模拟精准定位
DECLARE
    v_rowid ROWID;
    CURSOR cur_emp IS
        SELECT employee_id, salary FROM employees;
BEGIN
    OPEN cur_emp;
    LOOP
        FETCH cur_emp INTO v_emp_id, v_salary;
        EXIT WHEN cur_emp%NOTFOUND;

        -- 获取当前行的 ROWID
        SELECT rowid INTO v_rowid
        FROM employees
        WHERE employee_id = v_emp_id; -- 需确保 employee_id 唯一或通过其他条件精确定位

        -- 使用 ROWID 进行更新，避免全表扫描
        UPDATE employees
        SET salary = v_salary * 1.1
        WHERE rowid = v_rowid;
    END LOOP;
    CLOSE cur_emp;
END;
```

通过这种方式，你利用 ROWID 的唯一索引特性，将更新操作从范围扫描优化为唯一索引查找，显著提升了大批量数据处理时的性能。

### 场景三：数据校验与去重

在进行数据迁移或 ETL 过程中，数据一致性校验至关重要。由于 ROWID 是系统自动生成的唯一标识，它可以作为数据行的“指纹”。

*   <strong>唯一性校验</strong>：检查表中是否存在重复的 ROWID（理论上不应存在，因为它是主键）。
*   <strong>同步锚点</strong>：在 Kingbase FlySync（KFS）进行增量同步时，虽然 KFS 主要基于日志（WAL/Redo Log），但在某些自定义校验场景中，可以结合 ROWID 快速定位差异记录，进行二次校验。

## 注意事项与最佳实践

尽管 ROWID 功能强大，但在实际应用中仍需注意以下几点：

1.  <strong>不要直接操作 ROWID</strong>：
    ROWID 是系统隐含列，禁止使用 `INSERT`、`UPDATE` 或 `DELETE` 直接修改其值。任何尝试修改 ROWID 的操作都会导致错误。

2.  <strong>理解逻辑唯一性</strong>：
    虽然 KES 的 ROWID 非常稳定，但它不同于 Oracle 的纯物理 ROWID。在极端情况（如表空间重组、大规模 Vacuum）下，物理位置可能变化，但逻辑 ROWID 保持不变。因此，依赖 ROWID 进行跨实例物理位置映射是不安全的。

3.  <strong>性能考量</strong>：
    虽然 ROWID 索引提升了查询性能，但为每张表都启用 ROWID 会增加一定的存储开销（每行额外增加 4-18 字节）和索引维护成本。对于仅需偶尔访问的小表，评估是否真的需要启用 ROWID。

4.  <strong>版本兼容性</strong>：
    ROWID 功能在 KingbaseES V9 中得到了完善支持。在使用旧版本（如 V8 早期版本）时，请确认具体小版本是否支持 `default_with_rowid` 参数。建议在使用前查阅对应版本的官方文档。

## 结语

KingbaseES 的 ROWID 伪列不仅是对 Oracle 兼容性的深度体现，更是为高性能数据访问提供的一把利器。它通过逻辑唯一标识与高效索引的结合，帮助开发者在 MVCC 模型下依然能享受到“物理定位”般的极速查询体验。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件、参数配置及版本差异请以电科金仓（原人大金仓）官方发布的 KingbaseES V9 产品文档为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
