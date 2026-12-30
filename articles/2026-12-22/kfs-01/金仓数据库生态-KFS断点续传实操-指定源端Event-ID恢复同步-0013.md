# 金仓数据库生态｜KFS断点续传实操：指定源端Event ID恢复同步

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。当同步链路因网络抖动、KFS服务重启或源端数据库维护而中断时，通过指定具体的断点（Event ID 或 Binlog 偏移量）进行恢复，是避免全量重同步、节省带宽与计算资源的关键手段。

<strong>操作目标</strong>：掌握使用 `fsrepctl` 命令指定源端断点以恢复增量同步的方法。
<strong>适用环境</strong>：KFS 运行在 Linux 环境下，源端为多种主流数据库及数据源。

## 环境准备与前置检查

在执行断点恢复操作前，必须确保源端数据状态与 KFS 服务状态符合恢复条件。错误的状态检查可能导致同步错位或数据丢失。

### 源端数据恢复确认

断点续传的前提是<strong>源端数据库的数据必须已经恢复到目标断点之前</strong>。KFS 仅负责捕获并传输变更，不负责修复源端数据本身。如果源端因故障丢失了部分数据，需先通过数据库原生工具（如备份恢复、主从切换）将源端数据回退或修复到指定断点时刻的状态。

### KFS服务状态检查

在指定断点前，KFS 的同步服务必须处于离线（OFFLINE）状态。如果服务仍在运行，直接修改配置或执行恢复命令可能导致服务冲突或状态异常。

<strong>预期结果</strong>：确认 KFS 同步服务当前状态为 `OFFLINE` 或 `ERROR`，且无正在进行的同步任务。

<strong>验证方法</strong>：
使用 `fsrepctl` 查看服务状态。

```bash
# 查看指定服务的状态
fsrepctl -service <service_name> status
```

<strong>预期输出</strong>：
```text
state: OFFLINE
```
若输出为 `ONLINE`，请先执行 `fsrepctl -service <service_name> offline` 将其下线。

## 安装与配置断点续传

KFS 支持通过 `fsrepctl online` 命令配合 `-from-event` 参数来指定恢复的起始点。不同源端数据库的断点标识格式不同，请根据实际源端类型选择对应命令。

### MySQL源端：指定Binlog偏移量

对于 MySQL 源端，断点由二进制日志文件名（Binlog File）和偏移量（Offset）组成。你需要从 MySQL 源端获取故障发生前或目标恢复点的 `Binlog` 文件名及对应的 `Position` 值。

<strong>预期结果</strong>：KFS 服务从指定的 Binlog 文件和偏移量位置开始重新捕获增量数据。

<strong>操作步骤</strong>：
1. 登录 MySQL 源端，确认目标恢复点的 Binlog 文件名和偏移量。
2. 在 KFS 服务器执行在线恢复命令。

```bash
# 指定 MySQL 源端的断点
# 格式：fsrepctl -service <服务名> online -from-event <binlog文件名>:<偏移量>
fsrepctl -service mysql_master online -from-event mysql-bin.000016:154
```

> <strong>注意</strong>：`mysql-bin.000016:154` 仅为示例，请替换为实际获取的 Binlog 文件名和偏移量。

### SQL Server源端：指定Event ID

对于 SQL Server 源端，断点标识为 `Event ID`。该 ID 通常在数据库备份转换或日志捕获初始化时生成。你需要从 KFS 日志或源端备份元数据中获取该 `Event ID`。

<strong>预期结果</strong>：KFS 服务从指定的 Event ID 开始重新捕获增量数据。

<strong>操作步骤</strong>：
1. 获取 SQL Server 源端的 Event ID。
2. 在 KFS 服务器执行在线恢复命令。

```bash
# 指定 SQL Server 源端的断点
# 格式：fsrepctl -service <服务名> online -from-event <eventID>
fsrepctl -service sqlserver_master online -from-event 00000015:00000000:0001
```

> <strong>注意</strong>：`${eventID}` 需替换为实际获取的唯一事件标识符。

### Oracle/PostgreSQL源端：通用断点指定逻辑

对于 Oracle 或 PostgreSQL 等其他源端，KFS 同样支持断点续传，但具体的断点标识格式（如 Oracle 的 SCN 号或 PostgreSQL 的 LSN）需结合具体版本和源端配置确认。

<strong>预期结果</strong>：KFS 服务从指定的逻辑位置（如 SCN 或 LSN）开始恢复同步。

<strong>操作步骤</strong>：
1. 确认源端支持断点续传及具体标识格式。
2. 执行对应的在线恢复命令（参数格式需参照对应源端的官方文档）。

```bash
# 示例：Oracle 源端可能使用 SCN 号
# fsrepctl -service oracle_master online -from-event <SCN号>
```

> <strong>警告</strong>：切勿在源端数据未恢复到目标断点前执行此操作，否则会导致数据不一致。

## 验证测试

断点恢复后，必须验证同步链路是否连通以及数据是否开始正常流转。

### 同步链路连通性验证

<strong>预期结果</strong>：服务状态变为 `ONLINE`，且应用序列号（appliedLastSeqno）持续增长。

<strong>验证方法</strong>：
再次检查服务状态，并观察日志输出。

```bash
# 检查服务状态
fsrepctl -service <service_name> status
```

<strong>预期输出</strong>：
```text
state: ONLINE
appliedLastSeqno: <当前序列号>
appliedLatency: <延迟时间>
```
若状态仍为 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 或 `replicator-user.log` 中的错误信息，确认断点是否有效或源端连接是否正常。

### 数据一致性校验

在同步运行一段时间后，建议对目标端数据进行抽样校验，确保断点续传后的数据与源端一致。

<strong>预期结果</strong>：目标端数据与源端数据在断点之后保持一致。

<strong>验证方法</strong>：
使用 KFS 内置的校验工具或第三方工具进行数据比对。

```bash
# 启动校验任务（示例命令，具体参数依版本而定）
fsrepctl -service <service_name> validate
```

## 常见问题

### Q：如何获取MySQL源端当前最新的Binlog文件名和偏移量？
A：登录 MySQL 源端，执行 `SHOW MASTER STATUS;` 命令即可查看当前正在写入的 Binlog 文件名和偏移量。若需历史断点，需从备份元数据或监控系统中获取。

### Q：SQL Server源端的Event ID在哪里查看？
A：Event ID 通常在 KFS 初始化捕获或数据库备份转换时生成。可查看 KFS 的 `fsrepsvc.log` 日志文件，或在源端数据库的备份历史中查找对应的转换记录。

### Q：如果源端数据库文件损坏，能否直接指定断点恢复？
A：不能。断点续传仅适用于同步链路中断而源端数据完整的情况。若源端数据损坏，必须先通过数据库原生备份恢复机制将源端数据修复到目标断点之前，再执行 KFS 的断点恢复操作。

### Q：执行fsrepctl online -from-event前，源端数据库需要停止写入吗？
A：不需要停止写入，但必须确保源端数据已恢复到指定的断点位置。如果源端在恢复过程中有新写入，需确保这些新写入在目标断点之后，否则可能导致数据遗漏或重复。

### Q：断点续传失败，提示“Event not found”如何处理？
A：这通常意味着指定的断点（Event ID 或 Binlog 偏移量）在源端已不存在或已过期。请检查源端的 Binlog 保留策略，确认该断点是否已被清理。若已清理，需重新指定一个更早的、仍存在的断点，或执行全量同步。

## 最佳实践

💡 <strong>建议</strong>：在执行断点恢复前，务必在源端数据库上执行一次 `CHECKPOINT` 或记录当前的 Binlog/Event 状态，以便在需要恢复时快速定位。

💡 <strong>建议</strong>：定期监控 KFS 的 `appliedLatency` 指标。若发现延迟持续增加，可能是源端负载过高或网络瓶颈，应及时排查，避免累积过多的断点恢复压力。

💡 <strong>建议</strong>：对于关键业务，建议配置 KFS 的高可用（HA）模式，以减少因单点故障导致的同步中断频率，从而降低断点恢复的操作频次和数据风险。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
