# 金仓数据库生态｜Kingbase FlySync异构增量数据同步部署实操指南：操作目标

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/91b8f41e-5dcf-4ac2-b5a4-fa9b806c19f4.webp)

电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）是一款独立于数据库运行[的数据同步](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)软件，不承载业务数据存储与查询。本指南面向已采购KFS的DBA和运维工程师，提供从安装到异构增量同步验证的标准操作流程。KFS通过解析源端物理日志识别增量变化，利用内部统一格式的加密跟踪文件（KUFL）进行端到端传输，支持断点续传、数据校验及可视化监控，适用于同城/异地容灾、数据集中共享与分发及云迁移等场景。

## 1. 操作目标

### 1.1 适用场景
本实操指南适用于需要将异构数据源（如多种主流关系型数据库、开源数据库、云数据库等）的增量数据实时同步至目标库的场景。KFS以事务为单位保证交易完整性和一致性，确保在数据迁移或容灾过程中数据的强一致性。

### 1.2 预期成果
完成KFS基础组件安装，配置源端捕获进程（CDC）与目标端同步链路，实现基于物理日志解析的增量数据同步。部署完成后，应能通过监控看板查看同步拓扑、状态及速率，并验证断点续传与自动恢复能力。

## 2. 环境准备

### 2.1 系统与环境要求
KFS运行环境需确保网络互通，源端与目标端数据库服务正常。建议在生产环境部署前进行充分的兼容性测试。KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为异构数据源，具体兼容性建议联系厂商确认。

### 2.2 前置检查清单
在开始部署前，请确认以下事项：
- 确认源端数据库已开启必要的日志记录功能（如归档日志），以支持物理日志解析。
- 确认源端与目标端之间的网络端口（如KUFL端口、RMI端口、数据库服务端口）已放行。
- 确认安装用户具有足够的权限执行解压、安装及服务启动操作。

## 3. 安装部署

### 3.1 基础组件安装
请按照以下步骤完成KFS基础组件的安装与初始化配置。

1. <strong>解压安装包</strong>
   将安装包解压至指定目录。
   ```bash
   tar -zxvf kfs-install-package.tar.gz
   ```

2. <strong>编写配置文件</strong>
   在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。此文件是KFS的核心配置，包含默认参数及各服务段的详细设置。

   ⚠️ <strong>警告</strong>：配置文件中的路径、端口及IP地址需根据实际环境修改，严禁直接复制示例配置而不做调整。

   示例 `flysync.ini` 模板如下：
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

3. <strong>校验配置</strong>
   执行 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：命令执行成功，无报错信息。

4. <strong>安装服务</strong>
   执行安装命令，将配置写入系统环境。
   ```bash
   fspm install
   ```

5. <strong>部署License</strong>
   将 `license.dat` 文件复制到 `install-directory` 目录下。

6. <strong>启动服务</strong>
   启动KFS复制服务。
   ```bash
   replicator start
   ```

### 3.2 服务启动验证
启动后，需验证服务状态是否为在线。

<strong>验证方法</strong>：
执行以下命令查看服务状态：
```bash
fsrepctl services
# 或针对特定服务
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log` 排查原因。

## 4. 配置步骤

### 4.1 源端捕获配置（CDC）
KFS通过解析源端物理日志实现CDC（Change Data Capture）。在 `flysync.ini` 的 `[mysql_master]`（或对应源端服务段）中，关键配置如下：

- <strong>`datasource-type`</strong>：指定源端数据库类型。
- <strong>`replication-host/port/user/password`</strong>：配置源端数据库连接信息。
- <strong>`enable-heterogeneous-master=true`</strong>：启用异构源端支持。
- <strong>`property=replicator.filter.replicate.do`</strong>：定义同步范围。例如 `flysync.*` 表示同步 `flysync` 用户下的所有对象。

<strong>预期结果</strong>：KFS能够成功连接源端数据库，并开始解析物理日志，生成KUFL文件。

### 4.2 同步链路配置
目标端配置需指向源端IP及KUFL端口。在 `[kes_slave]` 段中：

- <strong>`master`</strong>：源端KFS服务IP。
- <strong>`master-kufl-port`</strong>：源端KUFL端口，默认值为 <strong>3112</strong>。
- <strong>`kufl-port`</strong>：目标端KUFL端口，默认值为 <strong>3113</strong>（示例值，可按需调整）。
- <strong>`replication-host/port/user/password`</strong>：配置目标端数据库连接信息。

<strong>预期结果</strong>：目标端能够建立与源端的KUFL连接，接收增量数据文件。

### 4.3 关键参数与端口说明
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>。用于源端与目标端之间传输加密跟踪文件。
- <strong>RMI端口</strong>：默认 <strong>11000</strong>。用于KFS内部组件间的通信。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

⚠️ <strong>警告</strong>：8088 端口无官方默认依据，请勿将其配置为默认端口。若需自定义端口，请确保防火墙规则已更新。

## 5. 验证测试

### 5.1 服务状态检查
确保所有节点状态正常。

<strong>验证方法</strong>：
```bash
fsrepctl services
```
<strong>预期结果</strong>：所有相关服务状态均为 `state: ONLINE`。

### 5.2 增量同步链路验证
在源端插入测试数据，观察目标端是否实时同步。

<strong>验证方法</strong>：
1. 在源端数据库执行插入操作。
2. 在目标端查询对应数据。
3. 使用 `fsrepctl wait` 命令等待同步完成。
   ```bash
   fsrepctl wait -state ONLINE -limit 60
   ```
<strong>预期结果</strong>：目标端应能查询到源端插入的数据。同步状态监控中应显示 `appliedLastSeqno` 增长，`appliedLatency` 保持在较低水平（企业版最小延迟可达50ms）。

## 6. 常见问题

### Q：KFS默认的KUFL传输端口和RMI端口分别是多少？
A：KUFL传输端口默认为 <strong>3112</strong>，RMI端口默认为 <strong>11000</strong>。

### Q：如何配置KFS仅同步特定用户下的特定表？
A：通过修改 `flysync.ini` 中的 `property=replicator.filter.replicate.do` 参数实现。例如，设置为 `property=replicator.filter.replicate.do=schema_name.table_name` 可精确控制同步对象。

### Q：源端数据库必须开启什么日志模式才能进行增量捕获？
A：源端数据库需开启物理日志归档模式（如Oracle的Archive Log，MySQL的Binlog），以便KFS解析增量变化。具体配置需参考对应数据库的官方文档。

### Q：同步过程中出现网络中断，KFS支持断点续传吗？
A：支持。KFS支持断点续传和节点故障自动恢复。默认恢复参数为：最大尝试次数 `repl_auto_recovery_max_attempts=30`，重试间隔 `repl_auto_recovery_delay_interval=60s`，重置间隔 `repl_auto_recovery_reset_interval=300s`。这些参数可在 `flysync.ini` 中调整。

### Q：如何查看实时的同步延迟和吞吐量监控？
A：通过KFS提供的可视化监控看板查看。看板提供拓扑结构、同步状态、速率等实时数据，帮助运维人员快速定位问题。

## 7. 最佳实践

### 7.1 性能调优建议
- <strong>同步范围控制</strong>：通过 `replicator.filter.replicate.do` 精确指定同步对象，避免同步无关数据，减少网络与存储开销。
- <strong>端口规划</strong>：合理规划KUFL、RMI及管控平台端口，避免与其他服务冲突。
- <strong>恢复参数调优</strong>：根据网络稳定性调整 `repl_auto_recovery_delay_interval`，在网络波动较大时可适当增加重试间隔。

### 7.2 监控与运维
- <strong>日志监控</strong>：定期检查 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，及时发现异常。
- <strong>状态巡检</strong>：利用 `fsrepctl services` 命令定期巡检服务状态，确保 `state: ONLINE`。
- <strong>数据校验</strong>：利用KFS的数据校验功能，定期比对源端与目标端数据一致性，确保同步准确性。

💡 <strong>建议</strong>：在生产环境部署HA（高可用）集群时，务必遵循HA拓扑硬约束，确保至少2台机器加1个虚拟节点，且源端与目标端集群成员列表在配置中保持一致，以避免脑裂或同步中断。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
