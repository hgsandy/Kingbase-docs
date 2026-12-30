# 金仓数据库生态｜Kingbase FlySync异构实时集成：多拓扑部署与配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在为DBA和运维工程师提供一份可落地的 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 部署与配置指南。KFS 是一款基于增量日志解析技术的实时数据同步产品，面向同城/异地灾备、平滑迁移及数据集中共享场景。通过本文，读者将掌握如何在一对一、一对多或级联拓扑中完成 KFS 的安装、HA 集群配置及链路验证，实现异构数据源间大规模增量数据的任意方向流转。

## 1. 操作目标

### 1.1 本文适用场景
本文适用于需要将多种主流关系型数据库、开源数据库、云数据库及消息队列进行实时同步的场景。无论是构建高可用灾备架构，还是实施异构数据库间的平滑迁移，KFS 均能提供低延迟、高容错的数据集成方案。

### 1.2 预期成果
完成部署后，您将拥有一个稳定运行的 KFS 同步链路，具备以下核心能力：
*   <strong>低延迟同步</strong>：最小数据同步延迟可低至 <strong>50ms</strong>。
*   <strong>高容错与断点续传</strong>：支持数据库重启、主备集群切换及软件故障恢复后的自动断点续传。
*   <strong>可视化管控</strong>：通过统一管控平台实时监控同步状态，确保数据一致性。

## 2. 环境准备

### 2.1 系统与环境要求
KFS 服务端需部署在 Linux 环境中。建议确保服务器网络策略开放以下关键端口，以保障管控服务与同步链路通信：
*   <strong>管控平台</strong>：默认 HTTP 端口 <strong>8089</strong>。
*   <strong>服务中心</strong>：默认端口 <strong>8090</strong>。
*   <strong>比对服务</strong>：默认端口 <strong>8091</strong>。
*   <strong>RMI 端口</strong>：默认 <strong>11000</strong>（用于组件间通信）。
*   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>（用于日志捕获通信）。

⚠️ <strong>注意</strong>：HA 集群配置示例中常出现 8081 端口，该端口为集群内部通信或示例配置端口，并非管控平台默认访问端口。请严格区分管控端口与集群内部端口，避免防火墙策略配置错误。

### 2.2 支持的数据源清单
KFS 支持广泛的异构数据源，具体兼容性建议联系厂商确认。
*   <strong>源端支持</strong>：包括 Oracle (10g-19c, 支持 RAC/DataGuard)、MySQL (5.5.48-8.0, 支持集群)、MariaDB、SQL Server (2008-2022, 支持集群)、多种主流数据库及数据源等。
*   <strong>目标端支持</strong>：包括 Oracle、MySQL、MariaDB、SQL Server、多种主流数据库及数据源、国产数据库、DB2、Kafka、Greenplum、PostgreSQL 及各类云数据库等。

### 2.3 前置检查清单
1.  确认源端数据库已开启归档日志（Archive Log）及补充日志（Supplemental Log）。
2.  创建专用的同步账号，并赋予读取归档日志及目标库写入权限。
3.  检查源端 CPU 负载，KFS 同步进程对源系统的 CPU 占用率建议控制在 <strong>5% 以内</strong>。

## 3. 安装部署

### 3.1 安装目录与变量配置
请在安装用户 `$HOME` 目录下解压安装包，并初始化基础配置。

```bash
# 1. 解压安装包
tar -zxvf kfs-install-package.tar.gz

# 2. 创建基础配置文件 flysync.ini
# 在 $HOME 目录下创建 flysync.ini，写入 defaults 段
```

在 `flysync.ini` 的 `[defaults]` 段中，必须配置安装目录、环境变量脚本路径及 RMI 端口。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

### 3.2 KFS-HA 集群节点配置（高可用部署）
若需部署高可用集群，需在 `flysync.ini` 中配置 HA 集群参数。HA 集群至少需要 2 台物理机器加 1 个虚拟节点。

⚠️ <strong>警告</strong>：目标端（Slave）的 `repl_ha_local_cluster_*` 参数与源端（Master）的 `repl_ha_master_cluster_*` 参数不得混用。目标端集群列表仅包含目标集群成员，源端集群列表仅包含源集群成员。

```ini
# 示例：配置目标端 HA 集群
[defaults]
# ... 其他默认配置 ...
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
# 目标端集群成员列表（IP:端口::优先级）
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
repl_ha_local_cluster_node_id=DB_HOST:8081::100

# 源端集群信息（用于 HA 切换时识别源端）
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

在 HA 包的 `conf` 目录下，还需配置 `config.properties`，仅包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

### 3.3 关键端口说明与防火墙策略
确保防火墙开放以下端口：
*   <strong>8089/8090/8091</strong>：用于 Web 管控平台访问。
*   <strong>11000/11001</strong>：RMI/JMX 通信端口。
*   <strong>3112</strong>：KUFL 日志捕获端口。
*   <strong>8081</strong>：HA 集群内部通信端口（示例值，实际需根据配置调整）。

## 4. 配置步骤

### 4.1 同步服务初始化
执行 `fspm validate` 校验配置文件，随后安装服务。

```bash
# 1. 校验配置
fspm validate

# 2. 安装服务
fspm install

# 3. 复制 license.dat 到安装目录
cp license.dat /opt/kfs/install/

# 4. 启动同步服务
replicator start
```

### 4.2 异构数据源连接配置
在 `flysync.ini` 中定义具体的源端（Master）和目标端（Slave）连接信息。

<strong>源端配置示例（MySQL Master）：</strong>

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
# 同步范围控制
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>目标端配置示例（KingbaseES Slave）：</strong>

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

### 4.3 拓扑结构配置示例
KFS 支持一对一、一对多、多对一及级联拓扑。以上述配置为例，若需实现 <strong>一对多</strong>（一个 MySQL 源同步到多个 KingbaseES 目标），只需在 `flysync.ini` 中增加多个 `[slave]` 段，每个段指向不同的目标库地址，但共享同一个 `[master]` 配置。

💡 <strong>建议</strong>：对于 <strong>DDL 语句同步</strong>，KFS 原生支持。在配置 `enable-heterogeneous-master=true` 时，确保源端和目标端的字符集兼容，以避免结构同步错误。

## 5. 验证测试

### 5.1 服务状态检查
启动服务后，使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看服务状态，应看到 state: ONLINE
fsrepctl services
```

<strong>预期结果</strong>：输出中各组件状态应为 `state: ONLINE`。若显示 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

### 5.2 同步链路连通性验证
使用 `fsrepctl wait` 命令等待服务达到在线状态。

```bash
# 等待最多 60 秒，直到状态为 ONLINE
fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：命令返回成功，且无报错信息。

### 5.3 实时同步延迟与数据一致性验证
1.  <strong>延迟验证</strong>：在源端插入一条记录，在目标端查询，观察时间差。KFS 最小延迟可达 <strong>50ms</strong>，具体表现受网络及源端 IO 影响。
2.  <strong>一致性验证</strong>：通过管控平台（默认端口 8089）进入“数据一致性”模块，执行比对任务。KFS 支持数据一致性比对和修复，可自动检测并修复差异数据。

## 6. 常见问题

### Q: KFS 的管控平台默认端口是多少？HA 集群配置中的 8081 端口是做什么的？
A: 管控平台默认 HTTP 端口为 <strong>8089</strong>，服务中心为 <strong>8090</strong>，比对服务为 <strong>8091</strong>。HA 集群节点配置中的 8081 端口通常用于集群内部通信或作为示例配置端口，并非管控平台的默认访问端口。请根据实际网络策略开放相应端口，避免混淆。

### Q: KFS 支持的最小同步延迟是多少？在低配环境下性能如何？
A: KFS 的最小数据同步延迟可低至 <strong>50ms</strong>。关于低配环境下的具体吞吐量数据，建议在生产环境中根据源端日志量（单源日增≤5TB）合理分配资源，并启用资源配额功能，确保同步进程 CPU 占用率控制在 <strong>5% 以内</strong>。

### Q: 如果数据库发生主备切换，KFS 同步链路会中断吗？
A: 不会。KFS 具备高容错能力，支持 <strong>断点续传</strong>。在数据库重启、主备集群切换或同步软件故障恢复后，KFS 能够自动从断点处继续同步，无需人工干预重启任务。

### Q: KFS 是否支持 Oracle 的无侵入式日志解析？
A: 是的，KFS 支持对 Oracle 数据库进行 <strong>无侵入式远程日志解析</strong>。无需在源端安装额外的 Agent 或修改数据库配置，降低了部署复杂度并减少了对源库性能的影响。

### Q: 异构数据同步中，如何处理 DDL 语句？
A: KFS 原生支持 DDL 语句的同步。在配置同步任务时，确保开启 DDL 同步选项（通常由 `enable-heterogeneous-master` 等参数控制），KFS 将自动解析并执行源端的 DDL 操作，保持目标端结构一致。

## 7. 最佳实践

### 7.1 资源配额与性能调优
为避免同步进程占用过多源端资源，建议在 `flysync.ini` 中配置资源配额。
*   <strong>CPU 限制</strong>：将同步进程 CPU 占用率限制在 <strong>5% 以内</strong>。
*   <strong>带宽限制</strong>：在带宽受限场景下，启用数据传输压缩功能，减少网络开销。

### 7.2 监控与告警建议
利用 KFS 提供的统一可视化管控平台，建立以下监控指标：
*   <strong>同步延迟</strong>：监控 `appliedLatency`，确保延迟在可接受范围内。
*   <strong>序列号增长</strong>：监控 `appliedLastSeqno`，确保其持续增长，无停滞现象。
*   <strong>服务状态</strong>：监控组件状态，确保无 `ERROR` 或 `OFFLINE` 状态。

### 7.3 数据一致性保障策略
*   <strong>定期比对</strong>：在生产环境非高峰期，定期执行数据一致性比对任务。
*   <strong>自动修复</strong>：开启自动修复功能，对于可自动修复的差异数据，KFS 将自动进行修正，确保源端与目标端数据一致。
*   <strong>全量搬迁注意</strong>：KFS 的极限同步性能针对增量数据（单源日增归档量≤5TB）。全量搬迁时，需关注网络带宽和源库 IO 压力，建议分批次进行，避免对源库造成过大冲击。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
