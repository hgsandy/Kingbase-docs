# 金仓数据库生态｜Kingbase FlySync异构数据同步软件：部署配置实操指南

本文档旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师提供标准化的落地实操指南。KFS是一款基于增量日志解析技术的数据同步软件，支持异构数据源间的大规模增量数据任意方向流转、实时同步、容灾及迁移。本文重点阐述从环境准备、安装部署到参数配置及链路验证的完整流程，帮助读者快速搭建稳定可靠的数据同步链路。

## 1. 操作目标与适用环境

### 1.1 适用场景与目标
KFS的核心目标是实现异构数据源之间的实时数据集成。它支持一对一、一对多、多对一及级联等多种拓扑结构，能够满足<strong>单向主备实时容灾、双中心双活、多中心多活</strong>以及<strong>湖仓实时数据汇聚</strong>等复杂业务场景。通过配置KFS，您可以实现从传统关系型数据库（如Oracle、SQL Server、MySQL）到金仓数据库或其他目标端的平滑迁移与实时同步。

### 1.2 适合的环境
KFS支持丰富的异构数据源，源端和目标端均可配置为多种主流关系型数据库、开源数据库、云数据库及消息队列。
- <strong>源端示例</strong>：Oracle (10g-19c)、MySQL (5.5-8.0)、SQL Server (2008-2022)、KingbaseES (V7-V9) 等。
- <strong>目标端示例</strong>：KingbaseES、国产数据库、DB2、PostgreSQL、Kafka 等。
- <strong>操作系统</strong>：需确保KFS部署服务器与源/目标数据库网络互通，且时区保持一致，避免事务顺序错乱。

## 2. 环境准备

在正式安装前，必须完成源端数据库的日志开启及权限配置，这是KFS进行增量解析的基础。

### 2.1 系统要求与前置检查
- <strong>网络连通性</strong>：确保KFS服务器能够访问源端数据库的监听端口（如3306、1521、54321等）。
- <strong>用户权限</strong>：创建专用的同步用户（如 `sync_user`），该用户需具备 `REPLICATION` 权限及对应库表的查询权限。
- <strong>时区同步</strong>：建议所有节点（源库、目标库、KFS服务器）时间同步，误差控制在秒级以内。

### 2.2 数据库源端前置条件
不同数据库需开启特定的日志机制以支持增量捕获：
- <strong>MySQL</strong>：需开启 Binlog，且格式必须为 `ROW`。
- <strong>Oracle</strong>：需开启归档日志 (Archive Log)，并配置补充日志。
- <strong>KingbaseES/PostgreSQL</strong>：需开启 WAL 日志，并设置合适的 `wal_level`。

## 3. 安装部署

KFS的安装基于命令行工具 `fspm`，过程标准化，主要涉及解压、校验、安装及服务启动。

### 3.1 软件解压与环境初始化
将KFS安装包解压至指定目录（例如 `/opt/kfs/install`）。在安装用户 `$HOME` 目录下创建配置文件 `flysync.ini`。

<strong>预期结果</strong>：解压目录结构完整，无报错信息。

### 3.2 关键端口确认
在配置前，需确认以下默认端口未被占用，以便规划防火墙策略：
- <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于内部服务通信。
- <strong>Kufl端口</strong>：默认 <strong>3112</strong>，用于数据流传输。
- <strong>HA服务端口</strong>：示例中常使用 <strong>8081</strong>（需在配置中明确）。

<strong>验证方法</strong>：执行 `netstat -tulnp | grep -E '11000|3112|8081'`，确认端口未被其他进程占用。

## 4. 配置步骤

KFS的核心配置集中在 `flysync.ini` 和HA环境的 `config.properties` 中。请严格按照以下结构编写配置。

### 4.1 源端/目标端连接参数配置
在 `flysync.ini` 中定义源端（Master）和目标端（Slave）的连接信息。以下以 MySQL 源端和 KingbaseES 目标端为例：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA集群配置见4.3节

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

<strong>关键参数说明</strong>：
- `replication-host/port/user/password`：源端数据库连接信息。
- `enable-heterogeneous-master=true`：<strong>建议开启</strong>，以避免MySQL解析字符串时出现乱码问题。
- `repl_auto_recovery_*`：恢复参数默认值。`repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`（示例值，可根据实际网络稳定性调整）。

### 4.2 同步范围过滤配置（Filter）
默认情况下，KFS会解析所有表对象的DML语句，这可能导致性能瓶颈。<strong>生产环境务必配置同步范围</strong>。

使用参数 `property=replicator.filter.replicate.do` 指定同步对象。
- <strong>示例</strong>：`property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.3 高可用（HA）集群配置
KFS支持高可用部署，需配置 `config.properties` 和 `flysync.ini` 中的HA参数。

<strong>1. 编辑 `config.properties`（位于HA包conf目录）</strong>
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
- <strong>节点格式</strong>：`IP:PORT::PRIORITY`。数字越大优先级越高，自动选为主机。
- <strong>虚拟节点</strong>：若需参与仲裁但不承载同步，端口可写 `-1`（如 `DB_HOST:-1::0`）。
- <strong>注意</strong>：`nodeLists` 必须列出集群全部节点，且与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 保持一致。

<strong>2. 编辑 `flysync.ini` [defaults] 段</strong>
```ini
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```
- <strong>约束</strong>：目标端 `local` 列表放目标集群成员，源端 `master` 列表放源集群成员，两者不得混列。
- <strong>选主逻辑</strong>：未达到半数节点在线时，HA不会切换主节点。

## 5. 验证测试

配置完成后，通过命令行工具验证服务状态及数据同步链路。

### 5.1 服务启动验证
1. 执行校验命令：`fspm validate`（整行不带参数，仅校验 `flysync.ini`）。
2. 执行安装命令：`fspm install`。
3. 复制 `license.dat` 到安装目录。
4. 启动服务：`replicator start`。

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
- <strong>预期结果</strong>：输出中应包含 `state: ONLINE`。
- <strong>日志检查</strong>：查看 `fsrepsvc.log` 或 `replicator-user.log`，确认无报错，且 `appliedLastSeqno` 持续增长。
- <strong>注意</strong>：KFS同步状态仅使用 `ONLINE` / `OFFLINE` / `ERROR`，请勿使用 `running` 或 `active` 等非标描述。

### 5.2 同步链路连通性测试
1. <strong>DML测试</strong>：在源端执行 `INSERT`、`UPDATE`、`DELETE` 操作。
2. <strong>验证</strong>：在目标端查询对应数据，确认实时出现。
3. <strong>DDL测试</strong>：在源端执行 `CREATE TABLE` 或 `ALTER TABLE`。
4. <strong>验证</strong>：KFS支持DDL同步，目标端应同步生成相同表结构。

<strong>验证方法</strong>：
执行 `fsrepctl wait -state ONLINE -limit 60`，等待服务稳定在线。若超时未返回，检查日志中的 `failure_record_file.log` 排查连接或权限问题。

## 6. 常见问题

### Q：MySQL同步出现字符串乱码？
A：在源端配置段添加 `enable-heterogeneous-master=true`，该参数可优化异构环境下的字符串解析，避免乱码。

### Q：源端MySQL节点Server ID冲突？
A：确保每个MySQL节点配置唯一的 `property=replicator.extractor.dbms.serverId`。若集群中多个节点ID相同，KFS将无法区分日志来源，导致同步中断。

### Q：HA节点无法自动选举？
A：检查 `config.properties` 中的 `nodeLists` 格式是否为 `IP:PORT::PRIORITY`。同时确保所有节点网络互通，且在线节点数达到半数以上。若节点数不足半数，系统将保持静止，不触发选主。

### Q：同步范围过大导致性能瓶颈？
A：默认解析所有表DML性能开销大。务必配置 `property=replicator.filter.replicate.do` 指定具体库表，如 `db.table` 或 `db.*`，以缩小同步范围，提升性能。

### Q：源端数据库连接失败？
A：检查 `replication-host`、`replication-port`、`replication-user` 及密码配置是否正确。确认源端数据库防火墙允许KFS服务器IP连接，且用户具备 `REPLICATION` 权限。

## 7. 最佳实践

💡 <strong>建议开启断点续传与一致性比对</strong>
KFS支持断点续传，服务重启后可自动从上次位置继续同步，无需担心中断丢失数据。在迁移初期或定期，建议利用KFS内置的一致性比对功能，执行全量比对与修复，确保端到端数据完整性。

💡 <strong>建议合理规划同步拓扑</strong>
- <strong>容灾场景</strong>：建议使用单向主备或双活拓扑，确保数据实时备份。
- <strong>数据分发</strong>：建议使用一对多拓扑，将源端数据分发至多个目标端。
- <strong>版本兼容</strong>：部署前请确认源端数据库版本在支持列表中（如Oracle 19c, MySQL 8.0），避免使用未充分测试的旧版本。

💡 <strong>建议配置专属同步用户</strong>
不要使用 `root` 或 `sys` 等超级管理员账户进行同步。创建具备最小权限的 `sync_user`，仅赋予 `REPLICATION` 及目标库表的读写权限，以提升系统安全性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
