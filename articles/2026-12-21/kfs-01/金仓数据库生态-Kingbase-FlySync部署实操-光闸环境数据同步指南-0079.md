# 金仓数据库生态｜Kingbase FlySync部署实操：光闸环境数据同步指南

在光闸隔离或受控网络环境中，实现异构数据平台间的安全、实时同步是许多企业数据架构的核心诉求。<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专为解决跨网段、跨数据中心的数据流动问题而生。本文档面向已采购 KFS 的 DBA 和运维工程师，提供在光闸环境下从环境准备、安装部署到验证调优的完整实操指南。

## 1. 操作目标与适用环境

### 1.1 本文档目标
本指南旨在帮助运维人员快速搭建基于 KFS 的数据同步链路。核心目标包括：
- 完成 KFS 服务端及可视化管控平台的标准化安装。
- 配置符合光闸网络策略的源端与目标端连接。
- 实现亚秒级实时同步，并确保在光闸波动场景下的断点续传能力。

### 1.2 适用场景与光闸环境特点
KFS 适用于同城/异地容灾、数据库平滑迁移/升级、数据集中共享与分发等场景。在光闸环境中，网络通常存在单向或受限双向访问特性。因此，部署时需重点关注：
- <strong>端口通断</strong>：确保 KFS 各组件端口（如 RMI、KUFL、管控平台）在光闸策略中放行。
- <strong>日志开启</strong>：源端数据库必须开启归档日志或二进制日志，这是 KFS 进行 CDC（变更数据捕获）的前提。
- <strong>延迟容忍</strong>：虽然 KFS 企业版最小同步延迟可达 <strong>50ms</strong>，但在光闸环境下需预留网络抖动余量。

## 2. 环境准备与前置检查

### 2.1 系统与环境要求
在部署前，请确保源端和目标端服务器满足以下基础条件：
- <strong>操作系统</strong>：主流 Linux 发行版（如 CentOS 7+, Ubuntu 18.04+ 等），需具备基本的网络工具和 JDK 运行环境。
- <strong>网络连通性</strong>：源端数据库端口、KFS 服务端端口、管控平台端口需在光闸策略中明确配置为允许访问。
- <strong>磁盘空间</strong>：预留足够的空间用于安装文件、日志文件及临时数据缓冲。具体资源需求建议参考官方硬件建议文档。

### 2.2 源端数据库前置配置（关键）
KFS 基于物理日志解析技术实现实时同步，因此源端配置至关重要：
- <strong>Oracle</strong>：需开启归档模式，并配置补充日志（Supplemental Logging）。
- <strong>MySQL</strong>：需开启 Binlog，并确保 `binlog_format=ROW`。
- <strong>KingbaseES</strong>：需开启归档，并配置 `wal_level` 为 `logical` 或 `replica`。
- <strong>SQL Server</strong>：需启用数据库复制支持。

> ⚠️ <strong>警告</strong>：若源端未开启必要的日志记录，KFS 将无法捕获变更数据，导致同步链路启动失败或数据丢失。

### 2.3 光闸网络策略检查清单
在光闸两侧服务器部署 KFS 前，请确认以下端口已放行：
- <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于组件间通信。
- <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于日志解析与传输。
- <strong>管控平台 HTTP 端口</strong>：默认 <strong>8089</strong>，用于 Web 访问。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>，用于服务注册与发现。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>，用于数据校验。

## 3. KFS 安装部署实操

### 3.1 服务端安装与启动
请在使用者主目录（$HOME）下执行以下标准步骤：

1. <strong>解压安装包</strong>：
   ```bash
   tar -zxvf kfs-installer.tar.gz
   cd kfs-install
   ```

2. <strong>编写配置文件</strong>：
   在 `$HOME` 下创建 `flysync.ini`，填入源端和目标端配置。参考以下模板：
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

3. <strong>校验与安装</strong>：
   ```bash
   # 校验配置语法
   ./fspm validate

   # 执行安装
   ./fspm install
   ```

4. <strong>部署 License 并启动</strong>：
   将 `license.dat` 复制到安装目录，然后启动服务：
   ```bash
   cp license.dat /opt/kfs/install/
   ./replicator start
   ```

### 3.2 可视化管控平台部署
管控平台通常随安装包一同部署。安装完成后，访问 `http://<管控平台IP>:8089` 即可进入管理界面。请确保防火墙或光闸策略已放行 8089 端口。

### 3.3 安装后服务状态验证
安装完成后，需验证服务是否正常运行：
```bash
# 检查服务状态
./fsrepctl services
```
<strong>预期结果</strong>：所有关键服务（如 replicator, extractor, loader）的 `state` 应显示为 `ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查 `fsrepsvc.log` 和 `failure_record_file.log` 日志文件。

## 4. 核心配置步骤

### 4.1 关键配置文件解析
`flysync.ini` 是 KFS 的核心配置文件，分为 `[defaults]`、源端段（如 `[mysql_master]`）和目标端段（如 `[kes_slave]`）。
- <strong>HA 配置</strong>：`repl_ha_local_cluster_*` 用于配置目标端集群，`repl_ha_master_cluster_*` 用于配置源端集群。
- <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts=30` 表示最大重试 30 次；`repl_auto_recovery_delay_interval=60s` 表示重试间隔 60 秒。这些是默认值，可根据实际网络状况调整。

### 4.2 同步拓扑与数据源配置
KFS 支持一对一、一对多、多对一及级联等多种拓扑结构。在光闸环境中，建议采用<strong>一对一</strong>或<strong>一对多</strong>拓扑，以简化链路管理和故障排查。
- <strong>源端配置</strong>：在 `[mysql_master]` 段中，`role=master` 指定其为数据源。
- <strong>目标端配置</strong>：在 `[kes_slave]` 段中，`role=slave` 指定其为数据接收方。

### 4.3 同步范围过滤配置
为避免同步全量数据造成带宽浪费，通常需配置同步范围。
- <strong>配置项</strong>：`property=replicator.filter.replicate.do`
- <strong>示例</strong>：`property=replicator.filter.replicate.do=flysync.*`
  这表示仅同步 `flysync` 数据库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.4 版本适配性说明
KFS 版本序列与数据库产品相互独立。本文档配置适用于 KFS 主流版本。具体兼容性建议向厂商确认，特别是针对特定版本的 Oracle 或 MySQL 源端。

## 5. 验证测试与链路调优

### 5.1 基础连通性验证
启动同步任务后，通过命令行工具验证链路：
```bash
# 等待服务进入 ONLINE 状态，超时时间设为 60 秒
./fsrepctl wait -state ONLINE -limit 60
```
<strong>预期结果</strong>：命令执行后应看到服务状态变为 `ONLINE`，无报错信息。

### 5.2 同步链路状态监控
登录可视化管控平台，进入“拓扑监控”页面：
- <strong>状态检查</strong>：确认源端和目标端连接状态为“正常”。
- <strong>延迟监控</strong>：查看 `appliedLatency` 指标。在企业版中，最小同步延迟可低至 <strong>50ms</strong>。
- <strong>速率监控</strong>：观察 `appliedLastSeqno` 是否持续增长，确保数据正在同步。

### 5.3 延迟与一致性验证
- <strong>延迟测试</strong>：在源端插入测试数据，观察目标端出现该数据的时间差。
- <strong>一致性校验</strong>：KFS 支持数据一致性比对和修复。在管控平台中执行“数据校验”任务，对比源端和目标端的关键表数据，确保事务级完整性。

## 6. 常见问题（FAQ）

### Q：在光闸环境中，KFS服务端的默认端口有哪些？如果端口被占用如何修改？
A：默认 `rmi-port` 为 <strong>11000</strong>，`kufl-port` 为 <strong>3112</strong>。管控平台 HTTP 端口默认为 <strong>8089</strong>。若端口冲突，需在 `flysync.ini` 的 `[defaults]` 段中修改对应端口值，并重启服务。

### Q：如何确认KFS已成功捕获源端数据库的变更数据？
A：通过可视化管控平台查看“同步拓扑”和“状态”页面，确认源端链接状态为“正常”，且“同步延迟”指标显示在 50ms 以内（企业版）。命令行下可检查 `kufl-port` 对应的日志输出，确认是否有日志解析记录。

### Q：同步过程中网络中断（光闸波动），数据会丢失吗？
A：不会。KFS 支持断点续传和节点故障自动恢复。网络恢复后，同步进程会自动从断点处继续同步，保证事务级完整性。恢复参数默认最大重试 30 次，间隔 60 秒。

### Q：如何配置只同步特定表（如`flysync`库下的所有表）？
A：在 `flysync.ini` 的配置段中添加属性 `property=replicator.filter.replicate.do`，值设为 `flysync.*` 即可实现指定范围的同步过滤。

### Q：如何验证目标端数据与源端的一致性？
A：KFS 具备数据一致性比对和修复能力。在管控平台中可使用“数据校验”功能，或配置自动修复策略，确保源端与目标端数据一致。

## 7. 最佳实践

### 7.1 生产环境配置建议
- <strong>HA 部署</strong>：建议目标端和源端均部署至少 2 台机器 + 1 个虚拟节点的 HA 集群，以提高可用性。
- <strong>日志轮转</strong>：配置日志文件轮转策略，避免 `fsrepsvc.log` 等日志文件占满磁盘。
- <strong>监控告警</strong>：在管控平台配置延迟和状态告警，确保故障及时发现。

### 7.2 性能优化与监控策略
- <strong>带宽管理</strong>：在光闸环境中，带宽可能受限。建议通过 `property=replicator.filter.replicate.do` 精确控制同步范围，减少不必要的数据传输。
- <strong>性能指标</strong>：KFS 单个数据源日增归档量支持上限为 <strong>5TB</strong>。若超出此范围，建议拆分同步任务或优化源端日志生成效率。
- <strong>定期校验</strong>：建议定期执行数据一致性校验，确保长期运行下的数据准确性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
