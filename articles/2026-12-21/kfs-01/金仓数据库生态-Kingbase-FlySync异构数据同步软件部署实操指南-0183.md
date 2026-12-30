# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8dc8d485-cf7d-403d-810b-47d3b5bb15f5.webp)

本文面向已采购电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的DBA与运维工程师，旨在提供一份从环境准备、安装部署到链路验证的完整实操指南。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专为同城/异地容灾、数据集中共享与分发、数据分析平台建设及云迁移等场景设计。通过解析源端物理日志，KFS可实现任意方向按需流转，保证数据不丢失、状态可监控、流转数据量可统计、数据一致性可保障。

## 1. 操作目标

### 1.1 适用场景
本指南适用于构建<strong>数据共享交换平台</strong>，重点解决异构数据源（如多种主流关系型数据库、开源数据库、云数据库）到目标库之间的实时数据同步问题。KFS支持一对一、一对多、多对一、级联等多种同步拓扑结构，能够满足复杂的数据分发需求。

### 1.2 前置条件检查
在开始部署前，请确保满足以下基础条件：
1. <strong>操作系统</strong>：支持中标麒麟、银河麒麟及其他主流Linux操作系统。
2. <strong>硬件架构</strong>：支持X86、龙芯、飞腾、鲲鹏等CPU硬件体系结构。
3. <strong>网络连通性</strong>：确保KFS服务器与源数据库、目标数据库之间的网络互通，防火墙策略已放行所需端口。
4. <strong>源端配置</strong>：源数据库需开启归档模式或相应日志模式，以支持基于物理日志的CDC（变更数据捕获）解析。

## 2. 环境准备

### 2.1 系统与环境要求
KFS对系统资源占用极少，但为了保证高并发下的稳定性，建议目标服务器具备足够的I/O吞吐能力。安装用户需具备sudo权限，以便执行系统级配置修改。

### 2.2 依赖组件检查清单
KFS主要组件包括：服务中心（manager）、管控平台（console）、比对服务（compare）、同步程序（replicator）。请确认系统中已安装以下基础依赖（以CentOS/RHEL系为例）：
- `java`：JDK 1.8或以上版本。
- `net-tools`：用于网络连通性测试。
- `unzip`：用于解压部署包。

### 2.3 网络与端口规划
KFS各组件默认使用特定端口，部署前需确保这些端口未被占用。
- <strong>管控平台（Console）</strong>：默认HTTP端口为 <strong>8089</strong>。
- <strong>服务中心（Manager）</strong>：默认端口为 <strong>8090</strong>。
- <strong>比对服务（Compare）</strong>：默认端口为 <strong>8091</strong>。
- <strong>RMI/JMX通信</strong>：默认端口为 <strong>11000/11001</strong>。
- <strong>KUFL协议端口</strong>：默认端口为 <strong>3112</strong>（示例值，具体依配置而定）。

⚠️ <strong>警告</strong>：若环境中已存在其他服务占用上述端口，请在安装前修改端口规划或停止冲突服务，否则会导致组件启动失败。

## 3. 安装部署

### 3.1 服务端（Manager/Replicator）安装
KFS提供图形化安装程序及手动部署包。以下以Linux环境下手动解压并初始化为例。

1. <strong>解压安装包</strong>：
   将安装包上传至服务器，并解压至指定目录。
   ```bash
   # 假设安装包为 kfs_install.tar.gz
   tar -zxvf kfs_install.tar.gz -C /opt/kfs/
   ```

2. <strong>初始化配置</strong>：
   在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是KFS的核心配置入口，所有服务参数均在此定义。
   ```bash
   mkdir -p ~/.kfs
   cp /opt/kfs/config/flysync.ini.template ~/.kfs/flysync.ini
   ```

3. <strong>校验配置</strong>：
   使用 `fspm` 工具校验配置文件的语法正确性。
   ```bash
   <安装包解压目录>/tools/fspm validate
   ```
   <strong>预期结果</strong>：若配置无误，终端应输出 `Validate successful` 或类似成功提示；若有错，请根据报错信息修正 `flysync.ini`。

4. <strong>执行安装</strong>：
   执行安装命令，将配置写入系统环境。
   ```bash
   <安装包解压目录>/tools/fspm install
   ```
   <strong>预期结果</strong>：安装脚本会自动更新 `~/.bash_profile` 等环境变量文件。

### 3.2 管控平台（Console）安装
管控平台通常与服务中心部署在同一节点或分离部署。若分离部署，需在目标机器重复上述解压步骤，并修改 `flysync.ini` 中的连接地址指向服务中心IP。

### 3.3 服务启动与状态确认
1. <strong>复制License</strong>：
   将获取的 `license.dat` 文件复制到安装目录。
   ```bash
   cp license.dat /opt/kfs/install/
   ```

2. <strong>启动服务</strong>：
   启动同步程序。
   ```bash
   <安装包解压目录>/tools/replicator start
   ```

3. <strong>验证状态</strong>：
   使用 `fsrepctl` 命令检查服务状态。
   ```bash
   <安装包解压目录>/tools/fsrepctl services
   ```
   <strong>预期结果</strong>：关键服务（如 `replicator`、`manager`）的 `state` 字段应显示为 <strong>`ONLINE`</strong>。若显示 `OFFLINE` 或 `ERROR`，请查看日志文件 `fsrepsvc.log` 排查原因。

## 4. 配置步骤

### 4.1 服务中心（Manager）关键配置
在 `flysync.ini` 的 `[defaults]` 段中，需配置集群模式及HA参数。
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 示例HA配置，需根据实际IP修改
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```
<strong>关键点</strong>：HA集群中，`local` 列表存放目标端集群成员，`master` 列表存放源端集群成员，两者不得混淆。

### 4.2 同步进程（Replicator）配置
定义源端（Master）和目标端（Slave）的连接信息。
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
# 过滤规则示例：只同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001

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
<strong>关键点</strong>：`datasource-type` 必须与源/目标数据库类型一致；dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.3 异构源端特殊配置
- <strong>Oracle源端</strong>：需确保数据库处于 `ARCHIVELOG` 模式，并开启附加日志（Supplemental Logging）。
- <strong>MySQL源端</strong>：需开启 `binlog` 格式为 `ROW`，并设置 `server-id`。
- <strong>SQL Server源端</strong>：需启用事务日志读取权限。

⚠️ <strong>警告</strong>：若源端未开启相应日志模式，KFS将无法捕获变更数据，导致同步链路建立失败或数据不一致。

## 5. 验证测试

### 5.1 基础连通性验证
在KFS服务器上，使用 `telnet` 或 `nc` 测试与源/目标数据库的网络连通性。
```bash
telnet DB_HOST 3306
telnet DB_HOST 54321
```
<strong>预期结果</strong>：连接成功，显示空白屏幕或返回字符，表示网络端口可达。

### 5.2 同步链路功能验证
1. <strong>启动同步任务</strong>：
   通过管控平台或命令行启动同步任务。
   ```bash
   <安装包解压目录>/tools/fsrepctl wait -state ONLINE -limit 60
   ```
   <strong>预期结果</strong>：命令在60秒内返回，表示服务已在线。

2. <strong>观察日志</strong>：
   查看 `replicator-user.log`，寻找 `State: ONLINE` 及 `appliedLastSeqno` 增长日志。
   <strong>关键点</strong>：`appliedLastSeqno` 的持续增长证明数据正在被应用。

### 5.3 数据一致性校验
KFS内置比对服务，可在同步完成后进行数据校验。
1. 在管控平台触发“数据校验”任务。
2. 比对服务将对比源端和目标端的数据哈希值。
<strong>预期结果</strong>：校验任务完成，报告无差异。若存在差异，KFS支持断点续传和自动修复机制，确保最终一致性。

## 6. 常见问题

### Q: KFS支持哪些具体的CPU架构和操作系统版本？
A: KFS支持中标麒麟、银河麒麟及其他主流Linux操作系统；支持X86、龙芯、飞腾、鲲鹏等CPU硬件体系结构。具体版本兼容性建议向厂商确认。

### Q: 安装KFS时，Manager和Console默认使用的端口号是多少？
A: 管控平台（Console）默认HTTP端口为8089，服务中心（Manager）默认端口为8090，比对服务默认端口为8091。RMI/JMX默认端口为11000/11001。

### Q: 配置Oracle源端同步时，需要开启哪些特定的日志模式？
A: Oracle源端需开启 `ARCHIVELOG` 模式，并启用附加日志（Supplemental Logging），以支持基于物理日志的CDC解析。

### Q: 如何判断同步链路已经成功建立且正在传输数据？
A: 执行 `fsrepctl services` 查看服务状态是否为 `ONLINE`，并检查日志中 `appliedLastSeqno` 是否持续增长，且 `appliedLatency` 保持在较低水平。

### Q: 如果同步中断，KFS是否支持断点续传？如何配置？
A: 是的，KFS支持断点续传。在 `flysync.ini` 中配置 `repl_auto_recovery_max_attempts`、`repl_auto_recovery_delay_interval` 等参数即可实现自动恢复。默认示例值为最大尝试30次，间隔60秒。

## 7. 最佳实践

### 7.1 监控与告警建议
建议将KFS的同步状态（`state: ONLINE/OFFLINE/ERROR`）和延迟指标（`appliedLatency`）接入统一的运维监控平台。当服务状态变为 `ERROR` 或延迟超过阈值时，及时触发告警，以便快速介入处理。

### 7.2 资源优化建议
- <strong>网络优化</strong>：确保KFS服务器与源/目标库之间的网络带宽充足，避免网络抖动导致同步中断。
- <strong>日志轮转</strong>：定期清理 `fsrepsvc.log` 等日志文件，防止磁盘占满影响服务运行。
- <strong>HA配置</strong>：对于关键业务，建议配置HA集群，确保单点故障时业务不中断。HA集群中，未达到半数节点在线时不会发生主备切换，请确保集群节点数量符合高可用要求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
