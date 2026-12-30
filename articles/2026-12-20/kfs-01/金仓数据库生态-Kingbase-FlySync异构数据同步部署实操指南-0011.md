# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/9aaebb9e-9a22-493a-b33e-c9c8bf50c0b1.webp)

电科金仓异构数据同步软件Kingbase FlySync（简称KFS）是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询。本文面向已采购KFS的DBA和运维工程师，提供从环境准备到链路验证的标准实操指南。通过本文，你将掌握KFS核心组件的安装流程、关键配置参数解析及同步状态验证方法，确保异构数据源间的实时同步任务稳定运行。

## 操作目标与适用环境

本指南旨在帮助运维人员快速搭建KFS同步链路，实现<strong>[异构数据源间的实时、增量数据同步](https://www.kingbase.com.cn/solution/details_556_751.html)</strong>。KFS基于物理日志解析技术，支持丰富的异构数据源，包括多种主流关系型数据库、开源数据库、云数据库及消息队列。

适用环境为Linux或Windows操作系统。操作前请确保已获取KFS安装包及有效的License文件。本文不涉及数据库内核优化，仅聚焦于同步工具本身的部署与配置。

## 环境准备

在开始安装前，必须完成环境与依赖检查，以避免后续服务启动失败。

### 系统要求与依赖项

KFS支持Linux和Windows平台。请确保运行KFS的用户具有对安装目录的读写权限。

### 前置检查清单

1. <strong>端口检查</strong>：确保以下默认端口未被占用。若端口冲突，需在配置中修改。
    - RMI端口：默认 <strong>11000</strong>（用于服务间通信）
    - KUFL端口：默认 <strong>3112</strong>（用于日志解析与传输）
    - 管控平台端口：默认 <strong>8089</strong>
    - 服务中心端口：默认 <strong>8090</strong>
    - 比对服务端口：默认 <strong>8091</strong>
    - ⚠️ 注意：8088端口无官方默认依据。
2. <strong>网络连通性</strong>：确保源数据库、目标数据库及KFS服务器之间的网络互通，特别是数据库端口（如3306, 54321等）和KFS内部端口。
3. <strong>数据库用户权限</strong>：源端需创建具有日志读取权限的同步用户（如`sync_user`），目标端需具备相应的写入权限。

## 安装部署

KFS的安装采用解压后通过命令行工具初始化的方式。主要组件包括服务中心（Manager）、管控平台（Console）、比对服务（Compare）和同步程序（Replicator）。

### 安装步骤

以下步骤基于Linux环境，Windows环境逻辑类似，注意路径分隔符即可。

<strong>步骤 1：解压安装包</strong>

将安装包解压至指定目录，例如 `/opt/kfs/install`。

```bash
tar -zxvf KingbaseFlySync_Linux.tar.gz -C /opt/kfs/install
cd /opt/kfs/install
```

<strong>步骤 2：编写配置文件</strong>

在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件定义了服务角色、数据库连接及HA集群信息。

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

> 💡 <strong>建议</strong>：`repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 需分别对应目标端集群和源端集群，<strong>严禁混列</strong>。HA集群至少需要2台机器加1个虚拟节点，虚拟节点端口写 `-1` 仅参与仲裁。

<strong>步骤 3：校验配置</strong>

执行 `fspm validate` 命令校验 `flysync.ini` 语法及连通性。

```bash
./fspm validate
```

<strong>步骤 4：安装服务</strong>

执行安装命令，将服务注册到系统中。

```bash
./fspm install
```

<strong>步骤 5：部署License</strong>

将 `license.dat` 文件复制到安装目录。

```bash
cp /path/to/license.dat /opt/kfs/install/
```

<strong>步骤 6：启动同步程序</strong>

启动Replicator服务。

```bash
./replicator start
```

<strong>预期结果</strong>：服务启动后，通过 `fsrepctl services` 查看状态。

```bash
./fsrepctl services
```

<strong>验证方法</strong>：输出中应显示 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

## 配置步骤

配置的核心在于 `flysync.ini` 中的源/目标端连接参数及同步过滤规则。

### 关键配置解析

1. <strong>RMI与KUFL端口</strong>：`rmi-port` 用于服务管控通信，`kufl-port` 用于日志解析。确保防火墙放行这些端口。
2. <strong>数据库连接</strong>：`replication-host`, `replication-port`, `replication-user`, `replication-password` 定义了数据源连接。
3. <strong>同步范围控制</strong>：通过 `property=replicator.filter.replicate.do` 指定同步的对象范围（如特定Schema或表）。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 高可用（HA）配置要点

若部署HA模式，需在 `config.properties`（位于HA包conf目录）中配置集群信息：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

- `nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_*` 列表完全一致。
- 未达到半数节点在线时，HA不会进行选主切换。

## 验证测试

安装完成后，需通过服务状态和数据校验确认同步链路正常。

### 服务状态检查

使用 `fsrepctl` 命令检查各服务状态。

```bash
./fsrepctl -service replicator status
```

<strong>预期结果</strong>：显示 `state: ONLINE`。同时检查 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围。

### 数据一致性校验

KFS提供比对服务（Compare），用于验证源端和目标端数据一致性。

1. 在管控平台（Console，默认端口8089）中创建比对任务。
2. 执行比对任务，查看差异报告。

<strong>验证方法</strong>：比对结果应显示<strong>数据差异为0</strong>，或差异在允许范围内。若存在差异，可使用KFS提供的修复功能进行修复。

### 同步链路连通性测试

在源端执行少量DML操作（如INSERT/UPDATE），观察目标端是否实时同步。

<strong>预期结果</strong>：目标端数据在秒级内更新，且事务完整性得到保证。

## 常见问题

### Q: KFS支持哪些操作系统和数据库版本？
A: KFS支持Linux和Windows操作系统。源端支持多种主流关系型数据库、开源数据库及云数据库；目标端支持同类异构数据库。具体版本需参考最新支持矩阵。

### Q: 安装KFS需要哪些核心组件？
A: 主要组件包括服务中心（Manager，负责调度）、管控平台（Console，负责可视化）、比对服务（Compare，负责数据校验）和同步程序（Replicator，负责实际数据搬运）。

### Q: 配置同步任务时，关键参数有哪些？
A: 关键参数包括源端和目标端的IP、端口、用户名、密码、数据库类型；本地服务的RMI端口（默认11000）和KUFL端口（默认3112）；以及同步过滤规则（如`replicator.filter.replicate.do`）。

### Q: 如何验证KFS同步是否正常？
A: 1. 检查Manager和Replicator服务状态是否为 `state: ONLINE`；2. 在Console控制台查看同步链路状态；3. 通过比对服务（Compare）执行数据一致性校验，确认源端和目标端数据差异为0。

### Q: KFS支持哪些同步拓扑结构？
A: 支持1对1、1对N、N对1、双向、级联以及任意组合的拓扑结构，支持断点续传和高容错。

## 最佳实践

### 性能调优建议

- <strong>批量提交</strong>：根据网络带宽和目标库性能，调整Replicator的批量提交大小，避免频繁小事务提交造成的性能瓶颈。
- <strong>资源隔离</strong>：确保KFS运行环境有足够的CPU和内存，特别是HA模式下，多节点协同会增加资源消耗。

### 高可用与容错配置建议

- <strong>断点续传</strong>：KFS支持断点续传，确保在网络抖动或服务重启后，同步任务能从断点继续，<strong>保证端到端的事务级完整性和一致性</strong>。
- <strong>恢复参数</strong>：默认恢复参数为 `repl_auto_recovery_max_attempts=30`, `repl_auto_recovery_delay_interval=60s`, `repl_auto_recovery_reset_interval=300s`。可根据实际网络稳定性调整这些示例值，以优化恢复速度。
- <strong>日志监控</strong>：定期监控 `fsrepsvc.log` 和 `replicator-user.log`，及时发现连接失败或解析错误。

> 💡 <strong>建议</strong>：在生产环境中，建议启用HA模式，并确保至少3个节点（含仲裁节点）在线，以实现高可用切换。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
