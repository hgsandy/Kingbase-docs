# 金仓数据库生态｜Kingbase FlySync部署指南

本文档旨在指导已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，在Linux环境下完成KFS服务端的安装部署、基础同步链路配置及验证。KFS是一款面向异构数据平台间的实时数据同步软件，独立于数据库运行，不承载业务数据存储与查询，主要对标Oracle GoldenGate，支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的数据同步。

<strong>操作目标</strong>：完成KFS服务端部署与基础同步链路配置。
<strong>适用环境</strong>：Linux操作系统，已安装源数据库（如MySQL、Oracle等）和目标数据库（如KingbaseES、MySQL等），且网络互通。

## 环境准备与前置检查

在开始安装前，需确保服务器满足基本的系统依赖，并检查关键端口是否被占用。KFS依赖Java运行环境，请确保已安装JDK 8或更高版本，并配置好`JAVA_HOME`环境变量。

<strong>端口可用性检查</strong>：
KFS服务涉及多个默认端口，部署前需确认这些端口未被其他服务占用。
- <strong>RMI端口</strong>：默认 `11000`，用于服务间通信。
- <strong>KUFL端口</strong>：默认 `3112`，用于日志解析与传输。
- <strong>管控平台端口</strong>：默认 `8089`。
- <strong>服务中心端口</strong>：默认 `8090`。
- <strong>比对服务端口</strong>：默认 `8091`。

⚠️ <strong>警告</strong>：请确保在防火墙中放行相应端口。

## 安装部署步骤

KFS的安装过程标准化，主要通过命令行工具 `fspm` 完成。请确保使用非root用户（如 `kfs` 用户）进行操作，以避免权限问题。

### 3.1 解压与目录结构说明

将安装包上传至服务器后，进行解压。安装目录通常位于 `/opt/kfs/install`。

```bash
# 示例：解压安装包
tar -zxvf KingbaseFlySync_V002R002B20240526.tar.gz -C /opt/kfs/
```

### 3.2 服务启动命令与预期结果

安装过程分为配置校验、安装、许可证复制和服务启动四个阶段。

<strong>步骤 1：校验配置文件</strong>
在执行安装前，必须使用 `fspm validate` 命令校验 `flysync.ini` 配置文件的语法正确性。该命令整行执行，不带参数。

```bash
# 进入安装目录
cd /opt/kfs/install/bin

# 校验配置
./fspm validate
```
<strong>预期结果</strong>：若配置无误，命令应返回 `Validation passed` 或类似成功提示；若有错，会提示具体行号和错误原因。

<strong>步骤 2：执行安装</strong>
校验通过后，执行安装命令。此步骤会将配置文件写入系统环境，并更新 `profile-script`（默认为 `~/.bash_profile`）。

```bash
./fspm install
```
<strong>预期结果</strong>：安装成功提示，并提示需要source环境变量文件。

<strong>步骤 3：复制许可证</strong>
将获得的 `license.dat` 文件复制到安装目录的 `license` 子目录下。

```bash
cp /path/to/license.dat /opt/kfs/install/license/
```

<strong>步骤 4：启动服务</strong>
启动KFS核心服务。

```bash
./replicator start
```
<strong>预期结果</strong>：服务启动成功，后台进程运行。

## 关键配置详解

KFS的核心配置位于安装目录下的 `flysync.ini` 文件。该文件定义了源端、目标端及HA集群的关键参数。

### 4.1 核心配置文件 `flysync.ini` 参数说明

`flysync.ini` 采用INI格式，包含 `[defaults]`、源端节点段（如 `[mysql_master]`）和目标端节点段（如 `[kes_slave]`）。

<strong>[defaults] 段关键参数</strong>：
- `install-directory`：安装路径，如 `/opt/kfs/install`。
- `rmi-port`：RMI通信端口，默认 `11000`。
- `repl_ha_cluster_mode`：是否启用HA模式，设为 `true`。
- `repl_ha_local_cluster_group_id`：本地集群组ID，如 `kfsha_target`。
- `repl_ha_local_cluster_server_lists`：本地集群节点列表，格式为 `IP:PORT::NODE_ID`。
- `repl_ha_master_cluster_group_id`：主集群组ID，如 `kfsha_source`。
- `repl_ha_master_cluster_server_lists`：主集群节点列表。

<strong>源端/目标端段关键参数</strong>：
- `role`：节点角色，`master`（源端）或 `slave`（目标端）。
- `master`：主节点IP。
- `kufl-port`：KUFL监听端口，默认 `3112`。
- `replication-host/port/user/password`：目标数据库的连接信息（源端配置中指向目标库）。
- `datasource-type`：数据源类型，如 `mysql`、`kingbase`。
- `datasource-mysql-conf`：源端数据库配置文件路径（如 `/etc/my.cnf`）。
- `enable-heterogeneous-master`：是否启用异构主库支持，设为 `true`。
- `property=replicator.filter.replicate.do`：同步对象过滤规则，如 `flysync.*`。
- `property=replicator.extractor.dbms.serverId`：源端Server ID，需唯一。
- `repl_auto_recovery_max_attempts`：自动恢复最大尝试次数，默认 `30`。
- `repl_auto_recovery_delay_interval`：恢复延迟间隔，默认 `60s`。
- `repl_auto_recovery_reset_interval`：恢复重置间隔，默认 `300s`。

⚠️ <strong>警告</strong>：`repl_auto_recovery_max_attempts`、`repl_auto_recovery_delay_interval`、`repl_auto_recovery_reset_interval` 的默认值分别为 `30`、`60s`、`300s`。手册中出现的其他数值（如100/10s）仅为示例，实际部署请以默认值或明确标注“示例”的数值为准。

### 4.2 源端与目标端连接配置示例

以下是一个典型的异构同步配置示例，源端为MySQL，目标端为KingbaseES。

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
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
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

<strong>HA配置注意事项</strong>：
若启用HA，需在HA包的 `conf` 目录下创建 `config.properties`，仅包含以下四个键：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
- `nodeId` 和 `nodeLists` 仅出现在 `config.properties` 中。
- `flysync.ini` 中的HA键为 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*`。
- 目标端 `local` 列表放目标集群成员，`master` 列表放源集群成员，两者不得混列。
- HA至少需要2台机器加1个虚拟节点，虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
- 未达到半数节点在线时，HA不会进行主节点切换。

## 验证测试

安装配置完成后，需进行服务健康检查和端到端数据同步验证。

### 5.1 服务健康检查

使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看所有服务状态
./fsrepctl services

# 或检查特定服务状态
./fsrepctl -service replicator status
```
<strong>预期结果</strong>：
- 服务状态应显示为 `state: ONLINE`。
- 注意：状态字段应为 `state`，值为 `ONLINE`、`OFFLINE` 或 `ERROR`，不得使用 `running`、`active` 或 `UP` 等非标准表述。
- 可通过 `appliedLastSeqno` 的增长和 `appliedLatency` 判断同步是否正常。

<strong>等待服务就绪</strong>：
在脚本中可使用以下命令等待服务上线：
```bash
./fsrepctl wait -state ONLINE -limit 60
```

### 5.2 端到端数据同步验证

1. 在源端数据库（如MySQL）的指定表（如 `flysync.test_table`）中插入一条测试数据。
2. 观察目标端数据库（如KingbaseES）对应表的数据。
3. 若数据一致，说明同步链路通畅。
4. 检查KFS日志文件（`fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`）确认无报错。

💡 <strong>建议</strong>：在生产环境部署前，建议先在测试环境模拟断点续传场景（如重启数据库、切换主备），验证KFS的自动恢复能力。[KFS支持节点故障重启自动恢复、断点续传](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，确保数据一致性。

## 常见问题 (FAQ)

### Q：KFS默认的网络端口是多少？
A：RMI端口默认 `11000`，KUFL端口默认 `3112`。管控平台默认 `8089`，服务中心默认 `8090`，比对服务默认 `8091`。

### Q：配置文件中 `replication-host` 指的是源端还是目标端？
A：在源端配置段（如 `[mysql_master]`）中，`replication-host` 指的是<strong>目标端</strong>数据库的连接地址。KFS通过解析源端日志，将数据同步到目标端。

### Q：如何确认KFS服务已成功启动？
A：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，查看输出中是否包含 `state: ONLINE`。

### Q：支持哪些具体的数据库版本作为源端？
A：KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体包括国产数据库DB、GreatSQL、Oracle、MySQL、MariaDB、SQL Server、KingbaseES、DB2、Kafka、KADB、Greenplum、PostgreSQL及RDS云数据库等。具体兼容性建议联系厂商确认。

### Q：同步过程中出现中断如何自动恢复？
A：KFS支持断点续传和自动恢复。默认配置下，最大恢复尝试次数为 `30` 次，每次恢复延迟间隔为 `60s`，重置间隔为 `300s`。当发生数据库重启、主备切换或软件故障后，KFS会自动尝试恢复同步任务。

## 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议启用HA高可用模式，并合理配置 `repl_auto_recovery_max_attempts` 等恢复参数，以应对节点故障。同时，定期监控 `appliedLatency` 和 `appliedLastSeqno`，确保同步延迟在可接受范围内（企业版支持最小延迟50ms）。

💡 <strong>建议</strong>：对于大表同步，建议启用分区子表校验和大表分片校验功能，并配置自定义清除策略，以优化同步性能和数据一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
