# MongoDB兼容吗？看金仓数据库如何支持

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/64ece238-2659-4dcd-a02c-f947a6325d24.webp)


在数字化转型的浪潮中，许多企业正在经历从传统数据库向新型数据库迁移的阵痛，其中MongoDB因其灵活的文档存储特性，在Web、物联网和大数据场景中被广泛采用。然而，随着信创政策的推进和业务安全需求的提升，越来越多的机构开始考虑将核心业务从开源数据库迁移至国产数据库。这就引出了一个关键问题：MongoDB兼容吗？

答案是肯定的，但“兼容”并不意味着“无缝”。MongoDB是一种NoSQL数据库，采用文档模型存储数据；而金仓数据库（KingbaseES）是一款关系型数据库，遵循SQL标准并兼容PostgreSQL生态。两者在底层架构、数据模型和查询语言上存在本质差异。因此，所谓的“兼容”实际上是指通过特定的迁移工具、数据类型映射和格式转换，实现业务数据的平滑过渡。

本文将为你详细解析从MongoDB迁移至金仓数据库的完整过程，包括迁移方案选择、数据类型映射、实施步骤以及注意事项。无论你是技术入门者、业务人员，还是对数据库感兴趣的非技术人员，都能通过本文理解这一迁移过程的核心逻辑。

## 为什么需要从MongoDB迁移至金仓数据库？

在探讨“MongoDB兼容吗”之前，我们需要先理解“为什么要迁移”。许多早期采用MongoDB的企业，往往是因为其灵活的模式（Schema-less）和水平扩展能力吸引了开发者。然而，随着业务规模的扩大，数据的复杂性、一致性和安全性要求也随之提高。

MongoDB虽然擅长处理半结构化数据，但在事务支持、复杂查询、数据一致性以及合规性方面，与传统的ACID关系型数据库存在差距。特别是在金融、政务、能源等对数据安全性和稳定性要求极高的行业，使用国产数据库进行信创替代已成为必然趋势。

金仓数据库作为国产数据库的代表，不仅兼容PostgreSQL生态与语法，还提供了丰富的数据模型支持，包括关系型、向量、文档、时序和空间数据模型。这意味着，金仓数据库不仅能够替代传统的关系型数据库，还能通过其<strong>MongoDB兼容版</strong>，较好地兼容MongoDB的文档存储需求。

因此，迁移的核心目标不是简单地“换数据库”，而是通过迁移，实现业务系统的国产化替代、数据安全的提升以及架构的优化。

## MongoDB与金仓数据库的核心差异

要理解迁移的必要性，首先需要明确MongoDB和金仓数据库的核心差异。这有助于你判断迁移的复杂度和所需的工作量。

### 数据模型差异

MongoDB采用文档模型，数据以BSON（Binary JSON）格式存储。这种模型允许每条记录拥有不同的字段，非常适合处理半结构化数据。例如，一个用户对象可能包含姓名、年龄、邮箱等字段，而另一个用户对象可能还包含额外的社交信息。

金仓数据库采用关系型模型，数据存储在表中，具有预定义的字段和类型。这种模型强调数据的一致性和完整性，适合处理结构化数据。然而，金仓数据库通过<strong>MongoDB兼容版</strong>，提供了对文档数据模型的支持，允许在关系型数据库中存储和查询JSON/JSONB格式的数据。

### 查询语言差异

MongoDB使用MongoDB查询语言（MQL），这是一种基于JSON的查询语言，简洁且易于上手。例如，查询所有年龄大于20的用户：

```javascript
db.users.find({age: {$gt: 20}})
```

金仓数据库使用SQL（Structured Query Language），这是一种标准化的查询语言，功能强大且复杂。例如，查询所有年龄大于20的用户：

```sql
SELECT * FROM users WHERE age > 20;
```

虽然两者语法不同，但金仓数据库的<strong>MongoDB兼容版</strong>支持通过SQL查询JSONB字段，从而实现类似MongoDB的查询效果。

### 事务支持差异

MongoDB在4.0版本后引入了多文档事务，但其在分布式环境下的事务支持仍有限制。金仓数据库作为关系型数据库，原生支持ACID事务，确保数据的一致性和可靠性。

## 迁移方案对比

在迁移过程中，选择合适的迁移方案至关重要。根据数据量、停机时间要求和业务连续性需求，常见的迁移方案包括全量迁移和增量同步。

### 方案一：mongodump + 脚本导入

这种方式适用于小数据量、允许停机时间的场景。其优点是简单稳定、无依赖，缺点是缺乏增量支持，停机时间较长。

<strong>适用场景</strong>：数据量较小，业务允许停机窗口，对迁移复杂度要求低。

<strong>优点</strong>：操作简单，无需额外工具，稳定性高。

<strong>缺点</strong>：不支持增量迁移，停机时间长，不适合大数据量场景。

### 方案二：DataX / Kettle 批量同步

这种方式适用于结构化良好、批量迁移的场景。其优点是可配置性强，通用性高。

<strong>适用场景</strong>：数据量中等，需要批量处理，对迁移工具有一定配置能力。

<strong>优点</strong>：支持批量处理，可配置性强，通用性好。

<strong>缺点</strong>：需要配置ETL工具，对数据格式转换要求较高。

### 方案三：KFS（Kingbase FlySync）实时同步

这种方式适用于需要实时同步、断点续传和数据校验的场景。KFS是金仓提供的异构数据同步软件，独立于数据库运行，不承载业务数据存储与查询。

<strong>适用场景</strong>：需要低停机时间或零停机迁移，对数据一致性要求高。

<strong>优点</strong>：支持实时同步，断点续传，数据校验，停机时间极短。

<strong>缺点</strong>：需要部署同步软件，配置相对复杂。

## 迁移实施步骤详解

无论选择哪种迁移方案，迁移过程都包括数据导出、格式转换、建库建表和数据导入等关键步骤。以下以全量迁移为例，详细说明实施步骤。

### 步骤一：MongoDB数据导出

首先，需要使用mongodump工具将MongoDB中的数据导出。例如：

```bash
mongodump --host 127.0.0.1 --port 27017 -d testdb -o ./dump
```

这将把testdb数据库中的所有数据导出到./dump目录中，格式为BSON。

### 步骤二：数据格式转换

由于MongoDB使用BSON格式，而金仓数据库使用关系型结构，因此需要进行数据格式转换。常见的转换方式包括将BSON/JSON转换为CSV或SQL格式。

对于嵌套结构，需要将其转换为JSONB或拆分为多表。例如，一个包含嵌套地址的用户对象：

```json
{
  "name": "张三",
  "age": 30,
  "address": {
    "city": "北京",
    "street": "长安街"
  }
}
```

可以转换为：

```sql
CREATE TABLE users (
  id VARCHAR(32) PRIMARY KEY,
  name VARCHAR(64),
  age INT,
  address_city VARCHAR(64),
  address_street VARCHAR(64)
);
```

或者保留为JSONB：

```sql
CREATE TABLE users (
  id VARCHAR(32) PRIMARY KEY,
  name VARCHAR(64),
  age INT,
  address JSONB
);
```

### 步骤三：金仓端建库建表

在金仓数据库中创建目标数据库和表结构。例如：

```sql
CREATE DATABASE business_db;
USE business_db;

CREATE TABLE user_info (
  id VARCHAR(32) PRIMARY KEY,
  name VARCHAR(64),
  age INT,
  create_time TIMESTAMP,
  extra_info JSONB
);
```

这里使用了<strong>JSONB</strong>类型来存储嵌套的JSON数据，这是金仓数据库处理文档数据的一种推荐方式。

### 步骤四：数据导入金仓数据库

最后，将转换后的数据导入金仓数据库。例如，使用COPY命令导入CSV文件：

```sql
\copy user_info FROM '/data/user_info.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8');
```

这将把CSV文件中的数据导入到user_info表中。

## 数据类型映射

在迁移过程中，数据类型映射是一个关键环节。MongoDB的数据类型与金仓数据库的数据类型存在差异，需要进行合理的映射。

### 常见类型映射

| MongoDB类型 | KingbaseES推荐类型 | 说明 |
|-------------|-------------------|------|
| ObjectId | VARCHAR(32) | MongoDB的主键类型，映射为字符串 |
| String | VARCHAR(n) / TEXT | 字符串类型，根据长度选择 |
| Int32/Int64 | INT / BIGINT | 整数类型，根据范围选择 |
| Double | DOUBLE PRECISION | 浮点数类型 |
| Boolean | BOOLEAN | 布尔类型 |
| Date | TIMESTAMP | 日期时间类型 |
| Array | JSONB / JSON | 数组类型，映射为JSONB |
| Embedded Document | JSONB / JSON | 嵌套文档，映射为JSONB |
| Binary | BYTEA | 二进制数据 |

### 特殊类型处理

ObjectId是MongoDB的默认主键类型，在金仓数据库中通常映射为VARCHAR(32)。对于数组和嵌套文档，推荐使用JSONB类型，以便在关系型数据库中进行灵活的查询和处理。

## 增量同步与数据一致性

对于需要低停机时间的迁移场景，增量同步是重要的补充手段。金仓提供的<strong>KFS（Kingbase FlySync）</strong>可以实现异构数据源的实时同步。

### 增量同步原理

MongoDB的OpLog（操作日志）记录了数据库的所有写操作。KFS通过采集OpLog，解析其中的INSERT、UPDATE和DELETE操作，并将其转换为金仓数据库的SQL语句，从而实现增量同步。

### 数据一致性保障

在增量同步过程中，数据一致性是关键。KFS支持断点续传和数据校验，确保在同步中断后能够恢复，并保证源端和目标端数据的一致性。

## 迁移注意事项

在迁移过程中，需要注意以下几点：

1. <strong>数据校验</strong>：迁移完成后，必须进行数据校验，确保源端和目标端数据一致。
2. <strong>应用适配</strong>：由于查询语言不同，应用程序需要进行一定的适配，将MQL查询转换为SQL查询。
3. <strong>性能测试</strong>：迁移后需要进行性能测试，确保新数据库的性能满足业务需求。
4. <strong>回滚方案</strong>：制定详细的回滚方案，以防迁移过程中出现重大问题。

## 结语

从MongoDB迁移至金仓数据库是一个系统性的工程，需要综合考虑数据模型、查询语言、事务支持等多个因素。通过选择合适的迁移方案、进行合理的数据类型映射、实施详细的迁移步骤，可以实现业务的平滑过渡。

金仓数据库通过<strong>MongoDB兼容版</strong>，提供了对文档数据模型的支持，较好地兼容了MongoDB的使用场景。同时，<strong>KFS（Kingbase FlySync）</strong>提供了强大的实时同步能力，确保迁移过程的低停机和高一致性。

对于正在考虑迁移的企业，建议提前进行迁移评估，制定详细的迁移计划，并在迁移后进行充分的测试和验证。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
