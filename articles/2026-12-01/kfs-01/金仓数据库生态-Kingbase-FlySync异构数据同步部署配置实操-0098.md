# 金仓数据库生态｜Kingbase FlySync异构数据同步部署配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在为已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师提供一份从0到1的部署与配置实操指南。KFS是一款面向异构数据平台间实现实时、增量数据同步的产品，支持多种同步拓扑结构、数据一致性校验与修复，并提供可视化管控平台。通过本文，读者将掌握KFS各组件的安装链路、核心参数配置、服务启动验证及常见故障排查方法，确保异构数据源（如Oracle、MySQL、SQL Server等）到目标库的稳定同步。

## 1. 操作目标与适用环境

### 1.1 本文目标
本文档的核心目标是帮助运维人员快速完成KFS环境的搭建与链路打通。重点解决以下决策问题：
- **部署可行性**：确认当前服务器环境（OS、JDK、数据库版本）是否满足KFS运行要求。
- **配置准确性**：确保配置文件中的关键参数（如端口、同步范围）填写正确，避免因配置错误导致同步失败。
- **验证有效性**：通过日志监控和比对服务，确认同步链路已打通且数据正在流转。
- **故障排查效率**：掌握遇到端口冲突、驱动缺失或同步中断时的快速定位手段。

### 1.2 适用版本与环境要求
KFS版本序列与数据库产品相互独立，具体版本兼容性建议向厂商确认。环境准备需满足以下基础要求：
- **操作系统**：主流Linux发行版（如CentOS、Ubuntu、RedHat等）。
- **JDK环境**：需安装符合KFS要求的JDK版本（具体版本需参考对应版本说明书）。
- **数据库权限**：源端和目标端数据库需具备读取日志（CDC）及写入数据的权限，建议创建专用的同步用户（如 `sync_user`）。

## 2. 环境准备与前置检查

### 2.1 系统依赖检查
在安装KFS前，请确保服务器已安装必要的系统依赖包。KFS组件依赖Java运行时环境，需执行以下命令检查JDK版本：
```bash
java -version
```
预期结果：输出Java版本信息，确保版本符合KFS要求。

### 2.2 数据库前置条件
源端和目标端数据库需满足特定条件以支持实时同步：
- **源端**：需开启归档日志或Binlog/WAL日志，确保KFS能捕获变更数据。
- **目标端**：需确保表结构存在，或配置KFS自动建表功能（若支持）。
- **网络连通性**：KFS各组件之间、KFS与数据库之间需网络互通。

### 2.3 网络与端口规划
KFS内部通信依赖特定端口，需确保防火墙开放。关键端口如下：
- **RMI端口**：默认11000，用于组件间远程调用。
- **KUFL端口**：默认3112，用于捕获日志流。
- **管控平台端口**：默认8089（HTTP）。
- **服务中心端口**：默认8090。
- **比对服务端口**：默认8091。

⚠️ **警告**：请确保上述端口未被其他服务占用，并在操作系统防火墙中放行相应端口。

## 3. KFS 组件安装部署

KFS由管控平台（Console）、服务中心（Manager）、比对服务（Compare）和同步程序（Replicator）组成，需分别部署。

### 3.1 管控平台（Console）安装
1. 解压安装包至目标目录。
2. 进入安装目录，执行初始化脚本（如有）。
3. 启动管控平台服务。

预期结果：管控平台服务启动成功，可通过浏览器访问默认端口。

### 3.2 服务中心（Manager）安装
1. 解压安装包至目标目录。
2. 配置服务中心参数，确保与管控平台通信正常。
3. 启动服务中心。

预期结果：服务中心启动成功，状态显示为在线。

### 3.3 比对服务（Compare）安装
1. 解压安装包至目标目录。
2. 配置比对服务参数。
3. 启动比对服务。

预期结果：比对服务启动成功，可用于后续数据一致性校验。

### 3.4 同步程序（Replicator）安装
同步程序是核心组件，负责实际的数据抽取和加载。
1. 解压安装包至目标目录。
2. 创建配置文件 `flysync.ini`（详见第4节）。
3. 使用 `fspm` 工具进行安装和验证。

预期结果：同步程序安装完成，配置文件校验通过。

## 4. 核心配置与同步链路搭建

### 4.1 基础连接配置（JDBC/驱动）
在 `flysync.ini` 中配置源端和目标端的连接信息。以下是一个典型的配置模板，适配多种主流数据库及数据源：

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

**关键配置说明**：
- `replication-host/port/user/password`：指定源端数据库的连接信息。
- `datasource-type`：指定数据源类型（如 `mysql`, `kingbase` 等）。
- `repl_auto_recovery_*`：设置自动恢复参数，默认最大尝试次数30，延迟间隔60秒，重置间隔300秒（示例值，可根据实际调整）。

### 4.2 同步任务配置（源端/目标端映射）
在配置文件中，通过 `role` 区分源端（master）和目标端（slave）。确保 `members` 列表中包含当前节点IP，`master` 指向源端节点。

### 4.3 同步范围过滤配置
为避免全量同步带来的性能损耗，需通过 `property=replicator.filter.replicate.do` 参数指定同步范围。
- **示例**：`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围由上述 `filter` 参数控制。

## 5. 启动服务与验证测试

### 5.1 服务启动顺序
建议按以下顺序启动服务，确保依赖关系正常：
1. 启动管控平台（Console）。
2. 启动服务中心（Manager）。
3. 启动比对服务（Compare）。
4. 启动同步程序（Replicator）。

启动Replicator命令：
```bash
replicator start
```

### 5.2 同步链路验证方法
启动后，需验证服务状态及同步链路。
1. **检查服务状态**：
   ```bash
   fsrepctl services
   ```
   预期结果：看到各服务状态为 `state: ONLINE`。

2. **等待同步就绪**：
   ```bash
   fsrepctl wait -state ONLINE -limit 60
   ```
   预期结果：命令在60秒内返回成功，表示Replicator已上线。

3. **检查日志**：
   查看 `fsrepsvc.log` 和 `replicator-user.log`，寻找 `Checkpoint` 或 `Applied` 记录，确认数据正在流转。

### 5.3 数据一致性校验
使用比对服务验证源端和目标端数据一致性。
1. 登录管控平台，进入比对服务模块。
2. 配置比对任务，选择源端和目标端表。
3. 执行比对，查看差异报告。

**关键信息**：KFS支持数据一致性比对和修复，同步结果自动进行校验，可查看具体数据差异，并提供修复手段。

## 6. 常见问题排查（FAQ）

### Q：KFS安装过程中，RMI端口11000或KUFL端口3112被占用怎么办？
A：修改对应组件的配置文件中的端口参数，并确保操作系统防火墙允许新端口通信。

### Q：如何指定只同步特定的表，而不是全库同步？
A：在Replicator配置中使用 `property=replicator.filter.replicate.do` 参数，例如配置 `flysync.*` 或指定具体表名。

### Q：同步程序（Replicator）启动后日志无报错，但目标端没有数据，如何排查？
A：检查源端数据库是否开启CDC日志捕获；检查网络连通性；查看Replicator日志是否有“Checkpoint”或“Applied”记录；使用比对服务确认源端是否有变化数据。

### Q：支持哪些数据库版本？Oracle RAC是否支持？
A：支持多种主流数据库及数据源，包括Oracle 10g-19c（含RAC、DataGuard等）、MySQL 5.5.48-8.0、KingbaseES V7-V9R1等。具体版本需参考最新支持矩阵。

### Q：安装KFS需要特定的操作系统版本吗？
A：通常支持主流Linux发行版（如CentOS, Ubuntu, RedHat等），需确保JDK版本符合KFS要求（证据中未明确具体JDK版本，建议查阅对应版本说明书）。

## 7. 最佳实践建议

### 7.1 高可用架构建议
KFS支持高可用部署，建议采用以下拓扑：
- **HA集群**：至少2台机器加1个虚拟节点。虚拟节点 `nodeId` 的端口写 `-1`（形如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
- **节点配置**：`repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 必须列出同一集群的全部节点，成员集合完全一致。
- **切换条件**：未达到半数节点在线时HA不会选主，请确保节点数量与在线状态符合预期。

### 7.2 性能调优小贴士
- **同步拓扑选择**：根据业务需求选择1对1、1对N、N对1、双向或级联拓扑。KFS支持拓扑任意组合，无限拓展。
- **事务级一致性**：KFS支持基于事务的同步，确保端到端的事务级完整性和一致性保护。
- **日志监控**：定期监控 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，及时发现同步异常。

💡 **建议**：在生产环境中，务必启用数据校验与修复功能，定期运行比对任务，确保源端和目标端数据的一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
