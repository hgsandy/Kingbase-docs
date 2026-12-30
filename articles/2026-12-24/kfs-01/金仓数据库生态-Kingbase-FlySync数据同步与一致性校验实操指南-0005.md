# 金仓数据库生态｜Kingbase FlySync数据同步与一致性校验实操指南

本文旨在指导已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，完成KFS服务的安装部署、同步范围过滤配置以及数据一致性校验与修复的实操验证。

<strong>适用环境</strong>：
- 源端：多种主流关系型数据库（如MySQL、Oracle等，具体兼容性建议联系厂商确认）。
- 目标端：KingbaseES（KES）数据库，默认版本V9。
- 网络环境：源端与目标端网络互通，防火墙已放行KFS所需端口（RMI/JMX、KUFL、管控平台等）。

<strong>操作目标</strong>：
1. 完成KFS基础服务安装与HA集群配置。
2. 通过 `replicator.filter.replicate.do` 参数精确控制同步对象范围。
3. 执行数据一致性校验，验证自动修复与跳过错误能力。

## 操作目标与环境准备

在开始部署前，需确保运行环境满足KFS的基础依赖。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，其核心在于实时同步、断点续传及高容错能力。

<strong>前置检查清单</strong>：
- <strong>Java环境</strong>：确保安装用户具备执行权限，JDK版本符合安装包要求。
- <strong>端口规划</strong>：确认以下端口未被占用，且防火墙策略已开放：
  - <strong>11000/11001</strong>：RMI/JMX通信端口。
  - <strong>3112</strong>：KUFL（Kingbase Unified Fault Line）端口，用于源端捕获。
  - <strong>8089/8090/8091</strong>：管控平台、服务中心、比对服务默认端口（注意：8088无官方默认依据，避免使用；HA示例端口8081需明确标注为示例）。
- <strong>磁盘空间</strong>：确保安装目录及数据目录有足够空间，特别是日志目录（`fsrepsvc.log`、`failure_record_file.log`等）需定期监控，但<strong>具体Purge清理命令或参数因知识库证据不足，此处不提供具体脚本，建议结合操作系统层面的日志轮转工具（如logrotate）进行通用管理</strong>。

## 安装部署与关键配置

KFS的安装与配置需严格遵循文件结构，特别是HA集群模式下的参数隔离。

### 安装部署步骤

1. <strong>解压安装包</strong>：
   ```bash
   tar -zxvf kfs-install-package.tar.gz -C /opt/kfs/
   ```

2. <strong>编写配置文件</strong>：
   在安装用户 `$HOME` 目录下创建 `flysync.ini`。对于HA集群，需区分源端（Master）与目标端（Local）配置。

   <strong>⚠️ 警告</strong>：HA配置中，`repl_ha_local_cluster_server_lists` 必须仅包含目标集群成员，`repl_ha_master_cluster_server_lists` 必须仅包含源集群成员，两者不得混列。虚拟节点（不参与选主）端口应写为 `-1`（如 `DB_HOST:-1::0`）。

   ```ini
   [defaults]
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   # HA集群模式开关
   repl_ha_cluster_mode=true
   # 目标端集群配置
   repl_ha_local_cluster_group_id=kfsha_target
   repl_ha_local_cluster_server_lists=DB_HOST:8081::100
   repl_ha_local_cluster_node_id=DB_HOST:8081::100
   # 源端集群配置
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
   # 同步范围过滤配置见下文
   property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
   property=replicator.extractor.dbms.serverId=1001
   # 恢复参数示例值，默认值为30/60s/300s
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

3. <strong>HA包配置文件</strong>：
   在HA包的 `conf` 目录下创建 `config.properties`，仅包含以下四个键：
   ```properties
   dataPath=../data
   groupId=kfsha_target
   nodeId=DB_HOST:8081::100
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
   ```

4. <strong>验证与安装</strong>：
   ```bash
   # 校验配置文件语法
   fspm validate

   # 执行安装
   fspm install

   # 复制license文件
   cp license.dat /opt/kfs/install/
   ```

5. <strong>启动服务</strong>：
   ```bash
   replicator start
   ```

### 关键配置：同步范围过滤

KFS默认解析所有表对象的DML语句。为减少源端负载并优化性能，建议通过 `property=replicator.filter.replicate.do` 指定同步范围。

- <strong>配置示例</strong>：`property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。真正的过滤由上述 `replicate.do` 参数控制。

<strong>预期结果</strong>：配置生效后，KFS仅捕获并传输指定库表的数据变更。

## 验证测试：数据一致性校验实操

KFS企业版支持数据一致性校验与修复能力，包括自动修复、跳过错误继续同步及忽略故障等功能。

### 启动数据校验任务

1. <strong>执行校验命令</strong>：
   通过管控平台或命令行触发校验任务。支持单次手动、定时或定期执行。
   ```bash
   # 示例：触发全量一致性校验
   # 具体命令需参考管控平台界面或对应API文档
   ```

2. <strong>监控校验状态</strong>：
   使用 `fsrepctl` 命令查看服务状态及同步进度。
   ```bash
   fsrepctl services
   # 或
   fsrepctl -service replicator status
   ```
   <strong>预期结果</strong>：服务状态显示 `state: ONLINE`。若处于校验中，应观察到 `appliedLastSeqno` 增长，`appliedLatency` 保持低位。

### 验证校验结果与自动修复机制

1. <strong>查看校验报告</strong>：
   校验完成后，系统会生成校验报告。重点关注不一致的数据记录。

2. <strong>自动修复验证</strong>：
   - <strong>自动修复</strong>：KFS支持自动修复校验失败的任务。配置 `repl_auto_recovery_max_attempts`（默认30次）、`repl_auto_recovery_delay_interval`（默认60s）等参数控制重试行为。
   - <strong>跳过错误</strong>：若配置为跳过错误，KFS会在遇到不可修复错误时记录日志并继续同步后续数据，确保业务不中断。
   - <strong>忽略故障</strong>：可配置忽略特定类型的故障，不再重复提示。

<strong>⚠️ 警告</strong>：自动修复参数中的 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s` 为默认值。手册中出现的其他数值（如100/10s）仅为示例，实际部署请以默认值或明确证据为准。

<strong>验证方法</strong>：
- 执行 `fsrepctl wait -state ONLINE -limit 300` 等待服务稳定。
- 检查 `replicator-user.log` 和 `failure_record_file.log`，确认无持续报错，且校验任务状态为成功或已跳过已知错误。

## 常见问题与注意事项

### Q：KFS是否支持异构数据源之间的实时同步？
<strong>A</strong>：是的。KFS支持丰富的异构数据源（包括多种主流关系型数据库、开源数据库、云数据库及消息队列），并支持实时同步、断点续传及多种同步拓扑结构。

### Q：如何配置KFS仅同步特定表对象以减少负载？
<strong>A</strong>：在 `flysync.ini` 的对应服务段中，添加 `property=replicator.filter.replicate.do=<库名>.<表名>`。例如 `property=replicator.filter.replicate.do=sales.*` 表示同步sales库下的所有表。

### Q：KFS企业版是否支持数据一致性自动校验与修复？
<strong>A</strong>：支持。KFS企业版提供数据一致性校验、自动修复、跳过错误继续同步及忽略故障等功能，确保数据迁移或同步后的最终一致性。

### Q：当同步出现错误时，KFS能否跳过错误继续同步？
<strong>A</strong>：可以。通过配置校验与修复策略，KFS可在遇到特定错误时选择跳过，记录日志并继续同步后续数据，保证同步链路的连续性。

### Q：KFS是否支持断点续传功能？
<strong>A</strong>：支持。KFS具备高容错能力，支持断点续传。在网络中断或服务重启后，KFS可从断点处继续同步，无需从头开始。

## 最佳实践

### 同步性能优化建议
- <strong>同步范围最小化</strong>：务必使用 `replicator.filter.replicate.do` 过滤不需要同步的表，避免全量解析DML带来的源端性能损耗。
- <strong>HA集群规划</strong>：HA集群至少需要2台物理机器加1个虚拟节点（不参与选主）。确保 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 成员集合完全一致，避免脑裂或选主失败。

### 存储与日志管理通用建议
- <strong>日志监控</strong>：重点关注 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。由于知识库未提供具体的 `Purge` 命令或参数，<strong>建议通过操作系统层面的日志轮转工具（如Linux的logrotate）配置日志文件的自动归档与清理策略</strong>，以释放磁盘空间。
- <strong>端口管理</strong>：严格区分默认端口与示例端口。管控平台默认8089，服务中心8090，比对服务8091。HA示例端口8081需在文档中明确标注，避免与生产环境其他服务冲突。
- <strong>版本一致性</strong>：KFS版本序列与数据库产品独立。请确保KFS安装包与License版本匹配，且不混淆数据库（KES）的版本号。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
