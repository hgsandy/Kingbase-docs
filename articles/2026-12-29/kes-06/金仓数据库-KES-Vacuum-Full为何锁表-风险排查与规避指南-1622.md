# 金仓数据库｜KES Vacuum Full为何锁表？风险排查与规避指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/b46c44fd-9098-4bdf-9111-84b77353523e.webp)


你是否遇到过这种情况：凌晨两点，运维监控突然报警，某核心业务表的查询响应时间从几毫秒飙升到几秒，甚至直接超时？

当你紧急登录数据库查看，发现后台正在执行一条 `VACUUM FULL` 命令，且状态显示为 `acquiring exclusive lock`（获取排他锁）。此时，所有的普通读写请求都被堵在门外，业务几乎处于停摆状态。

这就是数据库维护中著名的“真空炸弹”——`VACuum FULL`。它虽然能彻底清理表膨胀，但其代价是“一锁全停”。对于追求高可用的现代应用而言，如何安全地使用它，或者如何避免使用它，是每个数据库管理员（DBA）必须面对的难题。

## 一、 为什么简单的清理会变成“锁表”灾难？

在深入技术原理之前，我们需要先理解数据库表是如何存储数据的。

想象你的数据库表是一个巨大的图书馆书架。随着业务的增删改查，书架上不断有新书放入，旧书被拿走或标记为“废弃”。

在 KingbaseES 数据库中，普通的 `VACUUM` 命令就像是一个“整理员”。它只是把书架上那些被标记为“废弃”的书移除，腾出空间，但这些空间依然留在原来的书架上，供下一本书使用。这个过程<strong>不需要独占书架</strong>，其他读者（查询）依然可以在旁边看书，互不干扰。

但是，`VACUUM FULL` 的行为完全不同。

它不像整理员，更像是一个“搬家工人”。为了彻底回收那些被废弃空间占用的磁盘资源，它必须把整张表的数据读取出来，然后<strong>重写到一个全新的磁盘文件中去</strong>。在这个过程中，为了保证数据的一致性，防止一边搬一边读导致数据错乱，数据库内核必须获得该表的<strong>排他锁（Access Exclusive Lock）</strong>。

一旦排他锁被持有，其他所有试图读取或修改这张表的会话，都必须排队等待，直到搬家完成。

在 KingbaseES 的锁机制中，排他锁（Access Exclusive Lock）是最高级别的锁之一。这意味着，在执行 `VACUUM FULL` 期间，该表对于其他事务的DDL变更、VACUUM操作以及DML操作（INSERT/UPDATE/DELETE）将被阻塞，但普通的SELECT查询通常不受影响。如果表非常大，或者磁盘 I/O 性能较差，这个“搬家”过程可能持续数十分钟甚至数小时，从而引发严重的业务雪崩。

## 二、 核心原理：排他锁与空间回收的权衡

`VACUUM FULL` 之所以“锁表”，根本原因在于其实现机制与 `VACUUM`（不带 FULL）有着本质的区别。

### 1. 普通 VACUUM：原地清理，轻量级
普通的 `VACUUM` 命令（不带 `FULL` 选项）主要执行两项工作：
*   <strong>垃圾回收</strong>：标记死元组（Dead Tuples）为可重用空间。
*   <strong>更新统计信息</strong>：可选地执行 `ANALYZE` 更新优化器统计信息。

关键在于，普通 `VACUUM` <strong>不会重写整个表文件</strong>。它只是在原有的数据文件内部，更新可见性映射（Visibility Map），并回收页内空间。因此，它只需要获取一个较弱的锁（如 `ShareUpdateExclusiveLock`），允许其他会话进行普通的读写操作（SELECT、INSERT、UPDATE、DELETE）。

### 2. VACUUM FULL：重写文件，排他锁
`VACUUM FULL` 的目标是<strong>物理收缩</strong>。它要将未被使用的空间彻底归还给操作系统，而不仅仅是留在表文件内部。

为了实现这一点，KingbaseES 必须：
1.  创建一个全新的临时表文件。
2.  将原表中所有存活的元组（Live Tuples）逐一复制到新文件中。
3.  删除原表文件。
4.  将新文件重命名为原表文件名。

在这个“创建-复制-替换”的全过程中，任何并发的读写操作都可能导致数据不一致或文件损坏。因此，数据库内核强制要求持有<strong>排他锁（Access Exclusive Lock）</strong>。

根据 KingbaseES 的锁模式定义，`Access Exclusive` 锁会阻止并发对表进行任何 DDL 变更、`VACUUM` 操作以及普通的 DML 操作。这就是为什么你会看到业务被完全阻断。

### 3. 空间回收的差异
*   <strong>普通 VACUUM</strong>：回收的空间留在表文件内，供后续 INSERT/UPDATE 复用。磁盘总占用量不变，但内部碎片减少。
*   <strong>VACUUM FULL</strong>：回收的空间直接归还给操作系统。磁盘总占用量显著减少，但代价是长时间锁表和高 I/O 开销。

## 三、 风险排查：何时必须用，何时坚决不用？

在实际生产环境中，盲目执行 `VACUUM FULL` 是高危操作。我们需要建立一套清晰的判断标准。

### 场景 A：必须使用 VACUUM FULL 的情况
根据 KingbaseES 官方文档，`VACUUM FULL` 仅在以下特殊情况建议使用：
1.  <strong>表被大量删除或更新</strong>：当表中绝大部分行（例如超过 50%-70%）被删除或更新，导致表膨胀极其严重时。
2.  <strong>需要物理收缩磁盘空间</strong>：当业务要求必须将表文件的大小显著减小，以释放磁盘资源时。
3.  <strong>追求更快的全表扫描</strong>：在某些极端场景下，紧凑的物理布局可能带来微量的 I/O 性能提升（但通常不如普通 VACUUM 配合索引优化明显）。

### 场景 B：坚决避免使用 VACUUM FULL 的情况
1.  <strong>高频在线业务</strong>：任何对可用性要求高的核心交易表，绝不能在业务高峰期执行。
2.  <strong>普通维护</strong>：如果只是为了回收空间，普通 `VACUUM` 配合 `autovacuum` 通常足以维持系统健康。
3.  <strong>大表频繁更新</strong>：对于超大表，`VACUUM FULL` 的重写过程极长，锁表风险巨大，应优先采用分区表架构或在线重构方案。

### 风险排查清单
在执行前，请检查以下指标：
*   <strong>膨胀率</strong>：查询 `pg_stat_user_tables`，检查 `n_dead_tup`（死亡元组数）与 `n_live_tup`（存活元组数）的比例。如果死亡元组占比不高，无需 FULL。
*   <strong>表大小</strong>：如果表超过几十 GB，`VACUUM FULL` 的锁等待时间可能不可接受。
*   <strong>业务低谷</strong>：确认当前无批量导入或核心交易高峰。

## 四、 实践应用：金仓数据库的规避策略与最佳实践

面对 `VACUUM FULL` 的锁表风险，电科金仓（原人大金仓）在 KingbaseES 中提供了一系列机制和最佳实践，帮助你在保证数据清理效果的同时，最小化对业务的影响。

### 1. 启用并优化 Autovacuum（自动清理）
KingbaseES 内置了强大的 `autovacuum` 守护进程。在绝大多数常规场景下，你<strong>不需要</strong>手动执行 `VACUUM FULL`。

通过合理配置 `autovacuum_vacuum_threshold` 和 `autovacuum_vacuum_scale_factor`，可以让系统在后台自动、渐进地清理垃圾。虽然自动清理不会归还空间给操作系统，但它能防止表膨胀失控，保持查询性能。

<strong>最佳实践</strong>：
*   不要禁用 `autovacuum`。
*   针对特定大表，可以单独设置其 vacuum 参数，例如：
    ```sql
    ALTER TABLE large_table SET (autovacuum_vacuum_scale_factor = 0.01);
    ```
    这表示当死亡元组比例达到 1% 时就触发清理，比默认的 20% 更激进，能有效防止膨胀。

### 2. 使用基于代价的清理延迟（Vacuum Cost Delay）
如果担心 `VACUUM` 操作（包括自动清理）占用过多 I/O 影响业务，KingbaseES 提供了基于代价的清理延迟特性。

通过设置 `vacuum_cost_delay` 参数，可以让清理操作在占用一定 I/O 后主动“休眠”一小段时间。这相当于给清理过程加了一个“节流阀”，使其在业务低峰期或空闲时更积极地工作，而在高峰期更温和。

<strong>注意</strong>：`vacuum_cost_delay` 的默认值为 0（即无延迟），但在高负载 OLTP 系统中，适当调高此值（如 10ms-20ms）可以显著降低清理操作对在线查询的干扰。

### 3. 分区表架构：化解大表锁表风险
对于数据量持续增长且更新频繁的大表，<strong>分区表（Partitioning）</strong> 是 KingbaseES 推荐的核心架构方案。

*   <strong>隔离风险</strong>：将大表按时间或范围拆分为多个子分区。当需要对某个历史分区进行 `VACUUM FULL` 时，只会锁定该分区，而不影响其他活跃分区。
*   <strong>并行清理</strong>：KingbaseES 支持对分区表进行并行清理（在适当配置下），或分别对各个分区执行维护，极大地缩短了单表锁表时间。

### 4. 在线重构替代方案：REINDEX 与 CLUSTER
如果目的是整理索引或物理排序，而非单纯回收空间，可以考虑 `CLUSTER` 命令。`CLUSTER` 通常根据索引顺序重写表。对于索引膨胀问题，使用 `REINDEX CONCURRENTLY` 可以在不阻塞查询的情况下重建索引，这是比 `VACUUM FULL` 更精细的维护手段。

### 5. 监控与预警
利用 KingbaseES 的监控体系，建立对表膨胀率的实时预警。
*   监控 `pg_stat_user_tables` 中的 `n_dead_tup`。
*   当死亡元组数超过阈值（如 10 万）或比例超过 10% 时，触发告警，提醒 DBA 介入评估，而不是等到业务变慢时才被动执行 `VACUUM FULL`。

## 结语

`VACUUM FULL` 锁表的本质，是数据库为了保障数据一致性和物理空间回收而做出的必要妥协。在 KingbaseES 中，通过<strong>优先依赖自动清理（Autovacuum）</strong>、<strong>合理配置清理延迟</strong>、<strong>采用分区表架构</strong>以及<strong>精准监控膨胀率</strong>，你可以有效规避锁表风险，在系统维护与业务连续性之间找到最佳平衡点。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
