# 金仓数据库生态｜Kingbase FlySync异构数据同步：部署与集成指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/b3f5dd02-d4c5-4e1e-9a94-6ccf319ff57f.webp)

本文档旨在指导运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的部署与配置，重点解决异构数据源（如Oracle、MySQL）向多种主流数据库及数据源（如Kafka、Greenplum）的实时同步集成。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过增量日志解析技术实现大规模数据的任意方向流转。

## 1. 操作目标

本指南适用于已采购KFS的DBA和运维工程师。操作目标包括：
1.  完成KFS软件包的安装与基础环境初始化。
2.  配置HA高可用集群，确保同步链路的高可靠性。
3.  建立从关系型数据库到多种主流数据库及数据源的目标端同步拓扑。
4.  验证同步链路的连通性、数据一致性及低延迟表现。

## 2. 环境准备

在开始部署前，需确认系统依赖、网络连通性及版本兼容性。

### 2.1 系统要求与依赖项

KFS运行依赖Java环境及基础Linux工具。请确保安装用户（如`kfsadmin`）具有`sudo`权限，并配置好`/etc/hosts`解析。

### 2.2 前置检查清单

*   <strong>网络连通性</strong>：源端、目标端及KFS部署节点之间需保持TCP/IP连通。
*   <strong>端口规划</strong>：
    *   <strong>管控平台</strong>：默认端口 <strong>8089</strong>。
    *   <strong>服务中心</strong>：默认端口 <strong>8090</strong>。
    *   <strong>比对服务</strong>：默认端口 <strong>8091</strong>。
    *   <strong>RMI端口</strong>：默认 <strong>11000</strong>（用于服务间通信）。
    *   <strong>KUFL端口</strong>：默认 <strong>3112</strong>（用于日志解析与传输）。
    *   ⚠️ <strong>注意</strong>：HA集群内部通信示例端口常使用8081，但这仅是示例值，非管控平台默认端口，配置时请勿混淆。

### 2.3 版本兼容性确认

KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。
*   <strong>源端支持</strong>：Oracle (10g-19c), MySQL (5.5-8.0), KingbaseES (V7-V9), SQL Server等。
*   <strong>目标端支持</strong>：Kafka (2.x), Greenplum (V8), PostgreSQL (10-13), KingbaseES等。
*   <strong>具体兼容性建议向厂商确认</strong>，特别是针对特定云数据库版本（如RDS）的兼容性需结合具体版本确认。

## 3. 安装部署

### 3.1 软件包获取与解压

将KFS安装包上传至安装节点，并解压至指定目录。

```bash
# 示例：解压安装包
tar -zxvf Kingbase_FlySync_V002R002Bxxxx.tar.gz -C /opt/kfs/
```

### 3.2 基础环境初始化

在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是KFS的核心配置文件，所有服务参数均在此定义。

<strong>预期结果</strong>：`flysync.ini` 文件创建成功，包含 `[defaults]` 及对应数据源配置段。

### 3.3 HA高可用集群部署步骤

KFS支持HA部署（KFS-HA），需至少2台物理机加1个虚拟节点构成仲裁集群。

1.  <strong>配置HA参数</strong>：
    在 `flysync.ini` 的 `[defaults]` 段中配置HA集群信息。

    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    repl_ha_cluster_mode=true
    # 目标端集群配置
    repl_ha_local_cluster_group_id=kfsha_target
    repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
    repl_ha_local_cluster_node_id=DB_HOST:8081::100
    # 源端集群配置
    repl_ha_master_cluster_group_id=kfsha_source
    repl_ha_master_cluster_server_lists=DB_HOST:8081::100
    ```

    ⚠️ <strong>警告</strong>：`repl_ha_local_cluster_server_lists`（目标端）与 `repl_ha_master_cluster_server_lists`（源端）不得混列。虚拟节点端口应设为 `-1`（如 `DB_HOST:-1::0`）以仅参与仲裁。

2.  <strong>配置 config.properties</strong>：
    在HA包的 `conf` 目录下创建 `config.properties`，仅包含以下四个键：

    ```properties
    dataPath=../data
    groupId=kfsha_target
    nodeId=DB_HOST:8081::100
    nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
    ```

3.  <strong>执行安装与启动</strong>：

    ```bash
    # 校验配置
    fspm validate

    # 安装服务
    fspm install

    # 复制license.dat到安装目录
    cp license.dat /opt/kfs/install/

    # 启动同步服务
    replicator start

    # 验证服务状态
    fsrepctl services
    ```

    <strong>预期结果</strong>：执行 `fsrepctl services` 后，应看到服务状态为 `state: ONLINE`。

## 4. 配置步骤

### 4.1 关键配置文件说明

KFS通过 `flysync.ini` 中的不同段落配置源端和目标端。

### 4.2 同步拓扑与数据源配置

以下示例展示从MySQL源端到KingbaseES目标端的配置片段。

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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 恢复参数示例值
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

### 4.3 同步范围过滤配置

通过 `property` 参数指定同步范围，避免同步全库数据。

```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>预期结果</strong>：仅同步 `flysync` 库下的对象。

### 4.4 版本适配性注意事项

KFS版本序列与数据库产品相互独立。若使用特定数据库版本（如Oracle 19c或MySQL 8.0），请确保KFS版本支持该版本的日志解析格式。

## 5. 验证测试

### 5.1 服务状态检查

使用 `fsrepctl` 命令检查服务状态。

```bash
fsrepctl -service replicator status
```

<strong>预期结果</strong>：输出中包含 `state: ONLINE`。若为 `ERROR` 或 `OFFLINE`，需检查日志 `fsrepsvc.log`。

### 5.2 同步链路连通性测试

在源端插入测试数据，观察目标端是否实时出现。

<strong>预期结果</strong>：数据应在 <strong>50ms</strong> 内同步至目标端。

### 5.3 数据一致性校验

KFS支持图形化界面及命令行数据校验。

1.  <strong>启动校验任务</strong>：
    ```bash
    fsrepctl validate -task <task_name>
    ```
2.  <strong>校验模式</strong>：支持精简模式、MD5模式、全量数据校验。
3.  <strong>自动修复</strong>：支持基于快照比对的自动修复差异数据，且不产生冲突。

<strong>预期结果</strong>：校验任务完成后，差异数据应被自动修复，最终状态为一致。

### 5.4 性能与延迟监控

*   <strong>延迟监控</strong>：关注 `appliedLatency` 指标，目标值应小于 <strong>50ms</strong>。
*   <strong>资源占用</strong>：同步进程对源系统的CPU占用率应控制在 <strong>5%以内</strong>。
*   <strong>性能指标</strong>：单个数据源日增归档量极限可达 <strong>5TB</strong>（增量同步场景）。

## 6. 常见问题

### Q: KFS在“数据湖”场景下，是否支持将Oracle数据实时同步到Kafka或Greenplum？

A: 是的。KFS支持异构数据源同步，目标端明确支持Kafka (2.1.0/2.4.0) 和 Greenplum (V8)，可实现实时增量同步。

### Q: 安装KFS时，管控平台和服务中心的默认端口是多少？HA配置中的8081端口是什么？

A: 管控平台默认端口为 <strong>8089</strong>，服务中心默认端口为 <strong>8090</strong>。HA配置示例中的8081端口通常指HA集群节点间内部通信端口，并非管控平台默认端口，配置时需区分场景，避免混淆。

### Q: 如果同步过程中发生数据库重启或主备切换，数据会丢失吗？

A: 不会。KFS支持断点续传能力，在数据库重启、主备集群切换、同步软件故障及恢复后，均能自动从断点处继续同步，保证数据不丢失。

### Q: 如何确保源端和目标端的数据一致性？如果发现差异怎么办？

A: KFS支持端到端事务级数据完整性。提供图形化界面及命令行数据校验功能（支持精简模式、MD5模式、全量数据校验）。支持基于快照比对的自动修复差异数据，且不产生冲突。

### Q: KFS对源数据库的性能影响大吗？如何优化同步性能？

A: 同步进程对源系统的CPU占用率通常在 <strong>5%以内</strong>。优化建议包括：启用多线程并行解析与并行入库，配置小事务合并入库，以支持单个数据源日增归档量≤5TB的高性能场景。

## 7. 最佳实践

💡 <strong>建议</strong>：在生产环境中，务必启用 <strong>小事务合并入库</strong> 和 <strong>多线程并行解析</strong> 功能。这不仅能将CPU占用率控制在5%以内，还能显著提升吞吐量，满足大数据量下的实时同步需求。

💡 <strong>建议</strong>：定期进行 <strong>数据一致性校验</strong>。建议初期使用全量校验确保基线一致，后续使用精简模式或MD5模式进行定期巡检，以便及时发现并修复潜在的数据差异。

💡 <strong>建议</strong>：启用 <strong>KUFL中间文件存储/传输加密</strong>。在跨网络或跨机房同步时，开启加密功能可保障数据传输安全，防止敏感数据泄露。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
