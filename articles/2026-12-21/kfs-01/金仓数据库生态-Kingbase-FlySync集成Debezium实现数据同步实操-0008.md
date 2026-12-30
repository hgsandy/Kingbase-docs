# 金仓数据库生态｜Kingbase FlySync集成Debezium实现数据同步实操

本文旨在指导运维工程师在已部署 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的环境中，通过集成 Apache Flink CDC 技术栈，实现 KingbaseES 数据库的实时数据同步。KFS 作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，能够灵活对接客户已有的 FlinkCDC 和 Debezium 数据同步平台，为传统商业同步工具（如 OGG）提供高效的平替方案。

## 操作目标

本实操的核心目标是利用 Flink CDC 引擎捕获 KingbaseES 的变更数据（CDC），并通过 KFS 平台进行后续的同步、校验或分发。通过此配置，运维人员可以将新增的 KingbaseES 实例无缝接入现有的数据集成架构中，实现低延迟的数据流转。

<strong>适用环境</strong>：
- 已安装并运行 KFS 管理平台。
- 部署了 Apache Flink 集群。
- 源端或目标端为 KingbaseES 数据库。

## 环境准备

在开始配置之前，必须确保 Flink 环境中包含了必要的依赖包。KFS 对 Debezium 的支持并非以原生插件形式直接暴露，而是通过 Flink CDC 连接器间接集成。

<strong>关键依赖包</strong>：
部署此集成方案需要下载关键的 Flink Connector 依赖包。根据官方文档指引，必须引入 `flink-connector-debezium` 系列包。具体而言，在 Docker 环境或标准安装路径下，需确保存在类似 `flink-connector-debezium-2.3.0.jar` 的文件（版本号可能随 Flink 和 CDC 版本变化，请以实际匹配版本为准）。

💡 <strong>建议</strong>：在添加依赖时，请确保 Flink 的 `lib` 目录下同时包含 `flink-sql-connector-kingbase-cdc` 和 `flink-connector-debezium`。缺少任一依赖都可能导致连接器初始化失败。

## 安装部署

KFS 本身不直接安装 Debezium 引擎，而是通过配置 Flink SQL 作业来调用 CDC 连接器。因此，“安装”步骤主要聚焦于确保 Flink 集群能正确加载 Kingbase CDC 连接器。

1.  <strong>验证连接器可用性</strong>
    在 Flink SQL Client 或 IDE 中，尝试列出可用的连接器，确认 `kingbase-cdc` 已注册。

2.  <strong>配置 Flink 作业</strong>
    创建一个新的 Flink SQL 作业文件。在此步骤中，无需修改 KFS 服务端配置，重点在于 SQL 语句中的连接器声明。

⚠️ <strong>警告</strong>：请勿在 Flink 作业中硬编码数据库密码。建议使用 Flink 的安全认证机制或外部密钥管理服务，避免敏感信息泄露。

## 配置步骤

这是核心配置环节。在 Flink SQL 中创建表时，需指定使用 `kingbase-cdc` 连接器，并通过 `WITH` 子句传递 Debezium 特有的参数。

<strong>关键配置规范</strong>：
所有 Debezium 相关的参数必须以 `debezium.` 为前缀。KFS 的集成逻辑会识别这些前缀，并将其透传给底层的 Debezium 引擎。

以下是一个标准的 Flink SQL 建表示例：

```sql
CREATE TABLE kingbase_source_table (
    id INT,
    name STRING,
    update_time TIMESTAMP
) WITH (
    'connector' = 'kingbase-cdc',
    'hostname' = 'DB_HOST',
    'port' = '54321',
    'username' = 'sync_user',
    'password' = '<your_password>',
    'database-name' = 'test_db',
    'schema-name' = 'public',
    'table-name' = 'test_table',
    'debezium.snapshot.mode' = 'initial',
    'debezium.offset.storage.file.filename' = '/tmp/offsets.dat'
);
```

<strong>参数详解</strong>：
-   `connector`: 必须设置为 `'kingbase-cdc'`。
-   `debezium.snapshot.mode`: 控制全量同步策略，示例中设为 `'initial'` 表示首次同步时进行全量扫描。
-   `debezium.offset.storage.file.filename`: 指定偏移量存储路径，用于断点续传。

💡 <strong>建议</strong>：在生产环境中，`debezium.snapshot.mode` 建议根据业务容忍度设置为 `'initial'` 或 `'never'`。若数据量极大，可考虑先使用 KFS 进行全量迁移，后续仅开启增量同步。

## 验证测试

配置完成后，需验证链路连通性及数据一致性。

<strong>验证步骤</strong>：

1.  <strong>启动 Flink 作业</strong>
    提交上述 SQL 作业。观察 Flink Web UI 或日志，确认作业状态变为 `RUNNING`。

2.  <strong>检查 KFS 同步状态</strong>
    登录 KFS 管控平台，查看对应的同步任务。
    -   预期结果：任务状态应显示为 <strong>ONLINE</strong>。
    -   验证命令：若使用命令行工具，可执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

3.  <strong>数据比对</strong>
    在源端 KingbaseES 插入测试数据，观察目标端或下游系统是否实时出现相同数据。
    -   关键指标：关注 `appliedLastSeqno` 是否增长，以及 `appliedLatency` 是否在可接受范围内。

⚠️ <strong>警告</strong>：若发现数据延迟过高或同步中断，请检查 `fsrepsvc.log`、`failure_record_file.log` 或 `replicator-user.log` 中的错误信息，而非通用的 `flysync.log`。

## 常见问题

### Q：KFS 是否直接提供 Debezium 插件，还是仅通过 Flink CDC 支持？
A：KFS <strong>不直接提供</strong> Debezium 原生插件。它通过集成 Apache Flink CDC，利用 `kingbase-cdc` 连接器间接支持 Debezium 引擎。

### Q：在 Flink SQL 中配置 Kingbase CDC 时，Debezium 参数必须以什么为前缀？
A：必须以 `debezium.` 为前缀。例如 `debezium.snapshot.mode`。若省略前缀，参数可能无法被底层引擎正确识别。

### Q：部署此集成方案需要下载哪些关键的 Flink Connector 依赖包？
A：关键依赖包括 `flink-connector-debezium` 系列包（如 `flink-connector-debezium-2.3.0.jar`）以及 `flink-sql-connector-kingbase-cdc`。

### Q：该方案是否兼容已有的 FlinkCDC 和 Debezium 监控/管理平台？
A：是的。KFS 支持对接客户已有的 FlinkCDC 和 Debezium 数据同步平台，可作为现有架构的扩展或平替方案，无需替换整个监控体系。

## 最佳实践

1.  <strong>高可用配置</strong>：
    在 Flink 作业中，建议启用 Checkpoint 机制，并结合 `debezium.offset.storage.file.filename` 指定可靠的存储路径，确保故障恢复时数据不丢失。

2.  <strong>性能优化</strong>：
    对于大表同步，建议先通过 KFS 进行全量数据搬迁，再开启增量同步。增量同步期间，合理设置 `debezium.snapshot.mode` 为 `'never'` 以避免重复全量扫描。

3.  <strong>兼容性确认</strong>：
    具体 Debezium 版本的兼容性列表可能随 Flink 和 KingbaseES 版本变化。若遇到未知错误，<strong>具体版本兼容性建议向厂商确认</strong>，或查阅对应版本的官方发布说明。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
