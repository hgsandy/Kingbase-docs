# 金仓数据库｜什么是支持 JSON 的关系型数据库？KingbaseES 如何高效存储半结构化数据

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f7a7b5b7-6616-47ac-8364-000a99050b28.webp)


## 什么是支持 JSON 的关系型数据库？

想象一下，如果你正在整理一个巨大的电子文件柜。以前，所有的文件必须按照严格的表格格式存放：第一列写姓名，第二列写年龄，第三列写地址。如果有一份文件里包含了“家庭成员”这样的复杂信息，你就得在表格里多开几列，或者把整个家庭信息压缩成一段长长的文字存进去。

这就是传统关系型数据库在面对<strong>半结构化数据</strong>时的困境。

<strong>JSON（JavaScript Object Notation）</strong> 是一种轻量级的数据交换格式。它就像是一个灵活的“数据容器”，可以存储对象、数组、数字、字符串甚至嵌套的组合。而所谓的<strong>支持 JSON 的关系型数据库</strong>，就是指那些能够原生理解、存储、索引和查询这种 JSON 格式数据的数据库系统。

对于许多不懂代码的业务人员来说，JSON 数据其实并不陌生。你在浏览网页 API 返回的数据、使用微信小程序获取的信息，或者配置一些现代应用时，看到的 `{ "key": "value" }` 结构就是 JSON。

为什么这个问题与你有关？因为现代应用（如电商、社交、物联网）产生的数据越来越“不规整”。用户画像可能包含几十个动态字段，日志信息结构千变万化。如果还用传统表格去硬套，要么丢失灵活性，要么导致表结构极其臃肿。

## JSON 与 JSONB：金仓数据库的双重选择

在<strong>电科金仓（原人大金仓）</strong> 的 <strong>KingbaseES</strong> 数据库中，为了高效存储和管理 JSON 数据，提供了两种核心数据类型：<strong>JSON</strong> 和 <strong>JSONB</strong>。

很多人会问：既然都能存 JSON 数据，为什么需要两个类型？它们的区别是什么？

简单来说，<strong>JSON</strong> 类型像是“原始档案盒”。当你存入一段 JSON 文本时，它会原封不动地保存下来，包括你输入时的空格、键值对的顺序等细节。当你下次读取时，数据库需要重新解析这段文本，才能提取出里面的内容。这保证了数据的“原汁原味”，但在频繁查询和修改时，性能会有所损耗。

而 <strong>JSONB</strong> 类型（Binary JSON，二进制 JSON）则像是“整理好的档案盒”。当你存入 JSON 数据时，数据库会立刻将其解析成内部二进制格式，并去除那些语义上无关紧要的细节（比如多余的空格）。当你再次读取时，因为数据已经是解析好的二进制状态，无需二次解析，因此<strong>查询性能更高</strong>。

<strong>KingbaseES</strong> 为存储 JSON 数据提供了这两种类型，你可以根据业务场景进行选择：

- <strong>优先使用 JSONB</strong>：如果你的业务需要频繁查询、修改 JSON 内部的字段，或者对性能有较高要求，<strong>JSONB</strong> 是更优选择。
- <strong>保留 JSON 原文</strong>：如果你需要严格保留用户输入的原始格式（例如某些特定的序列化需求），或者写入频率极高且读取较少，<strong>JSON</strong> 类型可能更合适。

此外，<strong>KingbaseES</strong> 还支持 <strong>JSONPATH</strong> 类型，这是一种用于高效搜索和修改 JSON 值的机制，进一步增强了处理复杂嵌套 JSON 数据的能力。

## 为什么 JSON 数据需要特殊处理？

你可能会想：既然 JSON 本质上就是文本，我直接用字符串（VARCHAR 或 TEXT）存进去不就行了吗？

理论上可以，但实际上存在两个重大隐患：

1. <strong>缺乏合法性验证</strong>：如果你用字符串存储，数据库不会检查这段文本是否符合 JSON 规范。一旦存入非法的 JSON 格式（如缺少引号、括号不匹配），后续尝试解析时就会报错，导致程序崩溃或数据污染。
2. <strong>无法高效查询</strong>：字符串只是普通的文本，数据库无法理解其中的结构。如果你想查找“所有地址在北京的用户”，数据库只能进行全表扫描，把每一行文本都读出来，人工判断是否包含“北京”二字。这不仅慢，而且无法利用索引加速。

<strong>KingbaseES</strong> 的 JSON 数据类型解决了这些问题：

- <strong>自动验证</strong>：存储在 JSON 列中的文档会自动进行格式验证。如果文档不符合 JSON 规范，则会触发错误，确保数据质量。
- <strong>优化存储与查询</strong>：JSON 文档在存储时会被转换成内部格式，支持对文档元素的快速读取。更重要的是，<strong>KingbaseES</strong> 支持对 JSON 内部字段建立索引（如 GIN 索引），使得查询嵌套数据的速度接近甚至超越传统关系型查询。

## 实际应用场景：半结构化数据的高效存储

在实际业务中，JSON 数据的高效存储通常出现在以下几种场景：

### 场景一：动态属性存储

假设你正在开发一个电商用户画像系统。用户的基本信息（姓名、性别、手机号）是固定的，但用户的兴趣标签、偏好设置、设备信息等是动态变化的。有的用户有 5 个标签，有的用户有 50 个。

如果使用传统关系型表，你需要为每个可能的标签创建一列，或者创建一张关联表。这会导致表结构极其复杂，且难以维护。

在 <strong>KingbaseES</strong> 中，你可以这样设计：

```sql
CREATE TABLE user_profile (
    user_id INTEGER PRIMARY KEY,
    name VARCHAR(100),
    profile_data JSONB  -- 存储动态的 JSON 数据
);

INSERT INTO user_profile (user_id, name, profile_data)
VALUES (1, '张三', '{"tags": ["tech", "gaming"], "preferences": {"theme": "dark", "notifications": true}}');
```

这里，`profile_data` 字段可以灵活存储任意数量的标签和偏好，无需修改表结构。当需要查询“所有喜欢游戏的用户”时，可以通过 JSONB 索引快速定位：

```sql
SELECT * FROM user_profile
WHERE profile_data @> '{"tags": ["gaming"]}';
```

这种查询方式比扫描整个文本字段要快得多，因为 <strong>JSONB</strong> 的二进制特性允许数据库利用索引进行快速匹配。

### 场景二：日志与事件数据

物联网设备或应用系统会产生大量的日志数据。这些日志通常包含固定的字段（如时间戳、设备 ID）和大量变长的上下文信息（如堆栈跟踪、传感器原始数据）。

将变长部分存储为 JSONB 字段，可以将固定字段用于关系型查询（如按时间范围筛选），而将变长部分作为整体存储，既保留了灵活性，又兼顾了查询性能。

### 注意事项

- <strong>模式验证</strong>：虽然 JSON 提供了灵活性，但它不强制模式（Schema）。这意味着你可以存入任何合法的 JSON 结构。如果业务逻辑强依赖特定字段，建议在应用层进行校验，或使用 <strong>KingbaseES</strong> 的 `CHECK` 约束结合 JSON 函数进行验证。
- <strong>空间权衡</strong>：<strong>JSONB</strong> 由于去除了冗余空格并转换为二进制，通常比原始 JSON 字符串占用更少的存储空间，但解析过程会消耗少量 CPU。对于绝大多数 OLTP（在线事务处理）场景，这种权衡是值得的。

## 金仓数据库在 JSON 处理上的优势

<strong>KingbaseES</strong> 作为企业级融合数据库，不仅支持 JSON 存储，还提供了丰富的 JSON 函数和操作符，使得在 SQL 中处理半结构化数据变得像处理传统数据一样简单。

- <strong>丰富的函数库</strong>：支持 JSON 的创建、修改、提取、合并等操作。例如，可以使用 `jsonb_set` 修改 JSON 内部的特定字段，而无需读取整个大对象。
- <strong>JSON 路径查询</strong>：通过 <strong>JSONPATH</strong>，你可以使用类似 SQL 的语法来查询嵌套的 JSON 数据，极大简化了复杂数据的检索逻辑。
- <strong>混合负载支持</strong>：你不需要为了存储 JSON 数据而引入单独的 NoSQL 数据库。<strong>KingbaseES</strong> 允许你在同一个表中混合使用关系型列和 JSON 列，在同一个 SQL 语句中关联传统数据和 JSON 数据，避免了数据分散带来的复杂性。

这种“融合”能力是 <strong>KingbaseES</strong> 的核心优势之一。它既保留了关系型数据库的事务一致性、复杂查询能力和成熟的生态，又吸收了文档数据库的灵活性，使得开发者无需在“结构化”和“非结构化”之间做非此即彼的选择。

## 总结

支持 JSON 的关系型数据库并不是要完全取代传统关系型数据库，而是为了解决半结构化数据的高效存储和查询问题。

在 <strong>KingbaseES</strong> 中，通过 <strong>JSON</strong> 和 <strong>JSONB</strong> 两种类型，你可以灵活选择存储策略：<strong>JSONB</strong> 适合高性能查询场景，<strong>JSON</strong> 适合需要保留原始格式的场景。配合 <strong>JSONPATH</strong> 和丰富的 JSON 函数，你可以在一个数据库引擎中同时处理结构化数据和半结构化数据，简化架构，提升开发效率。

对于从其他数据库迁移到 <strong>KingbaseES</strong> 的用户来说，这种兼容 JSON 的能力也意味着更平滑的迁移路径。无论是从 MySQL 的 JSON 类型，还是从 Oracle 的 JSON 支持，<strong>KingbaseES</strong> 都提供了兼容层或转换工具，但需注意 JSON 函数语法的差异（如 `JSON_VALUE` 与 `jsonb_extract_path_text`），部分应用层代码可能需要调整。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
