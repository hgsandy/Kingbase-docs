# 金仓数据库生态｜Kingbase FlySync对接Kafka目标端配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0df92546-b714-4b82-a1b3-dca87c7eb795.webp)

本文档旨在指导已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，完成KFS向Kafka目标端的数据同步配置。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过配置`flysync.ini`中的Applier参数，可实现自定义消息格式（如包含更新前值）及关键参数设置。

<strong>操作目标</strong>：
1. 确保Kafka服务端开启外部监听，允许KFS写入。
2. 配置KFS目标端（Applier）使用Velocity模板引擎，实现消息格式自定义。
3. 配置源端与目标端参数，捕获数据变更前的旧值（Before Value）。
4. 验证KFS到Kafka的同步链路通畅性及服务状态。

<strong>适用环境</strong>：
- <strong>KFS版本</strong>：v2r2c4及以上（支持前项值功能）；C4及以上（支持模板路径参考）。
- <strong>目标端</strong>：Kafka集群（需支持外部访问）。
- <strong>源端</strong>：支持主键补全的数据库（如V8版本Oracle/MySQL等，需开启日志补全）。

## 1. 操作目标与适用环境

本指南聚焦于KFS对接Kafka作为目标端的完整配置流程。KFS通过Applier模块将源端变更数据转换为Kafka消息。核心能力包括：
- <strong>自定义消息格式</strong>：通过Velocity模板（如`kafka.vm`）定义消息结构。
- <strong>前项值捕获</strong>：在消息中包含更新前的值（`before`字段），需源端开启日志补全。
- <strong>可靠性保障</strong>：配置ACK机制、重试次数及Zookeeper连接串，确保数据不丢失。

## 2. 环境准备

### 2.1 系统与环境要求
- <strong>Kafka服务端</strong>：必须配置外部监听地址，允许KFS所在服务器通过IP+端口访问。
- <strong>网络连通性</strong>：KFS服务器需能访问Kafka Broker及Zookeeper集群。
- <strong>权限要求</strong>：KFS安装用户需有权限修改`flysync.ini`及读取模板文件。

### 2.2 前置检查清单
- [ ] Kafka `server.properties`中`listeners`已修改为外部IP。
- [ ] Zookeeper集群运行正常，KFS可解析其主机名或IP。
- [ ] 源端数据库已开启Binlog/Redo日志，并配置好同步用户权限。
- [ ] KFS安装目录已创建，`flysync.ini`模板文件（如`kafka.vm`）已就绪。

## 3. 安装部署与基础配置

### 3.1 KFS服务端口配置说明
KFS安装后，需在`flysync.ini`中配置基础服务端口。关键端口包括：
- <strong>RMI端口</strong>：`rmi-port`，默认值通常为11000，用于服务间通信。
- <strong>KUFL端口</strong>：`kufl-port`，目标端KFS服务默认端口为<strong>3112</strong>，源端KFS服务端口需与源端配置一致。
- <strong>安装目录</strong>：`install-directory`，指定KFS安装路径，如`/opt/kfs/install`。

⚠️ <strong>注意</strong>：示例配置中的HA端口（如8081）仅为特定部署场景值，非全局默认端口。KFS管控平台默认端口为8089，服务中心为8090，比对服务为8091。

### 3.2 Kafka服务端前置配置
在Kafka服务端`server.properties`中，确保外部监听已开启：
```properties
# 修改前
# listeners=PLAINTEXT://:9092

# 修改后（替换为实际对外IP）
listeners=PLAINTEXT://DB_HOST:9092
```
此步骤确保KFS Applier模块能通过指定IP和端口写入消息。

## 4. 配置步骤：Kafka目标端对接

### 4.1 核心配置文件位置
KFS的主配置文件为`flysync.ini`，默认路径位于安装用户`$HOME`目录下。所有同步相关配置均在此文件中定义。

### 4.2 目标端（Applier）关键参数配置
在`flysync.ini`的对应服务段（如`[kes_slave]`）中，配置Kafka Applier参数：

```ini
[kes_slave]
role=slave
master=DB_HOST
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase

# Kafka Applier 关键配置
property=replicator.applier.dbms.embedCommitTime=true
property=replicator.applier.dbms.embedSchemaTable=true
property=replicator.applier.dbms.keyFormat=string
property=replicator.applier.dbms.requireacks=all
property=replicator.applier.dbms.retrycount=0
property=replicator.applier.dbms.zookeeperString=DB_HOST:2181
```

<strong>参数说明</strong>：
- `embedCommitTime`：是否在消息中嵌入提交时间，默认`true`。
- `embedSchemaTable`：是否嵌入模式名和表名，默认`true`。
- `requireacks`：写入Kafka集群需要的ACK数量，默认`all`（可选`1`或`all`）。
- `retrycount`：每个消息的重试次数，默认`0`。
- `zookeeperString`：Zookeeper连接串，格式为`hostname:port`。

### 4.3 高级功能：自定义消息格式（含更新前值）

#### 启用模板引擎
在目标端配置中，启用Velocity模板引擎并指定模板路径：

```ini
property=replicator.applier.dbms.useTemplate=true
property=replicator.applier.dbms.dmlTemplatePath=/home/flysync/replication/flysync/flysync-replicator/support/msg-template/kafka.vm
property=replicator.applier.dbms.msgEncoding=UTF-8
```
- `useTemplate`：启用模板解析。
- `dmlTemplatePath`：模板文件路径。C4版本可参考`sample.vm`。
- `msgEncoding`：消息编码，建议设为`UTF-8`。

#### 捕获更新前值（Before Value）
若需在Kafka消息中包含更新前的值，需同时配置源端和目标端：

<strong>源端配置</strong>（以V8版本为例）：
```ini
# 开启无主键表日志补全
property=replicator.extractor.dbms.autoIdentity=full
# 指定前项值规则文件
property=replicator.extractor.dbms.beforeColsFile=/home/flysync/beforeColsRule.json
# 包含所有列
property=replicator.filter.bic.includeAllCols=true
# 获取前项值
property=replicator.extractor.dbms.getBeforeCols=true
```
`beforeColsRule.json`示例：
```json
{"water_revenue.*":"id","mytest.table_test2":"id"}
```
此配置确保源端在提取数据时，不仅包含当前值，还包含更改前的值。

<strong>目标端配置</strong>：
在模板文件`kafka.vm`中，通过Velocity语法引用`before`字段。KFS会自动将源端提取的`before`值嵌入到消息中。

## 5. 验证测试

### 5.1 服务状态验证
启动KFS同步服务后，检查服务状态是否为`ONLINE`：

```bash
fsrepctl services
```
预期输出中，目标端服务状态应为：
```
state: ONLINE
```
若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`日志文件排查原因。

### 5.2 数据同步链路验证
1. <strong>源端插入/更新数据</strong>：在源库执行DML操作。
2. <strong>Kafka消费验证</strong>：使用Kafka消费者工具订阅相应Topic。
3. <strong>检查消息内容</strong>：
   - 确认消息中包含`commitTime`、`schema`、`table`等嵌入信息。
   - 若配置了前项值，检查消息中是否包含`before`字段，且值为更新前的数据。
   - 确认消息格式符合`kafka.vm`模板定义。

<strong>验证命令示例</strong>：
```bash
kafka-console-consumer.sh --bootstrap-server DB_HOST:9092 --topic <topic_name> --from-beginning
```

## 6. 常见问题

### Q：KFS写入Kafka时，如何配置以确保消息不丢失？
A：配置`requireacks=all`确保所有ISR副本确认写入；设置`retrycount>0`启用重试机制；同时确保Kafka服务端`min.insync.replicas`配置合理。

### Q：如何在KFS同步消息中嵌入数据变更前的旧值？
A：需在源端开启`autoIdentity=full`、`getBeforeCols=true`及`beforeColsFile`配置；目标端启用模板引擎并引用包含`before`字段的模板。

### Q：KFS目标端使用Kafka模板功能时，`flysync.ini`中需要配置哪些关键路径？
A：需配置`dmlTemplatePath`指向实际的Velocity模板文件（如`kafka.vm`），并确保`useTemplate=true`。

### Q：KFS HA部署中，节点地址和端口应如何正确配置以避免通信故障？
A：`repl_ha_local_cluster_server_lists`和`nodeLists`需列出同一集群全部节点，格式为`IP:端口::优先级`。确保节点间网络互通，且端口未被防火墙拦截。

### Q：如果Kafka服务不在本地，KFS如何配置Zookeeper连接串和Kafka Broker地址？
A：在`flysync.ini`中配置`zookeeperString`为Zookeeper集群地址；在Applier配置中指定Kafka Broker的`bootstrap.servers`（若模板中引用）或通过其他方式确保KFS能访问Broker。

## 7. 最佳实践

💡 <strong>建议</strong>：
1. <strong>ACK策略</strong>：生产环境建议将`requireacks`设置为`all`，以确保数据强一致性，但需权衡写入性能。
2. <strong>模板维护</strong>：Velocity模板文件应纳入版本控制，修改后需重启Applier服务生效。
3. <strong>前项值性能</strong>：开启`getBeforeCols`会增加源端日志解析开销，建议在业务低峰期测试性能影响。
4. <strong>HA节点优先级</strong>：在HA部署中，合理设置节点优先级（如`::100`、`::90`），确保主节点故障时能快速切换。
5. <strong>日志监控</strong>：定期监控`fsrepsvc.log`和`failure_record_file.log`，及时发现同步异常。

通过上述配置，KFS可稳定地将异构数据源变更同步至Kafka，并支持自定义消息格式及前项值捕获，满足复杂数据集成需求。具体兼容性建议联系厂商确认。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
