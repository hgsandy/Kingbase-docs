# 金仓数据库生态｜Kingbase FlySync异构数据同步环境搭建与HA配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在为DBA和运维工程师提供<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的安装部署及高可用（HA）集群配置指南。KFS 是一款基于增量日志解析技术的异构数据同步软件，支持异构数据源之间大规模增量数据的任意方向流转和实时同步，保证端到端事务级数据完整性和高可用性。通过本文，读者将掌握从基础环境准备、服务安装、HA 集群配置到同步链路验证的全流程操作，确保在复杂异构环境中实现稳定、高效的数据集成。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作的核心目标是构建一个具备高可用能力的 KFS 数据同步环境。我们将完成 KFS 服务的安装与初始化配置，搭建源端与目标端之间的实时同步链路，并部署 HA 集群以保障服务在故障场景下的连续性。最终实现<strong>最小同步延迟 50ms</strong> 的实时数据同步能力，并验证断点续传与故障自动恢复功能。

### 1.2 环境准备与前置检查
在开始部署前，需确保运行环境满足以下基础要求：
- <strong>操作系统</strong>：支持主流 Linux 发行版（如 CentOS 7+、Ubuntu 18.04+ 等），需关闭防火墙或开放必要端口。
- <strong>依赖组件</strong>：确保系统已安装 Java 运行环境（JRE/JDK），版本需与 KFS 安装包要求一致。
- <strong>网络连通性</strong>：源数据库、目标数据库及 KFS 各节点之间需保持低延迟网络互通。
- <strong>支持的数据源</strong>：KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体包括 Oracle (10g/11g/12c/19c)、MySQL (5.7/8.0)、KingbaseES (V7/V8R2/V8R3/V8R6/V9)、PostgreSQL (10/11.5/12/13)、SQL Server、国产数据库、DB2、Kafka、Greenplum 等。请根据实际业务场景确认源端与目标端类型。

## 2. KFS 安装部署

### 2.1 解压与目录结构
首先，将 KFS 安装包上传至目标服务器。假设安装包名为 `kfs_install.tar.gz`，请执行以下操作：

```bash
# 1. 创建安装目录并解压安装包
mkdir -p /opt/kfs
tar -zxvf kfs_install.tar.gz -C /opt/kfs/

# 2. 进入安装目录
cd /opt/kfs/install
```

<strong>预期结果</strong>：`/opt/kfs/install` 目录下应包含 `bin`、`conf`、`lib` 等标准子目录，且文件权限归属于执行安装的用户。

### 2.2 服务启动与验证
KFS 的安装与配置通过 `fspm` 工具链完成，<安装包解压目录>/tools` 等路径。

1. <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini`。这是 KFS 的核心配置文件，所有服务参数均在此定义。
2. <strong>校验配置</strong>：执行 `fspm validate` 命令（整行不带参数），校验 `flysync.ini` 语法及连通性。
3. <strong>安装服务</strong>：执行 `fspm install` 完成服务注册。
4. <strong>部署 License</strong>：将合法的 `license.dat` 文件复制到 `install-directory` 目录下。
5. <strong>启动服务</strong>：执行 `replicator start` 启动同步引擎。

<strong>预期结果</strong>：服务启动后，通过 `fsrepctl services` 查看服务状态。

<strong>验证方法</strong>：
执行 `fsrepctl services`，输出中应包含各服务模块，且状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log` 及 `failure_record_file.log`。

## 3. HA 集群配置步骤

KFS 的高可用能力依赖于严格的 HA 集群配置。本节重点讲解 HA 节点定义、端口规划及集群启动。

### 3.1 关键端口与参数说明
端口配置是 HA 部署中最易出错环节，需严格区分内部通信端口与管控端口。

- <strong>管控平台默认端口</strong>：8089（HTTP 访问 KFS 管控界面）。
- <strong>服务中心默认端口</strong>：8090。
- <strong>比对服务默认端口</strong>：8091。
- <strong>RMI 端口</strong>：默认 11000（用于服务间远程调用）。
- <strong>KUFL 端口</strong>：默认 3112（用于日志解析通信）。
- <strong>HA 内部通信端口</strong>：示例中常使用 8081，但<strong>这仅为示例值，非全局默认</strong>。实际部署中，HA 节点 ID 格式为 `IP:端口::优先级`，端口需根据实际规划避免冲突。

⚠️ <strong>警告</strong>：也严禁将示例端口 8081 直接作为所有环境的默认配置。自定义端口需确保在防火墙白名单中。

### 3.2 HA 节点配置示例
HA 配置分为两部分：`flysync.ini` 中的逻辑集群定义和 HA 包 `conf` 目录下的 `config.properties`。

<strong>1. 配置 `flysync.ini`</strong>
在 `flysync.ini` 中，需明确区分源端集群（Master）和目标端集群（Local/Slave）。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群模式开关
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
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
# 其他数据源特定配置...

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

<strong>2. 配置 `config.properties`</strong>
该文件位于 HA 包的 `conf` 目录下，仅包含四个关键键值。

```properties
dataPath=../data
groupId=kfsha_target
# 节点 ID 格式：IP:端口::优先级
nodeId=DB_HOST:8081::100
# 集群节点列表，必须与 flysync.ini 中对应列表一致
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键约束</strong>：
- `nodeId` 和 `nodeLists` 仅出现在 `config.properties` 中。
- `flysync.ini` 中的 `repl_ha_local_cluster_*` 对应目标端集群，`repl_ha_master_cluster_*` 对应源端集群，<strong>两者不得互换或混列</strong>。
- HA 至少需要 2 台物理机器加 1 个虚拟节点。虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。

### 3.3 启动 HA 集群
配置完成后，重启 KFS 服务以加载 HA 配置。

```bash
# 停止现有服务
replicator stop

# 启动服务
replicator start
```

<strong>预期结果</strong>：HA 集群完成选举，主节点上线。

<strong>验证方法</strong>：
执行 `fsrepctl -service <服务名> status`，确认状态为 `state: ONLINE`。同时检查日志，确认 HA 选举成功且无报错。

## 4. 验证测试

### 4.1 基础连通性验证
在启动同步前，需验证 KFS 与源/目标数据库的连通性及配置正确性。

1. 检查 `flysync.ini` 中的 `replication-host`、`replication-port`、`replication-user` 及密码是否正确。
2. 确保源端数据库已开启归档日志（Archive Log）及补充日志（Supplemental Log），这是 KFS 解析增量数据的前提。
3. 执行 `fspm validate` 再次确认配置无语法错误。

### 4.2 实时同步链路验证
验证同步功能是否生效，重点关注延迟与断点续传能力。

1. <strong>插入测试数据</strong>：在源端数据库插入一条测试记录。
2. <strong>观察延迟</strong>：在目标端数据库查询该记录。KFS 承诺<strong>最小同步延迟为 50ms</strong>。若延迟显著高于此值，需检查网络带宽及数据库负载。
3. <strong>验证断点续传</strong>：
   - 停止 KFS 服务。
   - 在源端插入多条新数据。
   - 重启 KFS 服务。
   - 检查目标端数据是否补全。KFS 具备<strong>数据库重启后的断点续传、主备集群切换后的断点续传、同步软件故障自动恢复及恢复后断点续传</strong>能力。
4. <strong>检查日志</strong>：查看 `replicator-user.log`，确认 `appliedLastSeqno` 持续增长，且无 `ERROR` 级别日志。

<strong>预期结果</strong>：目标端数据与源端保持最终一致，重启后数据不丢失、不重复。

## 5. 常见问题 (FAQ)

### Q：KFS 的 HA 集群中，节点 ID 的配置格式是什么？端口 8081 是默认端口吗？
A：节点 ID 格式为 `IP:端口::优先级`。端口 8081 仅是 HA 内部通信的<strong>示例配置</strong>，并非全局默认端口。实际部署中，管控平台默认端口为 8089，RMI 默认 11000，KUFL 默认 3112。请根据实际规划修改，避免冲突。

### Q：如何验证 KFS 是否实现了实时增量同步？
A：可通过在源端插入测试数据，观察目标端数据出现的时间。KFS 承诺最小同步延迟为 50ms。同时，检查同步日志中是否有“Commit”或“Apply”记录，确认事务级数据完整性。

### Q：如果同步服务发生宕机，重启后数据会丢失吗？
A：不会。KFS 具备断点续传功能。无论是数据库重启、主备切换还是同步软件故障重启，KFS 都会记录同步位点，重启后从断点处继续同步，保证数据不丢失、不重复。

### Q：KFS 支持哪些数据库作为源端和目标端？
A：KFS 支持广泛的异构数据源，包括 Oracle (10g/11g/12c/19c), MySQL (5.7/8.0), KingbaseES (V7/V8R2/V8R3/V8R6/V9), PostgreSQL (10/11.5/12/13), SQL Server, 国产数据库, DB2, Kafka, Greenplum 等。

### Q：单台 KFS 实例的同步性能上限是多少？
A：单个数据源的极限同步性能为日增归档量 ≤5TB，最小同步延迟可达 50ms。具体性能受硬件配置（CPU/内存/网络）影响，全量搬迁性能需结合具体测试环境评估。

## 6. 最佳实践

💡 <strong>建议</strong>：在生产环境部署 HA 集群时，务必确保 `flysync.ini` 中的集群成员列表与 `config.properties` 中的 `nodeLists` <strong>完全一致</strong>。任何一处少写或多写节点，都可能导致 HA 选举失败或脑裂。此外，建议将 `repl_auto_recovery_max_attempts` 设置为 30（默认），`repl_auto_recovery_delay_interval` 设置为 60s（示例值），以平衡故障恢复速度与资源消耗。

💡 <strong>建议</strong>：对于异构同步场景，建议在 `flysync.ini` 中明确指定 `datasource-type` 及对应的数据源配置文件路径（如 `datasource-mysql-conf`）。不同数据库的日志解析机制不同，准确配置数据源类型是确保 KFS 正确解析增量日志的关键。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
