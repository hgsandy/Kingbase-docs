# MongoDB迁移到金仓数据库，核心步骤有哪些

你是否遇到过这样的情况：原本运行在 MongoDB 上的业务系统，因为信创改造、国产化替代或统一数据治理的需求，需要迁移到金仓数据库（KingbaseES）。

MongoDB 作为文档型数据库，以灵活的结构著称；而 KingbaseES 是遵循 SQL 标准、兼容 PostgreSQL 生态的企业级融合数据库。将 MongoDB 的数据平滑、安全地迁移到 KingbaseES，是很多企业在数字化转型中会面临的实际问题。

本文将为你拆解从 MongoDB 到金仓数据库迁移的核心步骤，涵盖前期评估、数据导出与转换、结构适配、数据导入及性能优化等关键环节，帮助你理清迁移脉络，确保业务平稳过渡。

## 前期评估与架构设计

在动手迁移之前，先做充分的评估，就像搬家前先清点物品一样重要。

### 业务梳理与结构分析

迁移的第一步不是写代码，而是理清“要搬什么”。你需要梳理 MongoDB 中的数据库、集合（Collection）结构，分析字段类型、嵌套层级以及索引使用情况。这一步能帮助识别出复杂的嵌套文档、特殊数据类型（如 ObjectId）以及可能影响迁移效率的大字段。

### 迁移方案选型

根据数据量、停机窗口和一致性要求，选择合适的迁移策略。

- <strong>全量迁移 + 脚本导入</strong>：适合数据量较小、允许业务停机的场景。操作简单稳定，无额外组件依赖，但无法实现增量同步，停机时间较长。
- <strong>批量同步工具</strong>：适合数据结构较为规范、需要批量搬迁的场景。通用性强，配置相对容易，适合中大型数据量的初始搬迁。
- <strong>CDC 增量同步</strong>：适合要求高可用、几乎零停机的场景。通过采集 MongoDB 的 OpLog，解析 INSERT/UPDATE/DELETE 操作，持续写入目标库，实现数据实时同步。

### 停机窗口与压测评估

评估数据总量、网络带宽、目标库 KingbaseES 的硬件资源，预估全量导入所需时间。同时，进行性能压测，确保目标数据库能够承载迁移后的业务负载，并制定详细的回滚预案。

## 数据导出与格式转换

MongoDB 的数据格式与关系型数据库存在差异，转换是迁移中的核心难点。

### MongoDB 数据导出

使用官方工具 `mongodump` 将 MongoDB 中的数据导出为 BSON 或 JSON 格式。

```bash
mongodump --host 127.0.0.1 --port 27017 -d testdb -o ./dump
```

该命令会将指定数据库 `testdb` 的所有集合导出到本地 `./dump` 目录。导出的文件包含 BSON 格式的二进制数据，便于后续处理。

### 数据格式转换

KingbaseES 是关系型数据库，原生不直接支持 BSON 格式。因此，需要将 BSON/JSON 数据转换为 KingbaseES 支持的格式，如 CSV 或 SQL 脚本。

- <strong>结构化处理</strong>：对于扁平化的文档，可直接转为 CSV。
- <strong>嵌套结构处理</strong>：对于包含嵌套对象的文档，建议将其拆分为多张关联表，或者将嵌套部分序列化为 JSONB 类型存储。JSONB 是 KingbaseES 对 JSON 数据的高效存储格式，既保留了灵活性，又支持索引和查询优化。

## 目标端建库与类型映射

在 KingbaseES 中创建数据库和表结构，并进行数据类型映射。

### 数据库与表结构创建

在 KingbaseES 中创建目标数据库和表。根据 MongoDB 集合的结构，设计对应的关系表。

```sql
CREATE DATABASE business_db;
CREATE TABLE user_info (
    id VARCHAR(32) PRIMARY KEY,
    name VARCHAR(64),
    age INT,
    create_time TIMESTAMP,
    extra_info JSONB
);
```

在这个示例中，`user_info` 集合被映射为 `user_info` 表。`ObjectId` 类型的 ID 被映射为 `VARCHAR(32)`，字符串映射为 `VARCHAR`，整数映射为 `INT`，时间戳映射为 `TIMESTAMP`，而嵌套的额外信息则存储在 `JSONB` 字段中。

### 数据类型映射

MongoDB 与 KingbaseES 的数据类型需要一一映射。

| MongoDB 类型 | KingbaseES 推荐类型 | 说明 |
| :--- | :--- | :--- |
| ObjectId | VARCHAR(32) | 唯一标识符，转为字符串 |
| String | VARCHAR / TEXT | 字符串类型 |
| Int32 / Int64 | INT / BIGINT | 整数类型 |
| Double / Float | DOUBLE PRECISION | 浮点数类型 |
| Date / Timestamp | TIMESTAMP | 时间类型 |
| Boolean | BOOLEAN | 布尔类型 |
| Array | JSONB / 拆表 | 数组通常转为 JSONB 或拆分为关联表 |
| Document | JSONB | 嵌套文档转为 JSONB |

注意：ObjectId 在 MongoDB 中是 12 字节的唯一标识，迁移时通常转为 24 位十六进制字符串，因此使用 `VARCHAR(32)` 足够容纳。

## 数据导入与增量同步

数据导入是迁移的执行阶段，分为全量导入和增量同步两部分。

### 全量数据导入

使用 KingbaseES 提供的数据导入工具或兼容的 SQL 导入命令导入 CSV 数据。

```sql
\copy user_info FROM '/data/user_info.csv' WITH (FORMAT csv, HEADER true, ENCODING 'UTF8');
```

该命令从 `/data/user_info.csv` 文件导入数据到 `user_info` 表。`FORMAT csv` 指定文件格式，`HEADER true` 表示第一行是列名，`ENCODING 'UTF8'` 指定编码。

对于大数据量，建议分批导入，避免单次事务过大导致性能问题。

### 增量同步方案

全量导入完成后，为了保持数据实时一致，需要启动增量同步。

```text
MongoDB OpLog
↓
增量采集程序
↓
解析 INSERT/UPDATE/DELETE
↓
写入 KingbaseES
```

通过采集 MongoDB 的 OpLog（操作日志），解析其中的插入、更新和删除操作，并实时应用到 KingbaseES。这一步可以使用 Kingbase FlySync（KFS）等异构数据同步工具来实现，确保源端数据变化能实时反映到目标端。

## 性能优化与数据校验

导入完成后，进行性能优化和数据校验，确保迁移质量和业务性能。

### 导入前优化

为了提高导入效率，建议在导入前禁用目标表的索引、外键约束和触发器。导入完成后再重建索引和约束。

- <strong>批量插入</strong>：采用批量插入方式，每批插入 1000～5000 条记录，减少数据库交互次数。
- <strong>参数调整</strong>：调整 KingbaseES 相关的内存及性能优化参数，为排序和哈希操作分配更多内存，提升导入性能。
- <strong>大表分区</strong>：对于数据量极大的表，建议使用分区表，将数据分散到多个子表中，提升查询和维护效率。

### 导入后优化

导入完成后，执行 `ANALYZE` 命令更新表的统计信息，帮助查询优化器生成更优的执行计划。

```sql
ANALYZE user_info;
```

### 数据校验

迁移完成后，必须进行数据校验。对比 MongoDB 和 KingbaseES 中的记录数、关键字段值、汇总统计结果，确保数据一致性和完整性。

## 常见问题与注意事项

### 嵌套文档处理

MongoDB 的嵌套文档在迁移到 KingbaseES 时，需要权衡是保持 JSONB 格式还是拆分为多表。如果查询经常访问嵌套字段，拆分为多表可能更符合关系型数据库范式；如果嵌套结构复杂且查询灵活，JSONB 是更好的选择。

### 索引重建

MongoDB 的复合索引、文本索引等在 KingbaseES 中可能有不同的实现方式。迁移后需要根据 KingbaseES 的查询模式重新评估和优化索引，避免索引失效或冗余。

### 应用适配

虽然 KingbaseES 兼容 PostgreSQL 生态与语法，但 MongoDB 使用的是非 SQL 的查询语言。迁移后，应用程序需要适配 SQL 查询方式，或者使用 ORM 框架进行对象关系映射。这是迁移中最大的挑战之一，需要开发团队提前介入。

## 结语

从 MongoDB 迁移到金仓数据库，核心步骤包括前期评估、数据导出与转换、结构适配、数据导入、增量同步以及性能优化。每一步都需要精心设计和执行，以确保数据一致性和业务连续性。

迁移不仅是技术的转换，更是架构的优化。KingbaseES 作为企业级融合数据库，提供了强大的关系型处理能力、JSONB 支持以及丰富的生态工具，能够帮助企业实现平滑的国产化替代。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
