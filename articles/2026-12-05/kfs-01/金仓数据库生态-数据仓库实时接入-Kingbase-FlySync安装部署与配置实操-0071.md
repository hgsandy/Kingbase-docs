# 金仓数据库生态｜数据仓库实时接入：Kingbase FlySync安装部署与配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2aa9467f-99ab-44b6-be02-4f5efed4636e.webp)

本文旨在为DBA和运维工程师提供一份可落地的操作指南，指导用户完成电科[金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的安装、配置与验证。KFS是一款面向异构数据平台间实现实时、增量数据同步的产品，具备亚秒级同步延迟能力，支持多种同步拓扑、断点续传及数据校验，主要面向异地容灾、数据集中共享、云迁移等场景。通过本文的实操步骤，您将掌握从环境准备到链路跑通的完整流程，确保[数据仓库实时接入](https://www.kingbase.com.cn/news/details_584_22155.html)任务顺利实施。

## 1. 操作目标

### 1.1 适用场景
KFS 旨在解决异构数据源之间的数据实时同步难题。其核心应用场景包括：
*   <strong>数据仓库实时接入</strong>：将业务数据库的实时变更数据同步至数据仓库，支持实时报表与分析。
*   <strong>异地容灾</strong>：在主备数据中心之间建立实时数据复制链路，确保业务连续性。
*   <strong>云迁移与数据集中</strong>：支持将本地数据中心数据同步至云端或从多个分散站点集中数据。

### 1.2 预期成果
完成本指南操作后，您将实现：
*   <strong>KFS服务正常运行</strong>：管控平台、服务中心及同步服务均处于 `ONLINE` 状态。
*   <strong>实时同步链路建立</strong>：源端数据变更能在 <strong>最小50ms</strong> 的延迟内同步至目标端。
*   <strong>断点续传能力验证</strong>：模拟服务重启或网络中断后，同步链路能自动恢复，不丢失数据。

## 2. 环境准备

### 2.1 系统与环境要求
KFS 运行于标准 Linux 环境，建议操作系统为 CentOS 7.9 或 Ubuntu 20.04 及以上版本。确保安装主机具备足够的磁盘空间用于日志存储及临时数据缓冲。

<strong>前置检查清单：</strong>
1.  <strong>JDK 环境</strong>：确保系统已安装 JDK 1.8 或更高版本，并配置 `JAVA_HOME` 环境变量。
2.  <strong>网络连通性</strong>：源端数据库、目标端数据库及 KFS 部署节点之间需保持低延迟、高带宽的网络连通。
3.  <strong>数据库账号权限</strong>：
    *   <strong>源端</strong>：需具备读取归档日志或事务日志的权限，以及用于同步的账号权限。
    *   <strong>目标端</strong>：需具备 DML（INSERT/UPDATE/DELETE）执行权限，以及创建临时表的权限（如需）。

### 2.2 端口规划
在部署前，需确认以下端口未被占用。注意，以下端口为示例配置，实际部署需根据环境调整：
*   <strong>管控平台</strong>：默认端口 <strong>8089</strong>
*   <strong>服务中心</strong>：默认端口 <strong>8090</strong>
*   <strong>比对服务</strong>：默认端口 <strong>8091</strong>
*   <strong>RMI 端口</strong>：默认端口 <strong>11000</strong>（用于组件间通信）
*   <strong>KUFL 端口</strong>：默认端口 <strong>3112</strong>（用于日志解析）

⚠️ <strong>警告</strong>：请确保防火墙已开放上述端口，避免服务启动失败或节点间通信中断。

## 3. 安装部署

### 3.1 软件包解压与目录规划
以 root 用户或具有 sudo 权限的用户登录服务器，执行以下命令解压安装包。建议将 KFS 安装在 `/opt/kfs` 目录下，便于统一管理。

```bash
# 创建安装目录
mkdir -p /opt/kfs

# 解压安装包（假设安装包名为 kfs-install.tar.gz）
tar -zxvf kfs-install.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：`/opt/kfs` 目录下生成 `install`、`bin`、`conf` 等子目录。

### 3.2 基础服务初始化
进入安装目录，执行初始化脚本。此步骤将创建必要的系统用户及基础配置文件。

```bash
cd /opt/kfs/install
# 执行初始化脚本
./init.sh
```

<strong>预期结果</strong>：脚本执行无报错，系统提示初始化成功，并生成默认的基础配置文件。

## 4. 配置步骤

### 4.1 核心配置文件说明
KFS 的核心配置位于 `flysync.ini` 文件中。该文件定义了服务角色、源端/目标端连接信息及同步过滤规则。

<strong>关键配置项说明：</strong>
*   `install-directory`：KFS 的安装路径。
*   `role`：服务角色，`master` 为源端，`slave` 为目标端。
*   `replication-host/port/user/password`：目标端数据库连接信息。
*   `datasource-type`：数据源类型，如 `mysql`、`kingbase`、`oracle` 等。

### 4.2 同步链路参数配置
以下为一个典型的 MySQL 源端至 KingbaseES 目标端的配置示例。请根据实际环境修改 IP、端口及账号密码。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 启用HA集群模式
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
# 同步范围过滤：仅同步 flysync 库下的所有表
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

<strong>配置要点：</strong>
1.  <strong>同步范围控制</strong>：通过 `property=replicator.filter.replicate.do` 指定同步对象。例如 `flysync.*` 表示同步 `flysync` 库下的所有表。如需同步特定表，可写为 `flysync.table1, flysync.table2`。
2.  <strong>HA 集群配置</strong>：`repl_ha_local_cluster_*` 配置目标端集群信息，`repl_ha_master_cluster_*` 配置源端集群信息。<strong>注意</strong>：源端和目标的集群节点列表不得混列，需分别对应各自的集群成员。
3.  <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts` 默认值为 30，`repl_auto_recovery_delay_interval` 默认值为 60s。这些参数控制同步失败后的自动重试行为。

⚠️ <strong>警告</strong>：配置文件中的密码字段建议使用占位符或外部密钥管理，避免明文存储敏感信息。

### 4.3 版本适配性注意事项
KFS 支持多种主流关系型数据库、开源数据库及云数据库。源端支持 Oracle (10g-19c)、MySQL (5.5-8.0)、SQL Server 等；目标端支持 KingbaseES (V9) 等。具体版本兼容性建议参考官方技术资料，确保源端数据库版本在支持列表中。

## 5. 验证测试

### 5.1 服务状态验证
配置完成后，启动 KFS 服务并检查状态。

```bash
# 启动 replicator 服务
replicator start

# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：
*   执行 `fsrepctl services` 后，应看到各服务的 `state` 字段显示为 <strong>`ONLINE`</strong>。
*   若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件排查原因。

### 5.2 实时同步链路验证
进行端到端的实时同步验证，确保数据能低延迟同步。

1.  <strong>源端插入测试数据</strong>：
    ```sql
    INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_data');
    ```

2.  <strong>目标端查询验证</strong>：
    ```sql
    SELECT * FROM flysync.test_table;
    ```

3.  <strong>延迟监控</strong>：
    在管控平台或执行 `fsrepctl status` 查看 `appliedLatency` 字段。

<strong>预期结果</strong>：
*   目标端应能查询到刚插入的数据。
*   <strong>同步延迟应控制在亚秒级</strong>，理想情况下最小延迟可达 50ms。
*   日志文件 `replicator-user.log` 中应无报错信息，且 `appliedLastSeqno` 持续增长。

## 6. 常见问题

### Q：KFS 支持哪些源端和目标端数据库版本？
A：源端支持 Oracle (10g-19c)、MySQL (5.5-8.0)、MariaDB、SQL Server、KingbaseES。目标端支持丰富的异构数据源，具体版本兼容性建议参考对应版本的兼容性矩阵文档。

### Q：KFS 的默认端口是多少？
A：管控平台默认端口 8089，服务中心默认端口 8090，比对服务默认端口 8091。RMI 端口默认 11000，KUFL 端口默认 3112。部署时需确保防火墙开放相应端口。

### Q：如何配置只同步特定表或 Schema 的数据？
A：可通过配置参数 `property=replicator.filter.replicate.do` 来指定同步范围，例如设置为 `flysync.*` 或 `flysync.table1`。

### Q：KFS 的同步延迟是多少？
A：KFS 具备亚秒级同步能力，最小数据同步延迟可达 50ms。具体延迟受网络、数据量及硬件性能影响。

### Q：如果数据库重启或网络中断，同步会丢失数据吗？
A：不会。KFS 支持断点续传功能，在数据库重启、主备切换或软件故障后，可自动从断点处继续同步，确保数据不丢失。

## 7. 最佳实践

### 7.1 性能优化建议
*   <strong>启用多线程并行解析</strong>：KFS 支持多线程并行解析和入库，建议在 `flysync.ini` 中配置 `repl_extract_threads` 和 `repl_apply_threads` 以充分利用 CPU 资源。
*   <strong>小事务合并入库</strong>：开启小事务合并功能，减少目标端的锁竞争和 IO 开销。
*   <strong>资源配额管理</strong>：配置资源配额，限制 KFS 对源端数据库 CPU 的占用率，建议控制在 <strong>5% 以内</strong>，避免影响业务性能。

### 7.2 运维监控建议
*   <strong>可视化管控平台</strong>：利用 KFS 提供的可视化管控平台，实时监控同步状态、速率、延迟及故障信息。
*   <strong>日志定期清理</strong>：定期清理 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log` 日志文件，防止磁盘占满。
*   <strong>数据一致性比对</strong>：定期执行数据一致性比对任务，发现并修复数据不一致问题，确保数据仓库数据的准确性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
