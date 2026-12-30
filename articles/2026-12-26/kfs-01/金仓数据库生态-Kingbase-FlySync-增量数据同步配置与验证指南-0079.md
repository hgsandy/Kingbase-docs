# 金仓数据库生态｜Kingbase FlySync 增量数据同步配置与验证指南

电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）是一款面向异构数据平台间实现实时、增量数据同步的产品。在存量数据搬迁完成后，KFS 通过解析源端数据库物理日志识别增量变化，并利用内部统一格式的加密跟踪文件（KUFL）进行端到端传输，实现数据在目标端的持续加载。本指南旨在帮助运维工程师完成从存量同步到增量捕获的配置与验证，确保数据同步的实时性与一致性。

## 1. 操作目标

本操作的核心目标是建立稳定的增量数据同步链路。KFS 主要面向异地容灾、数据集中共享与分发、数据分析平台建设及云迁移等业务场景。在存量数据搬迁阶段完成后，系统需自动切换至增量捕获模式，持续采集源端产生的增量变化数据。

<strong>适用环境</strong>：
- <strong>源端</strong>：多种主流数据库及数据源（包括关系型数据库、开源数据库、云数据库等）。
- <strong>目标端</strong>：KingbaseES 或其他目标数据库。
- <strong>网络</strong>：源端与目标端之间网络连通，且 KFS 服务端与数据库服务器之间网络互通。

<strong>预期结果</strong>：
配置完成后，KFS 能够自动识别源端产生的新数据变更，并以亚秒级的延迟将数据同步至目标端，同时支持断点续传，确保在网络波动或服务重启后数据不丢失。

## 2. 环境准备

在开始配置增量同步前，必须确保源端数据库处于正确的日志模式，并具备足够的权限供 KFS 采集日志。

### 2.1 前置检查清单

1. <strong>日志模式检查</strong>：确认源端数据库已开启物理日志记录功能。KFS 依赖物理日志解析技术，若日志模式未开启或配置不当，将无法识别增量变化。
2. <strong>权限配置</strong>：为同步用户（如 `sync_user`）授予读取数据库日志及系统视图的权限。该用户需具备连接源端数据库并执行查询的能力，以便 KFS 提取元数据。
3. <strong>资源评估</strong>：KFS 资源占用极少，CPU 占用率通常控制在 5% 以内。但在高并发写入场景下，需确保服务器有足够的 I/O 带宽处理 KUFL 文件的读写。

<strong>预期结果</strong>：
源端数据库可正常响应查询，且日志文件可被 KFS 服务进程读取。

## 3. 安装部署

KFS 的安装分为服务端安装与代理程序部署。请确保在安装用户 `$HOME` 目录下拥有写入权限。

### 3.1 KFS 服务端安装

1. 解压安装包至指定目录。
2. 在安装用户 `$HOME` 下编写配置文件 `flysync.ini`。
3. 执行校验命令：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：命令执行后无报错输出，表示配置文件语法正确。

4. 执行安装命令：
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：安装程序完成，并在 `profile-script` 中更新环境变量。

5. 复制 `license.dat` 到安装目录：
   ```bash
   cp license.dat <install-directory>/
   ```

6. 启动同步服务：
   ```bash
   replicator start
   ```

### 3.2 验证服务状态

启动后，检查服务状态是否为 `ONLINE`：
```bash
fsrepctl services
```
<strong>预期结果</strong>：
看到 `state: ONLINE` 表示服务正常运行。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 排查原因。

⚠️ <strong>警告</strong>：
严禁使用非官方脚本（如 `start.sh`）或手动修改环境变量（如 `KFS_HOME`）来管理服务，所有配置应通过 `flysync.ini` 和 `fspm` 工具管理。

## 4. 配置步骤

增量同步的核心在于配置 `flysync.ini`，明确源端（Extract）与目标端（Replicat）的连接信息及同步范围。

### 4.1 源端捕获进程（Extract）配置

在 `flysync.ini` 中定义源端数据库信息。以 MySQL 为例：

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键参数说明</strong>：
- `datasource-type`：指定源端数据库类型。
- `property=replicator.filter.replicate.do=flysync.*`：<strong>指定同步范围</strong>。此处表示同步 `flysync` 库下的所有表。若需同步特定表，可在此处精确配置。
- `repl_auto_recovery_*`：恢复参数。默认最大尝试次数为 <strong>30 次</strong>，延迟间隔 <strong>60 秒</strong>，重置间隔 <strong>300 秒</strong>。这些是默认值，可根据实际网络稳定性调整。

### 4.2 目标端投递进程（Replicat）配置

定义目标端数据库信息，以 KingbaseES 为例：

```ini
[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

<strong>关键参数说明</strong>：
- `role=slave`：标识为目标端。
- `replication-host/port`：目标端数据库的连接地址与端口。
- `datasource-type=kingbase`：指定目标端为金仓数据库。

### 4.3 KUFL 传输机制

KFS 通过 <strong>KUFL 文件</strong> 进行端到端的数据传输。KUFL 是内部统一格式的加密跟踪文件，存储于源端与目标端之间的共享存储或网络路径中（具体路径由 `flysync.ini` 中的相关路径参数决定，需确保 KFS 进程对该路径有读写权限）。

<strong>预期结果</strong>：
配置保存后，KFS 服务应能建立与源端和目标端的连接，并开始监听日志变化。

## 5. 验证测试

配置完成后，需验证存量同步是否完成，以及增量同步链路是否实时有效。

### 5.1 存量同步完成验证

在 KFS 服务端执行以下命令，等待服务进入稳定状态：
```bash
fsrepctl wait -state ONLINE -limit 3600
```
<strong>预期结果</strong>：
命令返回后，服务状态稳定为 `ONLINE`，且 `appliedLastSeqno` 持续增长，表示数据正在加载。

### 5.2 增量同步链路验证

1. <strong>在源端插入测试数据</strong>：
   在源端数据库执行 DML 操作（如 `INSERT`），模拟增量数据产生。

2. <strong>在目标端查询数据</strong>：
   立即在目标端数据库查询对应表，<strong>预期结果</strong>：新插入的数据应在 <strong>50ms</strong> 级别内出现在目标端，体现<strong>最小数据同步延迟 50ms</strong> 的性能优势。

3. <strong>检查同步延迟指标</strong>：
   执行状态查看命令：
   ```bash
   fsrepctl status
   ```
   <strong>预期结果</strong>：
   输出中应包含 `appliedLatency` 字段，其值应保持在较低水平（毫秒级）。若延迟过高，需检查网络带宽或源端日志生成速度。

## 6. 常见问题

### Q：KFS 增量同步依赖源端数据库的什么日志格式？
A：KFS 依赖源端数据库的<strong>物理日志</strong>。它通过解析物理日志识别增量变化，因此必须确保源端数据库开启了物理日志记录功能。

### Q：如何配置 KFS 仅同步特定库或表下的 DML 操作？
A：在 `flysync.ini` 的源端配置段中，修改 `property=replicator.filter.replicate.do` 参数。例如，`flysync.*` 表示同步 `flysync` 库下的所有对象；若需精确控制，可配置为具体的表名模式。

### Q：当同步软件故障重启后，能否自动恢复之前的同步位点？
A：可以。KFS 支持<strong>断点续传</strong>。在 `flysync.ini` 中配置的 `repl_auto_recovery_max_attempts=30` 等参数，确保软件在故障重启后能自动尝试恢复至之前的同步位点，无需人工干预重新全量同步。

### Q：KFS 声称的“亚秒级”同步在实际生产环境中受哪些因素影响？
A：亚秒级同步（最小延迟 50ms）受<strong>源端日志生成速度</strong>、<strong>网络带宽</strong>、<strong>KUFL 文件传输效率</strong>及<strong>目标端写入性能</strong>共同影响。在大数据量场景下（如单个数据源日增归档量 ≤5TB），需确保基础设施具备足够的 I/O 吞吐能力。

### Q：增量同步过程中，KUFL 文件存储路径在哪里配置？
A：KUFL 文件的存储路径通常在 `flysync.ini` 的 `[defaults]` 或相关服务段中配置，具体取决于部署架构（如是否使用共享存储）。需确保 KFS 进程对该路径具有读写权限，且路径在源端与目标端之间可达。

## 7. 最佳实践

### 7.1 监控与维护建议

- <strong>定期检查同步状态</strong>：建议通过 `fsrepctl services` 命令定期检查服务状态，确保 `state: ONLINE`。
- <strong>关注延迟指标</strong>：监控 `appliedLatency`，若发现延迟持续升高，需排查网络或源端日志积压情况。
- <strong>日志轮转</strong>：定期清理或归档 `fsrepsvc.log`、`failure_record_file.log` 等日志文件，避免磁盘空间耗尽。

### 7.2 性能调优注意事项

- <strong>KUFL 传输优化</strong>：确保 KUFL 文件的存储介质（如 SSD）具有低延迟和高 IOPS 性能，以支持<strong>日增归档量 ≤5TB</strong> 的极限同步性能。
- <strong>资源隔离</strong>：虽然 KFS <strong>CPU 占用率极低</strong>，但在高负载服务器上，建议将 KFS 服务与数据库进程进行资源隔离，避免争抢 CPU 和 I/O 资源。
- <strong>恢复参数调优</strong>：根据网络稳定性调整 `repl_auto_recovery_*` 参数。在网络不稳定环境中，可适当增加 `repl_auto_recovery_max_attempts` 和 `repl_auto_recovery_delay_interval`，以提高恢复成功率。

<strong>💡 建议</strong>：
在生产环境中，建议先进行小规模数据同步测试，验证<strong>断点续传</strong>功能与<strong>数据一致性比对</strong>机制，确认无误后再扩大同步范围。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
