# 金仓数据库生态｜Kingbase FlySync 数据湖集成部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/5c9076f7-e57b-4bc1-9803-ee558fa890cc.webp)

本文旨在指导 DBA 和运维工程师完成 <strong>电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）</strong> 在异构数据源与数据湖组件（如 Kafka、Greenplum 等）间的部署、配置及验证操作。KFS 是一款基于增量日志解析技术的异构数据同步软件，独立于数据库运行，不承载业务数据存储与查询，与 KingbaseES 互补。本文覆盖从环境准备、HA 集群安装、参数配置到链路验证的全流程，确保在数据湖集成场景中实现低延迟、高可用的实时数据同步。

## 操作目标与适用环境

在数据湖集成场景中，KFS 作为实时数据管道，将源端数据库（如 Oracle、MySQL、KingbaseES）的变更捕获并同步至目标端数据湖组件。操作目标包括：
1. 完成 KFS 软件在 Linux 环境下的解压、安装及 HA 高可用集群部署。
2. 配置源端与目标端的连接信息及同步拓扑（一对一、一对多、级联等）。
3. 验证同步链路的连通性、数据一致性校验及自动修复机制。
4. 确保同步进程对源系统资源占用可控，满足生产环境稳定性要求。

适用环境为生产环境的异构数据同步、实时数据集成及数据迁移场景。

## 环境准备

在开始安装前，需确保源端和目标端满足以下前置条件，这是保障同步链路稳定的基础。

<strong>1. 系统与环境要求</strong>
- <strong>操作系统</strong>：支持 CentOS 7/8、麒麟 V10 等主流 Linux 发行版。
- <strong>JDK 环境</strong>：需安装 JDK 8 或以上版本，确保 Java 路径已加入系统环境变量。
- <strong>网络策略</strong>：开放 KFS 管控平台端口（默认 8089）、服务中心端口（默认 8090）、比对服务端口（默认 8091）以及 HA 集群内部通信端口（默认 8081）。同时确保源端与目标端之间的网络连通性。

<strong>2. 源端数据库配置</strong>
- <strong>Oracle</strong>：需开启归档日志（Archive Log）及最小附加日志（Supplemental Logging）。若使用无侵入式远程日志解析，需确保 KUFL 端口（默认 3112）畅通。
- <strong>MySQL/PostgreSQL</strong>：需开启 Binlog/WAL 日志，并配置相应的同步用户权限。
- <strong>资源监控</strong>：同步进程对源系统的 CPU 占用率应控制在 <strong>5% 以内</strong>，避免影响业务主库性能。

<strong>3. 目标端数据湖组件检查</strong>
- <strong>Kafka</strong>：确认版本兼容性（支持 2.1.0/2.4.0 等版本），检查集群连通性及写入权限。
- <strong>Greenplum/国产数据库/DB2</strong>：确认目标库版本在支持列表中，并预留足够的存储空间。

## 安装部署

KFS 的安装过程相对标准化，重点在于 HA 集群的配置与验证。请严格按照以下步骤操作。

<strong>步骤 1：下载与解压</strong>
将安装包上传至服务器，使用安装用户（如 `kfs`）执行解压命令：
```bash
tar -zxvf kingbaseflysync_<version>.tar.gz
```
<strong>预期结果</strong>：生成 `kingbaseflysync` 目录，包含 `bin`、`conf`、`lib` 等子目录。

<strong>步骤 2：配置基础参数</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是 KFS 的核心配置文件，需根据实际环境填写。
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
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
<strong>⚠️ 警告</strong>：`flysync.ini` 中的 HA 配置分为 `repl_ha_local_cluster_*`（目标端集群）和 `repl_ha_master_cluster_*`（源端集群），两者不得混列。`repl_auto_recovery_*` 参数为示例值，实际生产环境建议根据业务容忍度调整。

<strong>步骤 3：安装与验证</strong>
执行校验命令检查配置语法：
```bash
fspm validate
```
若无报错，执行安装：
```bash
fspm install
```
安装完成后，将 `license.dat` 复制到 `install-directory` 下，并启动服务：
```bash
replicator start
```

<strong>验证方法</strong>：
执行以下命令检查服务状态，应看到 `state: ONLINE`：
```bash
fsrepctl services
# 或
fsrepctl -service <服务名> status
```
同时检查端口监听：
```bash
netstat -tlnp | grep -E '8089|8090|8091|11000|3112'
```

## 配置步骤

配置的核心在于定义同步拓扑及数据过滤规则。KFS 支持一对一、一对多、多对一、级联等多种拓扑结构，可根据数据湖架构灵活选择。

<strong>1. 配置同步拓扑</strong>
在 `flysync.ini` 中，通过 `role` 字段定义源端（master）和目标端（slave）。若需配置多对多或级联同步，需额外添加对应的 `[slave]` 或 `[master]` 段，并确保 `members` 列表包含所有参与节点。

<strong>2. 配置数据过滤与同步范围</strong>
通过 `property` 参数控制同步对象。例如：
- `property=replicator.filter.replicate.do=flysync.*`：仅同步 `flysync` 模式下的对象。
- 若需同步所有模式，可设置为 `property=replicator.filter.replicate.do=*.*`。

<strong>3. 配置 HA 高可用</strong>
HA 部署至少需要 <strong>2 台机器 + 1 个虚拟节点</strong>。虚拟节点的 `nodeId` 端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
- <strong>源端集群</strong>：在 `repl_ha_master_cluster_server_lists` 中列出源端所有节点。
- <strong>目标端集群</strong>：在 `repl_ha_local_cluster_server_lists` 中列出目标端所有节点。
- <strong>一致性检查</strong>：确保 `config.properties` 中的 `nodeLists` 与 `flysync.ini` 中的集群列表成员集合完全一致。

<strong>💡 建议</strong>：修改配置文件前务必备份原文件。若源端和目标端字符集不一致，需在配置中指定转换规则，或在目标端预先创建兼容的字符集。

## 验证测试

配置完成后，需进行多维度验证，确保同步链路稳定且数据一致。

<strong>1. 链路连通性与状态验证</strong>
启动同步任务后，观察进程状态。KFS 同步状态使用 `state: ONLINE / OFFLINE / ERROR`，配合 `appliedLastSeqno` 增长与 `appliedLatency` 监控。
- <strong>预期结果</strong>：进程状态为 `ONLINE`，日志中无频繁报错，`appliedLatency` 保持在较低水平（最小延迟可达 <strong>50ms</strong>，视网络及负载而定）。

<strong>2. 数据一致性校验</strong>
KFS 提供图形化界面、命令行、精简模式、MD5 模式及全量数据校验。
- <strong>执行校验</strong>：使用 `fsrepctl verify` 命令或管控平台界面发起校验。
- <strong>验证方法</strong>：检查校验报告，确认源端与目标端数据行数、MD5 值一致。若发现差异，KFS 支持基于数据库快照比对及自动修复差异数据。

<strong>3. 断点续传与故障恢复验证</strong>
模拟源端数据库重启或主备切换，观察 KFS 是否自动重连并续传。
- <strong>预期结果</strong>：故障恢复后，同步进程自动进入 `ONLINE` 状态，从断点处继续同步，无需人工干预重新全量同步。

<strong>4. 性能与资源验证</strong>
监控同步进程对源端 CPU 的占用率，确保 <strong>低于 5%</strong>。对于极限场景，单个数据源日增归档量建议控制在 <strong>5TB 以内</strong>，以保障同步稳定性。

## 常见问题

### Q：源端 Oracle 日志解析失败？
A：检查归档日志路径权限，确认是否启用无侵入式远程日志解析配置，并检查 KUFL 端口（默认 3112）连通性。

### Q：Kafka 目标端连接超时？
A：检查 Kafka 集群版本兼容性（支持 2.1.0/2.4.0 等），确认防火墙开放 Kafka 端口，检查 KFS 到 Kafka 的网络延迟。

### Q：同步进程频繁重启？
A：检查源端数据库负载（CPU 占用率应 <5%），检查目标端写入性能，查看 `fsrepsvc.log` 或 `replicator-user.log` 中的具体错误码。

### Q：数据校验发现不一致？
A：启用 KFS 的数据自动修复功能，或根据校验报告定位差异数据进行手动补录。KFS 支持按条数/条件抽样校验，可快速定位问题范围。

### Q：HA 切换后同步中断？
A：KFS 支持断点续传。切换后需确认主备角色切换完成，检查 RMI 端口及配置文件中的主节点地址是否自动更新。若未自动更新，需手动调整 `master` 指向新主节点。

## 最佳实践

1. <strong>资源规划</strong>：单个数据源日增归档量建议控制在 5TB 以内，确保同步进程 CPU 占用率低于 5%。
2. <strong>网络优化</strong>：确保源端、目标端与 KFS 服务器之间低延迟、高带宽连接，特别是对于 Kafka 等数据湖组件，网络抖动可能导致同步延迟增加。
3. <strong>定期校验</strong>：建议配置定期（如每日）全量数据校验，利用 KFS 的自动修复功能保持数据一致性，防止长期运行产生的细微差异累积。
4. <strong>监控告警</strong>：结合 KFS 管控平台设置进程状态、延迟、队列长度的告警阈值，实现主动运维。重点关注 `state: ERROR` 及 `appliedLatency` 突增情况。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
