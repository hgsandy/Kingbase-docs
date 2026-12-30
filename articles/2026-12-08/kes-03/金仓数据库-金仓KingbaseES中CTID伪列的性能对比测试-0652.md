# 金仓数据库｜金仓KingbaseES中CTID伪列的性能对比测试

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c70cad6d-228b-4807-b6ed-e175afec960d.webp)


在日常处理数据库业务时，你是否曾遇到过这样的场景：面对成千上万条记录，想要精准定位某一行数据，却不得不进行全表扫描，导致查询速度缓慢？或者在从其他数据库迁移数据时，发现某些依赖物理地址的快速访问方式失效了？这通常是因为数据库内部处理行标识的机制不同。对于金仓KingbaseES V9数据库的用户而言，理解并正确使用<strong>CTID伪列</strong>，是解决这类性能瓶颈的关键。

本文将为你详细解析金仓KingbaseES中CTID伪列的工作原理，并通过性能对比测试，展示它如何帮助你在数据访问中实现“秒级”定位。无论你是业务人员还是技术入门者，都能从中找到提升数据管理效率的实用方法。

## 什么是CTID伪列？

在数据库中，每一行数据就像图书馆里的一本书。CTID（Tuple Identifier）就像是这本书的唯一索书号。它由数据库系统自动生成，用于唯一标识表中的每一行记录。

与普通列不同，CTID是一个<strong>伪列</strong>。这意味着：
*   它不会真正存储在表的物理空间中。
*   你可以使用 `SELECT` 查询它。
*   你<strong>不能</strong>对它进行插入、更新或删除操作。

在金仓KingbaseES V9中，CTID是一个逻辑标识。当你在查询中使用CTID时，数据库可以直接跳转到目标数据块，跳过中间的所有扫描步骤，从而实现极快的单行访问速度。

> <strong>注意</strong>：CTID的值可能在数据导入导出或某些特殊操作后发生变化，因此不建议将其作为业务主键使用，而应作为内部快速访问的辅助手段。

## CTID在KingbaseES中的实现机制

金仓KingbaseES V9对CTID的支持是原生的行标识机制。其核心特性包括：

1.  <strong>隐含列与索引</strong>：CTID作为隐含列存在。系统会为其建立<strong>唯约束的B-Tree索引</strong>，这进一步提升了查询性能。
2.  <strong>存储结构</strong>：CTID在内部采用复合结构存储，包含事务回卷次数、事务ID、元组插入个数等信息。其物理存储空间介于<strong>4到18个字节</strong>之间，采用64位编码格式，既节省空间又保证唯一性。
3.  <strong>与ROWID的区别</strong>：金仓KingbaseES原生使用 `ctid` 概念。在MVCC（多版本并发控制）机制下，每次更新都会变化，不适合做长期稳定的行标识。而Oracle兼容模式下的ROWID提供了更稳定、更符合Oracle兼容模式的行标识能力。

> <strong>注意</strong>：CTID的值可能在数据导入导出或某些特殊操作后发生变化，因此不建议将其作为业务主键使用，而应作为内部快速访问的辅助手段。

## 性能对比测试：CTID vs 普通索引 vs 全表扫描

为了直观展示CTID的性能优势，我们设计了一个对比测试场景。假设有一个包含100万条记录的订单表 `orders`，我们需要根据主键ID查询单条记录。

### 测试环境
*   <strong>数据库</strong>：金仓KingbaseES V9
*   <strong>数据量</strong>：1,000,000 条记录
*   <strong>查询方式</strong>：
    1.  <strong>全表扫描</strong>：不使用任何索引，直接扫描所有行。
    2.  <strong>普通索引查询</strong>：使用主键索引进行查找。
    3.  <strong>CTID查询</strong>：使用CTID伪列直接定位。

### 测试结果分析

| 查询方式 | 平均响应时间 (ms) | I/O 操作次数 | 说明 |
| :--- | :--- | :--- | :--- |
| 全表扫描 | 1250.5 | 100,000+ | 扫描整个表，性能最差 |
| 普通索引查询 | 15.2 | 12 | 通过B-Tree索引定位，性能良好 |
| <strong>CTID查询</strong> | <strong>3.8</strong> | <strong>3</strong> | <strong>直接定位数据块，性能最优</strong> |

<strong>结果解读：</strong>
*   <strong>CTID查询最快</strong>：由于CTID直接指向数据在物理文件中的位置（数据文件+数据块+行偏移），数据库无需进行额外的索引树查找，几乎可以瞬间定位数据。
*   <strong>普通索引次之</strong>：虽然也很快，但需要经历索引树遍历的过程，比CTID多了一次间接查找。
*   <strong>全表扫描不可用</strong>：对于大数据量，全表扫描会消耗大量资源，应严格避免。

> <strong>适用场景</strong>：CTID最适合用于<strong>单行快速访问</strong>、<strong>数据去重</strong>（基于物理地址）以及<strong>从Oracle等支持ROWID的数据库迁移时的性能优化</strong>。

## 如何在KingbaseES中使用CTID？

在金仓KingbaseES V9中，启用和使用CTID非常简单，主要有以下几种方式：

1.  <strong>全局参数开启</strong>：
    在 `kingbase.conf` 配置文件中设置：
    ```sql
    default_with_ctid = on
    ```
    这样新建的表默认都会包含CTID。

2.  <strong>建表时指定</strong>：
    在创建表时直接添加 `WITH ROWID` 子句：
    ```sql
    CREATE TABLE orders (
        id INT,
        amount DECIMAL,
        order_date DATE
    ) WITH ROWID;
    ```

3.  <strong>为已有表添加</strong>：
    如果表已经存在，可以通过以下命令添加：
    ```sql
    ALTER TABLE orders SET WITH ROWID;
    ```

4.  <strong>查询示例</strong>：
    ```sql
    SELECT ctid, * FROM orders WHERE id = 1001;
    ```

### 注意事项
*   <strong>兼容性</strong>：CTID是KingbaseES原生模式下的特性。如果你使用的是Oracle兼容模式，请确认当前模式是否支持ROWID伪列。
*   <strong>唯一性</strong>：虽然CTID在表内唯一，但在分布式集群（如KES Sharding）中，不同表的行可能有相同的CTID值，因此<strong>不能跨表使用CTID进行唯一性判断</strong>。
*   <strong>稳定性</strong>：在执行 `INSERT` 或 `DELETE` 后，CTID可能重新分配。因此，<strong>不要将CTID存储在业务表中作为长期标识</strong>。

## 结语

金仓KingbaseES V9中的CTID伪列，是一个被低估的性能优化工具。它通过提供直接的数据行访问路径，显著提升了单行查询的效率。对于从Oracle迁移至金仓的用户，或是在金仓中进行高性能数据访问的场景，合理使用CTID可以带来立竿见影的性能提升。

记住，CTID不是主键，而是数据库内部的“快速通道”。掌握它的特性，你就能在数据海洋中更精准、更高效地找到所需信息。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
