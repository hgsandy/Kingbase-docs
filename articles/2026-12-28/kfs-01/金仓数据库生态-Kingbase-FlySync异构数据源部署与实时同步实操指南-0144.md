# 金仓数据库生态｜Kingbase FlySync异构数据源部署与实时同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f9993b75-9c07-43eb-9c10-9077dc41a194.webp)

本文档面向已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师，提供从环境准备、安装部署到 CDC 链路配置及验证的全流程实操指南。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，旨在通过基于物理日志解析（如 Oracle Logminer）的技术，实现异构数据源间的实时/增量数据同步、断点续传及数据一致性比对修复。

## 1. 操作目标与适用范围

本指南的核心目标是帮助您在异构环境（以 Oracle 到 KingbaseES 为例）中完成 KFS 的安装与配置，建立稳定的 CDC（Change Data Capture）同步链路，并验证数据同步的正确性与实时性。

<strong>适用场景</strong>：
- <strong>异构数据同步</strong>：支持多种主流关系型数据库及数据源之间的实时或增量数据同步。
- <strong>灾备与共享</strong>：适用于同城/异地灾备、数据集中共享及应用上云场景。
- <strong>拓扑结构</strong>：支持一对一、一对多等多种同步拓扑结构。

<strong>前置条件</strong>：
- 已获取 KFS 安装包及有效的 License 文件（license.dat）。
- 源端数据库与目标端数据库实例已就绪。

## 2. 环境准备与前置检查

### 2.1 系统与硬件要求

KFS 具有良好的跨平台兼容性，支持多种操作系统及 CPU 架构，确保在不同基础设施下的稳定运行。

- <strong>操作系统</strong>：支持 Linux（包括中标麒麟、银河麒麟及其他主流 Linux 发行版）及 Windows 平台。
- <strong>CPU 架构</strong>：全面支持 X86、龙芯、飞腾、鲲鹏等主流 CPU 架构。
- <strong>内存与磁盘</strong>：建议根据同步数据量规划磁盘空间，确保有足够的 I/O 性能以支撑实时日志解析。

### 2.2 数据库源端准备（以 Oracle 为例）

在 Oracle 作为源端时，KFS 依赖 <strong>Logminer</strong> 工具获取增量数据。为确保 CDC 功能正常，需执行以下配置：

1.  <strong>开启归档模式</strong>：确保 Oracle 数据库处于 ARCHIVELOG 模式，以便持续生成归档日志。
2.  <strong>配置补充日志</strong>：建议开启补充日志（Supplemental Log），以捕获完整的列信息，支持基于 Logminer 的精准 CDC。
3.  <strong>创建同步用户</strong>：创建一个具有读取归档日志权限的专用同步用户，并赋予必要的查询权限。

### 2.3 数据库目标端准备

目标端数据库实例需完成初始化，并确保网络可达。KFS 支持丰富的异构数据类型及 DDL 同步，目标端需提前创建好对应的数据库对象或允许 KFS 自动创建。

### 2.4 网络与端口检查

确保源端、目标端与 KFS 服务器之间的网络连通性。需开放以下默认端口（具体端口以实际配置为准，本文档基于标准默认值）：

- <strong>管控平台</strong>：默认端口 <strong>8089</strong>
- <strong>服务中心</strong>：默认端口 <strong>8090</strong>
- <strong>比对服务</strong>：默认端口 <strong>8091</strong>
- <strong>RMI/JMX</strong>：默认端口 <strong>11000/11001</strong>

⚠️ <strong>警告</strong>：请确保防火墙已放行上述端口，且避免与其他服务端口冲突。若需自定义端口，请在配置文件中修改，并同步更新网络策略。

## 3. KFS 安装部署

### 3.1 部署模式选择

KFS 支持 <strong>集中部署</strong> 和 <strong>分离部署</strong> 两种模式：
- <strong>集中部署</strong>：管控平台与采集/投递进程部署在同一台机器。适用于小规模测试或资源受限环境。
- <strong>分离部署</strong>：管控平台与数据同步进程分开部署。适用于生产环境，便于资源隔离、高可用配置及故障隔离。

### 3.2 Linux 环境安装步骤

以下以 Linux 环境（如麒麟系统）为例，展示标准命令行安装流程。

<strong>步骤 1：解压安装包</strong>
将安装包解压至指定目录，例如 `/opt/kfs/`。

<strong>步骤 2：编写配置文件</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是 KFS 的核心配置，需包含 `[defaults]` 及源/目标端服务段。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群配置示例，需根据实际拓扑修改
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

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

<strong>步骤 3：校验配置</strong>
执行 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。
<strong>预期结果</strong>：命令执行无报错，提示配置校验通过。

<strong>步骤 4：执行安装</strong>
执行 `fspm install` 命令完成安装。
<strong>预期结果</strong>：安装脚本自动更新 `~/.bash_profile`，并初始化相关目录结构。

<strong>步骤 5：部署 License</strong>
将 `license.dat` 文件复制到安装目录 `install-directory` 下。
<strong>预期结果</strong>：License 文件生效，服务启动时不再提示授权过期。

<strong>步骤 6：启动服务</strong>
执行 `replicator start` 启动同步服务。

<strong>步骤 7：验证状态</strong>
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。
<strong>预期结果</strong>：服务状态显示为 `state: ONLINE`，表示服务已正常启动。

## 4. 关键配置步骤

### 4.1 可视化管控平台初始化

安装完成后，通过浏览器访问管控平台地址（默认 `http://<IP>:8089`）。首次登录需修改默认密码，并根据向导初始化数据库连接信息。

### 4.2 源端与目标端连接配置

在管控平台中，分别添加源端和目标端的数据源。需确保网络连通，且用户权限正确。

### 4.3 CDC 同步链路配置

<strong>步骤 1：创建同步任务</strong>
在管控平台创建新的同步任务，选择源端和目标端实例。

<strong>步骤 2：配置同步对象</strong>
- <strong>库级/表级选择</strong>：通过 `property=replicator.filter.replicate.do` 参数控制同步范围。例如，配置 `flysync.*` 表示同步特定库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

<strong>步骤 3：配置增量同步策略</strong>
启用 CDC 模式，确保源端日志解析器（如 Logminer）正常工作。

### 4.4 数据一致性比对与修复策略

KFS 支持数据一致性比对和修复功能。在任务配置中，开启一致性检查策略。当检测到源端与目标端数据不一致时，可配置自动或手动触发修复机制，确保数据最终一致性。

## 5. 验证测试与验收

### 5.1 安装成功验证

- <strong>服务状态</strong>：执行 `fsrepctl services`，确认所有服务状态为 `state: ONLINE`。
- <strong>日志检查</strong>：查看 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，确认无严重错误（ERROR）日志。

### 5.2 同步链路连通性测试

在管控平台查看链路状态，确认源端与目标端连接正常，无“连接失败”或“权限不足”提示。

### 5.3 实时同步效果验证

1.  在源端数据库中插入测试数据。
2.  观察目标端数据库，确认数据是否实时到达。
3.  通过 `fsrepctl` 命令查看 `appliedLastSeqno` 是否增长，以及 `appliedLatency`（延迟）是否在可接受范围内。

### 5.4 断点续传与故障恢复测试

模拟网络中断或进程重启。网络恢复或进程重启后，KFS 应自动从断点处继续同步，无需重新全量传输，验证 <strong>断点续传</strong> 功能的有效性。

## 6. 常见问题与快速解决

### Q: KFS 支持哪些具体的异构数据源？Oracle 源端必须开启什么日志模式？
<strong>A:</strong> KFS 支持多种异构数据源（具体列表见官方兼容性文档）。Oracle 作为源端时，需开启归档日志（Archive Log），并建议开启补充日志（Supplemental Log）以支持基于 Logminer 的 CDC。

### Q: 集中部署和分离部署有什么区别？我应该选哪种？
<strong>A:</strong> 集中部署指管控平台与采集/投递进程在同一机器，适合小规模测试；分离部署将管控平台与数据同步进程分开，适合生产环境，便于资源隔离和高可用。

### Q: 如果同步过程中网络中断，数据会丢失吗？
<strong>A:</strong> 不会。KFS 支持断点续传功能，网络恢复后会自动从断点处继续同步，保证数据不丢失。

### Q: 如何验证 KFS 安装是否成功？
<strong>A:</strong> 安装后，启动 KFS 服务，检查服务进程状态（如 `ps -ef | grep kfs` 或 Windows 服务列表），并登录可视化管控平台，确认平台能正常加载且无报错信息。

### Q: 源端和目标端数据不一致时，KFS 能自动修复吗？
<strong>A:</strong> 是的。KFS 具备数据一致性比对和修复能力，可在管控平台配置一致性检查策略，发现不一致时可自动或手动触发修复。

## 7. 最佳实践与注意事项

### 7.1 异构同步的最佳实践

- <strong>DDL 同步</strong>：KFS 支持丰富的异构 DDL 同步，但在生产环境中，建议先在测试环境验证复杂 DDL 的兼容性。
- <strong>性能调优</strong>：根据实际数据量调整 `repl_auto_recovery_max_attempts`（默认 30）、`repl_auto_recovery_delay_interval`（默认 60s）等恢复参数，以平衡恢复速度与资源占用。

### 7.2 监控与告警设置建议

利用 KFS 可视化管控平台，设置关键指标告警，如同步延迟超过阈值、服务状态变为 `OFFLINE` 或 `ERROR` 等。定期查看流转数据量统计，确保同步链路健康。

### 7.3 安全合规建议

- <strong>密码管理</strong>：配置文件中的密码应加密存储或采用环境变量引用，避免明文硬编码。
- <strong>网络隔离</strong>：建议将 KFS 管控平台与数据同步进程部署在安全域内，限制非授权访问。

💡 <strong>建议</strong>：在生产环境部署前，务必进行全链路压测，特别是针对大表增量同步场景，验证断点续传与一致性修复的实际效果，确保满足业务 RPO/RTO 要求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
