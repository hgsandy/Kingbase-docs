# 金仓数据库生态｜Kingbase FlySync集成Debezium的Flink CDC同步配置指南

本文旨在指导运维工程师在 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 环境中，通过 Flink CDC 集成 Debezium 进行异构数据同步。KFS 支持将新增的金仓数据库（KingbaseES）作为数据源接入客户现有的 FlinkCDC 或 Debezium 数据同步平台，也可替代传统 PostgreSQL 解码插件（如 wal2json、pg_output 等）。本文提供基于 Flink SQL 的标准配置框架、关键参数适配说明及链路验证方法，帮助读者快速完成国产化替代或新增接入任务。

## 操作目标与适用环境

本指南的核心目标是利用 KFS 对 Flink CDC 的集成能力，实现源端数据库到目标端的实时数据同步。适用环境包括：
1. <strong>目标端</strong>：已部署 KFS 的运维环境，支持 KingbaseES 作为同步目标。
2. <strong>源端</strong>：支持 PostgreSQL 兼容协议的数据库（如 KingbaseES 或其他开源关系型数据库）。
3. <strong>集成平台</strong>：已部署 Apache Flink 集群，并具备 Flink SQL 客户端访问权限。

<strong>注意</strong>：KFS 在此场景下作为数据同步软件运行，不承载业务数据存储与查询，与 KingbaseES 数据库内核互补。

## 环境准备

在开始配置前，请确保满足以下前置条件：

1. <strong>KFS 版本要求</strong>：确认已安装支持 Flink CDC 集成的 KFS 版本。
2. <strong>Flink 环境依赖</strong>：
   - 安装 Apache Flink 集群（建议版本 1.14+）。
   - 下载并放置 `kingbase-cdc` 连接器 JAR 包至 Flink 的 `lib` 目录。
   - 确保 Flink 集群与源端、目标端网络互通。
3. <strong>前置检查清单</strong>：
   - 源端数据库已开启逻辑复制槽或相应 CDC 功能。
   - 目标端 KingbaseES 已创建好对应的目标表结构。
   - 同步用户具备读取源端数据及写入目标端的权限。

## 安装与集成部署

KFS 与 Flink CDC 的集成并非通过修改 KFS 内核实现，而是通过 KFS 提供的标准化接口或配置模板，使 Flink 能够识别并处理 KFS 管理的数据流。

1. <strong>确认 KFS 服务状态</strong>：
   登录 KFS 管控节点，检查同步服务是否在线。
   ```bash
   # 检查 KFS 同步服务状态
   fsrepctl services
   ```
   <strong>预期结果</strong>：输出中应显示关键服务的 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请先排查服务日志 `fsrepsvc.log`。

2. <strong>集成 Flink CDC Connector</strong>：
   将 `kingbase-cdc` 连接器 JAR 包上传至 Flink 集群的 `lib` 目录，并重启 Flink TaskManager 以加载新连接器。

   ⚠️ <strong>警告</strong>：在生产环境修改 Flink 库文件可能导致集群重启，请提前规划维护窗口。

3. <strong>配置 Flink SQL Client</strong>：
   确保 Flink SQL Client 能够连接到 Flink Cluster Manager，并具备执行 DDL 和 DML 的权限。

## 配置步骤

### 4.1 Debezium 核心参数配置示例

KFS 支持通过 Flink SQL 创建同步表，并在 `WITH` 子句中配置 Debezium 标准参数。以下是基于 `kingbase-cdc` 连接器的标准配置模板：

```sql
CREATE TABLE source_table (
    id INT,
    name STRING,
    update_time TIMESTAMP,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'connector' = 'kingbase-cdc',
    'hostname' = 'DB_HOST',
    'port' = '54321',
    'username' = 'sync_user',
    'password' = '<占位符>',
    'database-name' = 'testdb',
    'schema-name' = 'public',
    'table-name' = 'test_table',
    'debezium.snapshot.mode' = 'initial',
    'debezium.offset.storage.file.filename' = 'offset.dat',
    'debezium.include.schema.changes' = 'false'
);
```

<strong>关键参数说明</strong>：
- `connector`: 指定为 `kingbase-cdc`，这是 KFS 支持的专用连接器。
- `debezium.snapshot.mode`: 控制初始同步行为，常用值为 `initial`（全量+增量）或 `never`（仅增量）。
- `debezium.offset.storage.file.filename`: 指定偏移量存储文件，用于断点续传。

### 4.2 关键参数适配性说明

在 KFS 环境中配置 Debezium 参数时，需注意以下适配性细节：

1. <strong>快照模式限制</strong>：
   `debezium.snapshot.mode` 的值需与源端数据库的实际支持能力匹配。若源端为 KingbaseES，需确认其是否支持基于逻辑复制的快照读取。若不支持全量快照，建议设置为 `initial` 并配合 KFS 的全量搬迁能力进行数据初始化。

2. <strong>偏移量存储</strong>：
   `debezium.offset.storage.file.filename` 指向的文件路径需对 Flink TaskManager 进程可写。在分布式环境中，建议使用共享文件系统或数据库存储偏移量，而非本地文件，以避免单点故障。

3. <strong>版本兼容性</strong>：
   Debezium 配置参数的具体行为可能随 Flink CDC 版本变化。若遇到参数不识别错误，请查阅当前使用的 Flink CDC 版本文档。

## 验证测试

配置完成后，必须通过以下步骤验证同步链路是否通畅及数据一致性。

### 5.1 同步链路连通性验证

1. <strong>启动同步任务</strong>：
   在 Flink SQL Client 中执行创建目标表的语句，并插入测试数据。
   ```sql
   CREATE TABLE target_table (
       id INT,
       name STRING,
       update_time TIMESTAMP,
       PRIMARY KEY (id) NOT ENFORCED
   ) WITH (
       'connector' = 'jdbc',
       'url' = 'jdbc:kingbase://DB_HOST:54321/testdb',
       'username' = 'sync_user',
       'password' = '<占位符>',
       'table-name' = 'test_table'
   );

   INSERT INTO target_table SELECT * FROM source_table;
   ```

2. <strong>检查 KFS 同步状态</strong>：
   回到 KFS 管控界面或使用命令行工具检查同步任务状态。
   ```bash
   # 检查特定同步任务的详细状态
   fsrepctl -service replicator status
   ```
   <strong>预期结果</strong>：
   - 服务状态显示 `state: ONLINE`。
   - 查看 `appliedLastSeqno` 是否持续增长，表明增量数据正在同步。
   - 检查 `appliedLatency`，确保延迟在可接受范围内（如秒级）。

### 5.2 数据一致性校验方法

1. <strong>行数比对</strong>：
   在源端和目标端分别执行计数查询，确认总行数一致。
   ```sql
   -- 源端
   SELECT COUNT(*) FROM test_table;
   -- 目标端
   SELECT COUNT(*) FROM test_table;
   ```

2. <strong>关键字段校验</strong>：
   随机抽取部分数据，比对关键字段（如 `id`, `name`）的值是否完全一致。
   ```sql
   SELECT id, name FROM test_table ORDER BY id LIMIT 10;
   ```

3. <strong>KFS 内置校验工具</strong>：
   若 KFS 版本支持内置校验服务，可启动校验任务进行全量数据比对。
   ```bash
   # 启动校验服务（示例命令，具体依版本而定）
   fsrepctl validate --source source_table --target target_table
   ```
   <strong>预期结果</strong>：校验报告应显示 `0 mismatches`。若存在差异，需检查同步链路中的转换规则或源端数据完整性。

## 常见问题

### Q：KFS 是否提供现成的 Debezium 模板文件？
<strong>A</strong>：KFS 不直接提供独立的 Debezium 模板文件（如 JSON/YAML），而是通过 Flink SQL 的 `WITH` 子句提供配置参数模板。用户需根据上述 SQL 示例，替换 `hostname`、`port`、`username`、`password` 等实际连接信息即可快速生成等效配置。

### Q：在 KFS 中配置 `debezium.snapshot.mode` 时，不同版本有哪些特殊限制？
<strong>A</strong>：不同版本的 Flink CDC 连接器对 `snapshot.mode` 的支持可能略有差异。例如，早期版本可能仅支持 `initial` 和 `never`，而新版本可能支持 `schema_only`。若源端数据库不支持逻辑复制快照，设置为 `initial` 可能导致任务失败。建议先在小规模测试环境中验证快照模式的有效性。

### Q：如何将 KFS 作为新增数据源无缝接入客户现有的 FlinkCDC/Debezium 平台？
<strong>A</strong>：KFS 支持将 KingbaseES 作为新增数据源接入现有平台。操作关键在于：
1. 在 Flink 中安装 `kingbase-cdc` 连接器。
2. 使用 KFS 提供的标准 JDBC URL 和 CDC 参数格式创建源表。
3. 确保现有 Flink 集群的网络策略允许访问 KingbaseES 的复制端口。
4. 利用 KFS 的断点续传能力，确保在平台重启或任务失败后能从上次偏移量继续同步。

### Q：KFS 替代传统 PG 解码插件（如 wal2json）后，在 Flink CDC 中配置有何不同？
<strong>A</strong>：主要区别在于连接器类型和参数前缀。
- <strong>连接器</strong>：从 `postgresql-cdc` 或 `jdbc` 改为 `kingbase-cdc`。
- <strong>参数</strong>：Debezium 标准参数（如 `debezium.*`）通常保持不变，但需确认 KFS 版本是否支持所有 Debezium 参数。KFS 可能封装了一些底层参数，用户无需直接配置 `wal2json` 相关参数，只需关注 `kingbase-cdc` 特有的配置项。

### Q：如何验证 KFS 与 Debezium 集成后的数据同步延迟和一致性？
<strong>A</strong>：
1. <strong>延迟验证</strong>：通过 `fsrepctl status` 查看 `appliedLatency` 字段，或通过 KFS 管控平台监控实时延迟曲线。
2. <strong>一致性验证</strong>：
   - <strong>实时</strong>：在源端插入数据后，立即在目标端查询，确认数据可见性。
   - <strong>全量</strong>：使用 KFS 内置校验工具或自定义脚本进行全量数据比对，确保无丢失、无重复。
   - <strong>监控</strong>：结合 Flink 的监控指标（如 `recordsIn`、`recordsOut`）与 KFS 的同步状态，综合判断链路健康度。

## 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议启用 <strong>断点续传</strong> 功能，并合理配置 `debezium.offset.storage.file.filename` 或数据库存储偏移量，以确保在 Flink 任务重启或 KFS 服务切换时，同步能够从上次提交的位置继续，避免数据重复或丢失。

💡 <strong>建议</strong>：对于大规模数据同步，建议将 `debezium.snapshot.mode` 设置为 `initial` 并结合 KFS 的全量搬迁能力进行初始化，而非依赖 Debezium 自身的快照功能，以获得更优的性能和稳定性。

💡 <strong>建议</strong>：定期监控 KFS 同步服务的 `state` 和 `appliedLatency`。若发现延迟持续增加，应检查源端数据库的负载、网络带宽以及目标端 KingbaseES 的写入性能，必要时调整同步并发度或优化目标表索引。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
