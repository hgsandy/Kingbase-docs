# 金仓数据库生态｜Kingbase FlySync异构数据同步实操指南：KFS 安装部署实操

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师，完成从环境准备、服务安装、核心配置到链路验证的全流程操作。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过解析源端物理日志实现亚秒级实时同步与增量同步。适用场景包括异构数据库间的实时数据共享、同城/异地容灾备份及数据集中迁移。

## 1. 操作目标与环境准备

在开始部署前，必须确保基础设施满足同步链路的基本通信与资源需求。KFS 的正常运行依赖于源端、目标端与管理节点之间的网络连通性及特定的端口开放。

### 1.1 前置环境检查清单

<strong>预期结果</strong>：所有检查项通过，无端口冲突，无权限阻碍。

1.  <strong>操作系统与依赖</strong>：
    *   确认 Linux 发行版（如 CentOS、Ubuntu、麒麟等）及内核版本符合安装介质要求。
    *   安装 JDK 环境，确保 `JAVA_HOME` 路径正确且版本兼容。
2.  <strong>网络连通性</strong>：
    *   测试 KFS 服务器与源端数据库、目标端数据库之间的 TCP 连通性。
    *   <strong>关键端口检查</strong>：确认防火墙已开放以下端口：
        *   <strong>RMI 端口</strong>：默认 <strong>11000</strong>（用于管理服务间通信）。
        *   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>（用于捕获服务与内部组件通信）。
        *   <strong>管控平台端口</strong>：默认 <strong>8089</strong>（Web 监控界面）。
        *   <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
        *   <strong>比对服务端口</strong>：默认 <strong>8091</strong>。
3.  <strong>磁盘空间</strong>：
    *   预留足够空间用于 KFS 安装目录、运行日志及临时数据缓冲。

> 💡 <strong>建议</strong>：在部署前使用 `telnet <IP> <端口>` 或 `nc -zv <IP> <端口>` 命令逐一验证端口可达性，避免后续因网络策略导致的服务启动失败。

## 2. KFS 安装部署实操

本章节基于标准命令行形态，指导用户完成 KFS 核心组件的安装与基础环境初始化。

### 2.1 安装包准备与解压

<strong>预期结果</strong>：解压目录下生成 `bin`, `lib`, `conf`, `data` 等标准目录结构。

1.  将 KFS 安装包上传至目标服务器。
2.  建议在非 root 用户（如 `kfs_admin`）下执行解压操作，避免权限混乱。
3.  解压命令示例（具体命令请参考对应版本官方手册）：
    ```bash
    tar -zxvf kfs-installer.tar.gz -C /opt/kingbase/kfs
    ```
    ⚠️ <strong>警告</strong>：请勿随意修改解压后的文件权限，确保安装用户拥有 `bin` 和 `conf` 目录的执行与读写权限。

### 2.2 核心组件安装与环境配置

KFS 的核心组件包括捕获服务（Capture）、应用服务（Apply）及管理服务。安装过程主要涉及配置文件的生成与服务注册。

1.  <strong>编写配置文件</strong>：
    在安装用户的 `$HOME` 目录下创建 `flysync.ini` 文件。这是 KFS 的核心配置入口，所有服务参数均在此定义。
    ```ini
    [defaults]
    install-directory=/opt/kingbase/kfs
    profile-script=~/.bash_profile
    rmi-port=11000
    ```
2.  <strong>验证配置</strong>：
    使用 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。
    ```bash
    # 执行整行不带参数，仅校验当前目录下的 flysync.ini
    fspm validate
    ```
    <strong>预期结果</strong>：输出 `Validation passed` 或类似成功提示，无报错信息。

3.  <strong>安装服务</strong>：
    执行安装命令，将服务注册到系统或初始化运行环境。
    ```bash
    fspm install
    ```
    <strong>预期结果</strong>：安装脚本自动更新 `profile-script` 中的环境变量，并生成服务启动脚本。

4.  <strong>部署 License</strong>：
    将获取的 `license.dat` 文件复制到安装目录下的指定路径（通常为 `install-directory/conf` 或根目录，依版本而定）。

## 3. 关键配置步骤

配置阶段是同步链路搭建的核心，需明确源端与目标端的连接信息及同步范围。

### 3.1 源端捕获配置 (Capture)

在 `flysync.ini` 中配置源端数据库连接及日志解析参数。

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
enable-heterogeneous-master=true
# 指定同步范围，例如同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>关键参数说明</strong>：
*   `datasource-type`：指定源端数据库类型（如 `mysql`, `oracle`, `kingbase` 等）。
*   `replication-user`：需具备读取源端物理日志（Redo/Archive Log）权限的账号。
*   `property=replicator.filter.replicate.do`：控制同步的对象范围，支持正则表达式过滤。

⚠️ <strong>警告</strong>：源端用户权限不足是导致捕获服务无法启动或解析失败的常见原因，请确保该用户拥有必要的日志读取权限。

### 3.2 目标端应用配置 (Apply)

在 `flysync.ini` 中配置目标端数据库连接及写入参数。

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

<strong>关键参数说明</strong>：
*   `role=slave`：标识该节点为数据接收端。
*   `master`：指向源端 KFS 捕获服务的地址，用于建立控制连接。
*   `datasource-type`：指定目标端数据库类型。

### 3.3 高可用 (HA) 配置（可选）

若需部署高可用集群，需在 `flysync.ini` 和 HA 包 `conf/config.properties` 中分别配置集群信息。

1.  <strong>flysync.ini 中的 HA 参数</strong>：
    ```ini
    [defaults]
    repl_ha_cluster_mode=true
    repl_ha_local_cluster_group_id=kfsha_target
    repl_ha_local_cluster_server_lists=DB_HOST:8081::100
    repl_ha_local_cluster_node_id=DB_HOST:8081::100
    repl_ha_master_cluster_group_id=kfsha_source
    repl_ha_master_cluster_server_lists=DB_HOST:8081::100
    ```
2.  <strong>config.properties 中的 HA 参数</strong>（仅 HA 包 conf 目录下）：
    ```properties
    dataPath=../data
    groupId=kfsha_target
    nodeId=DB_HOST:8081::100
    nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
    ```
    <strong>注意</strong>：`nodeId` 和 `nodeLists` 仅出现在 `config.properties` 中；`flysync.ini` 中的 HA 键为 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*`。源端和目的端的集群成员列表不得混列，需严格区分。

## 4. 验证测试与链路检查

配置完成后，需启动服务并验证数据同步是否正常。

### 4.1 服务启动与状态检查

1.  <strong>启动服务</strong>：
    ```bash
    replicator start
    ```
2.  <strong>检查服务状态</strong>：
    使用 `fsrepctl` 命令查看服务运行状态。
    ```bash
    fsrepctl services
    # 或查看特定服务状态
    fsrepctl -service <服务名> status
    ```
    <strong>预期结果</strong>：
    *   服务状态显示为 `state: ONLINE`。
    *   若状态为 `OFFLINE` 或 `ERROR`，需检查日志文件（`fsrepsvc.log`, `failure_record_file.log`）。
    *   注意：`appliedLastSeqno` 应随时间增长，`appliedLatency` 应保持在较低水平。

> 💡 <strong>建议</strong>：启动后可执行 `fsrepctl wait -state ONLINE -limit 60` 命令，等待服务进入稳定在线状态，避免在启动过程中误判。

### 4.2 数据同步功能验证

<strong>预期结果</strong>：源端插入数据后，目标端在亚秒级内可见相同数据，且无报错。

1.  <strong>源端插入测试数据</strong>：
    ```sql
    INSERT INTO test_table (id, name) VALUES (1, 'test_sync');
    ```
2.  <strong>目标端查询验证</strong>：
    ```sql
    SELECT * FROM test_table WHERE id = 1;
    ```
    <strong>预期结果</strong>：目标端立即返回 `test_sync` 记录。
3.  <strong>日志检查</strong>：
    查看 `replicator-user.log`，确认无 `ERROR` 级别日志，且出现类似 `Commit` 或 `Apply success` 的记录。

## 5. 常见问题与快速排查

### Q: 服务启动失败，提示端口冲突？
A: 检查防火墙及本地端口占用。确保 RMI (11000)、KUFL (3112) 及管控端口 (8089) 未被其他进程占用。若冲突，请在 `flysync.ini` 中修改对应端口并重启服务。

### Q: 同步中断后，能否自动恢复？
A: KFS 支持断点续传。若网络短暂中断或服务重启，KFS 会自动从最近的检查点（Checkpoint）继续同步，无需全量重新同步。若长时间中断，建议检查源端归档日志是否已清理。

### Q: 如何监控同步延迟？
A: 通过 KFS 可视化监控看板查看“延迟时间”指标。若延迟过高，检查网络带宽、源端事务大小及目标端索引性能。

### Q: 异构数据库字段类型不匹配怎么办？
A: KFS 支持一定程度的自动类型转换。若出现 `Data Type Mismatch` 错误，需在 `flysync.ini` 中检查字段映射配置，或手动调整目标表结构以匹配源端类型。

### Q: 同步状态显示 ERROR，如何排查？
A: 查看 `failure_record_file.log` 和 `fsrepsvc.log`。常见原因包括源端日志解析失败、目标端连接断开或权限不足。根据日志中的具体错误码进行针对性修复。

## 6. 最佳实践建议

### 6.1 监控与告警
建议开启 KFS 可视化监控看板，重点关注 <strong>延迟时间</strong> 和 <strong>吞吐量</strong> 指标。配置关键错误日志的邮件或短信告警，以便在同步中断时第一时间介入。

### 6.2 性能调优方向
*   <strong>批量处理</strong>：适当增加 Apply 进程的批量提交大小（Batch Size），减少数据库交互次数。
*   <strong>并发控制</strong>：根据源端数据库负载，合理设置 Capture 进程的并发数，避免对源端造成过大压力。
*   <strong>网络优化</strong>：尽量将 KFS 服务器部署在源端和目标端网络延迟较低的区域，确保 <strong>11000</strong> 和 <strong>3112</strong> 端口间的低延迟通信。

### 6.3 数据一致性保障
定期执行数据一致性比对任务。KFS 提供数据一致性比对和修复功能，可利用该功能定期校验源端与目标端的数据差异，并自动修复潜在的数据不一致问题，确保 <strong>数据一致性</strong> 达到业务要求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
