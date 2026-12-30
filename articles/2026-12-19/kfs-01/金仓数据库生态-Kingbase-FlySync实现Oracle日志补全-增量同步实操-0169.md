# 金仓数据库生态｜Kingbase FlySync实现Oracle日志补全：增量同步实操

本文档旨在指导运维工程师在已部署电科金仓异构数据同步软件[Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的环境中，配置针对Oracle数据源的增量同步任务。适用场景包括Oracle作为源端或目标端进行实时增量数据同步、数据迁移或故障时的数据补全。KFS基于增量日志解析技术和数据库物理日志解析技术，原生支持Oracle Redo日志解析，能够实现异构数据源之间大规模增量数据的任意方向流转和实时同步。通过配置KFS的捕获进程和投递进程，结合Oracle的无侵入式远程日志解析能力，可有效实现数据增量同步及断点续传（日志补全）。

## 环境准备

在开始配置之前，必须确保Oracle数据库和KFS运行环境满足前置条件。

1.  <strong>系统要求</strong>：确认KFS运行在兼容的Linux或Windows操作系统上。
2.  <strong>依赖项</strong>：安装JDK（版本需匹配KFS要求）及Oracle客户端驱动。
3.  <strong>前置检查清单</strong>：
    *   <strong>归档模式</strong>：Oracle数据库必须开启归档模式（Archive Log Mode），确保Redo日志可持久化。
    *   <strong>附加日志</strong>：开启附加日志（Supplemental Logging）或保证日志完整性，以支持KFS解析变更数据。
    *   <strong>网络连通性</strong>：测试KFS服务器与Oracle数据库之间的网络连通性。
    *   <strong>用户权限</strong>：创建具备读取Redo日志或LogMiner权限的用户。

> <strong>⚠️ 警告</strong>：若未开启归档模式或附加日志，KFS将无法捕获增量数据，导致同步中断或数据不一致。

## 安装部署

按照标准链路完成KFS的安装与初始化。

1.  <strong>解压安装包</strong>：将KFS安装包解压至指定目录。
2.  <strong>编写配置</strong>：在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3.  <strong>校验配置</strong>：执行 `fspm validate`（整行不带参数）校验 `flysync.ini` 语法。
4.  <strong>安装服务</strong>：执行 `fspm install` 安装KFS服务。
5.  <strong>部署License</strong>：复制 `license.dat` 到 `install-directory`。
6.  <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。
7.  <strong>验证状态</strong>：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 检查状态，预期看到 `state: ONLINE`。

预期结果：KFS管理控制台可正常访问，服务进程运行正常，日志文件 `fsrepsvc.log` 无报错。

## 配置步骤

### 数据源配置

定义Oracle源端连接信息。在 `flysync.ini` 中配置数据源类型及连接参数。

```ini
[oracle_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
enable-heterogeneous-master=true
```

*   <strong>日志解析模式</strong>：支持本地解析与无侵入式远程日志解析。配置 `datasource-type=oracle` 后，KFS自动适配Oracle Redo日志解析逻辑。

### 同步任务配置

创建捕获进程（Extract）和投递进程（Replicat）。

1.  <strong>捕获进程</strong>：指定需要同步的Schema、表或全库。
2.  <strong>增量策略</strong>：启用“增量日志解析”选项，KFS默认基于物理日志解析技术进行增量同步。
3.  <strong>投递进程</strong>：配置目标端写入策略，确保数据准确写入异构目标库。

关键参数说明：
*   `property=replicator.filter.replicate.do`：控制同步对象范围，如 `property=replicator.filter.replicate.do=flysync.*`。
svc-extractor-filters=replicate
*   `repl_auto_recovery_max_attempts`：自动恢复最大尝试次数，默认示例值为30。
*   `repl_auto_recovery_delay_interval`：自动恢复延迟间隔，默认示例值为60s。
*   `repl_auto_recovery_reset_interval`：自动恢复重置间隔，默认示例值为300s。

> <strong>💡 建议</strong>：在 `flysync.ini` 中明确配置 `repl_auto_recovery_*` 参数，以确保在短暂网络抖动或数据库重启后，KFS能自动重试并恢复同步，减少人工干预。

### 验证配置

保存配置并应用，检查配置语法错误。执行 `fspm validate` 确保无报错。

## 验证测试

### 链路连通性验证

测试KFS到Oracle的日志读取连接。查看KFS控制台或日志，确认能成功连接Oracle并读取Redo日志头信息。

### 增量同步验证

1.  在Oracle源端执行DML操作（Insert/Update/Delete）。
2.  观察目标端数据是否实时同步。
3.  通过 `fsrepctl` 查看 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围。

预期结果：目标端数据与源端保持一致，延迟为秒级或亚秒级。

### 日志补全（断点续传）验证

1.  <strong>模拟中断</strong>：停止KFS同步进程。
2.  <strong>产生数据</strong>：在Oracle端产生新数据，确保Oracle归档日志未被删除。
3.  <strong>重启进程</strong>：重启KFS进程。
4.  <strong>验证补全</strong>：观察KFS是否自动读取停止期间的Redo日志并补全数据。

预期结果：重启后，KFS从检查点（Checkpoint）继续读取，`appliedLastSeqno` 连续增长，无数据丢失。

### 监控检查

通过KFS控制台查看同步任务的实时状态、延迟时间、已解析的日志序列号（Log Sequence Number）及错误信息。日志文件 `replicator-user.log` 和 `failure_record_file.log` 可用于详细排查。

## 常见问题

### Q: KFS支持哪些版本的Oracle数据库进行增量同步？

A: KFS支持主流Oracle版本的增量同步，具体兼容性需参考官方版本矩阵，并确保Oracle数据库开启了必要的日志模式。

### Q: 如果KFS同步进程意外停止，如何确保数据不丢失？

A: KFS支持断点续传。重启进程后，KFS会根据检查点自动读取Oracle Redo日志中遗漏的部分，实现数据补全。需确保Oracle归档日志在KFS读取前未被删除。

### Q: 配置Oracle增量同步时，是否需要修改Oracle数据库参数？

A: 需要。必须确保Oracle数据库处于归档模式，并根据KFS要求开启附加日志或保证日志完整性，以支持LogMiner或类似技术解析Redo日志。

### Q: KFS的增量同步延迟一般是多少？

A: 延迟取决于网络带宽、数据量、数据库负载及KFS配置。在正常配置下，可实现秒级甚至亚秒级延迟。具体数值需在实际环境中压测得出。

### Q: 如何监控KFS对Oracle日志的解析状态？

A: 可通过KFS管理控制台查看同步任务的实时状态、延迟时间、已解析的日志序列号及错误信息。也可查看KFS服务端的日志文件获取详细解析过程。

## 最佳实践

### 日志管理

定期清理归档日志前，确保KFS已读取完毕。建议在KFS配置中设置合理的保留策略，或监控KFS的日志读取进度，避免归档日志被提前删除导致同步中断。

### 性能优化

根据数据量调整并行线程数和缓冲区大小。对于大规模增量数据同步，可适当增加并行处理线程数以提升吞吐量。

### 高可用配置

配置KFS主备切换，确保同步链路高可用。在HA集群中，至少保证2台机器加1个虚拟节点，未达到半数节点在线时HA不会选主，需提前规划节点数量。

### 监控告警

设置同步延迟和错误率的告警阈值。重点关注 `appliedLatency` 和 `state` 状态，一旦检测到 `OFFLINE` 或 `ERROR` 状态，立即介入排查。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
