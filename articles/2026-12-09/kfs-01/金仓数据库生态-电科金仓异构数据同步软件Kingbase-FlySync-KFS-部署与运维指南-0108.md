# 金仓数据库生态｜电科金仓异构数据同步软件Kingbase FlySync（KFS）部署与运维指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在为数据库管理员（DBA）和运维工程师提供<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的标准化部署与验证指南。KFS是一款面向异构数据平台的实时、增量数据同步产品，支持异地容灾、数据共享分发及云迁移等场景。通过本文档，您将掌握从环境准备、安装配置到链路验证的完整实操流程，确保同步链路稳定建立。

## 1. 操作目标与适用环境

### 1.1 本文档目标
本指南的核心目标是帮助您在异构数据库环境（如从多种主流关系型数据库迁移至其他主流关系型数据库）中，快速完成KFS的部署与调试。我们将重点解决<strong>源端与目标端网络连通性检查</strong>、<strong>核心配置文件编写</strong>以及<strong>同步链路状态验证</strong>三大关键问题。

### 1.2 适用版本与环境约束
KFS版本序列与数据库产品相互独立。本文档基于通用部署逻辑编写，适用于支持多种主流数据库及数据源（包括关系型数据库、开源数据库、云数据库、消息队列等）的异构同步场景。

<strong>适用硬件环境</strong>：支持X86_64、飞腾（Phytium-FT1500A）、龙芯（3B3000/3B4000/3B5000）、鲲鹏（920）、申威等多种CPU架构。

<strong>适用操作系统</strong>：包括CentOS (6.X-8.X)、Redhat (6.X-9.X)、Kylin (4.0/6.0)、iSoft Server OS (5.0)、UOS (22/BCLinux 21.10)、统信UOS欧拉版、凝思(4.0/6.0)、麒麟(V10/V11)、湖南麒麟(3.X)、AIX (7.X)等主流操作系统。

## 2. 环境准备与前置检查

### 2.1 源端数据库前置配置
在启动同步前，必须确保源端数据库处于正确的归档或日志模式。
*   <strong>Oracle源端</strong>：需开启归档模式（Archive Log Mode），并配置无侵入式远程日志解析权限。
*   <strong>MySQL源端</strong>：需开启Binlog，并创建具有`REPLICATION SLAVE`和`REPLICATION CLIENT`权限的同步用户。
*   <strong>KingbaseES/PostgreSQL源端</strong>：需配置`wal_level=logical`或`replication`，并创建对应的复制用户。

### 2.2 网络端口规划与防火墙配置
KFS运行依赖特定的端口进行管控通信与数据传输。请确保防火墙已放行以下端口：
*   <strong>RMI端口</strong>：默认<strong>11000</strong>，用于管控平台与服务中心之间的通信。
*   <strong>KUFL端口</strong>：默认<strong>3112</strong>，用于源端与目标端之间的数据文件传输。
*   <strong>管控平台端口</strong>：默认8089（HTTP），用于Web界面访问。
*   <strong>服务中心端口</strong>：默认8090，用于服务注册与发现。
*   <strong>比对服务端口</strong>：默认8091，用于数据一致性校验。

⚠️ <strong>警告</strong>：若端口被占用，请在配置文件中修改默认端口，并确保所有节点间的端口通信双向畅通。

## 3. 安装部署步骤

### 3.1 安装包上传与环境解压
将KFS安装包上传至目标服务器，并在安装用户（如`kfs`）的`$HOME`目录下执行解压。

```bash
# 示例：解压安装包
tar -zxvf kfslinux.tar.gz
cd kfslinux
```

### 3.2 初始化配置与用户创建
KFS依赖`flysync.ini`配置文件进行初始化。请在`$HOME`目录下创建该文件，并写入基础配置。

<strong>预期结果</strong>：`flysync.ini`文件创建成功，包含`[defaults]`、`[mysql_master]`（源端示例）和`[kes_slave]`（目标端示例）等关键段落。

<strong>关键配置示例</strong>：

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

*注：`repl_auto_recovery_*`参数为默认值，示例中的数值仅供参考，实际部署请根据业务容忍度调整。*

### 3.3 服务启动与进程验证
执行`fspm`工具进行校验与安装，随后启动服务。

```bash
# 1. 校验配置
fspm validate

# 2. 安装服务
fspm install

# 3. 复制License
cp license.dat /opt/kfs/install/

# 4. 启动服务
replicator start
```

<strong>验证方法</strong>：执行`fsrepctl services`或`fsrepctl -service <服务名> status`，观察输出中`state`字段是否为<strong>ONLINE</strong>。若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`日志。

## 4. 关键配置详解

### 4.1 核心配置文件参数说明
KFS的配置分为`flysync.ini`（服务配置）和`config.properties`（HA集群配置）。
*   <strong>flysync.ini</strong>：定义源端/目标端的角色（`role=master/slave`）、连接信息（`replication-host/port/user/password`）及过滤规则（`property=replicator.filter.replicate.do`）。
*   <strong>config.properties</strong>：仅用于HA集群，包含`dataPath`、`groupId`、`nodeId`和`nodeLists`。<strong>注意</strong>：`nodeId`和`nodeLists`必须与`flysync.ini`中的HA集群列表严格一致，且源端与目标端的集群节点不得混列。

### 4.2 同步链路配置示例
在`flysync.ini`中，通过`role`区分源端和目标端。
*   <strong>源端（Master）</strong>：设置`role=master`，指定`datasource-type`为具体数据库类型（如`mysql`、`oracle`、`kingbase`）。
*   <strong>目标端（Slave）</strong>：设置`role=slave`，指定`master`为源端IP，并配置对应的目标端连接信息。

<strong>💡 建议</strong>：在配置`property=replicator.filter.replicate.do`时，建议使用通配符（如`flysync.*`）或明确指定需要同步的模式/表，避免全量同步导致性能瓶颈。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.3 资源配额与性能调优
KFS支持资源配额管理，建议限制KFS进程对源端数据库服务器的CPU占用率低于<strong>5%</strong>，以避免影响业务数据库性能。
*   <strong>多线程并行</strong>：启用多线程并行解析和入库，提升高并发场景下的同步吞吐量。
*   <strong>小事务合并</strong>：开启小事务合并入库功能，减少目标端的I/O压力。
*   <strong>数据传输压缩</strong>：启用KUFL中间文件的传输压缩，降低网络带宽占用。

## 5. 验证测试与监控

### 5.1 基础连通性验证
在启动同步前，执行`fspm validate`确保配置文件语法正确。启动后，通过`fsrepctl wait -state ONLINE -limit 60`等待服务上线。

<strong>预期结果</strong>：命令返回`state: ONLINE`，且日志中无连接拒绝错误。

### 5.2 实时同步延迟测试
KFS企业版支持最小<strong>50ms</strong>的数据同步延迟。单个数据源日增归档量极限同步性能可达<strong>5TB</strong>。通过在源端插入测试数据，观察目标端数据到达时间及监控平台显示的`appliedLatency`。

<strong>验证方法</strong>：在源端执行`INSERT`操作，在KFS监控界面查看该事务从提交到目标端应用的时间间隔。

### 5.3 可视化监控平台访问
访问管控平台（默认HTTP端口8089），查看“同步链路”页面。

<strong>关键指标</strong>：
*   <strong>状态</strong>：应为`ONLINE`。
*   <strong>appliedLastSeqno</strong>：应持续增长，表示同步进度。
*   <strong>appliedLatency</strong>：应保持在较低水平（如<100ms）。

## 6. 常见问题与快速排查

### 6.1 同步链路建立失败
<strong>Q: 启动后状态为OFFLINE或ERROR，如何排查？</strong>
<strong>A:</strong>
1. 检查`fsrepsvc.log`和`failure_record_file.log`，确认是否为端口冲突或网络不通。
2. 检查`flysync.ini`中的`replication-password`是否正确，源端用户权限是否具备。
3. 确认`fspm validate`是否通过，配置格式是否有误。

### 6.2 数据同步延迟过高
<strong>Q: 同步延迟超过50ms，甚至出现堆积？</strong>
<strong>A:</strong>
1. 检查网络带宽，确保KUFL端口（默认3112）通信无瓶颈。
2. 检查源端数据库性能，若源端CPU/IO过高，KFS解析速度会受限。
3. 确认是否开启了“小事务合并”和“多线程并行”功能。

### 6.3 断点续传机制验证
<strong>Q: 数据库重启或主备切换后，同步是否中断？</strong>
<strong>A:</strong> KFS具备<strong>断点续传</strong>能力。在数据库重启、主备集群切换或同步软件故障自动恢复后，KFS会自动从断点处继续同步，无需重新初始化全量数据。

<strong>验证方法</strong>：模拟源端数据库重启，观察KFS服务是否自动重连，并检查`appliedLastSeqno`是否从断点处继续增长，而非从头开始。

## 7. 最佳实践与注意事项

### 7.1 大事务与长事务处理
对于大事务，KFS支持大事务分片处理，避免单次同步占用过多内存。对于长事务，建议配置合理的`repl_auto_recovery_max_attempts`（默认30次）和间隔时间，确保在源端事务未提交时，KFS能合理等待或重试，避免频繁报错。

### 7.2 高可用切换后的同步恢复
在HA集群环境中，若主节点故障，备节点接管后，KFS会自动进行故障恢复。

<strong>💡 建议</strong>：在HA切换前，确保`repl_ha_local_cluster_server_lists`和`repl_ha_master_cluster_server_lists`中的节点列表完整且可达。未达到半数节点在线时，HA不会选主，需人工介入或检查网络分区。

### 7.3 兼容性说明
KFS兼容多种主流关系型数据库、开源数据库、云数据库及消息队列。具体源端数据库的版本支持矩阵（如Oracle、MySQL作为源端的具体版本），建议查阅最新官方技术资料或联系技术支持确认，以确保最佳兼容性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
