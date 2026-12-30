# 金仓数据库生态｜Kingbase FlySync部署实操：从零搭建异构数据同步链路

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a1cec312-8cb7-455a-835b-bc6dfd0198d7.webp)

## 1. 操作目标与适用环境

### 1.1 操作目标
本文档旨在指导已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，在Linux环境下从零搭建异构数据同步链路。KFS是一款基于增量日志解析技术的数据同步软件，独立于数据库运行，不承载业务数据存储与查询。通过本文档，您将掌握KFS的安装部署、源端（Master）与目标端（Slave）的关键配置、服务启动验证以及常见问题的排查方法，实现异构源与目标之间的实时、增量数据同步。

### 1.2 适用环境与前提条件
本指南适用于主流Linux操作系统环境。部署前请确保满足以下前提条件：
- <strong>网络连通性</strong>：源数据库、目标数据库及KFS部署节点之间网络互通，防火墙已开放所需端口（默认RMI端口11000，KUFL端口3112等）。
- <strong>数据库权限</strong>：源端和目标端数据库已创建专用同步用户，并授予相应权限（推荐DBA权限，或最小化权限集）。
- <strong>资源准备</strong>：KFS部署服务器需具备足够的CPU和内存资源，<strong>同步进程对源系统的CPU占用率应控制在5%以内</strong>，具体资源配额可根据业务负载调整。

## 2. 环境准备与前置检查

### 2.1 系统资源要求
KFS支持多处理器环境，建议部署节点具备多核CPU以支持多线程并行解析与入库。虽然具体性能指标受数据表结构复杂度、网络带宽等因素影响，但KFS设计目标是在大数据量下实现低资源占用。若需评估全量搬迁或增量同步的具体性能表现，建议在实际生产环境进行小规模测试，<strong>具体兼容性建议向厂商确认</strong>以获取针对您业务场景的详细性能基线。

### 2.2 数据库用户权限配置
KFS需要通过解析源端日志获取变更数据，因此源端数据库用户的权限配置至关重要。
- <strong>推荐配置</strong>：直接授予专用用户（如 `FLYSYNC`）`DBA` 权限，可避免复杂的权限配置问题。
- <strong>最小化权限配置</strong>：若因安全合规要求无法授予DBA权限，需手动授予以下权限：
  - 基础权限：`CONNECT`、`RESOURCE`、`CREATE SESSION`、`UNLIMITED TABLESPACE`、`CREATE TABLE`。
  - 日志解析权限：`LOGMINING`、`SELECT ANY DICTIONARY`、`SELECT ANY TRANSACTION`、`SELECT ANY TABLE`。
  - 特定包执行权限：`DBMS_FLASHBACK`、`DBMS_LOGMNR`、`DBMS_LOGMNR_D`、`DBMS_LOGMNR_INTERNAL`、`DBMS_LOGMNR_LOGREP_DICT`、`DBMS_LOGMNR_SESSION` 等包的 `EXECUTE` 权限。
  - 若源端为Oracle，还需确保用户具备访问数据字典视图的权限。

### 2.3 依赖组件检查
- <strong>JDK环境</strong>：确保部署节点已安装兼容版本的JDK，并配置 `JAVA_HOME` 环境变量。
- <strong>JDBC驱动</strong>：准备源端和目标端数据库对应的JDBC驱动jar包，后续需复制到KFS安装目录。

## 3. KFS安装部署步骤

### 3.1 软件包解压与环境初始化
1. 将KFS安装包上传至部署节点的指定目录。
2. 解压安装包：
   ```bash
   tar -zxvf KingbaseFlySync.tar.gz -C /opt/kfs/
   ```
3. 进入安装目录，初始化基础环境。

### 3.2 JDBC驱动配置
将源端和目标端数据库的JDBC驱动jar包复制到KFS的lib目录，确保同步进程能够连接异构数据库。
```bash
cp mysql-connector-java.jar /opt/kfs/lib/
cp ojdbc8.jar /opt/kfs/lib/
```

### 3.3 License授权配置
将获取的 `license.dat` 文件复制到KFS的安装目录下，确保授权文件路径正确，否则服务启动时将因授权无效而失败。

⚠️ <strong>警告</strong>：License文件丢失或损坏将导致KFS无法启动或同步功能受限，请务必妥善保管备份。

## 4. 关键配置与参数设置

KFS的核心配置通过 `flysync.ini` 文件完成。需分别在源端和目标端创建该文件，并配置 `[defaults]` 及各角色段。

### 4.1 源端（Master）配置详解
在源端节点创建 `flysync.ini`，配置如下关键参数：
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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
<strong>关键说明</strong>：
- `role=master`：标识该节点为源端。
- `replication-*`：填写源数据库的实际连接信息。
- `kufl-port`：默认3112，用于KUFL中间文件存储与传输。
- `property=replicator.filter.replicate.do`：用于指定同步范围，此处示例为同步 `flysync.*` 下的对象。

### 4.2 目标端（Slave）配置详解
在目标端节点创建 `flysync.ini`，配置如下：
```ini
[defaults]
# [defaults] 部分与源端保持一致，确保RMI和HA配置同步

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
<strong>关键说明</strong>：
- `role=slave`：标识该节点为目标端。
- `master-kufl-port`：必须与源端的 `kufl-port` 一致，确保链路连通。
- `replication-*`：填写目标数据库的连接信息。

### 4.3 关键参数说明
- <strong>RMI端口</strong>：默认11000，用于KFS内部组件通信。
- <strong>KUFL端口</strong>：源端默认3112，目标端可自定义（如3113），用于日志传输。
- <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts` 默认30，`repl_auto_recovery_delay_interval` 默认60s，`repl_auto_recovery_reset_interval` 默认300s。这些参数控制同步故障后的自动重试行为，示例值可根据实际网络稳定性调整。

## 5. 验证测试与链路确认

### 5.1 服务启动与状态检查
1. 执行校验命令，确保配置无误：
   ```bash
   fspm validate
   ```
2. 安装并更新环境变量：
   ```bash
   fspm install
   source ~/.bash_profile
   ```
3. 启动同步服务：
   ```bash
   replicator start
   ```
4. 检查服务状态，确认所有服务状态为 `ONLINE`：
   ```bash
   fsrepctl services
   # 或针对特定服务检查
   fsrepctl -service replicator status
   ```
   <strong>预期结果</strong>：输出中应显示 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

### 5.2 同步链路连通性验证
启动服务后，通过观察日志和状态命令确认链路连通性。
- <strong>日志检查</strong>：查看 `replicator-user.log`，确认是否成功连接源端并解析日志，以及是否成功连接目标端。
- <strong>状态监控</strong>：使用 `fsrepctl status` 查看同步进度，关注 `appliedLastSeqno` 是否增长，以及 `appliedLatency`（同步延迟）。<strong>最小数据同步延迟可达50ms</strong>，具体延迟受网络和数据量影响。

### 5.3 初步数据同步验证
在源端插入测试数据，观察目标端是否实时出现。
- <strong>断点续传验证</strong>：模拟源端或目标端数据库重启，或KFS服务故障重启，确认同步进程能否自动恢复并续传，<strong>支持节点故障重启后自动恢复及断点续传</strong>。
- <strong>数据校验</strong>：KFS支持同步结果自动校验。若发现数据不一致，可通过内置校验工具查看差异并进行修复，<strong>支持分区子表校验和大表分片校验</strong>。

## 6. 常见问题排查

### Q: KFS源端和目标端分别需要配置什么角色？
A: 源端配置 `role=master`，目标端配置 `role=slave`。在 `flysync.ini` 的对应段中明确指定。

### Q: 如果无法授予DBA权限，需要授予哪些具体的数据库包权限？
A: 需授予 `DBMS_FLASHBACK`、`DBMS_LOGMNR`、`DBMS_LOGMNR_D`、`DBMS_LOGMNR_INTERNAL`、`DBMS_LOGMNR_LOGREP_DICT`、`DBMS_LOGMNR_SESSION` 等包的执行权限，以及 `LOGMINING`、`SELECT ANY DICTIONARY` 等基础权限。具体权限列表建议根据源端数据库类型（如Oracle）查阅官方文档确认。

### Q: KFS默认的RMI端口和KUFL端口分别是多少？
A: 默认RMI端口为11000，KUFL端口默认3112。这些端口可在 `flysync.ini` 的 `[defaults]` 段中修改。

### Q: 如何配置以指定同步特定的表对象进行过滤？
A: 在源端配置的 `property=replicator.filter.replicate.do` 参数中指定。例如 `property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 模式下的所有对象。

### Q: 启动KFS服务后，如何判断源端和目标端是否成功连接？
A: 执行 `fsrepctl services`，若所有服务状态显示为 `state: ONLINE`，且日志中无连接报错，则表明连接成功。同时可通过观察 `appliedLastSeqno` 的增长来确认数据同步正在进行。

## 7. 最佳实践建议

### 7.1 权限最小化原则
出于安全考虑，建议遵循权限最小化原则。若无法授予DBA权限，请严格按照上述“最小化权限配置”列表授予权限，并定期审计同步用户的访问日志。

### 7.2 性能调优建议
- <strong>多线程并行</strong>：KFS支持多线程并行解析和入库，建议在配置中启用多线程选项，以提升大数据量下的同步性能。
- <strong>小事务合并</strong>：启用小事务合并入库功能，减少目标端的写入开销，提升整体吞吐量。
- <strong>资源监控</strong>：定期监控KFS进程对源端CPU的占用率，确保其在5%以内，避免影响源端业务性能。若占用率过高，可考虑增加KFS部署节点的资源或优化同步对象范围。

💡 <strong>建议</strong>：在生产环境部署前，务必在测试环境中进行全链路验证，包括断点续传、故障切换和数据校验功能，以确保同步链路的可靠性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
