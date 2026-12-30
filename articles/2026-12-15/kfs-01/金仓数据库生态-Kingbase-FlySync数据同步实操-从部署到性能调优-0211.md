# 金仓数据库生态｜Kingbase FlySync数据同步实操：从部署到性能调优

本文旨在指导已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，完成从环境准备、安装部署到[性能调优](https://docs.kingbase.com.cn/cn/KES-V9R1C10/perf/db-optimization/性能问题调优/)的完整实操。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，主要面向同城/异地灾备、平滑迁移及数据共享分发等场景。通过本文，读者将掌握如何建立稳定的异构数据同步链路，并在面对高并发或大数据量同步时，通过关键配置优化延迟和资源占用，确保同步链路的健康状态及数据一致性。

## 1. 环境准备与前置检查

在开始安装前，必须确保源端和目标端环境满足KFS的运行要求。KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为数据源，因此在环境准备阶段，核心任务是确认数据库的日志模式及网络连通性。

### 1.1 系统与环境要求

KFS服务端运行在Linux操作系统上。虽然具体版本适配性需参考官方文档，但通常需确保系统具备JDK环境（建议JDK 8及以上版本）。网络方面，需确保KFS服务端与源/目标数据库之间，以及KFS各节点之间（HA部署时）的网络互通。

<strong>关键端口白名单</strong>：
- <strong>11000/11001</strong>：RMI/JMX管理端口
- <strong>3112</strong>：KUFL中间件端口
- <strong>8081</strong>：HA部署示例端口（具体默认管控端口需参考对应版本的技术资料）

⚠️ <strong>注意</strong>：HA部署中示例端口为8081，若生产环境使用不同端口，请确保防火墙放行。

### 1.2 数据库前置检查

不同源数据库需开启特定的日志模式以支持CDC（变更数据捕获）：
- <strong>Oracle</strong>：需开启归档模式（Archive Log），并配置 supplemental log。
- <strong>MySQL/MariaDB</strong>：需开启 binlog，格式建议为 ROW。
- <strong>KingbaseES/PostgreSQL</strong>：需开启 WAL 日志，并配置 `wal_level = logical`。
- <strong>SQL Server</strong>：需启用数据库级 CDC 或事务日志读取权限。

<strong>验证方法</strong>：
在源数据库执行相应查询，确认日志模式已开启。例如，MySQL执行 `SHOW VARIABLES LIKE 'log_bin';` 应返回 `ON`。

## 2. KFS安装部署实操

KFS的安装采用命令行方式，核心流程包括解压、配置、校验、安装及启动。以下以标准安装链路为例。

### 2.1 安装步骤

1. <strong>解压安装包</strong>
   将安装包解压至目标目录，例如 `/opt/kfs`。

2. <strong>编写配置文件</strong>
   在安装用户的 `$HOME` 目录下创建 `flysync.ini`。这是KFS的核心配置文件，需包含 `[defaults]`、源端服务段（如 `[mysql_master]`）和目标端服务段（如 `[kes_slave]`）。

   ```ini
   [defaults]
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   # HA相关配置，示例端口8081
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

   <strong>预期结果</strong>：配置文件语法正确，无拼写错误。

3. <strong>校验配置</strong>
   执行 `fspm validate` 命令（整行不带参数），校验 `flysync.ini` 的合法性。

4. <strong>执行安装</strong>
   执行 `fspm install` 命令，将配置写入系统环境。

5. <strong>部署License</strong>
   将 `license.dat` 复制到 `install-directory` 目录下。

6. <strong>启动服务</strong>
   执行 `replicator start` 启动同步服务。

   <strong>验证方法</strong>：
   执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志。

### 2.2 HA部署注意事项

若需部署高可用（HA）集群，需额外配置 `config.properties` 文件，该文件位于HA包的 `conf` 目录下。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>注意</strong>：
1. <strong>节点一致性</strong>：`config.properties` 中的 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 列出的集群成员完全一致，不得混列源端和目标端机器。
2. <strong>虚拟节点</strong>：HA至少需2台物理机加1个虚拟节点。虚拟节点的端口应设为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步任务。
3. <strong>选主条件</strong>：未达到半数节点在线时，HA不会进行选主切换。

## 3. 关键配置与性能调优

KFS具备高性能实时同步能力，最小数据同步延迟可达 <strong>50ms</strong>，单个数据源日增归档量极限可达 <strong>≤5TB</strong>。调优的核心在于平衡并行度、资源配额与IO瓶颈。

### 3.1 并行解析与多线程优化

KFS支持多处理器、多线程并行解析。通过配置 `parallel_threads` 参数，可以显著提升解析吞吐量。

- <strong>操作建议</strong>：根据服务器CPU核心数调整并行线程数。
- <strong>资源监控</strong>：同步进程对源系统的CPU占用率应控制在 <strong>5%以内</strong>。若CPU占用过高，应减少并行线程数或检查是否同步了过多高频更新的小表。

### 3.2 小事务合并入库

针对OLTP系统中小事务频繁的特点，开启小事务合并功能至关重要。

- <strong>原理</strong>：将多个小事务合并为一个批量提交，减少目标端的IO开销。
- <strong>预期效果</strong>：显著提升目标端写入效率，降低数据库锁竞争。
- <strong>配置</strong>：在 `flysync.ini` 中确保相关合并参数已启用（具体参数名依版本而定，通常默认开启或需显式配置合并阈值）。

### 3.3 传输压缩与KUFL优化

KFS使用KUFL作为中间件进行数据传输。启用KUFL中间文件存储/传输压缩，可有效降低网络带宽占用。

- <strong>适用场景</strong>：跨机房、异地灾备或带宽受限的网络环境。
- <strong>验证方法</strong>：监控网络IO指标，确认压缩后带宽使用率下降，且同步延迟未因解压CPU开销而显著增加。

### 3.4 自动恢复参数调优

KFS支持同步软件故障自动恢复。默认恢复参数如下，可根据网络稳定性进行调整：

- `repl_auto_recovery_max_attempts=30`（最大重试次数，示例值）
- `repl_auto_recovery_delay_interval=60s`（重试间隔，示例值）
- `repl_auto_recovery_reset_interval=300s`（重置间隔，示例值）

⚠️ <strong>注意</strong>：上述参数为示例值，生产环境中应根据实际网络延迟和故障频率进行调整，避免频繁重试导致日志堆积。

## 4. 验证测试与故障恢复

部署完成后，需通过链路验证、数据校验和故障模拟来确保同步链路的可靠性。

### 4.1 链路健康状态验证

- <strong>连通性测试</strong>：使用KFS控制台或命令行工具测试源/目标库连接。
- <strong>同步状态监控</strong>：
  - 执行 `fsrepctl status` 查看同步状态。
  - <strong>关键指标</strong>：状态应为 `state: ONLINE`，`appliedLastSeqno` 持续增长，`appliedLatency` 保持在低位（如50ms级别）。
  - <strong>禁止使用</strong>：不要使用 `running`、`active` 或 `UP` 等非标准状态描述。

### 4.2 数据校验与修复

KFS支持图形化界面、命令行、MD5模式、全量及抽样等多种数据校验方式，并支持自动修复差异数据。

- <strong>操作</strong>：定期运行全量或抽样校验任务。
- <strong>修复</strong>：若发现差异，可启用自动修复功能。
- <strong>验证方法</strong>：查看校验报告，确认差异数据已修复，且修复后源端与目标端数据一致。

### 4.3 高可用与断点续传验证

- <strong>故障模拟</strong>：模拟数据库重启、主备集群切换或同步软件故障。
- <strong>断点续传验证</strong>：故障恢复后，检查同步是否自动从断点继续，而非重新开始。
- <strong>预期结果</strong>：服务自动恢复，数据无丢失，延迟迅速回落至正常水平。

## 5. 常见问题与最佳实践

### 5.1 常见问题FAQ

### Q：同步延迟突然升高如何处理？
A：检查网络带宽是否饱和、目标端写入是否存在瓶颈、源端是否存在未提交的大事务。尝试调整并行度或启用小事务合并功能。

### Q：源端CPU占用过高（超过5%）？
A：减少并行线程数，检查是否同步了过多小表或高频更新表。启用KUFL传输压缩以减少源端解析压力。

### Q：异构数据源类型不支持或连接失败？
A：确认源/目标库版本是否在支持列表中（如Oracle 10g-19c, MySQL 5.5-8.0等）。检查驱动版本及同步用户权限（CDC读取权限）。

### Q：HA部署中端口冲突如何解决？
A：修改默认端口（如HA端口8081、RMI 11000、KUFL 3112）并在 `flysync.ini` 和 `config.properties` 中同步更新，确保防火墙放行新端口。

### Q：数据校验发现不一致，如何修复？
A：使用KFS数据校验工具定位差异数据。对于少量差异，可启用自动修复；对于大量差异，建议重新进行全量同步或手动修复。

### 5.2 最佳实践建议

💡 <strong>建议</strong>：
1. <strong>小事务合并</strong>：对于OLTP系统，务必开启小事务合并，可显著提升目标端写入性能。
2. <strong>压缩传输</strong>：在跨网段或带宽受限场景，强制启用KUFL压缩，平衡CPU与带宽资源。
3. <strong>监控告警</strong>：配置同步延迟、队列长度、错误率的监控告警，及时发现瓶颈。
4. <strong>定期校验</strong>：在生产环境定期运行全量或抽样校验，确保数据一致性，避免长期累积差异。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
