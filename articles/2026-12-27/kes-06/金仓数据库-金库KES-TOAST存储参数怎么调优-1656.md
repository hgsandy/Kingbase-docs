# 金仓数据库｜金库KES TOAST存储参数怎么调优

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/42b31e28-454f-4d8c-896a-aa32f260846a.webp)


你有没有遇到过这样的场景：明明数据库的 CPU 和内存资源都很充裕，但查询包含大文本或大对象（如日志、图片元数据、长文本描述）的表时，响应时间却突然飙升，甚至频繁出现磁盘 I/O 等待？

对于很多 DBA 来说，这往往是一个“隐形”的性能杀手。当单行数据超过数据库页大小（KingbaseES 默认 8KB）时，数据库必须采用特殊机制来处理这些“超长”字段。如果处理不当，这些大字段不仅会拖慢查询速度，还会导致存储空间的碎片化浪费。

在 KingbaseES（KES）中，解决这一问题的核心机制被称为 <strong>TOAST</strong>（The Oversized-Attribute Storage Technique，超大属性存储技术）。TOAST 技术是数据库内核处理大字段的基础设施，它通过压缩和切片，让超长数据以行外存储的方式存在。

然而，TOAST 并非“一劳永逸”。很多开发者误以为只要开启了 TOAST，大字段问题就自动解决了。事实上，TOAST 表的维护、压缩策略的选择以及存储参数的配置，直接决定了数据库的读写性能。本文将深入解析 KingbaseES 中 TOAST 存储参数的调优逻辑，帮助你在面对海量长文本或二进制数据时，依然能保持数据库的高效运行。

## 一、 为什么大字段会拖慢数据库？

要理解 TOAST 调优，首先得明白大字段为什么是性能瓶颈。

在 KingbaseES 中，数据是以“页”（Page）为单位存储在磁盘上的。默认的页大小是 <strong>8KB</strong>。这意味着，理论上每一行数据的最大长度不能超过 8KB。如果一行数据中某个字段（比如 `description` 字段）的内容超过了这个限制，数据库该怎么办？

它不能简单地把数据截断，也不能让一行数据跨越两个页（这会导致极复杂的寻址逻辑）。于是，数据库内核引入了 TOAST 机制。

你可以把 TOAST 想象成一个<strong>“仓库管理员”</strong>。

*   <strong>主表（Main Table）</strong>：就像办公室的工位，空间有限（8KB），只存放短小精悍的数据。
*   <strong>TOAST 表（Toast Table）</strong>：就像旁边的仓库，空间巨大，专门存放那些“塞不进工位”的大块头数据（如长文本、图片、XML 等）。

当你在主表中插入一条超长记录时，TOAST 机制会介入：
1.  它首先尝试<strong>压缩</strong>数据。如果压缩后能塞进 8KB，就存回主表。
2.  如果压缩后还是太大，它就会把数据<strong>切片</strong>，存入 TOAST 表。
3.  主表中只保留一个“指针”（引用地址），指向 TOAST 表里的那堆数据。

<strong>问题来了：</strong> 每次你查询这条记录时，数据库不仅要读主表，还要顺着指针去读 TOAST 表。如果 TOAST 表设计不当，或者存储策略不合理，这种“二次读取”就会带来巨大的性能开销，表现为磁盘 I/O 飙升、查询延迟增加。

这就是为什么我们需要调优 TOAST 参数——我们要让这位“仓库管理员”工作得更聪明、更省力。

## 二、 TOAST 存储策略：四种选择，该如何取舍？

在 KingbaseES 中，每个字段都有一个 `storage` 参数，决定了该字段在存储时是否启用 TOAST 机制，以及如何启用。

这是调优的核心所在。你可以通过 `ALTER TABLE ... ALTER COLUMN ... SET STORAGE` 来修改策略。主要有四种策略：

1.  <strong>PLAIN</strong>
    *   <strong>含义</strong>：禁止压缩，禁止行外存储。
    *   <strong>类比</strong>：就像把东西强行塞进工位。如果东西太大，插入会直接失败。
    *   <strong>适用场景</strong>：短小、固定长度的数据，如 `INTEGER`、`CHAR(10)`。
    *   <strong>调优建议</strong>：对于数值型或极短的固定长度字段，保持默认的 `PLAIN` 即可，无需额外开销。

2.  <strong>EXTENDED</strong>（默认）
    *   <strong>含义</strong>：允许压缩，允许行外存储。
    *   <strong>类比</strong>：仓库管理员的标准操作。先试试能不能压缩进工位；如果不行，就存进仓库，主表留个指针。
    *   <strong>适用场景</strong>：绝大多数可变长文本，如 `TEXT`、`VARCHAR`、`BYTEA`。
    *   <strong>调优建议</strong>：这是 KingbaseES 的默认策略，适用于大多数业务场景。它在存储效率和查询性能之间取得了良好的平衡。

3.  <strong>EXTERNAL</strong>
    *   <strong>含义</strong>：允许行外存储，<strong>禁止压缩</strong>。
    *   <strong>类比</strong>：不管东西多大，直接扔进仓库，但仓库里不整理（不压缩）。
    *   <strong>适用场景</strong>：超长文本、二进制大对象（BLOB），且这些数据<strong>极少被更新</strong>。
    *   <strong>调优建议</strong>：如果你有一张表，里面全是几 MB 长的日志文本，且只读不写，使用 `EXTERNAL` 可以避免压缩带来的 CPU 开销，提升查询速度。但注意，这会增加存储空间。

4.  <strong>MAIN</strong>
    *   <strong>含义</strong>：允许压缩，<strong>禁止行外存储</strong>。
    *   <strong>类比</strong>：不管东西多大，必须塞进工位。如果塞不进，就拼命压缩，直到能塞进去为止。如果压缩后还是太大，插入会失败。
    *   <strong>适用场景</strong>：数据量不大，但希望尽可能利用主表缓存的场景。
    *   <strong>调优建议</strong>：通常不建议用于超大文本，因为一旦超过压缩极限，会导致写入失败。

<strong>关键调优点：</strong>
在 KingbaseES 中，你可以通过以下命令修改字段策略：

```sql
-- 将 name 字段改为允许压缩和行外存储（默认）
ALTER TABLE my_table ALTER COLUMN name SET STORAGE EXTENDED;

-- 将 content 字段改为仅行外存储，不压缩（适合只读大文本）
ALTER TABLE my_table ALTER COLUMN content SET STORAGE EXTERNAL;
```

<strong>注意：</strong> 修改 `STORAGE` 策略<strong>不会</strong>自动重构现有数据。如果你想让现有数据应用新策略，需要执行 `VACUUM FULL` 或重建表。

## 三、 深入原理：压缩阈值与性能监控

理解了策略，我们还需要深入内核层面，看看 KingbaseES 是如何具体实现 TOAST 的，以及如何监控其性能。

### 1. 压缩与切片阈值

当数据进入 TOAST 表时，数据库会先尝试压缩。KingbaseES 默认使用 <strong>ZLIB</strong> 压缩算法。

有一个关键阈值：<strong>TOAST_TUPLE_THRESHOLD</strong>，默认值为 <strong>2KB</strong>。

*   如果压缩后的数据块小于 2KB，数据库可能会选择将其存储在主表（如果策略允许且主表有空闲空间）。
*   如果压缩后仍然大于 2KB，或者原始数据就非常大，数据库会将其切片，存储在 TOAST 表中。

这意味着，如果你的文本数据压缩后能控制在 2KB 以内，查询时就不需要去访问 TOAST 表，性能会显著提升。因此，<strong>选择高效的压缩算法</strong>和<strong>合理的字段长度设计</strong>是调优的第一步。

### 2. 性能监控：如何知道 TOAST 是否成为瓶颈？

调优不能靠猜，要靠数据。KingbaseES 提供了丰富的统计视图来监控 TOAST 的使用情况。

你可以查看 `pg_stat_all_tables`（或 `sys_stat_all_tables`）视图，关注以下四个关键字段：

*   <strong>`toast_blks_read`</strong>：从 TOAST 表读取的磁盘块数。
*   <strong>`toast_blks_hit`</strong>：在 TOAST 表缓冲区中的命中次数。
*   <strong>`tidx_blks_read`</strong>：从 TOAST 表索引读取的磁盘块数。
*   <strong>`tidx_blks_hit`</strong>：在 TOAST 表索引缓冲区中的命中次数。

<strong>如何解读？</strong>

计算 <strong>TOAST 缓存命中率</strong>：

TOAST Hit Ratio = (toast\_blks\_hit) ÷ (toast\_blks\_hit + toast\_blks\_read)

*   如果命中率接近 <strong>100%</strong>，说明 TOAST 数据大部分都在内存中，性能良好。
*   如果命中率很低（例如低于 50%），且 `toast_blks_read` 很高，说明大量的 TOAST 数据在磁盘上，每次查询都要进行物理 I/O。这通常是性能瓶颈的信号。

<strong>案例：</strong>
在某金融机构的日志分析系统中，DBA 发现查询响应时间波动巨大。通过监控发现，`log_content` 字段的 `toast_blks_read` 极高，而 `toast_blks_hit` 极低。进一步分析发现，该字段设置为默认的 `EXTENDED` 策略，且数据量巨大（每条日志 50KB+）。

<strong>调优方案：</strong>
由于日志数据是“追加写入，几乎不更新”，DBA 将该字段策略修改为 `EXTERNAL`，并定期执行 `VACUUM` 释放空间。修改后，CPU 压缩开销消失，查询响应时间得到显著提升。

## 四、 实践应用：KingbaseES 中的调优最佳实践

在实际项目中，如何系统地调优 TOAST？以下是基于 KingbaseES 的最佳实践建议。

### 1. 场景化选择存储策略

不要对所有字段都使用默认策略。根据业务特点进行细分：

*   <strong>高频更新的短文本</strong>（如用户名、状态码）：保持 `PLAIN`。避免不必要的 TOAST 开销。
*   <strong>普通长文本</strong>（如商品描述、新闻正文）：使用 `EXTENDED`。利用压缩节省空间，平衡读写性能。
*   <strong>只读大对象</strong>（如日志、审计记录、图片二进制数据）：使用 `EXTERNAL`。避免压缩带来的 CPU 消耗，提升查询速度。
*   <strong>超大对象且需频繁查询</strong>：考虑是否可以将大对象从业务表中拆分出来，存入专门的 `BLOB` 表或对象存储，业务表只存 ID。这是架构层面的调优，效果最为显著。

### 2. 定期维护：VACUUM 的重要性

TOAST 表和普通表一样，会产生死元组。如果长时间不执行 `VACUUM`，TOAST 表会变得庞大且碎片化，导致索引效率下降，I/O 增加。

在 KingbaseES 中，建议配置自动 `VACUUM` 参数，或手动定期执行：

```sql
VACUUM ANALYZE my_table;
```

`VACUUM` 不仅清理死元组，还会重新计算统计信息，帮助优化器做出更准确的执行计划。对于 TOAST 表，`VACUUM` 还可以回收不再使用的空间。

### 3. 利用 KingbaseES 的监控工具

除了手动查询视图，金仓数据库提供了强大的运维管控平台和性能监控工具。

*   <strong>会话历史分析工具</strong> 可以以秒级频率采集活跃会话的状态，包括等待事件。如果某个会话长时间等待 `IO`，你可以进一步排查是否是因为 TOAST 读取导致的。
*   <strong>运维管控平台</strong> 提供了可视化的性能监控大屏，其中包含“TOAST 表读取统计”等关键指标。通过可视化界面，你可以直观地看到哪些表的 TOAST 访问频率最高，从而优先进行调优。

### 4. 索引优化

TOAST 表通常会有一个默认的 B-Tree 索引，用于快速定位数据。如果查询经常通过 TOAST 表的索引访问，确保该索引是有效的。

你可以通过 `pg_stat_user_indexes` 查看 TOAST 表索引的使用情况。如果索引从未被使用，可能需要考虑是否真的需要存储这些数据，或者是否需要调整查询逻辑。

## 结语

TOAST 调优的本质，是在<strong>存储空间</strong>、<strong>CPU 压缩开销</strong>和<strong>磁盘 I/O</strong>之间寻找最佳平衡点。

对于 KingbaseES 用户而言，理解 `PLAIN`、`EXTENDED`、`EXTERNAL` 和 `MAIN` 四种策略的适用场景，是调优的第一步；通过 `pg_stat_all_tables` 监控 TOAST 命中率，是调优的第二步；结合业务特点选择存储策略并定期维护，则是保证数据库长期高性能运行的关键。

记住，没有银弹。最好的调优策略，是建立在对你业务数据特征深刻理解的基础之上的。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件及参数默认值以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
