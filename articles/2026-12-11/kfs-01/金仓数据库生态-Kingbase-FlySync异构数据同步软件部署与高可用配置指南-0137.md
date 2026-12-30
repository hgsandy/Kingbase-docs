# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与高可用配置指南

本文档旨在为DBA和运维工程师提供<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的标准安装、配置及验证指南。KFS是一款面向异构数据源的实时数据同步产品，基于[增量日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，实现大规模增量数据的任意方向流转。本文以主流关系型数据库环境为例，演示从解压安装到HA高可用部署的完整链路，确保读者能“跟着做就能跑通”。

## 操作目标

本指南的目标是完成KFS服务端的安装、基础配置及高可用（HA）集群搭建。适用环境为Linux操作系统，源端与目标端均为支持的主流关系型数据库（如Oracle、MySQL、KingbaseES等）。<strong>核心目标</strong>是建立一条稳定、实时的数据同步链路，并验证服务状态为`ONLINE`。

## 环境准备

在开始安装前，请确保目标服务器满足以下基础条件：
1. 操作系统：CentOS 7+ 或 RedHat 7+。
2. 网络：确保服务器间网络互通，特别是RMI端口（默认11000）和KUFL端口（默认3112）的连通性。
3. 用户：使用非root用户（如`kfsuser`）进行操作，避免权限问题。

## 安装部署

### 步骤1：解压安装包

将KFS安装包上传至服务器，并在安装用户 `$HOME` 目录下解压。

```bash
# 假设安装包为 kfs_install.tar.gz
tar -zxvf kfs_install.tar.gz
cd kfs_install
```

<strong>预期结果</strong>：当前目录下出现 `fspm` 可执行文件及 `flysync.ini` 模板文件。

### 步骤2：初始化配置文件

在安装用户 `$HOME` 下创建 `flysync.ini` 文件。<strong>注意</strong>：KFS不依赖环境变量，所有配置均写入此文件。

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

<strong>预期结果</strong>：`flysync.ini` 文件生成，包含源端（mysql_master）和目标端（kes_slave）的基本连接信息。

### 步骤3：执行安装与许可证部署

运行 `fspm` 工具进行校验和安装，并部署许可证文件。

```bash
# 1. 校验配置
./fspm validate

# 2. 执行安装
./fspm install

# 3. 复制许可证文件到安装目录
cp license.dat /opt/kfs/install/
```

<strong>预期结果</strong>：控制台输出 `Installation successful`，且 `/opt/kfs/install` 目录下存在 `license.dat`。

### 步骤4：启动服务

```bash
# 启动 replicator 服务
cd /opt/kfs/install
./replicator start

# 验证服务状态
./fsrepctl services
```

<strong>预期结果</strong>：服务状态显示 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

## 配置步骤

### 步骤5：配置HA高可用集群

KFS支持HA部署，需配置 `config.properties` 文件。该文件位于HA包的 `conf` 目录下。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键说明</strong>：
- <strong>端口区分</strong>：`8081` 为HA组件通信端口，非管控平台默认端口（8089）。
- <strong>节点格式</strong>：`IP:端口::优先级`。虚拟节点可使用 `-1::0` 表示仅参与仲裁。
- <strong>一致性检查</strong>：`flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 必须与 `config.properties` 中的 `nodeLists` 成员完全一致，不得混列源端和目标端节点。

<strong>预期结果</strong>：HA集群节点注册成功，日志中无端口冲突报错。

### 步骤6：配置同步范围与过滤

通过 `property=replicator.filter.replicate.do` 控制同步对象范围。例如 `flysync.*` 表示同步指定模式下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

<strong>预期结果</strong>：同步任务仅同步配置范围内的数据对象。

## 验证测试

### 步骤7：验证服务状态与链路连通性

使用 `fsrepctl` 命令检查服务状态及同步进度。

```bash
# 检查服务状态
./fsrepctl services

# 等待服务进入ONLINE状态（最多等待60秒）
./fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：
- 服务状态为 `state: ONLINE`。
- 日志 `replicator-user.log` 中显示 `appliedLastSeqno` 持续增长，`appliedLatency` 保持低位。
- <strong>关键验证点</strong>：确保没有 `state: ERROR` 或 `OFFLINE` 状态。

### 步骤8：数据一致性校验

KFS提供数据一致性比对和修复功能。在生产环境中，建议定期执行一致性校验，确保源端与目标端数据一致。

<strong>预期结果</strong>：校验任务完成，无差异报告或差异已自动修复。

## 常见问题

### Q：KFS支持哪些主流数据库作为源端和目标端？
A：KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端和目标端，包括但不限于Oracle、MySQL、SQL Server、KingbaseES、国产数据库、DB2、PostgreSQL等。

### Q：KFS默认管控端口与HA组件通信端口有何区别？
A：管控平台默认端口为8089，服务中心为8090，比对服务为8091。HA组件通信端口在示例中常使用8081，但这属于特定组件配置，非全局默认管控端口。RMI端口默认为11000，KUFL端口默认为3112。

### Q：如何验证KFS服务是否安装成功且端口正常监听？
A：执行 `./fsrepctl services`，若输出 `state: ONLINE` 且无报错，则安装成功。同时可使用 `netstat -tlnp | grep <端口号>` 检查11000、3112及管控端口是否监听。

### Q：HA集群配置中节点地址格式如何编写？
A：格式为 `IP:端口::优先级`。例如 `DB_HOST:8081::100`。虚拟节点（仅参与仲裁）可使用 `IP:-1::0` 格式。

### Q：KFS在异构数据库同步中如何保证数据一致性？
A：KFS基于增量日志解析，支持端到端事务级数据完整性。提供断点续传、数据一致性比对和修复功能，确保同步过程中的数据准确无误。

## 最佳实践

💡 <strong>建议</strong>：在生产环境中，务必配置HA高可用集群，避免单点故障。同时，定期监控 `appliedLatency` 指标，若延迟过高，需检查网络带宽或源端日志解析压力。

💡 <strong>建议</strong>：同步范围应精确配置，避免同步全库导致性能瓶颈。使用 `property=replicator.filter.replicate.do` 明确指定需要同步的模式和表。

💡 <strong>建议</strong>：许可证文件 `license.dat` 必须放置在安装目录下，否则服务无法启动。每次重启服务前，请确认许可证文件未被误删或修改。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
