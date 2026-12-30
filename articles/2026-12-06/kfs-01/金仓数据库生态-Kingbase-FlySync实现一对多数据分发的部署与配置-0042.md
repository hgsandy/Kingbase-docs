# 金仓数据库生态｜Kingbase FlySync实现一对多数据分发的部署与配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在为 DBA 和运维工程师提供一套可落地的实操指南，详细阐述如何配置电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)以实现<strong>一对多数据分发</strong>场景。该场景主要面向数据集中共享、异地容灾及数据分析平台建设，通过 KFS 的异构数据同步能力，将源端数据实时、增量地分发至多个目标端。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作的核心目标是构建一个稳定的<strong>一对多分发拓扑</strong>。在该拓扑中，单个源端数据库（如 MySQL、Oracle 或 KingbaseES）作为数据生产者，通过 KFS 捕获变更数据，并将其并行分发至多个异构的目标端数据库。

<strong>关键能力边界</strong>：KFS 基于物理/增量日志解析技术，以事务为单位保证交易完整性和一致性。这意味着在分发过程中，目标端接收到的数据顺序与源端提交顺序严格一致，满足金融级或核心业务场景对数据一致性的严苛要求。

### 1.2 适用版本与环境要求
*   <strong>适用版本</strong>：KFS 的核心同步拓扑能力（包括一对一、一对多、多对一、级联）在标准版中已具备。但<strong>企业版</strong>明确支持“数据实时分发”及湖仓实时汇聚等高级场景。请根据采购合同确认版本规格。
*   <strong>源端/目标端支持</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的异构同步。
*   <strong>网络要求</strong>：源端与所有目标端之间需保持低延迟、高带宽的网络连接。建议配置防火墙白名单，放行 KFS 所需的 RMI、KUFL 及数据库服务端口。

### 1.3 前置检查清单
在开始部署前，请确保完成以下检查：
1.  <strong>数据库账号权限</strong>：源端同步账号需具备读取归档日志或增量日志的权限；目标端同步账号需具备 DDL/DML 执行权限。
2.  <strong>源端日志模式</strong>：确保源数据库已开启归档模式（Archive Log）或增量日志记录功能。
3.  <strong>时间同步</strong>：所有服务器（源端、目标端、KFS 服务器）必须配置 NTP 时间同步，<strong>时间偏差不得超过 5 秒</strong>，否则可能导致事务校验失败。

## 2. KFS 安装与基础部署

KFS 的安装遵循标准命令行形态，建议在 Linux 环境下以普通用户（如 `kfsadmin`）执行，避免使用 root 直接运行服务。

### 2.1 组件安装步骤
1.  <strong>解压安装包</strong>：将 KFS 安装包解压至指定目录。
2.  <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是 KFS 的核心配置入口，定义了源端、目标端及 HA 集群信息。
3.  <strong>校验配置</strong>：执行 `fspm validate` 命令。该命令会校验 `flysync.ini` 的语法正确性，<strong>不带任何参数</strong>。若输出校验通过，方可继续。
4.  <strong>执行安装</strong>：执行 `fspm install`。此步骤会解析配置并初始化 KFS 的运行环境。
5.  <strong>部署 License</strong>：将购买的 `license.dat` 文件复制到 KFS 的安装目录（`install-directory`）下。

### 2.2 服务启动与状态验证
安装完成后，启动同步服务并验证状态。

```bash
# 启动 replicator 服务
replicator start

# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：
执行 `fsrepctl services` 后，应看到关键服务的 `state` 字段显示为 <strong>`ONLINE`</strong>。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件排查原因。

> <strong>💡 建议</strong>：在启动前，务必确认 `flysync.ini` 中的 `install-directory` 路径与 `license.dat` 所在路径一致，否则服务将无法加载授权信息。

## 3. 一对多数据分发配置详解

一对多分发的核心在于<strong>源端 Extract 进程的单一性</strong>与<strong>目标端 Replicat 进程的独立性</strong>。源端只需配置一个 Extract 进程捕获日志，通过配置多个目标端的连接信息，即可实现数据并行分发。

### 3.1 源端 Extract 进程配置（单源）
在 `flysync.ini` 中，源端配置通常标记为 `master` 或 `extractor` 类型。以下是一个标准的源端配置片段示例（适配 KFS 配置规范）：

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
# 关键：定义需要同步的对象范围，例如 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>配置要点</strong>：
*   `role=master`：标识该节点为数据源端。
*   `replication-user`：需具备读取源端日志的权限。
*   `property=replicator.filter.replicate.do`：控制同步范围。一对多分发中，源端只需定义一次同步对象，所有目标端将接收相同的数据集。

### 3.2 目标端 Pump/Replicat 进程配置（多目标）
在一对多场景中，每个目标端都需要独立的配置段。以两个目标端（KES 和 MySQL）为例：

```ini
[kes_slave_1]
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

[mysql_slave_2]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3114
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
```

<strong>配置要点</strong>：
*   每个目标端拥有独立的 `role=slave` 配置段。
*   `master` 字段指向源端 IP，确保所有目标端连接到同一个源端 Extract 进程。
*   `kufl-port` 必须为每个目标端分配不同的端口，避免冲突。

### 3.3 关键参数说明与版本适配
*   <strong>恢复参数</strong>：KFS 默认配置了断点续传机制。`repl_auto_recovery_max_attempts=30` 表示最大重试 30 次；`repl_auto_recovery_delay_interval=60s` 为首次重试延迟；`repl_auto_recovery_reset_interval=300s` 为重置间隔。这些参数确保了在网络抖动时，目标端能自动恢复同步，<strong>无需人工干预</strong>。
*   <strong>版本适配</strong>：若源端为 Oracle 或 SQL Server，需相应调整 `datasource-type` 及对应的配置文件路径（如 `spfile` 或 `mssql.conf`）。

## 4. 验证测试：链路连通性与数据一致性

部署完成后，必须通过标准化流程验证数据分发是否正常。

### 4.1 进程状态验证
在所有目标端服务器上，执行以下命令检查同步进程状态：

```bash
fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：
*   状态应为 <strong>`state: ONLINE`</strong>。
*   观察 `appliedLastSeqno` 字段，该数值应随源端事务提交而<strong>持续增长</strong>。
*   观察 `appliedLatency`，该值应保持在较低水平（通常毫秒级或秒级，视网络而定）。

### 4.2 数据分发验证方法
1.  <strong>源端写入测试数据</strong>：在源端数据库插入一条测试记录。
2.  <strong>目标端核对</strong>：在多个目标端数据库中查询该记录。
3.  <strong>一致性比对</strong>：利用 KFS 管控平台或命令行工具，执行数据一致性比对任务。KFS 支持<strong>数据一致性比对和修复</strong>功能，可自动检测源端与目标端的数据差异并尝试修复。

### 4.3 断点续传与一致性校验
若测试过程中重启 KFS 服务，再次启动后，Replicat 进程应自动从断点处继续同步，无需重新全量搬迁。这得益于 KFS 的<strong>断点续传</strong>机制，它记录了每个目标端的最后同步序列号。

> <strong>⚠️ 警告</strong>：在执行数据一致性修复前，请务必备份目标端数据。虽然 KFS 的修复逻辑基于源端权威数据，但在极端数据冲突场景下，手动确认修复范围是最佳实践。

## 5. 常见问题排查

### Q: KFS 是否所有版本都支持一对多数据分发？
A: KFS 核心能力包含一对多拓扑。但“数据实时分发”及特定高级场景（如湖仓实时汇聚）在<strong>企业版</strong>中明确支持。建议核对具体购买版本的规格说明书。

### Q: 在一对多分发中，如果其中一个目标端网络中断，会影响源端和其他目标端吗？
A: <strong>不会</strong>。KFS 采用分布式架构，单目标端的故障或网络抖动不会阻塞源端数据捕获，也不会影响其他正常目标端的同步。源端 Extract 进程独立于目标端运行，具备高可用性。

### Q: 如何验证数据是否成功分发到了所有指定的目标端？
A: 可通过检查各目标端 Replicat 进程状态（`state: ONLINE`），并利用 KFS 提供的“数据一致性比对”功能，对比源端与各个目标端的关键表数据行数或校验和，确保分发一致性。

### Q: 一对多分发对源端数据库的性能影响有多大？
A: KFS 基于物理/增量日志解析，以事务为单位捕获，对源端业务影响极小。但具体吞吐量、CPU/内存占用率等性能指标需根据实际硬件配置和业务量进行评估，当前文档未提供固定数值，建议进行小规模压测。

### Q: 配置一对多分发时，是否需要为每个目标端创建独立的 Extract 进程？
A: <strong>不需要</strong>。通常只需在源端配置一个 Extract 进程捕获日志，通过配置多个目标端连接信息，实现“一对多”分发。具体配置结构请参考官方配置模板。

## 6. 最佳实践

### 6.1 拓扑规划建议
*   <strong>避免单点故障</strong>：建议源端和目标端均部署 KFS 的高可用（HA）集群。KFS 支持 HA 集群模式，通过 `repl_ha_local_cluster_*` 等参数配置，确保单个节点宕机时，同步服务自动切换，<strong>保障业务连续性</strong>。
*   <strong>网络隔离</strong>：建议将 KFS 管理网络与数据同步网络逻辑隔离，避免同步流量占用管理带宽，影响管控平台访问。

### 6.2 监控与维护建议
*   <strong>利用管控平台</strong>：KFS 提供统一的可视化管控平台。建议通过管控平台监控所有同步链路的 `appliedLatency` 和 `state`。
*   <strong>定期清理日志</strong>：虽然 KFS 支持断点续传，但建议定期清理源端过期的归档日志，避免磁盘写满。
*   <strong>版本升级</strong>：在进行 KFS 版本升级时，建议先在非生产环境模拟一对多拓扑，验证配置兼容性后再执行生产环境升级。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
