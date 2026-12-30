# 金仓数据库生态｜Kingbase FlySync通用参数配置与默认端口部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在为运维工程师提供电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的通用参数配置指南。通过明确RMI、KUFL等核心端口的默认值与配置方法，以及HA集群的高可用参数设置，帮助用户快速完成基础部署与链路验证。

**适用环境**：Linux操作系统（CentOS 7+ / Ubuntu 18.04+），已安装Java运行环境。
**目标读者**：负责KFS部署、运维及故障排查的DBA与运维工程师。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作的核心目标是配置KFS的通用参数，完成基础安装及HA集群的连通性验证。重点解决端口冲突、HA节点加入及同步范围控制等常见问题。

### 1.2 环境前置检查清单
在开始配置前，请确保满足以下基础条件：
- **操作系统**：建议使用CentOS 7.9或Ubuntu 20.04 LTS及以上版本。
- **依赖环境**：安装JDK 1.8或更高版本，确保`java`命令可用。
- **网络要求**：确保源数据库、目标数据库与KFS服务器之间的网络延迟低于毫秒级，以保证CDC（变更数据捕获）的实时性。
- **端口规划**：**KFS实例的RMI端口默认为11000，KUFL端口默认为3112**。若部署多实例，必须修改这些端口以避免冲突。

## 2. 安装部署与默认端口配置

### 2.1 基础安装步骤
1. **解压安装包**：将KFS安装包解压至指定目录。
2. **创建配置文件**：在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。
3. **校验配置**：执行 `fspm validate` 命令校验配置文件语法。
4. **执行安装**：执行 `fspm install` 进行安装。
5. **复制License**：将 `license.dat` 复制到安装目录。
6. **启动服务**：执行 `replicator start` 启动服务。

**预期结果**：服务启动成功，无报错日志。

### 2.2 核心网络端口配置
KFS依赖多个端口进行内部通信与数据采集，以下是关键端口说明：

- **RMI端口**：默认 **11000**。用于服务注册发现及集群管理通信。
- **KUFL端口**：默认 **3112**。用于监听源数据库的变更日志。
- **HA集群端口**：在HA配置示例中，节点地址格式为 `IP:PORT::PRIORITY`，示例中使用的端口为 **8081**。注意，**8081为示例端口，非全局默认值**，实际部署时需根据环境调整并确保端口唯一。

**⚠️警告**：若在同一台主机上部署多个KFS实例，必须修改RMI和KUFL端口，否则会导致服务启动失败或数据捕获异常。

**验证方法**：
使用 `telnet <IP> <端口>` 或 `nc -zv <IP> <端口>` 测试端口连通性。
```bash
# 示例：测试RMI端口
telnet DB_HOST 11000
# 预期结果：连接成功，显示Connected to...
```

## 3. 关键参数配置详解

### 3.1 HA集群高可用配置
在 `flysync.ini` 中，HA集群配置是保证高可用的核心。需配置以下关键参数：

```ini
[defaults]
# 开启HA模式
repl_ha_cluster_mode=true
# 目标端集群ID
repl_ha_local_cluster_group_id=kfsha_target
# 目标端集群节点列表 (格式: IP:PORT::PRIORITY)
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
# 当前节点ID
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群ID
repl_ha_master_cluster_group_id=kfsha_source
# 源端集群节点列表
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

**关键说明**：
- `repl_ha_local_cluster_group_id`：集群标识，示例值为 `kfsha`。
- `repl_ha_local_cluster_node_id`：节点标识，格式必须严格遵循 `IP:PORT::PRIORITY`。
- **HA拓扑约束**：HA至少需要2台机器加1个虚拟节点。虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。

**验证方法**：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，查看输出中 `state` 字段是否为 `ONLINE`。

### 3.2 自动恢复与容错参数
KFS提供了自动恢复机制，防止因网络抖动导致同步中断。

```ini
[mysql_master]
# 最大重试次数 (示例值100，0表示无限重试或禁用，需结合版本确认)
repl_auto_recovery_max_attempts=30
# 恢复延迟间隔 (示例值10s)
repl_auto_recovery_delay_interval=60s
# 重置间隔 (示例值300s)
repl_auto_recovery_reset_interval=300s
```

**⚠️警告**：生产环境中，建议设置合理的重试次数（如30次），避免无效循环消耗系统资源。示例中的 `100` 或 `0` 仅为文档示例，**默认值应以官方文档为准，此处建议设置为30**。

### 3.3 数据同步范围控制
通过 `property` 参数控制同步的数据库和表，避免同步无关数据造成带宽浪费。

```ini
[mysql_master]
# 同步范围配置
# flysync.* 表示同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**💡 建议**：生产环境建议精确到表名，例如 `flysync.table_a, flysync.table_b`，以提升同步效率并减少目标端压力。

## 4. 验证测试与链路检查

### 4.1 端口连通性验证
确保所有关键端口（11000, 3112, 8081等）在防火墙中已开放。
- **注意**：示例中使用的 **8081** 为HA通信端口示例值，实际部署时需根据环境调整并确保端口唯一，不得将其固化为全局默认端口。

### 4.2 HA集群状态验证
查看集群管理界面或日志，确认集群下节点状态。
- **日志文件**：检查 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。
- **预期状态**：节点状态应为 `ONLINE`，`appliedLastSeqno` 持续增长，`appliedLatency` 保持在秒级以内。

### 4.3 同步链路验证
1. 在源端插入测试数据。
2. 在目标端查询数据是否实时到达。
3. **预期结果**：数据一致，延迟在秒级以内。

## 5. 常见问题与快速解决

### Q: KFS 的 RMI 端口和 KUFL 端口默认值分别是多少？如果修改了会影响什么？
A: RMI 端口默认为 11000，KUFL 端口默认为 3112。RMI 用于服务间通信和注册，KUFL 用于捕获数据库变更数据。修改后需确保防火墙放行新端口，且所有客户端和集群节点配置一致。

### Q: HA 集群中的 `repl_ha_local_cluster_node_id` 格式是什么？如果配置错误会怎样？
A: 格式为 `IP:PORT::PRIORITY`，例如 `DB_HOST:8081::100`。配置错误（如 IP 不可达、端口不通、ID 冲突）会导致节点无法加入集群，日志中会出现连接拒绝或 ID 冲突错误。

### Q: 如何配置只同步特定的表，而不是整个库？
A: 修改 `property=replicator.filter.replicate.do` 参数。例如，若要同步 `flysync` 库下的 `table_a`，可配置为 `flysync.table_a`。多个表可用逗号分隔或配置多条规则。

### Q: 什么是 `repl_auto_recovery_max_attempts`？设置为 0 是什么意思？
A: 这是自动恢复的最大尝试次数。设置为 100 表示最多重试 100 次；设置为 0 通常表示无限重试或根据具体版本语义可能表示禁用（需结合具体版本文档确认，示例中提及 0 和 100 均为示例值，建议生产环境设为有限大数以防止死循环）。

### Q: 部署 KFS 时，除了端口，还需要注意哪些系统资源限制？
A: 官方文档中未提供具体的 CPU/内存基准值。一般建议确保足够的磁盘 IO 性能以应对 CDC 日志写入，以及足够的内存以处理缓冲队列。建议进行小规模压测后确定资源基线。

## 6. 最佳实践建议

### 6.1 端口规划原则
建议为每个 KFS 实例分配独立的 RMI 和 KUFL 端口，避免与系统其他服务冲突。HA集群通信端口也需确保唯一性。

### 6.2 资源预留建议
由于缺乏具体性能指标数据，建议根据数据吞吐量预留足够的内存和 CPU，重点关注磁盘 IO 性能。对于1C2G环境，**增量同步能力约为一天文档给出的吞吐口径**，**全量搬迁对外口径为文档给出的全量搬迁口径**。

### 6.3 监控与告警
建议对 HA 集群状态、同步延迟、队列堆积情况进行监控。重点关注 `state` 字段，若出现 `OFFLINE` 或 `ERROR`，需立即排查网络及配置问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
