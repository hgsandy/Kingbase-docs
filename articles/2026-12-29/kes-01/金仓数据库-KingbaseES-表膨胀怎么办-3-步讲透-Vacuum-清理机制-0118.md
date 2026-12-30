# 金仓数据库｜KingbaseES 表膨胀怎么办？3 步讲透 Vacuum 清理机制

![文章示意图](https://ewidget.top/media/c48c271c93a6719ba0d9ed0c.png)

你是否遇到过这样的场景：某张核心业务表在业务高峰期后，发现查询速度明显变慢，甚至出现间歇性的卡顿？

当你使用数据库监控工具查看表大小时，可能会惊讶地发现：明明只插入了少量数据，表的物理大小却翻了几倍；或者明明删除了大量历史数据，磁盘空间却迟迟没有释放。

这通常是数据库内部“垃圾”堆积导致的表膨胀现象。在 KingbaseES 这样的关系型数据库中，数据删除或更新后，旧版本的数据并不会立即从磁盘上消失，而是以“死元组”的形式残留。如果清理不及时，这些残留数据不仅占用空间，还会拖慢全表扫描和索引查找的速度。

作为数据库内核开发者，我们深知这是 MVCC（多版本并发控制）机制带来的必然副作用。面对表膨胀，盲目执行 `VACUUM FULL` 往往会导致业务长时间停服。本文将带你深入理解 KingbaseES 的 Vacuum 清理机制，通过三个步骤，从原理到实践，彻底解决表膨胀带来的性能隐患。

## 第一步：理解膨胀根源——为什么删除的数据还在？

要解决表膨胀，首先要明白它的成因。在 KingbaseES 中，数据更新或删除操作并不会物理清除旧数据，这是为了保证事务的并发控制和数据的一致性。

### 死元组与表膨胀

当你执行一条 `UPDATE` 语句时，KingbaseES 实际上是在数据页上标记旧版本记录为“死亡”，并写入新版本记录。同样，`DELETE` 操作也是标记死亡。这些被标记为死亡但尚未被物理清除的记录，被称为“死元组”（Dead Tuples）。

随着业务持续运行，死元组会不断累积。如果不清理，它们会占据数据文件的物理空间，导致表文件体积膨胀。更严重的是，数据库在执行全表扫描或索引扫描时，必须检查每一行是否对当前事务可见。死元组越多，扫描时的无效判断就越多，查询性能随之下降。

### 自动清理（AutoVacuum）机制

KingbaseES 内置了自动清理机制（AutoVacuum），旨在自动化地回收这些死元组。它通过后台进程定期扫描表，识别并回收死元组占用的空间。

然而，自动清理并非万能。在实际生产中，我们经常遇到自动清理“跑不动”或“清理不及时”的情况。这通常由以下原因导致：

1.  <strong>长事务阻塞</strong>：如果一个长时间未提交的事务读取了某行数据，该数据的旧版本就无法被清理，否则会导致长事务查不到数据。
2.  <strong>清理速度跟不上产生速度</strong>：在高频更新的场景下，死元组的产生速度可能超过自动清理进程的处理能力。
3.  <strong>配置不当</strong>：默认的触发阈值（如 `autovacuum_vacuum_scale_factor`）可能不适合高频更新的小表或大表。

### KingbaseES 的架构视角

KingbaseES 的内核设计严格遵循 SQL 标准及 PostgreSQL 生态的 MVCC 实现原理。在 KingbaseES 中，MVCC 版本信息与表数据存放在一起。这意味着，如果清理不及时，表文件会直接膨胀，影响 I/O 效率。因此，理解并调优 Vacuum 机制，是 KingbaseES 运维的核心环节。

## 第二步：诊断与调优——让自动清理“跑”起来

当发现表膨胀时，第一步不是盲目手动清理，而是诊断自动清理为何失效，并通过参数调优来增强其处理能力。

### 监控与诊断

你可以通过系统视图 `pg_stat_all_tables` 监控表的膨胀情况。重点关注 `n_dead_tup`（死元组数量）和 `n_live_tup`（活元组数量）。

```sql
SELECT
    relname,
    n_dead_tup,
    n_live_tup,
    round(n_dead_tup * 100.0 / (n_live_tup + n_dead_tup), 2) AS dead_ratio
FROM pg_stat_all_tables
WHERE schemaname = 'public'
ORDER BY dead_ratio DESC;
```

如果 `dead_ratio` 持续较高，说明自动清理未能及时回收空间。此时，应检查 `autovacuum` 日志，确认是否有清理失败或跳过记录的迹象。

### 关键参数调优

KingbaseES 提供了一系列参数来控制自动清理的行为。合理的调优可以显著提升清理效率：

1.  <strong>调整触发阈值</strong>：
    *   `autovacuum_vacuum_scale_factor`：默认值为 0.2，即当死元组比例超过 20% 时触发清理。对于写密集型的特定高频更新表，可根据实际监控数据适当调小此值，以便更早触发清理。
    *   `autovacuum_vacuum_threshold`：基础阈值，默认 50 条。对于大表，可结合 `scale_factor` 使用。

2.  <strong>增加并发清理进程</strong>：
    *   `autovacuum_max_workers`：默认值为 3。如果数据库中有大量表需要清理，增加此参数可以并行清理更多表。
    *   <strong>注意</strong>：增加进程数会增加 CPU 和 I/O 压力，需根据服务器资源适度调整。

3.  <strong>调整内存限制</strong>：
    *   `autovacuum_work_mem`：清理进程使用的内存上限。默认可能为 -1（跟随 `maintenance_work_mem`）。对于高负载环境，适当增加此值可以加快清理速度。
    *   需确保操作系统预留的内存大于 `autovacuum_max_workers * autovacuum_work_mem`，避免触发 OOM（内存溢出）。

### 实际案例参考

在某金融机构的 KingbaseES 集群实践中，面对高频交易导致的表膨胀，DBA 团队采取了以下措施：将 `autovacuum_max_workers` 调整至与服务器硬件资源（如 CPU 核数）相匹配，并将 `autovacuum_work_mem` 设置为合适的内存大小。同时，针对特定高频更新表，单独调低了 `autovacuum_vacuum_scale_factor`。这一调整使得自动清理能够及时响应数据变化，显著降低了表膨胀率。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体参数调整需结合业务负载和硬件资源进行压测验证。

## 第三步：手动干预与高级清理——当自动清理失效时

在某些极端场景下，自动清理可能完全失效，或者表膨胀已经非常严重，此时需要手动介入，使用更激进的清理策略。

### 手动 VACUUM 命令

你可以使用 `VACUUM` 命令手动清理特定表。与自动清理不同，手动清理允许你指定具体的表和列，并可以选择是否进行 `ANALYZE`（更新统计信息）。

```sql
-- 普通手动清理，不锁定表，可与读写并行
VACUUM VERBOSE table_name;

-- 清理并更新统计信息
VACUUM ANALYZE table_name;
```

<strong>注意</strong>：普通 `VACUUM` 不会释放空间给操作系统，只是标记空间为可重用。如果表文件过大，需要释放空间给操作系统，必须使用 `VACUUM FULL`。

### VACUUM FULL 与空间释放

`VACUUM FULL` 会重写整个表到一个新的磁盘文件中，并释放未使用的空间给操作系统。

*   <strong>优点</strong>：彻底消除膨胀，释放磁盘空间。
*   <strong>缺点</strong>：需要获取表的排他锁（Access Exclusive Lock），在清理期间表无法被读写，会影响业务可用性。
*   <strong>适用场景</strong>：维护窗口期，或表数据量极大且膨胀严重的情况。

```sql
VACUUM FULL table_name;
```

### 分区表与全局索引的特殊处理

在 KingbaseES 中，如果表是分区表且包含全局分区索引，手动清理时需要特别注意。

*   <strong>并发冲突</strong>：对多个子分区并发执行 `VACUUM` 时，可能会因为同时清理全局索引而导致锁等待或报错（如 `multiple backends attempting to wait for pincount`）。
*   <strong>最佳实践</strong>：
    1.  先对主分区表执行 `VACUUM`。
    2.  或者，在清理子分区时，使用 `INDEX_CLEANUP false` 选项跳过索引清理，最后单独重建索引。

```sql
-- 跳过索引清理，避免并发冲突
VACUUM (VERBOSE, INDEX_CLEANUP false) partition_table_name;
```

### 表空间收缩工具：在线重建方案

针对传统 `VACUUM FULL` 锁表时间长、影响业务的问题，KingbaseES V9 提供了表空间收缩工具。

*   <strong>无锁重建</strong>：该工具支持对目标对象进行重建，与 `VACUUM FULL` 不同，它支持非排他锁的重建方式，减少对目标对象的影响。
*   <strong>适用场景</strong>：特别适用于生产环境中对高可用性要求极高的场景，通过在线重建方式减少锁等待时间。

## 结语

表膨胀是 KingbaseES 等 MVCC 数据库的固有挑战，但通过理解 Vacuum 机制、调优自动清理参数、以及在必要时使用 `VACUUM FULL` 或表空间收缩工具进行手动干预，你可以有效管理表空间，保障数据库性能。记住，预防胜于治疗——良好的应用设计和合理的参数配置，是避免表膨胀的最佳策略。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
