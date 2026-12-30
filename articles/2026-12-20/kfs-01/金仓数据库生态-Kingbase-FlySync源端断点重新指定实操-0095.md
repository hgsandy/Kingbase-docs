# 金仓数据库生态｜Kingbase FlySync源端断点重新指定实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c463fc5b-fa96-47ef-b9d3-087e3e4f6b54.webp)

本文旨在解决<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>在源端数据库发生重启、主备切换或软件故障后，同步链路中断的问题。通过手动指定特定的断点（Event ID 或 Binlog 偏移量），运维人员可以快速恢复 CDC（变更数据捕获）链路，确保数据不丢失并从指定位置继续同步。

<strong>适用环境</strong>：
- <strong>产品版本</strong>：KFS 企业版（支持断点续传特性）。
- <strong>源端数据库</strong>：多种主流数据库及数据源（如关系型数据库、开源数据库等）。
- <strong>目标端</strong>：KingbaseES 或其他兼容数据库。
- <strong>前置条件</strong>：KFS 服务进程处于 `offline` 或 `stopped` 状态；源端数据库日志文件未被清理，保留有指定的断点位置。

## 环境准备与前置检查

在执行断点重新指定操作前，必须确认当前环境状态，防止因配置错误或日志缺失导致同步失败。

1.  <strong>确认 KFS 服务状态</strong>
    执行以下命令检查目标同步服务的当前状态。若服务处于 `ONLINE` 状态，需先停止服务或确保其处于可重置状态。
    ```bash
    fsrepctl -service <service_name> status
    ```
    <strong>预期结果</strong>：输出中 `state` 字段应显示为 `OFFLINE` 或 `STOPPED`。若显示 `ONLINE`，请谨慎操作，避免并发冲突。

2.  <strong>确认源端日志位置</strong>
    登录源端数据库，查询当前的日志文件及位置。
    - <strong>MySQL</strong>：执行 `SHOW MASTER STATUS;`，记录 `File`（如 `mysql-bin.000016`）和 `Position`（如 `154`）。
    - <strong>SQL Server</strong>：获取从全量备份或日志中转换而来的 `EventID`。

3.  <strong>备份 KUFL 文件</strong>
    KUFL 文件记录了 KFS 的位点信息。建议在执行重置操作前，备份 `install-directory` 下的 KUFL 相关文件，以防操作失误导致配置丢失。

## 源端断点重新指定实操

KFS 通过 `fsrepctl` 命令配合 `-from-event` 参数，在源端重置后手动指定断点启动同步。不同源数据库的参数格式存在差异，请严格遵循以下格式。

### MySQL 源端断点指定

对于 MySQL 源端，断点参数格式严格为 `binlog文件名:偏移量`。

<strong>步骤 1：获取 Binlog 位置</strong>
在 MySQL 客户端执行：
```sql
SHOW MASTER STATUS;
```
假设输出如下：
```text
File: mysql-bin.000016
Position: 154
```

<strong>步骤 2：执行在线启动命令</strong>
在 KFS 服务器执行以下命令，指定断点启动同步服务：
```bash
fsrepctl -service my_mysql_service online -from-event mysql-bin.000016:154
```
<strong>注意</strong>：
- `<service_name>` 需替换为实际的服务名。
- 参数值必须严格遵循 `文件名:偏移量` 格式，中间无空格。
- 偏移量为字节数，非行数。

### SQL Server 源端断点指定

对于 SQL Server 源端，参数值为从全量备份转换而来的 `EventID`。

<strong>步骤 1：获取 EventID</strong>
根据源端数据库的备份策略或日志分析工具，获取对应的 `EventID`。该 ID 通常为一串数字或特定标识符。

<strong>步骤 2：执行在线启动命令</strong>
```bash
fsrepctl -service my_sqlsrv_service online -from-event <event_id>
```
<strong>注意</strong>：
- `<event_id>` 的具体格式取决于源端转换工具生成的标识。
- 确保该 EventID 在源端日志中有效，未被清理。

## 验证与故障排查

命令执行后，需通过多种方式验证同步链路是否成功恢复，并处理可能出现的异常。

### 同步链路验证方法

1.  <strong>检查进程状态</strong>
    执行状态查询命令：
    ```bash
    fsrepctl -service <service_name> status
    ```
    <strong>预期结果</strong>：`state` 字段变为 `ONLINE`。同时观察 `appliedLastSeqno` 是否开始增长，`appliedLatency` 是否逐渐减小，表明正在追赶数据。

2.  <strong>检查目标端数据</strong>
    查询目标表，确认最新数据的时间戳与断点位置后的数据一致。例如，若断点位置为 `154`，则目标表应包含从该位置开始的所有变更。

3.  <strong>日志验证</strong>
    查看 KFS 日志文件（如 `fsrepsvc.log` 或 `replicator-user.log`），搜索关键字 `started from event` 或 `binlog position`，确认加载了正确的断点。

### 常见异常处理

<strong>问题 1：指定的 Event ID/Binlog 位置已过期（File not found/Position not found）</strong>
- <strong>现象</strong>：命令执行失败，报错提示文件不存在或位置无效。
- <strong>原因</strong>：源端数据库清理了历史日志，或主备切换后日志序列重置。
- <strong>解决方案</strong>：
    1. 重新进行全量数据同步（需结合 KFS 的全量同步工具）。
    2. 若配置了 HA，可调整 `repl_auto_recovery_max_attempts` 等参数，尝试更自动化的恢复策略。

<strong>问题 2：KUFL 文件损坏或缺失</strong>
- <strong>现象</strong>：KFS 无法读取断点信息，服务启动失败。
- <strong>解决方案</strong>：从备份恢复 KUFL 文件，或重新初始化同步任务。

<strong>问题 3：同步延迟过大</strong>
- <strong>现象</strong>：服务上线后，`appliedLatency` 持续高位不降。
- <strong>原因</strong>：指定的断点过旧，KFS 需重放大量变更。
- <strong>解决方案</strong>：评估是否重新进行全量同步，或优化网络带宽与源端性能。

## 常见问题 (FAQ)

### Q：KFS支持哪些源数据库的断点续传？
A：主要支持 MySQL、SQL Server、KingbaseES 等多种主流数据库及数据源。具体参数格式见上述实操部分。其他源库需参考官方技术资料获取具体参数说明。

### Q：断点续传是自动的还是手动的？
A：KFS 企业版支持自动恢复机制（通过 HA 配置，如 `repl_auto_recovery_max_attempts`）。但在数据库重启或主备切换等场景下，若自动恢复失败或需要精确控制，需手动执行 `online -from-event` 命令。

### Q：如果指定的断点太旧，会导致同步延迟过大吗？
A：会。KFS 会尝试重放从断点到当前的所有变更。若延迟过大，建议评估是否重新进行全量同步。

### Q：MySQL的偏移量是指字节数还是行数？
A：是字节偏移量（Position），即 binlog 文件中的字节位置。

### Q：操作前必须停止KFS服务吗？
A：是的，执行 `online` 命令前，捕获进程必须处于 `offline` 状态，否则命令将失败或产生不可预知后果。

## 最佳实践

💡 <strong>定期备份 KUFL</strong>：断点信息存储在 KUFL 文件中，务必将其纳入备份策略，防止因磁盘故障导致位点信息丢失。

💡 <strong>监控日志清理</strong>：对于 MySQL，需确保 `expire_logs_days` 设置合理，避免 KFS 读取日志时文件已被清理。建议在源端设置较长的日志保留时间，或在 KFS 端监控日志可用性。

💡 <strong>主备切换预案</strong>：在主备切换后，先检查源端 binlog 位置，再执行 KFS 断点指定，避免盲目启动导致同步错位或数据不一致。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
