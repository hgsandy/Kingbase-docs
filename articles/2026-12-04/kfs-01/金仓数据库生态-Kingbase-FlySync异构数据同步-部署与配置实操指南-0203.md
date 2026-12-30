# 金仓数据库生态｜Kingbase FlySync异构数据同步：部署与配置实操指南

本文档旨在为运维工程师和DBA提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的实操部署指南。KFS是一款专注于异构数据源实时同步、增量同步及全量搬迁的数据集成平台。通过本文，您将掌握在Linux环境下完成KFS服务端安装、基础配置、链路验证及故障排查的标准流程。操作前请确保已采购KFS软件，并熟悉目标数据库的基本管理。

## 1. 操作目标与适用环境

### 1.1 适用场景
本指南适用于以下场景：
- <strong>异构数据实时同步</strong>：在KingbaseES、Oracle、MySQL、SQL Server等多种主流关系型数据库、开源数据库、云数据库及消息队列之间建立实时数据链路。
- <strong>数据初始搬迁与增量同步</strong>：支持从源数据库向金仓数据库/KingbaseES（KES）进行全量数据搬迁，并自动衔接增量CDC（Change Data Capture）同步。
- <strong>高可用与断点续传</strong>：在数据库主备切换、软件故障或重启后，KFS能自动从断点恢复同步，确保数据一致性。

### 1.2 预期成果
- 完成KFS服务端及管控平台的安装与启动。
- 成功注册源端与目标端数据源，并建立同步任务。
- 验证CDC链路连通性，确认数据能实时捕获并同步至目标端。

## 2. 环境准备

### 2.1 系统要求
- <strong>操作系统</strong>：支持CentOS 7+、Ubuntu 18.04+、麒麟V10等主流Linux发行版。
- <strong>硬件配置</strong>：建议根据数据量选择配置。对于高并发解析场景，企业版支持单数据源日增归档量≤5TB的处理能力，需确保服务器内存与CPU资源充足。
- <strong>网络要求</strong>：安装节点需与源数据库、目标数据库网络互通。

### 2.2 前置检查清单
- [ ] <strong>Java环境</strong>：确认系统已安装JDK 1.8或更高版本，并配置`JAVA_HOME`环境变量。
- [ ] <strong>数据库权限</strong>：
    - 源端：需具备读取Redo Log、Archive Log或CDC日志的权限。
    - 目标端：需具备DML（INSERT/UPDATE/DELETE）及DDL执行权限。
- [ ] <strong>端口白名单</strong>：确保防火墙开放以下关键端口，防止通信阻断：
    - <strong>RMI/JMX端口</strong>：默认 `11000`（KFS内部通信）
    - <strong>KUFL端口</strong>：默认 `3112`（日志解析通信）
    - <strong>管控平台端口</strong>：默认 `8089`（HTTP访问）
    - <strong>服务中心端口</strong>：默认 `8090`
    - <strong>比对服务端口</strong>：默认 `8091`
    - ⚠️ <strong>注意</strong>：请勿将 `8088` 误认为默认端口，官方未将其定义为默认值。若使用自定义端口，请确保在配置文件中同步更新。

## 3. 安装部署

### 3.1 解压与初始化
将KFS安装包上传至服务器指定目录（如 `/opt/kfs`），并执行解压。

```bash
# 创建安装目录
mkdir -p /opt/kfs/install
cd /opt/kfs/install

# 解压安装包（假设文件名为 flysync-install.tar.gz）
tar -zxvf /path/to/flysync-install.tar.gz -C /opt/kfs/install
```

<strong>预期结果</strong>：目录下生成 `bin`、`conf`、`lib` 等标准目录结构。
<strong>验证方法</strong>：执行 `ls -l /opt/kfs/install/bin`，确认存在 `fspm` 可执行文件。

### 3.2 配置 flysync.ini
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件定义了服务角色、数据源连接及HA集群信息。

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

<strong>关键配置说明</strong>：
- `repl_auto_recovery_*`：恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册中的其他数值仅为示例，请按实际环境调整。
- `property=replicator.filter.replicate.do`：控制同步范围，例如 `flysync.*` 表示同步指定库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- ⚠️ <strong>警告</strong>：HA集群配置中，`repl_ha_local_cluster_server_lists`（目标端）与 `repl_ha_master_cluster_server_lists`（源端）必须严格区分，不得混列。虚拟节点端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。

### 3.3 安装与启动
使用 `fspm` 工具进行校验、安装及启动。

```bash
# 1. 校验配置文件
cd /opt/kfs/install/bin
./fspm validate

# 2. 执行安装（生成profile脚本等）
./fspm install

# 3. 复制License文件
cp /path/to/license.dat /opt/kfs/install/

# 4. 启动Replicator服务
./replicator start

# 5. 验证服务状态
./fsrepctl services
# 或
./fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：`fsrepctl` 命令输出中显示 `state: ONLINE`。
<strong>验证方法</strong>：检查日志文件 `fsrepsvc.log` 或 `replicator-user.log`，确认无报错且状态为 `ONLINE`。若看到 `state: OFFLINE` 或 `ERROR`，请检查 `failure_record_file.log` 排查原因。

## 4. 配置与验证

### 4.1 管控平台配置
启动管控平台服务后，访问 `http://<IP>:8089` 登录。在“数据源管理”中注册源端（如SQL Server、MySQL等）和目标端（KES）。
- <strong>SQL Server源端</strong>：需特别配置CDC及文件组（Filegroup）参数，确保能正确解析变更数据。
- <strong>KingbaseES源端</strong>：配置基于xlogical日志的解析参数。

### 4.2 同步任务创建
在“同步管理”中创建任务，选择拓扑结构（如点对点）。
- <strong>同步模式</strong>：选择“实时同步”或“全量+增量”。
- <strong>过滤规则</strong>：在任务配置中应用 `flysync.*` 等过滤条件，精确控制同步对象。

### 4.3 链路验证
1. <strong>连通性测试</strong>：在管控平台点击“测试连接”，确认状态为“成功”。
2. <strong>CDC功能验证</strong>：
   - 在源端插入一条测试数据。
   - 观察管控平台“同步延迟”指标，企业版应能实现最小 <strong>50ms</strong> 的延迟。
   - 在目标端查询该数据，确认数据一致。
3. <strong>断点续传验证</strong>：
   - 模拟源数据库重启或KFS服务故障。
   - 恢复后，检查同步位点。KFS应自动从断点处继续同步，无需重新全量搬迁。

## 5. 常见问题 (FAQ)

### Q：管控平台无法访问，端口被占用怎么办？
A：首先检查防火墙策略，确认 `8089`（管控）、`8090`（服务）、`8091`（比对）及 `11000`（RMI）端口已开放。使用 `netstat -tlnp | grep <端口>` 确认端口未被其他进程占用。若被占用，修改 `conf/server.xml` 或 `flysync.ini` 中的端口配置并重启服务。

### Q：源端为SQL Server时，CDC同步失败？
A：请检查SQL Server是否已启用CDC功能，并确认KFS配置中文件组（Filegroup）参数与数据库实际配置一致。参考产品手册中关于SQL Server注册CDC的配置说明进行核对。

### Q：同步延迟过高，如何优化？
A：1. 检查网络带宽，确保数据传输压缩已开启。2. 调整多线程并行解析数量，避免单线程瓶颈。3. 确认是否为企业版，企业版支持最小延迟模式。4. 检查源端数据库IO性能，避免日志读取成为瓶颈。

### Q：数据库重启后，同步任务未自动恢复？
A：1. 确认KFS服务已设置为开机自启。2. 检查 `repl_auto_recovery_max_attempts` 等恢复参数配置是否正确。3. 确认源端归档日志保留策略，确保KFS消费位点之前的日志未被删除，否则会导致同步中断。

### Q：如何配置只同步特定表？
A：在同步任务的过滤规则中，使用 `property=replicator.filter.replicate.do` 参数。例如，设置为 `flysync.table_a` 仅同步该表，或排除不需要的表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 6. 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议将KFS部署在与数据库服务器分离的独立节点上，以减少对业务数据库CPU和IO资源的竞争，确保同步过程的稳定性。

💡 <strong>建议</strong>：定期监控管控平台的同步延迟和吞吐量指标。对于大表同步，建议利用KFS支持的多线程并行解析和小事务合并入库特性，并在配置中合理设置 `repl_auto_recovery` 参数，以平衡恢复速度与资源消耗。

💡 <strong>建议</strong>：建立完善的日志管理机制。定期清理KFS自身的 `fsrepsvc.log` 等日志文件，防止磁盘写满。同时，务必确保源端数据库的归档日志保留策略与KFS的消费位点相匹配，避免因日志过早清理导致同步中断。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
