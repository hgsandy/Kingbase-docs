# 金仓数据库｜电科金仓 KES 兼容 MERGE INTO，一条语句实现增删改

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/377ce91c-b416-4f6f-9eee-31d9b54a3d2a.webp)


电科金仓

你是否曾为了处理源表到目标表的数据同步，在应用层编写过冗长的“先查后更、查无则插”的逻辑代码？

这种逻辑不仅增加了代码的复杂度，还容易在并发场景下引发数据竞争，导致更新丢失或重复插入。在传统的数据库开发中，处理这种“Upsert”场景往往需要多条语句配合，甚至依赖事务和锁机制来保证一致性，开发效率低且难以维护。

KingbaseES 通过支持 `MERGE INTO` 语法，将复杂的增删改逻辑收敛为一条语句。

这不仅是语法的兼容，更是数据集成体验的一次升级，让开发者从繁琐的代码逻辑中解放出来。

## 痛点：传统“Upsert”逻辑的开发陷阱

在数据同步、ETL 加载或应用层数据合并的场景中，我们常遇到一种典型需求：

根据源表数据更新目标表，如果目标表中不存在对应记录，则插入新记录。

如果目标表中存在记录，则根据条件执行更新，甚至在特定条件下执行删除。

在传统开发模式下，DBA 或开发者通常需要编写如下逻辑：

1.  <strong>查询判断</strong>：首先执行 `SELECT` 查询目标表，判断记录是否存在。
2.  <strong>分支处理</strong>：
    - 若存在，执行 `UPDATE` 语句更新字段。
    - 若不存在，执行 `INSERT` 语句插入新记录。
3.  <strong>并发控制</strong>：在高并发场景下，为了防止“检查-插入”之间的时间窗口导致重复插入，往往需要引入行锁或表锁，或者使用 `INSERT ... ON CONFLICT DO UPDATE`（PostgreSQL 风格）等特定方言。

这种模式存在三个显著痛点：

<strong>一是代码冗余</strong>。应用层需要处理查询结果、判断分支、执行 DML，代码行数多，逻辑分散。

<strong>二是性能损耗</strong>。传统方式通常需要两次甚至多次扫描目标表，且多次网络往返增加了延迟。

<strong>三是事务复杂性</strong>。多步操作需要在同一个事务中完成，一旦中途失败，回滚逻辑复杂，且长时间持有锁会影响系统吞吐量。

你是否有过这样的经历：为了一个简单的数据合并功能，在代码里写了上百行判断逻辑，还要小心翼翼处理并发冲突？

## 创新：KingbaseES 中 MERGE INTO 的体验升级

KingbaseES 提供了对 `MERGE INTO` 语法的支持，旨在解决上述痛点。

`MERGE INTO` 是一种标准的 SQL 数据操作语言（DML）命令，它允许根据连接条件对目标表执行插入或修改操作。

其核心优势在于<strong>“一次扫描，多路复用”</strong>。

在传统模式下，`INSERT` 和 `UPDATE` 是分离的操作。而在 KingbaseES 中，`MERGE INTO` 将这两者合并。

数据库引擎在一次全表扫描（或索引扫描）过程中，根据指定的连接条件，自动判断每行数据是匹配成功还是匹配失败。

- <strong>匹配成功</strong>：执行 `UPDATE`（甚至包含条件 `DELETE`）。
- <strong>匹配失败</strong>：执行 `INSERT`。

这种机制不仅简化了 SQL 语句，更在底层执行计划上实现了优化。

通过优化执行计划，减少数据扫描次数，KingbaseES 的 `MERGE` 通常具有更好的性能表现。

### 语法兼容与灵活性

KingbaseES 的 `MERGE INTO` 兼容了主流数据库（如 Oracle）的语法风格，同时也支持部分 PostgreSQL 生态的扩展特性，确保迁移平滑。

基本语法结构如下：

```sql
MERGE INTO [ schema. ] { target_table }
USING { [ schema. ] { source_table } | ( subquery ) }
ON ( condition_expression )
[ WHEN MATCHED THEN
    UPDATE SET column = { expr | DEFAULT }[, ...]
    [ WHERE where_clause ]
    [ DELETE where_clause ] ]
[ WHEN NOT MATCHED THEN
    INSERT [ ( column [, ...] ) ]
    VALUES ( { expr | DEFAULT } [, ...] )
    [ WHERE where_clause ] ]
```

这种结构清晰地表达了“基于源数据，同步到目标”的意图。

你不再需要关心底层的锁竞争和分支判断，只需声明数据关系和动作。

## 体验对比：从“代码逻辑”到“声明式 SQL”

让我们通过一个具体场景，对比使用前后的体验差异。

假设你有一个订单主表 `orders`（目标表）和一个来自上游系统的订单流数据表 `order_stream`（源表）。

你需要根据 `order_stream` 中的数据，更新 `orders` 表中已存在的订单金额，并插入新订单。

### 使用前：应用层繁琐逻辑

在没有 `MERGE INTO` 支持或你选择传统方式时，代码可能长这样：

1.  <strong>Step 1</strong>：遍历 `order_stream` 中的每一行。
2.  <strong>Step 2</strong>：对每一行，执行 `SELECT amount FROM orders WHERE order_id = ?`。
3.  <strong>Step 3</strong>：
    - 如果查到记录，执行 `UPDATE orders SET amount = ? WHERE order_id = ?`。
    - 如果没查到，执行 `INSERT INTO orders (order_id, amount) VALUES (?, ?)`。
4.  <strong>Step 4</strong>：处理每一步可能抛出的异常（如唯一键冲突、死锁）。

<strong>体验痛点</strong>：
- 网络往返次数多，延迟高。
- 代码逻辑复杂，容易出错。
- 难以保证原子性，需要手动管理事务。

### 使用后：KingbaseES 一条语句搞定

在 KingbaseES 中，你可以直接编写如下 SQL：

```sql
MERGE INTO orders tgt
USING order_stream src
ON (tgt.order_id = src.order_id)
WHEN MATCHED THEN
    UPDATE SET tgt.amount = src.amount
    WHERE tgt.status = 'PENDING' -- 可选：只更新特定状态的订单
WHEN NOT MATCHED THEN
    INSERT (order_id, amount, status)
    VALUES (src.order_id, src.amount, 'NEW');
```

<strong>体验提升</strong>：
- <strong>简洁性</strong>：一条 SQL 替代了数十行应用层代码。
- <strong>性能</strong>：数据库引擎优化了执行计划，减少 I/O 和锁竞争。
- <strong>一致性</strong>：整个操作在一个事务原子中完成，要么全成功，要么全回滚。

你甚至可以进一步利用 `MERGE` 的 `DELETE` 能力。

例如，当源数据标记为“删除”时，直接删除目标记录：

```sql
WHEN MATCHED THEN
    UPDATE SET tgt.amount = src.amount
    DELETE WHERE src.is_deleted = 1
```

这种“增删改”一体化的能力，让数据同步逻辑变得异常清晰。

## 用户价值：简化开发，提升性能

`MERGE INTO` 在 KingbaseES 中的兼容，为用户带来了三方面的核心价值。

### 1. 开发效率提升

对于开发者而言，SQL 变得更加声明式。

你只需要关注“数据如何映射”，而不需要关注“如何判断存在与否”。

这降低了学习成本，特别是对于从 Oracle 等支持 `MERGE` 的数据库迁移过来的团队，代码迁移成本极低，几乎只需微调表名和列名。

### 2. 运行时性能优化

如前所述，`MERGE` 在一次扫描中完成所有操作。

对于大数据量的 ETL 场景，这种优化效果尤为明显。

减少了数据库的 CPU 开销和网络 I/O，提升了整体吞吐量。

在大批量数据同步场景下，`MERGE INTO` 相比传统 `INSERT/UPDATE` 组合，可能带来性能优化。

### 3. 数据一致性保障

原子性操作意味着数据状态的强一致性。

在分布式或高并发环境下，避免了“检查-插入”竞态条件导致的数据不一致问题。

这对于金融、电信等对数据准确性要求极高的行业至关重要。

## 结语

数据库技术的演进，始终围绕着“简化开发、提升性能、保障一致”这三个核心目标。

电科金仓 KingbaseES 对 `MERGE INTO` 的兼容，不是简单的语法复制，而是对数据集成场景的深度理解。

它让开发者从繁琐的代码逻辑中解脱出来，专注于业务逻辑本身。

当你下次再面对“增删改”一体化的数据同步需求时，不妨尝试用 `MERGE INTO` 来简化你的 SQL。

你会发现，数据库的每一次进步，都是为了让你工作得更轻松、更自信。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
