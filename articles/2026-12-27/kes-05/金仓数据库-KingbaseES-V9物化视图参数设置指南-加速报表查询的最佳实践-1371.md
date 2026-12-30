# 金仓数据库｜KingbaseES V9物化视图参数设置指南：加速报表查询的最佳实践

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/af7d7b70-46dd-474f-8614-df35522d9dfd.webp)


你是否经常遇到这样的困扰：每天早上9点，报表系统准时弹出“查询超时”的警告框？那些涉及多表关联、复杂聚合的SQL语句，在数据量稍大时就像陷进了泥潭，跑一次要十几秒甚至更久。对于运维人员来说，这不仅是性能问题，更是业务连续性的隐患；对于开发者来说，这意味每次都要面对数据库资源的剧烈抖动和用户的抱怨。

其实，这并非数据库“变慢”了，而是查询策略需要升级。在数据库内核设计中，有一种被称为“物化视图”（Materialized View）的机制，它通过预先计算并存储查询结果，将原本需要实时计算的复杂查询转化为简单的表扫描操作。在 KingbaseES V9 中，通过合理设置物化视图参数，可以显著提升报表查询性能。

## 什么是物化视图？从“现算”到“预存”的思维转变

要理解物化视图，我们不妨把它想象成一家餐厅的“预制菜”窗口。

普通的视图（View）就像是一份“菜谱”。每次顾客点单，厨师（数据库查询优化器）都要根据菜谱，从冰箱里拿出新鲜食材（基表数据），现场切配、烹饪。如果这道菜是复杂的“佛跳墙”（多表关联+聚合），每次都要花很长时间。虽然食材永远是最新的，但等待时间让顾客难以忍受。

而物化视图，就是餐厅提前做好的“预制菜”。厨师在闲时（比如凌晨）就把佛跳墙做好，装在特定的容器里（物理表），贴上标签（查询定义）。当顾客点单时，服务员直接从货架上取下预制菜加热上桌。顾客几乎不用等待，但问题是，如果冰箱里的食材变了，预制菜还是昨天的味道，如何保证新鲜度？

在 KingbaseES V9 中，物化视图是一种特殊的物理表，它将查询的预计算结果持久化存储在磁盘上。与视图不同，它存储的是数据快照，而非查询定义。数据不会自动与基表保持实时一致，需要通过执行刷新命令来更新数据。

这种机制特别适用于以下场景：
- <strong>数据更新频率低</strong>：如每天只更新一次的基础数据。
- <strong>查询频率高</strong>：如实时大屏、月度报表、运营分析。
- <strong>计算复杂</strong>：涉及大量的表连接、分组聚合、窗口函数。

## 核心参数与刷新策略：在速度与新鲜度之间寻找平衡

在 KingbaseES V9 中，物化视图的强大之处在于其灵活的刷新参数设置。理解这些参数，是掌握物化视图的关键。

### 1. 基础刷新：`REFRESH MATERIALIZED VIEW`

这是最基础的刷新方式。执行该命令时，数据库会重新执行创建物化视图时的查询语句，用最新结果覆盖旧数据。

<strong>关键限制</strong>：默认情况下，刷新期间会<strong>阻塞</strong>对物化视图的查询。这意味着，如果刷新过程耗时较长，生产环境的报表查询可能会暂时不可用。

### 2. 并发刷新：`CONCURRENTLY` 选项

为了解决阻塞问题，KingbaseES V9 支持 `CONCURRENTLY` 选项。

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_report;
```

<strong>工作原理</strong>：并发刷新会先构建一份新的数据副本，待构建完成后，再原子性地切换到新数据。在这个过程中，旧的查询可以继续访问旧数据，新的查询也可以开始访问新数据（取决于具体实现细节，通常表现为不阻塞）。

<strong>适用条件</strong>：
- 物化视图上必须存在<strong>唯一索引</strong>。
- 不能与 `WITH NO DATA` 一起指定。
- 适合生产环境，尤其是报表场景，确保业务不中断。

### 3. 刷新模式：`FORCE` vs `FAST`

在 KingbaseES 的图形化管理工具或参数配置中，你通常会看到刷新方式的选项：

- <strong>FORCE（默认）</strong>：强制刷新。如果支持增量刷新，则执行增量刷新；否则执行全量刷新。
- <strong>FAST</strong>：增量刷新。仅刷新自上次刷新以来的 DML 操作。
  - <strong>前提条件</strong>：需要配置逻辑复制槽。
  - <strong>限制</strong>：不能与 `WITH NO DATA`、`CONCURRENTLY` 一起指定。
- <strong>COMPLETE</strong>：全量刷新。每次基表修改后，对物化视图全表删除，再根据查询重新生成数据。速度较慢，但最稳妥。

<strong>注意</strong>：KingbaseES 目前<strong>不支持</strong>物化视图的自动更新与增量更新功能（指自动感知基表变化并触发刷新）。因此，`FAST` 刷新虽然速度快，但需要 DBA 手动或定时任务触发，且必须确保基表日志的维护。在原始数据表更新频率较高，导致物化视图刷新成本增加的情况下，使用物化视图可能并非理想选择。

## 深入原理：为什么物化视图能加速查询？

从数据库内核的角度来看，物化视图加速查询的本质是<strong>以空间换时间</strong>，并<strong>消除重复计算</strong>。

### 1. 物理存储与索引加速

普通视图在查询时，优化器会将其转换为对基表的查询，可能涉及多次扫描、排序和连接。而物化视图是一个真实的物理表，数据已经预先计算并存储。

在 KingbaseES V9 中，你可以在物化视图上创建普通索引或唯一索引。例如：

```sql
CREATE MATERIALIZED VIEW mv_sales_summary AS
SELECT product_id, SUM(amount) as total_sales
FROM sales
GROUP BY product_id;

CREATE UNIQUE INDEX idx_mv_sales_product ON mv_sales_summary (product_id);
```

当查询 `SELECT * FROM mv_sales_summary WHERE product_id = 1001` 时，数据库可以直接通过 `idx_mv_sales_product` 索引定位到数据，避免了全表扫描和聚合计算。

### 2. 预计算与缓存效应

物化视图在创建时（`CREATE MATERIALIZED VIEW ... AS SELECT ...`）会立即执行一次查询，将结果持久化到磁盘。这相当于将复杂的计算结果缓存到了磁盘上。

对于涉及外部数据源（如通过 `file_fdw` 外部表导入的大文件）或跨库关联的查询，物化视图的优势尤为明显。例如，将大型外部数据文件通过外部表引入，并创建物化视图进行预聚合，可以避免每次查询都扫描巨大的外部文件。

### 3. 数据一致性挑战

物化视图最大的挑战在于<strong>数据一致性</strong>。由于数据不是实时同步的，刷新间隔内的数据变化会导致查询结果滞后。

在 KingbaseES V9 中，你需要权衡：
- <strong>实时性要求高</strong>：不建议使用物化视图。
- <strong>更新频率低</strong>：如每天一次，适合使用物化视图。
- <strong>查询频率高</strong>：如每秒数百次查询，物化视图能显著降低基表压力。

## 实践应用：在 KingbaseES V9 中配置物化视图

在实际项目中，如何正确地创建和刷新物化视图？以下是一个基于 KingbaseES V9 的完整实践案例。

### 场景描述

某金融机构需要生成一份每日销售报表，涉及销售表（sales）和产品表（products）的关联，以及金额聚合。基表数据每天凌晨更新一次，但报表需要在白天实时查询。

### 步骤 1：创建物化视图

首先，创建物化视图并立即执行查询，将结果持久化。

```sql
-- 创建物化视图，带数据
CREATE MATERIALIZED VIEW mv_daily_sales AS
SELECT
    p.product_name,
    s.sale_date,
    SUM(s.amount) as total_amount,
    COUNT(s.id) as transaction_count
FROM sales s
JOIN products p ON s.product_id = p.id
GROUP BY p.product_name, s.sale_date;
```

### 步骤 2：创建唯一索引

为了支持并发刷新和加速查询，必须创建唯一索引。

```sql
-- 创建唯一索引，这是使用 CONCURRENTLY 刷新的前提
CREATE UNIQUE INDEX idx_mv_daily_sales ON mv_daily_sales (product_name, sale_date);
```

### 步骤 3：配置刷新策略

在 KingbaseES V9 中，你可以通过执行 `REFRESH MATERIALIZED VIEW` 命令来管理刷新，并根据需要指定 `CONCURRENTLY` 或 `FAST` 等选项。

<strong>手动刷新</strong>：
```sql
-- 普通刷新（会阻塞查询）
REFRESH MATERIALIZED VIEW mv_daily_sales;

-- 并发刷新（不阻塞查询，需有唯一索引）
REFRESH MATERIALIZED VIEW CONCURRENTLY mv_daily_sales;
```

<strong>图形化操作</strong>：
在数据库管理工具中，右键点击物化视图，选择“刷新数据”。你可以选择刷新选项、刷新方式和刷新模式。对于日常报表，推荐设置为手动刷新，并在凌晨业务低峰期执行并发刷新。

### 步骤 4：性能验证

对比刷新前后的查询性能：

- <strong>原始聚合查询耗时</strong>：较长（涉及多表关联和聚合）。
- <strong>物化视图查询耗时</strong>：较短（直接索引扫描）。

性能得到显著提升。

## 结语

物化视图是 KingbaseES V9 中用于加速报表查询的利器，其核心在于<strong>预计算、物理存储、索引加速</strong>和<strong>灵活刷新</strong>。通过合理设置 `CONCURRENTLY`、`FAST` 等参数，你可以在保证数据新鲜度的同时，实现查询性能的飞跃。记住，物化视图不是银弹，它最适合<strong>更新少、查询多、计算复杂</strong>的场景。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
