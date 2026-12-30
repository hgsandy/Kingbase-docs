# 金仓数据库生态｜配置KFS高可用集群：SQL Server Always On源端同步实操指南

本文旨在指导运维工程师在 SQL Server Always On 高可用集群环境中部署和配置电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)，实现从 Always On 源端到目标端的实时数据同步。核心痛点在于：当 Always On 发生主备切换（Failover）时，如何快速、无误地调整 KFS 配置，确保同步链路不中断、数据不丢失。

### 1. 操作目标

#### 1.1 适用场景
本指南适用于使用 SQL Server Always On 作为数据源的异构数据同步场景。KFS 明确支持 SQL Server Always On 集群作为源端进行数据同步。当集群发生主备故障切换时，KFS 可通过在新主节点上进行相关配置，保证从新正常解析且不丢数。

#### 1.2 预期成果
完成本指南后，您将具备以下能力：
- <strong>可行性验证</strong>：确认 KFS 原生支持 SQL Server Always On 作为源端，切换后无需重构整体架构。
- <strong>高可用部署</strong>：完成 KFS 自身的高可用（HA）集群构建，通过配置优先级自动选择主机，提升同步服务可用性。
- <strong>故障恢复</strong>：掌握 Always On 主备切换后的 KFS 配置更新步骤，确保同步链路快速恢复。

### 2. 环境准备

#### 2.1 系统与环境要求
KFS 支持多种同步拓扑结构及丰富的异构数据源。虽然 KFS 代理通常运行在 Linux 环境下，但需确保源端 SQL Server Always On 集群网络互通，且目标端数据库（如多种主流关系型数据库）已就绪。

#### 2.2 前置检查清单
- [ ] 确认 SQL Server Always On 集群状态正常，虚拟 IP（VIP）或监听端口可访问。
- [ ] 准备至少两台服务器用于 KFS HA 集群部署，确保节点间网络低延迟互通。
- [ ] 确认 KFS 安装包及 License 文件已就绪。
- [ ] 检查防火墙端口，确保 KFS 管控平台（默认 8089）、服务中心（默认 8090）、比对服务（默认 8091）及 RMI 端口（默认 11000）等端口开放。

### 3. 安装部署：KFS 高可用集群构建

#### 3.1 部署架构说明
KFS 支持高可用（HA）集群部署。HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点。虚拟节点仅参与仲裁，不承载同步任务。配置格式为 `IP:PORT::PRIORITY`，KFS-HA 会自动选择优先级编号（数字越大）高的节点作为主机。

#### 3.2 配置 KFS HA 节点优先级
在安装用户 $HOME 目录下编写 `flysync.ini` 配置文件。以下是 HA 集群配置的关键示例，请根据实际 IP 和端口修改：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端 HA 集群配置示例
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端 HA 集群配置示例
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

⚠️ <strong>警告</strong>：
- `repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 必须列出同一集群的全部节点，成员集合完全一致。
- 目标端 local 列表放目标集群成员，master 列表放源集群成员，两者不得混列。
- 示例端口 8081 仅为配置示例，实际部署中管控平台默认端口为 8089，服务中心为 8090，比对服务为 8091。请根据实际环境调整，避免端口冲突。

#### 3.3 启动与验证
执行以下命令完成安装并启动服务：

```bash
# 1. 校验配置文件
fspm validate

# 2. 安装 KFS
fspm install

# 3. 复制 License
cp license.dat /opt/kfs/install/

# 4. 启动 KFS 服务
replicator start
```

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

### 4. 配置步骤：SQL Server Always On 源端同步

#### 4.1 创建同步任务
在 KFS 管控平台或命令行中创建同步任务。源端指向 SQL Server Always On 的虚拟 IP（VIP）或监听端口。KFS 会尝试连接该地址。

#### 4.2 配置源端连接参数
在 `flysync.ini` 的 `[source]` 段（或对应源端配置段）中，设置 `replication-host` 为 Always On 的 VIP。确保 `replication-user` 具有读取 CDC 日志的权限。

#### 4.3 关键参数适配性说明
- <strong>源端类型</strong>：若源端为 SQL Server，`datasource-type` 应设为 `sqlserver`（具体值需参考技术资料对 SQL Server 的支持定义）。
- <strong>恢复参数</strong>：默认恢复参数为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。这些参数确保在网络波动或短暂切换时，KFS 能自动重试连接。

### 5. 验证测试：故障切换与数据一致性

#### 5.1 正常状态验证
启动同步任务后，监控 `appliedLastSeqno` 是否持续增长，`appliedLatency` 保持在较低水平。这表示同步链路正常。

#### 5.2 Always On 主备切换模拟与 KFS 响应
在 SQL Server Always On 集群中执行主备切换（Failover）。此时，VIP 会漂移到新的主节点。KFS 连接通常会因网络重路由而短暂断开，随后通过 HA 机制或自动重连尝试恢复。

#### 5.3 切换后的重新配置操作
当 Always On 发生主备切换时，KFS 本身不负责集群内部切换。用户需在<strong>新主节点</strong>上进行相关配置（如更新 KFS 配置中的源端 IP 或重新指向新 VIP），以保证正常解析且不丢数。
- 若使用 VIP，且 VIP 漂移后网络连通性正常，KFS 可能自动重连。
- 若需手动干预，请在 KFS 管理界面更新源端连接信息，指向新主节点的 IP 或新的 VIP 地址。

#### 5.4 数据完整性校验
切换完成后，检查 KFS 同步位点是否连续。对比源端与新主节点的数据量，确保无数据丢失。KFS 具备 CDC 能力，能捕获源端日志，只要连接恢复，即可从断点继续同步。

### 6. 常见问题

### Q：KFS 是否支持直接同步 SQL Server Always On 的虚拟 IP (VIP)？
A：是的。KFS 支持 SQL Server 作为异构数据源。建议在配置源端连接时，指向 Always On 的监听端口或虚拟 IP，KFS 会尝试连接。当主备切换时，VIP 会漂移到新主节点，KFS 连接通常能自动重连（需确保网络连通性），或者需手动更新 KFS 配置指向新主节点 IP。

### Q：当 Always On 发生主备切换时，KFS 会自动切换源端吗？
A：KFS 本身不负责 SQL Server Always On 集群内部的主备切换（这是 SQL Server 集群管理器的职责）。KFS 具备在切换后快速恢复同步的能力。根据官方文档，当故障切换发生后，用户需在新主节点上进行相关配置（如更新连接信息），以保证正常解析且不丢数。

### Q：KFS 自身的高可用集群如何配置？如何决定哪个节点是主节点？
A：KFS 支持 HA 集群部署。在配置 KFS 节点时，需指定优先级。配置格式为 `IP:PORT::PRIORITY`。KFS-HA 机制会自动选择优先级编号（数字越大）越高的节点作为主机。例如，若节点 A 优先级为 10，节点 B 为 5，则 A 为主节点。

### Q：在配置 KFS HA 时，端口号应该使用多少？文档中出现的 8081 是默认值吗？
A：注意，检索资料中示例使用的端口 8081 <strong>并非</strong> KFS 的官方默认全局端口。根据纠错依据，KFS 管控平台默认端口通常为 8089，服务中心为 8090，比对服务为 8091。在配置 HA 集群时，请根据实际部署的组件角色选择正确的默认端口或自定义端口，并确保防火墙开放相应端口。

### Q：切换过程中，KFS 如何保证数据不丢失？
A：KFS 具备 CDC（变更数据捕获）能力，能够捕获源端的日志或变更数据。在 Always On 切换场景中，只要 KFS 能在新主节点上重新建立连接并解析数据，即可恢复同步。建议在进行主备切换演练前，监控 KFS 的同步位点，切换后检查位点连续性，以确保无数据丢失。

### 7. 最佳实践

#### 7.1 监控与告警配置建议
配置 KFS 的 `fsrepsvc.log` 和 `failure_record_file.log` 监控告警。重点关注 `state: ONLINE` 状态变化及 `appliedLatency` 突增。一旦检测到同步中断，立即触发告警以便人工介入。

#### 7.2 切换演练频率建议
建议定期（如每季度）进行 SQL Server Always On 主备切换演练。验证 KFS 在切换后的自动重连能力及手动配置更新的便捷性。通过演练确认优先级配置的有效性，确保在真实故障发生时，KFS 能快速恢复同步，保障业务连续性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
