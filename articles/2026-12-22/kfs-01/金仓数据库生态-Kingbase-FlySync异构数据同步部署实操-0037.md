# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操

本文档旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师提供标准化的部署与验证指南。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过基于物理日志解析技术（CDC）实现异构数据源间的实时、增量数据同步。

<strong>适用环境</strong>：
- 操作系统：主流Linux发行版（如CentOS、Ubuntu等，需满足Java运行环境要求）。
- 网络环境：源端数据库与目标端数据库之间网络互通，KFS部署节点需能访问源端及目标端的数据库端口。
- 权限要求：安装用户需具备sudo权限或root权限，以便修改系统配置及监听端口。

<strong>核心目标</strong>：
完成KFS组件的安装、基础配置、服务启动及同步链路验证，确保数据在多种主流数据库及数据源间稳定流转。

## 1. 环境准备

### 1.1 系统要求与依赖
在开始部署前，请确保目标服务器满足以下基础条件：
- <strong>Java环境</strong>：KFS基于Java开发，需安装JDK 8或更高版本，并配置好 `JAVA_HOME` 环境变量。
- <strong>磁盘空间</strong>：建议预留至少 <strong>10GB</strong> 可用空间用于安装程序、日志文件及临时数据缓冲。
- <strong>内存要求</strong>：基础部署建议内存不低于 <strong>4GB</strong>，若涉及高并发同步或大规模数据比对，建议根据数据量级适当扩容。

### 1.2 前置检查清单
- [ ] 确认源端数据库已开启归档日志（Archive Log）或相应日志模式，确保CDC能捕获变更。
- [ ] 确认目标端数据库已创建对应的Schema或表空间。
- [ ] 检查防火墙策略，放行KFS所需端口（详见第4节）。
- [ ] 准备KFS安装包及License文件（license.dat）。

## 2. 安装部署

### 2.1 图形化安装流程
KFS提供图形化安装程序，简化了组件部署过程。请按照以下步骤操作：

1. <strong>解压安装包</strong>：
   将KFS安装包上传至服务器，并解压至指定目录。
   ```bash
   tar -zxvf kingbase_flysync_install.tar.gz -C /opt/
   ```

2. <strong>执行安装程序</strong>：
   进入解压后的目录，运行安装脚本。
   ```bash
   cd /opt/kingbase_flysync
   ./install.sh
   ```
   按照界面提示选择安装路径（默认 `/opt/kfs/install`）及组件选择（通常包含管控平台Console、服务中心Manager、同步程序Replicator等）。

3. <strong>安装后目录结构确认</strong>：
   安装完成后，关键目录如下：
   - `bin/`：包含启动脚本及命令行工具。
   - `conf/`：包含配置文件，如 `flysync.ini`。
   - `logs/`：存放运行日志。

### 2.2 服务组件验证
安装完成后，需确认各组件是否已正确注册。执行以下命令检查服务列表：
```bash
/opt/kfs/install/bin/fsrepctl services
```
<strong>预期结果</strong>：
应看到 `manager`、`console`、`replicator` 等服务已注册，且初始状态可能为 `OFFLINE` 或 `INIT`，此时尚未启动。

⚠️ <strong>警告</strong>：
请勿直接修改安装目录下的二进制文件，所有配置应通过 `flysync.ini` 及 `config.properties` 进行。

## 3. 配置步骤

KFS的配置核心在于 `flysync.ini`，它定义了实例参数、源端/目标端连接信息及同步规则。

### 3.1 关键参数配置
在安装用户 `$HOME` 目录下创建或编辑 `flysync.ini` 文件。以下是标准配置模板，请根据实际网络环境修改IP和端口。

```ini
[defaults]
# 安装目录
install-directory=/opt/kfs/install
# RMI端口，默认11000
rmi-port=11000
# 启用HA集群模式（如需高可用）
repl_ha_cluster_mode=true

[mysql_master]
# 源端配置：MySQL
role=master
master=DB_HOST
members=DB_HOST
# KUFL端口，默认3112
kufl-port=3112
# 数据库连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<your_password>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 同步范围控制：同步flysync库下的所有表DML
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 事务ID
property=replicator.extractor.dbms.serverId=1001

[kes_slave]
# 目标端配置：KingbaseES
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
# 目标库连接信息
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<your_password>
datasource-type=kingbase
```

<strong>关键配置说明</strong>：
- <strong>端口配置</strong>：`rmi-port` 默认为 <strong>11000</strong>，`kufl-port` 默认为 <strong>3112</strong>。请确保这些端口未被占用。
- <strong>同步范围</strong>：`property=replicator.filter.replicate.do` 用于控制同步对象。例如 `flysync.*` 表示同步该库下所有表。若需同步特定表，可指定具体表名。
- <strong>数据库类型</strong>：`datasource-type` 需与实际源/目标库类型一致（如 `mysql`, `kingbase`, `oracle` 等）。

### 3.2 版本适配性说明
KFS支持多种主流关系型数据库及开源数据库。配置时，请确保 `datasource-type` 与源/目标库版本兼容。具体兼容性列表建议参考官方最新文档或联系厂商确认。

## 4. 验证测试

### 4.1 服务状态确认
配置完成后，需启动服务并验证其状态。

1. <strong>启动Replicator服务</strong>：
   ```bash
   /opt/kfs/install/bin/replicator start
   ```

2. <strong>检查服务状态</strong>：
   执行以下命令查看同步服务状态：
   ```bash
   /opt/kfs/install/bin/fsrepctl -service replicator status
   ```
   <strong>预期结果</strong>：
   输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志。

### 4.2 同步链路连通性测试
1. <strong>创建测试表</strong>：
   在源端数据库创建测试表并插入数据。
   ```sql
   CREATE TABLE test_sync (id INT, name VARCHAR(50));
   INSERT INTO test_sync VALUES (1, 'hello');
   ```

2. <strong>观察目标端</strong>：
   等待几秒后，在目标端数据库查询该表。
   ```sql
   SELECT * FROM test_sync;
   ```
   <strong>预期结果</strong>：
   目标端应能查询到源端插入的数据，且数据内容一致。

3. <strong>监控看板验证</strong>：
   登录KFS管控平台（默认端口 <strong>8089</strong>），查看拓扑图及同步速率。
   - 确认链路状态为绿色/正常。
   - 观察 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围（亚秒级）。

## 5. 常见问题

### Q: KFS安装后默认的管理端口和同步端口是多少？
A:
- <strong>管控平台（Console）</strong>：默认端口 <strong>8089</strong>。
- <strong>服务中心（Manager）</strong>：默认端口 <strong>8090</strong>。
- <strong>比对服务（Compare）</strong>：默认端口 <strong>8091</strong>。
- <strong>RMI端口</strong>：默认 <strong>11000</strong>。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>。
请注意，8088端口无官方默认依据。

### Q: 如何配置KFS以同步特定数据库下的所有表？
A: 在 `flysync.ini` 的 `[source_section]` 中，设置 `property=replicator.filter.replicate.do=database_name.*`。例如同步 `mydb` 库下所有表，配置为 `mydb.*`。

### Q: 部署完成后，如何确认KFS的服务组件均已正常启动？
A: 执行 `fsrepctl services` 查看所有已注册服务。针对关键服务如 `replicator`，执行 `fsrepctl -service replicator status`，确认输出中包含 `state: ONLINE`。

### Q: 如果同步过程中出现网络中断，KFS是否支持自动恢复？
A: 是的。KFS支持断点续传和自动恢复。默认配置下，`repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`。当网络恢复后，同步任务会自动从断点继续，无需人工干预。

### Q: KFS是否支持Oracle到MySQL的异构同步？
A: 支持。KFS基于物理日志解析技术，支持异构数据源间的实时、增量数据同步。配置时只需在 `flysync.ini` 中分别指定源端 `datasource-type=oracle` 和目标端 `datasource-type=mysql` 即可。
datasource-mysql-conf=<my.cnf 路径>

## 6. 最佳实践

### 6.1 监控与运维建议
- <strong>日志监控</strong>：定期检查 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，及时发现异常。
- <strong>性能监控</strong>：利用管控平台监控同步速率和延迟。若发现延迟持续升高，需检查源端数据库负载及网络带宽。
- <strong>资源隔离</strong>：建议将KFS部署在与源/目标库独立的服务器上，避免同步任务占用数据库服务器资源，影响业务性能。

### 6.2 性能优化提示
- <strong>批量提交</strong>：在源端应用层适当增加事务提交频率，可减少KFS单次处理的数据量，降低延迟。
- <strong>网络优化</strong>：确保源端、目标端与KFS服务器之间的网络延迟低、带宽充足。对于跨地域同步，建议使用专线或VPN。
- <strong>索引维护</strong>：目标端数据库应确保目标表有合适的索引，以加速写入和查询操作。

💡 <strong>建议</strong>：
在生产环境中，建议先在小规模数据上进行全链路测试，验证同步一致性和性能指标，再逐步扩大同步范围。对于关键业务，建议启用HA集群模式，确保高可用性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
