# 金仓数据库生态｜异构数据源实时同步链路：Kingbase FlySync部署实操

本文旨在为已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师提供一套标准化的部署指南。KFS是一款基于增量日志解析技术的异构数据同步软件，支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的实时同步、容灾迁移及数据分发。通过本文，读者将掌握从环境检查、安装部署到链路验证的完整实操流程，确保异构数据源间的实时同步链路稳定运行。

## 1. 操作目标与适用环境

本指南的操作目标是搭建一条从异构源到目标库的实时同步链路。适用环境为已采购KFS软件、具备相应数据库权限及网络连通性的生产或测试环境。

<strong>关键信息</strong>：KFS支持多种同步场景，包括[通用无中间库平滑迁移](https://www.kingbase.com.cn/solution/details_556_751.html)、双轨并行解决方案、单向主备、双中心双活等多种容灾场景，以及湖仓实时数据汇聚。

## 2. 环境准备

在开始部署前，需确认源端和目标端数据库版本是否在支持列表中，并检查网络端口连通性。

### 2.1 支持的数据源清单

KFS支持丰富的异构数据源。源端支持多种主流关系型数据库、开源数据库及云数据库；目标端支持多种主流关系型数据库、开源数据库、云数据库及消息队列等。

### 2.2 系统前置检查

部署KFS前，需确保服务器之间网络互通，且防火墙已放行KFS所需的默认端口。

<strong>关键信息</strong>：部署关键端口包括RMI端口默认<strong>11000</strong>，KUFL端口默认<strong>3112</strong>，HA集群节点通信端口默认<strong>8081</strong>。此外，管控平台默认HTTP端口为8089，服务中心默认端口为8090，比对服务默认端口为8091。

执行以下命令检查端口占用情况（以Linux为例）：

```bash
# 检查RMI端口
netstat -tlnp | grep 11000
# 检查KUFL端口
netstat -tlnp | grep 3112
# 检查HA集群端口
netstat -tlnp | grep 8081
```

预期结果：若端口未被其他进程占用，则命令无输出或仅显示KFS相关进程占用。

## 3. 安装部署

KFS的安装部署遵循标准命令行形态，需在安装用户 `$HOME` 目录下完成配置初始化。

### 3.1 软件包解压与配置初始化

1.  解压安装包至指定目录。
2.  在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

<strong>关键信息</strong>：`flysync.ini` 是KFS的核心配置文件，每个服务段必须包含特定的键值对，如 `install-directory`、`rmi-port`、`kufl-port` 以及HA相关的集群配置。

以下是一个典型的 `flysync.ini` 配置模板示例（适配KFS标准版本）：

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

### 3.2 服务启动与状态检查

1.  执行 `fspm validate` 校验配置文件合法性。
2.  执行 `fspm install` 安装服务。
3.  将 `license.dat` 复制到安装目录。
4.  启动服务 `replicator start`。

<strong>关键信息</strong>：服务启动后，需通过 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 检查服务状态。

预期结果：服务状态应显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，则需检查日志 `fsrepsvc.log` 或 `replicator-user.log`。

## 4. 配置步骤

### 4.1 核心端口配置

在 `flysync.ini` 中，`rmi-port` 默认为 <strong>11000</strong>，`kufl-port` 默认为 <strong>3112</strong>。若环境中这些端口被占用，需在配置文件中显式指定新的端口号，并确保防火墙放行。

### 4.2 同步链路参数配置

KFS支持通过参数指定同步范围。默认情况下，KFS解析所有表对象的DML语句。若需指定特定库或表，可使用 `property=replicator.filter.replicate.do` 参数。

例如，配置 `property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围必须由 `property=replicator.filter.replicate.do` 控制。

### 4.3 HA集群配置

若部署高可用（HA）集群，需在HA包的 `conf` 目录下配置 `config.properties`。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键信息</strong>：HA集群至少需要2台机器加1个可ping通的虚拟节点。虚拟节点的端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。`nodeId` 和 `nodeLists` 必须列出同一集群的全部节点，且成员集合完全一致。

## 5. 验证测试

### 5.1 服务健康检查

执行以下命令验证服务状态：

```bash
fsrepctl services
```

预期结果：所有服务状态显示为 `state: ONLINE`。

### 5.2 同步链路连通性验证

在源端插入测试数据，观察目标端是否实时出现相同数据。同时，可使用 `fsrepctl wait -state ONLINE -limit <秒>` 命令等待服务完全就绪。

### 5.3 数据一致性比对

KFS支持断点续传和数据一致性比对。可通过管控平台或命令行工具执行一致性比对任务，验证源端和目标端数据的一致性。

<strong>关键信息</strong>：KFS具备端到端事务级数据完整性，支持数据一致性比对和修复。

## 6. 常见问题

### Q: KFS部署时，RMI端口和KUFL端口的默认值分别是多少？如果冲突如何修改？

A: RMI端口默认为11000，KUFL端口默认为3112。若冲突，需在配置文件 `flysync.ini` 中显式指定新的端口号，并确保防火墙放行。

### Q: 如何配置KFS只同步特定的数据库或表，而不是全量同步？

A: 使用参数 `property=replicator.filter.replicate.do`。例如，配置为 `flysync.*` 可同步 `flysync` 库下的所有表；具体表名需查阅官方配置语法。

### Q: KFS高可用（HA）集群中，节点间通信的默认端口是多少？

A: HA集群节点通信端口默认为8081（格式如 `IP:8081::PRIORITY`）。注意区分管控平台端口（如有）与HA内部通信端口。

### Q: KFS支持哪些主流数据库作为源端？

A: 支持多种主流关系型数据库、开源数据库、云数据库及消息队列。

### Q: 如何验证同步链路是否正常工作？

A: 检查服务状态（端口监听），查看日志确认无报错，并通过源端插入测试数据，观察目标端是否实时出现相同数据，同时利用KFS的一致性比对功能验证。

## 7. 最佳实践

### 💡 建议：高可用集群部署

在关键业务场景中，建议部署HA集群以确保同步链路的高可用性。HA集群至少需要2台机器加1个虚拟节点，虚拟节点仅参与仲裁。在切换步骤前，必须先核对节点数量与在线状态，未达到半数节点在线时HA不会选主。

### 💡 建议：同步范围精细化控制

为避免同步全量数据造成资源浪费，建议通过 `property=replicator.filter.replicate.do` 参数精确控制同步的库和表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 💡 建议：恢复参数优化

KFS的恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册中的其他值（如100/10s/300s）为示例值，建议根据实际网络环境和业务容忍度进行调整，以提升同步链路的稳定性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
