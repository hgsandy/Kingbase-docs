# 金仓数据库生态｜Kingbase FlySync高级参数配置：HA与同步策略实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/dd036910-c221-4d23-9b7e-cf36e5eadad7.webp)

本文档面向已部署基础组件的 DBA 与运维工程师，旨在指导如何配置<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的高级参数。操作目标涵盖高可用（HA）集群的节点选举配置、异构源/目标端的连接适配，以及同步链路的容错策略调整。通过精确配置 `flysync.ini` 与 `config.properties`，确保数据同步链路的稳定性与高性能。

## 1. 环境准备与前置检查

在修改任何配置之前，必须确认网络端口与存储权限，避免启动失败或数据写入错误。

### 1.1 端口规划检查
KFS 各组件端口需严格区分，避免冲突。
- **管控平台**：默认 HTTP 端口通常为 8089（具体请以官方文档确认为准）。
- **服务中心**：默认端口通常为 8090（具体请以官方文档确认为准）。
- **HA 通信端口**：示例中常使用 8081，需确保防火墙放行。
- **Kufl 服务端口**：默认 3112，用于源端与目标端间的元数据交互。
- **RMI/JMX 端口**：默认 11000/11001，用于服务间通信。

> **验证方法**：执行 `netstat -tlnp | grep -E '8089|8090|3112|11000'`，确认端口未被其他进程占用。

### 1.2 存储路径权限确认
HA 集群需要持久化存储路径。
- 确保安装用户（如 `kfs`）对 `dataPath` 目录拥有读写权限。
- 路径需具备足够的磁盘空间，建议预留至少 20% 的剩余空间用于 WAL 日志与临时文件。

## 2. HA 集群节点配置实操

HA 配置分为两部分：`flysync.ini` 中的逻辑集群定义与 `config.properties` 中的物理节点定义。

### 2.1 配置集群存储与 ID
在 HA 包的 `conf` 目录下创建或编辑 `config.properties`。此文件仅包含四个核心键。

```properties
# config.properties 示例
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

- **dataPath**：集群数据存放路径，相对路径基于安装目录。
- **groupId**：集群唯一标识，同一集群内必须一致。
- **nodeId**：格式为 `IP:PORT::PRIORITY`。示例中 `DB_HOST:8081::100` 表示优先级为 100。
- **nodeLists**：列出集群所有成员节点。**注意**：此处必须列出集群全部节点，不得遗漏。

> **验证方法**：检查 `config.properties` 中 `nodeLists` 是否包含所有物理节点，且与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 成员集合完全一致。

### 2.2 配置节点列表与优先级
在 `flysync.ini` 中配置 HA 集群逻辑。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 目标端 HA 集群配置
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端 HA 集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

- **repl_ha_local_cluster_server_lists**：目标端集群成员列表。
- **repl_ha_master_cluster_server_lists**：源端集群成员列表。
- **关键约束**：源端和目的端的集群列表不得混列。目标端 local 列表仅放目标集群成员，master 列表仅放源集群成员。

> **验证方法**：确保 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 内容一致。

### 2.3 验证 HA 集群状态
启动服务后，检查 HA 状态。

```bash
# 查看服务状态
fsrepctl services
```

预期结果中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查日志 `fsrepsvc.log`。

## 3. 源端与目标端高级参数配置

### 3.1 源端（以 SQL Server 为例）连接配置
在 `flysync.ini` 中配置源端提取器参数。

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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

- **datasource-type**：指定源端类型（如 `mysql`, `kingbase`, `sqlserver` 等）。
- **replication-host/port**：源数据库实际连接地址。
- **file_group_size**：若为 SQL Server 源端，可配置文件组大小，默认 16GB。过大可能占用过多缓存，需根据资源调整。

### 3.2 目标端连接与搬迁模式配置
目标端配置同步接收参数。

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

- **mgType**：搬迁模式参数。默认值 `0` 代表极速模式，适用于高性能场景。
- **source.rmiPort**：若源端与目标端 RMI 端口非默认，需显式配置。

> **验证方法**：执行 `fsrepctl wait -state ONLINE -limit 60`，等待服务启动至 ONLINE 状态。

### 3.3 Kufl 端口与 RMI 端口配置
- **Kufl 端口**：源端 `master-kufl-port` 与目标端 `kufl-port` 需互通。示例中源端为 3112，目标端为 3113。
- **RMI 端口**：默认 11000，若被占用需在 `[defaults]` 中修改 `rmi-port`。

## 4. 同步过滤与恢复策略配置

### 4.1 配置同步范围过滤规则
通过 `property` 控制同步对象范围。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- **replicator.filter.replicate.do**：真正控制同步表/库的正则表达式。例如 `flysync.*` 表示同步 `flysync` 库下的所有表。

### 4.2 配置自动恢复尝试次数与间隔
当网络抖动或源端负载高时，调整恢复策略以避免无限重试。

- **repl_auto_recovery_max_attempts**：最大恢复尝试次数。默认示例值为 100，手册中建议设置为 30。
- **repl_auto_recovery_delay_interval**：恢复延迟间隔。默认示例值为 10s，建议设置为 60s。
- **repl_auto_recovery_reset_interval**：重置间隔。默认示例值为 300s。

> **注意**：上述恢复参数默认值在不同版本或文档中可能略有差异，**30/60s/300s** 为常见生产推荐值，**100/10s/300s** 为示例值，请根据实际环境调整。

### 4.3 序列化检查配置
确保数据一致性。

```ini
property=replicator.extractor.kufl-remote.checkSerialization=true
property=replicator.extractor.kufl-remote.maxAttempts=5
```

- **checkSerialization**：启用序列化检查。
- **maxAttempts**：序列化失败后的最大重试次数。

## 5. 验证测试

### 5.1 服务启动与端口监听验证
启动服务并检查端口。

```bash
replicator start
netstat -tlnp | grep -E '3112|3113|11000'
```

预期结果：端口处于 `LISTEN` 状态，且 `fsrepsvc.log` 无报错。

### 5.2 HA 主备切换模拟验证
模拟主节点宕机，观察备节点是否接管。

1. 停止主节点服务：`fsrepctl -service <主节点服务名> stop`
2. 检查备节点状态：`fsrepctl services`

预期结果：备节点状态由 `OFFLINE` 切换为 `state: ONLINE`，且 `appliedLastSeqno` 持续增长。

### 5.3 同步链路连通性验证
查看同步日志确认数据同步正常。

```bash
tail -f replicator-user.log
```

预期结果：日志中出现 `appliedLatency` 增长，且无 `ERROR` 级别日志。

## 6. 常见问题（FAQ）

### Q：KFS HA 集群中，如何正确配置节点优先级以确保主节点选举符合预期？
A：在 `nodeLists` 配置中，使用 `IP:PORT::PRIORITY` 格式，优先级数值越高越优先。需确保 `groupId` 一致。

### Q：源端 SQL Server 配置中，`file_group_size` 默认值是多少？过大会有什么影响？
A：默认值为 16GB。过大会占用过多内存/磁盘缓存，过小可能导致频繁刷盘，需根据服务器资源调整。

### Q：同步中断后，KFS 默认会尝试自动恢复多少次？间隔多久？
A：默认最大尝试次数 `repl_auto_recovery_max_attempts` 为 100 次；恢复延迟间隔 `repl_auto_recovery_delay_interval` 为 10s；重置间隔为 300s。生产环境建议调整为 30 次/60s。

### Q：目标端配置的 `-mgType` 参数中，0 代表什么模式？
A：0 代表极速模式（默认）。这是一种高性能搬迁模式，需注意源端和目标端的资源匹配。

### Q：如何区分 KFS 的管控平台端口、服务中心端口和 HA 通信端口？
A：管控平台默认 HTTP 端口通常为 8089（需官方文档确认），服务中心默认端口通常为 8090（需官方文档确认），HA 节点间通信端口示例为 8081，Kufl 服务端口默认 3112。

## 7. 最佳实践

💡 **建议**：生产环境 HA 优先级设置应结合业务重要性，**主节点优先级应高于备节点**，并确保至少 2 台机器 + 1 个虚拟节点（不参与选主，仅仲裁）以符合多数派原则。

💡 **建议**：大数据量同步时，**极速模式（mgType=0）** 可显著提升吞吐，但需确保源端 CDC 服务资源充足，避免源端负载过高导致同步延迟。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
