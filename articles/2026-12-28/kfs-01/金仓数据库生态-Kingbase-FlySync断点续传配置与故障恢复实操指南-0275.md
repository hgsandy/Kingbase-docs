# 金仓数据库生态｜Kingbase FlySync断点续传配置与故障恢复实操指南

![文章示意图](https://ewidget.top/media/2d202c8a6f3644f0f0c538ea.png)

本文旨在指导已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，在源端或目标端发生服务器故障、数据库宕机、网络中断或同步程序异常时，如何验证并配置KFS的断点自动续传能力。通过本指南，你将掌握KFS在异常场景下的自动重连与恢复机制，确保数据同步不重复、不丢失，并学会通过日志监控同步状态。

## 操作目标与适用环境

本指南适用于KFS企业版环境。KFS具备完善的容错能力，支持在单个实例故障时自动重启或尝试重连，并从特定断点处继续解析，保证源端和目标端的数据一致性。

<strong>适用场景包括：</strong>
- 源端或目标端数据库服务意外重启。
- 网络瞬时中断或长时间断网后恢复。
- 同步程序进程异常退出或崩溃。
- <strong>企业版特有</strong>：多同步实例热备份与自动接管场景。

## 环境准备与前置检查

在模拟故障或进行容错测试前，请确保运行环境满足以下基础条件，以避免因底层资源问题掩盖KFS自身的容错逻辑。

1. <strong>系统资源检查</strong>：确保操作系统网络稳定性良好，磁盘I/O性能正常。KFS在恢复阶段可能需要重解析大量日志，对CPU和IO有一定压力。
2. <strong>进程状态确认</strong>：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 命令检查当前KFS服务状态。
   - <strong>预期结果</strong>：服务状态应显示为 `state: ONLINE`。
3. <strong>连通性测试</strong>：确保源端与目标端数据库网络互通，且KFS配置的同步账号权限正常。
4. <strong>日志目录权限</strong>：确认KFS日志目录（如 `fsrepsvc.log` 所在目录）对运行用户具有读写权限，以便记录断点信息和恢复日志。

## 安装部署与同步链路简述

假设KFS已完成基础安装与HA集群配置，本节重点说明同步任务的启动与初始状态监控。

1. <strong>启动同步服务</strong>：
   执行以下命令启动KFS同步服务：
   ```bash
   replicator start
   ```
2. <strong>验证初始状态</strong>：
   执行以下命令查看服务状态：
   ```bash
   fsrepctl services
   ```
   - <strong>预期结果</strong>：输出中应包含 `state: ONLINE`，且 `appliedLastSeqno` 开始增长。
3. <strong>监控启动日志</strong>：
   查看 `fsrepsvc.log`，确认服务启动成功并开始解析日志。
   - <strong>预期结果</strong>：日志中出现 `Started` 或 `Resuming` 标记，表明同步引擎已初始化。

> 💡 <strong>建议</strong>：在生产环境中，建议配置监控告警，当 `state` 变为 `OFFLINE` 或 `ERROR` 时立即通知运维人员，以便快速介入。

## 配置步骤：断点续传机制与参数

KFS的断点续传能力依赖于对日志位点（Log Position）或事务ID（Transaction ID）的持久化记录。当服务重启时，KFS会自动加载最近的检查点（Checkpoint），从中断位置继续解析，无需人工干预指定具体位点。

### 关键配置参数

在 `flysync.ini` 配置文件中，以下参数影响断点续传的行为：

1. <strong>自动恢复尝试次数</strong>：
   - 参数：`repl_auto_recovery_max_attempts`
   - 默认值：`30`
   - 说明：KFS在检测到连接断开后，会自动尝试重连的最大次数。

2. <strong>自动恢复延迟间隔</strong>：
   - 参数：`repl_auto_recovery_delay_interval`
   - 默认值：`60s`
   - 说明：每次重连尝试之间的等待时间，避免频繁重试对数据库造成压力。

3. <strong>自动恢复重置间隔</strong>：
   - 参数：`repl_auto_recovery_reset_interval`
   - 默认值：`300s`
   - 说明：重置恢复计数的时间间隔。

<strong>⚠️ 警告</strong>：
修改 `repl_auto_recovery_delay_interval` 等参数可能导致短时间内的重复解析尝试。请根据网络状况和数据库负载谨慎调整，默认值通常已针对大多数场景优化。

### 企业版高可用配置（可选）

对于高可用要求较高的场景，KFS企业版支持多实例热备和自动接管。

1. <strong>HA集群配置</strong>：
   在 `flysync.ini` 中配置 `repl_ha_local_cluster_group_id` 和 `repl_ha_master_cluster_group_id`，并指定集群节点列表。
2. <strong>自动接管触发</strong>：
   当主同步实例故障时，备份同步实例会自动检测并接管同步任务，从中断位置继续解析。
   - <strong>注意</strong>：HA切换需满足半数以上节点在线的条件，否则不会进行选主切换。

## 验证测试：故障模拟与恢复

本节通过三种典型故障场景，验证KFS的断点续传能力。

### 场景一：网络瞬时中断恢复

1. <strong>操作</strong>：
   在同步运行期间，使用防火墙规则或网络工具模拟源端与KFS之间的网络瞬时丢包或短时断开（如30秒）。
2. <strong>验证</strong>：
   观察 `fsrepsvc.log` 日志。
   - <strong>预期结果</strong>：日志中会出现 `Reconnecting` 状态，网络恢复后自动显示 `Resuming` 或 `state: ONLINE`。
   - <strong>数据一致性</strong>：对比中断前后的 `appliedLastSeqno`，确认数据继续同步且无重复解析。

### 场景二：数据库服务重启

1. <strong>操作</strong>：
   重启源端或目标端数据库服务。
2. <strong>验证</strong>：
   - <strong>预期结果</strong>：KFS进程会自动检测到连接断开，并根据 `repl_auto_recovery_max_attempts` 配置尝试重连。
   - <strong>关键验证</strong>：数据库重启完成后，KFS会自动从上次保存的检查点继续同步。通过对比中断前后的最后同步事务ID，确认数据无丢失。

### 场景三：手动触发断点续传

1. <strong>操作</strong>：
   模拟同步进程异常退出，使用 `kill` 命令终止KFS进程。
2. <strong>验证</strong>：
   重新启动KFS服务：
   ```bash
   replicator start
   ```
   - <strong>预期结果</strong>：KFS启动后会自动加载最新的Checkpoint文件，并从断点处继续解析。
   - <strong>日志确认</strong>：查看日志，确认出现 `Resuming from checkpoint` 或类似提示，表明续传机制生效。

## 常见问题（FAQ）

### Q：同步中断后，KFS会自动恢复吗？需要多久？
A：是的，KFS支持自动重连和续传。恢复时间取决于网络恢复速度和需要重解析的日志量。默认配置下，KFS会在几秒到几分钟内尝试重连并恢复同步。

### Q：断点续传会导致数据重复吗？
A：不会。KFS通过基于日志位点或事务ID的去重机制，确保数据在断点续传过程中不重复、不丢失，保证源端和目标端的数据一致性。

### Q：如何查看当前的同步断点位置？
A：可以通过查看KFS日志文件（如 `fsrepsvc.log`）中的 `Last Checkpoint` 信息，或通过监控界面查看 `appliedLastSeqno` 的当前值来确认同步进度。

### Q：标准版和企业版在断点续传上有区别吗？
A：基础断点续传能力在标准版中通常具备，支持单实例故障后的自动重连。但企业版支持多实例热备自动接管，在服务器故障等极端场景下容错性更强，可实现无缝切换。

### Q：长时间中断（如几天）后恢复，性能会下降吗？
A：长时间中断后恢复，KFS可能需要重解析大量日志，这会对CPU和IO资源造成一定压力，可能导致同步延迟增加。建议在大中断后监控系统资源，必要时可手动优化或分批恢复数据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
