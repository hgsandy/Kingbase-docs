# 金仓数据库ROWID伪列：快速定位与删除重复记录

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f5db2367-7a94-4090-a79b-7e604b621095.webp)


在企业管理系统的日常运维中，你或许遇到过这样的尴尬场景：业务报表里同一笔订单出现了两次，或者客户档案里重名的记录让人分不清哪条是最新的。面对这些“重复数据”，你的第一反应是什么？是写复杂的SQL去比对每一列，还是手动一条条删除？

如果是前者，当数据量达到百万级时，查询速度慢得让人抓狂；如果是后者，一旦误删了唯一的有效数据，后果不堪设想。其实，在 <strong>电科金仓（原人大金仓）</strong> 的 KingbaseES 数据库中，有一个被称为“数据身份证”的隐藏工具，能帮你瞬间锁定目标，精准处理重复记录。

它就是 <strong>ROWID</strong> 伪列。今天，我们就来揭开这个“快速定位器”的神秘面纱，看看它是如何让你从繁琐的数据清洗工作中解脱出来的。

### 什么是ROWID？不仅仅是“行号”

很多初学者容易混淆“行号”和“ROWID”。在 KingbaseES 中，ROWID 并非简单的自增序号，它是数据库为了高效访问数据而维护的一种逻辑唯一标识。

你可以把数据库想象成一个巨大的图书馆。普通的查询（如 `SELECT * FROM table`）就像是在目录柜里翻找书名，虽然能找到，但速度受限于索引。而 ROWID 就像是每一本书在书架上的<strong>确切物理坐标</strong>——第几排、第几层、第几本。

在 KingbaseES 中，ROWID 具有以下核心特征：

1.  <strong>唯一标识</strong>：在正常情况下，它唯一标识表中的一行记录。
2.  <strong>访问最快</strong>：通过 ROWID 访问数据，是数据库访问单行记录的最快路径，因为它跳过了常规的索引查找过程，直接定位到数据位置。
3.  <strong>不可修改</strong>：它是一个伪列，意味着你只能查询它，不能对它执行 `INSERT`、`UPDATE` 或 `DELETE` 操作。

需要注意的是，虽然 ROWID 看起来像物理地址，但在 KingbaseES 的 MVCC（多版本并发控制）机制下，更新操作可能会导致元组位置变化。因此，在 Oracle 兼容模式下，KingbaseES 提供的 ROWID 更多是一种<strong>逻辑上的快速定位机制</strong>，而非绝对不变的物理指针。

### 为什么你需要ROWID来清理重复数据？

假设你有一张客户表 `customer_info`，由于系统迁移时的数据导入错误，里面混入了一些重复记录。你希望删除重复项，只保留最新的一条。

如果不使用 ROWID，你可能需要这样写 SQL：

```sql
-- 低效做法：通过所有业务字段比对
DELETE FROM customer_info c1
WHERE EXISTS (
    SELECT 1 FROM customer_info c2
    WHERE c1.name = c2.name
      AND c1.phone = c2.phone
      AND c1.update_time < c2.update_time
);
```

当数据量达到百万级时，这种全表扫描和自连接比对的方式，性能极差，甚至可能导致数据库锁表，影响业务运行。

而利用 ROWID，你可以利用数据库内部生成的唯一标识，结合窗口函数或子查询，快速定位出“多余”的记录。ROWID 在这里充当了<strong>“精准锚点”</strong>的角色。

### 实操指南：三步删除重复记录

在 KingbaseES 中，ROWID 通常作为系统隐含列存在（尤其在 Oracle 兼容模式下）。若需利用 ROWID 进行去重，可直接查询系统隐含的 `rowid` 列，无需执行 `WITH ROWID` 或 `SET WITH ROWID` 等建表/改表操作。

#### 第一步：查询ROWID

启用后，每张表都会自动维护一个隐含的 ROWID 列。你可以通过 `SELECT rowid, * FROM customer_info;` 来查看它。它的格式通常是一串由字母和数字组成的编码，在 Oracle 兼容模式下，它遵循类似的编码格式，可用于快速定位。

#### 第二步：识别重复记录

我们要删除重复记录，首先要知道哪些是重复的。通常，我们根据业务主键（如 `name` 和 `phone`）来判断重复，并保留 `update_time` 最新的那一条。

我们可以使用 `ROW_NUMBER()` 窗口函数，为每组重复数据打上序号，同时关联 ROWID。

```sql
SELECT
    rowid,
    id,
    name,
    phone,
    update_time,
    ROW_NUMBER() OVER(PARTITION BY name, phone ORDER BY update_time DESC) as rn
FROM customer_info;
```

这段查询会生成一个临时视图，其中 `rn=1` 的是我们要保留的最新记录，`rn>1` 的就是需要删除的重复记录。

#### 第三步：精准删除

现在，我们可以利用 ROWID 作为删除的条件。这是 ROWID 威力最大的地方：<strong>它让删除操作变得极其精确且快速。</strong>

```sql
DELETE FROM customer_info
WHERE rowid IN (
    SELECT rowid FROM (
        SELECT
            rowid,
            ROW_NUMBER() OVER(PARTITION BY name, phone ORDER BY update_time DESC) as rn
        FROM customer_info
    ) t
    WHERE t.rn > 1
);
```

<strong>关键点解析：</strong>

1.  <strong>子查询先行</strong>：内部子查询先计算出哪些行的 `rn > 1`。
2.  <strong>ROWID 匹配</strong>：外层 DELETE 语句直接通过 `rowid` 匹配这些重复行。
3.  <strong>性能优势</strong>：利用 ROWID 作为查询条件时，数据库可利用底层物理标识（如CTID）快速定位行，相比全表扫描具有性能优势，但需注意 ROWID 在表重组或 VACUUM 后可能发生变化。

### 注意事项与最佳实践

虽然 ROWID 强大，但在使用时必须注意以下几点，以确保数据安全和系统稳定。

1.  <strong>ROWID 不是主键</strong>
    尽管 ROWID 唯一标识一行，但它<strong>不能</strong>作为表的主键（Primary Key）。因为当记录被删除后，新插入的记录可能会复用旧的 ROWID 空间，或者在某些存储引擎下，ROWID 可能会发生变化（特别是在 Update 操作后）。因此，业务主键（如 ID 或业务编码）才是逻辑一致性的保障。

2.  <strong>事务一致性</strong>
    在执行批量删除时，务必在事务中进行。如果删除过程中发生中断，可以回滚事务，避免数据部分丢失。
    ```sql
    BEGIN;
    -- 执行上述 DELETE 语句
    COMMIT;
    ```

3.  <strong>并发冲突风险</strong>
    在极高并发的场景下，如果两个事务同时尝试删除同一组重复数据，可能会产生锁竞争。建议在生产环境执行此类清理操作时，选择业务低峰期，并加上适当的锁机制（如 `SELECT ... FOR UPDATE` 配合 ROWID 使用，但需注意 KingbaseES 中 FOR UPDATE 游标的使用限制，有时直接用 ROWID 删除更高效）。

4.  <strong>兼容性说明</strong>
    KingbaseES 的 ROWID 在 Oracle 兼容模式下表现最佳，其语法和行为与 Oracle 高度一致。如果你是从 Oracle 迁移到金仓数据库，这段删除重复数据的 SQL 几乎可以无缝迁移，无需大幅修改。这体现了金仓数据库在兼容 PostgreSQL 生态与语法的同时，对传统企业级应用的良好支持。

5.  <strong>不要依赖ROWID进行业务逻辑排序</strong>
    虽然 ROWID 通常按插入顺序生成，具有一定的单调递增性，但<strong>不要</strong>依赖它来进行业务上的时间排序。请使用明确的 `update_time` 或 `created_at` 字段进行排序，以确保业务逻辑的正确性。

### 结语

ROWID 伪列是 KingbaseES 数据库中一个被低估的“利器”。它不是用来存储业务数据的，而是用来<strong>加速访问和精准定位</strong>的。

在处理百万级数据重复、需要极致删除性能的场景下，善用 ROWID，可以让你的 SQL 从“大海捞针”变成“精准制导”。对于从其他数据库迁移至金仓数据库的应用而言，理解并掌握 ROWID 的特性，是优化查询性能、提升数据治理效率的关键一步。

下次再遇到重复数据清理的难题时，不妨试试这个隐藏的“定位器”，你会发现，数据管理其实可以如此简单高效。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
