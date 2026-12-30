# 用金仓数据库替换 MongoDB：数据库国产化迁移指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f586eee3-7566-48dd-9cb9-9936f2acddd3.webp)


你是否曾面对 MongoDB 的 JSON 文档模型，在需要复杂事务支持或严格 SQL 查询时感到力不从心？或者，在信创改造的节点上，担心非关系型数据库的数据迁移缺乏成熟的工具链，导致业务停机时间不可控？这些困惑并非个例，许多从开源文档数据库转向国产关系型数据库的开发者，都曾在“NoSQL 的灵活”与“SQL 的严谨”之间寻找平衡。

本文以电科金仓（原人大金仓）KingbaseES 为例，深入探讨从 MongoDB 迁移至金仓数据库的技术路径。这不仅是数据的搬迁，更是从文档模型到关系模型的思维转换。我们将通过具体的迁移实践，解析如何利用金仓的兼容能力与工具链，实现平滑过渡。

## 为什么需要考虑从 MongoDB 迁移至金仓？

在早期的互联网业务中，MongoDB 凭借其灵活的 Schema-less 设计和水平扩展能力，成为了许多系统的首选。然而，随着业务深入，尤其是涉及金融交易、政务核心或需要强一致性的场景，纯文档数据库的局限性逐渐显现。

*   <strong>事务支持的局限</strong>：虽然 MongoDB 4.0+ 引入了多文档事务，但在高并发下的性能损耗和复杂性，往往让追求极致稳定性的核心系统望而却步。
*   <strong>生态兼容的挑战</strong>：许多传统业务系统基于 SQL 构建，迁移至 MongoDB 需要重写大量应用代码，成本高昂且风险巨大。
*   <strong>信创合规的要求</strong>：在国产化替代浪潮中，选择具备高安全性、高可靠性且符合信创标准的数据库，成为企业的刚性需求。

<strong>KingbaseES</strong> 作为国产数据库的代表，不仅具备传统关系型数据库的事务能力，还通过 <strong>KES Document</strong> 等模块，实现了对非关系型数据的兼容与支持。这意味着，你无需彻底抛弃文档模型，即可在关系型架构中享受 NoSQL 的灵活性。

## 核心概念：文档模型与关系模型的映射

迁移的第一步，是理解两种数据模型的本质差异。MongoDB 以 BSON/JSON 文档为核心，数据以嵌套结构存储；而金仓数据库（KingbaseES）以表为核心，数据通过行和列组织，但同样支持 JSON/JSONB 类型。

### 1. 存储模型的转换

在 MongoDB 中，一个用户对象可能如下存储：

```json
{
  "_id": ObjectId("507f1f77bcf86cd799"),
  "name": "John Doe",
  "age": 30,
  "address": {
    "city": "Beijing",
    "zip": "100000"
  },
  "orders": [
    {"order_id": "1001", "amount": 100},
    {"order_id": "1002", "amount": 200}
  ]
}
```

在金仓数据库中，你有两种选择：

*   <strong>范式化存储（推荐）</strong>：将嵌套对象拆分为独立表，通过外键关联。这符合传统 RDBMS 的最佳实践，利于索引优化和事务一致性。
*   <strong>非范式化存储</strong>：利用 KingbaseES 的 <strong>JSONB</strong> 类型，将嵌套数据作为单个字段存储。金仓对 JSONB 提供了丰富的操作符和索引支持（如 GIN 索引），在查询灵活性上接近 MongoDB。

### 2. 数据类型映射

迁移过程中，数据类型的准确映射是基础。以下是常见的映射关系：

| MongoDB 类型 | 金仓数据库 (KingbaseES) 对应类型 | 说明 |
| :--- | :--- | :--- |
| `ObjectId` | `VARCHAR(32)` 或 `UUID` | 通常转为字符串或 UUID 存储 |
| `String` | `VARCHAR` 或 `TEXT` | 注意字符集设置（UTF8） |
| `Int32/Int64` | `INT` 或 `BIGINT` | 注意精度和溢出问题 |
| `Date` | `TIMESTAMP` | 注意时区处理 |
| `Boolean` | `BOOLEAN` | 直接映射 |
| `Object` | `JSONB` | 嵌套文档转为 JSON 格式 |
| `Array` | `JSONB` 或 关联表 | 数组转为 JSON 或拆分为子表 |

## 技术原理：迁移工具链与数据一致性

迁移不仅仅是 `INSERT` 语句的转换，更涉及对象定义、数据搬迁和校验。电科金仓提供了完整的工具链，包括 <strong>迁移评估工具</strong> 和 <strong>迁移执行工具</strong>。

### 1. 迁移评估：迁移评估工具

在动手迁移前，<strong>迁移评估工具</strong> 能帮助你进行全面的兼容性分析。它会扫描 MongoDB 的集合结构，评估转换为金仓表结构的复杂度，并生成详细的评估报告。

*   <strong>对象扫描</strong>：识别集合中的嵌套层级、数组长度分布。
*   <strong>兼容性分析</strong>：判断哪些字段需要调整类型，哪些索引需要重建。
*   <strong>工作量估算</strong>：基于分析结果，预估迁移所需的人力和时间。

### 2. 数据迁移执行：迁移执行工具

<strong>迁移执行工具</strong> 是实际执行迁移的工具。它支持全量迁移和增量同步。

*   <strong>全量迁移</strong>：使用 `mongodump` 导出 MongoDB 数据，转换为 CSV 或 SQL 格式，再通过迁移执行工具导入金仓。
*   <strong>增量同步</strong>：对于停机窗口有限的场景，可结合 <strong>KFS</strong>（Kingbase FlySync）进行实时同步，确保源端和目标端数据最终一致。

### 3. 数据校验

迁移完成后，必须进行严格的数据校验。金仓支持通过自定义脚本或工具比对源端和目标端的记录数、哈希值及关键业务数据，确保“零丢失”。

## 实践应用：从 MongoDB 到 KingbaseES 的迁移步骤

以下是一个典型的迁移实施流程，适用于大多数业务系统。

### 步骤一：环境准备与评估

1.  <strong>部署金仓环境</strong>：安装 <strong>KingbaseES</strong>，配置 `kingbase.conf` 参数，确保字符集为 UTF8。
2.  <strong>运行迁移评估工具</strong>：连接 MongoDB 源库，运行兼容性扫描。
    *   检查嵌套层级过深的集合，评估是否需拆表。
    *   检查索引类型，MongoDB 的文本索引、地理空间索引需转换为金仓对应的索引类型。

### 步骤二：结构转换与建表

根据迁移评估工具的报告，在金仓中创建目标表。

*   <strong>方案 A：拆表处理</strong>
    ```sql
    -- 创建用户表
    CREATE TABLE users (
        id VARCHAR(32) PRIMARY KEY,
        name VARCHAR(64),
        age INT,
        create_time TIMESTAMP
    );

    -- 创建地址表（关联）
    CREATE TABLE user_addresses (
        id SERIAL PRIMARY KEY,
        user_id VARCHAR(32) REFERENCES users(id),
        city VARCHAR(64),
        zip VARCHAR(20)
    );
    ```

*   <strong>方案 B：JSONB 存储</strong>
    ```sql
    -- 创建用户表，使用 JSONB 存储嵌套数据
    CREATE TABLE users_jsonb (
        id VARCHAR(32) PRIMARY KEY,
        name VARCHAR(64),
        age INT,
        address_info JSONB, -- 存储 {"city": "Beijing", "zip": "100000"}
        orders_info JSONB   -- 存储 [{"order_id": "1001", "amount": 100}]
    );

    -- 创建 GIN 索引以加速 JSONB 查询
    CREATE INDEX idx_users_address ON users_jsonb USING GIN (address_info);
    ```

### 步骤三：数据搬迁与同步

1.  <strong>全量导出</strong>：
    ```bash
    mongodump --host 127.0.0.1 --port 27017 -d testdb -o ./dump
    ```
2.  <strong>数据转换</strong>：编写脚本将 BSON/JSON 转换为 CSV 或 JSON 文件，处理嵌套结构。
3.  <strong>导入金仓</strong>：
    *   使用迁移执行工具图形化界面导入。
    *   或使用 SQL 命令：
    ```sql
    \copy users_jsonb FROM '/data/users.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8');
    ```

4.  <strong>增量同步（可选）</strong>：
    若业务不能长时间停机，可部署 <strong>KFS</strong> 进行实时同步，确保切换前的数据一致性。

### 步骤四：应用适配与测试

*   <strong>驱动替换</strong>：将应用中的 MongoDB 驱动替换为金仓的 JDBC/ODBC 驱动。
*   <strong>SQL 转换</strong>：将 MongoDB 的聚合管道（Aggregation Pipeline）转换为 SQL 的 `JOIN`、`GROUP BY` 等操作。
*   <strong>功能测试</strong>：重点测试事务一致性、查询性能和数据完整性。

## 结语

从 MongoDB 迁移至金仓数据库，不是简单的数据搬运，而是架构思维的升级。通过 <strong>迁移评估工具</strong> 的评估和 <strong>迁移执行工具</strong> 的执行，结合金仓对 JSONB 的深度支持，你可以兼顾关系型数据库的严谨与文档数据库的灵活。<strong>电科金仓</strong>提供的完整工具链和兼容能力，为这一迁移过程提供了坚实保障。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
