# 金仓数据库生态｜Kingbase FlySync安装部署与实时同步实操指南

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师完成安装部署与实时同步配置。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，主要采用物理日志解析技术，面向异构数据平台间实现实时、增量数据同步。

适用环境包括中标麒麟、银河麒麟及其他 Linux 操作系统，支持 X86 系列及国产龙芯、飞腾、鲲鹏等 CPU 硬件体系结构。本指南涵盖从环境准备、组件安装、核心配置到链路验证的全流程操作。

## 操作目标与适用环境

本次操作的核心目标是搭建一套高可用的异构数据同步链路，实现源端数据库到目标端数据库（如从多种主流关系型数据库迁移至金仓数据库/KingbaseES）的实时数据流转。KFS 支持同城/异地容灾、数据库平滑升级替换、数据集中共享与分发等场景。

<strong>适用环境约束</strong>：
- <strong>操作系统</strong>：中标麒麟、银河麒麟、其他主流 Linux 发行版。
- <strong>硬件架构</strong>：X86、龙芯、飞腾、鲲鹏等。
- <strong>部署模式</strong>：支持集中部署（KFS 与数据库同机）和分离部署（KFS 与数据库分离）。

## 环境准备

在开始安装前，需确认系统资源及网络连通性，确保 KFS 核心组件（同步程序 replicator、服务中心 manager、管控平台 console、比对服务 compare）能正常通信。

### 系统资源检查

KFS 企业版支持多处理器、多线程并行解析与入库，但需控制同步进程对源系统的资源占用。

<strong>💡 建议</strong>：为同步进程设置资源配额，确保同步进程对源系统 CPU 占用率在 <strong>5% 以内</strong>，避免影响业务数据库性能。

### 前置检查清单

1. <strong>数据库权限</strong>：源端和目标端数据库需创建专用的同步用户（如 `sync_user`），并赋予必要的读取权限。
2. <strong>网络连通性</strong>：确保 KFS 服务器与源/目标数据库之间网络互通，特别是 <strong>KUFL 端口</strong>（默认示例端口 3112/3113）及 <strong>RMI 端口</strong>（默认 11000/11001）的防火墙策略。
3. <strong>磁盘空间</strong>：预留足够的磁盘空间用于存放同步日志（如 `fsrepsvc.log`、`failure_record_file.log`）及断点续传所需的元数据。

## 安装部署

KFS 的安装基于命令行工具 `fspm` 进行标准化部署。请确保以安装用户（如 `kfs`）身份执行以下操作。

### 步骤 1：解压安装包

将安装包解压至指定目录，例如 `/opt/kfs/`。

```bash
# 假设安装包为 flysync.tar.gz
tar -zxvf flysync.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：生成 `/opt/kfs/install` 目录，包含 KFS 核心组件及配置文件模板。

### 步骤 2：初始化配置文件

在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是 KFS 的核心配置，需定义安装目录、HA 集群信息及数据源连接信息。

⚠️ <strong>警告</strong>：配置文件中的密码字段（如 `replication-password`）在生产环境中应使用占位符或加密存储，严禁明文硬编码在脚本中。

以下是一个标准的 `flysync.ini` 模板示例，包含源端（MySQL Master）和目标端（Kingbase Slave）的配置：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群模式配置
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
# 同步范围控制：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例值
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

### 步骤 3：执行安装与启动

使用 `fspm` 工具进行校验、安装并启动服务。

```bash
# 1. 校验配置文件语法
fspm validate

# 2. 执行安装（更新 profile 脚本等）
fspm install

# 3. 复制 license.dat 到安装目录
cp license.dat /opt/kfs/install/

# 4. 启动 replicator 服务
replicator start
```

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，检查输出中是否包含 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查 `fsrepsvc.log` 日志。

## 配置步骤

### 步骤 1：配置高可用（HA）参数

若需启用高可用功能，需在 `config.properties`（位于 HA 包 conf 目录）中配置集群节点信息。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键约束</strong>：
- `nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*` 保持一致。
- HA 至少需要 <strong>2 台机器 + 1 个虚拟节点</strong>。虚拟节点的端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
- 未达到半数节点在线时，HA 不会进行主节点切换。

### 步骤 2：设置同步范围

通过 `property=replicator.filter.replicate.do` 参数精确控制同步对象。

- <strong>示例</strong>：`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有表 DML。
- <strong>DDL 支持</strong>：KFS 支持 DDL 同步，但需确保源端和目标端的对象结构兼容。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 步骤 3：启动管控平台与服务中心

启动后，访问管控平台（Console）进行可视化配置。

- <strong>管控平台默认端口</strong>：<strong>8089</strong>
- <strong>服务中心默认端口</strong>：<strong>8090</strong>
- <strong>比对服务默认端口</strong>：<strong>8091</strong>

⚠️ <strong>警告</strong>：请勿将 8088 误认为默认端口，官方无此默认值依据。自定义端口需在配置文件中明确指定。

## 验证测试

安装配置完成后，需通过以下步骤验证同步链路的通畅性与数据一致性。

### 1. 链路状态验证

登录管控平台（Console），查看“同步链路”状态。

- <strong>预期结果</strong>：链路状态显示为 <strong>“运行中”</strong> 或 <strong>“ONLINE”</strong>。
- <strong>日志验证</strong>：检查 `replicator-user.log`，确认无连接错误。
- <strong>状态码</strong>：使用 `fsrepctl` 查看状态应为 `state: ONLINE`，伴随 `appliedLastSeqno` 增长与 `appliedLatency` 监控。

### 2. 数据一致性验证

KFS 支持数据一致性比对和修复功能。

- <strong>操作</strong>：在管控平台触发一次“数据比对”任务。
- <strong>预期结果</strong>：比对结果显示源端与目标端数据行数、关键字段内容一致。若发现不一致，可触发“数据修复”任务。

### 3. 延迟与性能监控

- <strong>延迟监控</strong>：企业版支持最小数据同步延迟 <strong>50ms</strong>。在管控平台监控面板中查看实时延迟指标。
- <strong>性能指标</strong>：
    - <strong>极限性能</strong>：单个数据源日增归档量 ≤ <strong>5TB</strong>。

## 常见问题

### Q: Manager 启动失败，日志报错权限不足？
<strong>A</strong>: 检查安装目录 `/opt/kfs/install` 的所属用户是否为安装用户。确保 `license.dat` 文件可读，且 `flysync.ini` 中的 `profile-script` 路径正确且可执行。

### Q: Replicator 连接源端数据库失败，如何排查？
<strong>A</strong>:
1. 检查 `replication-host`、`replication-port` 及网络连通性。
2. 确认源端数据库用户权限及密码正确。
3. 检查源端数据库是否开启了物理日志解析（如 Oracle 的归档日志、MySQL 的 binlog）。
4. 查看 `fsrepsvc.log` 中的具体错误码。

### Q: 同步链路状态显示“异常”，但无具体错误信息？
<strong>A</strong>: 检查 `failure_record_file.log`，该文件记录同步过程中的失败记录。同时检查源端数据库是否发生主备切换或重启，导致序列号不连续。

### Q: 如何配置仅同步特定表（DDL/DML 过滤）？
<strong>A</strong>: 修改 `flysync.ini` 中的 `property=replicator.filter.replicate.do` 参数。例如，仅同步 `table_a` 和 `table_b`，可配置为 `property=replicator.filter.replicate.do=flysync.table_a,flysync.table_b`。

### Q: 断点续传功能在数据库重启后是否自动生效？
<strong>A</strong>: 是的。KFS 企业版支持数据库重启、主备切换、软件故障后的断点续传。配置中 `repl_auto_recovery_max_attempts=30` 等参数控制自动恢复行为，确保数据不丢失。

## 最佳实践

### 1. 资源配额与性能优化

<strong>💡 建议</strong>：在生产环境中，务必为同步进程设置资源配额。KFS 支持小事务合并入库及同步数据传输压缩，建议在 `flysync.ini` 中启用相关优化参数，并将同步进程对源系统 CPU 占用率控制在 <strong>5% 以内</strong>。

### 2. 高可用拓扑规划

<strong>💡 建议</strong>：HA 集群配置时，确保 `repl_ha_local_cluster_server_lists`（目标端）和 `repl_ha_master_cluster_server_lists`（源端）列出的成员集合完全一致，且至少包含 2 台物理节点 + 1 个虚拟节点。虚拟节点仅用于仲裁，不参与数据同步。

### 3. 监控与告警

<strong>💡 建议</strong>：开启同步延迟和队列堆积告警。重点关注 `appliedLatency` 指标，若延迟持续超过阈值（如企业版承诺的 50ms 基准），需立即检查源端日志生成速度及网络带宽。

### 4. 异构数据源兼容性

<strong>💡 建议</strong>：KFS 支持丰富的异构数据源（多种主流关系型数据库、开源数据库、云数据库及消息队列）。具体兼容性建议联系厂商确认，特别是源端数据库的版本与 KFS 版本的匹配关系。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
