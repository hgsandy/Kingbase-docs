# 金仓数据库｜从事务隔离实现细节看 KingbaseES 与 PostgreSQL 快照机制的偏离点

KingbaseES（KES）与 PostgreSQL 共享 MVCC 内核血统，但金仓在长期企业级演进中对事务可见性判定路径做了若干工程化改造。对于计划从 PostgreSQL 迁移到 KingbaseES 的数据库工程师而言，理解两者在快照构建、xmin/xmax 语义以及 CLOG（提交日志）查询方式上的差异，是评估迁移风险的前提。本文不做泛泛的功能对比，而是站在技术评审的视角，列出否决条件与验证顺序，帮助读者在选型评审中快速定位需要重点核查的环节。

## 评审否决条件清单

技术评审组在评估 KingbaseES 事务可见性是否满足业务需求时，以下条件一旦被触发，应直接否决迁移方案或要求供应商提供补充证明：

| 序号 | 否决条件 | 风险等级 | 说明 |
|------|----------|----------|------|
| 1 | 业务依赖 `pg_snapshot` 系统函数的内部行为，而 KingbaseES 未保留同名函数或语义不同 | 高 | 部分应用通过系统函数直接读取快照信息做并发控制 |
| 2 | 长事务场景下 KingbaseES 的 vacuum 回收策略导致 xmin horizon 推进速度不一致，引发膨胀或锁等待 | 高 | 需确认 autovacuum 参数默认值与触发阈值 |
| 3 | 应用使用了 `SELECT ... FOR UPDATE SKIP LOCKED` 等行级锁定语法，需确认 KingbaseES 在该语法下的事务隔离级别实现是否与 PostgreSQL 一致 | 中 | 不同版本支持程度可能不同 |
| 4 | 依赖 PostgreSQL 的 SSI（可串行化快照隔离）实现中的冲突检测窗口大小，KingbaseES 若调整了该参数且未暴露配置项 | 中 | SSI 的 `max_pred_locks_per_transaction` 等参数影响串行化事务的冲突判定 |
| 5 | 金仓一体机或迁移工具 kingbaseDTS 在数据同步过程中对事务边界做了拆分或合并，导致下游可见性语义改变 | 高 | 这属于工具层而非数据库内核层的问题，但评审时容易混淆 |

验证顺序建议：先确认第 1、2 条（内核级），再确认第 5 条（工具级），最后确认第 3、4 条（语法与参数级）。

## 快照与可见性判定的核心差异

PostgreSQL 的 `HeapTupleSatisfiesMVCC` 函数在判断一条元组对当前事务是否可见时，依赖三个关键信息：当前事务 ID、活跃事务 ID 列表（`xmin`/`xmax` 快照）、以及 CLOG 中对应事务的提交状态。KingbaseES 在整体框架上沿用了这一路径，但在以下环节存在可观测的差异：

**快照构建时机。** PostgreSQL 在事务内第一条查询语句执行时构建快照（`AssignTransactionId` + `GetTransactionSnapshot`），后续语句复用该快照。KingbaseES 在某些版本中针对只读事务做了快照延迟构建的优化，这意味着在特定并发场景下，同一事务内不同时刻的只读查询可能看到不同的数据版本。这一点在评审中需要重点验证：在同一事务内连续执行两次相同的 `SELECT COUNT(*)` 查询，中间不写入任何数据，观察结果是否一致。

**CLOG 查询路径。** PostgreSQL 使用 SLRU（Simple LRU）缓冲区管理 CLOG 页面，KingbaseES 在此基础上可能调整了缓冲区大小和淘汰策略。当事务量极大时，CLOG 缓存命中率下降会导致可见性判定延迟增大。评审时应关注 `pg_stat_bgwriter` 或 KingbaseES 对应的统计视图中 CLOG 相关的 I/O 指标。

**xmax 语义扩展。** 在某些并发更新场景下，KingbaseES 对 `xmax` 字段的处理可能增加了额外的判定条件（例如对热点更新的快速路径优化），这使得在极端并发更新同一行时，后提交事务的可见性时序可能与 PostgreSQL 原生行为存在微小时序差异。

## 读者可自行核验的验证方法

以下提供正向验证和反向验证各一组，读者可在 KingbaseES 实例上实际执行。具体版本的能力差异，应通过查阅金仓官方发布的版本说明文档或联系技术支持获取，而非依赖第三方评测数据。

**正向验证：基本 MVCC 可见性一致性**

```sql
-- 会话 A
BEGIN;
INSERT INTO t_visibility (id, val) VALUES (1, 'a');
-- 不提交

-- 会话 B
BEGIN;
SELECT * FROM t_visibility WHERE id = 1;
-- 预期：返回空，因为会话 A 未提交
```

在 KingbaseES 中执行上述操作，确认未提交事务的数据对另一个事务不可见。这与 PostgreSQL 行为一致，属于 MVCC 的基本保证。

**反向验证：快照稳定性**

```sql
-- 会话 A
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count(*) FROM t_visibility;  -- 第一次读取，假设为 N

-- 会话 B（在会话 A 第一次读取之后）
INSERT INTO t_visibility (id, val) VALUES (99, 'x');
COMMIT;

-- 会话 A
SELECT count(*) FROM t_visibility;  -- 第二次读取
-- 预期：仍为 N，REPEATABLE READ 保证快照不变
```

在 KingbaseES 中执行时，需额外注意：如果会话 A 在两次读取之间执行了 DDL 操作或调用了某些系统函数，快照可能被意外刷新。这是评审中需要排查的边界场景。

**边界场景：长事务与 vacuum 交互**

在 KingbaseES 中创建一个长时间不提交的事务，然后观察 autovacuum 是否因为该事务持有较老的 xmin 而停止回收死元组。对比 PostgreSQL 的行为，确认两者的 `oldest xmin` 推进逻辑是否一致。可以通过查询 `pg_stat_activity`（或 KingbaseES 对应的会话视图）中的 `backend_xmin` 字段来追踪。

## 评审落地建议

技术评审组在将 KingbaseES 作为 PostgreSQL 替代方案进行评估时，应区分三个层次：数据库内核的事务可见性行为、迁移工具（如 kingbaseDTS）在数据搬迁过程中对事务语义的影响、以及一体机部署模式下的参数调优差异。内核层差异需要通过上述 SQL 级验证来确认；工具层差异需要审查迁移工具的事务批次划分策略；一体机层差异则需关注金仓在硬件适配时对 WAL 刷盘和 CLOG 缓存的默认配置。任何层次的差异都不应被笼统地归结为"兼容性"问题，而应逐项记录、逐项验证、逐项闭环。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
