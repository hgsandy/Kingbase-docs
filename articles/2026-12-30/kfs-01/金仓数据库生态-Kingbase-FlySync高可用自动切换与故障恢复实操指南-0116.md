# 金仓数据库生态｜Kingbase FlySync高可用自动切换与故障恢复实操指南

![文章示意图](https://ewidget.top/media/492036d36afae98af807a235.png)

本文旨在指导运维工程师配置金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html) Kingbase FlySync（简称KFS）的高可用（HA）集群，实现<strong>同步软件故障自动恢复</strong>及<strong>数据库主备集群切换后的断点续传</strong>。通过本指南，您可以掌握KFS在源端或目标端数据库发生主备切换、同步进程意外宕机或网络波动恢复场景下的配置方法与验证手段，确保数据同步链路的连续性与一致性。

## 操作目标：实现KFS高可用与故障自动切换

在企业级[数据同步](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)场景中，底层数据库的高可用切换（如主备切换）或同步服务本身的故障是常见风险。KFS企业版具备强大的高可用特性，明确支持同步软件故障自动恢复及断点续传，并支持数据库主备集群切换后的断点续传。

本指南的操作目标是通过配置双机热备架构，实现以下预期结果：
1. <strong>无感知切换</strong>：当数据库主备切换时，KFS自动识别新数据源地址，同步不中断。
2. <strong>数据零丢失</strong>：通过日志位点捕获机制，实现断点续传，确保切换期间数据不丢失。
3. <strong>自动恢复</strong>：同步进程意外宕机后，重启即可自动从断点恢复同步，无需人工干预重跑全量。

适用场景包括：数据库主备切换、同步进程意外宕机、网络波动恢复等。

## 环境准备：高可用部署前置检查

在开始安装部署前，需确保环境满足KFS高可用部署的基本要求。

### 系统与环境要求
- <strong>操作系统</strong>：Linux环境（如CentOS 7/8或统信UOS等）。
- <strong>软件版本</strong>：需使用<strong>KFS企业版</strong>，以确保具备高可用自动切换功能。
- <strong>许可文件</strong>：准备有效的 `license.dat` 文件。

### 依赖项检查
1. <strong>数据库主备集群就绪</strong>：源端和目标端的数据库主备集群需已部署并正常运行，确保主备切换机制（如VIP漂移或DNS解析更新）已配置。
2. <strong>网络连通性</strong>：
   - 源端KFS节点与目标端KFS节点之间网络互通。
   - 所有KFS节点与源/目标数据库之间网络互通。
   - 检查防火墙端口是否开放（默认管控平台端口8089，服务中心端口8090，比对服务端口8091）。

### 前置检查清单
- 确认源端和目标端数据库版本兼容性。
- 确认KFS在各节点上的版本一致。
- 确认各节点时间同步（NTP）正常，避免日志时间戳不一致。

## 安装部署：KFS高可用节点安装

KFS的高可用部署涉及源端集群和目标端集群的独立配置。以下基于标准命令行形态进行安装。

### 1. 基础安装与验证
在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件，然后执行安装。

```bash
# 1. 解压安装包
tar -zxvf KFS_Install_Package.tar.gz

# 2. 编写 flysync.ini 配置（示例片段，需根据实际IP修改）
# [defaults] 段需配置 RMI 端口及 HA 集群信息
# [mysql_master] 段配置源端数据库连接
# [kes_slave] 段配置目标端数据库连接
# 注意：HA 配置需包含 repl_ha_local_cluster_* 和 repl_ha_master_cluster_* 键

# 3. 校验配置
fspm validate

# 4. 执行安装
fspm install
```

### 2. 部署HA组件
将 `license.dat` 复制到安装目录，并启动服务。

```bash
# 复制 license 文件
cp license.dat /opt/kfs/install/

# 启动 replicator 服务
replicator start
```

### 3. 验证节点状态
使用 `fsrepctl` 命令检查服务状态，确保状态为 `ONLINE`。

```bash
# 检查所有服务状态
fsrepctl services

# 或检查特定服务状态
fsrepctl -service replicator status
```

<strong>预期结果</strong>：命令输出中应显示 `state: ONLINE`，表明KFS服务已正常启动并加入集群。

## 配置步骤：HA切换与断点续传配置

KFS的高可用配置核心在于 `flysync.ini` 和 HA 包 `conf` 目录下的 `config.properties`。

### 1. 关键配置文件解析

<strong>`flysync.ini` 配置要点</strong>：
- <strong>HA 集群模式</strong>：设置 `repl_ha_cluster_mode=true`。
- <strong>本地集群配置</strong>：配置 `repl_ha_local_cluster_group_id` 和 `repl_ha_local_cluster_server_lists`，列出目标端集群的所有节点。
- <strong>主集群配置</strong>：配置 `repl_ha_master_cluster_group_id` 和 `repl_ha_master_cluster_server_lists`，列出源端集群的所有节点。
- <strong>恢复参数</strong>：设置 `repl_auto_recovery_max_attempts=30`（示例值，实际请根据需求调整），`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。这些参数控制故障自动恢复的尝试次数和间隔。

<strong>`config.properties` 配置要点</strong>（位于HA包 `conf` 目录）：
- `groupId`：集群ID。
- `nodeId`：当前节点ID，格式为 `IP:Port::NodeID`。
- `nodeLists`：集群中所有节点的列表。

⚠️ <strong>警告</strong>：`nodeId` / `nodeLists` / `groupId` / `dataPath` 只出现在 `config.properties`；`flysync.ini` 的 HA 键是 `repl_ha_local_cluster_*` 与 `repl_ha_master_cluster_*`，两边不得互换。HA 至少 2 台机器加 1 个可 ping 通的虚拟节点，未达半数节点在线不切换。

### 2. 配置数据库主备切换适配
为确保数据库主备切换后KFS能自动识别新地址，建议在 `flysync.ini` 中配置数据库连接时使用<strong>虚拟IP（VIP）</strong>或<strong>DNS域名</strong>，而非物理IP。这样当数据库主备切换时，VIP漂移或DNS解析更新后，KFS无需修改配置即可连接新的主库。

### 3. 配置同步软件故障自动恢复策略
在 `flysync.ini` 中，通过设置 `repl_auto_recovery_*` 参数，KFS会在检测到连接中断或进程重启后，自动尝试重连并从断点续传。

<strong>验证配置生效</strong>：
修改配置后，重启KFS服务并观察日志 `fsrepsvc.log`，确认无报错且服务状态恢复为 `ONLINE`。

## 验证测试：故障切换演练

配置完成后，需通过模拟故障来验证高可用能力。

### 1. 模拟数据库主备切换验证断点续传
1. 在源端数据库执行主备切换操作。
2. 观察KFS日志 `fsrepsvc.log`。
3. <strong>预期结果</strong>：KFS应自动检测到连接变化，重新连接新的主库，并从上次捕获的日志位点（Checkpoint/LSN）继续同步，无需人工干预。

### 2. 模拟KFS进程宕机验证自动恢复
1. 在KFS节点上执行 `kill -9 <pid>` 模拟进程宕机。
2. 重新启动KFS服务。
3. <strong>预期结果</strong>：KFS进程重启后，应自动从断点处继续执行同步任务，`appliedLastSeqno` 应持续增长，`appliedLatency` 恢复正常。

### 3. 模拟网络故障恢复验证链路重建
1. 使用 `iptables` 或防火墙规则阻断源端KFS与目标端KFS之间的网络。
2. 观察同步状态变为 `OFFLINE` 或 `ERROR`。
3. 恢复网络连通性。
4. <strong>预期结果</strong>：网络恢复后，KFS应自动重连并验证链路，从断点续传，无需重新配置同步链路。

### 4. 数据一致性校验方法
切换完成后，建议通过比对源端和目标端的特定表记录数或关键字段哈希值进行验证。KFS的断点续传机制确保了数据不会丢失，但需通过业务层校验确认一致性。

## 常见问题：切换过程中的典型故障

### Q: 切换后同步链路未自动恢复？
A: 检查 `fsrepsvc.log` 日志，确认是否因网络未完全连通或VIP/DNS解析未生效导致。同时检查 `repl_auto_recovery_max_attempts` 是否已耗尽，若耗尽需手动重启或调整参数。

### Q: 断点续传失败，提示日志缺失？
A: 确保源端数据库的归档日志或Binlog保留策略合理，KFS读取的位点对应的日志文件仍存在。若日志已清理，需重新执行全量同步。

### Q: 网络抖动导致同步延迟过大？
A: 网络抖动可能导致KFS频繁重连。建议在 `flysync.ini` 中适当增加 `repl_auto_recovery_delay_interval`，并检查网络稳定性。

### Q: 主备切换期间数据不一致？
A: KFS的断点续传机制确保了数据不会丢失，但若切换期间有大量并发写入，建议在业务低峰期进行切换，或通过KFS的校验工具进行事后比对。

### Q: 如何查看故障恢复的详细日志？
A: 查看 `fsrepsvc.log` 和 `failure_record_file.log`，重点关注 `ERROR` 和 `WARN` 级别日志，以及 `appliedLastSeqno` 的变化情况。

## 最佳实践：高可用运维建议

💡 <strong>建议</strong>：
1. <strong>监控告警配置</strong>：配置对KFS服务状态（`state: ONLINE`）、`appliedLatency` 和 `appliedLastSeqno` 的监控告警，以便在故障发生时及时发现。
2. <strong>定期切换演练</strong>：定期执行数据库主备切换演练，验证KFS的断点续传能力，确保运维团队熟悉应急流程。
3. <strong>备份与恢复策略结合</strong>：虽然KFS支持断点续传，但仍建议定期备份源端和目标端数据，以防极端情况下的数据丢失风险。

通过遵循本指南，您可以构建一个高可用、自动恢复的KFS数据同步架构，保障业务数据的连续性与一致性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
