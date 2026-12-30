# 金仓数据库生态｜Kingbase FlySync高可用部署：配置与故障切换实操

本文旨在指导 DBA 和运维工程师在生产环境中完成 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的高可用（HA）集群部署。KFS 作为独立于数据库的数据集成平台，其高可用能力依赖于 KFS-HA 组件。通过配置节点优先级（PRIORITY），系统能自动选举最高优先级的在线节点为主节点，实现故障自动切换，确保异构数据同步服务的连续性。

<strong>适用环境</strong>：源端与目标端均需具备高可用能力的生产环境。

## 环境准备与网络规划

在开始部署前，需确认系统兼容性并规划网络端口。KFS 高可用部署要求源端和目标端均部署 HA 集群，且节点间需保持低延迟通信。

<strong>端口规划注意事项</strong>：
KFS 默认管控平台端口为 <strong>8089</strong>，服务中心默认端口为 <strong>8090</strong>，比对服务默认端口为 <strong>8091</strong>。在配置 HA 节点通信时，请勿将 HA 内部通信端口与上述默认服务端口混淆。文档示例中常出现端口 `8081`，<strong>这仅为演示用的示例值，并非官方定义的默认端口</strong>。实际部署中，请根据企业网络规划自定义端口，并确保不与默认管控端口冲突。

<strong>前置检查清单</strong>：
1. 确认已采购 KFS 软件及 HA 组件包。
2. 确认金仓数据库及其他异构数据库连接正常。
3. 确保所有节点时间同步（NTP/Chrony），避免因时间偏差导致选举失败。

## 安装部署流程

请严格按照以下顺序执行安装操作，确保各节点环境一致。

### 步骤 1：解压 HA 安装包
在安装用户 $HOME 目录下解压 HA 专用安装包。

```bash
# 解压 HA 安装包
tar -zxvf KingbaseFlySync-V002R002Bxxxx-ha.tar.gz
```

<strong>预期结果</strong>：生成包含 HA 组件的目录结构，包含 `bin`、`conf` 等子目录。

### 步骤 2：分发程序至各节点
将解压后的程序包同步至源端和目标端的所有 HA 节点。确保各节点的文件权限一致。

<strong>验证方法</strong>：在各节点执行 `ls -l` 检查关键文件权限，确保安装用户拥有执行权限。

### 步骤 3：初始化 HA 环境
在每台节点上，以安装用户身份运行初始化命令，生成基础日志目录和配置模板。

```bash
# 初始化环境（具体命令参考 fspm 帮助文档）
./fspm init
```

<strong>预期结果</strong>：生成 `data` 目录及基础配置文件。

## 核心配置步骤

配置是 HA 部署的关键。需分别在源端和目标端的 `flysync.ini` 及 HA 包的 `conf/config.properties` 中进行配置。

### 步骤 1：配置节点标识与优先级
在 `flysync.ini` 中配置 `repl_ha_local_cluster_node_id`。格式为 `IP:PORT::PRIORITY`。

<strong>⚠️ 警告</strong>：示例中的端口 `8081` 仅为文档示例，请根据实际网络规划配置端口。

```ini
[defaults]
# 示例：IP:端口::优先级
repl_ha_local_cluster_node_id=DB_HOST:8081::100
```

<strong>预期结果</strong>：节点标识配置完成，优先级数值越大，越优先被选为主节点。

### 步骤 2：配置集群服务器列表
需区分源端集群和目标端集群，配置相应的服务器列表。

*   <strong>目标端配置</strong>：配置 `repl_ha_local_cluster_server_lists`，填入目标集群所有成员的 `IP:PORT::PRIORITY`。
*   <strong>源端配置</strong>：配置 `repl_ha_master_cluster_server_lists`，填入源集群所有成员的 `IP:PORT::PRIORITY`。

```ini
[defaults]
# 目标端集群成员列表
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
# 源端集群成员列表
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>验证方法</strong>：执行 `fspm validate`（整行不带参数），校验 `flysync.ini` 配置合法性。

### 步骤 3：配置自动恢复参数
配置 HA 模式下的自动恢复行为，控制重试次数和间隔。

```ini
[mysql_master]
# 最大尝试次数（示例值，默认通常为30）
repl_auto_recovery_max_attempts=30
# 延迟间隔（示例值，默认通常为60s）
repl_auto_recovery_delay_interval=60s
# 重置间隔（示例值，默认通常为300s）
repl_auto_recovery_reset_interval=300s
```

<strong>💡 建议</strong>：参数中的 `100`、`10s` 等常为文档示例值，实际生产环境请根据业务容忍度调整，<strong>默认值建议以 `30`、`60s`、`300s` 为准</strong>，避免过于激进的重试导致日志膨胀或资源浪费。

### 步骤 4：配置 HA 集群属性文件
在 HA 包的 `conf` 目录下，编辑 `config.properties`。此文件仅包含四个关键键：`dataPath`、`groupId`、`nodeId`、`nodeLists`。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>验证方法</strong>：确保 `nodeLists` 与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 成员集合完全一致，不得混列源端和目标端机器。

## 启动与验证测试

### 步骤 1：启动 HA 服务
按顺序启动各节点服务。

```bash
# 启动 replicator
replicator start
```

<strong>预期结果</strong>：服务进程运行，日志显示加入集群。

### 步骤 2：验证集群状态
使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看服务状态
fsrepctl services
```

<strong>验证方法</strong>：执行后应看到主节点状态为 `state: ONLINE`。同时检查 `fsrepsvc.log`，确认主节点选举结果符合预期（优先级最高的节点为主）。

### 步骤 3：故障切换测试
手动停止当前主节点服务，观察次高优先级节点是否自动接管。

<strong>⚠️ 警告</strong>：此操作将导致主节点服务中断，请在测试环境或业务低峰期执行。

<strong>预期结果</strong>：
1. 原主节点状态变为 `OFFLINE` 或 `ERROR`。
2. 次高优先级节点自动提升为主节点，状态变为 `state: ONLINE`。
3. 同步链路快速重连，`appliedLastSeqno` 持续增长，`appliedLatency` 短暂升高后恢复正常。

## 常见问题

### Q：主节点未切换？
<strong>A</strong>：检查 `nodeId` 中的优先级数值是否配置正确，以及节点间网络连通性。确保优先级最高的节点确实在线。

### Q：端口冲突报错？
<strong>A</strong>：确认 HA 通信端口未与 KFS 默认管控端口（8089）或服务端口（8090/8091）冲突。示例中的 8081 仅为演示，请修改为实际规划端口。

### Q：自动恢复失败？
<strong>A</strong>：检查 `repl_auto_recovery_*` 参数设置是否合理，以及数据库连接配置（`replication-user`、`replication-password`）是否正确。

### Q：节点列表配置错误？
<strong>A</strong>：确认 `repl_ha_..._server_lists` 中是否包含了所有节点，格式是否为 `IP:PORT::PRIORITY`。确保源端和目标端列表未混淆。

### Q：版本兼容性？
<strong>A</strong>：确认当前部署的 HA 组件版本与 KFS 主程序版本匹配。具体版本兼容性建议向厂商确认。

## 最佳实践

<strong>💡 建议</strong>：
1. <strong>优先级规划</strong>：建议设置奇数个节点（如 3 个），并合理分配优先级（如 100, 80, 60），避免平票导致选举失败。
2. <strong>端口隔离</strong>：HA 通信端口应与 KFS 业务端口及管理端口隔离，防止端口耗尽或冲突。
3. <strong>监控告警</strong>：建议对 HA 主节点切换事件配置告警，以便运维人员及时介入。
4. <strong>配置备份</strong>：每次修改 HA 配置前，务必备份 `flysync.ini` 和 `config.properties`。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
