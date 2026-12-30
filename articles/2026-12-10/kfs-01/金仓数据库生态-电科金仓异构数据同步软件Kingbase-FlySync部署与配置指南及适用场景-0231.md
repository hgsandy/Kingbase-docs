# 金仓数据库生态｜电科金仓异构数据同步软件Kingbase FlySync部署与配置指南及适用场景

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导数据库管理员（DBA）和运维工程师完成电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的安装部署、配置验证及故障排查。KFS 是一款面向异构数据平台的实时、增量数据同步软件，支持多种同步拓扑，具备断点续传、数据校验及可视化监控能力，适用于同城/异地灾备、数据库平滑迁移、数据集中共享与分发、应用上云迁移及数据库负载均衡等场景。

## 1. 操作目标与环境准备

### 1.1 适用场景与核心能力
本次操作的目标是部署 KFS 实例，建立基于增量日志解析的实时同步链路。KFS 的核心能力包括：
- **异构同步**：支持多种主流数据库及数据源之间的实时、增量数据同步。
- **拓扑支持**：支持一对一、一对多、多对一及级联等多种同步拓扑结构。
- **高可用保障**：保证端到端的事务级数据完整性，支持断点续传和数据一致性比较与修复。
- **可视化监控**：提供可视化监控看板，可查看拓扑结构、同步状态、速率进度等关键指标。

### 1.2 前置检查清单
在开始部署前，请确保满足以下环境要求：
- **系统环境**：Linux 操作系统，具备 root 权限或 sudo 权限。
- **网络连通性**：源端、目标端与 KFS 管理节点之间必须互通。需开放 RMI/JMX 端口（默认 11000/11001）、KUFL 端口（默认 3112）以及管控平台端口（默认 8089/8090/8091）。
- **数据库准备**：
    - 源端（如 MySQL）：开启 binlog，创建同步专用账号。
    - 目标端（如 Kingbase）：创建同步专用账号，确保目标库结构就绪。

## 2. 安装部署实操

### 2.1 安装包获取与解压
将 KFS 安装包上传至目标服务器，并解压至指定目录。

```bash
# 解压安装包至 /opt/kfs 目录
tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
```

**预期结果**：
目录 `/opt/kfs` 下包含 `bin`、`conf`、`lib` 等标准子目录，结构完整。

### 2.2 初始化配置
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是 KFS 的核心配置源，所有服务参数均在此定义。

**预期结果**：
`~/.bash_profile` 被自动更新，包含 KFS 的环境变量路径。

## 3. 关键配置步骤（异构同步核心）

### 3.1 源端配置
在 `flysync.ini` 中配置源端服务段。需特别注意 `serverId` 的唯一性，以避免主从或集群冲突。

```ini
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
# 指定同步范围，例如只同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 设置 serverId，需确保全局唯一
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

### 3.2 目标端配置
配置目标端服务段，指定目标数据库的连接信息。

```ini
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

**验证方法**：
执行 `fspm validate` 命令校验配置语法。
```bash
cd /opt/kfs/install
./fspm validate
```
**预期结果**：
命令执行后无报错输出，提示配置校验通过。

### 3.3 高可用（HA）配置要点
若部署 HA 集群，需在 `flysync.ini` 的 `[defaults]` 段中配置集群信息，并在 HA 包的 `conf` 目录下创建 `config.properties`。

**⚠️ 警告**：
`config.properties` 中的 `nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_*` 列表完全一致，且源端和目标端集群成员不得混淆。

```properties
# config.properties 内容
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

**验证方法**：
检查 HA 节点数量是否满足半数以上在线要求。若在线节点不足半数，HA 不会进行主节点切换。

## 4. 启动与验证测试

### 4.1 启动 KFS 服务
安装 License 并启动服务。

```bash
# 1. 安装 License
cp license.dat /opt/kfs/install/

# 2. 启动服务
cd /opt/kfs/install
./replicator start

# 3. 检查服务状态
./fsrepctl services
```

**预期结果**：
服务状态显示 `state: ONLINE`。日志文件 `fsrepsvc.log` 中应无 ERROR 级别报错。

### 4.2 链路连通性验证
使用 `fsrepctl` 命令检查同步链路状态。

```bash
./fsrepctl wait -state ONLINE -limit 60
```

**验证方法**：
命令执行后应看到同步状态变为 `ONLINE`。同时，可通过 KFS 可视化监控看板查看拓扑结构、同步速率及延迟情况。

### 4.3 同步功能验证
在源端插入测试数据，观察目标端是否实时同步。

**预期结果**：
目标端数据即时出现，监控看板中 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平。

## 5. 常见问题与最佳实践

### 5.1 高频问题 FAQ

### Q：KFS 部署过程中，如何确认源端的 `serverId` 配置正确以避免冲突？
A：`serverId` 是增量解析的关键标识。配置时，请确保 `property=replicator.extractor.dbms.serverId` 的值在全局集群中唯一。若发生冲突，KFS 日志中会出现 ID 冲突错误，需修改为未使用的 ID 并重启服务。

### Q：当 `rmi-port` (11000) 或 `kufl-port` (3112) 被其他服务占用时，修改配置后如何生效？
A：修改 `flysync.ini` 中的 `rmi-port` 或 `kufl-port` 后，必须执行 `fspm install` 更新环境配置，然后重启 KFS 服务。若端口仍被占用，需先终止占用该端口的进程，或更改 KFS 配置为其他可用端口。

### Q：如何配置 KFS 以实现指定表级别同步（而非全库）？
A：通过配置 `property=replicator.filter.replicate.do` 参数实现。例如，`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有表；若需指定特定表，可写为 `flysync.table_a,flysync.table_b`。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### Q：在目标端同步过程中，如果发现数据不一致，KFS 提供哪些校验或修复机制？
A：KFS 提供数据一致性比较和修复能力。可通过可视化监控看板查看数据校验状态。若发现不一致，KFS 支持断点续传，重启服务后可从断点处继续同步，确保数据完整性。

### Q：服务重启后，KFS 是否支持自动从断点处继续同步？如何验证这一状态？
A：是的，KFS 支持断点续传。重启后，检查 `fsrepsvc.log` 日志，确认无严重错误，并通过 `fsrepctl services` 查看状态是否为 `ONLINE`。同时观察 `appliedLastSeqno` 是否从之前的断点位置继续增长。

### 5.2 最佳实践建议

💡 **建议**：在生产环境中，建议开启 `svc-parallelization-type` 并行化类型，并根据服务器 CPU 核心数调整并行度，以提升大表同步性能。同时，定期监控 `replicator-user.log`，关注同步延迟指标，确保数据实时性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
