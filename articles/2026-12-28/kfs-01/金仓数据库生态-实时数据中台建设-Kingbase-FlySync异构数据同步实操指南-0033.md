# 金仓数据库生态｜实时数据中台建设：Kingbase FlySync异构数据同步实操指南

本文档旨在指导 DBA 和运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的部署、配置及异构同步链路验证。KFS 是基于物理日志解析技术的异构数据同步软件，独立于数据库运行，不承载业务数据存储与查询，专为实时数据中台建设、异地容灾及数据集中分发场景设计。

<strong>适用环境</strong>：Linux 操作系统；源端支持 Oracle、MySQL、SQL Server 等多种主流关系型数据库及数据源；目标端为 KingbaseES。

## 操作目标与前置检查

在开始部署前，需明确 KFS 的核心组件包括管控平台（console）、服务中心（manager）、比对服务（compare）及同步程序（replicator）。我们的目标是建立一条从异构源端到目标端的实时同步链路，确保数据的一致性、低延迟及断点续传能力。

<strong>前置检查清单</strong>：
1.  <strong>源端日志开启</strong>：确认源数据库归档日志（如 Oracle Archive Log / MySQL Binlog）已开启，并具备读取权限。
2.  <strong>网络连通性</strong>：确保管控平台服务器与同步节点之间网络互通，且各组件间端口无冲突。
3.  <strong>端口规划</strong>：默认管控平台端口为 8089，服务中心为 8090，比对服务为 8091。同步链路中 KUFL 端口默认通常为 3112。请确保防火墙已放行这些端口。

⚠️ <strong>警告</strong>：请勿随意修改默认端口，除非有明确的端口冲突解决方案。若需自定义端口，请在 `flysync.ini` 中统一配置，并确保网络策略同步更新。

## 安装部署流程

KFS 的安装基于命令行工具 `fspm`，流程标准化且无需图形界面依赖。

### 1. 解压与初始化

将安装包解压至目标目录，并在安装用户 `$HOME` 下创建配置文件 `flysync.ini`。

```bash
# 解压安装包（示例）
tar -zxvf KFS_V00XR00XC00XBYYYYMMDD.tar.gz -C /opt/kfs/

# 进入安装目录
cd /opt/kfs/install
```

### 2. 验证配置

使用 `fspm validate` 命令校验 `flysync.ini` 语法及路径合法性。此命令仅校验配置，不依赖安装包路径。

```bash
# 执行校验
fspm validate
```

<strong>预期结果</strong>：若配置正确，输出显示 `Validation passed`；若有误，请根据提示修正 `flysync.ini`。

### 3. 安装与启动

执行安装命令，将配置写入系统环境，随后复制 License 文件并启动服务。

```bash
# 安装配置
fspm install

# 复制 License（假设 license.dat 在上级目录）
cp ../license.dat /opt/kfs/install/

# 启动同步程序
replicator start
```

### 4. 验证服务状态

使用 `fsrepctl` 工具检查服务是否在线。

```bash
# 查看服务状态
fsrepctl services
```

<strong>预期结果</strong>：关键服务（如 replicator）的 `state` 应显示为 `ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志。

💡 <strong>建议</strong>：在生产环境中，建议配置 `fsrepctl wait -state ONLINE -limit 30` 脚本，确保服务完全就绪后再进行后续数据同步操作，避免启动竞争导致的数据丢失。

## 核心配置：异构同步链路

KFS 支持一对一、一对多、多对一等拓扑结构。以下以 MySQL 源端至 KingbaseES 目标端的异构同步为例，展示关键配置。

### 1. 配置 flysync.ini

在 `/opt/kfs/install/flysync.ini` 中定义源端（Master）和目标端（Slave）的角色及连接信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 配置示例（若启用高可用）
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<your_password>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 同步范围控制：仅同步 flysync 库下的所有表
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
replication-password=<your_password>
datasource-type=kingbase
```

<strong>关键点解析</strong>：
*   <strong>同步范围</strong>：通过 `property=replicator.filter.replicate.do` 精确控制同步对象。例如 `flysync.*` 表示同步 `flysync` 库下的所有表。
*   <strong>异构支持</strong>：`datasource-type` 分别指定 `mysql` 和 `kingbase`，KFS 自动处理底层协议差异。
*   <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts` 等参数用于控制同步中断后的自动重试行为，上述值为示例，实际生产需根据网络稳定性调整。

### 2. 高可用（HA）配置

若需部署高可用架构，需在目标端配置 `config.properties`。

```properties
# 位于 HA 包 conf 目录
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：HA 集群至少需要 2 台物理机器加 1 个虚拟节点。`nodeId` 中的端口 `-1` 表示该节点仅参与仲裁，不承载同步数据。确保 `nodeLists` 中的节点集合与 `flysync.ini` 中的 HA 集群列表完全一致，否则会导致脑裂或同步失败。

## 验证与测试

配置完成后，需通过以下步骤验证同步链路的可用性。

### 1. 启动同步与状态监控

在管控平台或命令行启动同步任务，并监控状态。

```bash
# 启动特定同步任务（示例）
fsrepctl start -service replicator

# 监控状态
fsrepctl status
```

<strong>预期结果</strong>：日志中应出现 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在亚秒级。

### 2. 数据一致性校验

在源端插入测试数据，观察目标端是否实时出现。随后使用比对服务进行全量校验。

```bash
# 启动比对服务
compare start

# 执行校验任务（通过管控平台界面或 API）
# 校验完成后，查看比对报告
```

<strong>预期结果</strong>：比对服务应输出 `Consistency Check Passed`，无差异记录。

### 3. 断点续传验证

模拟源端网络中断或 KFS 进程重启，验证数据是否从断点继续同步，而非全量重跑。

<strong>预期结果</strong>：重启后，同步程序应自动从上次提交的序列号（Seqno）继续，日志中显示 `Resume from sequence: XXXX`，且数据无重复或丢失。

## 常见问题 (FAQ)

### Q：同步延迟过高，如何排查？
A：首先检查源端数据库负载及网络带宽；其次检查 KFS 同步线程数配置是否合理；最后查看 `replicator-user.log` 是否有大量等待锁或解析超时日志。

### Q：异构表结构不一致导致同步失败？
A：KFS 支持 DDL 同步，但复杂结构变更需确认兼容性。若自动建表失败，需在管控平台手动映射表结构，或开启 `enable-heterogeneous-master` 并检查目标端是否已存在冲突对象。

### Q：管控平台无法访问？
A：检查防火墙是否放行 8089（管控）、8090（服务）、8091（比对）端口；确认 `console` 和 `manager` 服务状态为 `ONLINE`；检查 `fsrepsvc.log` 是否有端口占用报错。

### Q：增量同步中断后如何恢复？
A：KFS 原生支持断点续传。只需重启同步任务（`replicator start`），系统会自动从最后提交的 Checkpoint 继续，无需重新执行全量搬迁。

### Q：如何监控同步链路健康度？
A：使用管控平台可视化监控模块，重点关注 `appliedLatency`（延迟）、`queueDepth`（队列堆积）及 `state` 状态。若延迟持续升高，需排查源端归档生成速度或目标端写入性能。

## 最佳实践

1.  <strong>启用数据校验</strong>：在生产环境中，建议定期运行比对服务（compare），确保源端与目标端数据一致，特别是对于金融或交易类数据中台。
2.  <strong>性能优化</strong>：根据数据量调整同步线程数。对于高吞吐场景，可适当增加 `replicator` 的并行处理线程，但需监控目标端 KingbaseES 的 CPU 和 IO 使用率，避免资源争抢。
3.  <strong>安全加固</strong>：配置管控平台的访问权限，限制 IP 白名单；若网络环境不安全，建议启用传输加密通道（如适用），并定期轮换 `replication-password`。

💡 <strong>建议</strong>：对于实时数据中台，<strong>建议将 KFS 部署在靠近源端和目标端的低延迟网络区域</strong>，以减少网络抖动对同步延迟的影响。同时，<strong>定期备份 `flysync.ini` 和 License 文件</strong>，以便在灾难恢复时快速重建同步链路。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
