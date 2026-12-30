# 金仓数据库生态｜Oracle源端故障恢复演练：Kingbase FlySync停机回退与恢复实操

![文章示意图](https://ewidget.top/media/90a6c5abdf6d9fc4dbf9c7d6.png)

本指南面向已采购电科金仓异构数据同步软件[Kingbase](https://bbs.kingbase.com.cn/knowledge/kes/备份与恢复/逻辑备份恢复/导入/Kingbase逻辑备份与恢复标准化实施文档) FlySync（简称KFS）的DBA和运维工程师。在Oracle源端发生服务器宕机、数据库崩溃或网络中断时，运维人员需依据故障严重程度判断是否触发“停机回退”。标准恢复流程包括：暂停同步 -> 诊断并修复Oracle源端 -> 验证源端数据一致性 -> 重启KFS捕获进程 -> 验证同步链路。KFS具备强大的容错能力，支持断点续传和自动重连，确保在复杂故障下数据不丢失且业务快速恢复。

## 恢复演练操作卡：触发条件与回退次序

### 1.1 停止变更并回退的触发条件

在生产环境中，并非所有故障都需要立即执行停机回退。KFS通过HA机制和自动重连处理瞬时故障。但当故障导致<strong>源端数据逻辑不一致</strong>（如部分写入成功但日志损坏）或<strong>故障原因不明且持续超过SLA规定的最大恢复时间</strong>时，必须停止变更并回退。

<strong>触发回退的关键阈值参考：</strong>
- <strong>数据一致性风险</strong>：若Oracle源端出现严重错误，且无法在5分钟内自动恢复，为防止脏数据同步至目标端，需立即暂停同步。
- <strong>时间容忍度</strong>：若源端不可用时间超过业务容忍阈值（如30分钟），且KFS自动重连失败，需人工介入回退。
- <strong>日志损坏</strong>：若捕获进程无法解析Redo/Archive日志，导致位点停滞，需停止同步并修复源端。

⚠️ <strong>警告</strong>：在回退过程中，严禁直接删除目标端数据。回退的核心是“暂停同步、修复源端、验证一致性、重启同步”，而非数据清除。

### 1.2 故障恢复标准次序（Stop-Check-Fix-Resume）

恢复操作必须遵循严格次序，避免二次故障：

1. <strong>Stop（暂停）</strong>：立即停止KFS捕获进程（Extractor），防止错误数据同步。
2. <strong>Check（诊断）</strong>：确认Oracle源端故障类型（网络、实例、日志）。
3. <strong>Fix（修复）</strong>：执行源端修复操作（如重启实例、切换日志、修复网络）。
4. <strong>Resume（恢复）</strong>：验证源端状态后，重启KFS进程，从断点续传。

<strong>核验责任界定：</strong>
- <strong>DBA</strong>：负责Oracle源端状态确认及数据一致性校验。
- <strong>KFS运维</strong>：负责KFS进程状态监控及同步链路验证。

## Oracle源端故障恢复实操步骤

### 2.1 输入：故障诊断与资源准备

在启动恢复流程前，需准备以下输入信息：
- <strong>故障报告</strong>：记录故障发生时间、错误代码（如ORA-错误号）。
- <strong>源端备份</strong>：确保Oracle源端有最近的RMAN备份或控制文件备份。
- <strong>KFS配置</strong>：备份当前的`flysync.ini`配置文件，特别是`replicator.filter.replicate.do`等同步范围参数。

<strong>诊断步骤：</strong>
1. 检查Oracle源端监听状态：`lsnrctl status`。
2. 检查数据库实例状态：`sqlplus / as sysdba` 执行 `SELECT status FROM v$instance;`。
3. 检查KFS捕获进程日志：查看`fsrepsvc.log`中是否有连接超时或解析错误。

### 2.2 步骤：KFS进程暂停与源端修复

<strong>步骤1：暂停KFS同步</strong>
使用`fsrepctl`命令停止捕获进程，确保不再读取源端日志。
```bash
# 停止名为mysql_master的捕获进程（根据实际服务名调整）
fsrepctl stop mysql_master
```
<strong>预期结果</strong>：进程状态变为`STOPPED`，日志中显示“Process stopped gracefully”。

<strong>步骤2：修复Oracle源端</strong>
根据诊断结果执行修复。例如，若为实例宕机：
```bash
# 启动Oracle实例（示例命令，具体依环境而定）
srvctl start database -d ORCL
```
若为日志损坏，需执行日志切换或恢复操作。

⚠️ <strong>警告</strong>：修复过程中，严禁修改Oracle的SCN（System Change Number）或执行不兼容的DDL操作，否则会导致KFS同步位点错乱。

### 2.3 输出：源端状态恢复与KFS重启

<strong>步骤3：验证源端状态</strong>
确认Oracle实例状态为`OPEN`，且可正常读写。
```sql
SELECT open_mode FROM v$database;
-- 预期输出：READ WRITE
```

<strong>步骤4：重启KFS捕获进程</strong>
使用`replicator start`命令重启进程，KFS会自动从最后记录的SCN位置继续读取（断点续传）。
```bash
replicator start mysql_master
```
<strong>预期结果</strong>：进程状态变为`ONLINE`，日志中显示“Resuming from SCN: xxxxxxx”。

<strong>验证方法</strong>：
执行`fsrepctl services`，确认`state: ONLINE`，且`appliedLastSeqno`持续增长。

## 恢复确认与数据一致性核验

### 3.1 核验责任与检查点

恢复完成后，必须进行严格的数据一致性核验，确保无数据丢失或重复。

<strong>核验检查点清单：</strong>
1. <strong>源端SCN检查</strong>：获取Oracle当前最新SCN。
   ```sql
   SELECT CURRENT_SCN FROM v$database;
   ```
2. <strong>KFS捕获位点检查</strong>：检查KFS捕获进程最后读取的SCN。
   - 查看日志或监控界面，确认`last_applied_scn`与源端SCN差距在可接受范围内（如<1000）。
3. <strong>目标端数据抽样</strong>：在目标端抽取最近时间窗口的数据，与源端比对。
   - 检查记录数、关键字段值是否一致。

<strong>责任分工：</strong>
- <strong>DBA</strong>：执行源端SCN查询及目标端数据抽样，签署一致性确认单。
- <strong>KFS运维</strong>：确认KFS进程`appliedLatency`低于阈值（如<5秒），签署链路恢复确认单。

### 3.2 同步链路验证方法（SCN比对与数据抽样）

<strong>SCN比对法：</strong>
若源端SCN为`1000000`，KFS捕获位点为`999990`，则差距为10。若业务允许，可接受；若差距过大，需排查KFS是否漏读日志。

<strong>数据抽样法：</strong>
在源端和目标端分别执行以下SQL，比对结果：
```sql
-- 源端
SELECT COUNT(*) FROM target_table WHERE create_time > SYSDATE - 1/24;
-- 目标端（需根据映射规则调整表名）
SELECT COUNT(*) FROM mapped_table WHERE create_time > SYSDATE - 1/24;
```
<strong>预期结果</strong>：两表计数一致，且关键字段值匹配。

💡 <strong>建议</strong>：对于核心业务表，建议启用KFS的<strong>校验服务</strong>（默认端口8091），定期执行全量或增量校验，自动发现数据不一致项。

## 最佳实践与常见问题

### 4.1 利用KFS容错特性减少人工干预

KFS企业版支持<strong>大事务分片同步</strong>和<strong>长事务同步</strong>，在故障恢复后，KFS会重新解析未提交的事务日志，确保事务原子性。建议在生产环境中启用以下配置：

1. <strong>启用断点续传</strong>：确保`flysync.ini`中`repl_auto_recovery_max_attempts`设置为较大值（如30），`repl_auto_recovery_delay_interval`设置为60s，以应对瞬时故障。
2. <strong>配置HA集群</strong>：部署至少2台KFS节点，利用热备份自动接管功能，实现故障无感切换。
3. <strong>监控位点增长</strong>：配置监控告警，当`appliedLastSeqno`停滞超过5分钟时，立即通知运维人员。

### 4.2 常见问题快速排查

<strong>Q: Oracle源端宕机后，KFS会自动停止同步吗？</strong>
A: KFS捕获进程在检测到连接失败后，会进入重试状态。如果配置了自动重连，它会尝试恢复连接；如果源端长时间不可用，需人工介入检查并手动重启捕获进程，或依赖HA架构中的备用实例接管。

<strong>Q: 故障恢复后，如何确认KFS没有遗漏数据？</strong>
A: 通过比对Oracle源端的当前SCN与KFS捕获进程最后读取的SCN。如果KFS支持断点续传，它将从中断前的SCN继续读取，确保不遗漏。同时，检查目标端最近时间窗口的数据增量是否与源端一致。

<strong>Q: 什么情况下必须执行“停机回退”而不是自动恢复？</strong>
A: 当故障导致源端数据逻辑不一致（如部分写入成功但日志损坏）、或者故障原因不明且持续超过SLA规定的最大恢复时间（如30分钟）时，应停止同步，避免将错误数据同步到目标端，待源端完全修复并验证一致性后再恢复。

<strong>Q: KFS恢复同步时，如何处理大事务或长事务？</strong>
A: KFS企业版支持大事务分片同步和长事务同步。在故障恢复后，KFS会重新解析未提交的事务日志。如果事务跨越故障时间点，KFS会确保事务的原子性，要么全部提交同步，要么全部回滚（在源端已回滚的情况下），不会造成数据分裂。

<strong>Q: 恢复演练中，谁负责验证源端数据一致性，谁负责验证同步链路？</strong>
A: 通常由数据库管理员（DBA）负责验证Oracle源端的数据一致性和完整性；由KFS运维工程师负责验证KFS进程的日志状态、捕获位点以及目标端数据的接收情况。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
