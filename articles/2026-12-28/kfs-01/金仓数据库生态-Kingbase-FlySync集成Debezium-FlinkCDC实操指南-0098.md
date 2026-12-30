# 金仓数据库生态｜Kingbase FlySync集成Debezium：FlinkCDC实操指南

本文旨在指导已采购电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）的DBA和运维工程师，如何在KFS环境中通过Flink CDC框架集成Debezium，实现基于KingbaseES数据库的实时数据同步。适用场景为：将KingbaseES数据库的变更[实时同步](https://www.kingbase.com.cn/product/details_552_584.html)至下游系统，并复用客户现有的FlinkCDC或Debezium监控与调度平台。

## 操作目标

本指南的核心目标是完成KFS与Flink CDC环境的对接，确保KingbaseES数据库的增量变更能被Debezium准确捕获并传输。通过标准化配置，运维人员可以解决连接器加载、参数映射及链路连通性验证等问题。

<strong>关键目标</strong>：
1. 确认KFS支持将新增的KingbaseES数据库接入客户已有的FlinkCDC/Debezium数据同步平台。
2. 掌握在Flink SQL中定义`kingbase-cdc`连接器并配置Debezium参数的方法。
3. 验证从源端KingbaseES到下游目标的数据同步链路稳定性。

## 环境准备

在开始配置前，需确保基础环境满足KFS与Flink CDC集成的要求。

<strong>系统要求</strong>：
- 操作系统：Linux（参考KFS通用部署文档）。
- 组件依赖：
  - <strong>KFS服务端/客户端</strong>：已完成安装并正常运行。
  - <strong>Flink集群</strong>：若采用流式集成模式，需确保Flink集群可用。
  - <strong>必备JAR包</strong>：需准备 `flink-connector-debezium-2.3.0.jar`（或对应版本）及 `kingbase-cdc` 连接器包。

<strong>前置检查</strong>：
- <strong>数据库配置</strong>：确认KingbaseES数据库已开启WAL或归档日志，确保增量数据可追溯。
- <strong>网络连通性</strong>：测试KFS服务端口、Flink JobManager端口及KingbaseES数据库端口的网络连通性。

⚠️ <strong>警告</strong>：请确保JAR包版本与Flink集群版本兼容，避免类冲突导致任务启动失败。

## 安装部署

### 步骤 1：部署KFS基础环境

按照KFS标准流程完成安装。

1. 解压安装包。
2. 在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3. 执行 `fspm validate` 校验配置。
4. 执行 `fspm install` 安装服务。
5. 复制 `license.dat` 到安装目录。
6. 启动服务：`replicator start`。
7. 验证状态：执行 `fsrepctl services`，确认关键服务 `state: ONLINE`。

*预期结果*：KFS服务进程启动成功，日志无报错，服务状态显示为ONLINE。

### 步骤 2：集成Debezium连接器

将Debezium相关依赖包部署至Flink环境。

1. 将 `flink-connector-debezium-2.3.0.jar` 拷贝至Flink的 `lib` 目录或KFS指定的插件目录。
2. 重启Flink TaskManager以加载新类库。

*预期结果*：Flink任务提交时能识别Debezium类库，无 `ClassNotFoundException` 异常。

## 配置步骤

### 关键配置 1：Flink SQL连接器定义

在Flink SQL中创建源表时，需指定使用KFS提供的`kingbase-cdc`连接器。

```sql
CREATE TABLE source_table (
    id INT,
    name STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'connector' = 'kingbase-cdc',
    'hostname' = 'DB_HOST',
    'port' = '54321',
    'username' = 'sync_user',
    'password' = '<占位符>',
    'database-name' = 'testdb',
    'schema-name' = 'public',
    'table-name' = 'users'
);
```

*注意*：版本适配性需参照具体KFS版本文档，确保连接器版本匹配。

### 关键配置 2：Debezium参数映射

在创建同步表的配置中，需显式配置Debezium相关参数。<strong>参数命名必须严格遵循 `debezium.` 前缀规范</strong>，否则配置不生效。

```sql
CREATE TABLE source_table (
    id INT,
    name STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'connector' = 'kingbase-cdc',
    -- ... 其他基础连接参数 ...
    'debezium.snapshot.mode' = 'initial',
    'debezium.offset.storage.file.filename' = '/data/offsets/kingbase.offsets'
);
```

<strong>示例参数说明</strong>：
- `debezium.snapshot.mode`：配置初始数据同步策略。`initial` 表示首次同步时进行全量快照，`never` 表示跳过全量同步。
- `debezium.offset.storage.file.filename`：配置偏移量文件存储路径，用于断点续传。

*预期结果*：KFS同步任务日志显示连接器加载成功，参数解析无误，无配置警告。

## 验证测试

### 连通性测试

1. 执行简单的 `SELECT *` 查询源表。
2. 观察Flink任务日志，确认能捕获到DDL/DML变更。

*预期结果*：任务状态稳定，日志中无连接错误，能实时看到源端数据变更。

### 数据一致性验证

1. 在源端KingbaseES数据库插入测试数据。
2. 对比源端与目标端数据，确认CDC链路数据完整。

*预期结果*：目标端数据与源端完全一致，无丢失或重复。

### 平台集成验证

若接入现有FlinkCDC平台，确认任务在平台中可见且状态正常。

*预期结果*：监控平台显示任务运行正常，延迟指标在预期范围内。

## 常见问题

### Q：报错 `connector not found` 或 `ClassNotFoundException`？
A：检查 `flink-connector-debezium` 和 `kingbase-cdc` 的JAR包是否已正确放置至Flink的 `lib` 目录，并重启Flink任务管理器。

### Q：Debezium参数不生效？
A：确认参数是否以 `debezium.` 开头。例如应配置 `debezium.snapshot.mode` 而非 `snapshot.mode`。

### Q：初始数据同步失败？
A：检查 `debezium.snapshot.mode` 配置，若设为 `never` 则跳过初始同步；若需同步全量，请设为 `initial` 并确保源表可访问。

### Q：偏移量文件写入失败？
A：检查 `debezium.offset.storage.file.filename` 指定的路径权限，确保运行KFS/Flink的用户有写入权限。

### Q：如何确认KFS与Debezium集成版本兼容性？
A：建议联系技术支持获取对应KFS版本与Flink/Debezium版本的适配列表。

## 最佳实践

💡 <strong>建议</strong>：
1. <strong>参数标准化</strong>：建立Debezium参数配置模板，统一快照模式和偏移量存储策略，减少配置错误。
2. <strong>监控告警</strong>：利用FlinkCDC平台监控Debezium读取延迟，及时发现同步停滞。
3. <strong>版本管理</strong>：严格管理 `flink-connector-debezium` 与Flink版本的一致性，避免类冲突。

通过遵循上述步骤和最佳实践，运维人员可以高效完成KFS与Debezium的集成，实现稳定可靠的数据同步链路。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
