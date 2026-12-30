# 金仓数据库生态｜Kingbase FlySync增量数据同步：拓扑构建与配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2ff2976c-a547-458b-9436-def57c2bb6c0.webp)

本文档旨在指导已采购<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的DBA和运维工程师，在异构数据环境下完成增量同步链路的搭建与验证。操作目标是通过构建正确的源/目标拓扑，配置KUFL传输及日志捕获参数，实现<strong>亚秒级低延迟</strong>的事务级一致性保护，并利用断点续传机制保障高可用。

## 1. 操作目标

### 1.1 本文档适用范围
本指南适用于基于<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的企业级数据同步场景，特别是异地容灾、数据共享分发及云迁移等需求。KFS作为独立于数据库运行的数据集成平台，不承载业务数据存储与查询，与KingbaseES（KES）互补。本文重点解决异构环境下的实时增量同步部署问题。

### 1.2 预期达成效果
成功部署后，您将构建一条稳定、低延迟的异构增量同步链路。预期达成以下效果：
- <strong>低延迟</strong>：在典型网络环境下，实现<strong>最小50ms</strong>的数据同步延迟。
- <strong>高一致性</strong>：以事务为单位，完全保证源端与目标端的数据交易完整性和一致性。
- <strong>高可用</strong>：支持断点续传，在节点故障重启或主备切换后自动恢复同步。

## 2. 环境准备

### 2.1 系统与环境要求
在开始部署前，请确保目标服务器满足基础系统要求。虽然具体OS版本依赖实际部署环境，但建议采用主流Linux发行版，并确保网络互通。

### 2.2 前置检查清单
- <strong>网络连通性</strong>：确保源数据库、目标数据库及KFS部署节点之间的网络延迟在可接受范围内，特别是<strong>KUFL端口（默认3112）</strong>和<strong>RMI端口（默认11000）</strong>需双向开放。
- <strong>数据库日志模式</strong>：源端数据库必须开启物理日志归档模式，以便KFS进行日志解析。
- <strong>权限配置</strong>：KFS安装用户需具备对安装目录的读写权限，以及读取源端日志文件的权限。

### 2.3 版本适配性说明
本文档基于<strong>V002R002B20240526</strong>及企业版特性编写。KFS版本序列与数据库产品相互独立，具体兼容性建议向厂商确认。

## 3. 安装部署

### 3.1 KFS 组件安装步骤
请遵循标准命令行形态进行安装，避免臆造脚本。

1. <strong>解压安装包</strong>：将KFS安装包解压至指定目录。
2. <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3. <strong>校验配置</strong>：执行 `fspm validate`（整行不带参数）校验 `flysync.ini` 的语法正确性。
4. <strong>执行安装</strong>：运行 `fspm install` 完成组件部署。
5. <strong>部署License</strong>：复制 `license.dat` 到 `install-directory`。

⚠️ <strong>警告</strong>：请勿使用 `start.sh` 或 `<安装包解压目录>/tools` 等未文档化的路径，严禁 `export KFS_HOME` 等不存在的环境变量配置，所有配置应写入 `flysync.ini` 的 `[defaults]` 段，由 `fspm install` 自动更新 profile-script。

### 3.2 预期结果与验证
安装完成后，启动同步服务并验证状态。

```bash
# 启动 replicator 服务
replicator start

# 验证服务状态
fsrepctl services
```

<strong>预期结果</strong>：执行 `fsrepctl services` 后，应看到相关服务的 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志。

## 4. 配置步骤：拓扑构建与参数调优

### 4.1 拓扑结构规划
KFS支持一对一、一对多、多对一、级联、双向等任意组合拓扑。在配置前，请明确源端（Master）与目标端（Slave）的角色。

### 4.2 关键配置文件详解
核心配置文件为 `flysync.ini`。每个服务段必须包含以下关键键值，以确保日志捕获和传输正常。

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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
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

<strong>关键参数说明</strong>：
- `kufl-port`：KUFL加密跟踪文件传输端口，默认3112。
- `repl_auto_recovery_*`：恢复参数，默认 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册中的其他数值仅为示例，请以默认值为准。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.3 性能与安全参数配置
- <strong>延迟优化</strong>：KFS基于物理日志解析，<strong>大数据量下可实现亚秒级同步</strong>。同步进程对源系统CPU占用率控制在<strong>5%以内</strong>。
- <strong>加密传输</strong>：KUFL文件采用内部统一格式加密传输，确保数据安全。
- <strong>HA配置</strong>：若启用高可用，需在 `config.properties`（仅HA包conf目录）中配置 `groupId`、`nodeId` 和 `nodeLists`。

⚠️ <strong>警告</strong>：HA拓扑至少需2台机器加1个可ping通的虚拟节点。虚拟节点 `nodeId` 端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。`repl_ha_local_cluster_server_lists`（目标端）与 `repl_ha_master_cluster_server_lists`（源端）不得混列成员。

## 5. 验证测试

### 5.1 链路连通性验证
启动服务后，使用官方支持的等待命令验证状态。

```bash
# 等待服务进入ONLINE状态，最长等待300秒
fsrepctl wait -state ONLINE -limit 300
```

<strong>预期结果</strong>：命令执行后应看到 `state: ONLINE` 输出，表明同步链路已连通。

### 5.2 增量同步功能验证
在源端执行DML（增删改）和DDL（表结构变更）操作，观察目标端数据变化。

<strong>验证方法</strong>：
- 检查目标端数据是否实时同步。
- 查看日志中的 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在预期范围内。
- 确认同步状态为 `state: ONLINE`，而非 `running` 或 `active`。

### 5.3 高可用与断点续传验证
模拟节点故障或主备切换，验证KFS的断点续传能力。

<strong>预期结果</strong>：故障恢复后，同步自动从断点处继续，<strong>完全保证交易完整性和一致性</strong>，无需人工干预重传。

## 6. 常见问题

### Q: KFS 增量同步的最低延迟是多少？对源数据库性能影响大吗？
A: KFS支持亚秒级同步，最小延迟可达50ms。同步进程对源系统CPU占用率在5%以内，对业务影响极小。

### Q: 如果同步链路中断，重启后能否自动恢复？
A: 可以。KFS支持断点续传功能，在节点故障重启或数据库主备集群切换后，能自动从断点处继续同步，保证数据一致性。

### Q: KFS 支持哪些异构数据库的增量同步？
A: KFS面向异构数据平台，支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体兼容性建议联系厂商确认。

### Q: 默认端口是多少？如何配置以符合企业安全规范？
A: 管控平台默认端口8089，服务中心8090，比对服务8091。KUFL端口默认3112，RMI端口默认11000。建议根据实际网络规划修改默认端口以增强安全性。

### Q: 如何验证增量同步是否正常工作？
A: 可通过在源端执行DML/DDL操作，观察目标端数据是否实时同步，并检查KFS监控面板或日志中的延迟指标和一致性校验结果。

## 7. 最佳实践

### 7.1 监控与告警配置建议
建议定期监控 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。重点关注 `state: ONLINE` 状态及 `appliedLatency` 指标。

💡 <strong>建议</strong>：将同步延迟阈值设置为1秒，一旦超过立即告警，以便快速定位网络或源端性能瓶颈。

### 7.2 异构同步性能调优经验
- <strong>网络优化</strong>：确保KUFL传输网络带宽充足，避免丢包导致重传。
- <strong>源端配置</strong>：确保源端数据库归档日志保留策略合理，避免因日志清理导致同步中断。
- <strong>资源隔离</strong>：KFS部署节点应与业务数据库节点资源隔离，防止资源争抢影响同步性能。

<strong>极限同步性能</strong>：单个数据源日增归档量≤5TB。全量搬迁性能对外口径为文档给出的全量搬迁口径，具体性能受硬件配置和网络环境影响。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
