# 金仓数据库生态｜Kingbase FlySync不停机迁移：存量搬迁与增量同步实操指南

本文档面向已采购电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）的DBA和运维工程师，提供在业务不中断前提下，将数据从源数据库迁移至目标数据库的标准化实操指南。本指南聚焦于“存量数据初始搬迁 + 增量[数据实时同步](https://www.kingbase.com.cn/product/details_552_584.html)”的不停机迁移模式，通过快照方式完成全量数据搬迁，并利用KFS实时捕获并转换源端增量日志，确保数据零丢失且业务无感知。

## 1. 操作目标

### 1.1 场景定义：什么情况下选择不停机迁移
在核心业务系统运行期间，若需将数据从源数据库迁移至目标数据库，传统的停机窗口往往无法满足SLA要求。本场景适用于对数据一致性要求极高、且不允许长时间停机的生产环境。通过KFS配合迁移评估与执行工具，可实现一站式迁移，保证在源端业务持续写入的情况下，目标端数据能够实时追平。

### 1.2 核心机制：快照搬迁与增量同步原理
不停机迁移的核心在于<strong>存量搬迁与增量同步的并行处理</strong>。
1. <strong>存量搬迁</strong>：对源库当前数据做快照，整体传输到目标系统加载。支持通过中间库或指定SCN断点的方式进行快照迁移。
2. <strong>增量同步</strong>：KFS从指定位置开始实时捕获数据库日志中的增量数据，经过转换、过滤、序列化处理成KUFL协议数据，再批量载入目标端数据库。
3. <strong>容错机制</strong>：支持忽略错误继续搬迁，出错数据单独保存以便二次搬迁；支持统计搬迁模式、表信息、条目数、结果状态及异常信息。

## 2. 环境准备

### 2.1 系统与网络要求
在开始部署前，请确保源端与目标端网络互通，且满足以下基础条件：
- <strong>端口开放</strong>：确保KFS管控平台（默认8089）、服务中心（默认8090）及比对服务（默认8091）端口可达。
- <strong>资源预留</strong>：根据待迁移数据量预估磁盘空间，确保目标端有足够空间加载快照数据。

### 2.2 前置检查清单：源端与目标端配置
- <strong>源端</strong>：确认源数据库已开启日志归档模式，并创建具有只读权限的同步用户（如`sync_user`）。
- <strong>目标端</strong>：确认目标数据库（KingbaseES）已创建对应的目标Schema，并准备好接收增量数据。
- <strong>工具准备</strong>：根据KFS版本及具体需求，准备KDTS（Kingbase Data Transformation Service）或Kingbase Flysync Loader组件。

## 3. 安装部署

### 3.1 KFS服务安装与基础配置
1. <strong>解压安装包</strong>：将KFS安装包解压至指定目录。
2. <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下编写 `flysync.ini` 文件，配置源端与目标端连接信息。
3. <strong>校验配置</strong>：执行 `fspm validate` 命令校验 `flysync.ini` 语法及连接性。
4. <strong>安装服务</strong>：执行 `fspm install` 安装KFS服务。
5. <strong>部署License</strong>：复制 `license.dat` 至 `install-directory`。
6. <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。
7. <strong>验证状态</strong>：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 检查服务状态，预期应看到 `state: ONLINE`。

### 3.2 辅助工具（KDTS/Loader）部署说明
- <strong>KDTS-plus</strong>：适用于版本5.3.2及以上，负责迁移执行，包括对象/数据搬迁、转换及重试。
- <strong>Kingbase Flysync Loader</strong>：适用于版本5.3.1，作为存量数据迁移的辅助组件，配合KFS实现快照数据的快速加载。
- <strong>注意</strong>：具体工具选型需结合版本兼容性确认，核心能力均为支持快照搬迁与增量同步。

## 4. 配置步骤

### 4.1 配置存量搬迁任务（快照模式）
在 `flysync.ini` 中配置源端与目标端的基础连接信息，并启用异构主库支持。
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
```
<strong>预期结果</strong>：配置校验通过，KFS能够识别源端数据库类型及连接信息。

### 4.2 配置增量同步链路（CDC捕获）
配置目标端（Slave）信息，确保增量数据能正确路由至目标库。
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
<strong>验证方法</strong>：执行 `fsrepctl wait -state ONLINE -limit 60`，等待服务进入在线状态，确认KUFL端口监听正常。

### 4.3 版本适配性说明：KDTS-plus vs Kingbase Flysync Loader
- <strong>KDTS-plus</strong>：侧重于完整的迁移执行流程，包括对象结构转换、数据搬迁及迁移报告生成。
- <strong>Kingbase Flysync Loader</strong>：侧重于存量数据的快速加载，配合KFS的增量同步能力，实现“快照+增量”的无缝衔接。
- <strong>建议</strong>：若需完整迁移评估与执行报告，推荐使用KDTS-plus；若仅需快速数据搬迁与同步，可使用Loader组件。

## 5. 验证测试

### 5.1 全量搬迁完成验证
启动迁移任务后，通过KFS管控平台或命令行工具查看搬迁统计信息。
- <strong>检查项</strong>：搬迁模式、表信息、条目数、结果状态及异常信息。
- <strong>预期结果</strong>：全量数据搬迁状态显示为“完成”，且无严重错误。

### 5.2 增量同步延迟与一致性校验
- <strong>延迟监控</strong>：观察 `appliedLastSeqno` 的增长情况及 `appliedLatency`。
- <strong>一致性比对</strong>：使用KFS内置的比对服务对源端与目标端数据进行一致性校验。
- <strong>验证方法</strong>：执行比对任务，确保数据一致性校验结果为“一致”。若存在差异，KFS支持数据修复功能。

## 6. 常见问题

### Q：KFS在不停机迁移中，如何保证全量搬迁期间的增量数据不丢失？
A：KFS通过“快照全量搬迁 + 增量日志实时同步”机制保证数据不丢失。在全量搬迁期间，KFS实时捕获源端产生的增量数据，并在快照加载完成后，从断点处继续同步增量数据，确保数据零丢失。

### Q：存量迁移工具KDTS-plus和Kingbase Flysync Loader有何区别，我该选哪个？
A：KDTS-plus是完整的迁移执行工具，包含对象转换、数据搬迁及报告生成；Kingbase Flysync Loader是5.3.1版本中的存量数据加载组件。若需完整迁移流程，选KDTS-plus；若侧重快速数据搬迁，可选Loader。具体兼容性建议向厂商确认。

### Q：迁移过程中如果发生网络中断，能否断点续传？
A：支持。KFS支持断点续传功能，网络中断恢复后，可从断点处继续同步增量数据，无需重新全量搬迁。

### Q：如何确认迁移后的数据与源端完全一致？
A：KFS提供数据一致性比对和修复功能。迁移完成后，执行比对任务，系统会统计差异数据并支持自动修复，确保源端与目标端数据一致。

### Q：如果搬迁过程中某张表数据报错，会影响其他表吗？
A：不会。KFS支持忽略错误继续搬迁，出错数据会单独保存，以便进行二次搬迁。其他表的数据搬迁不受影响。

## 7. 最佳实践

### 7.1 性能优化建议
- <strong>资源规划</strong>：根据数据量合理规划源端与目标端的网络带宽及磁盘IO，避免同步过程成为瓶颈。
- <strong>参数调优</strong>：根据实际环境调整 `repl_auto_recovery_max_attempts` 等恢复参数，示例值为30次，可根据实际情况调整。

### 7.2 监控与告警配置建议
- <strong>日志监控</strong>：定期检查 `fsrepsvc.log`、`failure_record_file.log` 及 `replicator-user.log`，及时发现异常。
- <strong>状态监控</strong>：通过 `fsrepctl services` 监控服务状态，确保 `state: ONLINE`。若出现 `ERROR` 状态，需立即排查。
- <strong>告警配置</strong>：建议对同步延迟超过阈值（如10秒）或服务状态异常配置告警，以便快速响应。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
