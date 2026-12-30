# 金仓数据库生态｜Kingbase FlySync 高可用部署架构与默认端口配置指南

本指南面向已采购电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答) Kingbase FlySync（简称 KFS）的 DBA 和运维工程师，旨在提供一份<strong>跟着做就能跑通</strong>的高可用（HA）集群部署实操手册。KFS 作为独立于数据库运行的数据同步软件，其 HA 架构的核心在于节点间的通信端口连通性与主备选举机制的正确配置。本文将详细拆解 KFS HA 部署中的关键默认端口（如管理端口 8081、RMI 端口 11000、KUFL 端口 3112），并提供标准的配置文件模板与验证步骤，确保集群在故障发生时能自动完成主备切换，保障数据同步链路的连续性。

## 1. 操作目标

### 1.1 适用场景
本指南适用于需要在生产环境中部署 KFS 高可用集群的场景。当 KFS 同步链路涉及关键业务数据实时同步时，单点故障可能导致同步中断。通过部署 HA 集群，利用 KFS 内置的主备选举机制，实现同步服务的自动故障转移。

### 1.2 预期成果
完成部署后，您将具备以下能力：
- <strong>明确端口规划</strong>：清晰掌握 KFS HA 组件所需的默认端口及其对应的服务功能，避免防火墙策略配置错误。
- <strong>完成集群搭建</strong>：能够独立编写 `flysync.ini` 与 `config.properties` 配置文件，完成至少 2 个物理节点加 1 个虚拟节点的 HA 集群部署。
- <strong>验证切换逻辑</strong>：通过命令验证主备节点的 `state: ONLINE` 状态，并在模拟故障时确认自动切换功能正常。

## 2. 环境准备

### 2.1 系统要求与依赖
KFS HA 部署对操作系统无特殊内核要求，但需确保安装用户（通常为 `kfs` 或 `root`）具备对安装目录的读写权限。建议在部署前清理旧版本的残留进程，避免端口占用冲突。

### 2.2 网络端口检查清单
KFS HA 集群依赖多个内部通信端口，<strong>防火墙策略必须确保以下端口在集群节点间互通</strong>：

| 端口号 | 默认值 | 对应组件/功能 | 备注 |
| :--- | :--- | :--- | :--- |
| 8081 | <strong>8081</strong> | HA 管理端口 | 用于节点间心跳与选举通信，示例中常用此端口 |
| 11000 | <strong>11000</strong> | RMI 端口 | KFS 实例远程管理接口，用于服务注册与发现 |
| 3112 | <strong>3112</strong> | KUFL 端口 | 源端日志捕获服务端口，用于读取源库日志 |

⚠️ <strong>警告</strong>：请勿将管控平台默认端口（8089/8090/8091 或 8088）与 KFS 组件内部 HA 端口混淆。本指南聚焦于 KFS 同步链路本身的 HA 配置，管控平台端口由独立的服务进程监听，不在本配置范围内。若生产环境存在安全合规要求，需提前规划自定义端口映射，但需确保所有节点配置一致。

## 3. 安装部署

### 3.1 解压与初始化
首先，将安装包解压至目标服务器。KFS 的安装路径通常由 `flysync.ini` 中的 `install-directory` 定义，建议统一规划，例如 `/opt/kfs/install`。

```bash
# 1. 解压安装包（假设安装包为 tar.gz 格式）
tar -zxvf KingbaseFlySync.tar.gz -C /opt/kfs/

# 2. 创建安装用户并切换
useradd kfs
chown -R kfs:kfs /opt/kfs
su - kfs
```

### 3.2 节点配置示例
在 `$HOME` 目录下创建 `flysync.ini` 文件。这是 KFS 的核心配置文件，定义了源端（Master）与目标端（Slave）的角色及 HA 集群成员。

<strong>预期结果</strong>：`flysync.ini` 文件创建成功，且包含 `[defaults]`、`[mysql_master]`、`[kes_slave]` 等必要段落。

## 4. 配置步骤

### 4.1 关键配置文件解析
KFS 的 HA 配置分散在两个文件中：`flysync.ini` 负责定义同步拓扑与 HA 集群成员列表，`config.properties`（位于 HA 包 conf 目录）负责定义当前节点的 ID 与数据路径。

#### 4.1.1 flysync.ini 配置
以下配置展示了源端（DB_HOST）与目标端（DB_HOST）的 HA 集群结构。注意 `repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 的区别：前者定义目标端集群，后者定义源端集群。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群模式开启
repl_ha_cluster_mode=true
# 目标端HA集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端HA集群配置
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 恢复参数示例：最大尝试30次，间隔60秒，重置间隔300秒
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

#### 4.1.2 config.properties 配置
此文件仅存在于 HA 组件的 `conf` 目录下，用于标识当前节点身份。<strong>注意</strong>：`nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中定义的集群成员完全一致。

```properties
dataPath=../data
groupId=kfsha_target
# 格式：IP:PORT::PRIORITY
# 虚拟节点使用 -1 表示不参与选主，仅参与仲裁
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：`nodeLists` 中必须包含集群所有成员。若配置不一致，HA 将无法形成法定多数，导致脑裂或无法选主。虚拟节点（如 `DB_HOST:-1::0`）仅用于仲裁，不承载同步任务。

### 4.2 节点优先级与 HA 策略配置
HA 选举基于 `nodeId` 中的优先级数值（`::PRIORITY`）。<strong>数值越大，优先级越高</strong>。在正常启动时，优先级最高的节点将竞选为 `state: ONLINE` 的主节点，其余节点为 `state: OFFLINE` 的备节点。

<strong>💡 建议</strong>：在生产环境中，建议将核心业务所在节点的优先级设置为最高（如 100），备用节点设置为较低优先级（如 90），并确保至少有一个虚拟节点参与仲裁，以提高选举的稳定性。

## 5. 验证测试

### 5.1 端口连通性验证
在安装用户下，执行以下命令验证 RMI 和 KUFL 端口是否监听正常。

```bash
# 检查RMI端口 (默认11000)
netstat -tuln | grep 11000

# 检查KUFL端口 (默认3112)
netstat -tuln | grep 3112
```

<strong>预期结果</strong>：命令输出应显示 `LISTEN` 状态，表明服务已绑定指定端口。

### 5.2 HA 主备切换验证
启动同步服务并检查状态。

```bash
# 启动服务
replicator start

# 查看服务状态
fsrepctl services
```

<strong>预期结果</strong>：
- 主节点显示：`state: ONLINE`
- 备节点显示：`state: OFFLINE` 或 `state: STANDBY`
- 执行 `fsrepctl wait -state ONLINE -limit 60` 可等待主节点就绪。

若主节点故障，备节点应在数秒内自动提升为 `state: ONLINE`。可通过查看 `fsrepsvc.log` 确认切换日志。

## 6. 常见问题

### 6.1 节点无法加入集群
<strong>Q</strong>: 部署后节点状态始终为 `ERROR`，且日志显示 `nodeLists` 不匹配。
<strong>A</strong>: 请检查 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 是否完全一致。HA 集群要求所有成员列表精确匹配，包括 IP、端口和优先级。

### 6.2 主备切换失败
<strong>Q</strong>: 主节点宕机后，备节点未自动接管。
<strong>A</strong>: 首先检查防火墙是否放通了 8081（HA 管理端口）和 11000（RMI 端口）。其次，确认集群中在线节点数是否达到半数以上。若未达到半数，HA 机制不会触发选主，这是保护数据一致性的设计。

### 6.3 端口冲突
<strong>Q</strong>: 启动时报错 `Address already in use`。
<strong>A</strong>: 检查 11000、3112 及 8081 端口是否被其他进程占用。KFS 默认端口固定，若需修改，需在 `flysync.ini` 中统一更改 `rmi-port` 和 `kufl-port`，并同步更新防火墙策略。

## 7. 最佳实践

### 7.1 端口规划建议
虽然 KFS 提供了默认端口，但在多实例部署或云环境中，<strong>建议通过 `flysync.ini` 自定义端口</strong>，以避免与系统服务或其他中间件冲突。修改后，需确保所有节点间的通信端口策略同步更新。

### 7.2 监控与日志排查
- <strong>日志文件</strong>：重点关注 `fsrepsvc.log`（HA 服务日志）、`failure_record_file.log`（故障记录）和 `replicator-user.log`（同步业务日志）。
- <strong>状态监控</strong>：定期执行 `fsrepctl services`，监控 `appliedLastSeqno` 的增长情况。若序列号停滞且 `appliedLatency` 升高，说明同步链路可能阻塞，需结合日志排查网络或源库性能问题。

<strong>💡 建议</strong>：将 `fsrepctl services` 的输出纳入自动化监控脚本，当 `state` 非 `ONLINE` 时触发告警，以便运维人员快速介入。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
