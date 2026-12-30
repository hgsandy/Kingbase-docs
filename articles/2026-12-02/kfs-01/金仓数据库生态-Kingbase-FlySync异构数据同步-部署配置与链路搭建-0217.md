# 金仓数据库生态｜Kingbase FlySync异构数据同步：部署配置与链路搭建

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在为已采购 **电科金仓异构数据同步软件Kingbase FlySync（简称KFS）** 的 DBA 和运维工程师提供一份可落地的操作指南。KFS 是一款基于物理日志解析技术的异构数据同步软件，支持多种主流关系型数据库及开源数据库间的实时增量同步及全量迁移。其核心优势在于具备断点续传、高容错及可视化管控能力。通过本文档，您将掌握 KFS 的部署、基础配置及同步链路验证方法，跳过冗长的理论介绍，直接获取“怎么做”的步骤与关键参数说明。

## 1. 操作目标

### 1.1 适用场景与环境
KFS 主要面向同城/异地灾备、数据平滑迁移等场景。它基于增量日志/物理日志解析技术，实现异构数据源之间大规模增量数据的任意方向流转和实时同步。
**关键能力**：通过数据库物理日志解析技术，解决不同数据平台间的数据实现任意方向按需流转，保证数据不丢失、状态可监控、流转数据量可统计、数据一致性可保障。

### 1.2 本文档目标
本文档目标是通过标准化的命令行操作，完成 KFS 的安装、`flysync.ini` 配置、服务启动及链路验证。重点解决环境合规性检查、部署模式选择、源端日志解析配置、目标端加载配置以及同步链路连通性验证等核心问题。

## 2. 环境准备

### 2.1 系统要求与依赖项
KFS 对操作系统有基本要求，建议采用 Linux 发行版。确保服务器间网络互通，且时间同步（NTP）已配置。
**前置检查**：检查防火墙是否开放必要端口。管控平台默认 HTTP 端口为 8089，服务中心默认端口为 8090，比对服务默认端口为 8091。RMI/JMX 端口默认 11000/11001，KUFL 端口默认 3112。
⚠️ **警告**：8080/8081 仅在特定 HA 示例中出现，不得全局替换。

### 2.2 前置检查清单
1. 确认源端数据库版本与 KFS 兼容性（建议查阅官方兼容性矩阵）。
2. 确认目标端数据库版本。
3. 准备同步用户权限：源端需具备日志解析权限（如 Oracle 的 LogMiner 权限，或 KingbaseES 的只读权限）；目标端需具备 DML 写入权限。
4. 准备 License 文件 `license.dat`。

### 2.3 数据库前置配置
源端数据库需开启归档模式（Archive Log），并确保持续产生归档日志。
对于 Oracle 源端，需配置 LogMiner 工具；对于 KingbaseES 源端，需确保物理日志解析功能可用。
**验证方法**：在源端执行查询，确认归档日志路径可访问，且同步用户具备相应权限。

## 3. 安装部署

### 3.1 下载与解压
将 KFS 安装包上传至服务器，并在安装用户 `$HOME` 目录下解压。
```bash
tar -zxvf kfs-install-package.tar.gz
```
**预期结果**：解压后生成安装目录，包含 `fspm` 等核心脚本。

### 3.2 集中部署模式安装步骤
集中部署适用于管理简便、资源集中的场景。
1. 初始化配置：在安装用户 `$HOME` 下创建 `flysync.ini`。
2. 校验配置：
```bash
fspm validate
```
**预期结果**：输出 `Validate OK`，表示 `flysync.ini` 语法正确。
3. 执行安装：
```bash
fspm install
```
**预期结果**：安装脚本自动更新 `profile-script`，配置环境变量。

### 3.3 分离部署模式安装步骤
分离部署适用于大吞吐量或网络隔离场景。需分别在源端和目标端服务器执行上述解压、校验、安装步骤。
⚠️ **警告**：若源端为 ESV7 兼容模式，需采取集中部署方式，不得分离部署。

### 3.4 关键组件验证
安装完成后，复制 `license.dat` 到安装目录 `install-directory`。
启动服务：
```bash
replicator start
```
**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到 `state: ONLINE`。
**关键状态**：同步状态仅使用 `state: ONLINE / OFFLINE / ERROR`，配合 `appliedLastSeqno` 增长与 `appliedLatency` 监控。

## 4. 配置步骤

### 4.1 源端配置（采集器配置）
在源端服务器的 `flysync.ini` 中配置源端服务段。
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
**关键参数**：`property=replicator.filter.replicate.do=flysync.*` 指定同步范围为 `flysync` 库下所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.2 目标端配置（加载器配置）
在目标端服务器的 `flysync.ini` 中配置目标端服务段。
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
**预期结果**：配置完成后，源端与目标端通过 KUFL 加密跟踪文件建立端到端传输链路。

### 4.3 同步链路创建与范围指定
通过管控平台或命令行创建同步任务。
**同步范围**：由 `property=replicator.filter.replicate.do` 控制。例如 `flysync.*` 表示同步该库下所有表的 DML。
**验证方法**：在管控平台查看任务状态，确认链路建立成功。

### 4.4 关键参数说明与版本适配
- `repl_auto_recovery_max_attempts=30`：最大恢复尝试次数，默认 30，手册中的 100 为示例。
- `repl_auto_recovery_delay_interval=60s`：恢复延迟间隔，默认 60s，手册中的 10s 为示例。
- `repl_auto_recovery_reset_interval=300s`：恢复重置间隔，默认 300s。
**版本适配**：KFS 版本序列与数据库产品独立，配置时请确保 `datasource-type` 与源/目标数据库类型一致。

## 5. 验证测试

### 5.1 基础连通性验证
检查源端与目标端之间的网络连通性及端口开放情况。
**验证方法**：使用 `telnet` 或 `nc` 命令测试 KUFL 端口（如 3112/3113）及 RMI 端口（11000）是否可达。

### 5.2 全量搬迁验证
在管控平台启动全量搬迁任务。
**预期结果**：任务状态变为 `RUNNING`，并在监控页面看到数据量持续增加。
**性能参考**：全量搬迁性能表现优异，具体吞吐量需结合现场硬件配置确认。

### 5.3 增量实时同步验证
全量搬迁完成后，在源端执行 DML 操作，观察目标端数据变化。
**验证方法**：在管控平台查看 `appliedLastSeqno` 是否增长，`appliedLatency` 是否保持在较低水平（最小可达 50ms）。
**关键指标**：**同步延迟最小可达 50ms**，且支持断点续传。

### 5.4 断点续传与高可用验证
模拟源端或目标端数据库重启、主备切换。
**预期结果**：服务故障自动恢复后，同步任务自动从断点处继续，数据不丢失。
**验证方法**：查看日志 `fsrepsvc.log` 和 `failure_record_file.log`，确认恢复记录。

## 6. 常见问题

### Q: KFS 支持哪些具体的异构数据库源和目标端？
A: KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体兼容性建议联系厂商确认，参考官方兼容性矩阵。

### Q: 集中部署和分离部署有什么区别？我该如何选择？
A: 集中部署便于管理，适用于资源集中场景；分离部署适用于大吞吐量或网络隔离场景。注意：若源端为 ESV7 兼容模式，需采取集中部署。

### Q: 如何配置同步范围，只同步特定的表或库？
A: 在 `flysync.ini` 中配置 `property=replicator.filter.replicate.do=<库名>.<表名>`。例如 `flysync.*` 表示同步该库下所有表。⚠️ 警告：全量同步需谨慎，建议明确指定范围。

### Q: 同步过程中出现中断，KFS 能自动恢复吗？
A: 能。KFS 支持数据库重启后的断点续传、主备集群切换后的断点续传、同步软件故障自动恢复及恢复后的断点续传。

### Q: 如何监控 KFS 的同步延迟和数据量？
A: 登录 KFS 可视化管控平台。可查看历史/今日/昨日累计同步数据量、日环比、系统运行天数、最大延迟时间及数据量、实时同步速度、同步成功率、数据量变化趋势、延迟时间 TOP10 等监控指标。

## 7. 最佳实践

### 7.1 监控与告警配置建议
**💡 建议**：在管控平台配置关键指标告警，如 `appliedLatency` 超过阈值（如 1s）、同步成功率低于 99%。
**理由**：及时发现同步延迟或中断，避免业务数据不一致。

### 7.2 性能优化建议
**💡 建议**：根据服务器资源配置，调整 `flysync.ini` 中的线程池参数（如有）。
**理由**：合理配置资源可提升同步吞吐量，特别是在高并发场景下。

### 7.3 灾备场景注意事项
在同城/异地灾备场景中，需确保源端与目标端网络链路稳定。
**💡 建议**：定期演练主备切换，验证断点续传功能的有效性。
**理由**：确保在真实故障发生时，KFS 能无缝接管，保障业务连续性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
