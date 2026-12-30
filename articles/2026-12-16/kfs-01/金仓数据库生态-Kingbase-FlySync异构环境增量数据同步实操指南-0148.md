# 金仓数据库生态｜Kingbase FlySync异构环境增量数据同步实操指南

本文档旨在指导运维工程师在异构环境（如 Oracle/MySQL 迁移至金仓数据库 KingbaseES）中，使用电科金仓异构数据同步软件[Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）搭建稳定可靠的[增量数据同步](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)链路。通过配置采集、传输与加载组件，实现基于物理日志解析的事务级一致性同步，满足实时集成、异地灾备等场景需求。

## 1. 操作目标与环境准备

在开始部署前，需明确 KFS 的核心能力：基于物理日志解析技术，通过内部统一格式的加密跟踪文件（KUFL）进行端到端传输，具备[断点续传](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)及低延迟（最小50ms）能力。

### 1.1 环境准备与前置检查

确保源端数据库已开启归档日志及最小补充日志（Minimum Supplemental Logging），这是 KFS 解析增量数据的基础。同时，需确认源端同步用户拥有足够的权限（如 `SELECT ANY TABLE`、`CREATE SESSION` 等）。

<strong>网络与资源检查清单：</strong>
*   <strong>端口连通性</strong>：确保源端、KFS 服务端、目标端之间的网络互通。KFS 管控平台默认 HTTP 端口为 8089，服务中心默认端口为 8090，比对服务默认端口为 8091。此外，RMI 通信默认使用 11000 端口，KUFL 传输涉及 3112/3113 端口，需确保防火墙策略已放行。
*   <strong>磁盘空间</strong>：KFS 安装目录及归档日志目录需预留充足空间，建议预留日增量数据的 1.5 倍，以避免因磁盘满导致同步停滞。
*   <strong>系统依赖</strong>：Linux 操作系统（推荐 CentOS 7+ 或 Ubuntu 18.04+），并安装 JRE 8+ 环境。

⚠️ <strong>警告</strong>：若源端未开启补充日志，KFS 将无法捕获行级变更数据，导致同步链路启动失败或数据不一致。

## 2. 安装部署

KFS 的安装基于命令行工具 `fspm`，流程标准化，旨在快速初始化服务组件。

### 2.1 解压与目录规划

将安装包解压至指定目录，例如 `/opt/kfs/install`。

```bash
# 解压安装包（示例）
tar -zxvf kfs_linux_x86_64.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：生成 `install` 主目录，包含 `bin`, `conf`, `lib`, `logs` 等子目录。

<strong>验证方法</strong>：执行 `ls -l /opt/kfs/install/bin`，确认 `fspm` 等可执行文件存在。

### 2.2 配置文件初始化

在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是 KFS 的核心配置载体，包含安装路径、端口及集群信息。

<strong>预期结果</strong>：`flysync.ini` 文件生成，且包含 `[defaults]` 及源/目标端服务段配置。

<strong>验证方法</strong>：使用 `fspm validate` 命令校验配置文件语法。

```bash
# 校验配置文件
fspm validate
```

<strong>预期结果</strong>：若无报错，说明配置语法正确；若有错误，请根据提示修正 `flysync.ini`。

### 2.3 安装与启动

执行安装命令，并将 `license.dat` 复制到安装目录。

```bash
# 执行安装
fspm install

# 启动服务
replicator start
```

<strong>预期结果</strong>：服务进程启动，状态变为在线。

<strong>验证方法</strong>：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看状态，应看到 `state: ONLINE`。

## 3. 配置步骤（异构增量同步核心）

KFS 的配置核心在于 `flysync.ini`，需分别配置源端（Master）和目标端（Slave）的服务段。

### 3.1 源端 Extract 进程配置

在 `flysync.ini` 中配置源端服务段，指定角色为 `master`，并设置数据库连接信息及同步范围。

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
# 指定同步范围，例如同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>关键说明</strong>：
*   `datasource-type` 需与源端实际数据库类型一致（如 `mysql`, `oracle`, `kingbase` 等）。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 3.2 目标端 Replicator 进程配置

在 `flysync.ini` 中配置目标端服务段，指定角色为 `slave`，并指向源端 Kufl 端口。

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

<strong>预期结果</strong>：源端解析增量日志，通过 KUFL 文件传输至目标端，目标端加载数据。

<strong>验证方法</strong>：启动服务后，观察 `fsrepsvc.log` 和 `replicator-user.log`，确认无连接报错。

## 4. 验证测试

配置完成后，需通过实际数据操作验证链路通畅性及一致性。

### 4.1 进程状态检查

使用官方命令检查各组件状态。

```bash
# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：关键服务状态应显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志。

### 4.2 数据一致性验证

在源端插入一条测试记录，等待短暂延迟后，在目标端查询。

<strong>预期结果</strong>：目标端应能查询到该记录，且数据内容与源端完全一致。KFS 支持事务级一致性，确保数据不丢失。

### 4.3 链路监控验证

查看日志中的吞吐量统计，确认数据流转正常。

<strong>预期结果</strong>：日志中显示 `Processed records` 数量随源端操作增加而增加，且无 `Discard` 记录。

💡 <strong>建议</strong>：在生产环境中，建议启用多线程并行解析和小事务合并入库，以提升同步性能并减少目标端 IO 压力。

## 5. 常见问题 (FAQ)

### Q：Extract进程启动失败，报错“Cannot open trail file”？
<strong>A</strong>：检查 `kufl-port` 对应的目录权限，确保 KFS 运行用户有读写权限；同时检查源端数据库是否已开启补充日志。

### Q：异构同步中，目标端表结构不一致导致加载失败？
<strong>A</strong>：确保目标端表结构已预先创建。若结构差异较大，需配置映射规则或使用高级选项（需评估业务影响）。

### Q：同步延迟高（超过50ms基准）？
<strong>A</strong>：检查网络带宽及源端 CPU 占用率。KFS 设计目标为源系统 CPU 占用率在 5% 以内，若过高请检查源库负载；同时检查 KUFL 文件传输压缩配置。

### Q：主备切换后同步中断如何恢复？
<strong>A</strong>：KFS 支持断点续传。切换后，重启 Extract 和 Replicator 进程，KFS 会自动从断点位置继续读取 KUFL 文件，无需重新全量同步。

### Q：如何监控同步状态？
<strong>A</strong>：使用 `fsrepctl services` 查看进程状态；通过 `fsrepsvc.log`、`failure_record_file.log` 查看详细日志；企业版支持可视化监控界面，可查看延迟、吞吐量图表。

## 6. 最佳实践

### 6.1 性能调优建议
*   <strong>并行处理</strong>：启用多线程并行解析和入库，提升源端日志读取及目标端加载效率。
*   <strong>事务合并</strong>：启用小事务合并入库，减少目标端数据库的 IO 压力，提升整体吞吐量。

### 6.2 高可用配置
*   建议部署双活或主备 KFS 节点。KFS 支持节点故障重启自动恢复，利用断点续传特性确保故障切换时的数据零丢失。
*   <strong>HA 配置注意</strong>：HA 集群至少需要 2 台机器加 1 个虚拟节点。虚拟节点仅参与仲裁，不承载同步。`repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致。

### 6.3 监控告警
*   配置对 `fsrepsvc.log` 中 `ABENDED` 状态的自动告警，确保故障第一时间发现。
*   定期检查 KUFL 文件目录磁盘空间，避免磁盘满导致同步停滞。

💡 <strong>建议</strong>：对于关键业务，建议定期执行数据一致性比对和修复，以确保源端与目标端数据的最终一致性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
