# 金仓数据库｜KingbaseES Vacuum 机制与表空间管理最佳实践

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/46a8ff3d-f960-459b-98eb-1f7fd3c634e6.webp)


你是否遇到过这样的场景：业务系统运行一段时间后，数据库磁盘空间告急，但查询速度却越来越慢？明明没有写入大量新数据，为什么表文件还在不断膨胀？在 KingbaseES（金仓数据库）的日常运维中，这往往不是硬件瓶颈，而是由于数据库内部“垃圾堆积”未被及时清理导致的。

很多开发者以为删除数据就是释放空间，殊不知在 KingbaseES 中，被删除或更新废弃的元组（Tuple）并不会立即从物理文件中移除。如果缺乏对 Vacuum 机制和表空间管理的深入理解，这些“僵尸数据”会持续占用存储资源，甚至导致索引失效、查询计划错误。本文将通过三个关键步骤，带你掌握 KingbaseES 的 Vacuum 清理机制与表空间治理最佳实践。

## 一、 为什么你的表空间会“只增不减”？

在关系型数据库中，数据的更新和删除并非物理上的“擦除”，而是一种逻辑标记。

想象一下，KingbaseES 的数据文件就像一本厚厚的账本。当你修改某一行记录时，数据库并没有把旧的那一行撕掉重写，而是在新页面上写下新值，并将旧行标记为“死亡元组”（Dead Tuple）。当你执行 `DELETE` 或 `UPDATE` 操作时，这些死亡元组依然占据着磁盘空间，直到下一次清理动作发生。

这种机制带来了两个直接后果：
1. <strong>表膨胀</strong>：表文件体积远超实际有效数据量。
2. <strong>查询性能下降</strong>：查询引擎在扫描表时，需要逐个判断元组是否可见（Visible），大量的死亡元组增加了 I/O 负担和 CPU 开销。

这就是为什么你经常发现，即使删除了 90% 的数据，表文件的大小却几乎没有变化。如果不进行主动管理，表空间的使用效率将急剧降低。

## 二、 Vacuum 机制的核心原理与分类

要解决表空间膨胀，必须理解 KingbaseES 中的 `VACUUM` 命令。简单来说，`VACUUM` 的作用就是回收由死亡元组占用的存储空间，并根据需要分析数据库以优化查询计划。

在 KingbaseES 中，`VACUUM` 主要分为两种形式，它们的行为和适用场景截然不同：

### 1. 简单 VACUUM（非阻塞清理）

这是日常运维中最常用的方式。

*   <strong>行为逻辑</strong>：它仅仅标记死亡元组为“可重用空间”，并在表文件的空闲空间映射（Free Space Map）中记录这些位置。
*   <strong>锁机制</strong>：它不会获取排他锁，因此可以与表的普通读写操作并行执行。
*   <strong>空间去向</strong>：被回收的空间<strong>不会</strong>立即归还给操作系统，而是保留在该表中，供未来的插入操作重用。

<strong>类比</strong>：这就像整理书架，你把旧书抽出来，放在旁边的“暂存区”。书架整体没变小，但腾出了位置给新书。

### 2. VACUUM FULL（阻塞式重组）

*   <strong>行为逻辑</strong>：它将表的整个内容重写到一个新的磁盘文件中，并去除所有死亡元组和多余空间。
*   <strong>锁机制</strong>：在处理期间，要求在每个表上保持<strong>排他锁</strong>（AccessExclusiveLock）。这意味着在执行期间，该表无法被任何读写操作访问。
*   <strong>空间去向</strong>：未被使用的空间被真正归还给操作系统，表文件体积显著缩小。

<strong>类比</strong>：这就像把书架上的所有书搬到一个新书架，只保留有用的书，旧书架彻底销毁，空间完全释放。

> <strong>关键区别</strong>：简单 `VACUUM` 适合高频更新的在线业务，因为它不阻塞业务；`VACUUM FULL` 适合低频维护窗口，用于彻底收缩表文件。

在 KingbaseES 中，`autovacuum` 守护进程会自动处理大部分常规清理工作。但在涉及表空间管理时，手动干预和合理配置依然至关重要。

## 三、 深入分析：表空间与 Vacuum 的协同效应

表空间（Tablespace）是 KingbaseES 中用于存储数据库对象（如表、索引）的物理位置。它实现了逻辑存储结构与物理文件路径的映射。

### 1. 表空间的继承机制

KingbaseES 具有清晰的默认表空间继承机制，层级如下：
1.  <strong>系统级</strong>：通过参数 `default_tablespace` 设置。
2.  <strong>数据库级</strong>：创建数据库时可指定 `TABLESPACE`。
3.  <strong>用户/模式级</strong>：用户或对象创建时可显式指定。

<strong>最佳实践</strong>：建议为重要应用创建专用表空间，实现数据文件的物理隔离。例如，将高频读写的交易表与历史归档表存放在不同的物理磁盘上，以平衡 I/O 负载。

### 2. Vacuum 对表空间的影响

虽然简单 `VACUUM` 不归还空间给 OS，但它会影响表空间内的文件分布。如果某个表空间中的表频繁更新，会导致该空间下的文件碎片化严重。此时，结合 `VACUUM FULL` 或部分新版本提供的非阻塞空间治理工具，可以优化物理存储布局。

```sql
-- 传统阻塞式清理
VACUUM FULL VERBOSE public.order_data;

-- 非阻塞空间治理工具示例（适用于支持该功能的版本）
-- 具体函数名称及用法请参考对应版本的官方文档
```

后者适合在业务高峰期或无法停机维护的场景下使用，通过后台异步方式回收空间，减少了对在线业务的影响。

## 四、 3步掌握表空间管理与 Vacuum 最佳实践

结合 KingbaseES 的特性，以下是落地表空间治理的三步法：

### 第一步：合理规划表空间，实现物理隔离

不要将所有表都放在默认表空间（`pg_default`）。

*   <strong>策略</strong>：根据业务重要性、访问频率和 I/O 需求，划分多个表空间。
*   <strong>操作</strong>：
    ```sql
    CREATE TABLESPACE fast_disk LOCATION '/data/fast_storage';
    CREATE TABLE transaction_log TABLESPACE fast_disk;
    ```
*   <strong>收益</strong>：将高频写入的日志表与只读分析表物理分离，避免 I/O 争抢，提升整体吞吐能力。

### 第二步：配置 Autovacuum 参数，自动化日常清理

依赖 `autovacuum` 是维持数据库健康的基础。KingbaseES 的 `autovacuum` 工具会自动进行例行的清理维护。

*   <strong>关键参数</strong>：
    *   `autovacuum_vacuum_threshold`：触发简单 Vacuum 的死亡元组阈值。
    *   `autovacuum_vacuum_scale_factor`：相对于表大小的触发比例。
    *   `autovacuum_max_workers`：并发清理进程数。
*   <strong>建议</strong>：对于高频更新的大表，适当调小 `scale_factor`，使其更频繁地触发简单 `VACUUM`，防止表过度膨胀。

### 第三步：定期执行深度清理，优化存储效率

对于长期运行的核心业务表，定期执行深度清理是必要的。

*   <strong>常规维护</strong>：在业务低峰期，执行 `VACUUM ANALYZE`。这不仅清理垃圾，还更新系统目录统计信息，帮助查询规划器做出更优的选择。
*   <strong>空间回收</strong>：当表文件膨胀超过正常阈值（如超过数据量的 2-3 倍），且业务允许短暂停服时，使用 `VACUUM FULL` 或相应的非阻塞治理工具进行空间收缩。
*   <strong>验证</strong>：清理后，通过查询 `pg_class` 系统表，对比 `relpages` 和 `reltuples`，验证空间回收效果。

在 KingbaseES 中，你可以通过 KingbaseES 自带的管理工具或第三方运维平台，监控各表的 Vacuum 状态和表空间使用率，实现可视化的空间治理。

## 结语

KingbaseES 的 Vacuum 机制与表空间管理是数据库性能优化的基石。通过<strong>合理划分表空间</strong>、<strong>自动化日常清理</strong>和<strong>定期深度治理</strong>，你可以有效避免表膨胀，确保数据库长期稳定高效运行。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
