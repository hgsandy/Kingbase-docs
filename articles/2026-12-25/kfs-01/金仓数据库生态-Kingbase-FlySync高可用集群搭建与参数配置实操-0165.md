# 金仓数据库生态｜Kingbase FlySync高可用集群搭建与参数配置实操

本文旨在指导已采购 Kingbase FlySync（简称 KFS）的 DBA 和运维工程师，完成异构数据源高可用（HA）集群的搭建、参数配置及链路验证。KFS 是面向异构数据源的实时数据同步软件，独立于数据库运行、不承载业务数据存储与查询。本指南适用于需要实现同城/异地灾备、数据库平滑迁移及数据集中共享的场景，涵盖从环境检查、HA 集群构建到故障切换验证的全流程。

## 1. 环境准备与前置检查

在开始部署前，必须确保操作系统满足 Linux 发行版要求，并正确安装 Java 运行环境。KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端，具体兼容性建议联系厂商确认。

### 1.1 网络与端口合规性检查

KFS 依赖多个内部通信端口，部署前需确保这些端口未被占用且防火墙已放行。

- <strong>RMI/JMX 端口</strong>：默认 11000/11001，用于服务间通信。
- <strong>KUFL 端口</strong>：默认 3112/3113，用于日志解析与数据传输。
- <strong>HA 集群端口</strong>：示例中常用 8081，需确保集群内所有节点间可互通。
- <strong>管控与服务平台</strong>：默认端口分别为 8089（管控平台）、8090（服务中心）、8091（比对服务）。

⚠️ <strong>警告</strong>：请勿将管控平台端口（8089-8091）与 KFS 内部 HA 通信端口（如 8081）混淆。若端口冲突，服务将无法启动。

### 1.2 源端数据库配置

根据源端数据库类型，需开启相应的日志解析支持：

- <strong>Oracle</strong>：需开启归档日志及最小补充日志（Minimal Supplemental Logging），以支持无侵入式远程日志解析。
- <strong>MySQL/MariaDB</strong>：需开启 Binlog 日志，并配置 `server-id`。
- <strong>KingbaseES/PostgreSQL</strong>：需开启 WAL 日志，并配置 `wal_level` 为 `logical` 或 `replica`。

## 2. 安装部署流程

KFS 的安装基于命令行工具 `fspm` 进行标准化部署。请确保以非 root 用户（如 `kfsadmin`）执行以下操作。

### 2.1 解压与初始化

将安装包解压至指定目录，并在 `$HOME` 下创建基础配置文件 `flysync.ini`。

```bash
# 1. 解压安装包
tar -zxvf KingbaseFlySync_V9R6.tar.gz -C /opt/kfs/

# 2. 创建基础配置文件
cd /opt/kfs/install
cp flysync.ini.template flysync.ini
```

### 2.2 配置校验与安装

使用 `fspm` 工具校验配置文件的语法正确性，随后执行安装命令。

```bash
# 3. 校验配置（整行不带参数）
/opt/kfs/install/bin/fspm validate

# 4. 执行安装（更新环境变量脚本）
/opt/kfs/install/bin/fspm install
```

<strong>预期结果</strong>：校验通过无报错，安装完成后 `~/.bash_profile` 中应包含 KFS 的环境变量配置。

### 2.3 授权文件部署

将获取的 `license.dat` 文件复制到安装目录。

```bash
cp /path/to/license.dat /opt/kfs/install/
```

## 3. 关键参数配置

KFS 的高可用能力依赖于 `flysync.ini` 和 `config.properties` 的协同配置。请严格遵循以下模板，<strong>切勿将源端与目标端的集群列表混淆</strong>。

### 3.1 基础环境配置 (`flysync.ini`)

该文件定义了安装路径、服务端口及源/目标数据库连接信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群模式开关
repl_ha_cluster_mode=true
# 目标端 HA 集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端 HA 集群配置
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
# 同步范围过滤：仅同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例值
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

<strong>关键说明</strong>：
- `repl_ha_local_cluster_*` 仅包含<strong>目标端</strong>集群成员。
- `repl_ha_master_cluster_*` 仅包含<strong>源端</strong>集群成员。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 3.2 HA 集群拓扑配置 (`config.properties`)

该文件位于 HA 包的 `conf` 目录下，仅包含四个核心键值。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：
1. <strong>节点集合一致性</strong>：`config.properties` 中的 `nodeLists` 必须与 `flysync.ini` 中对应的 `repl_ha_local_cluster_server_lists` 成员集合<strong>完全一致</strong>，不得一处 1 台、另一处 2 台。
2. <strong>虚拟节点</strong>：若需参与仲裁但不承载同步，节点 ID 端口应写为 `-1`（如 `DB_HOST:-1::0`）。
3. <strong>半数原则</strong>：HA 至少需要 2 台机器加 1 个虚拟节点。未达到半数节点在线时，系统<strong>不会</strong>进行主节点切换。

## 4. 服务启动与验证

### 4.1 启动服务

启动 replicator 服务，并检查 HA 守护进程状态。

```bash
# 启动主同步服务
/opt/kfs/install/bin/replicator start

# 检查服务状态
/opt/kfs/install/bin/fsrepctl services
```

<strong>预期结果</strong>：
- 各服务状态显示为 `state: ONLINE`。
- 日志文件 `fsrepsvc.log`、`replicator-user.log` 中无 ERROR 级别报错。
- 避免使用 `running/active/UP` 等非标准状态描述，以日志输出的 `state: ONLINE` 为准。

### 4.2 高可用切换验证

1. <strong>模拟主节点宕机</strong>：停止源端 HA 集群中的主节点服务。
2. <strong>观察切换</strong>：等待系统自动选主（需满足半数节点在线条件）。
3. <strong>验证断点续传</strong>：在主备切换后，KFS 应支持自动恢复连接并续传数据，无需人工干预重新初始化。

<strong>验证指标</strong>：
- <strong>延迟</strong>：端到端同步延迟最低可达 <strong>50ms</strong>。
- <strong>资源占用</strong>：同步进程对源系统的 CPU 占用率应控制在 <strong>5%以内</strong>。
- <strong>状态监控</strong>：通过 `fsrepctl -service <服务名> status` 查看 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否保持在低水位。

## 5. 常见问题 (FAQ)

### Q：HA 节点无法加入集群怎么办？
A：首先检查 `config.properties` 中的 `nodeId` 格式是否为 `IP:PORT::PRIORITY`。其次，确认 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 与 `config.properties` 的 `nodeLists` 成员是否完全一致。最后，检查节点间网络连通性及防火墙是否放行了 HA 通信端口（如 8081）。

### Q：在 `flysync.ini` 中如何配置仅同步特定库下的所有表 DML 操作？
A：在 `[source_service]` 段落下添加 `property=replicator.filter.replicate.do=flysync.*`。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### Q：如果源数据库发生主备切换，KFS 是否支持自动断点续传？
A：是的。KFS 支持数据库主备集群切换后的断点续传。配置中 `repl_auto_recovery_max_attempts=30` 等参数定义了自动恢复尝试次数与间隔，确保在短暂故障后能自动重连并继续同步。

### Q：KFS 在同步大规模增量数据时，如何控制对源系统 CPU 的占用？
A：KFS 支持资源配额功能。可通过配置限制同步进程的 CPU 和内存使用率。此外，开启“小事务合并入库”和“KUFL 中间文件压缩”可有效降低源端解析压力及网络传输负载，确保源系统 CPU 占用率维持在 <strong>5%以内</strong>。

### Q：如何验证 HA 节点之间的通信是否正常且具备故障切换能力？
A：启动服务后，使用 `fsrepctl services` 检查所有节点状态是否为 `state: ONLINE`。模拟主节点宕机，观察日志中是否有选主切换记录，并验证切换后 `appliedLastSeqno` 是否继续增长，且数据不丢失。

## 6. 最佳实践

💡 <strong>建议</strong>：
1. <strong>资源配额管理</strong>：生产环境中务必启用资源配额，防止同步进程抢占源库资源，影响业务稳定性。
2. <strong>性能优化</strong>：开启小事务合并入库和传输压缩功能，可显著提升吞吐量并降低网络开销。
3. <strong>审计与监控</strong>：开启同步记录审计功能，便于故障追溯。定期检查 `failure_record_file.log`，及时发现同步异常。
4. <strong>版本一致性</strong>：确保源端与目标端的数据库版本在 KFS 支持范围内，具体兼容性建议向厂商确认。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
