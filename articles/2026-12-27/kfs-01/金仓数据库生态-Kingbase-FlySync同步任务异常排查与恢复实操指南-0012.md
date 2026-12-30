# 金仓数据库生态｜Kingbase FlySync同步任务异常排查与恢复实操指南

本指南面向已采购电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）的DBA和运维工程师。在异构数据同步场景中，网络波动、主机故障或配置错误常导致同步任务中断或状态异常。[本文提供](https://bbs.kingbase.com.cn/knowledge/kes/运维与故障诊断/故障排查与处理/Kingbase故障诊断标准化方案)结构化的排查手册，帮助快速定位是网络、配置、数据冲突还是HA故障导致的问题，并获取具体的日志查看方法和恢复操作指引。

## 1. 操作目标与适用环境

### 1.1 指南目标
本指南旨在帮助运维工程师快速定位Kingbase FlySync（KFS）同步任务异常原因，并提供标准的恢复操作，确保数据同步链路的连续性。<strong>核心目标是实现故障后的快速恢复与数据一致性验证。</strong>

### 1.2 适用场景
- 同步任务意外中断或状态变为“Error/Stopped”。
- HA集群中主备切换后的同步验证。
- 网络波动导致的数据同步延迟或丢包排查。
- 数据格式错误或主键冲突导致的同步阻断。

## 2. 环境准备与前置检查

在深入排查前，需确认基础环境正常，排除低级错误。

### 2.1 系统与环境要求
- <strong>操作系统</strong>：Linux (CentOS 7/8, Ubuntu 20.04+)。
- <strong>依赖组件</strong>：确保源端和目标端数据库服务正常，网络端口互通。
- <strong>权限要求</strong>：具备KFS服务进程账号权限，以及数据库的CDC读取权限。

### 2.2 前置检查清单
- [ ] 检查KFS服务进程状态。
- [ ] 检查源端/目标端数据库连接是否正常（使用 `telnet` 或 `nc` 测试端口）。
- [ ] 检查磁盘空间是否充足（KFS日志和临时文件占用）。
- [ ] 确认防火墙未拦截KFS通信端口。

## 3. 安装部署回顾（快速定位基线）

若为已部署环境，请跳过此步，直接检查现有配置。

### 3.1 关键安装验证
- 执行安装脚本后，验证服务是否自动启动。
- <strong>预期结果</strong>：KFS服务进程运行，监听指定端口。
- <strong>验证方法</strong>：查看进程列表 `ps -ef | grep kfsserver`。

## 4. 配置步骤与关键参数解析

### 4.1 核心配置文件说明
- 主配置文件路径：通常为 `/opt/kingbase/kfs/conf/kfs.properties` 或类似路径。
- 同步任务配置文件：`extractor.conf`, `replicator.conf`。

### 4.2 关键异常处理参数配置
根据官方文档KB2-PRD-KFS-00341等，以下参数直接影响异常恢复行为：

| 参数名 | 默认值/示例 | 说明 | 适用版本 |
| :--- | :--- | :--- | :--- |
| `repl_auto_recovery_max_attempts` | 100 | HA模式下自动恢复最大尝试次数 | KFS企业版 |
| `repl_auto_recovery_delay_interval` | 10s | 自动恢复失败后的重试延迟间隔 | KFS企业版 |
| `repl_auto_recovery_reset_interval` | 300s | 自动恢复计数器重置间隔 | KFS企业版 |
| `property=replicator.extractor.kufl-remote.maxAttempts` | 2 | KUFL远程连接最大尝试次数 | KFS通用 |
| `property=replicator.extractor.kufl-remote.checkSerialization` | false | 是否检查序列化一致性，设为false可提升性能但可能忽略部分冲突 | KFS通用 |
| `property=replicator.filter.replicate.do` | `flysync.*` | 同步范围过滤，指定库表 | KFS通用 |

<strong>警告</strong>：修改 `checkSerialization` 等核心参数前，请备份原配置，并在测试环境验证。

## 5. 验证测试与异常排查实操

### 5.1 正常同步状态验证
- <strong>操作</strong>：在源端插入测试数据。
- <strong>预期结果</strong>：目标端在秒级内出现相同数据。
- <strong>验证方法</strong>：对比源端和目标端的 `SELECT COUNT(*)` 或最后插入ID。

### 5.2 异常分类与排查步骤

#### 5.2.1 场景一：HA故障自动恢复（网络/主机故障）
- <strong>现象</strong>：源端或目标端主机断电、进程被 `kill -9`。
- <strong>机制</strong>：KFS自动切换至备用节点，目标端出现短暂异常后恢复，并补全故障期间数据。
- <strong>排查步骤</strong>：
  1. 查看KFS日志，确认是否触发HA切换。
  2. 检查日志中是否有 `repl_auto_recovery` 相关记录。
  3. <strong>验证</strong>：检查目标端是否同步了故障期间源端产生的数据。

#### 5.2.2 场景二：连接失败与自动重连
- <strong>现象</strong>：同步任务暂停，日志显示连接超时或拒绝。
- <strong>机制</strong>：支持连接失败自动重连，默认重试5次。
- <strong>排查步骤</strong>：
  1. 检查网络连通性。
  2. 检查数据库服务是否重启。
  3. <strong>验证</strong>：观察日志中是否有 `Retry attempt X` 记录，确认重试次数是否耗尽。若耗尽，需手动检查数据库状态。

#### 5.2.3 场景三：数据格式错误/主键冲突（非HA模式）
- <strong>现象</strong>：同步任务报错停止，日志显示 `Duplicate Key` 或 `Data Type Mismatch`。
- <strong>排查步骤</strong>：
  1. <strong>定位日志</strong>：查看 `extractor.log` 和 `replicator.log`，搜索 `ERROR` 或 `Exception`。
  2. <strong>数据比对</strong>：检查源端和目标端对应表的数据一致性。
  3. <strong>处理</strong>：
     - 主键冲突：需人工介入，删除目标端重复数据或跳过该事务（需评估业务影响）。
     - 格式错误：检查源端数据源类型，必要时在配置中调整字段映射或转换规则。

#### 5.2.4 场景四：同步范围过滤错误
- <strong>现象</strong>：部分数据未同步，但无报错。
- <strong>排查步骤</strong>：
  1. 检查 `property=replicator.filter.replicate.do` 配置。
  2. 确认正则表达式 `flysync.*` 是否符合预期（例如是否遗漏了特定表）。

### 5.3 日志查看指南
- <strong>日志位置</strong>：通常位于 `/opt/kingbase/kfs/log/` 或安装目录下的 `log` 文件夹。
- <strong>关键日志文件</strong>：
  - `kfsserver.log`：服务启动、HA切换、全局异常。
  - `extractor_*.log`：源端捕获异常。
  - `replicator_*.log`：目标端应用异常（如主键冲突、连接断开）。

## 6. 常见问题 FAQ

### Q1: KFS同步任务中断后，如何确认是否丢失了数据？
<strong>A:</strong> 检查目标端最后同步的时间戳与源端当前时间戳的差异。若差异在HA自动恢复时间内（通常秒级），且日志显示“自动恢复成功”，则数据通常已补全。可通过比对源端和目标端的最大主键ID或最新日志序列号（LSN/SCN）来验证。

### Q2: 自动重连机制默认重试几次？如果重试失败怎么办？
<strong>A:</strong> 默认重试次数为5次。如果重试失败，同步任务将暂停。此时需人工检查数据库服务状态、网络链路及防火墙策略。修复问题后，通常需手动重启同步任务或等待下一次心跳检测触发重连（具体取决于配置）。

### Q3: HA模式下，主备切换后，我需要手动启动服务吗？
<strong>A:</strong> 不需要。KFS设计为自动故障转移。当主节点失效，备用节点会自动接管服务。但建议切换后人工验证同步状态，确保备用节点正常捕获并应用数据。

### Q4: 如何调整自动恢复的延迟和最大尝试次数？
<strong>A:</strong> 修改配置文件中的 `repl_auto_recovery_delay_interval`（延迟间隔）和 `repl_auto_recovery_max_attempts`（最大尝试次数）。修改后需重启KFS服务生效。注意：过小的延迟可能导致频繁重试，过大的次数可能掩盖潜在的网络故障。

### Q5: 如何配置同步失败时的告警通知？
<strong>A:</strong> 建议配置KFS的日志监控脚本，或集成Zabbix/Prometheus等监控工具，监控KFS进程状态及日志中的ERROR关键字。也可通过操作系统的邮件或短信网关，对特定日志级别触发告警。

## 7. 最佳实践

1. <strong>定期备份配置</strong>：在修改任何同步参数前，务必备份 `kfs.properties` 及各任务配置文件。
2. <strong>监控磁盘空间</strong>：KFS日志和队列文件增长迅速，设置磁盘使用率告警阈值（如80%）。
3. <strong>合理设置过滤规则</strong>：使用 `property=replicator.filter.replicate.do` 精确指定同步范围，避免同步无关数据，减轻网络和数据库压力。
4. <strong>HA环境定期演练</strong>：定期模拟主节点故障，验证自动切换和数据补全机制是否正常。
5. <strong>日志轮转配置</strong>：配置日志轮转策略，避免日志文件无限增长导致磁盘写满。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
