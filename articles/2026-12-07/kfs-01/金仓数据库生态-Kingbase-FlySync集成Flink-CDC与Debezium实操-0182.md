# 金仓数据库生态｜Kingbase FlySync集成Flink CDC与Debezium实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本指南旨在帮助运维工程师和DBA将 <strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)</strong> 与现有的 Flink CDC、Debezium 数据同步平台进行集成。通过本实操，您可以实现将新增的 KingbaseES 数据库无缝接入客户已有的 FlinkCDC、Debezium 数据同步平台中，完成实时数据捕获与同步。

<strong>适用环境</strong>：
- 源端：KingbaseES 数据库（已开启归档日志）。
- 集成层：Apache Flink 集群。
- 目标端：KFS 同步服务或下游数据仓库。

## 1. 操作目标

### 1.1 场景说明
在传统的数据集成方案中，KingbaseES 往往难以直接对接成熟的 Flink CDC 生态。KFS 支持通过 Flink CDC 集成 Debezium 进行数据同步，允许用户在 Flink SQL 环境中直接配置 KingbaseES 源表。这种架构使得 KFS 能够作为数据同步的关键组件，<strong>将新增的 KingbaseES 数据库接入客户已有的 FlinkCDC、Debezium 数据同步平台中</strong>，从而实现异构数据源的实时同步。

### 1.2 适用环境
本实操适用于以下技术栈组合：
- <strong>数据库</strong>：KingbaseES。
- <strong>同步引擎</strong>：KFS（作为数据同步软件，独立于数据库运行）。
- <strong>集成框架</strong>：Apache Flink（需支持 CDC 连接器）。
- <strong>网络环境</strong>：Flink 集群节点与 KingbaseES 数据库之间网络互通。

## 2. 环境准备

### 2.1 系统要求
在开始集成之前，请确保 Flink 集群和 KingbaseES 数据库满足以下基础要求：
- Flink 版本建议与 Debezium 连接器兼容的主流版本。
- KingbaseES 数据库已开启 WAL 归档，并配置了足够的 `wal_level` 为 `logical` 或兼容级别。
- 确保 Flink 任务运行节点拥有访问 KingbaseES 数据库的 JDBC 权限。

### 2.2 前置检查清单
- [ ] 确认 KingbaseES 数据库用户具备复制权限。
- [ ] 确认 Flink 集群已安装 `kingbase-cdc` 连接器所需的依赖 Jar 包。
- [ ] 检查网络防火墙是否放行 KingbaseES 端口及 Flink JobManager/TaskManager 端口。
- [ ] 准备 `debezium` 相关的配置文件或参数映射表。

## 3. 安装部署

### 3.1 KFS 组件安装
KFS 作为数据同步工具，需独立部署。请按照标准命令行形态完成安装：
1. 解压安装包至目标目录。
2. 在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。
3. 执行 `fspm validate` 校验配置完整性。
4. 执行 `fspm install` 完成安装。
5. 复制 `license.dat` 到安装目录。
6. 启动服务 `replicator start`。

### 3.2 Flink 集群准备
Flink 集群需配置好 `kingbase-cdc` 连接器。
- 将 KingbaseES 的 JDBC 驱动 Jar 包放入 Flink 的 `lib` 目录。
- 确保 `debezium` 相关的连接器 Jar 包已就绪。
- 验证 Flink 集群状态正常，JobManager 可访问。

## 4. 配置步骤

### 4.1 Flink SQL 建表语句配置
在 Flink SQL 客户端中，使用 `kingbase-cdc` 连接器创建源表。这是集成 Debezium 的核心步骤。

```sql
CREATE TABLE kingbase_source (
    id INT,
    name STRING,
    update_time TIMESTAMP
) WITH (
    'connector' = 'kingbase-cdc',
    'hostname' = 'DB_HOST',
    'port' = '54321',
    'username' = 'sync_user',
    'password' = '<占位符>',
    'database-name' = 'test_db',
    'schema-name' = 'public',
    'table-name' = 'test_table',
    'debezium.snapshot.mode' = 'initial',
    'debezium.offset.storage.file.filename' = '/opt/flink/data/offsets.dat'
);
```

<strong>预期结果</strong>：Flink 任务能够识别 KingbaseES 的表结构，并准备启动 CDC 读取。

### 4.2 Debezium 参数详解
在 `WITH` 子句中，需配置关键的 Debezium 参数以控制同步行为：
- `debezium.snapshot.mode`：控制快照行为。
- `debezium.offset.storage.file.filename`：指定偏移量存储文件路径，确保断点续传。

<strong>关键配置项说明</strong>：
- <strong>snapshot.mode</strong>：决定首次同步时的快照策略。
- <strong>offset.storage</strong>：确保同步进度持久化，避免重启后从头开始。

## 5. 验证测试

### 5.1 链路连通性验证
启动 Flink 任务后，通过以下方式验证链路：
1. 在 KingbaseES 中执行 `INSERT` 或 `UPDATE` 操作。
2. 观察 Flink Web UI 中任务的 `Source` 阶段是否产生数据。
3. 检查 KFS 同步服务的日志，确认是否收到来自 Flink 的数据。

<strong>验证方法</strong>：执行后应看到 Flink 任务状态为 `RUNNING`，且 KFS 日志中出现对应的同步记录。

### 5.2 数据一致性校验
- 对比源端 KingbaseES 表与目标端 KFS 同步后的表数据。
- 检查主键是否一致，数据量是否匹配。
- 验证增量数据是否实时捕获。

<strong>关键结论</strong>：**通过配置 kingbase-cdc 连接器及相应的 debezium.* 参数，可实现实时数据捕获与同步。**

## 6. 常见问题

### 6.1 快照模式配置错误
Q：`debezium.snapshot.mode` 有哪些可选值及其区别？
A：常见值包括 `initial`（首次同步全量+增量）、`never`（仅增量）、`when_needed`（无主键时全量）。<strong>正确配置可确保数据同步的完整性与一致性，需根据业务场景选择。</strong>

### 6.2 偏移量文件找不到
Q：配置 `debezium.offset.storage.file.filename` 时，文件路径有何权限要求？
A：Flink 任务运行用户需对指定路径有读写权限。若路径不存在，需提前创建目录并赋予权限。

### 6.3 连接超时问题
Q：使用 `kingbase-cdc` 连接器时，是否需要单独安装 Debezium 客户端？
A：不需要。Debezium 功能已集成在 Flink CDC 连接器中，只需配置参数即可。

### 6.4 权限不足
Q：如果 KingbaseES 开启归档日志，CDC 同步延迟通常是多少？
A：延迟取决于网络、数据量及归档配置。通常应在秒级。<strong>若延迟过高，需检查数据库负载及网络带宽。</strong>

### 6.5 版本兼容性
Q：如何验证 Flink 任务已正确捕获 KingbaseES 的增量变更数据？
A：通过检查 Flink 任务的 `appliedLastSeqno` 是否增长，以及目标端数据是否实时更新。

## 7. 最佳实践

### 7.1 性能调优建议
- <strong>建议</strong>：合理设置 `debezium.snapshot.mode` 为 `initial` 仅用于首次同步，后续使用 `never` 以减少资源消耗。
- <strong>原因</strong>：避免每次重启都进行全量快照，提升增量同步效率。

### 7.2 高可用配置
- <strong>建议</strong>：在 Flink 集群中启用 Checkpoint 机制，并配置 `debezium.offset.storage` 为持久化存储。
- <strong>原因</strong>：确保任务故障恢复时，能从最近偏移量继续同步，实现数据一致性。

<strong>💡 建议</strong>：在生产环境中，建议对 KingbaseES 的 CDC 同步进行监控，设置延迟告警阈值，以便及时发现同步瓶颈。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
