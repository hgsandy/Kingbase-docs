# 金仓数据库生态｜Kingbase FlySync故障自愈：断点续传与一致性校验实操

本文面向已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的故障自愈实操指南。在异构数据同步场景中，网络抖动、节点宕机或主备切换是常见挑战。KFS通过<strong>事务级断点续传</strong>与<strong>自动一致性校验</strong>机制，确保在异常发生后能快速恢复同步链路并保证数据最终一致，无需人工全量重传。

## 故障自愈机制概述

KFS的高可靠机制以事务为单位，确保交易完整性和一致性。当同步进程崩溃、网络中断或数据库节点故障重启后，KFS具备自动恢复能力。其核心逻辑是记录每个事务的提交位点（LSN/SCN），在链路恢复后，从最后一个成功提交的事务点继续同步，实现断点续传。

### 1.1 自动恢复原理

KFS的故障自愈依赖于其内部的重试与恢复参数。当检测到连接断开或进程异常时，同步服务会自动尝试重连。若数据库重启，KFS会读取日志位点，从断点处继续拉取数据。

<strong>关键配置参数</strong>：
- `repl_auto_recovery_max_attempts`：最大自动恢复尝试次数。
- `repl_auto_recovery_delay_interval`：每次重试的延迟间隔。
- `repl_auto_recovery_reset_interval`：重置恢复计数的间隔。

这些参数确保了在短暂故障（如网络闪断、数据库重启）期间，同步任务不会立即失败，而是自动尝试恢复。

### 1.2 断点续传的工作流程

断点续传并非简单的“重传”，而是基于日志位点的精准恢复。流程如下：
1. <strong>故障发生</strong>：同步进程中断或数据库宕机。
2. <strong>位点记录</strong>：故障前最后成功提交的事务位点被持久化记录。
3. <strong>自动重连</strong>：服务重启后，KFS读取记录位点。
4. <strong>增量同步</strong>：从记录位点之后开始拉取新数据，跳过已处理部分。

这种机制极大缩短了恢复时间（RTO），避免了全量重传带来的网络与存储压力。

## 断点续传实操与验证

本章节演示如何在模拟故障环境下验证KFS的自动恢复与断点续传能力。操作前请确保KFS已正确安装并配置好源端与目标端连接。

### 2.1 模拟进程故障与自动恢复

<strong>步骤 1：启动同步服务并确认状态</strong>

首先，确保KFS服务正常运行，状态为 `ONLINE`。

```bash
# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：
输出中应显示 `state: ONLINE`，且 `appliedLastSeqno`（已应用序列号）持续增长。

<strong>步骤 2：模拟故障</strong>

模拟同步进程崩溃或数据库重启。

```bash
# 模拟进程停止（示例命令，具体视部署方式而定）
fsrepctl stop replicator

# 或模拟数据库重启
systemctl restart kingbase
```

<strong>步骤 3：重启服务并观察恢复</strong>

重新启动同步服务，观察KFS是否自动从断点继续。

```bash
# 启动服务
replicator start

# 等待服务上线
fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：
服务应在60秒内恢复至 `ONLINE` 状态。日志中应显示从断点位点开始恢复同步的信息。

<strong>步骤 4：验证自动恢复参数</strong>

检查 `flysync.ini` 中的恢复参数配置，确保其符合生产环境要求。

```ini
[defaults]
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

⚠️ <strong>警告</strong>：
请勿将恢复参数设置为 `0` 或极小值，这可能导致在短暂网络波动时同步链路频繁断开，影响业务连续性。

### 2.2 验证同步断点与数据连续性

<strong>验证方法</strong>：

1. <strong>检查序列号连续性</strong>：
   在故障恢复后，对比故障前后的 `appliedLastSeqno`。该值应连续增长，无跳跃或回退。

2. <strong>查看日志确认位点</strong>：
   检查 `fsrepsvc.log` 或 `replicator-user.log`，确认恢复日志中记录了从特定位点（LSN/SCN）开始同步。

3. <strong>数据量核对</strong>：
   在源端和目标端分别统计故障期间产生的新数据量，两者应一致。

<strong>💡 建议</strong>：
在生产环境中，建议定期备份 `flysync.ini` 及同步位点文件，以便在极端故障下快速定位恢复起点。

## 数据一致性校验与修复

KFS不仅关注同步的连续性，更关注数据的一致性。同步完成后，系统会自动进行校验，并提供差异查看与修复手段。

### 3.1 自动校验机制说明

KFS支持<strong>同步结果自动校验</strong>。在每次同步批次完成后，系统会对源端和目标端的关键数据进行比对。校验以事务为单位，确保交易完整性。

<strong>关键配置</strong>：
在 `flysync.ini` 中，通过 `property=replicator.filter.replicate.do` 控制同步范围，并通过内置校验机制确保数据一致性。

### 3.2 数据差异查看与修复手段

当校验发现数据不一致时，KFS提供以下处理机制：

1. <strong>差异查看</strong>：
   通过管控平台或命令行工具，查看具体的数据差异报告。报告包含差异记录的主键、源端值和目标端值。

2. <strong>修复手段</strong>：
   - <strong>自动修复</strong>：对于可确定的差异（如目标端数据丢失），KFS可尝试自动重放源端事务。
   - <strong>人工介入</strong>：对于复杂差异，提供差异数据导出功能，供DBA手动修复。

<strong>验证方法</strong>：
执行一次同步任务后，检查管控平台的“数据一致性”模块，确认无红色告警。

⚠️ <strong>警告</strong>：
数据修复操作需谨慎。自动修复可能覆盖目标端数据，建议在测试环境验证修复逻辑后再在生产环境执行。

## 高可用场景下的故障切换

在高可用（HA）部署中，主备切换是常见的故障场景。KFS支持在主备切换后自动重建同步链路，并实现断点续传。

### 4.1 主备集群切换后的同步重建

<strong>步骤 1：配置HA集群</strong>

确保源端和目标端均配置了HA集群。

```ini
# flysync.ini 示例配置
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>步骤 2：执行主备切换</strong>

模拟源端数据库主备切换。

```bash
# 执行主备切换命令（具体命令视数据库类型而定）
# 例如：sys_ctl promote -D /path/to/data
```

<strong>步骤 3：验证同步链路重建</strong>

切换完成后，KFS应自动检测到新的主节点，并重新建立连接。

<strong>验证方法</strong>：
检查 `fsrepctl services` 输出，确认 `state: ONLINE`，且同步链路指向新的主节点IP。

### 4.2 网络故障恢复后的链路检查

网络故障恢复后，KFS会自动重连。

<strong>步骤 1：恢复网络</strong>

修复网络中断问题。

<strong>步骤 2：检查同步状态</strong>

```bash
# 检查同步状态
fsrepctl status
```

<strong>预期结果</strong>：
同步状态应自动从 `OFFLINE` 恢复至 `ONLINE`，并从断点继续同步。

<strong>💡 建议</strong>：
在HA环境中，建议配置虚拟IP（VIP）作为同步连接地址，以便在主备切换时，客户端无需修改配置即可自动连接到新主节点。

## 常见问题与最佳实践

### Q: KFS在数据库宕机重启后，同步任务会自动恢复吗？
A: 是的。KFS支持数据库重启后的断点续传。重启后，同步服务会自动从最后提交的事务位点继续同步，无需人工干预。

### Q: 断点续传是否支持数据库主备切换场景？
A: 支持。KFS在主备切换后，能自动识别新的主节点，并从断点处继续同步，保证数据连续性。

### Q: 如果同步过程中发现数据不一致，KFS会自动修复还是报错停止？
A: KFS提供自动校验和修复手段。对于可自动修复的差异，系统会尝试修复；对于复杂差异，会记录差异并提示人工介入。具体行为取决于配置和差异类型。

### Q: 故障恢复后，如何确认数据没有丢失或重复？
A: 通过检查 `appliedLastSeqno` 的连续性以及源端与目标端的数据量核对来确认。管控平台的数据一致性校验模块也可提供详细报告。

### Q: 网络短暂中断后，KFS需要手动干预才能恢复同步吗？
A: 不需要。KFS具备自动重连机制。网络恢复后，同步任务会自动从断点继续，无需手动重启服务。

### 💡 最佳实践建议

1. <strong>合理配置恢复参数</strong>：根据网络稳定性调整 `repl_auto_recovery_delay_interval`，避免频繁重试或恢复过慢。
2. <strong>定期校验数据一致性</strong>：建议在生产环境中定期执行数据一致性校验，及时发现并修复潜在差异。
3. <strong>监控同步状态</strong>：通过管控平台或日志监控 `state: ONLINE` 和 `appliedLastSeqno`，确保同步链路健康。
4. <strong>HA环境使用VIP</strong>：在高可用部署中，使用虚拟IP作为同步连接地址，简化主备切换后的配置管理。

通过上述实操步骤，DBA和运维工程师可以有效利用KFS的故障自愈能力，确保异构数据同步链路的稳定运行和数据一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
