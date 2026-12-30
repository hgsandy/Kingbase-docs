# 金仓数据库生态｜Kingbase FlySync级联同步配置：源端中间端到目标端

在跨地域部署或复杂异构数据流转场景中，单跳同步往往难以满足架构需求。电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）支持<strong>级联同步拓扑</strong>，通过构建多个“一对一”单向链路，实现从源端（Source）到中间端（Middle/转发端）再到目标端（Target）的数据多级流转。这种架构特别适用于需要将数据先汇聚至中心节点，再分发至边缘节点，或进行跨库类型转换的场景。

本文将指导运维工程师如何配置 KFS 实现级联同步。核心逻辑在于正确定义每个节点的 `role`（master/slave）及 `replication-host/port` 参数。中间端需同时配置为下游的 master 和上游的 slave，从而形成数据转发链。

## 1. 操作目标

### 1.1 适用场景与环境

本指南适用于以下环境：
- <strong>网络环境</strong>：源端、中间端、目标端之间网络互通，端口无防火墙拦截。
- <strong>数据库环境</strong>：支持多种主流数据库及数据源，例如 Oracle -> KingbaseES -> MySQL 的跨平台同步。
- <strong>KFS 版本</strong>：基于标准命令行形态部署的 KFS 实例。

<strong>适用场景</strong>：
1. <strong>数据汇聚与分发</strong>：多个源端数据先同步至中间端进行清洗或聚合，再同步至最终目标端。
2. <strong>跨地域容灾</strong>：源端数据先同步至本地中间端，再同步至异地灾备中心。
3. <strong>异构转换</strong>：利用中间端作为转换枢纽，解决源端与目标端类型差异较大的问题。

### 1.2 级联同步拓扑定义

级联同步并非单一链路，而是由多个一对一链路串联而成：
- <strong>链路 1（源->中）</strong>：源端作为 `master`，中间端作为 `slave`。
- <strong>链路 2（中->目标）</strong>：中间端作为 `master`，目标端作为 `slave`。

KFS 支持在级联场景下<strong>控制中间节点的数据是否同步</strong>，这为灵活的数据路由提供了基础。

## 2. 环境准备

### 2.1 系统与服务要求

确保所有节点（源、中、目标）满足以下基础要求：
- 操作系统：Linux（CentOS/RedHat/Ubuntu 等主流发行版）。
- 用户权限：使用非 root 用户进行 KFS 安装与配置，建议创建专用用户如 `kfs_user`。
- 资源预留：根据数据量预留足够的磁盘空间和内存。

### 2.2 网络与端口前置检查

级联同步涉及多个通信端口，需确保以下端口在源、中、目标节点间开放：
- <strong>RMI/JMX 端口</strong>：默认 `11000`/`11001`，用于服务间通信。
- <strong>KUFL 端口</strong>：默认 `3112`/`3113`，用于日志捕获与传输。
- <strong>管控/服务端口</strong>：默认 `8089`（管控平台）、`8090`（服务中心）、`8091`（比对服务）。
- <strong>数据库端口</strong>：源端数据库端口（如 Oracle 1521, MySQL 3306）及目标端数据库端口。

⚠️ <strong>警告</strong>：请确保防火墙允许上述端口通信，否则会导致链路建立失败或同步中断。

### 2.3 数据库前置条件

- <strong>源端</strong>：开启归档日志（Archivelog），确保有足够权限读取日志的用户（如 `sync_user`）。
- <strong>中间端</strong>：若中间端也是目标端，需创建接收数据的库和用户；若仅作为转发，需确保 KFS 服务正常运行。
- <strong>目标端</strong>：创建目标库及接收用户，确保表结构已创建或允许 KFS 自动建表（视配置而定）。

## 3. 安装部署

### 3.1 中间端 KFS 服务部署

中间端是级联同步的核心枢纽，需完成标准安装流程：

1. <strong>解压安装包</strong>：
   ```bash
   tar -zxvf KFS_Linux_x64.tar.gz
   ```

2. <strong>编写配置文件</strong>：
   在安装用户 `$HOME` 下创建 `flysync.ini`。中间端需同时配置上游链路（作为 slave）和下游链路（作为 master）。

   ```ini
   [defaults]
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   # HA 配置示例，若无需 HA 可简化
   repl_ha_cluster_mode=false

   # 上游链路：作为 slave 接收来自源端的数据
   [kes_slave_upstream]
   role=slave
   master=DB_HOST  # 源端 IP
   master-kufl-port=3112
   members=DB_HOST
   kufl-port=3113
   replication-host=DB_HOST
   replication-port=54321
   replication-user=sync_user
   replication-password=<占位符>
   datasource-type=kingbase

   # 下游链路：作为 master 向目标端发送数据
   [mysql_master_downstream]
   role=master
   master=DB_HOST
   members=DB_HOST
   kufl-port=3114
   replication-host=DB_HOST
   replication-port=3306
   replication-user=sync_user
   replication-password=<占位符>
   datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
   enable-heterogeneous-master=true
   ```

3. <strong>执行安装</strong>：
   ```bash
   fspm validate
   fspm install
   ```

4. <strong>复制 License</strong>：
   将 `license.dat` 复制到 `install-directory` 下。

5. <strong>启动服务</strong>：
   ```bash
   replicator start
   ```

### 3.2 验证中间端服务状态

安装完成后，需验证服务是否正常运行：

```bash
fsrepctl services
```

预期结果：
- 看到 `state: ONLINE` 表示服务正常。
- 若状态为 `ERROR` 或 `OFFLINE`，请检查 `fsrepsvc.log` 日志。

<strong>验证方法</strong>：
执行 `fsrepctl -service <服务名> status`，确认状态为 `ONLINE`。

## 4. 配置步骤

### 4.1 源端 (Source) 配置：定义 Master 角色

源端只需配置为 `master`，指向中间端。

```ini
[oracle_master]
role=master
master=DB_HOST  # 中间端 IP
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST  # 中间端 IP
replication-port=3113      # 中间端 KUFL 端口
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
```

<strong>关键点</strong>：`replication-host` 必须指向中间端的 KUFL 监听端口，而非数据库端口。

### 4.2 中间端 (Middle) 配置：双重角色定义

中间端的配置已在第 3 节展示，核心在于<strong>分段配置</strong>：
- 一个段（如 `[kes_slave_upstream]`）定义 `role=slave`，接收源端数据。
- 另一个段（如 `[mysql_master_downstream]`）定义 `role=master`，向目标端发送数据。

<strong>控制中间节点同步行为</strong>：
根据规格清单，KFS 支持在级联场景下控制中间节点的数据是否同步。这通常通过 `datasource-type` 和 `enable-heterogeneous-master` 等参数间接实现。若需中间端仅转发而不持久化存储业务数据，需确保中间端的 `slave` 段不配置目标数据库连接，或配置为内存转发模式（具体参数需参考版本文档）。

### 4.3 目标端 (Target) 配置：定义 Slave 角色

目标端只需配置为 `slave`，指向中间端。

```ini
[mysql_slave]
role=slave
master=DB_HOST  # 中间端 IP
master-kufl-port=3114  # 中间端下游 KUFL 端口
members=DB_HOST
kufl-port=3115
replication-host=DB_HOST
replication-port=3114
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
```

### 4.4 关键参数详解与版本适配

- `role`：`master` 表示数据源，`slave` 表示数据接收者。
- `replication-host/port`：指定对端 KFS 服务的 KUFL 端口，<strong>非</strong>数据库端口。
- `enable-heterogeneous-master`：在异构同步中，建议设为 `true` 以启用异构转换能力。

<strong>版本适配</strong>：
不同版本的 KFS 在参数命名上可能略有差异。若遇到参数不识别错误，请查阅对应版本的《部署配置手册》。

## 5. 验证测试

### 5.1 链路连通性验证

在源端和中间端分别执行：

```bash
fsrepctl wait -state ONLINE -limit 60
```

预期结果：
- 命令在 60 秒内返回，表示链路建立成功。
- 若超时，检查网络连通性及 `replication-host/port` 配置。

### 5.2 数据同步一致性验证

1. 在源端插入测试数据。
2. 在中间端和最终目标端查询该数据。
3. 使用 KFS 比对服务（默认端口 8091）进行数据校验。

<strong>验证方法</strong>：
观察 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否在合理范围内。

### 5.3 中间节点转发状态检查

在中间端检查上游和下游链路的状态：

```bash
fsrepctl services
```

预期结果：
- 上游链路（slave）状态为 `ONLINE`。
- 下游链路（master）状态为 `ONLINE`。
- 若任一链路为 `ERROR`，需检查对应段的配置及日志。

## 6. 常见问题

### 6.1 中间端日志报错连接超时

<strong>Q: 中间端日志显示连接源端或目标端超时？</strong>
<strong>A:</strong> 检查 `replication-host` 和 `replication-port` 是否正确指向对端 KFS 的 KUFL 端口，而非数据库端口。同时确认防火墙是否放行 KUFL 端口（默认 3112+）。

### 6.2 级联延迟过高排查

<strong>Q: 级联同步相比单跳同步，延迟明显增加？</strong>
<strong>A:</strong> 级联同步的延迟是各跳延迟之和。建议：
1. 分别监控源->中 和 中->目标 的 `appliedLatency`。
2. 检查中间端服务器资源（CPU/IO）是否成为瓶颈。
3. 确保网络带宽充足，避免拥塞。

### 6.3 异构数据类型转换失败

<strong>Q: Oracle 到 MySQL 的级联同步中，某些字段类型转换失败？</strong>
<strong>A:</strong> 异构转换能力取决于每一跳的配置。建议先在单跳场景下验证兼容性，再评估级联累积影响。检查 `property=replicator.filter.replicate.do` 是否排除了不支持的表。

### 6.4 中间端重启后链路断开

<strong>Q: 中间端重启后，上下游链路需重新配置？</strong>
<strong>A:</strong> 重启后 KFS 服务需重新启动。若配置正确，`replicator start` 后应自动重连。若未重连，检查 `flysync.ini` 是否完整，特别是 `members` 和 `master` 参数。

### 6.5 如何确认中间节点是否开启了数据转发

<strong>Q: 如何确认中间节点是否开启了数据转发？</strong>
<strong>A:</strong> 检查中间端 `flysync.ini` 中是否同时存在 `role=slave` 和 `role=master` 的配置段。若存在，且下游 `master` 段的 `replication-host` 指向最终目标端，则表明已配置转发。具体是否持久化存储需参考版本文档中的“中间节点数据同步控制”参数。

## 7. 最佳实践

### 7.1 级联拓扑的性能监控建议

<strong>💡 建议</strong>：
建立分层监控体系。分别监控每一跳的 `appliedLatency` 和 `throughput`。级联总延迟为各跳之和，定位瓶颈时应先检查延迟最高的那一跳。使用 KFS 管控平台（默认端口 8089）可视化查看链路状态。

### 7.2 高可用与故障切换策略

<strong>💡 建议</strong>：
对于关键业务，建议在源端和目标端部署 KFS HA（高可用）集群。中间端若为单点，需确保其稳定性。若中间端故障，级联链路将中断，需人工介入修复或切换至备用链路。KFS 的 HA 机制依赖于半数以上节点在线，未达半数时不会选主，因此需合理配置节点数量。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
