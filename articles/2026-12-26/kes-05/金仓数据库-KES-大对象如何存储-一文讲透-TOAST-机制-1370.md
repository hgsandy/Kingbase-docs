# 金仓数据库 KES 大对象如何存储？一文讲透 TOAST 机制

你是否曾遇到过这样的场景：在业务高峰期，数据库的 CPU 使用率突然飙升，而你的应用代码里并没有复杂的计算逻辑？或者，当你尝试插入一段几兆甚至几十兆的文本描述时，数据库报出了“数据行过大”的错误，导致整个事务失败？

在传统的数据库设计中，每一行数据的大小都受到页面大小（Page Size）的严格限制。对于 KingbaseES 而言，这个默认的物理页面大小通常是 8KB。这意味着，如果一行数据中包含了大段的文本（CLOB）或二进制数据（BLOB），且这些数据无法在单页内放下，数据库该如何处理？如果处理不当，不仅会导致写入失败，更会引发严重的性能瓶颈。

这就是数据库内核中一个至关重要却又常被开发者忽视的机制——TOAST（The Oversized-Attribute Storage Technique，超大属性存储技术）。今天，我们就深入金仓 KES 的内核视角，拆解这一“行外存储”机制是如何优雅地解决大对象存储难题的。

## 为什么 8KB 页面成了“紧箍咒”？

要理解 TOAST，首先要理解数据库存储的基本单位——页（Page）。

在 KingbaseES V9 中，数据在文件系统中是以 8KB 为基本单位进行存储的。这个设计源自早期对内存和磁盘 I/O 效率的权衡：页太小会导致元数据开销过大，页太大则会导致读取无用数据过多（即“扇出”效应）。因此，8KB 成为了一个经典的平衡点。

然而，这个平衡点带来了一个硬性约束：<strong>一行数据不能跨页存储</strong>。

想象一下，你有一张用户信息表，其中包含 `user_id`、`username` 和 `bio`（个人简介）三个字段。
- `user_id` 是整数，占用 4 字节。
- `username` 是短文本，占用 50 字节。
- `bio` 是一段长文本。

如果 `bio` 只有 100 字节，加上其他字段，总大小远小于 8KB，那么这行数据可以完美地存放在一个页中。查询时，数据库只需读取这一个页，效率极高。

但是，如果 `bio` 是一段 50KB 的详细履历呢？

50KB 远远超过了 8KB 的页面限制。在传统的数据库设计中，这通常意味着你需要手动将数据拆分存储，或者干脆放弃关系型数据库，转而使用文件存储。这不仅增加了开发复杂度，还破坏了数据的一致性。

金仓 KES 引入了 TOAST 机制，正是为了解决这个“行大小硬上限”的问题。它允许单行数据在逻辑上超过页面限制，而在物理存储上，通过压缩和切片，将多余的数据“溢出”到专门的存储区域。

## TOAST 机制：压缩与行外存储的双剑合璧

TOAST 的全称是 The Oversized-Attribute Storage Technique。它的核心思想非常直观：<strong>当数据太大放不下时，先尝试压缩；如果压缩后还是太大，就切成小块，存到别的地方。</strong>

在金仓 KES 中，TOAST 机制的执行分为两个关键阶段：压缩（Compression）和行外存储（Out-of-line Storage）。

### 第一阶段：智能压缩

当你向表中插入数据时，KingbaseES 会首先检查该字段的存储策略。对于 `TEXT` 或 `VARCHAR` 类型，默认策略通常是 `EXTENDED`。

如果数据大小超过了内部阈值（默认约为 2KB），数据库会尝试对数据进行压缩。压缩算法通常基于 LZ4 或类似的快速压缩算法，旨在以极低的 CPU 开销换取显著的空间节省。

如果压缩后的数据块仍然大于 2KB，进入第二阶段。

### 第二阶段：行外存储（Chunking）

如果压缩后的数据依然庞大，TOAST 会将数据切割成多个固定大小的块（Chunk）。每个块的大小通常略小于 2KB（例如 1988 字节或 1781 字节，具体取决于压缩算法、存储策略和页边距）。

这些切片被存储在一个与原始表关联的 <strong>TOAST 表</strong> 中。TOAST 表是一个由数据库内核自动创建和维护的特殊表，对应用层完全透明。

原始表中的大字段不再直接存储完整数据，而是被替换为一个指向 TOAST 表中对应数据块的指针。当你在查询中访问这个大字段时，数据库内核会自动根据指针，从 TOAST 表中检索出对应的数据块，并在内存中重组还原。

> <strong>技术细节</strong>：在金仓 KES 中，每个表都有自己唯一关联的 TOAST 表。你可以通过系统表 `sys_class` 查看表的 OID 及其对应的 TOAST 表 OID。例如，若表 `tosttest` 的 OID 为 92932，其 TOAST 表的 OID 可能为 92935。

## 四种存储策略：精细控制你的存储空间

金仓 KES 提供了四种 TOAST 存储策略，允许 DBA 根据业务场景进行精细化的性能调优。理解这些策略，是掌握大对象存储的关键。

| 策略 | 全称 | 特性 | 适用场景 |
| :--- | :--- | :--- | :--- |
| <strong>PLAIN</strong> | Plain Storage | 禁止压缩，禁止行外存储 | 固定长度、极小的字段（如 `CHAR(10)`） |
| <strong>EXTENDED</strong> | Extended Storage | 允许压缩，允许行外存储 | <strong>大多数可变长文本（TEXT/VARCHAR）的默认策略</strong> |
| <strong>EXTERNAL</strong> | External Storage | 允许行外存储，禁止压缩 | 极少被压缩的大对象，如图片、二进制流 |
| <strong>MAIN</strong> | Main Storage | 允许压缩，禁止行外存储 | 希望尽量保持在主表，但可接受压缩开销的场景 |

### 策略深度解析

1.  <strong>PLAIN 策略</strong>：
    如果你定义了一个 `CHAR(10)` 的字段，无论存什么，它都占用固定空间。压缩它没有意义，行外存储反而增加索引复杂度。因此，定长小字段通常使用 `PLAIN`。

2.  <strong>EXTENDED 策略（默认推荐）</strong>：
    这是 `TEXT` 类型的默认策略。它平衡了 CPU 和 I/O。先压缩，节省空间；若仍过大，则行外存储，避免主表膨胀。这是大多数 Web 应用、日志记录、内容管理系统的最佳选择。

3.  <strong>EXTERNAL 策略</strong>：
    某些二进制数据（如已经压缩过的图片、视频片段）再次压缩不仅无效，反而浪费 CPU。此时使用 `EXTERNAL` 策略，直接行外存储，跳过压缩步骤。

4.  <strong>MAIN 策略</strong>：
    这是一种折中方案。如果数据压缩后能塞进主表，就留在主表；如果塞不进，才行外存储。这减少了 TOAST 表的 I/O 开销，但可能导致主表碎片化。

> <strong>踩坑提醒</strong>：修改 TOAST 策略（如 `ALTER TABLE ... ALTER COLUMN ... SET STORAGE ...`）<strong>不会影响现有数据的存储方式</strong>。新插入的数据会遵循新策略，但历史数据仍按旧策略存储。如需全面迁移，需重建表。

## 实战演练：在金仓 KES 中处理大对象

让我们通过一个真实的建表和数据插入场景，看看 TOAST 机制是如何工作的。

### 1. 建表与 CLOB 类型

在金仓 PostgreSQL 兼容模式下，处理大文本通常使用 `CLOB` 或 `TEXT` 类型。

```sql
CREATE TABLE clob_table (
    id INT PRIMARY KEY,
    col1 CLOB,
    col2 CLOB,
    col3 CLOB
);
```

在金仓 PostgreSQL 兼容模式下执行上述语句，可以直接成功。金仓的 `CLOB` 底层对应的是 `TEXT` 类型，最大能存储到 1GB（受限于 TOAST 机制和文件系统），足以应对绝大多数业务场景。

### 2. 观察 TOAST 表的自动创建

当我们插入少量数据时，数据可能直接存储在主表中。但当我们插入大数据时，TOAST 表开始发挥作用。

假设我们有一张测试表 `tosttest`，包含 `id` (INT) 和 `name` (TEXT)。

```sql
CREATE TABLE tosttest (
    id INT,
    tad TEXT,
    name TEXT
);
```

查询系统表，查看其关联的 TOAST 表：

```sql
SELECT relname, relfilenode, reltoastrelid
FROM sys_class
WHERE relname = 'tosttest';
```

输出结果会显示 `tosttest` 的 OID 及其对应的 `reltoastrelid`（即 TOAST 表的 OID）。

### 3. 数据插入与行外存储验证

当我们插入一个长度超过 2KB 的 `name` 字段时，数据将被拆分并存储到 TOAST 表中。

```sql
-- 插入一个 327680 字节（约 320KB）的大文本
INSERT INTO tosttest VALUES (1, 'tad', repeat('a', 327680));
```

此时，查询主表，`name` 字段显示正常。但查询 TOAST 表：

```sql
SELECT chunk_id, chunk_seq, length(chunk_data)
FROM pg_toast.pg_toast_<toast_table_oid>;
```

你会发现，这 320KB 的数据被切分成了多个 chunk（例如 2 个 chunk，长度分别为 1988 和 1781 字节，这是因为 `EXTENDED` 策略下先尝试了压缩，再行外存储）。

### 4. 修改存储策略

如果你确定某些大文本不需要压缩（例如已经是 gzip 压缩的数据），可以修改策略：

```sql
ALTER TABLE tosttest ALTER name SET STORAGE EXTERNAL;
```

再次插入数据，你会发现 TOAST 表中不再有压缩后的块，而是直接存储原始数据的切片。

## 性能调优：如何监控 TOAST 的使用？

TOAST 机制虽然透明，但并非没有开销。频繁的压缩解压和跨表 I/O 会影响性能。金仓 KES 提供了完善的监控手段。

### 1. 系统视图监控

金仓 KES 提供了 `pg_stat_all_tables` 等系统视图，用于监控 TOAST 表的 I/O 情况。

关键字段包括：
- `toast_blks_read`: 从该表的 TOAST 表读取的磁盘块数。
- `toast_blks_hit`: 该表的 TOAST 表缓冲区命中数量。
- `tidx_blks_read`: 从 TOAST 表索引读取的磁盘块数。
- `tidx_blks_hit`: TOAST 表索引缓冲区命中数量。

通过计算 `toast_blks_hit / (toast_blks_hit + toast_blks_read)`，你可以得到 TOAST 表的缓存命中率。如果命中率过低，说明 TOAST 数据频繁回磁盘，可能需要增加 `work_mem` 或优化查询，避免全表扫描导致的大对象加载。

### 2. 金仓 KEMCC 可视化监控

在金仓企业级统一管控平台 KEMCC 中，你可以直观地查看“用户表模式命中缓冲区统计”和“用户 TOAST 表模式读取磁盘统计”。

这些图表能帮助你快速定位哪些表的 TOAST I/O 压力最大。例如，如果某张日志表的 `toast_blks_read` 持续高位，可能意味着日志内容过大，建议调整存储策略为 `PLAIN`（如果日志 ID 定长）或应用层归档。

## 实践建议：如何设计大对象存储？

作为数据库内核开发者，我们建议在设计阶段就考虑 TOAST 的影响：

1.  <strong>避免在主表存储超大对象</strong>：如果单个字段超过 1MB，考虑将其拆分或存储到对象存储（如 OSS/S3），数据库中只存引用 ID。
2.  <strong>合理选择存储策略</strong>：不要对所有 `TEXT` 字段使用默认 `EXTENDED`。对于已知不会被压缩的二进制数据，使用 `EXTERNAL`；对于极小的定长文本，使用 `PLAIN`。
3.  <strong>关注索引效率</strong>：TOAST 数据不在主表中，因此无法直接对 TOAST 列建立 B-Tree 索引。如果需要搜索大文本内容，应使用全文索引（Full-Text Index）或 GIN 索引，金仓 KES 对此有深度优化。
4.  <strong>定期 VACUUM</strong>：TOAST 表的更新和删除会产生碎片。定期执行 `VACUUM` 可以回收 TOAST 表的空间，保持性能。

## 结语

TOAST 机制是金仓 KES 处理大对象存储的核心基石。它通过透明的压缩和行外存储，让开发者无需关心 8KB 页面的物理限制，同时提供了灵活的策略选择以平衡 CPU 与 I/O 开销。理解并善用 TOAST，是构建高性能数据库应用的关键一步。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
