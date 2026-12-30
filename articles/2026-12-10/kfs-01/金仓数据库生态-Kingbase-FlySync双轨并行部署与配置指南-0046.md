# 金仓数据库生态｜Kingbase FlySync双轨并行部署与配置指南

本文档旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)双轨并行模式的部署与配置。该方案主要应用于同城或异地容灾场景，通过在两个独立的数据库节点上分别搭建KFS实例，使其互为源和目标，实现数据的双向实时同步。

<strong>适用环境</strong>：KFS企业版。
<strong>操作目标</strong>：建立两个数据库节点间的双向同步链路，确保在双轨并行模式下，数据能够在两个方向上实时流转，满足高可用容灾需求。

## 1. 操作目标

### 1.1 适用场景与功能定位

双轨并行解决方案是KFS企业版的核心能力之一。其核心逻辑在于打破传统单向同步的限制，通过双向同步机制，让两个数据库系统互相作为对方的目标服务器。这种架构特别适用于需要双向数据交互或对等容灾的业务场景。

<strong>关键信息</strong>：该方案主要应用于同城或异地容灾场景，支持多种同步拓扑结构（如一对一、一对多、多对一、级联等）的任意组合延伸。

### 1.2 版本要求与前置说明

<strong>关键信息</strong>：双轨并行解决方案仅在KFS企业版中支持。在开始部署前，请确认您的KFS许可证已包含企业版功能。标准版或其他版本不支持此高级容灾特性。

## 2. 环境准备

### 2.1 系统与环境要求

在部署前，请确保目标服务器满足以下基础要求：
- 操作系统：Linux（CentOS 7/8, RedHat 7/8, 或兼容版本）。
- 内存：建议至少4GB，若涉及大数据量同步需适当增加。
- 磁盘：预留足够的空间用于KFS安装目录、日志文件及临时数据缓冲。

### 2.2 依赖项与前置检查清单

1. <strong>数据库用户权限</strong>：源端和目标端数据库均需创建专用的同步用户（如`sync_user`），并授予必要的读取权限（如`SELECT`）及日志解析权限（如Oracle的`SELECT ANY TRANSACTION`，MySQL的`REPLICATION SLAVE`等）。
2. <strong>时间同步</strong>：确保所有参与同步的节点时间同步误差在秒级以内，避免日志解析错位。
3. <strong>JDK环境</strong>：KFS依赖Java运行环境，请确保已安装JDK 1.8或更高版本，并配置好`JAVA_HOME`。

### 2.3 网络与权限准备

<strong>关键信息</strong>：需开放以下端口白名单，确保节点间通信畅通：
- <strong>11000/11001</strong>：RMI/JMX通信端口。
- <strong>3112</strong>：KUFL（Kingbase Unified Data Format Layer）端口。
- <strong>8089/8090/8091</strong>：管控平台、服务中心及比对服务端口。

请确保防火墙或安全组规则已放行上述端口，特别是节点间互访的端口。

## 3. 安装部署

### 3.1 节点A KFS服务安装

在节点A上执行以下步骤：

1. 解压安装包至指定目录。
2. 在安装用户`$HOME`下编写`flysync.ini`配置文件。
3. 执行校验命令：
   ```bash
   fspm validate
   ```
4. 执行安装命令：
   ```bash
   fspm install
   ```
5. 复制`license.dat`到安装目录。
6. 启动服务：
   ```bash
   replicator start
   ```

<strong>预期结果</strong>：服务启动成功，无报错信息。

### 3.2 节点B KFS服务安装

在节点B上重复上述步骤，确保安装路径、用户权限与节点A一致。

### 3.3 预期结果与验证

<strong>验证方法</strong>：
执行以下命令检查服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：应看到服务状态显示为 `state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查日志文件`fsrepsvc.log`排查原因。

## 4. 配置步骤

### 4.1 核心配置文件参数说明

双轨并行的核心在于`flysync.ini`的配置。每个服务段必须包含以下关键键值，确保源端与目标端配置正确对应。

<strong>关键信息</strong>：配置文件中`replication-host`、`replication-port`等参数需根据实际数据库地址填写。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA相关配置，若不使用HA可设为false
repl_ha_cluster_mode=false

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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 同步范围控制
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

### 4.2 双向同步链路配置

在节点B上，配置需镜像节点A的角色。例如，若节点A的`mysql_master`是源，节点B的对应角色应配置为`slave`，并指向节点A的数据库地址；反之亦然。

<strong>关键信息</strong>：确保双向链路中，每个节点的`master`字段指向对端的KFS服务IP，且`replication-host`指向对端的实际数据库IP。

### 4.3 版本适配性说明

本配置基于KFS企业版。[不同版本的参数键名可能略有差异](https://docs.kingbase.com.cn/cn/KES-V9R1C10/install/01-install-intr)，请以实际安装版本的官方文档为准。若遇到参数不识别错误，请检查版本兼容性。

## 5. 验证测试

### 5.1 服务状态验证

在两个节点上分别执行：
```bash
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：所有服务状态均为 `state: ONLINE`。

### 5.2 双向数据同步链路验证

1. 在节点A的源数据库中插入一条测试数据。
2. 观察节点B的目标数据库，确认数据是否实时出现。
3. 在节点B的目标数据库中插入一条测试数据。
4. 观察节点A的源数据库，确认数据是否实时出现。

<strong>关键信息</strong>：验证过程中，请监控`appliedLastSeqno`的增长情况，确保序列号在两个方向上均持续增长，表明同步链路正常。

### 5.3 容灾切换模拟（可选）

模拟节点A宕机，观察节点B是否能继续独立运行（若配置了HA）。在双轨并行非HA模式下，单点故障不影响另一侧的写入，但会中断双向同步。

## 6. 常见问题

### Q：KFS的双向同步功能在所有版本中是否都可用？
A：不可用。双轨并行及双向同步功能仅在KFS企业版中支持。标准版或其他版本不支持此高级特性。

### Q：双轨并行模式下，如何处理两个节点同时写入同一数据行的冲突？
A：KFS本身不解决业务层面的数据冲突。若两个节点同时更新同一行，后提交的事务将覆盖先提交的。建议在业务层设计唯一键约束或冲突处理逻辑，或避免双向更新同一数据。

### Q：在配置双向同步时，是否需要特殊的网络端口开放？
A：是的。必须开放RMI端口（11000/11001）、KUFL端口（3112）以及数据库本身的端口。请确保防火墙规则允许节点间双向通信。

### Q：如何监控双轨并行链路中的同步延迟？
A：可通过`fsrepctl services`命令查看`appliedLatency`字段，或通过管控平台监控同步延迟指标。若延迟持续升高，需检查网络带宽或数据库负载。

### Q：如果其中一个节点宕机，另一个节点的数据一致性如何保障？
A：在双轨并行模式下，若一个节点宕机，另一个节点仍可独立运行并接收写入。当宕机节点恢复后，KFS会自动从断点处开始同步，确保数据最终一致性。具体恢复参数默认值为`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。

## 7. 最佳实践

### 7.1 监控与告警配置建议

<strong>建议</strong>：配置对`state: OFFLINE`或`ERROR`状态的告警。KFS服务状态是同步链路健康的核心指标，一旦服务离线，同步将立即中断。

### 7.2 性能调优建议

<strong>建议</strong>：在大数据量同步场景下，适当调整`repl_auto_recovery_max_attempts`等恢复参数。默认示例值为30次，可根据实际网络稳定性进行调整，避免频繁重试占用资源。

### 7.3 定期巡检与维护

<strong>建议</strong>：定期检查`fsrepsvc.log`和`failure_record_file.log`，排查同步错误。确保数据库同步用户权限未发生变更，避免因权限丢失导致同步中断。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
