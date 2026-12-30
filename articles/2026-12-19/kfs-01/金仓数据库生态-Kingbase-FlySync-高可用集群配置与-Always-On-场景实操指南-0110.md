# 金仓数据库生态｜Kingbase FlySync 高可用集群配置与 Always On 场景实操指南

本文档旨在指导运维工程师完成电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的高可用（HA）集群配置。通过修改核心配置文件，实现节点优先级选举与故障自动恢复，构建具备故障自动切换能力的同步链路，确保在源端或目标端数据库发生主备切换（如 SQL Server Always On 故障切换）时，同步链路能够自动适应并保证数据解析不丢数。

<strong>适用环境</strong>：
- 操作系统：Linux（CentOS 7+ / Ubuntu 18.04+）或 Windows Server 2016+。
- 网络要求：集群节点间需保持低延迟通信，防火墙需开放 HA 内部通信端口及同步端口。
- 前置条件：KFS 软件包已解压，各节点时间同步正常，源端与目标端数据库连通性已验证。

## 1. 操作目标

构建具备故障自动切换能力的 KFS 高可用集群，确保在源端或目标端数据库发生主备切换（如 SQL Server Always On 故障切换）时，同步链路能够自动适应并保证数据解析不丢数。

<strong>关键能力</strong>：
- <strong>HA 集群配置</strong>：通过 `config.properties` 开启 HA 模式，支持节点优先级选举。
- <strong>故障自动恢复</strong>：支持配置自动恢复尝试次数与延迟间隔，优化故障切换体验。
- <strong>双向同步</strong>：支持在两个数据库系统分别搭建 KFS，互相作为目标服务器，实现双活容灾。

## 2. 环境准备

在开始配置前，请确保满足以下环境与网络要求。

### 2.1 系统与环境要求
- <strong>Java 环境</strong>：确保各节点已安装兼容版本的 JDK（建议 JDK 8 或更高），并配置 `JAVA_HOME` 环境变量。
- <strong>磁盘空间</strong>：确保 KFS 安装目录及数据目录（`dataPath`）所在磁盘有足够的剩余空间，建议预留至少 20% 的余量以应对日志增长。

### 2.2 网络与端口规划

KFS HA 集群内部通信与管理端口需严格区分，避免冲突。

<strong>端口规划表</strong>：

| 端口类型 | 默认/示例端口 | 说明 |
| :--- | :--- | :--- |
| RMI/JMX | 11000/11001 | 服务间远程调用端口 |
| KUFL | 3112/3113 | 源/目标端数据捕获端口 |
| 管控平台 | 8089 | Web 管理界面访问端口 |
| 服务中心 | 8090 | 内部服务通信端口 |
| 比对服务 | 8091 | 数据校验服务端口 |
| HA 内部通信 | 8081 (示例) | <strong>注意</strong>：此为示例配置端口，非全局默认，需按实际配置理解 |

<strong>⚠️ 警告</strong>：
- 请勿将 HA 内部通信端口（如示例中的 8081）与管控平台默认端口 8089 混淆。
- 确保防火墙开放上述所有规划端口，特别是节点间通信端口，否则 HA 选举将失败。

### 2.3 前置检查清单
1.  <strong>连通性测试</strong>：使用 `ping` 或 `telnet` 测试各节点间 IP 及端口的连通性。
2.  <strong>软件完整性</strong>：校验 KFS 安装包 MD5 值，确保解压后文件无损坏。
3.  <strong>用户权限</strong>：确保运行 KFS 的服务用户拥有安装目录及数据目录的读写权限。

## 3. 安装部署

### 3.1 节点初始化

在各节点执行以下操作，解压 KFS 安装包并创建统一数据目录。

```bash
# 示例：解压安装包
tar -zxvf KingbaseFlySync.tar.gz -C /opt/kfs/

# 创建数据目录
mkdir -p /opt/kfs/data
```

### 3.2 基础服务启动

在配置 HA 前，先确保各节点基础服务能独立启动。

```bash
# 进入安装目录
cd /opt/kfs/install

# 启动基础服务（需先配置好 flysync.ini 中的基础连接信息）
./replicator start
```

### 3.3 验证方法

执行以下命令检查各节点服务进程状态，确保基础服务正常运行。

```bash
# 检查进程
ps -ef | grep replicator

# 或使用 fsrepctl 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：
- 进程列表中应包含 `replicator` 相关进程。
- `fsrepctl services` 输出中，各服务状态应显示为 `state: ONLINE` 或 `state: STOPPED`（若未启动），但无 `ERROR` 状态。

## 4. 配置步骤

### 4.1 开启 HA 模式

修改 `config.properties` 文件，设置 `repl_ha_cluster_mode = true` 开启 HA 模式。该文件位于 HA 包 conf 目录下。

```properties
# config.properties 示例
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键参数说明</strong>：
- <strong>`groupId`</strong>：集群组 ID，同一集群内所有节点必须一致。
- <strong>`nodeId`</strong>：格式为 `IP:PORT::PRIORITY`。定义当前节点地址及优先级，<strong>优先级数值越高，越优先被选为主节点</strong>。
- <strong>`nodeLists`</strong>：定义集群所有机器列表，格式同 `nodeId`，用逗号分隔。

<strong>💡 建议</strong>：
- 确保 `nodeLists` 中包含集群所有节点，且与 `nodeId` 中的节点集合完全一致，不得遗漏。
- 若需配置虚拟节点参与仲裁但不承载同步，可将端口设为 `-1`，如 `DB_HOST:-1::0`。

### 4.2 定义节点信息与集群列表

在 `flysync.ini` 中配置 HA 相关参数，区分源端集群与目标端集群。

```ini
# flysync.ini 示例片段
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true

# 目标端集群配置（Local Cluster）
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
repl_ha_local_cluster_node_id=DB_HOST:8081::100

# 源端集群配置（Master Cluster）
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>⚠️ 警告</strong>：
- <strong>不得混列</strong>：`repl_ha_local_cluster_server_lists`（目标端集群成员）与 `repl_ha_master_cluster_server_lists`（源端集群成员）必须分开配置，不得将源端和目标端机器混入同一个 `local` 列表。
- <strong>成员一致性</strong>：HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点。若未达到半数节点在线，HA 不会进行选主切换。

### 4.3 故障恢复策略配置

配置自动恢复参数，以避免故障切换时的频繁震荡。

```ini
# flysync.ini 示例片段
[mysql_master]
# 自动恢复最大尝试次数（默认 30）
repl_auto_recovery_max_attempts=30
# 恢复延迟间隔（默认 60s）
repl_auto_recovery_delay_interval=60s
# 重置间隔（默认 300s）
repl_auto_recovery_reset_interval=300s
```

<strong>参数说明</strong>：
- <strong>`repl_auto_recovery_max_attempts`</strong>：故障恢复的最大尝试次数。
- <strong>`repl_auto_recovery_delay_interval`</strong>：每次恢复尝试前的延迟间隔。
- <strong>`repl_auto_recovery_reset_interval`</strong>：恢复计数器重置的时间间隔。

<strong>💡 建议</strong>：
- 默认值（30/60s/300s）适用于大多数场景。若网络抖动频繁，可适当增加 `repl_auto_recovery_delay_interval` 以避免频繁切换。
- 这些参数为<strong>示例默认值</strong>，具体数值需根据实际网络稳定性调整。

### 4.4 双向同步配置（可选）

如需实现双活容灾，需在两端分别配置互为目标的同步任务。

1.  <strong>节点 A</strong>：配置源为数据库 A，目标为数据库 B。
2.  <strong>节点 B</strong>：配置源为数据库 B，目标为数据库 A。

<strong>验证方法</strong>：
- 检查两端 `property=replicator.filter.replicate.do` 配置，确保同步对象范围正确。
- 确认两端 `datasource-type` 与 `replication-host/port` 配置无误。

## 5. 验证测试

### 5.1 集群状态检查

启动 HA 服务并检查状态。

```bash
# 启动服务
./replicator start

# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：
- 服务状态应显示为 `state: ONLINE`。
- 通过管控平台或日志查看主节点选举结果，确认优先级最高的节点为主节点。

### 5.2 故障模拟测试

停止主节点服务，观察备用节点是否自动接管。

```bash
# 在主节点上停止服务
./replicator stop
```

<strong>验证方法</strong>：
- 检查备用节点日志，应看到 `state: ONLINE` 切换记录。
- 执行 `fsrepctl wait -state ONLINE -limit 60`，等待备用节点上线。

<strong>⚠️ 警告</strong>：
- 生产环境执行此操作前，请确保有回滚方案。
- 故障切换期间，同步链路可能出现短暂中断，需关注数据一致性。

### 5.3 数据一致性验证

检查故障切换前后数据同步延迟及完整性。

```bash
# 查看同步状态
fsrepctl status
```

<strong>预期结果</strong>：
- `appliedLastSeqno` 应持续增长。
- `appliedLatency` 应保持在较低水平。
- 确认无 `ERROR` 状态，数据解析不丢数。

### 5.4 恢复验证

重启原主节点，确认其是否重新加入集群及角色切换逻辑。

<strong>预期结果</strong>：
- 原主节点重启后，应以从节点身份加入集群。
- 若原主节点优先级更高，可能在下次故障切换时重新成为主节点。

## 6. 常见问题

### Q：KFS HA 集群的最小节点数量要求是多少？
A：KFS HA 集群至少需要 <strong>2 台机器</strong>加 <strong>1 个可 ping 通的虚拟节点</strong>（用于仲裁）。若未达到半数节点在线，HA 不会进行选主切换。

### Q：KFS HA 节点间通信的默认端口号是多少？
A：KFS HA 内部通信端口无全局强制默认值，需按实际配置理解。示例配置中常使用 <strong>8081</strong>，但需与管控平台默认端口 <strong>8089</strong>、服务中心默认端口 <strong>8090</strong> 区分。具体端口以 `config.properties` 中 `nodeId` 和 `nodeLists` 配置为准。

### Q：在 SQL Server Always On 故障切换场景下，KFS 如何保证解析不丢数？
A：KFS 支持 SQL Server Always On 故障切换场景下的解析不丢数。通过配置 `enable-heterogeneous-master=true` 及相应的过滤规则，KFS 能够适应源端主备切换，自动调整同步链路，确保数据完整性。

### Q：如何配置 `repl_auto_recovery_max_attempts` 来避免故障切换时的频繁震荡？
A：建议根据网络稳定性调整恢复参数。默认值为 `repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。若网络抖动频繁，可适当增加 `repl_auto_recovery_delay_interval`，给系统更多时间稳定后再进行恢复尝试。

### Q：KFS HA 模式对同步性能（如增量同步速率）有何具体影响或限制？
A：KFS HA 模式主要影响高可用性，对同步性能的影响取决于硬件资源与网络状况。在 1C2G 环境下，增量同步能力约为 <strong>一天 文档给出的吞吐口径</strong>（此为增量同步能力描述，非全量搬迁指标）。全量搬迁对外口径为 <strong>文档给出的全量搬迁口径</strong>。HA 模式本身不直接降低同步速率，但需确保集群节点间通信低延迟。

## 7. 最佳实践

### 7.1 优先级规划建议
- 确保主节点优先级最高，备用节点次之。
- 虚拟节点优先级设为最低，仅参与仲裁，不承载同步。

### 7.2 监控与告警
- 配置关键指标监控，如 `appliedLatency`、`state` 变化。
- 设置告警规则，当节点状态变为 `OFFLINE` 或 `ERROR` 时立即通知运维人员。

### 7.3 定期演练
- 定期执行故障切换演练，验证 HA 机制有效性。
- 记录演练过程中的切换时间与数据一致性情况，优化配置参数。

<strong>💡 建议</strong>：
- 每次配置变更后，务必进行验证测试，确保集群状态正常。
- 保留配置文件备份，以便在配置错误时快速恢复。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
