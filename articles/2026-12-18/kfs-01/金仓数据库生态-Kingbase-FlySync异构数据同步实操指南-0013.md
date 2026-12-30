# 金仓数据库生态｜Kingbase FlySync异构数据同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/95e028c8-ae17-41d3-99a9-d98a38c49b08.webp)

电科金仓异构数据同步软件Kingbase FlySync（简称KFS）是面向同城/异地容灾、数据集中共享及应用上云场景的异构数据同步软件。它独立于数据库运行，不承载业务数据存储与查询，专为解决多源异构数据间的实时/增量同步、数据一致性校验与修复而设计。本文档旨在指导已采购KFS的DBA和运维工程师，从零开始完成KFS的基础部署、配置典型异构同步链路（如关系型数据库至金仓数据库），并验证同步链路的畅通与数据一致性。

## 1. 操作目标与环境准备

### 1.1 操作目标
本实操指南的核心目标是帮助运维团队快速搭建KFS运行环境，实现源端数据库（如Oracle、MySQL、SQL Server等）到目标端金仓数据库（KingbaseES）的实时或增量数据同步。通过配置KFS，您可以实现<strong>数据不丢失、状态可监控、流转数据量可统计、同步结果可校验</strong>的业务诉求。

### 1.2 环境准备清单
在开始安装前，请确保满足以下环境与前置条件，这是保障同步链路稳定的基础。

*   <strong>系统要求</strong>：建议使用主流Linux操作系统（如CentOS 7+、RedHat 8+或Kylin V10等），并确保系统内核版本符合KFS官方兼容性矩阵要求。
*   <strong>依赖组件</strong>：KFS运行依赖Java环境，请确认已安装指定版本的JDK（通常为JDK 8或JDK 11，具体版本请参照随附《安装部署手册》）。
*   <strong>网络要求</strong>：
    *   源端数据库、目标端数据库与KFS管理节点/执行节点之间需网络互通。
    *   <strong>默认端口规划</strong>：管控平台默认HTTP端口为 <strong>8089</strong>，服务中心默认端口为 <strong>8090</strong>，比对服务默认端口为 <strong>8091</strong>。若使用HA部署，示例中HA通信端口常设为 <strong>8081</strong>（需确认防火墙策略已放行）。
    *   ⚠️ <strong>警告</strong>：官方依据中未将其列为默认值。
*   <strong>前置检查</strong>：
    *   <strong>源端CDC开启</strong>：Oracle需开启归档日志（Archive Log）；MySQL需开启Binlog；SQL Server需开启日志备份。
    *   <strong>权限配置</strong>：目标端金仓数据库需具备读写权限及特定系统视图访问权限；源端需具备同步账号（如`sync_user`）及读取日志的权限。
    *   <strong>资源预留</strong>：KFS设计为轻量级运行，但需根据同步数据量预估CPU和内存资源。请根据实际业务数据量规划资源，避免资源瓶颈影响同步性能。

## 2. 安装部署指南

KFS支持单机及HA（高可用）部署。生产环境强烈建议采用HA部署以保障同步链路的高可用性。

### 2.1 安装前准备
1.  下载对应操作系统版本的KFS安装包。
2.  创建专用运行用户（如`kfs_user`），遵循最小权限原则，<strong>禁止使用root用户直接运行服务</strong>。
3.  确保安装目录有读写权限。

### 2.2 单机版安装步骤
1.  <strong>解压安装包</strong>：将安装包解压至指定目录（如`/opt/kfs/install`）。
2.  <strong>配置环境变量</strong>：在安装用户`$HOME`目录下创建或编辑`flysync.ini`配置文件。
    *   配置基础参数，如安装目录、RMI端口（默认11000）、KUFL端口等。
    *   ⚠️ <strong>警告</strong>：KFS不使用`KFS_HOME`或`RMI_PORT`等环境变量进行全局配置，所有配置均写在`flysync.ini`的`[defaults]`段中，由安装脚本更新`profile-script`。
3.  <strong>校验配置</strong>：执行`fspm validate`命令（整行不带参数）校验`flysync.ini`语法。
4.  <strong>执行安装</strong>：执行`fspm install`完成服务注册。
5.  <strong>部署License</strong>：将`license.dat`复制到`install-directory`目录下。
6.  <strong>启动服务</strong>：执行`replicator start`启动同步服务。

<strong>验证方法</strong>：
执行`fsrepctl services`或`fsrepctl -service <服务名> status`，确认服务状态显示为`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查日志文件`fsrepsvc.log`和`replicator-user.log`。

### 2.3 HA高可用部署（企业版推荐）
HA部署需至少2台物理机器加1个虚拟节点（仅参与仲裁，不承载同步）。

1.  <strong>规划节点</strong>：
    *   源端集群节点（如DB_HOST）
    *   目标端集群节点（如DB_HOST, DB_HOST）
    *   虚拟节点（如DB_HOST:-1::0，端口写-1表示不参与选主）
2.  <strong>配置HA参数</strong>：
    在`flysync.ini`中配置HA集群信息，注意区分源端和目标的集群列表，不得混列。
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    repl_ha_cluster_mode=true
    # 目标端集群配置
    repl_ha_local_cluster_group_id=kfsha_target
    repl_ha_local_cluster_server_lists=DB_HOST:8081::100
    repl_ha_local_cluster_node_id=DB_HOST:8081::100
    # 源端集群配置
    repl_ha_master_cluster_group_id=kfsha_source
    repl_ha_master_cluster_server_lists=DB_HOST:8081::100
    ```
3.  <strong>配置config.properties</strong>：
    在HA包`conf`目录下，仅放置以下四个键，确保`nodeId`、`nodeLists`、`groupId`与`flysync.ini`中的HA参数一致。
    ```properties
    dataPath=../data
    groupId=kfsha_target
    nodeId=DB_HOST:8081::100
    nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
    ```
    ⚠️ <strong>警告</strong>：`nodeLists`必须列出同一集群的全部节点，成员集合需完全一致。若未达到半数节点在线，HA不会进行主备切换。

4.  <strong>启动与验证</strong>：
    启动各节点服务后，通过管控平台或命令行检查集群状态。确保主备角色分配正确，且虚拟节点仅作为仲裁节点存在。

## 3. 配置异构数据同步

KFS支持一对一、一对多、多对一及级联等多种同步拓扑。以下以“关系型数据库源端 -> 金仓数据库目标端”的异构同步为例。

### 3.1 配置源端与目标端连接
在`flysync.ini`中分别定义源端和目标端的服务段。

<strong>源端配置示例（Oracle）</strong>：
```ini
[oracle_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
# Oracle需配置tnsnames.ora或连接串
enable-heterogeneous-master=true
```

<strong>目标端配置示例（KingbaseES）</strong>：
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

### 3.2 配置同步对象与过滤规则
通过`property`参数控制同步范围，避免全库同步带来的资源浪费。

*   <strong>指定同步Schema/表</strong>：
    使用`replicator.filter.replicate.do`参数指定需要同步的对象。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围必须由`filter`参数控制。

*   <strong>恢复参数配置</strong>：
    配置自动恢复策略，确保网络抖动后能自动重连。
    ```ini
    repl_auto_recovery_max_attempts=30
    repl_auto_recovery_delay_interval=60s
    repl_auto_recovery_reset_interval=300s
    ```
    <strong>注意</strong>：上述参数为默认值或示例值，实际生产环境中可根据业务容忍度调整。

### 3.3 启动同步任务
配置完成后，重启Replicator服务以加载新配置。
<strong>验证方法</strong>：
执行`fsrepctl wait -state ONLINE -limit 60`等待服务上线。检查`appliedLastSeqno`是否持续增长，`appliedLatency`是否在可接受范围内。

## 4. 验证测试与数据一致性

同步链路启动后，必须进行数据一致性校验，这是KFS的核心优势之一。

### 4.1 基础链路验证
1.  在源端数据库中插入测试数据。
2.  观察目标端金仓数据库中数据是否准实时出现。
3.  检查同步延迟监控指标，确保无长时间堆积。

### 4.2 数据一致性校验与修复
KFS提供图形化界面、命令行工具及精简模式校验，支持全量与增量比对。

*   <strong>执行校验</strong>：
    使用命令行工具或管控平台发起校验任务。支持基于MD5的行级比对，以及基于数据库快照的比对修复。
*   <strong>修复机制</strong>：
    若发现不一致，可启用基于SCN或快照的修复功能。该功能能避免数据冲突，确保目标端数据与源端保持一致。
*   <strong>验证标准</strong>：
    校验完成后，生成校验报告。确认差异率为0，或所有差异记录均已通过修复机制处理完毕。

<strong>💡 建议</strong>：生产环境中，不要仅依赖进程状态（`state: ONLINE`）。建议每日或每周执行一次全量或增量校验，利用KFS内置的校验修复功能保持数据一致性，这是保障“数据不丢失”的关键闭环。

## 5. 常见问题 (FAQ)

### Q：同步任务启动失败，提示连接源端数据库超时？
A：请检查源端防火墙策略是否放行同步端口；确认源端数据库监听状态正常；检查KFS节点到源端的网络连通性；确认源端已开启归档日志或Binlog，且同步账号权限正确。

### Q：异构数据库字符集不一致导致数据乱码或同步失败？
A：检查源端与目标端的字符集映射关系。KFS支持字符集转换，可在配置中调整字符集转换参数，或统一目标端字符集以匹配源端。

### Q：HA部署中主备节点无法自动切换？
A：首先确认集群中在线节点数是否达到半数以上；检查共享存储挂载状态及心跳网络延迟；查看`fsrepsvc.log`中是否有资源争用或脑裂报错；确认`config.properties`中的`nodeLists`配置无误。

### Q：数据校验发现大量不一致，如何快速定位？
A：使用KFS的精简模式校验（MD5校验）快速定位差异表；检查源端和目标端的DDL变更是否同步；确认`filter`过滤规则是否意外排除了部分数据；检查是否存在未同步的批量更新操作。

### Q：全量搬迁速度过慢，如何优化？
A：增加并行度配置（参考性能基准）；检查目标端索引是否在建表后重建而非实时构建，以减少I/O压力；优化网络带宽；确保源端和目标端数据库参数（如PGA、SGA）配置合理。

## 6. 最佳实践

*   <strong>生产环境务必启用HA部署</strong>：利用KFS的HA特性保障同步链路高可用，避免单点故障导致数据不同步。确保虚拟节点仅参与仲裁，不承载同步负载。
*   <strong>定期执行数据一致性校验</strong>：不要仅依赖进程状态，建议每日/每周执行一次全量或增量校验，利用内置修复功能保持数据一致性。
*   <strong>精细化配置同步范围</strong>：避免全库同步，通过`filter`参数精确控制需要同步的表和字段，降低资源消耗和网络压力。
*   <strong>监控与告警集成</strong>：将KFS的同步延迟、进程状态、队列长度等指标接入运维监控平台，实现故障早发现、早处理。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
