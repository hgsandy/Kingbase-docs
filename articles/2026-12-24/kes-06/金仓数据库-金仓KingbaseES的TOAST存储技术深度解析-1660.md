# 金仓数据库｜金仓KingbaseES的TOAST存储技术深度解析

你在使用金仓KingbaseES处理业务时，是否遇到过这样的困惑：明明只查询一个用户的姓名，系统却加载了海量的文本描述？在 KingbaseES 中，页（Page）是数据在文件存储中的基本单位，它的大小是固定的，默认大小为 <strong>8KB</strong> []。同时，数据库不允许一行数据跨页存储，这意味着页大小就是行大小的硬上限 []。

这种设计虽然简单高效，但当你的业务表中包含大段文本（如日志、评论、长描述）时，单行数据很容易突破 8KB 的限制。为了解决这个物理限制，金仓KingbaseES引入了 <strong>TOAST（The Oversized-Attribute Storage Technique，超大属性存储技术）</strong> []。本文将带你深入了解这项技术是如何在不改变你业务逻辑的前提下，透明地优化大字段存储。

## 什么是 TOAST：解决“大行”难题

TOAST 是金仓KingbaseES内核中采用的一项重要的底层存储优化技术，它的主要任务是应对物理数据行超大的场景 []。

简单来说，TOAST 就像是一个智能的“文件压缩与拆分器”。当数据库发现某一行的数据超过了存储页面的限制时，它会自动启动 TOAST 机制。这项技术采用<strong>压缩</strong>和<strong>切片</strong>的方式，将原本庞大的行数据变小，从而使其能够存入标准的 8KB 页面中 []。

对于使用金仓KingbaseES的开发者而言，TOAST 最核心的价值在于<strong>透明性</strong>。你无需在代码中手动处理大字段，也无需担心数据被“切坏”。数据库会在后台默默完成压缩、拆分和重组的工作，对上层应用完全透明 []。

## TOAST 的工作原理：压缩与行外存储

为了让你更直观地理解 TOAST 的运作机制，我们可以将其过程拆解为两个关键步骤：压缩与行外存储。

### 1. 自动触发压缩

当你创建一张包含大字段（如 `TEXT` 类型）的表时，金仓KingbaseES会自动为这张表创建一个关联的、唯一的 <strong>TOAST 表</strong> []。

数据库内部有一个阈值，默认为 <strong>2KB</strong> []。当插入的数据超过这个阈值时，TOAST 机制首先尝试对数据进行压缩。这是首选策略，因为压缩不仅能减少存储空间，还能减少 I/O 传输量 []。

### 2. 行外存储（Out-of-line Storage）

如果压缩后的数据块仍然大于 2KB，或者压缩效果不佳，TOAST 就会启用“行外存储”机制 []。

此时，原始表中的大字段值会被一个指针（Pointer）替换，该指针指向 TOAST 表中实际存储的大数据块 []。数据库会将大字段拆分成更小的块（Chunks），每个块的大小略小于 2KB，并存储在 TOAST 表的多个物理行中 []。

当你查询这些大字段时，金仓KingbaseES会根据指针，自动从 TOAST 表中检索对应的数据块，并将其重组后返回给你。整个过程你几乎感觉不到额外的操作负担。

## 存储策略：如何控制 TOAST 的行为

金仓KingbaseES提供了四种 TOAST 存储策略（Storage Policy），允许你根据业务场景精细控制大字段的行为。这些策略通过表的 `Modifiers` 或 `Storage` 属性进行配置 []。

| 策略名称 | 含义 | 适用场景 |
| :--- | :--- | :--- |
| <strong>PLAIN</strong> | 避免压缩和行外存储 | 适用于短小、固定长度的数据，如 `INTEGER`、`CHAR(1)`。如果数据超长，强制报错，防止性能浪费 []。 |
| <strong>EXTENDED</strong> | 允许压缩和行外存储 | <strong>默认策略</strong>。适用于大多数可变长数据类型（如 `TEXT`、`VARCHAR`）。数据库会自动判断是否压缩及是否行外存储 []。 |
| <strong>EXTERNAL</strong> | 允许行外存储，但不允许压缩 | 适用于超长文本，且你希望避免压缩开销，但需要行外存储以解决单行长度限制的场景 []。 |
| <strong>MAIN</strong> | 允许压缩，但不允许行外存储 | 适用于需要压缩节省空间，但数据长度在单行页面限制内的场景 []。 |

### 实际配置示例

假设你创建了一张名为 `tosttest` 的表，包含 `id`（整数）和 `name`（文本）字段：

```sql
CREATE TABLE tosttest(id int, tad text, name text);
```

查看表结构时，你会发现：
*   `id` 字段的存储策略是 `plain`，因为整数类型默认不需要 TOAST。
*   `name` 字段的存储策略是 `extended`，这意味着它既允许压缩，也允许行外存储 []。

如果你发现某个大字段查询性能不佳，且确定不需要压缩，可以将其策略改为 `EXTERNAL`：

```sql
ALTER TABLE tosttest ALTER name SET STORAGE external;
```

修改策略后，数据库会按照新的策略处理后续写入的数据。需要注意的是，<strong>修改 TOAST 策略不会影响现有数据的存储方式</strong>，它仅对新增数据生效 []。

## 性能监控与优化

在实际生产环境中，了解 TOAST 表对性能的影响至关重要。金仓KingbaseES提供了详细的系统视图，帮助你监控 TOAST 的读写情况。

### 关键性能指标

你可以通过查询 `pg_stat_user_tables` 或 `pg_stat_sys_tables` 系统视图，关注以下四个核心指标：

1.  <strong>toast_blks_read</strong>：从这个表的 TOAST 表读取的磁盘块数。该值越高，说明 I/O 压力越大。
2.  <strong>toast_blks_hit</strong>：在这个表的 TOAST 表中的缓冲区命中数量。该值越高，说明数据越多地存在于内存中，性能越好。
3.  <strong>tidx_blks_read</strong>：从这个表的 TOAST 表索引中读取的磁盘块数。
4.  <strong>tidx_blks_hit</strong>：在这个表的 TOAST 表索引中的缓冲区命中数量。

```sql
SELECT
    relname,
    toast_blks_read,
    toast_blks_hit,
    tidx_blks_read,
    tidx_blks_hit
FROM pg_stat_user_tables
WHERE relname = 'tosttest';
```

通过分析这些指标，你可以判断当前的 TOAST 策略是否合理。如果 `toast_blks_read` 持续高位，可能需要考虑调整数据压缩算法或优化业务逻辑，减少大字段的读取频率。

### 缓冲区命中与磁盘读取

金仓KingbaseES的运维控制台也提供了可视化的监控面板，可以直观地展示用户表模式和系统表模式的缓冲区命中与磁盘读取统计，其中包括专门针对 TOAST 表的监控项 [] []。

例如，你可以查看“用户 TOAST 表模式读取磁盘统计”和“用户 TOAST 索引模式命中缓冲区统计”，从而快速定位是否存在大量的 TOAST 数据未命中内存，导致频繁的磁盘 I/O 瓶颈 [] []。

## 总结与最佳实践

TOAST 技术是金仓KingbaseES处理大字段的核心机制，它通过<strong>压缩</strong>和<strong>行外存储</strong>解决了单行数据超过页面限制的问题。

<strong>最佳实践建议：</strong>

1.  <strong>默认策略即可</strong>：对于大多数包含 `TEXT`、`VARCHAR` 等可变长字段的表，使用默认的 `EXTENDED` 策略即可，数据库会自动选择最优的存储方式 []。
2.  <strong>避免不必要的压缩</strong>：如果大字段内容本身是随机数据（如加密后的二进制数据），压缩率极低，此时可以考虑使用 `EXTERNAL` 策略，避免浪费 CPU 资源进行无效的压缩计算 []。
3.  <strong>监控 I/O 性能</strong>：定期检查 `toast_blks_read` 和 `toast_blks_hit` 指标，确保 TOAST 数据尽可能命中内存缓冲区，减少磁盘 I/O 对查询性能的影响 []。
4.  <strong>理解透明性</strong>：开发者无需在应用层处理大字段拆分，TOAST 对应用完全透明，你可以专注于业务逻辑本身 []。

通过合理理解和配置 TOAST 技术，你可以充分发挥金仓KingbaseES在存储海量大字段数据时的优势，实现高效、稳定的数据存储与访问。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
