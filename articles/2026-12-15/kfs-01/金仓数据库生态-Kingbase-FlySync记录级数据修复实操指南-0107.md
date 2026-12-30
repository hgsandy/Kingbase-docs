# 金仓数据库生态｜Kingbase FlySync记录级数据修复实操指南

本文档面向已采购并部署<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，旨在提供一套可立即执行的记录级数据修复指南。KFS作为独立于数据库运行的数据同步软件，在保障异构数据实时同步的同时，内置了强大的[数据一致性校验](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/Mon_Mgmt/)与修复引擎。

本指南将详细演示如何利用KFS的命令行工具，从启动一致性比对、识别记录级差异，到执行手动或自动修复，最终验证数据一致性。通过基于数据库快照的比对机制，确保修复过程<strong>不产生数据冲突</strong>，并支持在业务低峰期通过延迟执行策略平衡性能与时效性。

## 1. 操作目标与环境准备

### 1.1 操作目标
本操作旨在解决异构数据同步链路中因源端异常、网络抖动或逻辑错误导致的数据不一致问题。通过KFS提供的记录级修复能力，实现对单条、多条或整表数据的精准校正，确保目标端数据与源端保持最终一致性。

### 1.2 适用版本与环境要求
- <strong>适用环境</strong>：已部署KFS的Linux服务器，具备root或KFS安装用户权限。
- <strong>环境要求</strong>：
  - 源端与目标端数据库网络互通。
  - KFS服务进程（Replicator）处于正常运行状态。
  - 具备KFS命令行工具执行权限。

### 1.3 前置检查清单
在执行修复前，请确认以下事项：
1. <strong>服务状态</strong>：确认KFS核心服务在线。
   ```bash
   fsrepctl services
   ```
   <strong>预期结果</strong>：所有关键服务状态显示为 `state: ONLINE`。
2. <strong>权限检查</strong>：确保执行用户拥有KFS安装目录及日志目录的读写权限。
3. <strong>备份确认</strong>：虽然KFS基于快照比对，但<strong>⚠️警告</strong>：在执行大规模整表修复前，建议对目标端关键表进行快照备份，以防极端情况下的数据回滚需求。

## 2. 数据一致性校验（修复前奏）

在修复之前，必须通过一致性校验明确差异范围。KFS支持库级、模式级、表级及数据级（记录级）的多层级校验。

### 2.1 启动一致性比对任务
使用KFS提供的命令行工具启动比对任务。通常需指定源端连接信息、目标端连接信息以及校验范围。

```bash
# 示例：启动全库一致性校验
kfs-replicator validate --source-db-config=/path/to/source.conf \
                        --target-db-config=/path/to/target.conf \
                        --scope=full \
                        --output=/var/log/kfs/compare_report_$(date +%F).log
```

<strong>预期结果</strong>：工具开始读取源端和目标端的数据库快照，并在后台生成比对任务ID。

### 2.2 查看校验报告与差异分析
校验完成后，查看生成的报告以定位差异记录。KFS的校验引擎会识别出源端与目标端在记录层面的不一致，包括新增、删除和更新差异。

```bash
# 查看最新校验报告摘要
tail -n 100 /var/log/kfs/compare_report_$(date +%F).log | grep -E "DIFF|SUMMARY"
```

<strong>预期结果</strong>：日志中应包含差异统计信息，例如：
- `Total Records Checked: 1000000`
- `Differences Found: 5`
- `Type: UPDATE/INSERT/DELETE`

<strong>验证方法</strong>：确认差异数量不为0，且差异类型符合预期（如预期的业务更新未同步到位）。

## 3. 记录级数据修复实操

KFS支持<strong>手动</strong>和<strong>自动</strong>两种修复模式，支持单记录、多记录、整表及多表差异修复。

### 3.1 手动修复：单记录/多记录修正
当差异集中在少量特定记录时，推荐使用手动修复模式。您可以指定具体的表名和过滤条件（如主键ID），工具将生成仅包含这些记录的Update/Insert语句。

```bash
# 示例：手动修复指定表中的特定记录
kfs-replicator repair --mode=manual \
                      --table=schema_name.table_name \
                      --filter="id IN (1001, 1002, 1003)" \
                      --action=update \
                      --dry-run=false
```

<strong>预期结果</strong>：工具解析差异记录，向目标端发送修正指令。
<strong>验证方法</strong>：检查目标端数据库，确认指定ID的记录数据已与源端一致。

### 3.2 批量修复：整表/多表差异同步
对于大规模数据不一致，可使用批量修复模式。KFS支持基于快照的整表差异同步，<strong>修复时不会产生数据冲突</strong>，因为比对过程基于只读快照，不影响业务读写。

```bash
# 示例：批量修复指定表的差异数据
kfs-replicator repair --mode=batch \
                      --table=schema_name.table_name \
                      --conflict-resolution=overwrite \
                      --parallel=4
```

<strong>预期结果</strong>：系统自动提取差异数据块，批量执行Update或Insert操作。
<strong>验证方法</strong>：观察日志中`appliedLastSeqno`的增长，确认差异记录已被应用。

### 3.3 自动修复：配置全自动一致性任务
对于高频同步场景，可配置自动修复任务，让KFS在检测到差异时自动触发修复逻辑。

```bash
# 配置自动修复策略
kfs-replicator config set auto.repair.enabled=true
kfs-replicator config set auto.repair.check_interval=300
```

<strong>预期结果</strong>：KFS定时执行校验，发现差异自动触发修复流程，无需人工干预。

## 4. 高级配置与风险控制

### 4.1 修复策略：延迟执行与累计差异
为避免修复操作占用过多系统资源影响业务同步，KFS支持<strong>数据修复周期设计</strong>。您可以设置修复任务在业务低峰期执行，或累计一定数量的差异后统一执行。

```bash
# 设置延迟执行策略
kfs-replicator config set repair.schedule.cron="0 2 * * *"
# 设置累计差异阈值后执行
kfs-replicator config set repair.trigger.threshold=1000
```

<strong>💡 建议</strong>：在生产环境中，建议将修复任务安排在凌晨业务低谷期，并设置合理的累计阈值，以平衡数据一致性与系统性能。

### 4.2 异常处理：跳过错误与自动重试
在修复过程中，若遇到主键冲突或约束错误，KFS支持配置跳过错误并继续执行，同时支持自动重试机制。

```bash
# 配置自动重试参数
kfs-replicator config set repair.retry.repl_auto_recovery_max_attempts=3
kfs-replicator config set repair.retry.repl_auto_recovery_delay_interval=10s
# 配置跳过不可修复的错误
kfs-replicator config set repair.error.policy=skip
```

<strong>预期结果</strong>：当修复遇到不可逆错误时，任务跳过该记录并记录日志，同时尝试重新执行后续任务。

### 4.3 资源消耗与性能影响评估
基于数据库快照的比对机制确保了修复操作<strong>不阻塞同步进程</strong>。快照比对仅在内存和CPU层面产生轻微开销，不会锁定业务表，因此<strong>不影响正常CDC同步性能</strong>。

<strong>验证方法</strong>：在执行修复期间，监控源端和目标端的同步延迟（`appliedLatency`）。若延迟未出现显著尖峰，说明修复资源隔离有效。

## 5. 验证与监控

### 5.1 验证修复结果
修复完成后，必须再次执行一致性校验以验证结果。

```bash
# 执行最终一致性校验
kfs-replicator validate --scope=table \
                        --table=schema_name.table_name \
                        --verify-only=true
```

<strong>预期结果</strong>：报告应显示 `Differences Found: 0`，表明数据已完全一致。

### 5.2 监控告警集成
KFS支持将校验与修复状态集成到外部监控系统。运维人员可通过监控大盘观察 `state: ONLINE` 状态及差异数量趋势。

<strong>💡 建议</strong>：配置监控告警阈值，当 `Differences Found` 超过设定值时，通过邮件或短信通知DBA，以便及时介入手动修复或排查同步链路故障。

## 6. 常见问题 (FAQ)

### Q：执行记录级修复时，同步进程会被阻塞吗？
A：不会。KFS基于数据库快照进行比对，修复操作独立于实时同步链路，不会产生数据冲突，不影响正常CDC同步性能。

### Q：如果我只想修复某一张表中的几条特定记录，该如何操作？
A：使用KFS命令行工具的“手动修复”模式，指定源端和目标端的表名，并通过过滤条件指定特定记录（如主键或唯一索引），工具将生成仅包含这些记录的Update/Insert语句进行修复。

### Q：修复任务执行失败（如网络中断）会自动重试吗？
A：支持。KFS支持配置“自动修复校验失败的任务”，可根据策略设置重试次数和间隔。

### Q：如何避免在业务高峰期执行大规模数据修复影响性能？
A：利用“数据修复周期设计”功能，设置为“延迟执行”或“累计差异后执行”，将修复任务安排在低峰期批量处理。

### Q：记录级修复是否支持双向同步场景？
A：支持。KFS支持异构数据同步的双向模式，记录级修复可针对任意方向的数据链路进行差异校正，但需确保修复逻辑不会引发循环冲突（通常基于快照比对可避免）。

## 7. 最佳实践建议

<strong>💡 建议</strong>：
1. <strong>定期校验</strong>：不要等到发现数据错误才进行校验，建议配置定时自动校验任务，实现数据一致性的“早发现、早修复”。
2. <strong>小步快跑</strong>：对于大规模数据不一致，优先采用“累计差异后执行”策略，避免单次修复任务过大导致数据库IO瓶颈。
3. <strong>日志审计</strong>：定期归档 `fsrepsvc.log` 和校验报告，便于后续追溯数据不一致的根本原因（是源端业务问题还是同步链路问题）。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
