# 金仓数据库 Vacuum 机制详解：如何清理死元

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你有没有遇到过这样的场景：明明在业务数据库中删除了千万级的历史数据，或者频繁更新了大量记录，但磁盘空间却像“装不满的水桶”，始终不降反升？更糟糕的是，随着时间推移，查询响应时间开始变慢，甚至出现了因为锁冲突导致的业务阻塞。对于运维人员来说，这往往不是磁盘真的满了，而是数据库内部产生了大量的“垃圾”——死元组（Dead Tuples），它们占据了存储空间，却不再服务于任何查询。

在金仓数据库（KingbaseES）的日常运维中，这种“只增不减”的空间占用现象非常普遍。许多开发者误以为执行了 `DELETE` 或 `UPDATE` 语句，数据就物理消失了。事实上，在金仓数据库中，这些操作只是标记了旧数据为“死亡”，物理空间依然被占用。如果不及时清理，不仅浪费存储资源，还会导致索引膨胀和查询计划器失效。今天，我们就来深入拆解金仓数据库的 Vacuum 机制，看看它是如何像“清洁工”一样，在业务不间断的情况下，默默完成垃圾回收与空间整理的。

## 一、 为什么你的表会“虚胖”？

想象一下，你正在写一本厚厚的书。每当你修改一段文字，旧的页面并没有被撕掉，而是被折角标记为“无效”。如果你持续修改，这本书里充满了折角的页面。虽然你还能读到有效内容，但书的厚度（磁盘占用）没有变，翻阅效率（查询性能）却大幅下降。

在金仓数据库中，这种“折角页面”就是死元组。

金仓数据库遵循 MVCC（多版本并发控制）机制。当你执行 `UPDATE` 或 `DELETE` 时，数据库并不会立即从磁盘物理删除这些行。相反，它会在原位置标记这些元组为“死亡”，并写入新版本。这意味着，旧的死元组依然占用着物理存储空间，并且可能存在于索引中。

如果表被频繁更新，死元组会不断堆积。这会导致两个严重后果：
1.  <strong>空间浪费</strong>：数据库文件大小持续增长，即使实际有效数据量很小。
2.  <strong>性能下降</strong>：查询时需要扫描更多无用的死元组，导致 I/O 增加，CPU 消耗上升。

因此，<strong>Vacuum 机制</strong>应运而生。它的核心任务就是识别并清理这些死元组，回收空间，并更新统计信息，帮助查询计划器做出更优决策。

## 二、 Vacuum 是什么？通俗理解垃圾回收

<strong>Vacuum</strong>，直译为“真空”，在数据库语境中，它指的是一种<strong>垃圾收集（Garbage Collection）</strong>机制。

在金仓数据库中，Vacuum 主要分为两种模式：<strong>普通 Vacuum</strong> 和 <strong>Full Vacuum</strong>。

### 1. 普通 Vacuum (VACUUM)
这是日常运维中最常用的命令。
*   <strong>动作</strong>：它扫描表，找到死元组，将它们占用的空间标记为“可重用”。
*   <strong>特点</strong>：
    *   <strong>不释放空间给操作系统</strong>：回收的空间保留在表内部，供未来的 `INSERT` 或 `UPDATE` 复用。
    *   <strong>低锁冲突</strong>：它不会获取排他锁，因此可以和普通的读写操作并行执行，几乎不影响业务连续性。
    *   <strong>不压缩表</strong>：表文件的大小（物理字节数）不会减少。

### 2. Full Vacuum (VACUUM FULL)
这是一种激进的重写操作。
*   <strong>动作</strong>：它创建一个全新的空表文件，将当前所有“活”元组拷贝过去，然后删除旧文件。
*   <strong>特点</strong>：
    *   <strong>释放空间给操作系统</strong>：真正减少了磁盘占用。
    *   <strong>高锁冲突</strong>：在执行期间，需要对表获取<strong>排他锁（Access Exclusive Lock）</strong>。这意味着在 Vacuum Full 执行期间，该表无法进行任何读写操作。
    *   <strong>耗时较长</strong>：需要重写整个表，I/O 开销巨大。

<strong>类比</strong>：
*   <strong>普通 Vacuum</strong> 就像整理房间，把废弃的报纸扔进垃圾桶（可回收箱），房间看起来整洁了，但房间总面积没变。
*   <strong>Full Vacuum</strong> 就像搬新家，把所有有用的家具搬到新房子，扔掉旧房子。虽然舒服，但搬家过程（锁表）期间不能住人。

## 三、 深入原理：Autovacuum 与 冻结机制

在金仓数据库中，手动执行 Vacuum 虽然有效，但在高并发生产环境中，DBA 不可能时刻盯着每张表。因此，金仓提供了 <strong>Autovacuum（自动真空）</strong> 守护进程。

### Autovacuum 的工作原理
Autovacuum 是一个后台进程，它监控数据库中的活动情况。当某张表的死元组比例超过阈值（由 `autovacuum_vacuum_threshold` 和 `autovacuum_vacuum_scale_factor` 控制）时，Autovacuum 会自动触发 Vacuum 操作。

<strong>关键参数解析</strong>：
*   <strong>`autovacuum_vacuum_threshold`</strong>：基础阈值。
*   <strong>`autovacuum_vacuum_scale_factor`</strong>：缩放因子。
*   计算公式通常为：`阈值 = autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor * 表中的总元组数`。

这意味着，表越大，自动触发的阈值越高，以避免对小表过于频繁的清理。

### 防止事务 ID 回卷：Freeze 机制
除了清理死元组，Vacuum 还有一个极其重要的功能：<strong>冻结（Freeze）</strong>。
金仓数据库使用 32 位的事务 ID（XID）来追踪事务。XID 会循环使用。如果某个事务 ID 过于久远，数据库为了防止“回卷”（即新旧 XID 混淆导致数据误删或误读），会强制将老事务中的元组“冻结”。
冻结后的元组，对所有事务都可见，且不再需要 MVCC 版本链维护。这大大减轻了 Vacuum 的压力，并防止了因 XID 耗尽导致的数据库“停摆”。

<strong>以金仓数据库为例，其架构实现方案是</strong>：在金仓数据库中，Autovacuum 不仅清理死元组，还会主动对超过 `autovacuum_freeze_min_age` 参数的元组执行冻结操作。这一机制确保了数据库在长期运行后，不会因为事务 ID 耗尽而崩溃。

## 四、 实战应用：KingbaseES 中的 Vacuum 最佳实践

在实际项目中，如何正确使用 Vacuum？以下是基于 KingbaseES 的最佳实践指南。

### 1. 日常维护：启用并调优 Autovacuum
对于绝大多数 OLTP（在线事务处理）场景，<strong>不要手动执行 Vacuum，而是依赖 Autovacuum</strong>。

<strong>在 KingbaseES 中，你可以通过以下方式配置：</strong>
在 `kingbase.conf` 或系统级配置中，调整以下参数以匹配你的业务负载：

```sql
-- 启用自动真空
SET autovacuum = on;

-- 调整阈值：对于写密集型表，降低触发阈值
ALTER TABLE your_table SET (autovacuum_vacuum_scale_factor = 0.05);
```

*   <strong>建议</strong>：如果某张表更新极其频繁，可以将 `autovacuum_vacuum_scale_factor` 从默认的 `0.2` 降低到 `0.05` 甚至更低，确保死元组及时清理。

### 2. 处理表膨胀：何时使用 VACUUM FULL？
当发现表文件异常巨大，且业务允许短暂停机维护时，可以使用 `VACUUM FULL`。

<strong>注意</strong>：`VACUUM FULL` 会锁表。在生产高峰期严禁使用。

```sql
-- 仅在维护窗口期执行
VACUUM FULL VERBOSE your_table;
```

<strong>金仓数据库的运维优势</strong>：
金仓提供了集中运维管控平台。DBA 可以通过监控工具发现表膨胀率超过阈值且 Autovacuum 未能及时清理时，可手动执行 Vacuum 命令，或登录服务器调整该表的 Autovacuum 策略。

### 3. 结合 ANALYZE 更新统计信息
Vacuum 和 Analyze 经常一起使用。`VACUUM` 清理空间，`ANALYZE` 更新数据分布统计信息。统计信息不准确会导致查询计划器选择错误的执行计划（如本该走索引却走了全表扫描）。

<strong>最佳实践命令</strong>：
```sql
VACUUM ANALYZE your_table;
```
在金仓数据库中，`VACUUM ANALYZE` 可同时清理空间和更新统计信息。Autovacuum 也会自动触发 Analyze，但你可以针对大表单独执行，以确保统计信息的实时性。

### 4. 避免长事务阻塞 Vacuum
<strong>这是一个常见的行业挑战</strong>：如果有一个长事务（Long Transaction）一直未提交，它会阻止 Vacuum 清理它可能访问到的死元组，甚至阻止 Freeze 操作。

<strong>解决方案</strong>：
*   <strong>应用层</strong>：确保事务及时提交或回滚，避免持有连接过久。
*   <strong>监控层</strong>：利用金仓数据库的慢 SQL 分析和性能监控工具，识别长期未提交的事务。
*   <strong>配置限制</strong>：设置 `idle_in_transaction_session_timeout`，自动终止长时间空闲的事务。

## 结语

Vacuum 是金仓数据库保持健康运行的“隐形守护者”。理解它，意味着你掌握了平衡存储效率与查询性能的关键钥匙。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
