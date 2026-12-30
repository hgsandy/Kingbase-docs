# SQL Server迁移至金仓数据库：序列操作指南

你是否曾经历过这样令人头疼的时刻：在迁移数据库时，表里的数据完美复制过来了，但新系统的“自增主键”却乱套了？明明 SQL Server 里的 `IDENTITY` 字段跑得稳如泰山，一旦切换到新的数据库平台，原本依赖序列生成的订单号、流水号竟然开始重复或断号。这种“数据对了，业务却错了”的尴尬，往往是迁移项目中最大的隐患。

更糟糕的是，当你发现应用逻辑中硬编码了 SQL Server 特有的序列获取方式，或者存储过程里写死了 `SCOPE_IDENTITY()` 时，手动逐行修改代码不仅效率低下，还极易引入新的 Bug。对于技术管理者而言，这不仅是代码层面的重构，更是对项目进度和系统稳定性的严峻挑战。那么，如何优雅地跨越这道技术鸿沟，确保业务连续性不受影响？

## 迁移中的“隐形炸弹”：序列差异的本质

在 SQL Server 的世界里，序列（Sequence）和自增列（Identity）是生成唯一标识符的两大支柱。但如果你习惯了 SQL Server 的 `IDENTITY` 属性，直接将其等同于金仓数据库中的概念，往往会导致误解。

简单来说，SQL Server 的 `IDENTITY` 是绑定在<strong>列（Column）</strong>上的属性。它就像是一个贴在桌子上的标签，只有这张桌子（表）的特定那一列（字段）能享受自动递增的便利。你很难脱离这张表，单独去操作这个“自增值”，除非通过特定的函数如 `IDENT_CURRENT` 或 `@@IDENTITY` 去查询。

而在金仓数据库（KingbaseES）中，序列（Sequence）是一个独立的<strong>数据库对象</strong>。它就像是一个独立的“号码生成器”或“计数器”，不依附于任何特定的表。你可以让表 A 使用这个生成器，也可以让表 B 使用同一个生成器（虽然通常不建议这样做，因为容易冲突）。这种架构上的差异，意味着迁移不仅仅是数据搬运，更是逻辑对象的重构。

以金仓数据库为例，其序列实现方案完全遵循 SQL 标准，同时也深度兼容 Oracle 和 PostgreSQL 的生态习惯。这意味着，当你从 SQL Server 迁移时，你面对的不仅仅是字段类型的映射，而是对象关系模型的转换。理解这一点，是避免迁移后出现“主键冲突”或“序列不同步”的前提。

## 从 Identity 到 Sequence：核心概念的转换

要解决这个问题，我们需要先理清两种机制的本质区别。

在 SQL Server 中，当你创建一个自增列时，数据库引擎会在后台默默维护一个计数器。每插入一行，计数器自动加一。这个过程对用户是透明的，你只需要在 `INSERT` 语句中忽略该列即可。

但在金仓数据库中，序列是一个显式的对象。你需要先 `CREATE SEQUENCE`，然后在插入数据时，通过 `NEXTVAL('seq_name')` 显式调用它。或者，在创建表时，通过 `DEFAULT NEXTVAL('seq_name')` 将其绑定到列上。

这种差异带来的最大挑战在于<strong>“当前值”的同步</strong>。

在 SQL Server 中，`IDENTITY` 的当前值通常与表中最大 ID 保持一致，或者由 `DBCC CHECKIDENT` 手动重置。但在金仓数据库中，序列是独立存在的。如果你从 SQL Server 迁移了数据，金仓数据库中的序列并不会自动知道 SQL Server 表里最大的 ID 是多少。

<strong>这就好比：</strong> SQL Server 的自增列像一个“自动售货机”，每次出货后内部机械结构自动前进一格；而金仓的序列像一个“手动计数器”，你需要告诉它当前已经数到了多少，它才会从下一个数开始报号。

如果迁移后不校准序列，新插入的数据可能会产生重复的主键，或者导致序列值远大于表中实际存在的最大 ID，造成序列值的“浪费”（虽然不影响功能，但在审计和监控时会造成困惑）。

## 深度解析：迁移策略与同步机制

从技术原理层面看，解决这个问题的核心在于<strong>“数据迁移”</strong>与<strong>“对象迁移”</strong>的解耦与重组。

迁移过程通常分为离线迁移和在线迁移。无论哪种方式，底层的数据传输只是将 SQL Server 中的 `IDENTITY` 列数据原样复制到金仓数据库的对应表中。此时，金仓数据库中的序列（如果存在）是全新的，或者根本不存在。

关键在于：<strong>如何让金仓的序列“认识”迁移过来的数据？</strong>

在 KingbaseES 中，迁移工具（如 KDTS）在迁移表结构时，会将 SQL Server 的 `IDENTITY` 列映射为金仓的普通列，或者映射为带有 `DEFAULT` 值的列。对于序列值的同步，通常建议结合人工校验以确保准确性。迁移工具协助完成结构映射，但序列初始值的设定需依据实际数据情况进行调整。

如果希望保留自增特性，迁移工具通常会执行以下步骤：
1.  <strong>对象转换</strong>：将 SQL Server 的 `IDENTITY` 定义转换为金仓的 `SEQUENCE` 对象。
2.  <strong>绑定关系</strong>：将列的默认值设置为 `NEXTVAL('sequence_name')`。
3.  <strong>值同步</strong>：这是最关键的一步。迁移工具需要扫描目标表中该列的最大值，并执行 `ALTER SEQUENCE sequence_name RESTART WITH max_value + 1`。

如果不进行第 3 步，新插入的数据将会从序列的初始值（通常是 1）开始，导致主键冲突。

此外，SQL Server 中 `IDENTITY` 的“种子（Seed）”和“增量（Step）”概念，在金仓序列中对应为 `START WITH` 和 `INCREMENT BY`。这种映射关系是线性的，但实现方式从“隐式”变成了“显式”。

## 实践应用：KingbaseES 中的序列迁移最佳实践

在实际项目中，我们建议采用“工具辅助 + 人工校验”的双重保障机制。

### 1. 使用 KDTS 进行结构迁移

电科金仓提供的 KingbaseES 数据迁移工具（KDTS）支持 SQL Server 到 KingbaseES 的异构迁移。在迁移过程中，KDTS 会自动识别 SQL Server 的 `IDENTITY` 列，并生成对应的金仓序列对象。

在 KingbaseES 中，你可以通过以下方式验证迁移结果：

```sql
-- 检查序列是否创建成功
SELECT * FROM pg_class WHERE relname = 'your_sequence_name';

-- 检查序列与表的绑定关系
SELECT pg_get_expr(d.adbin, d.adrelid) AS default_expr
FROM pg_attrdef d
JOIN pg_attribute a ON d.adrelid = a.attrelid AND d.adnum = a.attnum
WHERE a.attrelid = 'your_table_name'::regclass AND a.attname = 'id_column_name';
```

### 2. 手动校准序列值（关键步骤）

即使使用了自动化工具，对于核心业务表，<strong>强烈建议</strong>在迁移完成后，手动执行一次序列值校准。这能确保序列的起始值严格大于表中现有的最大 ID。

假设你将 SQL Server 表 `Orders` 迁移到了金仓，其中 `OrderID` 是自增主键。迁移完成后，执行以下 SQL：

```sql
-- 1. 找到表中最大的 OrderID
SELECT MAX(OrderID) INTO max_id FROM Orders;

-- 2. 重置序列，使其从 max_id + 1 开始
-- 假设序列名为 Orders_OrderID_seq
SELECT setval('Orders_OrderID_seq', COALESCE(max_id, 0), true);
```

这段代码的作用是：
*   `MAX(OrderID)`：获取迁移数据的最大值。
*   `COALESCE(max_id, 0)`：防止表为空时 `max_id` 为 NULL 导致错误。
*   `setval(..., true)`：将序列的“最后使用值”设置为 `max_id`，并将“已调用”标志设为 `true`。这意味着下一次调用 `NEXTVAL` 时，将返回 `max_id + 1`。

### 3. 处理复杂场景：存储过程与触发器

如果你的应用大量依赖 SQL Server 的 `SCOPE_IDENTITY()` 或 `OUTPUT` 子句获取新插入 ID，在金仓中需要进行代码适配。

*   <strong>SQL Server</strong>: `INSERT INTO Table (Col) VALUES (Val); SELECT SCOPE_IDENTITY();`
*   <strong>金仓数据库</strong>: 可以使用 `RETURNING` 子句，或者在 PL/SQL 块中使用序列。

例如，在 KingbaseES 中，你可以这样重构插入逻辑：

```sql
-- 方法一：使用 RETURNING 获取新 ID
INSERT INTO Orders (CustomerName) VALUES ('Test') RETURNING OrderID;

-- 方法二：在 PL/SQL 中显式调用序列
DECLARE
    new_id INTEGER;
BEGIN
    SELECT NEXTVAL('Orders_OrderID_seq') INTO new_id;
    INSERT INTO Orders (OrderID, CustomerName) VALUES (new_id, 'Test');
END;
```

### 4. 验证与测试

迁移完成后，务必进行以下测试：
1.  <strong>插入测试</strong>：执行一次插入操作，检查返回的 ID 是否大于迁移前的最大 ID。
2.  <strong>并发测试</strong>：在高并发插入场景下，检查序列是否产生重复值（正常情况下不会，但需验证绑定是否正确）。
3.  <strong>应用联调</strong>：确保应用程序中获取 ID 的逻辑在金仓中运行正常。

## 结语

SQL Server 迁移至金仓数据库，序列操作的核心在于理解“隐式自增”与“显式序列”的架构差异，并通过工具自动化与手动校准相结合的方式，确保序列值与数据最大值严格同步。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件、版本兼容性及功能细节，请以电科金仓（原人大金仓）官方发布的最新文档和规格说明为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
