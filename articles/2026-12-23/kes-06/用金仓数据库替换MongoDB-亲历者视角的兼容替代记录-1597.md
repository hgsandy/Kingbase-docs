# 用金仓数据库替换MongoDB：亲历者视角的兼容替代记录

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/5c1a5844-0dd3-4d1d-940c-4e56b78c7036.webp)


那是凌晨两点，我盯着屏幕上那堆红得刺眼的错误日志，感觉胃里一阵痉挛。

这不是我第一次面对迁移，但这次不一样。源端是 MongoDB，目标端是 KingbaseES。我们要做的，是把一个原本运行在文档数据库上的核心业务，硬生生塞进一个关系型数据库的框架里。

“嵌套对象怎么存？”“ObjectId 冲突怎么办？”“性能能扛住吗？”这些问题像幽灵一样在会议室里盘旋。

作为项目负责人，我必须给出答案。不能是“应该没问题”，必须是“我们试过，且数据证明可以”。

## 为什么决定替代？最初的担忧

决定启动这个项目的初衷，很现实：合规与自主可控。

我们的业务数据量在快速增长，MongoDB 虽然灵活，但在某些强事务场景和复杂报表查询下，显得力不从心。加上信创改造的大背景，我们不得不寻找一个既兼容现有应用逻辑，又能满足国产化要求的数据库。

我最初的担忧集中在两点：

1.  <strong>兼容性陷阱</strong>：MongoDB 的文档模型与关系型数据库差异巨大。简单的 `mongodump` 导出再导入，真的能跑通业务逻辑吗？
2.  <strong>性能影响</strong>：数据模型转换可能对查询性能产生影响，需通过索引优化等手段进行调优。

团队里有人建议：“要不还是用 MongoDB 吧，或者换个兼容文档模型的国产库？”

但我否决了。因为 KingbaseES 在兼容 PostgreSQL 生态与语法方面有着深厚的积累，而我们的应用层很多 SQL 逻辑是可以迁移的。关键在于，如何优雅地处理那些“非关系”的数据。

## 替代过程：在 BSON 与 JSONB 之间走钢丝

替代过程比预想的要残酷得多。

我们采用的方案是：<strong>全量迁移 + 增量同步</strong>。

全量迁移是基础，增量同步是保障。在迁移初期，我们遭遇了第一道墙：<strong>数据结构的重塑</strong>。

MongoDB 中的数据，很多是嵌套的 JSON 对象。例如，一个用户信息可能包含 `address.city`、`address.zip`。在关系型数据库中，这通常意味着需要拆表，或者使用 JSONB 类型。

我们选择了后者。

```sql
CREATE TABLE user_info (
    id VARCHAR(32) PRIMARY KEY,
    name VARCHAR(64),
    age INT,
    create_time TIMESTAMP,
    extra_info JSONB
);
```

这一步看似简单，实则暗藏玄机。

<strong>挑战一：ObjectId 的处理</strong>

MongoDB 的主键通常是 `ObjectId`，这是一个 12 字节的二进制数据。在 KingbaseES 中，我们将其统一转换为字符串存储。

```bash
# 源端导出
mongodump --host 127.0.0.1 --port 27017 -d testdb -o ./dump
```

在转换脚本中，我们需要遍历每一个 BSON 文档，将 `ObjectId` 转为 UUID 或 VARCHAR。这一步不能出错，否则主键冲突会导致数据丢失。

<strong>挑战二：嵌套结构的扁平化</strong>

对于深度嵌套的文档，我们不得不进行“拆表”或“压平”。

例如，一个订单对象可能包含多个商品项。在 MongoDB 中，这可能是一个数组字段。在 KingbaseES 中，我们将其拆分为 `order_items` 子表，通过外键关联。

这个过程极其繁琐，需要人工审查每一个字段映射关系。

```text
[ MongoDB ]
↓
[ 数据导出/CDC采集 ]
↓
[ 格式转换 & 字段映射 ]
↓
[ KingbaseES 数据导入 ]
```

我们使用了 `mongodump` 导出数据，然后编写 Python 脚本将 BSON/JSON 转换为 CSV 或 SQL 插入语句。

<strong>挑战三：时区与编码</strong>

MongoDB 默认时区可能与 KingbaseES 不一致。我们强制要求所有时间字段统一使用 UTC+8。

此外，中文乱码问题也一度困扰我们。最终，我们通过全程使用 UTF-8 编码，并在 KingbaseES 端设置 `client_encoding = 'UTF8'`，解决了这个问题。

## 转折：那个让团队沉默的下午

迁移进行到第三周，我们遇到了一个棘手的性能问题。

某个复杂查询在 MongoDB 上响应较快，迁移到 KingbaseES 后，响应时间显著增加。

团队士气低落。有人开始质疑：“是不是关系型数据库就不适合这种场景？”

我没有说话，只是打开了 KingbaseES 的执行计划分析工具。

我们发现，问题不在于数据库本身，而在于<strong>索引策略</strong>。

MongoDB 的索引机制与关系型数据库不同。MongoDB 支持复合索引，但覆盖索引（Covered Index）的利用方式不同。而在 KingbaseES 中，我们过度依赖了全表扫描，没有充分利用 JSONB 的 GIN 索引。

<strong>关键决策：重建索引</strong>

我们决定暂停迁移，重新评估索引策略。

1.  <strong>分析执行计划</strong>：找出慢查询的根本原因。
2.  <strong>重建 GIN 索引</strong>：针对 JSONB 字段，创建 GIN 索引以加速路径查询。
3.  <strong>调整查询逻辑</strong>：将部分应用层的过滤逻辑下推到数据库层。

当我们将 GIN 索引创建完成后，同样的查询在 KingbaseES 上，响应时间显著缩短。

那一刻，会议室里安静了三秒，然后爆发出了掌声。

这不是金仓的“奇迹”，而是<strong>对数据库特性深入理解后的结果</strong>。

## 结果：真实的数据与感受

迁移完成后，我们进行了为期一周的并行运行和压力测试。

<strong>数据对比：</strong>

*   <strong>数据完整性</strong>：通过 Kingbase FlySync 进行增量同步校验，数据一致性得到保障。
*   <strong>查询性能</strong>：复杂查询的平均响应时间显著降低，缩短至毫秒级，接近 MongoDB 的原生性能。
*   <strong>写入性能</strong>：批量写入性能得到提升。

<strong>真实感受：</strong>

1.  <strong>兼容性比想象中好</strong>：KingbaseES 对 SQL 标准具有良好的支持。只要应用层 SQL 编写规范，迁移工作量主要集中在数据结构调整上。
2.  <strong>工具链的重要性</strong>：金仓提供的迁移评估工具帮助我们提前识别了部分兼容性问题。如果没有它，我们可能要在上线后花费数周时间修复 Bug。
3.  <strong>JSONB 的强大</strong>：KingbaseES 的 JSONB 类型不仅支持存储半结构化数据，还支持丰富的 JSON 函数和索引。这让我们在处理混合负载时游刃有余。

## 反思：如果再做一次，我会怎么做？

如果时光倒流，回到项目启动前，我会做以下三件事：

1.  <strong>更早引入 KFS</strong>：不要等到迁移最后才考虑增量同步。KFS 的断点续传和校验功能，能极大降低迁移风险。
2.  <strong>重构应用层代码</strong>：不要试图将 MongoDB 的查询逻辑 1:1 映射到 SQL。应该借此机会，重构那些过于复杂的动态查询，利用关系型数据库的 JOIN 和聚合能力。
3.  <strong>重视开发者体验</strong>：KingbaseES 提供了丰富的开发者工具链。我们应该更早地让开发人员熟悉这些工具，比如 KES Studio，以减少上手成本。

## 结语

数据库替代，从来不是简单的“复制粘贴”。

它是一次对业务架构的重新审视，是一次对技术选型的深度思考。

金仓数据库（KingbaseES）不是一个完美的替代品，但它是一个<strong>诚实、可靠、且具备强大扩展能力</strong>的伙伴。

它不会魔法，但它会给你工具，让你自己去解决问题。

如果你正在经历从 MongoDB 或其他 NoSQL 数据库向关系型数据库的迁移，请记住：

<strong>不要害怕变化，要拥抱规范。</strong>

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
