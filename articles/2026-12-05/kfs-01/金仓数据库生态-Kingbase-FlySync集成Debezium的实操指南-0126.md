# 金仓数据库生态｜Kingbase FlySync集成Debezium的实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导运维工程师和DBA在电科金仓异构数据同步软件Kingbase FlySync（简称KFS）环境中集成Debezium技术栈，特别是通过Flink CDC场景，实现对KingbaseES（KES）数据库的实时数据捕获与同步。KFS支持将新增的KES数据库接入到客户已有的FlinkCDC或Debezium数据同步平台中，这为传统基于PG插件（如`wal2json`）的同步方案提供了现代化的替代路径。

## 1. 操作目标与适用环境

### 1.1 操作目标
本次操作的核心目标是利用KFS提供的连接器能力，在Flink环境中部署Debezium相关的组件，从而实现对KES数据库变更数据（CDC）的实时捕获。通过配置`kingbase-cdc`连接器，用户可以将KES作为数据源，将变更数据流式传输至下游系统（如Doris、Hive或其他数据仓库）。

### 1.2 适用环境说明
本指南适用于已采购KFS且具备Flink计算环境的用户。适用环境包括：
- <strong>数据库环境</strong>：源端为KingbaseES（KES），目标端支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- <strong>计算引擎</strong>：已部署Apache Flink集群。
- <strong>网络环境</strong>：Flink集群节点需能访问KES数据库的网络端口，且需配置相应的防火墙白名单。

## 2. 环境准备与依赖检查

在开始集成之前，必须确保Flink环境中包含了正确的连接器依赖。KFS通过Flink CDC框架集成Debezium，因此需要引入特定的JAR包以支持KES的CDC读取功能。

### 2.1 系统与环境要求
- Flink版本需与连接器版本兼容，建议参考官方兼容性列表。
- 确保Flink集群有足够的内存和CPU资源来处理CDC数据流，特别是在全量同步阶段。
- 确认KES数据库已开启逻辑复制槽或相应的日志记录功能（具体配置需参考KES数据库文档）。

### 2.2 必备组件清单（JAR包）
根据官方文档示例，集成Debezium功能需要以下关键JAR包：
- `flink-connector-debezium-2.3.0.jar`：提供Debezium核心连接器支持。
- `flink-connector-kingbase-cdc-1.0.5-SNAPSHOT.jar`：提供KES专用的CDC连接器支持。

⚠️ <strong>注意</strong>：请确保下载的JAR包版本与您的Flink版本及KFS版本相匹配。版本不匹配可能导致类加载错误或运行时异常。具体版本兼容性建议参考官方最新技术资料。

## 3. 安装部署：集成Debezium连接器

### 3.1 部署Flink CDC连接器JAR包
将上述JAR包放置在Flink集群的`lib`目录下。如果是YARN或Kubernetes模式，请确保这些JAR包被正确分发到所有TaskManager节点。

```bash
# 示例：将JAR包复制到Flink lib目录
cp flink-connector-debezium-2.3.0.jar /opt/flink/lib/
cp flink-connector-kingbase-cdc-1.0.5-SNAPSHOT.jar /opt/flink/lib/
```

### 3.2 预期结果与验证
部署完成后，重启Flink集群或重新提交Job。执行后应看到Flink Web UI中显示已加载`kingbase-cdc`连接器。

<strong>验证方法</strong>：
在Flink SQL客户端中执行以下命令，检查连接器是否可用：
```sql
SHOW CONNECTORS;
```
预期输出中应包含`kingbase-cdc`。

## 4. 配置步骤：Flink SQL源表定义

### 4.1 配置`kingbase-cdc`连接器
在Flink SQL中创建源表时，使用`connector='kingbase-cdc'`指定连接器类型。这是KFS集成Debezium的关键步骤，它允许Flink读取KES的变更数据。

### 4.2 Debezium参数规范（`debezium.xxx`）
在配置`kingbase-cdc`连接器时，<strong>Debezium相关的参数必须使用`debezium.`作为前缀</strong>。例如，配置快照模式应写为`debezium.snapshot.mode`，而不是简写的`snapshot.mode`。这是官方明确要求的配置规范，错误的前缀会导致参数解析失败。

以下是一个典型的Flink SQL源表定义示例：

```sql
CREATE TABLE kingbase_source (
    id INT,
    name STRING,
    age INT,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'connector' = 'kingbase-cdc',
    'hostname' = 'DB_HOST',
    'port' = '54321',
    'username' = 'sync_user',
    'password' = '<占位符>',
    'database-name' = 'flysync_db',
    'schema-name' = 'public',
    'table-name' = 'user_info',
    'debezium.snapshot.mode' = 'initial',
    'debezium.offset.storage.file.filename' = '/tmp/offset.dat'
);
```

<strong>关键配置说明</strong>：
- `debezium.snapshot.mode`：控制初始同步时的快照行为，`initial`表示先进行全量快照，再进行增量同步。
- `debezium.offset.storage.file.filename`：指定偏移量存储文件路径，用于断点续传。

## 5. 验证测试：同步链路检查

### 5.1 数据一致性验证
配置完成后，启动Flink Job。在KES源端插入或更新数据，观察下游目标表（如Doris）是否同步更新。

<strong>验证方法</strong>：
1. 在KES源端执行插入操作：
   ```sql
   INSERT INTO user_info (id, name, age) VALUES (1, 'Alice', 25);
   ```
2. 在下游目标端查询数据，确认记录已存在且数据一致。

### 5.2 监控与日志确认
检查Flink Job的监控界面，确认Job状态为`RUNNING`。查看Flink日志，确认没有报错信息，且能看到`kingbase-cdc`连接器的初始化日志。

<strong>验证方法</strong>：
在Flink Web UI中查看Job的`Subtasks`状态，确保所有子任务均为`RUNNING`。同时，检查相关日志文件，确认同步链路正常。

## 6. 常见问题 (FAQ)

### Q：KFS集成Debezium是直接连接还是需要借助Flink？
A：根据现有资料，KFS主要通过 <strong>Flink CDC</strong> 框架集成Debezium。即使用Flink作为计算引擎，通过`kingbase-cdc`连接器（底层利用Debezium逻辑）来捕获KES的变更数据。

### Q：在Flink SQL中配置KES CDC源时，Debezium参数应该怎么写？
A：必须使用`debezium.`作为参数前缀。例如，配置快照模式应写为`debezium.snapshot.mode = 'initial'`，而不是`snapshot.mode`。

### Q：集成Debezium需要下载哪些特定的JAR包？
A：需要引入`flink-connector-debezium`和`flink-connector-kingbase-cdc`。具体版本示例为`flink-connector-debezium-2.3.0.jar`和`flink-connector-kingbase-cdc-1.0.5-SNAPSHOT.jar`（请以官方最新兼容版本为准）。

### Q：这种集成方式与传统PG插件（如wal2json）有什么区别？
A：传统方式通常依赖PG插件进行日志解析。KFS集成Debezium/Flink CDC方案旨在替代这些插件，提供更统一的数据同步平台接入能力，特别是针对已有FlinkCDC或Debezium平台的用户。

### Q：如果配置参数没有加`debezium.`前缀会怎样？
A：配置可能不生效或导致解析错误。官方文档明确指出，在`kingbase-cdc`连接器中，Debezium相关参数需写为`debezium.xxx`的形式。

## 7. 最佳实践

### 7.1 版本兼容性建议
由于KFS版本序列与数据库产品相互独立，<strong>建议定期关注KFS官方发布的版本更新说明</strong>，以确保连接器与Flink版本、KES版本的兼容性。对于生产环境，建议使用经过测试的稳定版本组合。

### 7.2 性能优化注意事项
- <strong>快照模式选择</strong>：根据业务需求选择合适的快照模式。对于大表，`initial`模式可能需要较长时间，建议结合增量同步策略。
- <strong>资源分配</strong>：CDC同步对CPU和内存有一定要求，建议根据数据量合理分配Flink TaskManager的资源。
- <strong>网络优化</strong>：确保Flink集群与KES数据库之间的网络带宽充足，避免网络瓶颈影响同步延迟。

💡 <strong>建议</strong>：将KFS集成作为传统PG插件的现代化替代方案，提升兼容性和可维护性。通过Flink CDC框架，您可以更灵活地处理复杂的数据同步场景。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
