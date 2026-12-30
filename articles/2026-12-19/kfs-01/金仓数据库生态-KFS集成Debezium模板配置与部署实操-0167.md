# 金仓数据库生态｜KFS集成Debezium模板配置与部署实操

本文档旨在指导运维工程师在电科金仓异构数据同步软件Kingbase FlySync（简称KFS）环境中，通过Flink CDC连接器集成Debezium进行CDC数据同步。我们将详细阐述如何配置Debezium快照模式及偏移量存储，并验证同步链路的稳定性。本指南适用于已采购KFS的DBA和运维工程师，目标是在Linux环境下完成KFS的安装、HA集群配置及与Flink CDC的集成部署。

## 1. 操作目标

本操作的核心目标是实现<strong>KFS与Flink CDC/Debezium平台的无缝集成</strong>。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，可与KingbaseES（KES）数据库互补。通过集成，您可以将新增的KES数据库接入到客户已有的Flink CDC或Debezium数据同步平台中，实现异构数据源的实时同步。

适用环境说明：
*   <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, Ubuntu 20.04+）。
*   <strong>KFS版本</strong>：企业版（支持基于事务的同步及HA部署）。
*   <strong>依赖组件</strong>：Java Runtime Environment (JRE)，Flink集群（用于运行CDC连接器）。
*   <strong>网络要求</strong>：KFS节点间、KFS与Flink节点间需保持低延迟互通，确保端口（如8081、11000等）可达。

## 2. 环境准备

在开始安装前，请确保满足以下系统要求并完成前置检查。

### 2.1 系统要求与依赖

KFS对硬件资源有一定要求，具体性能表现取决于源端数据量及同步拓扑复杂度。在1C2G环境下，增量同步能力约为文档给出的吞吐口径/天，全量搬迁对外口径为文档给出的全量搬迁口径。请根据实际数据规模规划资源。

*   <strong>内存</strong>：建议至少2GB以上，以支持Replicator服务及HA心跳检测。
*   <strong>磁盘</strong>：需预留足够空间存放`fsrepsvc.log`、`failure_record_file.log`等日志文件，以及`dbselector.db`等元数据文件。
*   <strong>Java环境</strong>：确保系统已安装兼容版本的JDK/JRE。

### 2.2 前置检查清单

*   [ ] 确认KFS安装目录权限正确（建议由专用用户如`kfs_user`运行）。
*   [ ] 检查防火墙规则，确保<strong>8081</strong>（HA示例端口）、<strong>8089</strong>（管控平台）、<strong>8090</strong>（服务中心）等端口未被占用。
*   [ ] 确认源数据库（如多种主流数据库及数据源）已开启Binlog/WAL日志，并创建了具备只读权限的同步用户。
*   [ ] 验证Flink集群状态正常，且已准备好`kingbase-cdc`连接器所需的JAR包。

## 3. 安装部署

### 3.1 KFS组件安装

请按照标准命令行形态进行安装。首先解压安装包，并在安装用户的`$HOME`目录下编写`flysync.ini`配置文件。

```bash
# 1. 解压安装包
tar -zxvf kfs-install-package.tar.gz -C /opt/kfs/

# 2. 编写配置文件 flysync.ini (示例片段)
cat > ~/flysync.ini << EOF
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
EOF

# 3. 校验配置
fspm validate

# 4. 执行安装
fspm install
```

⚠️ <strong>警告</strong>：`fspm validate`仅校验`flysync.ini`语法，不带安装包或目录参数。若校验失败，请检查缩进及键值对格式。

### 3.2 HA集群配置

KFS支持高可用（HA）部署，需配置`config.properties`文件。HA至少需要2台机器加1个可ping通的虚拟节点。

```properties
# 位于 HA 包 conf 目录下的 config.properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

*   <strong>节点说明</strong>：`nodeId`格式为`IP:端口::优先级`。虚拟节点端口可写为`-1`（如`DB_HOST:-1::0`），仅参与仲裁，不承载同步。
*   <strong>一致性要求</strong>：`repl_ha_local_cluster_server_lists`（目标端）与`repl_ha_master_cluster_server_lists`（源端）必须分别列出各自集群的成员，<strong>不得混列</strong>。

### 3.3 验证KFS服务状态

安装完成后，复制`license.dat`到安装目录，并启动服务。

```bash
# 启动复制器
replicator start

# 验证服务状态
fsrepctl services
```

执行后应看到服务状态为`state: ONLINE`。若显示`ERROR`或`OFFLINE`，请检查`fsrepsvc.log`日志排查端口冲突或配置错误。

## 4. 配置步骤

### 4.1 Flink SQL集成配置

在Flink SQL中创建同步表时，使用`kingbase-cdc`连接器。KFS支持通过该连接器集成Debezium进行数据同步。

```sql
CREATE TABLE source_table (
    id INT,
    name STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'connector' = 'kingbase-cdc',
    'hostname' = 'DB_HOST',
    'port' = '3306',
    'username' = 'sync_user',
    'password' = '<占位符>',
    'database-name' = 'test_db',
    'table-name' = 'test_table'
);
```

### 4.2 Debezium参数详解

通过`with`子句配置以`debezium.`为前缀的参数，以控制同步行为。

*   <strong>`debezium.snapshot.mode`</strong>：配置快照模式。常见值包括`initial`（首次同步时全量）、`never`（仅增量）等。
*   <strong>`debezium.offset.storage.file.filename`</strong>：指定偏移量存储地址，确保断点续传能力。

<strong>示例配置：</strong>

```sql
WITH (
    -- 其他基础配置...
    'debezium.snapshot.mode' = 'initial',
    'debezium.offset.storage.file.filename' = '/data/flink/offsets/offset.dat'
);
```

### 4.3 同步范围过滤配置

在`flysync.ini`中，使用`property=replicator.filter.replicate.do`参数指定同步范围。默认解析所有表对象DML，可通过正则表达式过滤特定表。

```ini
[mysql_master]
# 仅同步 flysync 开头的表
property=replicator.filter.replicate.do=flysync.*
```

## 5. 验证测试

### 5.1 链路连通性验证

执行`fsrepctl wait -state ONLINE -limit 60`等待服务完全上线。检查`appliedLastSeqno`是否增长，以及`appliedLatency`是否在可接受范围内。

### 5.2 数据一致性校验

KFS支持数据一致性校验与自动修复功能。

1.  <strong>创建校验任务</strong>：支持单次、定时或周期执行。
2.  <strong>大表分片校验</strong>：对于大表，启用分片校验以提升性能。
3.  <strong>自动修复</strong>：配置自动修复校验失败的任务，支持出错跳过并记录日志。

```bash
# 示例：启动校验任务（具体命令依版本而定，通常通过管控平台或CLI）
fsrepctl validate --task-id <task_id> --auto-fix true
```

## 6. 常见问题

### Q：KFS集成的Debezium具体认证版本有哪些？
A：KFS支持通过Flink CDC连接器集成Debezium，具体兼容版本建议联系厂商确认，以确保与当前Flink及源数据库版本的兼容性。

### Q：如何配置KFS以支持Debezium的快照模式（Snapshot Mode）？
A：在Flink SQL的`WITH`子句中，添加`'debezium.snapshot.mode' = 'initial'`（或其他有效值）即可配置。

### Q：KFS与Debezium集成后的典型同步延迟是多少？
A：延迟取决于网络带宽、源端日志吞吐量及目标端写入性能。在1C2G环境下，增量同步能力约为文档给出的吞吐口径/天。具体延迟需结合版本/组件确认，建议在生产环境进行压测。

### Q：在HA模式下，如何确保KFS节点间的数据同步一致性？
A：KFS支持基于事务的同步，提供端到端的事务级完整性和一致性保护。HA集群中，未达到半数节点在线时不会切换主节点，确保数据不丢失。

### Q：当同步任务失败时，KFS如何自动修复或跳过错误记录？
A：KFS支持校验修复出错跳过，并记录校验同步日志。可在校验任务配置中启用自动修复，系统会自动处理校验失败的数据块。

## 7. 最佳实践

### 7.1 性能调优建议

*   <strong>资源隔离</strong>：KFS作为独立进程运行，建议与数据库实例部署在不同物理机或容器内，避免资源争抢。
*   <strong>批量提交</strong>：调整源端日志抓取频率和目标端批量写入大小，以平衡CPU使用率与吞吐量。

### 7.2 高可用部署规范

*   <strong>拓扑选择</strong>：KFS支持1对1、1对N、N对1、双向及级联拓扑。对于关键业务，建议使用<strong>双向同步</strong>或<strong>级联同步</strong>以增强冗余。
*   <strong>节点仲裁</strong>：HA配置中务必包含虚拟节点（端口为-1），以确保在节点宕机时能正确选举主节点。
*   <strong>监控告警</strong>：监控`fsrepsvc.log`中的`ERROR`级别日志，以及`appliedLatency`指标，设置阈值告警。

💡 <strong>建议</strong>：在生产环境中，定期执行数据一致性校验任务，并保留校验日志至少30天，以便快速定位数据不一致问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
