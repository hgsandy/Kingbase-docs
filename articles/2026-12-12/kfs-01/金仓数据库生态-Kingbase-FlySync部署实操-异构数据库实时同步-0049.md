# 金仓数据库生态｜Kingbase FlySync部署实操：异构数据库实时同步

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导运维工程师和DBA快速搭建基于 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的异构数据实时同步链路。KFS 是一款面向异构数据平台的高性能同步工具，支持实时增量同步、断点续传及数据一致性保障。通过本文，您将掌握从环境检查、安装部署到链路验证的标准操作流程，确保在容灾、迁移或数据共享场景中实现低延迟（最小50ms）的稳定同步。

## 1. 环境准备与前置检查

在开始部署前，必须确保源端数据库和运行KFS的服务器满足基础依赖。KFS 通过解析源数据库的物理或逻辑日志（如 Kingbase xlogical、Oracle Redo Log、MySQL Binlog 等）获取变更数据，因此源端配置是成功的关键。

### 1.1 源端数据库配置
不同数据库开启日志解析的方式各异，请务必在同步前完成以下配置：
- <strong>Oracle</strong>：需开启归档模式（Archive Log）和补充日志（Supplemental Log）。
- <strong>MySQL</strong>：需开启 Binlog，并设置 `binlog_format=ROW` 及 `binlog_row_image=FULL`。
- <strong>SQL Server</strong>：需开启 CDC（变更数据捕获）或配置日志读取权限。
- <strong>KingbaseES (KES)</strong>：需开启 WAL 日志解析支持。

> <strong>验证方法</strong>：在源端执行查询，确认日志模式已开启且无报错。例如 MySQL 执行 `SHOW VARIABLES LIKE 'log_bin';` 应返回 `ON`。

### 1.2 网络与端口规划
KFS 各组件间通过特定端口通信，需在防火墙中放行以下端口：
- <strong>RMI/JMX 端口</strong>：默认 <strong>11000</strong>，用于管理服务通信。
- <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于源端日志解析数据传输。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

⚠️ <strong>警告</strong>：若使用自定义端口，请确保 `flysync.ini` 中的配置与防火墙规则一致，避免连接超时。

### 1.3 资源预估
KFS 企业版支持资源配额控制，同步进程对源系统的 CPU 占用率通常控制在 <strong>5%以内</strong>。对于高负载场景，建议根据日增量数据量（如单源日增≤5TB的极限性能参考）评估服务器配置。在 <strong>1C2G</strong> 环境下，KFS 可支持增量同步（如单日文档给出的吞吐口径级处理能力），但不建议用于大规模全量搬迁或极高并发场景。

## 2. 安装部署步骤

KFS 采用管理服务与同步引擎分离的架构。以下是标准命令行安装流程。

### 步骤1：解压与初始化
将安装包上传至目标服务器，并在安装用户（如 `kfs`）的 `$HOME` 目录下解压。

```bash
# 示例：解压安装包
tar -zxvf KingbaseFlySync-*.tar.gz -C /opt/
cd /opt/kfs/install
```

### 步骤2：编写配置文件
在安装目录下创建 `flysync.ini`。该文件定义了源端、目标端及 HA 集群信息。

<strong>关键配置示例</strong>：
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群配置示例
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 同步对象过滤示例
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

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

> <strong>注意</strong>：HA 配置中，`repl_ha_local_cluster_*` 用于目标端集群，`repl_ha_master_cluster_*` 用于源端集群，两者不得混用。虚拟节点端口应设为 `-1` 以仅参与仲裁。

### 步骤3：校验与安装
使用 `fspm` 工具进行配置校验并安装服务。

```bash
# 校验配置文件语法
fspm validate

# 执行安装
fspm install
```

### 步骤4：启动服务
复制 `license.dat` 到安装目录，并启动同步引擎。

```bash
# 复制许可证
cp license.dat /opt/kfs/install/

# 启动同步服务
replicator start

# 查看服务状态
fsrepctl services
```

<strong>预期结果</strong>：执行 `fsrepctl services` 后，应看到各服务状态为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志。

## 3. 配置同步链路

安装完成后，需通过管控平台或配置文件定义同步拓扑。

### 3.1 注册数据源
在 KFS 管控平台（默认端口 8089）中注册源端和目标端数据库。
- <strong>源端</strong>：配置连接信息、日志解析类型（如 Oracle CDC、MySQL Binlog）。
- <strong>目标端</strong>：配置连接信息、写入策略（如批量插入、事务合并）。

### 3.2 创建同步任务
1. <strong>选择拓扑</strong>：支持一对一、一对多、多对一及级联同步。
2. <strong>指定对象</strong>：选择需要同步的库、表。支持模式名/表名/列名映射及大小写转换。
3. <strong>高级过滤</strong>：
   - <strong>DDL 同步</strong>：可配置是否同步建表、改列等 DDL 操作。
   - <strong>无主键处理</strong>：若源表无主键，可启用“虚拟主键”功能，基于唯一索引或行号生成虚拟键，确保增量同步准确性。
   - <strong>大事务分片</strong>：针对大事务，可配置分片同步策略，避免内存溢出。

> <strong>💡 建议</strong>：对于高频小事务，建议开启“小事务合并入库”以提升写入性能；对于大表同步，建议使用多线程并行解析。

## 4. 验证与监控

部署完成后，需通过多维度指标验证同步链路的稳定性。

### 4.1 状态验证
- <strong>进程状态</strong>：确保 `state: ONLINE`。
- <strong>日志检查</strong>：查看 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，确认无 `ERROR` 级别日志。

### 4.2 数据一致性验证
1. <strong>全量比对</strong>：使用 KFS 内置的数据一致性比对工具，或编写 SQL 在目标端抽样比对源端数据。
2. <strong>增量监控</strong>：
   - <strong>延迟时间</strong>：监控平台应显示实时同步延迟，理想状态下应接近 <strong>50ms</strong>。
   - <strong>同步速率</strong>：查看“实时同步速度（条数/分钟）”和“物理拓扑”中的链路状态。
   - <strong>重试机制</strong>：KFS 支持自动重连（默认重试5次）和断点续传。若网络抖动导致中断，恢复后应自动从断点继续，无需全量重传。

<strong>预期结果</strong>：同步链路建立后，目标端数据应实时反映源端变更，延迟保持在毫秒级，且无数据丢失。

## 5. 常见问题 (FAQ)

### Q：源端日志解析失败常见原因？
A：通常因源端未开启归档/日志模式、权限不足（如缺少 `SELECT ANY TRANSACTION` 或 CDC 权限）或网络不通导致。请检查源端数据库日志状态及 KFS 管控平台的连接测试日志。

### Q：同步延迟高如何排查？
A：首先检查网络带宽是否瓶颈；其次检查目标端写入性能（如磁盘 I/O）；最后检查 KFS 配置中的“小事务合并”线程数是否合理。若延迟超过阈值，可尝试增加并行解析线程数。

### Q：异构类型转换失败如何处理？
A：KFS 支持常见的异构类型自动映射。若遇特殊类型失败，可在同步任务配置中手动指定“列映射”和“类型转换规则”。对于复杂类型，建议先在测试环境验证转换逻辑。

### Q：进程启动失败，日志无明确错误？
A：请检查 `fsrepsvc.log` 和系统日志（`/var/log/messages`）。常见原因包括：端口被占用、`flysync.ini` 配置语法错误、或 `license.dat` 过期/路径错误。

### Q：网络防火墙导致连接超时？
A：请确保放行 RMI 端口（默认 11000）、KUFL 端口（默认 3112）及管控平台端口（8089/8090/8091）。若使用自定义端口，需同步修改 `flysync.ini` 中的端口配置。

## 6. 最佳实践

- <strong>资源控制</strong>：在生产环境中，建议通过 KFS 的资源配额功能，限制同步进程对源库 CPU 和 I/O 的占用，避免影响业务数据库性能。
- <strong>监控告警</strong>：利用 KFS 管控平台的监控功能，设置延迟阈值（如 >1s）和错误率告警，以便及时发现链路异常。
- <strong>定期维护</strong>：定期清理 KUFL 中间文件，监控磁盘空间使用情况，防止因磁盘满导致同步中断。
- <strong>版本兼容</strong>：不同数据库版本的 CDC 采集方式可能存在差异，升级源库或 KFS 前，请务必参考官方兼容性列表进行测试。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
