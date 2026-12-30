# 金仓数据库生态｜Kingbase FlySync异构数据同步：部署配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/9d1a9750-a40f-4fed-bbd1-7f55150273c1.webp)

本文旨在为已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师提供一份<strong>跟着做就能跑通</strong>的部署与配置指南。KFS是一款独立于数据库运行的数据同步软件，<strong>不承载业务数据存储与查询</strong>，主要面向异地容灾、数据集中共享等场景，通过[物理日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)解决异构数据平台间的实时数据移动流转问题。

本文聚焦于<strong>通用部署框架、关键配置逻辑及验证方法</strong>，确保读者能够基于现有知识库证据完成基础环境的搭建与核心参数配置。文中涉及的端口、HA配置及过滤参数均基于官方手册口径。

## 1. 操作目标

### 1.1 适用场景
KFS主要解决<strong>异构数据平台间任意方向的实时移动流转</strong>问题。其核心应用场景包括：
*   <strong>异地容灾</strong>：支持单向主备、双中心双活、多中心多活等实时容灾场景。
*   <strong>数据集中共享</strong>：实现数据实时分发、湖仓实时数据汇聚。
*   <strong>平滑迁移</strong>：支持通用无中间库平滑迁移方案及双轨并行解决方案。

### 1.2 目标读者与前置知识
*   <strong>目标读者</strong>：已采购KFS的DBA和运维工程师。
*   <strong>前置知识</strong>：读者需熟悉Linux/Unix操作系统基础命令、防火墙配置、以及源端和目标端数据库的基本权限管理。

## 2. 环境准备

### 2.1 操作系统与硬件要求
KFS具备无缝互操作能力，支持多种主流操作系统和硬件架构，确保在不同基础设施上的稳定运行。
*   <strong>操作系统</strong>：支持中标麒麟、银河麒麟、Linux等主流操作系统。
*   <strong>硬件架构</strong>：支持X86、龙芯、飞腾、鲲鹏等硬件架构。

### 2.2 支持的数据源列表
KFS企业版支持广泛的异构数据源，具体支持情况如下：
*   <strong>源端数据源</strong>：支持Oracle (10g/11g/12c/19c)、MySQL (5.5.48/5.7/8.0)、MariaDB (5.x/10)、SQL Server (2008-2022)、KingbaseES (V7-V9R1)、国产数据库DB (V4.5)、GreatSQL (8)等多种主流关系型数据库。
*   <strong>目标端数据源</strong>：支持Oracle、MySQL、MariaDB、SQL Server、KingbaseES、国产数据库、DB2、Kafka、KADB、Greenplum、PostgreSQL、SQL文件、RDS云数据库等。

> <strong>注意</strong>：具体兼容性建议联系厂商确认，不同版本可能存在细微差异。

### 2.3 前置检查清单
在开始部署前，请确保完成以下检查：
1.  <strong>网络连通性</strong>：源端、目标端与KFS部署节点之间的网络互通，特别是RMI、KUFL及数据库业务端口。
2.  <strong>数据库权限</strong>：源端数据库需具备读取物理日志的权限（如Oracle的归档日志读取权限，MySQL的binlog读取权限等），并创建专用的同步账号。
3.  <strong>资源规划</strong>：根据数据量规划磁盘空间与内存，<strong>1C2G环境下的增量同步能力约为文档给出的吞吐口径/天</strong>，全量搬迁对外口径为文档给出的全量搬迁口径，具体性能需结合现场硬件条件评估。

## 3. 安装部署框架

### 3.1 软件包获取与校验
1.  从官方渠道获取KFS安装包。
2.  解压安装包至目标目录。
3.  在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
4.  执行 `fspm validate` 命令校验配置文件格式是否正确。<strong>注意：`fspm validate` 整行不带参数，仅校验 `flysync.ini`。</strong>

### 3.2 目录结构与权限规划
*   建议将KFS安装目录规划在独立磁盘，如 `/opt/kfs/install`。
*   确保安装用户对安装目录具有读写权限。
*   <strong>⚠️警告</strong>：不要使用 `export KFS_HOME` 或 `RMI_PORT` 等环境变量，KFS配置统一写在 `flysync.ini` 的 `[defaults]` 段中，由 `fspm install` 自动更新 profile-script。

### 3.3 服务启动流程
1.  执行 `fspm install` 完成服务注册。
2.  将 `license.dat` 文件复制到安装目录。
3.  执行 `replicator start` 启动同步服务。
4.  使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。

## 4. 关键配置步骤

### 4.1 核心端口配置（RMI & KUFL）
KFS部署涉及两个核心端口，需确保防火墙放行。
*   <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于KFS实例间的RMI通信。
*   <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于KFS服务的KUFL通信。

在 `flysync.ini` 的 `[defaults]` 段中配置：
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

### 4.2 高可用（HA）节点配置
KFS支持HA部署，至少需要 <strong>2台机器 + 1个虚拟节点</strong>。
*   <strong>虚拟节点</strong>：`nodeId` 端口写 `-1`（形如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
*   <strong>节点格式</strong>：`IP:PORT::PRIORITY`，示例中使用的端口为 <strong>8081</strong>（示例值）。

在 `flysync.ini` 中配置HA集群信息：
```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```
<strong>⚠️警告</strong>：`repl_ha_local_cluster_server_lists` 放目标集群成员，`repl_ha_master_cluster_server_lists` 放源集群成员，两者不得混列。`config.properties` 中的 `nodeLists` 必须与上述列表成员集合完全一致。

### 4.3 同步范围过滤配置
默认情况下，KFS解析所有表对象的DML。若需指定同步范围，使用 `property=replicator.filter.replicate.do` 参数。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
*   <strong>过滤参数</strong>：例如 `flysync.*` 表示同步 `flysync` 库下所有表的DML。

在源端配置段（如 `[mysql_master]`）中配置：
```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

## 5. 验证测试

### 5.1 服务状态验证
执行 `fsrepctl services` 后，应看到服务状态为 `state: ONLINE`。
*   <strong>正确状态</strong>：`state: ONLINE`
*   <strong>错误状态</strong>：`state: OFFLINE` 或 `state: ERROR`
*   <strong>禁止状态</strong>：不得使用 `running`、`active`、`UP` 等非标准描述。

### 5.2 同步链路连通性测试
使用 `fsrepctl wait -state ONLINE -limit <秒>` 命令等待服务完全就绪。
*   <strong>预期结果</strong>：命令返回后，检查日志文件 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log` 无报错信息。

### 5.3 数据一致性校验
1.  <strong>监控指标</strong>：关注 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否在可接受范围内。
2.  <strong>数据比对</strong>：在目标端执行计数比对，确保源端插入的数据在目标端可见。
3.  <strong>恢复参数</strong>：默认恢复参数为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`（手册示例值可能不同，请以实际配置为准，示例值需标注“示例”）。

## 6. 常见问题

### Q: KFS 支持哪些操作系统和硬件架构？
A: 支持中标麒麟、银河麒麟、Linux等操作系统；支持X86、龙芯、飞腾、鲲鹏等硬件架构。

### Q: KFS 部署时默认的 RMI 和 KUFL 端口是多少？
A: RMI端口默认为 <strong>11000</strong>，KUFL端口默认为 <strong>3112</strong>。请确保防火墙允许这些端口通信。

### Q: 如何在 KFS HA 模式下配置节点 ID？
A: 格式为 `IP:PORT::PRIORITY`。例如：`DB_HOST:8081::100`。请根据实际IP和端口修改。虚拟节点端口应设为 `-1`。

### Q: 如何指定只同步特定数据库或表的数据？
A: 使用参数 `property=replicator.filter.replicate.do`。例如 `flysync.*` 表示同步 `flysync` 库下所有表。默认情况下解析所有表对象DML。

### Q: KFS 支持哪些源端和目标端数据库？
A: 源端支持Oracle, MySQL, MariaDB, SQL Server, KingbaseES, 国产数据库DB, GreatSQL等；目标端支持Oracle, MySQL, MariaDB, SQL Server, KingbaseES, 国产数据库, DB2, Kafka, KADB, Greenplum, PostgreSQL, SQL文件, RDS等。

## 7. 最佳实践

### 7.1 网络与安全策略
*   <strong>端口白名单</strong>：除RMI(11000)和KUFL(3112)外，管控平台默认端口 <strong>8089</strong>，服务中心默认端口 <strong>8090</strong>，比对服务默认端口 <strong>8091</strong>。请确保这些端口在防火墙中开放。
*   <strong>虚拟节点</strong>：HA部署中务必配置一个不参与选主的虚拟节点，以确保在节点宕机时仲裁机制正常。

### 7.2 监控与告警建议
*   <strong>日志监控</strong>：定期轮询 `fsrepsvc.log` 和 `failure_record_file.log`，设置关键字告警（如 `ERROR`、`OFFLINE`）。
*   <strong>延迟监控</strong>：监控 `appliedLatency`，若延迟超过阈值（如5秒），应触发告警，排查网络或源端日志生成速度。
*   <strong>资源监控</strong>：关注CPU和内存使用率，<strong>1C2G环境下的增量同步能力约为文档给出的吞吐口径/天</strong>，若数据量激增，需及时扩容或优化过滤规则。

> <strong>💡 建议</strong>：在生产环境中，建议先在小规模数据上进行全链路测试，验证过滤规则与HA切换逻辑，再逐步扩大同步范围。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
