# 金仓数据库生态｜Kingbase FlySync数据分发部署：拓扑搭建与监控实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/9146c424-4aa1-4c8d-a715-4842d1985663.webp)

本文旨在指导已采购 <strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师，完成数据分发场景下的拓扑搭建与监控验证。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专门用于异构数据平台间的实时/增量数据同步。本指南基于[KFS企业版](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，涵盖从环境准备、拓扑配置到故障恢复验证的完整操作流。

## 1. 环境准备与资源预估

在开始部署前，需确认源端数据库已开启必要的日志机制，并评估系统资源是否满足KFS运行要求。

- <strong>日志配置</strong>：源端Oracle需开启Archive Log，MySQL需开启Binlog，KingbaseES需开启WAL归档。
- <strong>资源预估</strong>：
    - <strong>CPU占用</strong>：同步进程对源系统的CPU占用率应控制在 <strong>5%以内</strong>，建议为KFS进程分配独立CPU核心，避免影响源库性能。
    - <strong>同步性能</strong>：单数据源极限同步性能支持日增归档量 <strong>≤5TB</strong>。
    - <strong>网络环境</strong>：确保源端、KFS服务器、目标端之间网络互通，且防火墙开放KFS所需端口（如管控平台8089、服务中心8090等）。

## 2. 安装部署KFS服务端

使用标准命令行形态进行安装。假设安装用户为 `kfs_admin`，安装目录为 `/opt/kfs/install`。

1.  <strong>解压安装包</strong>：
    ```bash
    tar -zxvf kfs_enterprise_v002r002b20240526.tar.gz -C /opt/kfs/
    ```

2.  <strong>编写配置文件</strong>：
    在安装用户 `$HOME` 目录下创建 `flysync.ini`。根据KFS纠错依据，HA配置需严格区分源端与目标端集群，且端口需符合默认值规范。
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    # 示例HA配置，需根据实际拓扑调整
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

3.  <strong>校验与安装</strong>：
    ```bash
    cd /opt/kfs/install
    ./fspm validate
    ./fspm install
    ```

4.  <strong>启动服务</strong>：
    复制 `license.dat` 到安装目录，并启动服务。
    ```bash
    cp license.dat /opt/kfs/install/
    ./replicator start
    ```

<strong>预期结果</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到 `state: ONLINE`。

<strong>验证方法</strong>：
检查日志文件 `fsrepsvc.log`，确认无 `ERROR` 级别日志，且服务状态显示为 `ONLINE`。

## 3. 配置数据分发拓扑

KFS支持一对一、一对多、多对一及级联等多种拓扑结构。在数据分发场景下，重点在于配置分发规则与断点续传参数。

### 3.1 配置一对多分发

实现一个源端（如MySQL Master）向多个目标端（如KES Slave）分发数据。

1.  <strong>配置源端</strong>：在 `flysync.ini` 的 `[mysql_master]` 段中，确保 `enable-heterogeneous-master=true`。
2.  <strong>配置目标端</strong>：为每个目标端创建独立的同步任务段。
    ```ini
    [kes_slave_1]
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

    [kes_slave_2]
    role=slave
    master=DB_HOST
    master-kufl-port=3112
    members=DB_HOST
    kufl-port=3114
    replication-host=DB_HOST
    replication-port=54321
    replication-user=sync_user
    replication-password=<占位符>
    datasource-type=kingbase
    ```
    ⚠️ <strong>警告</strong>：修改配置前请备份 `flysync.ini`。确保目标库表结构与源端一致，或已配置好映射关系。

### 3.2 配置级联分发

在级联拓扑中，前一级目标端作为后一级源端。需确保中间节点同时配置为 `slave`（接收）和 `master`（发送）。

<strong>验证方法</strong>：
通过KFS[可视化监控看板](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/rac/运维指南/01-监控)，检查拓扑连线是否均为绿色，表示链路健康。

## 4. 验证测试与监控

部署完成后，需通过多维度验证确保数据分发稳定可靠。

### 4.1 链路状态与延迟验证

- <strong>状态检查</strong>：执行 `fsrepctl -service <服务名> status`，确认 `state: ONLINE`。
- <strong>延迟监控</strong>：KFS最小同步延迟可达 <strong>50ms</strong>。在监控看板上观察 `appliedLatency` 指标，确认其稳定在可接受范围内。
- <strong>资源监控</strong>：观察源端CPU占用率，确保同步进程未超过 <strong>5%</strong> 的阈值。

### 4.2 数据一致性校验

KFS支持数据一致性比对和修复。

1.  <strong>插入测试数据</strong>：在源端插入少量测试记录。
2.  <strong>实时观察</strong>：确认目标端在亚秒级内出现相同记录。
3.  <strong>全量校验</strong>：使用内置校验工具比对源端与目标端的数据行数或哈希值。

<strong>预期结果</strong>：校验工具输出显示源端与目标端数据一致，无差异记录。

### 4.3 故障恢复与断点续传验证

模拟目标节点宕机或网络中断，验证KFS的断点续传能力。

1.  <strong>模拟故障</strong>：停止目标端KFS服务或断开网络。
2.  <strong>记录断点</strong>：观察同步停止时的 `appliedLastSeqno`。
3.  <strong>恢复服务</strong>：重启目标端KFS服务。
4.  <strong>验证续传</strong>：确认服务重新进入 `ONLINE` 状态，并从断点处继续同步，未丢失中断期间的数据。

⚠️ <strong>警告</strong>：断点续传依赖checkpoint文件完整性。请确保磁盘空间充足，且 `repl_auto_recovery_max_attempts`（默认30次）等恢复参数配置合理。

## 5. 常见问题

### Q: KFS支持哪些具体的数据库版本作为数据分发的源端和目标端？
A: 源端支持Oracle (10g-2022, RAC/ADG), MySQL (5.5.48-8.0), MariaDB (5.x/10), SQL Server (2008-2022), KingbaseES (V7-V9R1)。目标端通常支持KES及主流关系型数据库，具体需参考版本兼容性矩阵。

### Q: 在“一对多”数据分发拓扑中，如果某个目标节点故障，会影响其他节点的同步吗？
A: 不会。KFS支持独立的同步链路，单个目标节点故障（断点续传）不会影响其他目标节点的同步进程，重启后会自动从断点恢复。

### Q: KFS的数据同步延迟最低是多少？如何监控？
A: 最小同步延迟可达50ms。可通过KFS提供的可视化监控看板实时查看各链路的同步速率、延迟时间及拓扑状态。

### Q: 如果源端数据量巨大（日增超过1TB），KFS能扛得住吗？
A: KFS单个数据源极限同步性能支持日增归档量 <strong>≤5TB</strong>。但需注意，同步进程对源系统的CPU占用率应控制在5%以内，建议评估源库资源余量。

### Q: 数据分发过程中如何保证源端和目标端的数据一致性？
A: KFS支持数据一致性比对和修复功能。部署后可通过内置校验工具定期比对源端与目标端数据，发现不一致时可触发修复流程。

## 6. 最佳实践

💡 <strong>建议</strong>：
1.  <strong>拓扑规划</strong>：避免过深的级联层级，建议扁平化一对多结构以降低单点故障影响。
2.  <strong>监控告警</strong>：配置延迟超过阈值（如1s）时的邮件/短信告警，及时发现同步瓶颈。
3.  <strong>定期校验</strong>：生产环境建议每日执行一次全量数据一致性校验，确保长期运行的数据准确性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
