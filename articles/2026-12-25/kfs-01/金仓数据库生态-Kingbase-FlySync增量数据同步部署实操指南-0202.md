# 金仓数据库生态｜Kingbase FlySync增量数据同步部署实操指南

本文档旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，在异构数据源与目标端之间快速搭建增量数据同步链路。KFS通过解析源端数据库物理日志识别增量变化，并利用加密跟踪文件（KUFL）进行端到端传输，支持最小50ms延迟及断点续传能力。

## 操作目标

本指南的核心目标是完成KFS在典型异构环境下的安装与配置，建立稳定的增量同步通道。操作环境通常包含源端数据库（如多种主流关系型数据库）、目标端数据库（如金仓数据库）以及部署KFS服务的中间节点。

<strong>适用环境</strong>：
- 源端：支持多种主流关系型数据库及数据源（包括金仓数据库、Oracle等）。
- 目标端：金仓数据库或其他兼容数据库。
- 硬件要求：参考官方规格，<strong>极限同步性能下单个数据源日增归档量可达5TB</strong>，具体性能表现受网络带宽与磁盘IO影响，建议结合实际测试环境确认。

## 环境准备

在开始部署前，需确保网络互通及基础软件环境就绪。

1.  <strong>网络连通性检查</strong>：
    确保KFS服务节点与源端、目标端数据库之间的端口互通。需开放RMI/JMX端口（默认11000/11001）、KUFL端口（默认3112）以及管控平台端口（默认8089）。

2.  <strong>数据库用户权限</strong>：
    -   <strong>源端</strong>：需创建具备日志读取权限的同步用户（如 `sync_user`），确保其能访问归档日志或在线日志。
    -   <strong>目标端</strong>：需创建同步用户，具备目标库表的写入权限。

3.  <strong>依赖组件检查</strong>：
    确认Java环境已安装，且版本符合KFS运行要求。检查磁盘空间，确保 `/opt/kfs` 目录及数据目录有足够空间存储同步日志与临时文件。

## 安装部署

KFS的安装采用命令行方式，通过 `fspm` 工具进行包管理。

1.  <strong>解压安装包</strong>：
    将KFS安装包解压至指定目录。

2.  <strong>初始化配置</strong>：
    在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是KFS的核心配置，定义了源端、目标端及HA集群信息。

    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    # HA集群配置示例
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
    property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
    property=replicator.extractor.dbms.serverId=1001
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

    ⚠️ <strong>警告</strong>：`repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 需严格区分目标端与源端集群成员，不得混列。

3.  <strong>执行安装</strong>：
    使用 `fspm` 工具校验配置并安装服务。

    ```bash
    # 校验配置
    fspm validate

    # 安装服务
    fspm install
    ```

    <strong>预期结果</strong>：校验通过后，服务包安装至 `/opt/kfs/install` 目录。

4.  <strong>部署License</strong>：
    将 `license.dat` 复制到安装目录的 `conf` 文件夹下。

5.  <strong>启动服务</strong>：
    启动Replicator服务。

    ```bash
    replicator start
    ```

## 配置步骤

KFS的配置核心在于 `flysync.ini` 中的源端解析参数与目标端同步参数，以及HA模式下的 `config.properties`。

1.  <strong>源端解析配置</strong>：
    在 `[mysql_master]`（或对应源端段）中，配置 `datasource-type` 为源库类型。对于Oracle等异构源，需确保 `enable-heterogeneous-master=true` 以启用异构解析。

2.  <strong>目标端同步配置</strong>：
    在 `[kes_slave]` 段中，配置 `replication-host` 和 `replication-port` 指向目标库。

3.  <strong>HA集群配置</strong>：
    若启用高可用，需在HA包的 `conf` 目录下创建 `config.properties`。

    ```properties
    dataPath=../data
    groupId=kfsha_target
    nodeId=DB_HOST:8081::100
    nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
    ```

    <strong>注意</strong>：`nodeId` 和 `nodeLists` 仅出现在 `config.properties` 中。HA集群至少需2台物理机器加1个虚拟节点（端口写-1，如 `DB_HOST:-1::0`）参与仲裁。<strong>未达到半数节点在线时，HA不会进行主备切换</strong>。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 验证测试

部署完成后，需对同步链路、延迟及断点续传能力进行验证。

1.  <strong>服务状态验证</strong>：
    使用 `fsrepctl` 命令检查服务状态。

    ```bash
    fsrepctl services
    # 或检查特定服务
    fsrepctl -service replicator status
    ```

    <strong>预期结果</strong>：输出中应显示 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，需检查日志 `fsrepsvc.log` 或 `failure_record_file.log`。

2.  <strong>延迟与性能验证</strong>：
    在源端插入测试数据，观察目标端数据到达时间。

    <strong>预期结果</strong>：在正常网络环境下，<strong>最小数据同步延迟应达到50ms级别</strong>。监控 `appliedLastSeqno` 的增长速率，确保与源端归档量匹配。

3.  <strong>断点续传验证</strong>：
    模拟数据库重启或网络中断场景。

    <strong>操作步骤</strong>：
    -   停止源端数据库或切断网络。
    -   观察KFS服务状态，确认其进入等待或错误状态。
    -   恢复源端数据库或网络。
    -   重启KFS服务或等待自动恢复。

    <strong>预期结果</strong>：服务重新上线后，同步任务应自动从断点处继续，<strong>无需重新进行全量同步</strong>。日志中应出现恢复相关的记录，且 `appliedLatency` 恢复正常增长。

## 常见问题

### Q：KFS 支持哪些源端数据库进行增量同步？
A：KFS支持多种主流关系型数据库作为源端，包括金仓数据库（通过xlogical日志解析）、Oracle（通过无侵入式远程日志解析）等。具体兼容性建议联系厂商确认。

### Q：如何验证 KFS 的同步延迟是否达到 50ms 级别？
A：通过监控 `appliedLatency` 指标并结合业务数据插入时间戳进行比对。在标准网络环境下，KFS具备最小50ms的同步延迟能力。

### Q：遇到数据库重启或网络中断，同步任务会自动恢复吗？
A：是的。KFS支持断点续传功能。当数据库重启、主备切换或软件故障恢复后，同步任务会自动从断点处继续，确保数据一致性。

### Q：增量同步的最大性能瓶颈在哪里（如日增 5TB 的限制条件）？
A：KFS的极限同步性能为单个数据源日增归档量 ≤ 5TB。实际性能受源端日志生成速率、网络带宽及目标端写入性能影响。建议在实际环境中进行压力测试以确认具体阈值。

### Q：KUFL 加密跟踪文件在同步链路中起什么作用？
A：KUFL（加密跟踪文件）是KFS内部统一格式的传输载体。源端解析出的增量数据被封装进KUFL文件，通过加密通道端到端传输至目标端，确保数据传输的安全性与完整性。

## 最佳实践

💡 <strong>建议</strong>：在生产环境中，<strong>务必配置HA集群的仲裁节点</strong>（虚拟节点），以确保在主节点故障时能顺利完成选主切换，避免脑裂或同步中断。同时，定期检查 `failure_record_file.log`，及时发现并处理同步异常。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
