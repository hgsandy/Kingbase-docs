# 金仓数据库生态｜Kingbase FlySync与Kafka集成部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导 DBA 和运维工程师在 Linux 环境下，完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）与 Kafka 的集成配置。重点解决 KFS v2r2c4 版本中“显示数据更新前值（Before Value）”的功能落地，以及 KFS 高可用（HA）集群与基础服务的端口规划。

<strong>适用环境</strong>：Linux 操作系统，KFS 版本 v2r2c4 及以上，Kafka 集群已正常运行。

## 环境准备与依赖检查

在开始配置前，需确保基础环境满足连通性与版本要求。

1.  <strong>Kafka 外部监听配置</strong>：
    为确保 KFS 能连接 Kafka，需在 Kafka 的 `server.properties` 中将 `listeners` 修改为 `PLAINTEXT://对外 IP 地址:9092`。若仅配置 `localhost`，外部同步服务将无法建立连接。

2.  <strong>版本确认</strong>：
    执行 `fspm list` 或查看安装日志，确认当前 KFS 版本为 <strong>v2r2c4</strong> 或更高。低于此版本不支持 Kafka 入库时显示更新前的值。

3.  <strong>网络连通性</strong>：
    确保 KFS 服务器到 Kafka Broker 的 9092 端口，以及到 Zookeeper 的 2181 端口网络可达。

## 安装部署与端口规划

KFS 的安装与 HA 集群配置涉及关键端口，需提前规划防火墙策略。

### 1. 基础安装
解压安装包后，在安装用户 `$HOME` 目录下编写 `flysync.ini`。执行 `fspm validate` 校验配置，随后执行 `fspm install` 完成安装。复制 `license.dat` 至安装目录，启动服务。

### 2. HA 集群配置
若部署高可用集群，需在 `config.properties` 中配置节点信息。

⚠️ <strong>警告</strong>：HA 集群节点间通信默认使用 <strong>8081</strong> 端口。请确保防火墙开放此端口，且集群内各节点 IP 与端口组合唯一。

```ini
# config.properties 示例
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>预期结果</strong>：执行 `fsrepctl services` 后，集群节点状态显示为 `ONLINE`，且节点间能正常通信。

### 3. 关键端口说明
- <strong>Kufl 端口</strong>：目标端 KFS 服务默认监听 <strong>3112</strong> 端口，用于内部数据交换。
- <strong>RMI 端口</strong>：通过 `flysync.ini` 中的 `rmi-port` 配置，默认通常为 11000。
- <strong>HA 通信端口</strong>：集群节点间默认使用 <strong>8081</strong> 端口。

## 配置步骤：Kafka 入库与前项值显示

实现 Kafka 入库时显示数据更新前的值，需分别配置源端提取规则与目标端消息模板。

### 步骤 1：源端提取规则配置
在 `flysync.ini` 的源端服务段（如 `[mysql_master]`）中，开启日志补全与前值获取功能。

```ini
[mysql_master]
# 开启日志补全，确保能捕获完整事务信息
replicator.extractor.dbms.autoIdentity=full
# 开启获取更新前的值
replicator.extractor.dbms.getBeforeCols=true
# 包含所有列，避免遗漏字段
replicator.filter.bic.includeAllCols=true
# 指向自定义的 JSON 规则文件，定义哪些列需要显示前值
replicator.extractor.dbms.beforeColsFile=/home/flysync/beforeColsRule.json
```

<strong>验证方法</strong>：启动 Extract 进程，检查 `fsrepsvc.log`，确认无规则加载错误，且日志中出现 `beforeColsFile` 加载成功的记录。

### 步骤 2：目标端应用配置
在 `flysync.ini` 的目标端服务段（如 `[kafka_target]`）中，启用模板并配置 Kafka 连接参数。

```ini
[kafka_target]
# 启用模板功能
replicator.applier.dbms.useTemplate=true
# 指向 Kafka 消息模板文件
replicator.applier.dbms.dmlTemplatePath=/path/to/kafka.vm
# 设置消息编码为 UTF-8，防止乱码
replicator.applier.dbms.msgEncoding=UTF-8
# Kafka 连接参数
replicator.applier.dbms.zookeeperString=${replicator.global.db.host}:2181
# 写入 Kafka 需要的 ACK 数量，默认 all
replicator.applier.dbms.requireacks=all
# 消息重试次数，默认 0
replicator.applier.dbms.retrycount=0
```

<strong>预期结果</strong>：启动 Applier 进程后，能成功连接 Kafka 集群，并发送测试消息。

## 验证测试

配置完成后，需进行端到端验证。

1.  <strong>连通性测试</strong>：
    在 KFS 服务器执行 `telnet <kafka_ip> 9092`，确认端口可达。

2.  <strong>功能验证</strong>：
    - 在源数据库执行一条 `UPDATE` 语句，修改某行数据。
    - 在 Kafka 目标端消费该表对应的 Topic。
    - <strong>预期结果</strong>：消费到的消息体中，应同时包含 `before`（更新前值）和 `after`（更新后值）字段，且数据准确无误。

## 常见问题

### Q: Kafka 连接失败，提示连接拒绝？
A: 检查 Kafka `server.properties` 中的 `listeners` 是否配置了对外 IP，而非仅 `localhost`。同时确认 KFS 服务器的防火墙是否放行了 9092 端口。

### Q: 目标端未显示更新前的值？
A: 确认源端是否开启 `replicator.extractor.dbms.getBeforeCols=true`，且 KFS 版本是否 >= v2r2c4。若版本较低，此功能不可用。

### Q: HA 集群节点无法通信？
A: 检查防火墙是否开放 <strong>8081</strong> 端口。确认 `config.properties` 中 `nodeLists` 与 `flysync.ini` 中 `repl_ha_local_cluster_server_lists` 的节点 IP 和端口格式完全一致。

### Q: 消息乱码？
A: 检查目标端配置 `replicator.applier.dbms.msgEncoding` 是否设置为 `UTF-8`。若源端字符集非 UTF-8，需确保编码转换正确。

### Q: 如何修改 KFS 默认监听端口？
A: 修改 `flysync.ini` 中的 `kufl-port`（默认 3112）和 `rmi-port`，重启 KFS 服务生效。注意同步修改防火墙策略。

## 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议自定义 <strong>3112</strong> 和 <strong>8081</strong> 端口，避免与其他服务冲突，并记录端口映射表。`kafka.vm` 模板文件应纳入版本控制，便于维护消息格式。HA 集群中至少保留两个节点，优先级配置合理，避免脑裂。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
