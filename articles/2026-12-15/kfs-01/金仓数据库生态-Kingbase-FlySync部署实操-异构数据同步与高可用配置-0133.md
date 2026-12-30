# 金仓数据库生态｜Kingbase FlySync部署实操：异构数据同步与高可用配置

本文旨在为运维工程师提供一套标准化的金仓异构数据同步软件 Kingbase FlySync（简称 KFS）部署指南。KFS 是一款面向异构数据平台间实时、增量数据同步的产品，支持丰富的源/目标数据源，具备数据校验修复、高可用部署及可视化管控能力。本指南涵盖环境准备、HA 集群部署、同步过滤配置及链路验证。

<strong>操作目标</strong>：完成 KFS 在 HA 架构下的部署，实现源端到目标端的数据同步，并通过数据校验确保一致性。
<strong>适用环境</strong>：Linux 操作系统（CentOS 7+ 或 RedHat 7+），已安装 JDK 1.8 或更高版本。源端数据库（如多种主流关系型数据库、开源数据库等）已开启归档日志或 Binlog。

## 1. 环境准备与前置检查

在部署前，需确认服务器资源与网络环境满足要求。KFS 作为独立运行的数据同步软件，不承载业务数据存储与查询，需确保源端与目标端网络互通。

<strong>关键步骤</strong>：检查防火墙端口，确保 KFS 服务端口与数据库端口未被占用。

<strong>验证方法</strong>：执行 `telnet <IP> <Port>` 测试连通性。

```bash
# 检查 RMI 端口 (默认 11000)
netstat -an | grep 11000

# 检查 KUFL 端口 (默认 3112)
netstat -an | grep 3112

# 检查管控平台端口 (默认 8089)
netstat -an | grep 8089
```

<strong>前置检查清单</strong>：
1.  <strong>源端数据库</strong>：确认已开启归档日志（如 Oracle、PostgreSQL 等）或 Binlog（如 MySQL）。
2.  <strong>同步用户权限</strong>：创建具备只读权限的同步用户，并授予必要的系统权限。
3.  <strong>JDK 环境</strong>：确保 `JAVA_HOME` 环境变量配置正确。

## 2. 安装部署流程

本章节以标准命令行形态展示安装步骤。请确保以非 root 用户（如 `kfs`）执行操作。

### 步骤 1：解压安装包

将安装包上传至服务器，并在安装用户 $HOME 目录下解压。

```bash
tar -zxvf kfs-installer.tar.gz
```

<strong>预期结果</strong>：生成 `flysync` 目录，包含 `bin`、`conf`、`lib` 等子目录。

### 步骤 2：生成并编辑配置文件

进入解压目录，初始化配置文件 `flysync.ini`。

```bash
cd flysync
./fspm init
```

<strong>预期结果</strong>：生成 `flysync.ini` 文件。

### 步骤 3：安装服务

执行安装命令，将 KFS 注册为系统服务。

```bash
./fspm install
```

<strong>预期结果</strong>：提示安装成功，服务已注册。

<strong>验证方法</strong>：执行 `systemctl status flysync` 查看服务状态，应显示 `active (running)`。

### 步骤 4：启动服务

复制 `license.dat` 到安装目录，并启动服务。

```bash
cp license.dat /opt/kfs/install/
./replicator start
```

<strong>预期结果</strong>：服务启动成功，日志中无 ERROR 级别报错。

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，查看输出中 `state: ONLINE`。

## 3. 高可用（HA）配置详解

HA 部署至少需要 2 台机器加 1 个虚拟节点。虚拟节点只参与仲裁，不承载同步。

### 关键配置项解析

在 `flysync.ini` 中配置 HA 集群信息。

<strong>源端配置示例</strong>：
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

<strong>目标端配置示例</strong>：
```ini
[defaults]
# ... 其他默认配置 ...
repl_ha_local_cluster_group_id=kfsha_source
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_target
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>⚠️ 警告</strong>：
1.  `repl_ha_local_cluster_server_lists` 必须列出目标集群成员。
2.  `repl_ha_master_cluster_server_lists` 必须列出源集群成员。
3.  两边集群成员集合必须完全一致，不得混列。
4.  虚拟节点端口写 `-1`，如 `DB_HOST:-1::0`，仅参与选主。

### config.properties 配置

在 HA 包 `conf` 目录下创建 `config.properties`，仅包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>预期结果</strong>：HA 集群节点识别正确，`nodeId` 与 `nodeLists` 一致。

## 4. 同步范围过滤配置

通过 `property=replicator.filter.replicate.do` 指定同步范围，避免同步全库数据。

<strong>示例配置</strong>：
```ini
[property]
replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>预期结果</strong>：仅同步 `flysync` 库下的所有表。

<strong>验证方法</strong>：在源端创建测试表并插入数据，观察目标端是否出现相同数据。

## 5. 验证测试与数据一致性

部署完成后，需验证链路连通性与数据一致性。

### 连通性验证

检查源端与目标端数据库端口连通性。

```bash
ping <目标IP>
telnet <目标IP> <DB_Port>
```

<strong>预期结果</strong>：无丢包，端口连通。

### 同步状态验证

执行以下命令查看同步状态：

```bash
fsrepctl status
```

<strong>预期结果</strong>：
- `state: ONLINE`
- `appliedLastSeqno` 持续增长
- `appliedLatency` 趋近于 0

<strong>验证方法</strong>：在源端插入一条测试数据，观察目标端是否在秒级内同步。

### 数据一致性校验

使用 KFS 提供的数据校验工具进行全量或增量校验。

```bash
# 执行全量校验
fsrepctl validate --mode full

# 执行增量校验
fsrepctl validate --mode incremental
```

<strong>预期结果</strong>：校验结果显示 `PASS`，无差异数据。若存在差异，可开启自动修复功能。

## 6. 常见问题

### Q: 端口 11000 或 3112 被占用如何处理？
A: 在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port` 或 `kufl-port` 为可用端口，并重启服务。同时确保防火墙放行新端口。

### Q: 同步报错“权限不足”或“归档日志缺失”？
A: 检查同步用户对源端数据库的只读权限，以及源端数据库是否已开启归档日志或 Binlog。确认日志解析位点正确。

### Q: HA 节点无法自动切换？
A: 检查集群节点数量是否达到半数以上在线。若虚拟节点离线，可能影响选主。检查 `fsrepsvc.log` 查看切换日志。

### Q: 异构数据（如 Oracle 到 MySQL）类型映射错误？
A: 检查 `flysync.ini` 中的 `datasource-type` 配置是否正确。对于复杂类型，建议在测试环境先行验证映射关系。

### Q: 同步延迟突然升高如何排查？
A: 检查源端数据库负载、网络带宽及 KFS 服务器资源使用情况。查看 `appliedLatency` 指标，确认是否为瞬时高峰。

## 7. 最佳实践

💡 <strong>建议</strong>：
1.  <strong>网络优化</strong>：建议 KFS 部署在与源/目标库同一内网段，以降低网络延迟，提升同步性能。
2.  <strong>配置备份</strong>：定期备份 `flysync.ini` 及 `config.properties`，以便在故障时快速恢复。
3.  <strong>监控告警</strong>：结合可视化管控平台，设置同步中断、延迟过高等告警阈值，实现主动运维。
4.  <strong>版本兼容性</strong>：严格遵循官方支持矩阵，避免跨大版本升级带来的兼容风险。具体兼容性建议联系厂商确认。

通过上述步骤，您可以完成 KFS 的部署与配置，实现稳定可靠的异构数据同步。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
