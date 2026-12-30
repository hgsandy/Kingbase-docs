# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置实操：环境准备

本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供从0到1的部署与配置指导。适用环境为异构数据源（如Oracle、MySQL、SQL Server等）到目标库（如KingbaseES、国产数据库、Kafka等）的实时/增量同步场景。通过本文，读者将掌握KFS管控平台的安装、HA集群配置、同步任务创建及一致性校验方法，确保数据流转稳定、状态可监控、同步结果可校验。

## 环境准备

在开始部署前，需确保基础设施满足KFS运行要求。KFS是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，因此对源端和目标端数据库的依赖主要在于日志开启和权限配置。

1. <strong>系统兼容性检查</strong>：确认服务器操作系统与KFS安装包兼容。参考产品手册中的支持矩阵，确保操作系统内核版本在官方支持范围内。
2. <strong>源端数据库配置</strong>：
    - <strong>Oracle</strong>：需开启归档日志（Archive Log），并配置好Redo Log解析权限。若使用RAC或DataGuard，需确保日志传输正常。
    - <strong>MySQL</strong>：需开启Binlog，并设置`binlog_format=ROW`，确保数据库用户具有`REPLICATION SLAVE`和`REPLICATION CLIENT`权限。
    - <strong>SQL Server</strong>：需开启事务日志备份或CDC功能，具体取决于同步模式。
3. <strong>目标端数据库配置</strong>：确保目标库预留足够的存储空间以容纳同步数据，并创建专用的同步用户，赋予相应的写入权限。
4. <strong>网络与端口检查</strong>：
    - <strong>管控平台</strong>：默认HTTP端口为<strong>8089</strong>，服务中心默认端口为<strong>8090</strong>，比对服务默认端口为<strong>8091</strong>。
    - <strong>RMI服务</strong>：默认端口为<strong>11000</strong>，用于KFS各组件间的通信。
    - <strong>KUFL服务</strong>：默认端口为<strong>3112</strong>，用于日志解析。
    - 确保管控节点与各数据库节点间这些端口互通，且未被其他服务占用。

## 安装部署

KFS的安装采用命令行方式，核心流程包括解压、配置、校验、安装及启动。

### 步骤一：安装KFS管控平台

1. <strong>解压安装包</strong>：将KFS安装包上传至服务器，使用解压命令解压至指定目录。
2. <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。这是KFS的核心配置文件，所有服务参数均在此定义。
3. <strong>校验配置</strong>：执行 `fspm validate` 命令（整行不带参数），校验 `flysync.ini` 的语法和参数合法性。
4. <strong>执行安装</strong>：校验通过后，执行 `fspm install` 命令进行安装。该命令会自动更新 `profile-script` 中的环境变量。
5. <strong>部署License</strong>：将 `license.dat` 文件复制到安装目录（`install-directory`）下。
6. <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。

> <strong>预期结果</strong>：KFS管控平台及同步服务成功启动，相关进程在系统中运行。

> <strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，查看输出中是否包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`。

### 步骤二：配置HA集群（关键）

生产环境建议部署高可用（HA）集群，避免单点故障。HA配置涉及源端集群和目标端集群两部分，需严格区分。

1. <strong>配置 `flysync.ini`</strong>：
    - 在 `[defaults]` 段中，设置 `repl_ha_cluster_mode=true`。
    - <strong>目标端集群配置</strong>：设置 `repl_ha_local_cluster_group_id`、`repl_ha_local_cluster_server_lists` 和 `repl_ha_local_cluster_node_id`。这些参数定义了目标端HA集群的成员列表和当前节点ID。
    - <strong>源端集群配置</strong>：设置 `repl_ha_master_cluster_group_id`、`repl_ha_master_cluster_server_lists`。这些参数定义了源端HA集群的成员列表。
    - <strong>注意</strong>：`repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 必须列出同一集群的全部节点，成员集合完全一致。源端和目标端集群不得混列。
    - <strong>虚拟节点</strong>：若需参与仲裁但不承载同步，可使用 `-1::0` 格式表示不参与选主的虚拟节点。

2. <strong>配置 `config.properties`</strong>：
    - 在HA包的 `conf` 目录下创建 `config.properties`。
    - 仅包含四个键：`dataPath`、`groupId`、`nodeId`、`nodeLists`。
    - `nodeId` 格式为 `IP:PORT::PRIORITY`，默认HA示例端口为 <strong>8081</strong>（需标明是示例，实际部署请根据规划调整）。
    - `nodeLists` 必须与 `flysync.ini` 中的集群列表完全一致。

⚠️ <strong>警告</strong>：`nodeId` 和 `nodeLists` 配置错误将导致集群脑裂或服务不可用。确保HA至少包含2台真实机器加1个虚拟节点，未达到半数节点在线时HA不会选主。

> <strong>验证方法</strong>：启动服务后，通过管控平台查看集群状态，或通过命令行工具检查节点状态是否为 `Active` 或 `Standby`，并确认日志中无脑裂报错。

## 配置步骤

配置同步任务前，需正确设置服务端口和数据源连接信息。

### 步骤一：配置同步服务端口

在 `flysync.ini` 中，针对每个数据源（如 `mysql_master`、`kes_slave`）配置以下关键参数：

- `rmi-port`：RMI通信端口，默认 <strong>11000</strong>。
- `kufl-port`：KUFL日志解析端口，默认 <strong>3112</strong>。
- `replication-host`：源端或目标端数据库IP。
- `replication-port`：源端或目标端数据库端口（如MySQL默认3306，KES默认54321）。
- `replication-user` / `replication-password`：数据库同步用户及密码。
- `datasource-type`：数据源类型（如 `mysql`、`kingbase`、`oracle`）。
- `datasource-mysql-conf`：MySQL配置文件路径（如 `/etc/my.cnf`）。

> <strong>版本适配性</strong>：确保配置的端口未被其他服务占用，且符合防火墙策略。不同数据库版本的默认端口可能不同，请以实际环境为准。

### 步骤二：配置数据源连接与同步任务

1. <strong>添加数据源</strong>：在可视化管控平台或通过命令行工具，添加源端（如Oracle 19c RAC）和目标端（如KES V9）的连接信息。
2. <strong>创建同步任务</strong>：
    - 选择同步拓扑：支持一对一、一对多、多对一、级联等多种模式。
    - 配置DDL同步：勾选“支持DDL操作”，确保表结构变更能同步。
    - 配置断点续传：开启断点续传功能，确保网络中断后能从断点继续同步，保证数据不丢失。
    - 配置同步模式：选择实时同步或增量同步。

> <strong>预期结果</strong>：同步任务创建成功，管控平台显示任务状态为“运行中”。

> <strong>验证方法</strong>：在源端执行少量插入/更新操作，观察目标端数据是否同步，并检查管控平台上的 `appliedLatency`（延迟）和 `appliedLastSeqno`（序列号）是否增长。

## 验证测试

部署完成后，需进行链路连通性、数据同步及一致性校验，确保同步链路稳定可靠。

### 1. 链路连通性验证

- 登录管控平台，检查源端和目标端的状态是否为“已连接”。
- 检查同步服务状态，确保 `state: ONLINE`。

### 2. 数据同步验证

- 在源端数据库插入测试数据。
- 观察目标端数据库，确认数据是否实时同步。KFS支持<strong>亚秒级同步</strong>，延迟应极低。
- 检查管控平台上的流转数据量统计，确认数据已正确传输。

### 3. 数据一致性校验

KFS提供多种校验模式，确保异构数据源间的数据一致性。

- <strong>精简模式校验</strong>：使用自动MD5校验，快速检查数据块的一致性。
- <strong>详细模式校验</strong>：包含自动修复差异数据功能。若发现不一致，可自动修复或生成修复脚本。
- <strong>基于SCN/快照比对</strong>：利用数据库快照或SCN进行比对，避免数据冲突。

> <strong>验证方法</strong>：执行校验任务后，查看校验报告。确认无差异或差异已自动修复。若存在差异，需分析原因（如DDL不同步、网络延迟等）。

## 常见问题

### Q：管控平台无法访问？
A：检查 `nodeId` 配置是否正确，防火墙是否开放了管控平台默认端口 <strong>8089</strong> 及相关服务端口。

### Q：同步任务启动失败？
A：检查源端归档日志/Binlog是否开启，同步用户权限是否足够（如Oracle的CDC权限，MySQL的REPLICATION权限）。查看 `fsrepsvc.log` 获取详细错误信息。

### Q：数据不一致如何处理？
A：执行<strong>详细模式校验</strong>，查看差异数据详情。若因DDL同步不同步导致，需手动同步DDL或重新配置DDL同步选项。若因网络延迟导致，可调整 `repl_auto_recovery_delay_interval`（默认<strong>60s</strong>）和 `repl_auto_recovery_reset_interval`（默认<strong>300s</strong>）等恢复参数。

### Q：HA切换失败？
A：检查 `nodeLists` 配置及网络延迟，确保心跳正常。确认集群中在线节点数是否达到半数以上。若未达半数，HA不会选主。

### Q：性能瓶颈如何排查？
A：检查源端数据库负载、网络带宽及KFS服务器资源占用。KFS支持高吞吐同步，若吞吐量不达标，可考虑增加KFS节点或优化源端数据库性能。具体性能指标需结合版本和硬件环境确认。

## 最佳实践

- <strong>高可用部署</strong>：生产环境务必配置HA集群，确保同步服务的高可用性。HA至少包含2台真实机器加1个虚拟节点。
- <strong>监控告警</strong>：启用同步延迟监控和数据量统计告警，确保流转数据量可统计、状态可监控。重点关注 `appliedLatency` 和 `state` 状态。
- <strong>定期校验</strong>：建议每周执行一次抽样校验或全量校验，确保异构数据长期一致性。对于关键业务，可使用<strong>详细模式校验</strong>并开启自动修复。
- <strong>版本匹配</strong>：严格遵循产品支持矩阵，确保KFS版本与源/目标数据库版本兼容。例如，Oracle源端支持10g-19c，目标端支持KES V7-V9等。
- <strong>资源预留</strong>：为目标端数据库预留足够的存储空间和连接资源，避免因资源不足导致同步中断。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
