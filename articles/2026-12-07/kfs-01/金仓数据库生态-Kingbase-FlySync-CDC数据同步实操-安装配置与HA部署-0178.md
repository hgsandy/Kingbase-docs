# 金仓数据库生态｜Kingbase FlySync CDC数据同步实操：安装配置与HA部署

本文档面向已采购电科金仓异构数据同步软件[Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的DBA和运维工程师，提供端到端的CDC（Change Data Capture）数据同步实操指南。操作目标是实现异构数据源（如Oracle、MySQL等）到目标数据库的实时增量同步，并部署高可用（HA）集群以保障业务连续性。适用环境包括Linux操作系统及多种主流数据库及数据源。

## 1. 操作目标与适用环境

KFS是基于增量日志解析技术的异构数据同步工具，通过[KUFL文件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)进行端到端传输，具备断点续传、事务级一致性保证及数据校验能力。

### 1.1 本文目标：实现异构数据源的实时 CDC 同步与 HA 部署
核心目标包括：
1.  <strong>快速安装</strong>：掌握KFS的标准命令行安装流程，配置RMI、KUFL等基础端口。
2.  <strong>异构连接</strong>：配置源端（如Oracle、MySQL等）与目标端（如金仓数据库）的连接参数。
3.  <strong>HA部署</strong>：通过`nodeId`优先级配置，实现主备节点自动选举与故障切换。
4.  <strong>验证监控</strong>：通过可视化看板确认同步延迟、成功率及数据一致性。

### 1.2 适用环境：操作系统、数据库版本兼容性列表
KFS支持广泛的数据源类型，具体包括：
*   <strong>Oracle</strong>：10g/11g/12c/19c，支持RAC/DataGuard等集群架构。
*   <strong>MySQL</strong>：5.7/8.0，支持集群模式。
*   <strong>金仓数据库</strong>：V7/V8R2/V8R3/V8R6/V9。
*   <strong>其他</strong>：国产数据库、DB2、Kafka、Greenplum、PostgreSQL等。
*具体版本兼容性建议向厂商确认，确保源端归档日志开启且权限配置正确。*

## 2. 环境准备与前置检查

在安装前，需确保网络端口通畅，数据库处于正确模式，并规划好关键端口。

### 2.1 系统依赖与资源要求
KFS运行依赖Java环境及足够的磁盘空间用于存储KUFL文件。
*   <strong>资源评估</strong>：请根据实际数据量评估服务器资源，全量搬迁性能受网络带宽和磁盘IO影响。

### 2.2 数据库前置配置
*   <strong>源端</strong>：Oracle需开启归档模式并补充日志；MySQL需开启Binlog。
*   <strong>权限</strong>：同步用户需具备读取归档日志或Binlog的权限，以及目标端的写入权限。
*   <strong>SSL加密</strong>：若源端为Oracle且要求加密传输，需配置SSL证书。

### 2.3 网络端口规划
需确保防火墙放行以下端口：
*   <strong>RMI端口</strong>：默认11000（示例中可配置为11003）。
*   <strong>KUFL端口</strong>：默认3112（源端示例中可配置为4754）。
*   <strong>HA集群端口</strong>：示例中使用8081，<strong>此为示例端口，非全局默认值</strong>，需根据实际规划调整。
*   <strong>管控与服务中心</strong>：管控平台、服务中心及比对服务的默认端口可能因版本而异，请以实际安装包文档为准。

## 3. KFS 安装部署实操

使用标准命令行形态进行安装。

### 3.1 安装包解压与环境变量配置
1.  解压安装包至指定目录。
2.  在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    ```
3.  执行校验命令，<strong>该命令只校验 flysync.ini，不带安装包或目录参数</strong>。
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：校验通过，无报错信息。

### 3.2 启动 KFS 基础服务并验证进程状态
1.  执行安装命令：
    ```bash
    fspm install
    ```
2.  复制 `license.dat` 到安装目录。
3.  启动复制器服务：
    ```bash
    replicator start
    ```
4.  验证服务状态，<strong>应看到 `state: ONLINE`</strong>。
    ```bash
    fsrepctl services
    ```
    <strong>预期结果</strong>：服务状态显示为 `ONLINE`，若为 `OFFLINE` 或 `ERROR` 需检查日志 `fsrepsvc.log`。

## 4. 关键配置步骤

配置 `flysync.ini` 是同步的核心，需确保源端与目标端参数准确。

### 4.1 数据源连接配置
在 `flysync.ini` 中配置源端（如MySQL）和目标端（如金仓数据库）的连接信息。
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
```
<strong>预期结果</strong>：KFS能成功解析源端增量日志。

### 4.2 同步任务配置
配置同步范围、断点续传及映射规则。
```ini
[mysql_master]
# ... 上述连接配置 ...
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
# 断点续传与自动恢复参数
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
<strong>注意</strong>：`repl_auto_recovery_max_attempts` 默认值为30，`repl_auto_recovery_delay_interval` 默认60s，`repl_auto_recovery_reset_interval` 默认300s。手册中的其他数值仅为示例。
<strong>预期结果</strong>：同步任务启动后，开始捕获源端变更。

### 4.3 HA 集群配置
配置高可用集群，<strong>HA至少需要2台机器加1个可ping通的虚拟节点</strong>。
在目标端 `flysync.ini` 中配置HA参数：
```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```
在HA包 `conf` 目录下创建 `config.properties`，<strong>仅包含以下四个键</strong>：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
<strong>关键约束</strong>：
*   `nodeId` 格式为 `IP:PORT::PRIORITY`，数字越大优先级越高。
*   `repl_ha_local_cluster_server_lists` 放目标集群成员，`repl_ha_master_cluster_server_lists` 放源集群成员，<strong>两者不得混列</strong>。
*   虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
*   <strong>未达到半数节点在线时HA不会选主</strong>，切换前需核对节点状态。

## 5. 验证测试与监控

部署完成后，需通过命令和看板验证同步链路。

### 5.1 全量搬迁与增量同步验证方法
1.  使用 `fsrepctl wait` 命令等待服务上线：
    ```bash
    fsrepctl wait -state ONLINE -limit 300
    ```
    <strong>预期结果</strong>：命令在300秒内返回，表示服务进入 `ONLINE` 状态。
2.  检查日志文件 `replicator-user.log`，确认无报错。

### 5.2 可视化监控看板解读
登录管控平台，查看以下关键指标：
*   <strong>同步延迟</strong>：实时同步延迟时间（含TOP10任务）。
*   <strong>同步速度</strong>：数据条数/分钟。
*   <strong>成功率</strong>：同步成功率百分比。
*   <strong>故障信息</strong>：总故障数及处理率。
<strong>关键结论</strong>：重点关注 `appliedLatency` 和 `appliedLastSeqno` 的增长情况，确保延迟在可控范围内。

### 5.3 数据一致性校验操作
KFS支持自动校验、差异查看及修复手段。
*   <strong>大表分片校验</strong>：针对大表，建议启用分片校验策略，避免全表扫描导致性能抖动。
*   <strong>校验结果</strong>：若发现数据不一致，可通过内置修复工具进行修复，确保源端与目标端数据一致。

## 6. 常见问题与快速解决

### Q: KFS 支持哪些源端和目标端数据库？我的 Oracle 11g RAC 或 MySQL 8.0 集群是否支持？
A: KFS 广泛支持异构数据源。源端/目标端支持包括：Oracle (10g/11g/12c/19c, 支持 RAC/DataGuard)、MySQL (5.7/8.0, 支持集群)、金仓数据库(V7/V8R2-V9)、国产数据库、DB2、Kafka 等。具体版本兼容性请参考对应数据库文档。

### Q: 在配置 HA 集群时，如何确保主节点故障时自动切换？优先级如何设置？
A: 在 HA 配置中，使用 `nodeId` 格式 `IP:PORT::PRIORITY`。系统自动选择优先级（PRIORITY）数字最大的节点作为主机。当主机故障时，KFS 支持节点故障自动恢复，需确保网络连通性及 KUFL 端口通畅。

### Q: 同步过程中如果网络中断，数据会丢失吗？如何保证一致性？
A: KFS 支持断点续传和事务级一致性保证。基于 KUFL 文件进行端到端传输，支持断点续传。同时，系统提供数据校验功能（自动校验、差异查看），确保源端与目标端数据一致。

### Q: 如何监控当前的同步延迟和成功率？
A: KFS 提供可视化监控看板。可查看实时同步延迟时间（含 TOP10）、实时同步速度（条数/分钟）、同步成功率（百分比）、历史同步数据量趋势以及系统故障信息（总故障数、处理率）。

### Q: 源端数据库连接失败怎么办？是否支持加密连接？
A: KFS 支持连接数据源失败时自动重连（默认重试 5 次）。对于 Oracle 数据源，支持 SSL 加密连接，需在配置中启用 SSL 相关参数以确保传输安全。

## 7. 最佳实践建议

### 7.1 大表分片校验策略
对于千万级以上大表，建议启用分片校验。这能显著降低校验期间的数据库负载，并加快校验完成速度。<strong>分片大小建议根据服务器内存和IO能力动态调整</strong>。

### 7.2 网络稳定性与断点续传优化
*   <strong>网络保障</strong>：确保源端与目标端之间网络稳定，KUFL端口（默认3112）和RMI端口（默认11000）防火墙放行。
*   <strong>断点续传</strong>：KFS支持断点续传，网络中断恢复后，同步任务会自动从断点继续，无需重新全量同步。
*   <strong>拓扑选择</strong>：根据业务需求选择一对一、一对多、多对一或级联拓扑，<strong>避免过度复杂的级联结构导致延迟累积</strong>。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
