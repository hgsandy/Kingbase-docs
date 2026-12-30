# 金仓数据库生态｜Kingbase FlySync异构数据同步运维管理实操指南：操作目标与环境准备

本文旨在为已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师提供一份标准化的部署与运维指南。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，主要解决异构数据源之间的实时同步、容灾、平滑迁移及数据分发问题。

<strong>操作目标</strong>：完成KFS基础环境解压、[HA集群配置](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/rac/运维指南/01-监控)、同步链路打通，并掌握日常运维中的状态查询、故障跳过及服务上下线操作。
<strong>适用环境</strong>：Linux操作系统，已具备源端与目标端数据库连接权限，网络互通。

## 1. 操作目标与环境准备

### 1.1 本文目标与适用场景
KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的异构数据同步。本指南适用于需要搭建高可用（HA）同步链路、配置细粒度同步范围以及处理日常同步异常的运维场景。通过本指南，您可以快速建立稳定的数据流转通道，确保端到端事务级数据完整性。

### 1.2 系统环境要求与前置检查清单
在开始部署前，请确保目标服务器满足以下基础条件：
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04等）。
- <strong>Java环境</strong>：建议安装JDK 1.8或以上版本，确保`java -version`命令可用。
- <strong>网络连通性</strong>：KFS节点之间、KFS与源/目标数据库之间需保持低延迟网络互通。
- <strong>端口规划</strong>：
    - <strong>RMI端口</strong>：默认 <strong>11000</strong>（用于服务间通信）。
    - <strong>KUFL端口</strong>：默认 <strong>3112</strong>（用于日志捕获）。
    - <strong>管控平台端口</strong>：默认 <strong>8089</strong>。
    - <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
    - <strong>比对服务端口</strong>：默认 <strong>8091</strong>。
    - <strong>注意</strong>：HA配置示例中常出现 <strong>8081</strong> 端口，此为示例配置值，非全局默认HTTP端口，实际部署请根据规划修改。

## 2. KFS 安装与部署实操

### 2.1 基础环境解压与初始化
1.  <strong>解压安装包</strong>：
    将KFS安装包上传至服务器，并在安装用户（如`kfs`）的`$HOME`目录下解压。
    ```bash
    tar -zxvf KingbaseFlySync.tar.gz -C /opt/kfs/
    ```

2.  <strong>编写配置文件</strong>：
    在安装目录下创建`flysync.ini`文件。<strong>⚠️警告</strong>：配置文件路径和权限错误可能导致服务无法启动，请确保安装用户对配置文件有读写权限。

    参考`flysync.ini`模板（以MySQL源至KingbaseES目标为例）：
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    # HA集群模式配置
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
    # 同步范围控制
    property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
    property=replicator.extractor.dbms.serverId=1001
    # 恢复参数示例值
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

3.  <strong>校验配置</strong>：
    执行校验命令，确保`flysync.ini`语法正确。
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：输出校验通过信息，无ERROR提示。

4.  <strong>安装服务</strong>：
    ```bash
    fspm install
    ```

### 2.2 HA 集群配置与启动
1.  <strong>配置HA参数</strong>：
    在HA包conf目录下创建`config.properties`，仅包含以下四个键：
    ```properties
    dataPath=../data
    groupId=kfsha_target
    nodeId=DB_HOST:8081::100
    nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
    ```
    <strong>注意</strong>：`nodeId`和`nodeLists`需与`flysync.ini`中的HA集群列表保持一致。HA至少需要2台机器加1个虚拟节点，虚拟节点端口写`-1`（如`DB_HOST:-1::0`）仅参与仲裁。

2.  <strong>复制License</strong>：
    将`license.dat`复制到`install-directory`目录下。

3.  <strong>启动服务</strong>：
    ```bash
    replicator start
    ```

4.  <strong>验证启动状态</strong>：
    使用`fsrepctl`查看服务状态。
    ```bash
    fsrepctl services
    # 或查看特定服务状态
    fsrepctl -service <服务名> status
    ```
    <strong>预期结果</strong>：看到 `state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查日志`fsrepsvc.log`。

## 3. 核心配置：同步链路与控制

### 3.1 源端与目标端连接配置
在`flysync.ini`中，`[mysql_master]`段配置源端连接信息，`[kes_slave]`段配置目标端连接信息。
- <strong>关键参数</strong>：`replication-host`、`replication-port`、`replication-user`、`replication-password`。
- <strong>数据源类型</strong>：通过`datasource-type`指定（如`mysql`、`kingbase`、`oracle`等）。
- <strong>⚠️警告</strong>：密码等敏感信息在生产环境中建议使用加密存储或环境变量注入，避免明文硬编码。

### 3.2 同步范围过滤配置（Replicator Filter）
KFS默认同步所有表对象的DML操作。若需控制同步范围，需修改`property=replicator.filter.replicate.do`。
- <strong>指定Schema</strong>：例如 `property=replicator.filter.replicate.do=flysync.*` 表示仅同步`flysync` schema下的所有表。
- <strong>指定特定表</strong>：可写为 `property=replicator.filter.replicate.do=flysync.table_a,flysync.table_b`。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

<strong>💡 建议</strong>：在生产环境初期，建议先配置全量同步或特定Schema同步，验证链路稳定后再逐步收敛同步范围，避免配置错误导致数据遗漏。

## 4. 验证测试与日常运维

### 4.1 服务状态查询与链路验证
1.  <strong>查询服务列表</strong>：
    ```bash
    fsrepctl services
    ```
    <strong>预期结果</strong>：列出所有服务及其状态（`ONLINE`/`OFFLINE`/`ERROR`）。

2.  <strong>查看同步详情</strong>：
    关注`appliedLastSeqno`（已应用序列号）是否增长，以及`appliedLatency`（延迟）。
    ```bash
    fsrepctl -service <服务名> status
    ```

3.  <strong>等待服务上线</strong>：
    脚本中可使用官方支持的等待命令：
    ```bash
    fsrepctl wait -state ONLINE -limit 300
    ```

### 4.2 常见运维操作
- <strong>服务上下线</strong>：
    ```bash
    fsrepctl -service <服务名> online   # 上线
    fsrepctl -service <服务名> offline  # 下线
    ```
- <strong>重置服务</strong>：
    当配置变更或需要重新全量同步时，使用重置功能。
    ```bash
    fsrepctl -service <服务名> reset
    ```
- <strong>跳过错误</strong>：
    遇到主键冲突或格式错误导致链路中断时，可跳过错误继续同步。
    ```bash
    fsrepctl -service <服务名> skip-error
    ```
- <strong>断点启动</strong>：
    服务异常重启后，KFS支持从断点处继续同步，无需重新全量搬迁。

## 5. 常见问题与最佳实践

### 5.1 高频故障排查（FAQ）

### Q：KFS安装后，默认的RMI端口和KUF端口是多少？HA配置中的8081端口是全局默认值吗？
A：RMI默认端口为 <strong>11000</strong>，KUFL默认端口为 <strong>3112</strong>。管控平台默认8089，服务中心8090，比对服务8091。HA配置示例中的 <strong>8081</strong> 仅为示例端口，非全局默认值，实际部署请根据网络规划自定义。

### Q：如何配置KFS仅同步特定schema或表的数据，而不同步所有DML？
A：在`flysync.ini`的源端配置段中添加或修改属性：`property=replicator.filter.replicate.do=schema_name.table_name`。例如 `property=replicator.filter.replicate.do=mydb.users,mydb.orders`。

### Q：在HA模式下，如何确认当前哪台节点是Master，以及如何进行手动选主或故障切换验证？
A：通过`fsrepctl services`查看服务状态，Master节点状态为`ONLINE`且承担同步任务。HA集群基于Zookeeper或类似机制自动选主，当主节点宕机且剩余节点达到半数以上时，自动切换。可通过停止主节点服务来验证自动切换功能。

### Q：同步过程中如果遇到主键冲突或数据格式错误导致链路中断，如何快速跳过错误并恢复同步？
A：执行 `fsrepctl -service <服务名> skip-error` 命令。该命令会跳过当前错误记录并继续处理后续数据。若错误持续，需检查源端数据一致性或目标端约束条件。

### Q：如何查看当前同步服务的详细状态（如延迟、队列长度）并进行服务的优雅下线操作？
A：使用 `fsrepctl -service <服务名> status` 查看 `appliedLatency` 和序列号。优雅下线使用 `fsrepctl -service <服务名> offline`，确保当前事务提交后再下线，避免数据丢失。

### 5.2 生产环境运维最佳实践

- <strong>HA节点数量</strong>：HA集群至少包含2台物理节点加1个虚拟节点（仲裁节点）。<strong>⚠️警告</strong>：若在线节点不足半数，HA不会进行选主切换，可能导致服务停滞，请确保集群规模符合高可用要求。
- <strong>恢复参数调优</strong>：`repl_auto_recovery_max_attempts`（默认30）、`repl_auto_recovery_delay_interval`（默认60s）、`repl_auto_recovery_reset_interval`（默认300s）为恢复参数示例值。生产环境中可根据网络波动情况适当调整，避免因短暂网络抖动导致频繁重启。
- <strong>日志监控</strong>：重点关注 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。定期检查 `failure_record_file.log` 以识别持续性的同步错误。
- <strong>版本兼容性</strong>：KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体兼容性建议联系厂商确认，确保源端和目标端版本在支持列表中。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
