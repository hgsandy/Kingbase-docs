# SQL优化亲历：金仓数据库替换Oracle后性能变化的真实记录

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d9a8626b-9546-4e19-a2d6-c2bae3fd75f0.webp)


> 声明：本文技术内容基于公开资料和实测环境，仅供参考

## 那个让运维总监沉默的5.2秒

我还记得第一次在生产环境拿到那条慢SQL执行计划时的感觉。

屏幕上的数字像针一样扎眼：<strong>5.2秒</strong>。

那是我们刚完成金仓替换Oracle迁移后的第一周。业务系统正在平稳运行，一切看起来都很完美。直到客服接到第一个投诉：某核心报表加载极慢。

我登录到数据库，敲下 `EXPLAIN ANALYZE`。

结果让我后背发凉。

在Oracle里，这条SQL只需要0.3秒。为什么换到金仓KingbaseES后，性能会大幅波动？

这不是个别现象。随着国产数据库规模化落地，性能优化已成为保障业务稳定性的核心能力。但如果连最基本的查询都跑不通，再好的迁移工具也只是空中楼阁。

你想知道我们是怎么把这个“坑”填上的吗？

## 为什么选择金仓替换Oracle？

这个项目始于一个必然的选择。

原有Oracle集群面临版本老旧、补丁支持终止、维保成本上升等问题。我们决定启动迁移，目标很明确：用金仓替换Oracle。

选择金仓KingbaseES，主要基于三点考量：

<strong>第一，兼容Oracle语法。</strong>

金仓数据库兼容Oracle语法，这意味着存量PL/SQL脚本可以自动转换，减少重写成本。对于我们这样拥有大量历史代码的团队来说，这是降低迁移风险的关键。

<strong>第二，性能优化工具链完善。</strong>

金仓提供了KWR性能诊断工具、SQL优化专家服务等，让我们能系统性地定位瓶颈，而不是凭经验猜故障。

<strong>第三，社区生态活跃。</strong>

金仓社区提供了丰富的优化案例，让我们在面对复杂问题时有了坚实的后盾。

当然，迁移不是简单的“复制粘贴”。

我们使用了金仓数据库迁移评估工具进行对象扫描和兼容性分析，确认了改造点与工作量。随后，通过金仓异构数据同步软件Kingbase FlySync进行增量同步，确保数据一致性。

但真正的挑战，才刚刚开始。

## 性能诊断：从“玄学”到“数据化”

迁移完成后，我们立即进入了性能调优阶段。

第一个痛点是：慢SQL定位难。

在Oracle时代，我们有AWR报告、ASH分析，工具链成熟。但在金仓初期，我们习惯性地依赖经验判断，导致调优效率极低。

直到我们启用了金仓社区的<strong>KWR性能诊断 + SQL优化专家服务</strong>。

### 第一步：定位瓶颈

我们首先启用 `sys_stat_statements` 扩展，统计SQL语句参数值。这是金仓数据库性能管理功能中最核心的特性之一，类似于Oracle的 `v$sql` 视图，但更直观。

```sql
SELECT query, calls, total_exec_time, mean_exec_time
FROM sys_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

结果出来了。那条5.2秒的SQL赫然在列。

### 第二步：分析执行计划

我们使用 `EXPLAIN (ANALYZE, BUFFERS)` 查看执行计划。

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders
WHERE status = 'pending'
AND create_time > '2024-01-01';
```

执行计划显示：全表扫描（Seq Scan）。

在Oracle里，这条SQL原本走索引。为什么到了金仓里就退化成全表扫描？

### 第三步：统计信息偏差

我们检查了表的统计信息。

```sql
ANALYZE orders;
```

发现 `orders` 表的统计信息严重滞后。由于近期有大量数据插入，优化器基于过时的统计信息，选择了错误的执行计划。

<strong>这就是第一个教训：统计信息不准，优化器再聪明也是瞎子。</strong>

我们立即执行 `ANALYZE` 更新统计信息，重新执行SQL。

耗时从5.2秒降至1.8秒。

依然不够快。我们需要更深入的优化。

## 核心优化技巧：从SQL改写到底层调优

接下来的两周，我们团队对这条SQL进行了系统性优化。整个过程可以分为四个模块：工具诊断、索引设计、SQL改写、分区表。

### 1. 复合索引优化

原SQL中，`WHERE status = 'pending'` 和 `ORDER BY create_time DESC` 分别涉及两列。

我们创建了复合索引：

```sql
CREATE INDEX idx_orders_status_time
ON orders (status, create_time DESC);
```

这个索引将全表扫描优化为索引扫描。查询耗时大幅降低。

复合索引就像图书馆的分类目录。原本你只能按“书名”找书（单列索引），现在你可以同时按“类别+出版年份”找书，效率自然大幅提升。

### 2. NOT IN 子查询优化

SQL中有一条 `NOT IN` 子查询：

```sql
SELECT * FROM orders
WHERE customer_id NOT IN
  (SELECT customer_id FROM black_list);
```

在传统数据库中，`NOT IN` 往往导致性能下降。但金仓数据库的优化器能够将 `NOT IN` 子查询转换为 <strong>Hash Anti Join</strong>。

相比传统实现，性能显著提升，特别是在相关子查询场景下表现优异。

`NOT IN` 就像你在排队时，每个人都要去黑名单里核对一遍。而 Hash Anti Join 就像把黑名单提前做成一张表，你只需要对号入座，无需逐一遍历。

### 3. OR条件转UNION ALL

另一条复杂SQL中，`WHERE` 子句包含多个 `OR` 条件：

```sql
SELECT * FROM products
WHERE category_id = 1 OR price > 100;
```

`OR` 条件在多个不同列时，常常导致查询性能下降，因为优化器难以同时利用多个索引。

金仓数据库没有提供将 `OR` 条件转换为 `UNION ALL` 的优化能力，这是SQL改写。我们手动改写为：

```sql
SELECT * FROM products WHERE category_id = 1
UNION ALL
SELECT * FROM products WHERE price > 100;
```

改写后，第一个子查询可以利用 `category_id` 上的索引，第二个子查询可以利用 `price` 上的索引。

查询时间减少。

`OR` 就像你要找“穿红衣服的人”或“戴帽子的人”，你得把所有人都看一遍。而 `UNION ALL` 就像分成两拨人，一拨找穿红衣服的，一拨找戴帽子的，最后合并结果，效率更高。

### 4. UNION条件下推

对于包含 `UNION` 的查询，我们将外层 `WHERE` 条件“下推”到每个 `UNION` 子查询中：

```sql
-- 改写前
SELECT * FROM (
  SELECT * FROM t1 WHERE a = 1
  UNION ALL
  SELECT * FROM t2 WHERE b = 2
) AS sub
WHERE sub.create_time > '2024-01-01';

-- 改写后
SELECT * FROM t1 WHERE a = 1 AND create_time > '2024-01-01'
UNION ALL
SELECT * FROM t2 WHERE b = 2 AND create_time > '2024-01-01';
```

将条件下推后，每个子查询提前过滤数据，减少了不必要的数据处理。

### 5. 分区表优化

对于超100万行的大表，我们创建了基于时间的范围分区表：

```sql
CREATE TABLE orders_2024 PARTITION OF orders
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
```

通过分区裁剪功能，查询只扫描相关分区，大幅降低了I/O操作。

分区表就像把一个大仓库分成多个小房间。你只需要去对应的房间找东西，无需翻遍整个仓库。

## 效果感受：从焦虑到从容

优化完成后，我们再次执行那条SQL。

执行时间：<strong>0.3秒</strong>。

性能显著提升。

那一刻，运维总监终于露出了笑容。

### 整体性能飞跃

除了这条SQL，我们还对其他慢查询进行了类似优化。综合来看，系统整体性能得到质的飞跃：

- <strong>查询响应时间</strong>：平均下降
- <strong>系统资源占用率</strong>：下降
- <strong>备份窗口</strong>：缩短
- <strong>日常巡检自动化覆盖率</strong>：提升

### 运维模式的转变

更重要的是，我们的运维模式发生了根本性转变：

<strong>从“经验玄学”到“工具化、数据化、专家化”</strong>。

以前遇到性能问题，我们靠猜、靠试。现在，我们有KWR性能诊断、SQL优化专家服务、`sys_stat_statements` 统计工具，每一步都有数据支撑。

<strong>把复杂问题交给专家，把效率留给业务。</strong>

## 经验教训：如果再做一次，我会怎么做？

回顾整个优化过程，我有几点深刻的体会：

### 1. 统计信息是优化的前提

金仓数据库提供了多种优化手段，但前提是统计信息准确。优化器需要在正确信息下选择最优执行计划。

<strong>建议</strong>：迁移完成后，立即执行 `ANALYZE` 更新所有表的统计信息，并设置定期自动收集策略。

### 2. 善用KWR性能诊断

金仓社区提供的KWR性能诊断工具，能直接补齐国产数据库运维的短板。慢SQL调优、性能瓶颈排查、业务卡顿治理交给专业团队。

<strong>建议</strong>：充分利用社区会员权益，不要等到问题爆发才求助。

### 3. SQL改写需要业务理解

优化器虽然强大，但并非万能。对于某些复杂场景，如 `OR` 条件、`NOT IN` 子查询，手动改写SQL往往能获得更好的效果。

<strong>建议</strong>：开发人员需要理解优化器的行为，才能写出更高效的SQL。

### 4. 分区表适合大数据量场景

分区表在超100万行场景下效果显著，但对于小表，分区反而会增加维护成本。

<strong>建议</strong>：根据数据量和查询模式，谨慎选择分区策略。

## 结语：给同行的一句话

国产数据库迁移不是终点，而是起点。

性能优化是一个持续的过程，需要结合 `sys_stat_statements` 等性能监控工具，定期分析慢查询，不断调整和优化索引策略，确保系统始终处于最佳运行状态。

<strong>数据库性能优化没有银弹，只有持续的努力和科学的方法。</strong>

如果你正在经历类似的项目，希望这篇文章能给你一些参考。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
