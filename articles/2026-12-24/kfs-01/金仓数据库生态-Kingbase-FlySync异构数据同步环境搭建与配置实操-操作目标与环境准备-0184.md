# 金仓数据库生态｜Kingbase FlySync异构数据同步环境搭建与配置实操：操作目标与环境准备

本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份“跟着做就能跑通”的实操指南。KFS是一款基于物理日志解析技术的[异构数据同步工具](https://www.kingbase.com.cn/product/details_552_584.html)，独立于数据库运行，不承载业务数据存储与查询。通过本文，你将掌握从环境准备、服务安装、核心配置到链路验证的完整流程，确保在异构数据源之间实现实时、增量数据同步，满足同城/异地容灾、数据库平滑升级替换等场景需求。

## 操作目标与环境准备

### 操作目标
本次实操的目标是搭建一套稳定的KFS同步环境，实现从源数据库到目标数据库的数据实时同步。我们将重点配置同步链路，确保数据流转过程中的<strong>数据一致性可保障</strong>，并实现同步状态的可视化监控。

### 系统与环境要求
KFS支持多种操作系统和硬件平台，包括中标麒麟、银河麒麟及其他Linux发行版，硬件平台涵盖X86、龙芯、飞腾、鲲鹏等。在部署前，请确保源端和目标端数据库的网络连通性正常，且源端数据库已开启必要的日志归档模式以支持物理日志解析。

### 前置检查清单
在开始安装前，请完成以下检查：
1. <strong>端口检查</strong>：确认目标服务器未占用KFS组件默认端口。管控平台默认HTTP端口为8089，服务中心默认端口为8090，比对服务默认端口为8091。
2. <strong>用户权限</strong>：确保安装用户拥有对安装目录的读写权限，以及配置文件的修改权限。
3. <strong>资源评估</strong>：KFS同步进程对源系统的CPU占用率通常控制在5%以内，请确保源端服务器资源充足，避免影响业务性能。

## 安装部署指南

### 解压与目录规划
首先，将KFS安装包上传至服务器。建议将KFS安装在与数据库分离的独立服务器上，以实现集中部署或分离部署，降低对业务数据库的性能影响。

解压安装包后，建议在安装用户的 `$HOME` 目录下规划好安装目录，例如 `/opt/kfs/install`。

### 初始化服务中心 (Manager)
KFS的核心组件包括服务中心（Manager）、管控平台（Console）、比对服务（Compare）和同步程序（Replicator）。安装过程需遵循“先服务后同步”的原则。

1. <strong>编写配置文件</strong>：在安装用户 `$HOME` 下创建 `flysync.ini` 文件。该文件是KFS的核心配置，需包含全局参数及各同步任务段的配置。
2. <strong>执行校验与安装</strong>：使用 `fspm` 工具进行配置校验和安装。

```bash
# 1. 校验配置文件的语法正确性
fspm validate

# 2. 执行安装，此步骤会根据 flysync.ini 生成必要的配置文件和环境脚本
fspm install
```

⚠️ <strong>警告</strong>：`fspm validate` 命令仅校验 `flysync.ini` 的语法，<strong>不带</strong>任何安装包或目录参数。若校验失败，请仔细检查配置文件中的键值对格式。

### 启动管控平台 (Console)
安装完成后，需复制有效的 `license.dat` 文件至安装目录，然后启动同步服务。

```bash
# 启动 replicator 服务
replicator start
```

启动后，通过 `fsrepctl` 命令检查服务状态。

```bash
# 查看服务状态，预期应看到 state: ONLINE
fsrepctl services
```

<strong>预期结果</strong>：服务状态显示为 `ONLINE`，表示KFS基础服务已正常启动，管控平台可通过默认端口访问。

## 关键配置步骤

### 全局参数配置
在 `flysync.ini` 的 `[defaults]` 段中，需配置安装路径、RMI端口及HA集群相关参数。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群模式配置，需根据实际拓扑填写
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>注意</strong>：HA集群配置中，`repl_ha_local_cluster_server_lists` 用于目标端集群，`repl_ha_master_cluster_server_lists` 用于源端集群，两者不得混列。HA至少需要2台机器加1个可ping通的虚拟节点，未达半数节点在线时不会切换主节点。

### 同步任务配置 (核心)
同步任务配置是KFS的核心，需定义源端（Master）和目标端（Slave）的连接信息及同步规则。

以下是一个典型的异构同步配置示例，源端为MySQL，目标端为KingbaseES：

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
# 关键参数：指定同步范围，flysync.* 表示同步该库下所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例值，实际生产建议根据业务容忍度调整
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

<strong>关键点解析</strong>：
- `property=replicator.filter.replicate.do`：此参数控制同步范围，而非解析逻辑库。例如 `flysync.*` 表示同步 `flysync` 库下的所有对象。
- `kufl-port`：KUFL端口，用于中间件数据传输，默认示例端口为3112/3113。
- `repl_auto_recovery_*`：恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册中的其他数值仅为示例，请根据实际环境调整。

### 版本适配性说明
KFS版本序列与数据库产品相互独立。本文配置示例适用于KFS企业版通用场景。具体兼容性矩阵（如支持Oracle具体版本、MySQL具体版本等）建议联系厂商确认，以确保最佳兼容性。

## 验证测试

### 服务状态验证
安装并配置完成后，首先验证服务是否在线。

```bash
# 使用 wait 命令等待服务达到 ONLINE 状态，超时时间为60秒
fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：命令执行后无报错，且服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 和 `failure_record_file.log` 日志文件排查原因。

### 同步链路连通性测试
通过管控平台（默认HTTP端口8089）登录KFS可视化管控界面。在“同步任务”列表中，检查新配置的同步任务状态。

<strong>预期结果</strong>：
1. 任务状态显示为 <strong>同步中</strong> 或 <strong>已启动</strong>。
2. 监控指标中，`appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平（企业版最小延迟可达50ms）。

### 数据一致性验证
KFS支持数据一致性比对和修复功能。在同步运行稳定后，可执行比对任务以验证源端和目标端数据的一致性。

<strong>验证方法</strong>：
1. 在源端和目标端分别插入测试数据。
2. 在KFS管控平台执行“一致性比对”任务。
3. 查看比对报告，确认无差异记录。

⚠️ <strong>警告</strong>：一致性比对任务可能会消耗一定的系统资源，建议在业务低峰期执行。

## 常见问题与排查

### Q: KFS 支持哪些操作系统和异构数据库版本？
A: KFS支持中标麒麟、银河麒麟及其他Linux操作系统，硬件平台涵盖X86、龙芯、飞腾、鲲鹏等。支持的异构数据源包括多种主流关系型数据库、开源数据库、云数据库及消息队列。具体兼容性建议联系厂商确认。

### Q: 安装 KFS 时需要开放哪些默认端口？
A: 管控平台默认HTTP端口为8089，服务中心默认端口为8090，比对服务默认端口为8091。此外，RMI/JMX端口默认为11000/11001，KUFL端口默认为3112/3113。请确保防火墙已放行这些端口。

### Q: 如何配置 KFS 以实现对特定表或库的同步？
A: 在 `flysync.ini` 的同步任务段中，使用 `property=replicator.filter.replicate.do` 参数指定同步范围。例如，`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有表。若需同步特定表，可指定具体表名。

### Q: 同步链路中断后，KFS 支持断点续传吗？
A: 支持。KFS具有高容错能力，支持断点续传。在数据库重启、主备集群切换或同步软件故障恢复后，KFS可从断点处继续同步，保证数据不丢失。

### Q: 如何验证源端和目标端的数据是否完全一致？
A: 可通过KFS提供的比对服务进行验证。在管控平台执行一致性比对任务，系统将自动扫描源端和目标端的数据差异，并生成比对报告。对于发现的差异数据，KFS还支持自动修复功能。

## 最佳实践

### 资源配额与性能调优
KFS支持资源配额管理，建议在配置中为同步任务设置合理的资源限制，避免同步进程占用过多源端资源。同时，KFS支持多处理器、多线程并行解析和入库，以及小事务合并入库，这些特性可显著提升同步性能。对于大数据量场景，建议启用同步数据传输压缩功能，减少网络带宽占用。

### 断点续传与高可用建议
在生产环境中，建议部署KFS高可用集群。HA集群至少包含2台机器和1个虚拟节点，虚拟节点仅参与仲裁，不承载同步任务。配置时，请确保 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 中的成员集合完全一致，且源端和目标端集群节点不得混列。此外，定期备份 `flysync.ini` 和 `license.dat` 文件，以便在故障时快速恢复。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
