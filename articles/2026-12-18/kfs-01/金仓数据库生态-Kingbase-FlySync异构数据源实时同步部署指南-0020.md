# 金仓数据库生态｜Kingbase FlySync异构数据源实时同步部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在为已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师提供一份从安装到验证的实操指南。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，主要面向异构数据平台间实现实时、增量数据同步。本文以<strong>分离部署</strong>（KFS与数据库异机）为例，演示如何搭建从异构源（如MySQL）到金仓数据库（KingbaseES，简称KES）的实时同步链路，确保数据不丢失、状态可监控且流转数据量可统计。

## 操作目标与环境准备

### 1.1 本文适用范围与前置检查清单

本指南适用于Linux和Windows平台，支持X86及国产龙芯、飞腾、鲲鹏等CPU架构。在开始部署前，请确保满足以下前置条件：

1.  <strong>网络连通性</strong>：源数据库、目标数据库（KES）与KFS部署节点之间网络互通，特别是端口可达。
2.  <strong>系统依赖</strong>：确保目标服务器已安装JDK（建议版本1.8及以上），并配置好JAVA_HOME环境变量。
3.  <strong>数据库权限</strong>：
    *   <strong>源端</strong>：需具备读取物理日志（如Binlog/WAL）的权限，以及同步用户（sync_user）的SELECT权限。
    *   <strong>目标端</strong>：需具备同步用户（sync_user）的INSERT/UPDATE/DELETE权限。
4.  <strong>资源评估</strong>：KFS主要组件包括服务中心、管控平台、比对服务、同步程序。建议根据数据量配置足够的CPU和内存资源。

### 1.2 系统依赖与CPU架构适配说明

KFS具有良好的跨平台兼容性，支持集中部署（KFS与数据库同机）和分离部署（KFS与数据库异机）。本文采用<strong>分离部署</strong>模式，将KFS部署在独立的应用服务器上，以避免同步任务对源/目标数据库业务性能造成干扰。

<strong>⚠️ 警告</strong>：请勿在源数据库或目标数据库的主进程所在服务器直接安装KFS核心同步组件，以免占用关键IO资源。

## 安装部署指南

### 2.1 分离部署模式下的组件安装

请按照以下步骤在KFS部署服务器上完成安装。假设安装用户为 `kfs_admin`，安装目录为 `/opt/kfs/install`。

<strong>步骤 1：解压安装包</strong>

```bash
# 假设安装包名为 kingbase_flysync.tar.gz
tar -zxvf kingbase_flysync.tar.gz -C /opt/kfs/
```

<strong>步骤 2：编写配置文件 flysync.ini</strong>

在安装用户 `$HOME` 目录下创建 `flysync.ini`。该文件是KFS的核心配置，需包含 `[defaults]` 及源/目标端的具体配置段。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 以下HA配置为示例，需根据实际集群节点调整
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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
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

<strong>预期结果</strong>：`flysync.ini` 文件创建成功，且包含所有必要键值对。

<strong>步骤 3：校验配置</strong>

使用 `fspm` 工具校验配置文件语法。

```bash
cd /opt/kfs/install/bin
./fspm validate
```

<strong>预期结果</strong>：无报错输出，提示配置校验通过。

<strong>步骤 4：执行安装</strong>

```bash
./fspm install
```

<strong>预期结果</strong>：安装脚本执行完毕，提示安装成功。

<strong>步骤 5：复制 License</strong>

将获取的 `license.dat` 文件复制到安装目录。

```bash
cp /path/to/license.dat /opt/kfs/install/
```

### 2.2 关键组件（服务中心、管控平台）启动验证

<strong>步骤 6：启动同步服务</strong>

```bash
./replicator start
```

<strong>步骤 7：验证服务状态</strong>

使用 `fsrepctl` 命令检查服务状态。

```bash
./fsrepctl services
```

<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

<strong>💡 建议</strong>：在生产环境中，建议配置 `fsrepctl wait -state ONLINE -limit 30` 脚本，确保服务完全就绪后再进行后续操作。

## 配置与同步链路搭建

### 3.1 管控平台初始化与数据源注册

KFS提供统一的可视化管控平台，默认端口为 <strong>8089</strong>（HTTP）。服务中心默认端口为 <strong>8090</strong>，比对服务默认端口为 <strong>8091</strong>。

1.  浏览器访问 `http://<KFS_IP>:8089`。
2.  使用默认管理员账号登录（具体账号密码请参考安装文档）。
3.  在“数据源管理”中注册源端（MySQL）和目标端（KES）数据库连接信息。

<strong>⚠️ 警告</strong>：请勿将管控平台端口修改为常见业务端口（如8080/8081），以避免冲突。若需自定义端口，请在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port` 并重启服务。

### 3.2 同步任务配置示例（含filter参数详解）

在管控平台创建同步任务时，核心在于配置 <strong>同步范围</strong>。

*   <strong>参数说明</strong>：`property=replicator.filter.replicate.do` 用于指定同步的数据库和表。
*   <strong>示例配置</strong>：`flysync.*` 表示同步 `flysync` 库下的所有表。
*   <strong>精确控制</strong>：若需仅同步特定表，可配置为 `flysync.table_a, flysync.table_b`。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围严格由上述 `property` 参数控制。

<strong>预期结果</strong>：在管控平台中成功创建任务，并显示“待启动”状态。

## 验证测试方案

### 4.1 初始数据搬迁验证

KFS支持数据初始搬迁能力，适用于首次全量同步场景。

1.  在管控平台启动同步任务，选择“全量+增量”模式。
2.  观察管控平台上的进度条及日志。
3.  <strong>验证方法</strong>：对比源端与目标端的记录数。

<strong>💡 建议</strong>：对于大数据量全量搬迁，官方口径为 <strong>文档给出的全量搬迁口径</strong>（具体性能视硬件配置而定）。在1C2G环境下，增量同步能力约为一天文档给出的吞吐口径，此为增量能力指标，非全量搬迁承诺。

### 4.2 实时CDC同步延迟与一致性验证

启动同步后，KFS基于物理日志解析技术，实现<strong>亚秒级</strong>同步。

1.  <strong>延迟验证</strong>：在源端插入一条测试数据，观察目标端出现该数据的时间。
2.  <strong>状态监控</strong>：执行 `fsrepctl services`，关注 `appliedLastSeqno` 是否持续增长，以及 `appliedLatency` 是否保持在低位。
3.  <strong>一致性比对</strong>：KFS提供数据一致性比对和修复功能。可在管控平台触发“一致性校验”，系统会自动比对源端与目标端数据差异，并提供修复手段。

<strong>预期结果</strong>：源端插入数据后，目标端在 <strong>1秒内</strong> 可见；`state` 保持 `ONLINE`；`appliedLatency` 无异常飙升。

## 常见问题与最佳实践

### 5.1 高频故障排查

<strong>Q: 同步过程中出现网络中断，数据能否自动续传？</strong>
A: 能。KFS支持高容错能力和断点续传。当网络恢复后，同步程序会自动从断点处继续同步，确保数据不丢失。

<strong>Q: 如何查看同步失败的具体原因？</strong>
A: 请检查日志文件 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。避免查找不存在的 `flysync.log`。

<strong>Q: 恢复参数默认值是多少？</strong>
A: 默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。这些参数可在 `flysync.ini` 中调整，但需注意手册中的其他数值（如100/10s）仅为示例，非默认值。

### 5.2 生产环境高可用与性能优化建议

<strong>💡 建议：HA集群配置</strong>
KFS支持高可用（HA）部署。HA至少需要 <strong>2台机器 + 1个虚拟节点</strong>。
*   虚拟节点（如 `DB_HOST:-1::0`）只参与仲裁，不承载同步。
*   确保 `repl_ha_local_cluster_server_lists`（目标端集群）和 `repl_ha_master_cluster_server_lists`（源端集群）列出的成员集合完全一致。
*   <strong>注意</strong>：未达到半数节点在线时，HA不会选主，同步将暂停。请在切换步骤前核对节点数量与在线状态。

<strong>💡 建议：端口管理</strong>
严格遵循默认端口规划：
*   管控平台：8089
*   服务中心：8090
*   比对服务：8091
*   RMI/JMX：11000/11001
*   KUFL：3112/3113
*   避免使用8088作为默认端口。

<strong>💡 建议：性能调优</strong>
KFS的性能依赖于源数据库的物理日志解析效率。建议确保源数据库的日志级别配置正确（如MySQL的binlog_format=ROW），并定期清理过期的日志文件，以避免解析异常。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
