# 金仓数据库生态｜从零搭建Kingbase FlySync实时同步链路实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7b0fa62d-f539-4cc9-b5f3-78b69b9aebab.webp)

本文档旨在指导DBA和运维工程师从零开始搭建一条稳定的实时数据同步链路。通过本文，您将掌握电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的安装部署、核心配置逻辑以及链路验证方法。KFS基于增量日志解析技术，支持异构数据源之间的实时、增量数据同步，具备断点续传、高容错及可视化监控能力。

<strong>操作目标</strong>：完成“源库 -> KFS -> 目标库”的实时同步链路搭建，确保数据不丢失、状态可监控。
<strong>适用环境</strong>：CentOS 7+/RedHat 7+ 或麒麟/统信等国产操作系统；源端与目标端数据库已开启必要的日志模式（如Oracle Archive Log、MySQL Binlog、KingbaseES WAL/Redo）。

## 1. 环境准备与架构规划

在开始安装前，需明确同步拓扑与资源需求。KFS支持一对一、一对多、多对一及级联等多种拓扑结构。

### 1.1 资源与网络准备
- <strong>硬件资源</strong>：生产环境建议根据数据量评估。企业版支持单源日增归档量 ≤5TB。测试环境最小配置为2C4G。
- <strong>网络要求</strong>：确保KFS服务器与源/目标库之间网络低延迟，防火墙放行必要端口（如RMI默认11000、KUFL默认3112等）。
- <strong>部署模式</strong>：若使用Redo方式或兼容模式，需采用<strong>集中部署</strong>架构；其他场景支持分离部署。

### 1.2 前置检查
确认源端数据库已开启归档或日志模式，并创建专用的同步用户（sync_user），赋予读取日志及DDL/DML权限。

## 2. 安装部署步骤

KFS的安装基于命令行工具 `fspm` 进行，流程标准化，便于自动化运维。

### 2.1 解压与初始化
将安装包解压至指定目录，并在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。

```bash
# 解压安装包
tar -zxvf kingbasefs_xxx.tar.gz -C /opt/kfs/
cd /opt/kfs/
```

<strong>预期结果</strong>：目录下生成 `bin`, `conf`, `lib`, `logs` 等标准目录。

### 2.2 服务安装与验证
执行 `fspm` 命令进行安装，该命令会校验 `flysync.ini` 并更新环境变量。

```bash
# 1. 校验配置
fspm validate

# 2. 执行安装（自动更新 profile-script）
fspm install

# 3. 复制 License 文件
cp license.dat /opt/kfs/install/
```

⚠️ <strong>警告</strong>：`fspm validate` 仅校验 `flysync.ini` 语法，不带安装包参数。若校验失败，请检查端口冲突或路径权限。

<strong>验证方法</strong>：执行 `fspm install` 后，检查 `~/.bash_profile` 是否包含 KFS 环境变量。

## 3. 配置实时同步链路

KFS 的核心配置集中在 `flysync.ini` 中，需分别配置源端（Master）与目标端（Slave）的连接信息及同步规则。

### 3.1 源端配置示例
以 MySQL 源端为例，配置解析插件、连接信息及 KUFL 端口。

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
# 过滤规则：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

### 3.2 目标端配置示例
以 KingbaseES 目标端为例，配置加载方式及 HA 集群信息。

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

<strong>关键配置说明</strong>：
- `kufl-port`：KUFL 加密跟踪文件传输端口，默认 3112。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- <strong>HA 集群配置</strong>：若启用高可用，需在 `[defaults]` 段配置 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*`。

⚠️ <strong>警告</strong>：HA 配置中，`repl_ha_local_cluster_server_lists` 应列出目标集群成员，`repl_ha_master_cluster_server_lists` 应列出源集群成员，两者不得混列。

### 3.3 启动同步服务
安装完成后，启动 replicator 服务并验证状态。

```bash
# 启动服务
replicator start

# 查看服务状态
fsrepctl services
```

<strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。若显示 `ERROR`，请检查 `fsrepsvc.log` 日志。

## 4. 验证测试

链路搭建完成后，需通过功能、稳定性及性能三个维度进行验证。

### 4.1 功能验证：数据一致性
1. 在源库插入测试数据。
2. 观察管控平台同步延迟，企业版应 <50ms。
3. 在目标库查询相同数据。

<strong>验证方法</strong>：对比源端与目标端的 `SELECT COUNT(*)` 及关键字段值，确保完全一致。

### 4.2 稳定性验证：断点续传
1. 在同步过程中，手动重启源数据库或模拟网络中断 10 秒。
2. 恢复服务，观察 KFS 是否自动重连并继续同步。

<strong>验证方法</strong>：查看日志中是否有 `Reconnect success` 或 `Resume from offset` 字样；检查目标库数据无丢失。KFS 支持连接失败时自动重连（重试5次）。

### 4.3 性能验证
观察管控平台的“实时同步速度”和“最大延迟时间”。

<strong>预期结果</strong>：延迟保持在毫秒级，速度平稳，无剧烈波动。

## 5. 常见问题 (FAQ)

### Q：启动采集器时报错“无法连接数据库”或“权限不足”？
A：检查源库用户权限，确保有读取归档日志/Redo Log 的权限；检查防火墙是否放行数据库端口。

### Q：同步延迟突然变大，甚至堆积？
A：检查目标库负载（CPU/IO）；检查网络带宽；确认是否有大事务或长事务阻塞。

### Q：异构同步时，目标库报错“数据类型不匹配”？
A：检查源库与目标库的字段类型映射配置，特别是大文本、二进制字段的处理，需在配置中指定转换规则。

### Q：管控平台显示“链路断开”，但数据库正常？
A：检查 KFS 服务进程是否存活；检查 KUFL 端口（默认 3112）是否被拦截；查看 KFS 日志中的连接超时记录。

### Q：如何确认是全量搬迁还是增量同步？
A：查看任务状态，全量阶段通常显示 `Loading` 或 `Full Sync`，增量阶段显示 `Incremental Sync`；通过管控平台查看累计同步数据量趋势。

## 6. 最佳实践

💡 <strong>建议</strong>：
1. <strong>监控优先</strong>：务必启用管控平台监控，重点关注“同步延迟”和“同步成功率”两个核心指标。
2. <strong>资源隔离</strong>：建议将 KFS 部署在与源/目标库不同的物理机或虚拟机上，避免争抢数据库资源。
3. <strong>小批量测试</strong>：在上线前，先选取小表或非核心业务进行端到端验证，确认数据转换逻辑无误后再全量推广。
4. <strong>定期清理</strong>：配置合理的 KUFL 文件保留策略，防止磁盘空间被历史传输文件占满。

通过上述步骤，您已成功搭建一条稳定、实时的数据同步链路。KFS 的可视化管控平台将帮助您持续监控同步健康度，确保业务数据的实时一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
