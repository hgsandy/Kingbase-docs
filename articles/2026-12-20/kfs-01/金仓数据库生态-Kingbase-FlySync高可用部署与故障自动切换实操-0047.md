# 金仓数据库生态｜Kingbase FlySync高可用部署与故障自动切换实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a803d721-2263-4030-b8bc-2714d4b60f3a.webp)

本文档旨在指导已采购 <strong>电科[金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的运维工程师，如何在生产环境中部署高可用（HA）架构，并实现数据库主备切换场景下的同步任务自动恢复与断点续传。

<strong>适用环境</strong>：
- 操作系统：主流 Linux 发行版（如 CentOS 7/8, Ubuntu 18.04/20.04 等）。
- 软件版本：KFS 企业版（具备 HA 部署与自动故障恢复能力）。
- 前置条件：源端与目标端数据库主备集群已就绪，且归档日志模式正常开启。

## 操作目标与适用场景

本实操的核心目标是构建具备容错能力的 KFS 同步链路。在关键业务场景中，底层数据库（如 KingbaseES、MySQL 等）常采用主备架构。当发生主备切换时，KFS 需具备以下能力：
1.  <strong>自动故障恢复</strong>：识别底层数据库地址变更，自动重连新的主库。
2.  <strong>断点续传</strong>：在链路中断后，从上一个检查点（Checkpoint）或日志位置继续同步，确保数据不丢失。
3.  <strong>高可用部署</strong>：通过多节点集群模式，避免单点故障导致同步服务完全中断。

<strong>关键信息</strong>：KFS 企业版支持同步软件故障自动恢复及数据库主备集群切换后的断点续传，这是保障业务连续性的核心能力。

## 环境准备与前置检查

在部署 KFS 高可用集群前，必须确保底层环境满足以下要求。

### 1. 系统与环境要求
- <strong>网络连通性</strong>：所有 KFS 节点之间、KFS 节点与数据库节点之间需保持低延迟连通。
- <strong>端口开放</strong>：确保 KFS 管控平台（默认 8089）、服务中心（默认 8090）、比对服务（默认 8091）及 RMI 端口（默认 11000）在防火墙中开放。
- <strong>时间同步</strong>：所有节点需配置 NTP 时间同步，误差建议控制在秒级以内，避免日志时间戳混乱。

### 2. 前置依赖检查
- <strong>数据库主备状态</strong>：确认源端数据库主备复制正常，备库可读（Read-only）。
- <strong>归档日志</strong>：源端数据库必须开启归档模式，并配置合理的归档保留策略，以支持断点续传所需的日志回溯。
- <strong>同步账号</strong>：创建具有足够权限的同步用户（如 `sync_user`），确保其具备读取归档日志或开启逻辑复制的权限。

<strong>验证方法</strong>：
在源端执行数据库主备状态查询命令，确认备库处于 `streaming` 或 `ready` 状态。

## 安装部署（高可用模式）

KFS 的高可用部署依赖于 `fspm` 工具进行服务管理，以及 `flysync.ini` 配置文件定义集群拓扑。

### 1. 解压与基础配置
在安装用户 `$HOME` 目录下解压 KFS 安装包，并创建基础配置文件 `flysync.ini`。

```bash
# 示例：解压安装包
tar -zxvf KingbaseFlySync-x86_64.tar.gz

# 创建配置文件
vi ~/flysync.ini
```

### 2. 配置高可用集群拓扑
在 `flysync.ini` 中，需明确定义源端集群（Master Cluster）与目标端集群（Local Cluster）。<strong>注意</strong>：源端与目标端的 HA 列表不得混用，需严格区分。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 开启高可用集群模式
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>⚠️ 警告</strong>：`repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 中的节点集合必须完整且一致，缺失任一节点可能导致 HA 选主失败。虚拟节点（如 `-1::0`）仅参与仲裁，不承载同步任务。

### 3. 安装与启动
使用 `fspm` 工具进行校验、安装并启动服务。

```bash
# 1. 校验配置
fspm validate

# 2. 安装服务（更新 profile 脚本）
fspm install

# 3. 复制 License 文件
cp license.dat /opt/kfs/install/

# 4. 启动同步服务
replicator start
```

<strong>验证方法</strong>：
执行 `fsrepctl services`，确认所有服务状态显示为 `state: ONLINE`。

## 配置步骤（故障自动恢复核心）

实现故障自动切换的关键在于配置自动恢复参数及合理的连接策略。

### 1. 关键恢复参数配置
在 `flysync.ini` 的同步任务段（如 `[mysql_master]` 或 `[kes_slave]`）中，配置自动恢复参数。这些参数决定了 KFS 在遇到故障时的重试行为。

```ini
[mysql_master]
role=master
# ... 其他连接配置 ...
# 自动恢复最大尝试次数（示例值，默认通常为30）
repl_auto_recovery_max_attempts=30
# 自动恢复延迟间隔（示例值，默认通常为60s）
repl_auto_recovery_delay_interval=60s
# 自动恢复重置间隔（示例值，默认通常为300s）
repl_auto_recovery_reset_interval=300s
```

<strong>💡 建议</strong>：默认值 `30/60s/300s` 适用于大多数场景。若网络极不稳定，可适当增加 `repl_auto_recovery_max_attempts`，但需避免设置过大导致无效重试占用资源。

### 2. 数据库连接动态解析
为确保数据库主备切换后 KFS 能自动重连，建议采用以下策略之一：
- <strong>VIP（虚拟IP）绑定</strong>：在 `replication-host` 中配置数据库的 VIP 地址。当主备切换时，VIP 漂移到新主库，KFS 无需修改配置即可连接。
- <strong>DNS 负载均衡</strong>：使用指向 VIP 或负载均衡器的域名。

<strong>⚠️ 警告</strong>：严禁在 `flysync.ini` 中硬编码物理 IP 地址，否则主备切换后需人工修改配置并重启服务，违背自动化初衷。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。断点续传依赖于日志的完整性，因此需确认归档日志路径配置正确。

<strong>验证方法</strong>：
启动同步任务后，执行 `fsrepctl -service replicator status`，观察 `appliedLastSeqno` 是否持续增长，且 `appliedLatency` 保持在毫秒级。

## 验证测试

### 1. 正常状态验证
在切换前，确认同步链路健康。
- <strong>预期结果</strong>：所有服务状态为 `ONLINE`，延迟接近 0。

### 2. 故障模拟测试：数据库主备切换
模拟源端数据库发生主备切换。
1.  <strong>执行切换</strong>：在数据库层面执行主备切换命令。
2.  <strong>观察 KFS 行为</strong>：
    - KFS 应检测到连接断开。
    - 触发自动恢复机制，重试连接。
    - 重新连接成功后，从断点处继续同步。

<strong>验证方法</strong>：
切换完成后，检查 KFS 日志文件（`fsrepsvc.log` 或 `replicator-user.log`），查找 "Recovery" 或 "Connected" 关键字。确认 `state` 从 `ERROR` 或 `OFFLINE` 自动恢复为 `ONLINE`。

### 3. 结果确认
比对切换前后源端与目标端的最后同步 SCN/LSN 号。
- <strong>预期结果</strong>：目标端数据与源端一致，无数据丢失，同步任务自动恢复运行。

## 常见问题

### Q: KFS 的故障自动切换功能是否适用于所有版本？
A: 该功能主要见于 KFS <strong>企业版</strong>。标准版或社区版可能不支持完整的 HA 部署和自动故障恢复机制，请核对您的许可证版本。

### Q: 当底层数据库发生主备切换时，KFS 同步任务会中断多久？
A: KFS 支持“断点续传”和“自动恢复”。理论上，一旦数据库连接恢复，KFS 会从上一个 Checkpoint 或 Redo 位置继续同步，中断时间取决于网络恢复速度和断点大小。具体耗时需结合网络环境和数据量评估，建议通过演练测试实际耗时。

### Q: 如果 KFS 自身节点宕机，它如何恢复？
A: KFS 企业版支持同步软件故障自动恢复。在 HA 部署模式下，备用节点会接管服务；在单节点故障恢复后，KFS 会自动从断点处继续处理未完成的同步任务，确保数据不丢失。

### Q: 如何验证断点续传是否生效？
A: 在数据库主备切换导致同步中断后，恢复连接。检查 KFS 管理界面的同步状态是否自动变为“Running”而非“Stopped”或“Error”。同时，比对切换前后源端和目标端的最后同步 SCN/LSN，若两者一致且同步持续进行，则证明断点续传生效。

### Q: 脑裂场景下，KFS 如何处理数据一致性？
A: 在高可用架构中，建议配置合理的仲裁机制或使用共享存储/外部锁服务。KFS 依赖底层数据库的一致性，若发生脑裂，需人工介入确认主库，并在管理界面手动重置同步起点。

## 最佳实践

### 1. 主备切换频率与 KFS 性能平衡
频繁的主备切换会增加 KFS 的重试负载。建议评估切换频率，若切换过于频繁，可考虑优化数据库主备切换脚本，缩短切换耗时，从而减少 KFS 的重试次数。

### 2. 监控告警配置
针对同步延迟和 HA 状态配置监控指标：
- <strong>同步延迟</strong>：监控 `appliedLatency`，超过阈值（如 5 秒）触发告警。
- <strong>HA 状态</strong>：监控 `state` 字段，若出现 `OFFLINE` 或 `ERROR` 持续超过 1 分钟，立即通知运维人员。

### 3. 定期演练建议
定期（如每季度）执行一次主备切换演练，验证 KFS 的自动恢复能力。记录切换过程中的中断时间和数据一致性情况，形成运维基线。

<strong>💡 建议</strong>：演练应在非业务高峰期进行，并提前备份同步配置和数据，以防演练失败导致生产事故。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
