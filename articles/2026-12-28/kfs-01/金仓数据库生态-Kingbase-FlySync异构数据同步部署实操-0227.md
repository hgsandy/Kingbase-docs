# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操

![文章示意图](https://ewidget.top/media/69a3f7865d5992edfe0980c9.png)

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，提供从环境准备、安装配置到验证测试的完整操作指南。KFS是一款基于增量日志解析技术的异构数据同步软件，支持多种同步拓扑、断点续传及一致性比对修复，企业版支持丰富的源/目标数据库版本。通过本指南，您可以快速完成KFS的部署并验证同步链路。

## 操作目标

本实操旨在帮助运维人员快速搭建KFS同步环境，实现异构数据源（如关系型数据库、开源数据库、云数据库等）之间的实时数据同步。部署完成后，系统将具备端到端事务级完整性保障，支持数据初始搬迁、高容错断点续传及数据一致性比对修复。

## 环境准备

### 系统要求与依赖项

KFS独立于数据库运行，不承载业务数据存储与查询。请确保目标服务器满足以下基础条件：
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, RedHat 7/8, Ubuntu 18.04/20.04等）。
- <strong>Java环境</strong>：需安装JDK 1.8或以上版本，确保 `java -version` 命令可用。
- <strong>网络环境</strong>：确保源端数据库、目标端数据库及KFS部署节点之间网络互通。

### 前置检查清单（端口与网络）

在部署前，请确认以下默认端口未被占用，以避免服务启动失败：
- <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于日志解析通信。
- <strong>HA集群通信端口</strong>：在HA部署中，集群节点间通信示例端口为 <strong>8081</strong>（需确保该端口开放）。
- <strong>管控平台端口</strong>：默认HTTP端口为 <strong>8089</strong>，服务中心默认端口为 <strong>8090</strong>，比对服务默认端口为 <strong>8091</strong>。

⚠️ <strong>警告</strong>：若上述端口被其他进程占用，KFS服务将无法启动。请在部署前使用 `netstat -tlnp` 或 `lsof -i :<端口号>` 检查端口占用情况。

## 安装部署

### 解压安装包与目录规划

1. 将安装包上传至服务器指定目录，例如 `/opt/kfs/`。
2. 解压HA安装包（以 `KingbaseFlySync-V002R002Bxxxx-ha.tar.gz` 为例）：

```bash
cd /opt/kfs/
tar -zxvf KingbaseFlySync-V002R002Bxxxx-ha.tar.gz
```

3. 创建安装目录并规划数据路径：
   - 安装目录：`/opt/kfs/install`
   - 数据目录：`/opt/kfs/data`

### 启动 KFS 服务

1. <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。确保 `[defaults]` 段包含 `install-directory`、`profile-script` 及必要的HA配置键（如 `repl_ha_local_cluster_group_id` 等）。

2. <strong>校验配置</strong>：执行 `fspm validate` 命令校验 `flysync.ini` 格式是否正确。
   - <strong>预期结果</strong>：命令执行无报错，提示配置校验通过。

3. <strong>安装服务</strong>：执行 `fspm install` 命令安装KFS服务。
   - <strong>预期结果</strong>：服务安装成功，生成相应的启动脚本。

4. <strong>复制License</strong>：将 `license.dat` 文件复制到 `install-directory` 目录下。

5. <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。

### 验证服务启动状态

使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。
- <strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log` 排查原因。

## 配置步骤

### 基础网络配置（RMI/KUFL端口）

在 `flysync.ini` 的 `[defaults]` 段中，确认RMI和KUFL端口配置正确：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

### 同步范围配置（示例：同步特定库表）

KFS默认解析所有表对象的DML语句。若需指定同步范围，需使用 `property=replicator.filter.replicate.do` 参数。

1. 在源端（Master）配置中，添加过滤属性。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围由 `replicator.filter.replicate.do` 控制。

### HA 集群节点配置（示例配置）

KFS HA部署至少需要2台机器加1个可ping通的虚拟节点。虚拟节点只参与仲裁，不承载同步。

1. <strong>配置 `flysync.ini` 中的HA集群列表</strong>：

```ini
[defaults]
# ... 其他配置 ...
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

2. <strong>配置 `config.properties`</strong>（位于HA包 `conf` 目录）：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：
- `nodeId`、`nodeLists`、`groupId`、`dataPath` 仅出现在 `config.properties` 中。
- `flysync.ini` 中的HA键为 `repl_ha_local_cluster_*` 与 `repl_ha_master_cluster_*`，分别对应目标端和源端集群，<strong>不得互换</strong>。
- 目标端 `local` 列表放目标集群成员，`master` 列表放源集群成员，两者不得混列。
- 若未达到半数节点在线，HA不会进行选主切换。

## 验证测试

### 管理控制台访问验证

1. 浏览器访问管控平台地址：`http://<KFS服务器IP>:8089`。
2. 使用默认或预设的管理员账号登录。
3. <strong>预期结果</strong>：成功进入管控平台首页，可查看集群状态、节点信息及同步任务列表。

### 同步链路连通性测试

1. 在管控平台创建同步任务，选择已配置的源端和目标端。
2. 启动任务，观察任务状态。
3. 使用 `fsrepctl wait -state ONLINE -limit 60` 命令等待服务进入在线状态。
4. <strong>预期结果</strong>：
   - 服务状态显示为 `state: ONLINE`。
   - 监控面板中 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在合理范围。
   - 源端写入测试数据后，目标端可实时或准实时看到数据变更。

## 常见问题

### Q：KFS 默认使用的 RMI 端口和 KUFL 端口分别是多少？
A：RMI端口默认为 <strong>11000</strong>，KUFL端口默认为 <strong>3112</strong>。这些端口在 `flysync.ini` 的 `[defaults]` 段中配置。

### Q：如何配置 KFS 仅同步特定数据库下的特定表？
A：在源端（Master）配置中，使用 `property=replicator.filter.replicate.do=<库名>.*` 指定同步范围。例如 `property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有表。
svc-extractor-filters=replicate

### Q：KFS HA 部署中，集群节点间通信默认使用哪个端口？
A：在HA部署示例中，集群节点间通信使用 <strong>8081</strong> 端口。该端口需在 `config.properties` 的 `nodeId` 和 `nodeLists` 中指定，并在 `flysync.ini` 的集群列表中对应配置。

### Q：安装 KFS 时提示端口被占用，应如何检查和处理？
A：使用 `netstat -tlnp | grep <端口号>` 检查占用端口的进程。若为KFS其他实例占用，请停止该实例；若为其他应用占用，请修改 `flysync.ini` 或 `config.properties` 中的端口配置，并确保新端口未被占用。

### Q：如何确认 KFS 服务已正常启动并可被管控平台识别？
A：执行 `fsrepctl services` 查看服务状态是否为 `state: ONLINE`。同时，登录管控平台（端口8089），检查节点列表是否显示该服务器为在线状态。

## 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议定期备份 `flysync.ini` 和 `config.properties` 配置文件，以便在故障时快速恢复配置。

💡 <strong>建议</strong>：启用断点续传功能（默认开启），以确保在网络抖动或服务重启后，同步任务能从断点处继续，避免全量重传，提升同步效率。

💡 <strong>建议</strong>：监控 `appliedLatency` 指标，若延迟持续升高，需检查源端日志解析速度或网络带宽，必要时调整 `repl_auto_recovery_max_attempts` 等恢复参数（默认示例值：repl_auto_recovery_max_attempts=30, repl_auto_recovery_delay_interval=60s, repl_auto_recovery_reset_interval=300s）。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
