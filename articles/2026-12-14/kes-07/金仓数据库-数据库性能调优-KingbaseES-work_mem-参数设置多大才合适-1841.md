# 金仓数据库｜数据库性能调优：KingbaseES work_mem 参数设置多大才合适

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你是否遇到过这样的场景：明明数据库服务器配备了 64GB 甚至 128GB 的内存，但查询速度却慢得让人抓狂？排查发现，CPU 占用率并不饱和，但磁盘 I/O 却居高不下。作为 DBA 或后端开发者，你是否曾在深夜盯着慢查询日志，怀疑是不是内存给少了？又或者，当你为了提升性能盲目将 `work_mem` 调大到 512MB 甚至 1GB 后，系统突然因为内存耗尽而崩溃，导致整个数据库实例宕机？

这并非个例。在数据库内核开发的 15 年里，我见过太多因为一个看似不起眼的参数配置失误，引发连锁性能灾难的案例。`work_mem` 就是这样一个“双刃剑”：设小了，查询被迫使用磁盘临时文件，性能断崖式下跌；设大了，并发一高，内存瞬间爆满，系统直接 OOM（Out Of Memory）。那么，究竟该如何科学地设置这个参数，才能在性能与安全之间找到那个完美的平衡点？

## 内存的“临时仓库”：理解 work_mem 的本质

要理解 `work_mem`，我们首先要打破一个常见的误区：它不是数据库的“总内存”，也不是“每个会话的固定内存”。

在 KingbaseES 数据库内核中，`work_mem` 的定义非常明确：它是内部排序（Sort）和哈希操作（Hash）可以使用的工作内存大小。简单来说，你可以把它想象成数据库执行复杂查询时的“临时工作台”或“草稿纸”。

当数据库执行一条包含 `ORDER BY`、`DISTINCT` 或者 `MERGE JOIN` 的 SQL 时，它需要在内存中对数据进行排序或构建哈希表。如果这个“工作台”足够大，数据就能在内存中快速处理完毕；如果“工作台”太小，放不下所有数据，数据库就会不得不把多余的数据写到磁盘上的临时文件中，使用“外部归并排序”（External Merge Sort）。

想象你要整理 1000 本书。
- <strong>`work_mem` 大</strong>：你的书桌（内存）很大，可以一次性摊开 500 本书进行排序，整理完后直接放回书架。速度快，但占地方。
- <strong>`work_mem` 小</strong>：书桌很小，只能摊开 50 本。整理完 50 本后，你得把它们先搬到旁边的纸箱（磁盘临时文件）里，再腾出地方整理下一批。这个过程反复在书桌和纸箱间进行，速度极慢，且磨损纸箱（磁盘 I/O）。

在早期版本（如 V8.0）中，`work_mem` 的默认值通常为 <strong>4MB</strong>。这个保守的默认值是为了防止在并发连接数较多时，瞬间耗尽服务器内存。然而，对于现代生产环境，尤其是涉及复杂报表或数据聚合的场景，默认值往往远远不够。

## 深入内核：为什么调大 `work_mem` 能提升性能？

从数据库内核的原理层面来看，内存与磁盘的访问速度差异是巨大的。内存的随机访问延迟通常在微秒级，而磁盘的 I/O 延迟在毫秒级，两者相差上千倍。

当 `work_mem` 不足以容纳排序或哈希操作所需的数据时，执行器（Executor）会自动降级使用磁盘临时文件。这种降级带来的性能损耗是指数级的。

以下 SQL 仅为演示 `work_mem` 对执行计划影响的示例：
```sql
-- 假设 work_mem 设置为极小值
EXPLAIN ANALYZE SELECT * FROM large_table ORDER BY a;
```
执行计划显示：
```text
Sort  (cost=3774.19..3786.69 rows=5000 width=1182) (actual time=10.293..12.644 rows=5000 loops=1)
   Sort Key: a
   Sort Method: external merge  Disk: 5872kB  <-- 关键：使用了磁盘外部排序
   ->  Seq Scan on large_table ...
```
这里明确标注了 `Sort Method: external merge` 且产生了 `Disk: 5872kB` 的临时文件。这意味着数据库被迫进行了磁盘 I/O 操作。

如果我们适当增大 `work_mem`：
```sql
SET work_mem = 10240; -- 设置为 10MB
EXPLAIN ANALYZE SELECT * FROM large_table ORDER BY a;
```
再次执行，执行计划可能变为：
```text
Sort  (cost=3774.19..3786.69 rows=5000 width=1182) (actual time=2.100..2.300 rows=5000 loops=1)
   Sort Key: a
   Sort Method: quicksort  (in-memory) <-- 关键：纯内存排序，无磁盘 I/O
   ->  Seq Scan on large_table ...
```
此时，排序操作完全在内存中通过 `quicksort` 完成，没有生成任何磁盘临时文件，执行时间显著降低。

适当增大 `work_mem` 可使排序操作从磁盘外部排序转为内存排序，显著降低磁盘 I/O 并提升执行效率。具体提升幅度取决于数据量、并发数及硬件环境。

此外，KingbaseES 还提供了 `hash_mem_multiplier` 参数，用于控制 HashAggregate 专用的本地内存系数。实际可用内存 `hash_mem = work_mem × hash_mem_multiplier`。当哈希聚合的内存占用超过此上限时，执行器会自动启用基于磁盘的哈希聚合，将溢出的数据写入临时文件，从而避免 OOM。这种设计体现了金仓数据库在内存管理上的精细控制能力。

## 实践指南：如何科学计算 `work_mem` 的大小？

既然 `work_mem` 如此重要，那到底设多大才合适？这里没有放之四海而皆准的公式，但有一套经过验证的最佳实践逻辑。

### 1. 核心公式与风险意识

很多人会听到一个经验公式：`work_mem = 物理内存 / max_connections`。
<strong>请警惕这个公式！</strong> 这是一个极具误导性的“安全公式”，但它往往不是性能最优解。

<strong>为什么这个公式危险？</strong>
`work_mem` 是每个<strong>排序或哈希操作</strong>的内存上限，而不是每个会话的总内存。
- 一条复杂的 SQL 可能包含多个排序节点（例如：先排序 A 列，再排序 B 列，最后做合并连接）。
- 如果开启了并行查询，每个 Worker 进程都会独立分配 `work_mem`。
- 如果并发连接数很高，总内存消耗 = `work_mem` × `每个查询的操作数` × `并发连接数` × `并行度`。

如果你按照 `内存 / 连接数` 设置，假设你有 100 个连接，每个连接只跑一个简单的查询，这看似安全。但如果其中一个连接跑了个复杂的报表 SQL，包含 3 个排序和 2 个哈希连接，它实际消耗的内存将是 `work_mem` 的 5 倍甚至更多。在高并发下，这极易导致内存耗尽。

### 2. 金仓数据库的配置策略

在 KingbaseES 中，你可以通过以下几种方式灵活调整 `work_mem`：

<strong>全局默认值调整（适用于大多数场景）：</strong>
编辑 `kingbase.conf` 文件：
```ini
work_mem = 64MB
```
或者使用 SQL 命令动态修改（需重新加载配置）：
```sql
ALTER SYSTEM SET work_mem = '64MB';
SELECT sys_reload_conf();
```

<strong>会话级或数据库级覆盖（适用于特定优化）：</strong>
如果只有某些特定的复杂查询需要更多内存，不建议全局调大，而是针对特定会话或数据库设置：
```sql
-- 仅对当前会话生效
SET work_mem = '128MB';

-- 或针对特定数据库设置
ALTER DATABASE mydb SET work_mem = '128MB';
```

<strong>单条 SQL _hint 控制（精准调优）：</strong>
KingbaseES 支持通过 Hint 在单条 SQL 中临时调整 `work_mem`，这是处理突发复杂查询的利器，无需重启或修改全局配置：
```sql
SELECT /*+ Set(work_mem 256) */ * FROM large_table ORDER BY category;
```
这种方式非常安全，因为内存分配仅在该 SQL 执行期间生效，执行完毕后自动释放。

### 3. 推荐的设置范围

根据行业经验和 KingbaseES 的最佳实践：

- <strong>OLTP 业务（高并发，简单查询）：</strong>
  建议设置为 <strong>16MB - 64MB</strong>。
  原因：这类业务并发高，单查询复杂度高低，过大的 `work_mem` 会迅速耗尽内存。

- <strong>OLAP 业务（低并发，复杂报表）：</strong>
  建议设置为 <strong>256MB - 1GB</strong> 甚至更高。
  原因：这类业务查询复杂，涉及大量排序和哈希，且并发相对较低，有足够的内存空间支持大 `work_mem`。

- <strong>混合负载：</strong>
  建议设置为 <strong>64MB - 128MB</strong>，并结合 `pg_stat_statements` 监控慢查询，对特定的复杂 SQL 使用 Hint 进行局部调优。

<strong>维护性内存 `maintenance_work_mem`：</strong>
除了 `work_mem`，还有一个相关参数 `maintenance_work_mem`，用于 `VACUUM`、`CREATE INDEX` 等维护操作。它的默认值通常是 <strong>64MB</strong>。对于大型索引创建（如 10GB 以上数据），建议将其设置为 <strong>1GB</strong> 或更高，以提升维护效率。由于维护操作通常是串行的，且并发度低，适当调大此值是安全的。

## 避坑指南：监控与验证

设置 `work_mem` 后，如何验证是否合理？

1.  <strong>检查执行计划</strong>：
    使用 `EXPLAIN ANALYZE` 查看排序方法。如果看到 `Sort Method: external merge` 或 `Disk: xxxkB`，说明 `work_mem` 不足，应考虑增大。如果全是 `quicksort` 且无磁盘 I/O，说明内存充足。

2.  <strong>监控内存使用</strong>：
    使用监控工具或 `pg_stat_activity` 监控数据库实例的内存使用率。如果发现内存使用率持续高位且伴随频繁的磁盘 I/O，可能是 `work_mem` 设置过小。如果内存使用率偶尔冲高但伴随 OOM 日志，则可能是设置过大或并发过高。

3.  <strong>观察磁盘 I/O</strong>：
    使用 `iostat` 或 `vmstat` 观察磁盘读写。如果排序操作伴随着大量的磁盘读写，而 CPU 空闲，这通常是 `work_mem` 不足的典型特征。

<strong>金仓数据库的优势实践</strong>：
KingbaseES 提供了完善的性能监控工具，支持慢 SQL 分析。通过可视化管控平台，你可以直观地看到每个查询的内存消耗和执行计划，从而更科学地调整 `work_mem`。此外，金仓数据库兼容 PostgreSQL 生态与语法，使得从其他数据库迁移过来的应用可以平滑过渡，利用这些内置的调优工具快速定位内存瓶颈。

## 结语

`work_mem` 的设置是一门平衡的艺术：既要给查询足够的“工作台”以发挥内存的高速性能，又要为并发和其他内存需求留出“呼吸空间”。没有绝对的“最大值”，只有基于业务负载、并发模型和硬件资源的“最适值”。通过理解其内核原理，结合 KingbaseES 提供的灵活配置能力和运维监控工具，你可以精准地掌控数据库的性能脉搏。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
