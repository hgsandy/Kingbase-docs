# 金仓数据库生态｜Kingbase FlySync异构数据同步：部署配置与验证实操

本文档旨在为DBA和运维工程师提供<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的标准安装、配置及验证指南。KFS是一款基于物理日志解析技术的异构数据同步工具，支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的实时与增量数据同步。

**操作目标**：完成KFS服务端的基础安装，配置源端（Master）与目标端（Slave）的连接参数，并通过可视化管控平台验证同步链路的连通性与数据一致性。**适用环境**：适用于[同城/异地容灾](https://www.kingbase.com.cn/solution/details_556_751.html)、数据库平滑升级、数据共享分发等场景，需确保源端与目标端网络互通，且具备相应的数据库权限。

### 1. 环境准备与前置检查

在开始安装前，需确保运行环境满足基础要求。KFS作为独立运行的数据集成平台，不承载业务数据存储与查询，因此需预留足够的磁盘空间用于日志解析与中间文件存储。

**1.1 系统与依赖检查**
确认操作系统兼容性，并安装Java运行环境。KFS依赖Java运行，需确保版本符合安装包要求。

**1.2 资源预估**
KFS企业版支持多线程并行解析与入库，默认同步进程对源系统CPU占用率控制在5%以内。建议根据同步数据量调整线程数，避免影响源库业务性能。

**1.3 前置检查清单**
- **网络连通性**：确保KFS服务器与源/目标数据库服务器之间网络互通。
- **数据库权限**：源端需开启归档日志，并创建具备读取权限的同步用户；目标端需具备读写权限。
- **JDBC驱动**：准备源端和目标端数据库对应的JDBC驱动Jar包。

### 2. 安装部署实操

KFS采用命令行方式进行安装与服务管理，整个过程通过`fspm`工具链完成。

**2.1 解压与初始化**
将安装包解压至目标目录，并在安装用户`$HOME`下创建基础配置文件`flysync.ini`。

```bash
# 解压安装包
tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/

# 进入安装目录
cd /opt/kfs/install
```

**2.2 基础配置**
在`flysync.ini`中配置基础参数，包括安装目录、RMI端口及HA集群信息。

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
```

**2.3 验证与安装**
执行校验命令检查配置合法性，随后执行安装命令。

```bash
# 校验配置
fspm validate

# 执行安装
fspm install
```

**2.4 部署License**
将`license.dat`文件复制到安装目录。

```bash
cp license.dat /opt/kfs/install/
```

**2.5 启动服务**
启动同步服务并检查状态。

```bash
# 启动服务
replicator start

# 检查服务状态，预期看到 state: ONLINE
fsrepctl services
```

**预期结果**：`fsrepctl services`输出中，所有服务状态应为`state: ONLINE`。

### 3. 配置步骤详解

配置的核心在于定义源端（Master）与目标端（Slave）的角色及连接参数。

**3.1 源端配置 (Master)**
配置源端数据库连接信息，包括主机、端口、用户及JDBC驱动。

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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
```

**3.2 目标端配置 (Slave)**
配置目标端数据库连接信息。注意`master-kufl-port`需与源端`kufl-port`一致。

```ini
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

**3.3 同步任务配置**
通过`property`参数控制同步范围。例如，仅同步`flysync`模式下的表。

```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

**3.4 恢复参数配置**
配置断点续传的重试策略，确保故障后能自动恢复。

```ini
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

**预期结果**：配置保存后，再次执行`fspm validate`应无报错。

### 4. 验证测试与监控

部署完成后，需通过命令行和可视化平台验证同步链路。

**4.1 链路连通性验证**
使用`fsrepctl`命令等待服务进入ONLINE状态，确保链路打通。

```bash
# 等待服务上线，最长等待60秒
fsrepctl wait -state ONLINE -limit 60
```

**4.2 可视化监控验证**
登录KFS管控平台，查看同步拓扑图、实时速度及延迟。

- **关键指标**：
    - **同步延迟**：企业版支持最小50ms延迟。
    - **同步量**：查看今日/昨日同步数据量及日环比。
    - **成功率**：确认同步任务的成功率。

**4.3 容错能力验证**
模拟源库重启或网络中断，观察KFS是否支持断点续传。重启后，检查日志`fsrepsvc.log`，确认同步从断点处继续，而非重新开始。

### 5. 常见问题 (FAQ)

### Q：KFS安装时，默认的RMI端口和KUFL端口是多少？如果端口冲突如何处理？
A：默认RMI端口为11000，KUFL端口为3112。若冲突，需在`flysync.ini`中修改对应端口号，并确保防火墙放行新端口。

### Q：KFS支持哪些异构数据源？配置JDBC驱动时有哪些注意事项？
A：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。需确保JDBC驱动版本与数据库版本兼容，并在配置中正确指定驱动类路径。

### Q：如何验证KFS同步链路是否正常工作？延迟指标是多少？
A：通过可视化管控平台查看“实时速度”和“最大延迟”。企业版最小同步延迟可达50ms。若延迟过高，检查源库归档生成速度及网络状况。

### Q：部署在低配环境下，KFS的性能表现如何？
A：官方建议同步进程CPU占用率控制在5%以内。低配环境下建议限制同步线程数，避免影响源库业务。

### Q：同步过程中发生数据库重启或网络中断，数据会丢失吗？
A：不会。KFS支持断点续传功能，在数据库重启、主备切换或软件故障后，可从断点处继续同步，保证数据不丢失。

### 6. 最佳实践

**💡 建议**：在生产环境中，建议启用资源配额功能，限制同步进程对源系统资源的占用，确保业务稳定性。同时，合理配置数据转换过滤规则，如使用虚拟主键同步无主键表，或使用标记列处理UPDATE/DELETE操作，以减少目标端的数据冗余和冲突。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
