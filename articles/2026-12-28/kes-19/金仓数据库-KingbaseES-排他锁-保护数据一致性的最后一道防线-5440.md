# 金仓数据库｜KingbaseES 排他锁：保护数据一致性的最后一道防线

![文章示意图](https://ewidget.top/media/3e618d69e88efc0d77c4a5ee.png)

在企业的日常业务中，数据库就像是存放核心账本的金库。想象一下，如果你正在修改一笔关键的财务数据，而同事恰好在这同一秒试图删除这张表，或者系统管理员正在进行表结构的升级，这时候会发生什么？数据可能会损坏，业务可能会中断，甚至导致整个系统崩溃。这种“同时操作”带来的冲突，就是数据库需要解决的核心问题之一。

当你面对 KingbaseES（简称 KES）时，你是否想过：为什么有时候一个简单的 `DROP TABLE` 命令会卡住不动，等待很久？为什么在业务高峰期，某些查询或更新操作会变慢？这背后往往隐藏着一个关键机制在起作用——锁机制，特别是“排他锁”。

本文将为你深入解析 KingbaseES 中的排他约束技术，重点剖析 ACCESS EXCLUSIVE（访问排他锁）这一“最强约束”锁。通过理解它是如何工作的，你将能够更从容地应对数据库运维中的阻塞问题，优化系统性能。

## 什么是“排他锁”？

在数据库的世界里，锁（Lock）是为了保护数据一致性而引入的一种机制。当多个用户或进程同时访问同一份数据时，数据库必须确保它们不会互相干扰。

如果把数据库比作一栋办公楼，<strong>用户连接控制</strong>就像是门禁系统，决定谁能进入大楼；而<strong>对象访问权限</strong>则是每一间办公室的门锁，决定谁能在办公室里做什么。而<strong>锁机制</strong>，则是办公室内部的工作协调规则：当你在里面修改文件时，别人是只能看，还是必须等你出来才能进？

<strong>排他锁（Exclusive Lock）</strong>，通俗地说，就是“我占用时，谁也不许进”的规则。

在 KingbaseES 中，锁有着严格的分类和粒度。从粒度上看，有表级锁、行级锁等；从模式上看，有共享锁（Shared Lock）和排他锁（Exclusive Lock）。

*   <strong>共享锁（如 ACCESS SHARE）</strong>：就像图书馆的阅览座位。你可以坐下看书（查询/SELECT），其他人也可以坐下看书，大家互不干扰。
*   <strong>排他锁（如 ACCESS EXCLUSIVE）</strong>：就像图书馆的“包场”状态。一旦有人包场（执行某些修改结构或强锁定操作），其他人既不能进来看书，也不能进来占座，必须等包场的人离开。

KingbaseES 基于自主可控内核进行深度优化与扩展，支持模块化设计和多种语法结构的灵活扩展。其锁机制的设计，正是为了在保障高并发的同时，确保数据操作的原子性和一致性。

## 核心机制：ACCESS EXCLUSIVE 锁

在众多锁中，<strong>ACCESS EXCLUSIVE（访问排他锁）</strong> 是最严格、最“霸道”的一种锁。理解它，是理解 KingbaseES 排他约束技术的关键。

### 1. 什么是 ACCESS EXCLUSIVE 锁？

当 KingbaseES 对某张表加上 ACCESS EXCLUSIVE 锁时，意味着：
*   当前会话拥有该表的<strong>独占访问权</strong>。
*   任何其他会话，无论是想读取（SELECT）、修改（INSERT/UPDATE/DELETE），还是想修改表结构（ALTER/DROP），都必须等待当前会话释放锁。

简单来说，<strong>持有 ACCESS EXCLUSIVE 锁的会话，是这张表的“唯一主宰”</strong>。

### 2. 哪些操作会触发 ACCESS EXCLUSIVE 锁？

并非所有操作都会触发这种强锁。通常，涉及<strong>表结构变更</strong>或<strong>强一致性保障</strong>的操作会触发它。常见的触发场景包括：

*   <strong>DDL 操作</strong>：如 `ALTER TABLE`（修改表结构）、`DROP TABLE`（删除表）、`TRUNCATE TABLE`（清空表）。
*   <strong>VACUUM FULL</strong>：执行全量垃圾回收。
*   <strong>REINDEX</strong>：重建索引。
*   <strong>LOCK TABLE ... ACCESS EXCLUSIVE</strong>：显式请求排他锁。

这些操作通常耗时较长，或者对数据的一致性要求极高，因此数据库必须确保在操作期间，没有其他任何会话能干扰这张表。

### 3. 锁冲突矩阵：谁和谁不能共存？

理解锁冲突，关键在于看“谁冲突谁”。在 KingbaseES 中，ACCESS EXCLUSIVE 锁与<strong>几乎所有其他锁</strong>都冲突。

| 锁模式 | 名称 | 与 ACCESS EXCLUSIVE 的关系 | 典型触发场景 |
| :--- | :--- | :--- | :--- |
| <strong>ACCESS SHARE</strong> | 访问共享锁 | <strong>冲突</strong> | `SELECT`（普通查询） |
| <strong>ROW SHARE</strong> | 行共享锁 | <strong>冲突</strong> | `SELECT FOR UPDATE/SHARE` |
| <strong>ROW EXCLUSIVE</strong> | 行排他锁 | <strong>冲突</strong> | `INSERT` / `UPDATE` / `DELETE` |
| <strong>SHARE UPDATE EXCLUSIVE</strong> | 共享更新排他锁 | <strong>冲突</strong> | `VACUUM`（不含 FULL） |
| <strong>SHARE</strong> | 共享锁 | <strong>冲突</strong> | `CREATE INDEX` |
| <strong>SHARE ROW EXCLUSIVE</strong> | 共享行排他锁 | <strong>冲突</strong> | 同时需要读和写 |
| <strong>EXCLUSIVE</strong> | 排他锁 | <strong>冲突</strong> | 某些特定的并发控制场景 |
| <strong>ACCESS EXCLUSIVE</strong> | 访问排他锁 | <strong>冲突</strong> | `ALTER` / `DROP` / `TRUNCATE` |

<strong>关键结论</strong>：只要有一张表被加上了 ACCESS EXCLUSIVE 锁，<strong>所有</strong>其他的锁请求（无论是读还是写）都会被阻塞，直到该锁释放。这就是为什么有时候一个简单的 `DROP TABLE` 会让整个业务系统“卡死”的原因。

## 排他锁的实际影响与运维实战

理解了原理，我们来看看在真实场景中，排他锁会带来什么问题，以及如何应对。

### 1. 业务阻塞的典型场景

假设你正在运行一个报表生成任务，该任务需要每天凌晨对一张历史大表执行 `TRUNCATE` 操作以清理旧数据。

*   <strong>凌晨 2:00</strong>：报表任务启动，对 `history_table` 施加 ACCESS EXCLUSIVE 锁，开始 `TRUNCATE`。
*   <strong>凌晨 2:05</strong>：此时，业务系统正常收到用户请求，尝试查询 `history_table` 中的数据。
*   <strong>结果</strong>：查询请求被阻塞！因为它需要 ACCESS SHARE 锁，而该锁与表上已有的 ACCESS EXCLUSIVE 锁冲突。用户会看到页面加载缓慢，甚至超时。

这就是排他锁带来的“副作用”：<strong>它保护了数据一致性，但牺牲了并发性</strong>。

### 2. 如何排查锁阻塞？

当发现业务变慢或查询卡住时，DBA 需要通过监控工具来定位是否由锁冲突引起。

在 KingbaseES 中，你可以使用以下命令来查看当前的锁等待情况：

```sql
-- 查看当前正在等待锁的会话
SELECT * FROM pg_locks WHERE granted = false;

-- 查看持有锁的会话信息
SELECT * FROM pg_locks WHERE granted = true;
```

通过这些系统视图，你可以清晰地看到是谁持有了排他锁，又是谁在等待。这有助于你判断是业务逻辑问题，还是运维操作不当。

### 3. 最佳实践：如何减少排他锁的影响？

虽然排他锁无法完全避免，但可以通过以下策略来减少其对业务的影响：

*   <strong>避免在业务高峰期执行 DDL</strong>：将 `ALTER`、`DROP`、`TRUNCATE` 等操作安排在业务低峰期（如凌晨或周末）执行。
*   <strong>使用 `VACUUM` 代替 `VACUUM FULL`</strong>：`VACUUM FULL` 会获取 ACCESS EXCLUSIVE 锁，而普通的 `VACUUM` 只获取 ShareUpdateExclusive 锁，冲突范围小得多。
*   <strong>合理设计表结构变更</strong>：如果必须修改表结构，考虑使用“在线 DDL”工具（如 `pt-online-schema-change` 的思想，虽然 KES 原生支持部分在线变更，但复杂变更仍需小心），或者采用双表切换的方式。
*   <strong>缩短事务时间</strong>：确保持有锁的事务尽快提交或回滚。长事务会长时间占用排他锁，增加其他会话阻塞的概率。

## 结语

KingbaseES 的排他约束技术，特别是 ACCESS EXCLUSIVE 锁，是数据库保障数据一致性的基石。它像一位严厉的“保安”，在关键时刻确保数据不被干扰，但也可能因为过于严格而阻塞其他正常的访问。

作为 DBA 或开发者，理解锁的机制和冲突规则，不是为了避开它，而是为了<strong>更好地使用它</strong>。通过合理规划操作时间、优化事务逻辑、合理使用系统监控，你可以在保证数据安全的同时，最大化系统的并发性能。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

### FAQ

### Q：为什么我的 SELECT 查询会被阻塞？

A：如果查询涉及的表上存在未释放的 ACCESS EXCLUSIVE 锁（例如某个 DDL 操作卡住或长事务未提交），那么 SELECT 查询也需要获取 ACCESS SHARE 锁，两者冲突，导致查询阻塞。

### Q：如何查看当前数据库中有哪些排他锁？

A：可以通过查询 `pg_locks` 系统视图，筛选 `mode` 为 `AccessExclusiveLock` 的记录来查看。同时结合 `pg_stat_activity` 可以查看持有锁的会话详情。

### Q：VACUUM FULL 和普通 VACUUM 在锁机制上有什么区别？

A：`VACUUM FULL` 需要获取 ACCESS EXCLUSIVE 锁，会阻塞所有读写；而普通 `VACUUM` 只需要获取 ShareUpdateExclusive 锁，允许并发的 SELECT 和 INSERT/UPDATE/DELETE 操作，冲突范围小得多。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
