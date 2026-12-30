# 金仓数据库生态｜Kingbase FlySync同步任务异常排查：日志分析与配置实操

电科金仓异构数据同步软件Kingbase FlySync（简称KFS）在异构数据同步场景中，常因网络抖动、源端数据变更或目标端资源瓶颈导致同步任务中断。对于DBA和运维工程师而言，<strong>精准定位日志</strong>与<strong>获取详细报错上下文</strong>是解决同步异常的核心。KFS 具备自动重连机制和断点续传能力，保障了数据同步的高可用性。当同步任务出现异常时，通过查看特定日志文件定位具体错误原因，并结合配置调整获取详细的报错信息，是进行后续修复的关键步骤。

本文旨在指导用户通过查看特定日志文件定位具体错误原因，并通过修改配置获取详细的报错信息，以便进行后续修复。操作前请确认当前环境网络连通性正常。

## 1. 操作目标与环境准备

### 1.1 本文目标：从“现象”到“根因”的排查路径

当同步任务出现 `OFFLINE` 或 `ERROR` 状态时，首要任务是区分是“瞬时故障”还是“持久性错误”。KFS 的设计旨在保证数据最终一致性，许多瞬断会自动恢复。但如果需要深入分析根因（例如 SQL 语法错误、字段类型不匹配、权限不足等），必须通过调整配置来“冻结”故障现场，以便获取完整的错误堆栈。

### 1.2 适用环境

*   <strong>软件版本</strong>：电科金仓异构数据同步软件Kingbase FlySync（简称 KFS）各版本。
*   <strong>操作系统</strong>：Linux（CentOS 7/8, Ubuntu 18.04/20.04 等主流发行版）。
*   <strong>前置条件</strong>：已安装 KFS 服务，且拥有安装目录的读写权限。

## 2. 关键日志文件解析与定位

KFS 的日志体系分为核心运行日志、故障记录日志和服务状态日志。混淆这些日志会导致排查效率低下。

### 2.1 核心日志：`fsrepsvc.log` 的深度解读

<strong>`fsrepsvc.log`</strong> 是排查同步异常最关键的日志文件，通常位于安装路径下的 `flysync/flysync-replicator/log` 目录中。

*   <strong>记录内容</strong>：断点号（Seqno）、过滤器信息、报错时的具体 SQL 语句、错误原因描述以及当前服务状态。
*   <strong>排查技巧</strong>：由于该文件记录量大，建议从文件末尾向上搜索。重点关注包含 `ERROR`、`Exception` 或 `Failed` 关键字的行。
*   <strong>预期结果</strong>：能清晰看到导致同步中断的具体 SQL 语句和错误码。

### 2.2 辅助日志：`failure_record_file.log` 与 `replicator-user.log` 的局限性

*   <strong>`failure_record_file.log`</strong>：仅记录报错时的序列号（Seqno），用于快速定位出错的数据位置，但<strong>不包含</strong>具体的错误原因或 SQL 语句。
*   <strong>`replicator-user.log`</strong>：仅记录服务状态的变化（如启动、停止、切换），<strong>不记录</strong>业务数据的同步错误。

> <strong>注意</strong>：不要花费时间在 `failure_record_file.log` 中寻找错误原因，那里只有数字。

### 2.3 验证方法：如何通过命令行快速确认当前报错状态

在执行任何配置修改前，先确认当前服务的真实状态。

```bash
# 查看当前服务状态
fsrepctl status
```

<strong>预期结果</strong>：
*   若显示 `state: ERROR` 或 `state: OFFLINE`，说明同步已中断。
*   若显示 `state: ONLINE`，但 `appliedLastSeqno` 不增长，需检查 `appliedLatency` 是否持续增加，这可能意味着同步处于“假死”或极慢状态。

## 3. 获取详细报错：配置调整实操

默认情况下，KFS 在连接数据源失败时会尝试自动重连（默认5次），并在故障恢复后自动继续同步。这会导致错误信息被覆盖，无法看到完整的堆栈。为了获取详细报错，需要临时关闭自动重连。

### 3.1 为什么需要关闭自动重连？

自动重连机制（`replicator.autoRecoveryMaxAttempts`）在遇到瞬时网络抖动或数据库重启时非常有用，但在遇到数据格式错误等持久性问题时，它会不断重试并覆盖日志，使得排查人员无法看到<strong>第一次报错时的完整上下文</strong>。

### 3.2 修改 `static` 配置文件禁用自动重连

⚠️ <strong>警告</strong>：此操作将禁用自动恢复机制。在生产环境长时间运行期间，若发生网络中断，同步任务将不会自动恢复，需人工介入。建议仅在<strong>排查疑难问题时临时使用</strong>，排查完成后务必恢复默认值。

1.  找到 KFS 安装目录下的 `static` 配置文件。
2.  编辑文件，找到 `replicator.autoRecoveryMaxAttempts` 参数。
3.  将其值修改为 `0`。

```ini
# 示例：在 static 文件中修改
replicator.autoRecoveryMaxAttempts=0
```

### 3.3 重启服务与二次验证

修改配置后，必须重启同步服务以生效。

```bash
# 重启 replicator 服务
replicator stop
replicator start
```

<strong>验证方法</strong>：
1.  执行 `fsrepctl status`，确认服务状态变为 `ONLINE`。
2.  观察 `fsrepsvc.log` 的最新输出。
3.  此时若再次发生同步错误，日志中将保留完整的错误堆栈，包括具体的 SQL 语句和错误原因，不再被自动重连日志覆盖。

💡 <strong>建议</strong>：排查完成后，务必将 `replicator.autoRecoveryMaxAttempts` 改回默认值（通常为 5 或根据官方文档配置），以恢复生产环境的自愈能力。

## 4. 常见异常场景与解决方案

### 4.1 网络/数据库瞬断：利用断点续传与自动恢复机制

KFS 支持同步软件故障自动恢复及断点续传。当发生以下情况时，KFS 会自动尝试恢复：
*   同步软件故障恢复后。
*   数据库重启后。
*   数据库主备集群切换后。
*   连接数据源失败时（默认自动重连5次）。

<strong>操作建议</strong>：
若日志显示 `state: ONLINE` 且 `appliedLastSeqno` 正在增长，说明系统正在自动恢复。此时<strong>无需干预</strong>，只需监控恢复进度。若长时间无进展，再按第3节方法关闭自动重连进行排查。

### 4.2 脏数据错误：企业版“跳过错误”功能实操

当遇到无法立即修复的脏数据（如字符集冲突、字段长度超限）导致同步中断时，若业务允许丢失少量数据或跳过特定错误，可使用企业版的高级功能。

*   <strong>跳过错误继续同步</strong>：允许同步引擎忽略当前错误记录，继续处理后续数据。
*   <strong>忽略某个故障且不再提示</strong>：针对特定类型的错误（如特定 SQL 错误码），配置忽略规则，避免重复告警。

<strong>操作步骤</strong>：
1.  在 KFS 管控平台或配置文件中定义过滤规则。
2.  设置 `property=replicator.filter.replicate.do` 以控制同步范围，并结合错误忽略规则。
3.  重启服务使规则生效。

> <strong>注意</strong>：跳过错误会导致源端与目标端数据不一致，请评估业务风险后使用。

### 4.3 告警配置：如何建立同步异常的主动监控体系

虽然具体告警规则的配置因版本和环境而异，但核心逻辑是监控 `fsrepsvc.log` 中的状态变化。

1.  <strong>监控指标</strong>：重点关注 `state: ERROR` 或 `state: OFFLINE`。
2.  <strong>监控工具</strong>：可使用 ELK、Prometheus + Grafana 或简单的 Shell 脚本监控日志文件。
3.  <strong>告警阈值</strong>：建议设置当 `appliedLatency` 超过阈值（如 300秒）且状态非 `ONLINE` 时触发告警。

由于不同环境的告警系统差异较大，<strong>具体告警规则配置建议结合内部运维平台进行定制</strong>，重点确保能第一时间捕获 `fsrepsvc.log` 中的错误关键字。

## 5. 常见问题 (FAQ)

### Q：为什么 `failure_record_file.log` 里只有 seqno 没有错误原因？
A：该文件设计初衷仅用于记录出错的数据位置（序列号），以便后续定位数据行。具体的错误原因、SQL 语句和堆栈信息均记录在 `fsrepsvc.log` 中。

### Q：如何确认 KFS 是否开启了自动重连？
A：检查 `static` 配置文件中的 `replicator.autoRecoveryMaxAttempts` 参数。若值大于 0（如默认值 5），则开启自动重连；若为 0，则关闭。

### Q：数据库主备切换后，同步任务会自动恢复吗？
A：是的。KFS 支持数据库主备集群切换后的断点续传。切换后，KFS 会自动检测新的主库地址并尝试重新连接，恢复同步。

### Q：遇到无法修复的 SQL 错误，如何跳过继续同步？
A：使用企业版的“跳过错误”功能。在配置中设置忽略特定错误类型，或临时关闭自动重连后手动跳过错误记录，再恢复自动重连。

### Q：修改 `static` 配置后，哪些服务需要重启？
A：需要重启 `replicator` 服务。通常执行 `replicator stop` 和 `replicator start` 即可。

## 6. 最佳实践建议

1.  <strong>日志轮转</strong>：定期清理或归档 `fsrepsvc.log`，避免磁盘占满导致服务异常。建议配置 logrotate 策略，保留最近 7 天的日志。
2.  <strong>生产环境谨慎关闭自动重连</strong>：仅在排查疑难问题时临时关闭自动重连。生产环境应保留自动重连机制，以应对常见的网络瞬断。
3.  <strong>利用断点续传特性</strong>：充分利用 KFS 的断点续传能力，减少因基础设施抖动导致的数据不一致风险。在计划内维护（如数据库升级）前，建议先暂停同步任务，维护结束后再启动，以避免复杂的自动恢复过程。
4.  <strong>监控覆盖</strong>：建立对 `appliedLastSeqno` 和 `appliedLatency` 的监控，比单纯监控进程存活状态更能及时发现同步停滞问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
