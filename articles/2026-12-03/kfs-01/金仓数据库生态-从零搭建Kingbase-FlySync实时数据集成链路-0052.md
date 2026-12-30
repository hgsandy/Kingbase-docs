# 金仓数据库生态｜从零搭建Kingbase FlySync实时数据集成链路

本文旨在为DBA和运维工程师提供一份可操作的电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）部署指南，实现异构数据源的实时同步链路搭建。KFS是面向同城/异地灾备、平滑迁移、数据集中共享等场景的实时数据同步产品，基于增量日志解析技术，实现异构数据源间大规模增量数据的任意方向流转和实时同步。

## 1. 操作目标

本操作的目标是完成KFS的基础安装、配置及链路验证。适用环境为Linux操作系统，源端和目标端需为多种主流关系型数据库、开源数据库、云数据库及消息队列。

**前置知识要求**：
- 熟悉Linux命令行操作及文件权限管理。
- 了解源端数据库的日志模式配置（Archive Log/Binlog）。
- 掌握基本的网络连通性检查方法。

## 2. 环境准备

### 2.1 系统要求与依赖检查

确保目标服务器满足最低硬件要求。对于增量同步能力，1C2G环境可支持每天文档给出的吞吐口径B的数据同步。若涉及全量搬迁，对外口径为200GB/小时，但具体性能受现场环境影响。

### 2.2 源端数据库准备

源端数据库需开启增量日志捕获功能。
- **Oracle**：需开启Archive Log模式，并配置 supplemental log。
- **MySQL**：需开启Binlog，格式建议为ROW。
- **KingbaseES**：需开启WAL日志。

在源端创建同步专用用户，并赋予必要的读取权限（如SELECT权限）。

### 2.3 目标端数据库准备

目标端需创建对应的数据库、用户及表结构（若开启DDL同步则自动处理）。
- 创建同步用户，赋予INSERT、UPDATE、DELETE等写入权限。
- 确保目标端数据库版本在支持列表中（如KingbaseES V7-V9、MySQL 5.7/8.0等）。

### 2.4 KFS 安装包与环境变量配置

从官方渠道获取KFS安装包。解压后，在安装用户 `$HOME` 目录下初始化基础配置。

## 3. 安装部署

### 3.1 解压与目录结构说明

将安装包解压至指定目录，例如 `/opt/kfs`。

```bash
# 示例：解压安装包
tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
```

### 3.2 初始化 KFS 基础配置

在安装用户目录下创建 `flysync.ini` 配置文件。该文件是KFS的核心配置，包含源端和目标端的连接信息及HA集群配置。

**⚠️ 警告**：配置文件中涉及密码等敏感信息，请确保文件权限设置为 `600`，仅安装用户可读写。

参考配置模板如下（适配V9及后续版本）：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

### 3.3 启动 KFS 服务与验证

执行校验命令检查配置语法：

```bash
fspm validate
```

若校验通过，执行安装命令：

```bash
fspm install
```

将 `license.dat` 复制到安装目录。启动服务：

```bash
replicator start
```

**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到 `state: ONLINE`。

## 4. 配置步骤

### 4.1 配置源端 Extract 进程

在 `flysync.ini` 的 `[mysql_master]` 段中，配置 `replication-host`、`replication-port` 及认证信息。确保 `datasource-type` 与源端数据库类型一致。

### 4.2 配置目标端 Replicat 进程

在 `[kes_slave]` 段中，配置目标端的连接信息。注意 `master` 字段指向源端KFS节点，`replication-host` 指向目标数据库。

### 4.3 配置同步过滤规则

通过 `property=replicator.filter.replicate.do` 指定同步范围。例如 `flysync.*` 表示同步 `flysync` 用户下的所有对象。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.4 启动同步链路

配置完成后，重启服务以加载新配置：

```bash
replicator restart
```

## 5. 验证测试

### 5.1 检查进程状态

使用 `fsrepctl services` 查看各组件状态。

**验证方法**：确保所有服务状态为 `state: ONLINE`。若为 `ERROR`，请查看 `fsrepsvc.log` 日志。

### 5.2 数据一致性验证

在源端插入测试数据：

```sql
INSERT INTO flysync.test_table VALUES (1, 'test_data');
```

观察目标端是否实时出现该数据。

**验证方法**：在目标端查询 `test_table`，确认数据一致。

### 5.3 延迟监控

KFS最小数据同步延迟为50ms。

**验证方法**：通过监控工具或日志中的 `appliedLatency` 字段观察延迟情况。正常情况应保持在毫秒级。

## 6. 常见问题

### Q：源端日志解析失败
A：检查源端数据库日志模式（Archive/Binlog）是否开启，以及同步用户是否有足够的读取权限。

### Q：目标端写入权限拒绝
A：确认目标端同步用户具有INSERT、UPDATE、DELETE等权限，且目标表结构已存在。

### Q：进程启动后无日志输出
A：检查 `fsrepsvc.log` 和 `failure_record_file.log`。确认端口（如11000、3112）是否被防火墙阻断。

### Q：网络连通性检查
A：确保源端KFS节点能访问源数据库，目标端KFS节点能访问目标数据库。测试端口连通性。

### Q：版本兼容性报错
A：确认KFS版本与源/目标数据库版本兼容。具体版本兼容性建议向厂商确认。

## 7. 最佳实践

💡 **建议**：配置资源配额以限制同步进程对源库的影响。KFS支持资源配额管理，建议将源端CPU占用率控制在5%以内。

💡 **建议**：在高可用（HA）部署中，确保HA集群至少包含2台机器加1个可ping通的虚拟节点。虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。

💡 **建议**：定期监控 `appliedLastSeqno` 的增长情况，确保同步链路未停滞。若发现延迟升高，检查网络带宽及源端数据库负载。

### HA 部署注意事项

HA 集群配置中，`config.properties` 文件需放置在HA包conf目录。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

**关键信息**：`nodeId`、`nodeLists`、`groupId`、`dataPath` 仅出现在 `config.properties` 中。`flysync.ini` 中的HA键为 `repl_ha_local_cluster_*` 与 `repl_ha_master_cluster_*`，两边不得互换。

### 性能调优小贴士

- **小事务合并入库**：KFS支持小事务合并，可有效提升写入性能。
- **多线程并行解析**：利用多线程并行解析和入库，提高同步效率。
- **数据传输压缩**：在带宽受限场景下，开启数据传输压缩可减少网络负载。

### 断点续传与容错

KFS支持断点续传，包括数据库重启、主备集群切换、同步软件故障后。恢复参数默认值为：`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`（手册里的100/10s/300s为示例值，需根据实际场景调整）。

**验证方法**：模拟源端数据库重启，观察KFS进程是否自动恢复并继续同步，数据是否一致。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
