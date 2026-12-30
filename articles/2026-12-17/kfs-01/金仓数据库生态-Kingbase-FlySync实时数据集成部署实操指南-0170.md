# 金仓数据库生态｜Kingbase FlySync实时数据集成部署实操指南

本文档旨在指导已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，完成从环境准备、安装部署到链路验证的全流程操作。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专为[异构数据源间的实时数据集成](https://www.kingbase.com.cn/solution/details_556_751.html)设计，支持同城/异地灾备、平滑迁移及数据集中共享等场景。

## 操作目标与适用环境

本指南的目标是帮助用户快速搭建并跑通从源数据库到目标数据库的实时同步链路。适用环境为Linux或Windows操作系统，目标读者为具备基础数据库管理经验的DBA及运维工程师。

<strong>预期成果</strong>：完成KFS基础安装，配置源端与目标端连接，建立稳定、低延迟的实时同步链路，并掌握常见故障的排查方法。

## 环境准备

在开始部署前，需确保系统满足基本资源要求，并确认数据源兼容性。

### 系统与环境要求

KFS对源系统的资源占用极低，<strong>同步进程对源系统的CPU占用率控制在5%以内</strong>，不会显著影响业务性能。需确保目标服务器具备足够的磁盘空间用于日志解析与数据缓冲，并开放必要的网络端口。

### 数据源兼容性检查

KFS支持广泛的异构数据源。源端支持多种主流关系型数据库，包括Oracle、MySQL、MariaDB、SQL Server及KingbaseES等。目标端同样支持上述关系型数据库，以及Kafka、Greenplum、PostgreSQL等开源数据库、云数据库及消息队列。具体兼容性建议联系厂商确认。

### 前置检查清单

1.  <strong>端口占用检查</strong>：确保RMI端口（默认11000）、KUFL端口（默认3112）以及管控平台端口未被占用。
2.  <strong>网络连通性</strong>：源端与目标端之间网络互通，且KFS服务器能访问源库和目标库。
3.  <strong>数据库权限</strong>：源端需开启归档日志或Binlog，并创建具有读取权限的同步用户（如`sync_user`）；目标端需创建对应的Schema或数据库。

## 安装部署

KFS的安装过程标准化，通过命令行工具即可完成。

### 解压与目录规划

将安装包解压至指定目录。建议安装用户为`$HOME`目录下操作，避免权限问题。

### 启动KFS服务

1.  <strong>编写配置文件</strong>：在安装用户`$HOME`目录下创建`flysync.ini`文件。
    ⚠️ <strong>警告</strong>：配置文件中的路径、端口及认证信息需严格核对，错误配置可能导致服务启动失败或数据不一致。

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

2.  <strong>校验配置</strong>：执行`fspm validate`命令，该命令仅校验`flysync.ini`的语法正确性，不带任何参数。
3.  <strong>安装服务</strong>：执行`fspm install`命令，将配置写入系统环境。
4.  <strong>部署License</strong>：将`license.dat`复制到`install-directory`目录下。
5.  <strong>启动服务</strong>：执行`replicator start`命令启动同步服务。

<strong>预期结果</strong>：服务进程成功启动，无报错信息。

### 验证服务状态

执行`fsrepctl services`或`fsrepctl -service <服务名> status`命令查看服务状态。

<strong>验证方法</strong>：检查输出中的`state`字段，应显示为`ONLINE`。若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`、`failure_record_file.log`及`replicator-user.log`日志文件排查原因。

## 配置步骤

### 管理控制台访问

KFS提供管控平台（默认HTTP端口8089）、服务中心（默认端口8090）及比对服务（默认端口8091）。通过浏览器访问管控平台地址，使用管理员账号登录。

⚠️ <strong>注意</strong>：HA部署示例中使用的8081端口为集群通信示例端口，非管控平台默认HTTP端口。实际部署中请根据实际配置调整。

### 数据源连接配置

在管控平台中，分别添加源端和目标端数据源。
*   <strong>源端</strong>：选择对应的数据库类型（如MySQL、Oracle），填写IP、端口、用户名及密码。
*   <strong>目标端</strong>：选择KingbaseES或其他目标库，填写连接信息。

<strong>预期结果</strong>：连接测试成功，显示“连接成功”。

### 同步链路配置

1.  <strong>创建同步任务</strong>：在管控平台创建同步链路，指定源端和目标端。
2.  <strong>指定同步范围</strong>：通过配置`property=replicator.filter.replicate.do`参数来控制同步对象范围。例如，设置为`flysync.*`表示同步`flysync` schema下的所有对象。
3.  <strong>RMI与KUFL端口</strong>：确保配置文件中`rmi-port`（默认11000）和`kufl-port`（默认3112）与网络规划一致。

### 版本适配性说明

KFS支持多种主流数据库版本，但不同版本的驱动适配可能存在差异。建议在正式环境前，先在测试环境验证源库和目标库的具体版本兼容性。

## 验证测试

### 连通性测试

完成配置后，执行连通性测试。确保源端日志解析正常，目标端写入通道畅通。

### 同步链路验证

启动同步任务，观察同步状态。

<strong>验证方法</strong>：
1.  在源端插入测试数据。
2.  在目标端查询对应数据，确认数据已同步。
3.  检查同步延迟。KFS支持<strong>最小数据同步延迟为50ms</strong>，在正常网络和数据量下，端到端延迟应接近该指标。
4.  检查`appliedLastSeqno`是否增长，`appliedLatency`是否保持在低位。

### 性能基线确认

监控源端CPU占用率，确认<strong>同步进程对源系统的CPU占用率在5%以内</strong>。同时监控网络带宽使用情况，KFS支持数据传输压缩，可有效降低带宽消耗。

## 常见问题

### Q: KFS支持的最小数据同步延迟是多少？
A: KFS支持最小数据同步延迟为50ms，具体延迟受网络状况、数据量及硬件性能影响。

### Q: 部署KFS时，RMI和KUFL端口的默认值分别是什么？
A: RMI端口默认值为11000，KUFL端口默认值为3112。

### Q: KFS是否支持Oracle RAC和MySQL集群作为数据源？
A: 是的，KFS支持Oracle RAC、DataGuard以及MySQL集群等高可用架构作为源端或目标端。

### Q: 当数据库主备切换时，KFS如何实现断点续传和自动恢复？
A: KFS支持数据库重启、主备集群切换后的断点续传及自动恢复。默认恢复参数为：最大尝试次数30次，延迟间隔60秒，重置间隔300秒（示例值，可根据需要调整）。

### Q: 如何配置KFS以仅同步特定表或Schema？
A: 通过修改`flysync.ini`中的`property=replicator.filter.replicate.do`参数，指定需要同步的Schema或表名，如`flysync.*`。

## 最佳实践

### 高可用架构建议

KFS支持一对一、一对多、多对一及级联等多种同步拓扑结构。在生产环境中，建议部署HA集群，至少包含2台机器加1个虚拟节点。虚拟节点仅参与仲裁，不承载同步任务。

⚠️ <strong>注意</strong>：HA集群中，未达到半数节点在线时不会进行主备切换。请确保集群节点数量符合半数原则。

### 性能优化建议

*   <strong>多线程并行解析</strong>：KFS支持多线程并行解析源端日志，提升解析效率。
*   <strong>小事务合并入库</strong>：通过小事务合并入库机制，减少目标端的I/O开销，提升写入性能。
*   <strong>数据传输压缩</strong>：启用数据传输压缩功能，降低网络带宽占用，特别适用于跨广域网同步场景。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
