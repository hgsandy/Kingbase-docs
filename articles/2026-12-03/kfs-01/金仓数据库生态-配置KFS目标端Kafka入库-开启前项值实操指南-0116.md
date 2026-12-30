# 金仓数据库生态｜配置KFS目标端Kafka入库：开启前项值实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/657e5857-e15f-4fa5-b894-5269fe2930d7.webp)

本文档旨在指导DBA和运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）目标端至Kafka集群的配置，重点解决Kafka外部访问及“更新前值（Before Value）”数据的捕获与入库问题。通过本指南，您可以确保数据同步链路的正确性和完整性，实现从源数据库变更到Kafka消息队列的实时、精准同步。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作的核心目标是配置KFS目标端，使其能够将数据库的变更数据实时同步至Kafka集群，并在Kafka消息中保留数据更新前的旧值（Before Value）。这通常用于构建数据审计、复杂事件处理（CEP）或作为数据仓库的增量数据源。

### 1.2 适用环境
- **操作系统**：Linux (CentOS 7+, Ubuntu 18.04+)
- **KFS版本**：v2r2c4 及以上版本（支持Before Value功能）
- **Kafka版本**：2.x 或 3.x 版本
- **前置条件**：KFS源端已配置完成并运行正常；Kafka集群已部署并可访问。

## 2. 前置检查清单

### 2.1 Kafka集群网络配置
在配置KFS之前，必须确保Kafka集群允许来自KFS目标端服务器的外部连接。
- **检查项**：确认Kafka Broker是否允许外部IP连接。
- **操作**：修改Kafka配置文件 `server.properties`，将 `listeners=PLAINTEXT://:9092` 修改为 `listeners=PLAINTEXT://<对外IP地址>:9092`。
- **验证**：从KFS目标端服务器使用 `telnet <Kafka_IP> 9092` 测试连通性，确保网络通畅。

### 2.2 KFS目标端基础环境
- **检查项**：确认KFS同步服务已安装，且 `flysync.ini` 配置文件存在。
- **注意**：确认 `kufl-port` 端口（默认3112）未被占用，且防火墙已放行该端口，确保KFS内部组件间通信正常。

## 3. 安装部署与基础配置

### 3.1 KFS目标端服务启动
按照标准安装链路，完成KFS目标端的解压、校验、安装及服务启动。
- **步骤**：
  1. 解压安装包。
  2. 在安装用户 `$HOME` 编写 `flysync.ini`。
  3. 执行 `fspm validate`（整行不带参数）校验配置。
  4. 执行 `fspm install` 安装。
  5. 复制 `license.dat` 到安装目录。
  6. 启动服务：`replicator start`。
- **预期结果**：服务状态显示为 `active (running)`，日志无报错。
- **验证**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，查看输出中 `state: ONLINE`。

### 3.2 关键配置文件 `flysync.ini` 配置
在KFS目标端的 `flysync.ini` 中，需配置以下Kafka相关属性。这些参数决定了Kafka消息的结构和可靠性。

| 参数名 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `replicator.applier.dbms.embedCommitTime` | true | 是否在消息中嵌入提交时间 |
| `replicator.applier.dbms.embedSchemaTable` | true | 是否在消息中嵌入Schema和表名 |
| `replicator.applier.dbms.requireacks` | all | 确认机制，默认all |
| `replicator.applier.dbms.retrycount` | 0 | 重试次数，默认0 |
| `replicator.applier.dbms.zookeeperString` | ${replicator.global.db.host}:2181 | Zookeeper连接串 |

⚠️ **警告**：修改配置文件后需重启KFS同步服务生效。请确保配置文件的语法正确，否则可能导致服务启动失败或同步中断。

## 4. 配置Kafka入库与前项值（Before Value）

### 4.1 源端配置开启Before Value
要在Kafka消息中获取更新前的值，需在源端提取器中开启相关配置。
- **适用版本**：v2r2c4+
- **步骤**：
  1. 在源端提取器配置中开启前项值捕获：
     ```ini
     replicator.extractor.dbms.getBeforeCols=true
     ```
  2. 配置 `beforeColsRule.json` 文件，定义需要捕获前项值的表或列规则。
- **验证**：检查源端日志，确认提取器已加载 `beforeColsRule.json` 且无解析错误。

### 4.2 目标端配置Kafka模板
目标端需要知道如何将数据库变更映射为Kafka消息格式。
- **步骤**：
  1. 准备Kafka应用模板文件（如 `kafka.vm`），该文件定义了如何将数据库变更映射为Kafka消息。
  2. 在目标端 `flysync.ini` 中指定模板路径：
     ```ini
     replicator.applier.dbms.dmlTemplatePath=/path/to/kafka.vm
     ```
- **注意**：确保 `/path/to/kafka.vm` 文件存在且具有可读权限。模板文件的内容需符合KFS的模板语法规范。

### 4.3 HA集群端口配置注意事项
若部署KFS-HA集群，节点地址配置格式为 `IP:PORT::PRIORITY`。
- **说明**：文档示例中使用的 `8081` 端口仅为示例值，**非官方默认端口**。
  - 管控平台默认端口：**8089**
  - 服务中心默认端口：**8090**
  - 比对服务默认端口：**8091**
- **操作**：请根据实际部署规划修改 `nodeLists` 中的端口号，确保与官方默认端口或自定义规划一致，避免冲突。HA至少需要2台机器加1个可ping通的虚拟节点，未达半数节点在线不切换。

## 5. 验证测试

### 5.1 同步链路连通性验证
- **方法**：在源端执行一条UPDATE语句。
- **预期**：KFS目标端日志显示成功发送消息至Kafka。
- **验证**：在Kafka消费者端订阅相应Topic，确认收到消息，且消息中包含Schema、Table及CommitTime信息。

### 5.2 前项值（Before Value）功能验证
- **方法**：
  1. 在源端数据库中更新一条记录，保留其旧值。
  2. 在Kafka消费者端查看接收到的JSON消息。
- **预期结果**：消息体中应包含 `before` 字段，且其值等于更新前的数据库字段值。
- **验证**：对比数据库更新前的值与Kafka消息中的 `before` 字段值，确保一致。

## 6. 常见问题 (FAQ)

### Q：Kafka消息中未显示更新前的值（Before Value）？
A：请检查源端配置是否已设置 `replicator.extractor.dbms.getBeforeCols=true` 并正确加载了 `beforeColsRule.json`。同时确认KFS版本是否支持该功能（需v2r2c4+）。

### Q：KFS目标端无法连接Kafka集群？
A：检查Kafka `server.properties` 中的 `listeners` 是否已修改为对外IP地址。同时检查KFS目标端服务器的 `kufl-port`（默认3112）及网络防火墙策略。

### Q：修改 `flysync.ini` 后服务未生效？
A：KFS配置修改后必须重启同步服务。请使用 `systemctl restart kfssync` 或对应管理命令重启。

### Q：HA集群配置中的端口8081报错？
A：8081仅为文档示例端口。请根据实际部署的管控平台（8089）、服务中心（8090）等默认端口或自定义规划修改 `nodeLists` 配置。

### Q：Kafka消息中缺少Schema或表名信息？
A：检查 `flysync.ini` 中 `replicator.applier.dbms.embedSchemaTable` 是否设置为 `true`（默认值）。

## 7. 最佳实践

💡 **建议**：确保源端和目标端KFS版本一致，特别是涉及Before Value等高级功能时，建议统一升级至v2r2c4或更高版本。版本不一致可能导致功能缺失或行为异常。

💡 **建议**：建立端口映射表，明确记录KFS各组件（管控、服务、比对）及Kafka的端口号，避免HA配置时混淆示例值与默认值。错误的端口配置会导致集群通信失败。

💡 **建议**：`kafka.vm` 模板文件应纳入版本控制，确保不同环境间配置的一致性。模板的变更应经过测试验证，避免影响生产环境的同步稳定性。

💡 **建议**：针对Kafka发送失败重试次数（`retrycount`）设置监控告警，防止数据丢失。虽然默认重试次数为0，但在生产环境中建议根据业务容忍度适当调整并监控重试日志。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
