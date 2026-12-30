# 金仓数据库｜MongoDB数据迁移至KingbaseES的关键步骤

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d6c7304a-f538-4ff5-87fe-2f4ce36f7535.webp)


你是否遇到过这样的场景：业务运行多年，底层数据一直存放在 MongoDB 这类文档数据库中。随着业务发展，你发现需要更强的事务支持、更复杂的报表分析，或者为了满足信创合规要求，必须将数据迁移到关系型数据库。MongoDB 以其灵活的文档结构（BSON）著称，而金仓数据库（KingbaseES）则是遵循 SQL 标准的企业级关系型数据库。这两者在数据模型上存在本质差异——一个是扁平或嵌套的键值对，一个是严整的行列表。

这种跨架构的迁移，就像是要把一件件形状不规则的“散装货物”（MongoDB 文档），重新打包进标准的“集装箱”（KingbaseES 关系表）中。如果直接倾倒，不仅会洒漏数据，还会导致后续业务系统无法识别。本文将以电科金仓（原人大金仓）的 KingbaseES 为目标，梳理从 MongoDB 迁移数据的关键步骤，帮助你理解其中的核心逻辑与实施细节。

## 前期评估：摸清家底与选择路径

在动手迁移之前，先对现有数据进行“体检”是至关重要的第一步。MongoDB 的数据结构往往非常灵活，同一个集合（Collection）下的不同文档，字段可能千差万别。而 KingbaseES 要求表结构在创建时就要定义好字段类型。因此，评估的核心在于理清数据结构，并选择合适的迁移方案。

你需要首先梳理业务数据结构，分析字段类型映射关系。例如，MongoDB 中的 `ObjectId` 类型在关系型数据库中通常没有直接对应物，需要评估是否统一转为字符串存储。同时，要评估数据量大小、停机窗口期以及性能要求。

根据行业通用实践，常见的迁移方案主要有两种：
1. <strong>mongodump + 脚本导入</strong>：适用于小数据量、允许停机的场景。这种方式简单稳定，无额外依赖，但缺乏增量同步能力，停机时间较长。
2. <strong>DataX / Kettle 批量同步</strong>：适用于结构化良好、需要批量迁移的场景。这种方式通用性强，易于配置，适合中等规模数据。

在评估阶段，还需特别关注索引和触发器的处理。MongoDB 的索引机制与关系型数据库不同，迁移后需要在目标端重新评估和优化索引策略。

## 核心挑战：数据类型映射与结构转换

MongoDB 到 KingbaseES 迁移最大的技术障碍在于数据类型的映射。MongoDB 是 NoSQL 数据库，支持动态 schema，而 KingbaseES 是关系型数据库，要求严格的 schema 定义。

### 关键类型映射对照

| MongoDB 类型 | KingbaseES 推荐类型 | 说明 |
| :--- | :--- | :--- |
| ObjectId | VARCHAR / CHAR | 需统一转为字符串存储，避免冲突 |
| String | VARCHAR | 注意长度限制 |
| Number (Int) | INT / BIGINT | 根据数值范围选择 |
| Double / Float | NUMERIC | 为避免精度丢失，建议优先使用 NUMERIC |
| Boolean | BOOLEAN | 直接映射 |
| Array | JSONB / 拆分为子表 | 复杂数组可转为 JSONB 存储，或规范化拆表 |
| Embedded Document | JSONB | 嵌套对象推荐使用 JSONB 类型存储 |

### 处理嵌套结构

MongoDB 中常见的嵌套文档（Embedded Document）在关系型数据库中通常有两种处理方式：
1. <strong>转为 JSONB 类型</strong>：KingbaseES 支持 `JSONB` 类型，可以高效存储和操作半结构化数据。这种方法保留了数据的灵活性，适合读取频繁但写入结构变化不大的场景。
2. <strong>拆分为关联表</strong>：将嵌套结构拆解为独立的主表和子表，通过外键关联。这种方法符合关系型数据库范式，查询性能更优，但建模复杂度较高。

对于普通用户而言，若不确定具体业务对嵌套数据的查询频率，<strong>使用 JSONB 类型通常是风险较低且实施简单的选择</strong>。

## 实施步骤：从导出到导入的全流程

明确了方案和映射规则后，就可以进入实质性的迁移实施阶段。以下以全量迁移为例，说明关键操作步骤。

### 第一步：MongoDB 数据导出

使用 MongoDB 自带的 `mongodump` 工具将数据导出为 BSON 或 JSON 格式。

```bash
mongodump --host 127.0.0.1 --port 27017 -d testdb -o ./dump
```
*注：此步骤将源数据库 `testdb` 的数据导出到本地 `./dump` 目录。*

### 第二步：数据格式转换与预处理

导出的 BSON/JSON 文件不能直接导入 KingbaseES。你需要编写脚本或使用 ETL 工具，将数据转换为 KingbaseES 支持的格式，如 CSV 或 SQL 插入语句。

在此过程中，需执行以下转换逻辑：
*   将嵌套对象转换为 JSONB 格式的字符串。
*   将 `ObjectId` 转换为标准字符串。
*   处理时区问题，统一转换为 UTC+8 或目标库期望的格式。
*   确保编码全程使用 UTF-8，避免中文乱码。

### 第三步：在金仓端建库建表

在 KingbaseES 中创建目标数据库和表结构。根据前面的类型映射结果，设计表结构。

```sql
-- 创建数据库
CREATE DATABASE business_db;

-- 创建表，注意使用 JSONB 存储额外信息，VARCHAR 存储 ObjectId
CREATE TABLE user_info (
    id VARCHAR(32) PRIMARY KEY,       -- 对应 MongoDB 的 _id
    name VARCHAR(64),
    age INT,
    create_time TIMESTAMP,
    extra_info JSONB                -- 存储嵌套结构或动态字段
);
```

### 第四步：数据导入 KingbaseES

使用 KingbaseES 提供的 `psql` 命令或 `COPY` 语句将转换后的 CSV 数据导入。

```sql
-- 使用 \copy 命令导入 CSV 文件
\copy user_info FROM '/data/user_info.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8');
```

对于大规模数据，建议采用批量插入方式，并临时禁用目标表的索引、外键约束和触发器，以提升导入速度。导入完成后，再重新创建索引并执行 `ANALYZE` 更新统计信息，以确保查询优化器能生成最优执行计划。

## 增量同步与后续优化

全量迁移完成后，如果业务不能长时间停机，还需要处理全量迁移期间产生的增量数据。

### 增量同步方案

MongoDB 提供了 `OpLog`（操作日志）机制，可以捕获数据的插入、更新和删除操作。迁移工具或自定义程序可以解析 `OpLog`，将增量变更实时或定期同步到 KingbaseES 中。

```text
[ MongoDB OpLog ]
       ↓
[ 增量采集程序解析 INSERT/UPDATE/DELETE ]
       ↓
[ 写入 KingbaseES ]
```

### 性能优化建议

迁移完成后，为确保业务系统稳定运行，建议进行以下优化：
1. <strong>重建索引</strong>：全量导入时禁用的索引，需在数据导入后重新创建。
2. <strong>调整参数</strong>：根据服务器内存情况，适当调整 KingbaseES 的 `work_mem` 和 `maintenance_work_mem` 参数，以提升排序和聚合操作的性能。
3. <strong>大表分区</strong>：对于数据量巨大的表，考虑使用分区表技术，将数据按时间或范围拆分，提升查询效率。
4. <strong>数据校验</strong>：对比源端和目标端的数据行数、关键聚合值，确保数据一致性。

## 常见问题与解决方案

在实际迁移过程中，可能会遇到一些典型问题，以下是常见问题的应对策略：

*   <strong>嵌套对象无法直接入库</strong>：如前所述，使用 `JSONB` 类型存储。
*   <strong>ObjectId 冲突</strong>：MongoDB 的 `ObjectId` 是 12 字节二进制数据，在关系型数据库中建议统一转为字符串存储，避免二进制兼容性问题。
*   <strong>时区不一致</strong>：MongoDB 默认存储 UTC 时间，而业务系统可能使用本地时区。迁移时需统一时区，建议在应用层或数据库层统一转换为 UTC+8。
*   <strong>中文乱码</strong>：确保 MongoDB 导出、转换脚本、KingbaseES 数据库及表的编码均设置为 UTF-8。
*   <strong>导入性能慢</strong>：临时关闭索引、外键、触发器，采用批量提交（如每批 1000-5000 条）可显著提升导入速度。

## 结语

从 MongoDB 迁移至 KingbaseES，本质上是从“灵活但松散”的文档模型向“严谨且高效”的关系模型的跨越。虽然过程中涉及数据类型映射、结构转换等挑战，但通过科学的前期评估、合理的数据转换策略以及规范的导入流程，这一过程是完全可控的。

电科金仓（原人大金仓）的 KingbaseES 数据库通过兼容 PostgreSQL 的语法标准，为这类迁移提供了良好的技术基础。对于业务人员和技术人员而言，理解数据流动的每一个环节，不仅能确保迁移成功率，更能为后续的业务性能优化奠定坚实基础。

### Q：迁移过程中停机时间如何缩短？
A：可以采用“全量迁移 + 增量同步”的组合策略。先进行全量数据迁移，期间业务可暂时不可用或只读；全量完成后，开启增量同步，将全量期间产生的新数据快速追平，最后进行短暂停机切换。

### Q：MongoDB 中的数组类型如何迁移？
A：如果数组结构简单且查询需求不复杂，可将其转为 JSONB 类型存储；如果数组元素需要频繁单独查询或关联，建议拆分为独立的子表，通过外键与主表关联。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
