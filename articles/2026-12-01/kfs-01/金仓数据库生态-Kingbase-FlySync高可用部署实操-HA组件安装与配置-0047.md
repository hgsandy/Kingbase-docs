# 金仓数据库生态｜Kingbase FlySync高可用部署实操：HA组件安装与配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f6943132-974a-4abe-8eed-7c2276ef1c8d.webp)

本指南旨在指导运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的高可用（HA）集群部署。通过部署 KFS-HA 组件，实现源端与目标端节点的主备自动切换，确保数据同步链路在单点故障下的连续性。操作环境基于标准 Linux 服务器，需确保源端与目标端均具备完整的 KFS 及 KFS-HA 运行环境。

## 1. 操作目标与环境准备

### 1.1 操作目标：实现 KFS 集群主备自动切换
本次部署的核心目标是构建一个具备故障自愈能力的同步链路。**KFS 通过独立的 KFS-HA 组件实现集群内节点的主备自动切换**，当主节点发生宕机或网络隔离时，备节点能够自动接管服务，保障同步任务不中断。部署范围涵盖源端多种主流数据库及数据源到目标端多种主流数据库及数据源的完整链路，两端均需部署 KFS 程序及 KFS-HA 组件。

### 1.2 环境准备：系统要求与前置检查清单
在开始安装前，请确认以下前置条件已满足：
1. **系统用户**：创建专用的 `kingbase` 用户用于运行 KFS 服务，避免使用 root 权限。
2. **网络连通性**：确保所有参与 HA 集群的节点之间 IP 互通，且防火墙放行了 KFS 相关端口（如 RMI 端口、KUFL 端口及管控平台端口）。
3. **端口规划**：确认集群内无端口冲突。管控平台默认端口为 8089，服务中心为 8090，比对服务为 8091。HA 组件通信端口需单独规划，示例中常使用 8081，但**8081 仅为配置示例值，并非官方定义的默认端口**，实际部署需以环境规划为准。
4. **时间同步**：所有节点需配置 NTP 时间同步，确保集群内时间偏差在秒级以内，避免日志时间戳混乱导致故障判定异常。

## 2. KFS-HA 组件安装部署

### 2.1 安装包获取与解压
从官方渠道获取 KFS-HA 安装包，文件通常命名为 `KingbaseFlySync-V002R002Bxxxx-ha.tar.gz`。将安装包上传至目标服务器，并在 `$HOME` 目录下进行解压。

```bash
# 切换至安装用户
su - kingbase

# 解压安装包
tar -zxvf KingbaseFlySync-V002R002Bxxxx-ha.tar.gz
```

### 2.2 目录结构初始化与权限设置
解压后，目录结构包含 KFS 核心程序及 KFS-HA 专用脚本。需确保安装目录及数据目录拥有正确的读写权限。

```bash
# 检查解压后的目录结构，确认 bin 目录下存在 fsha 脚本
ls -l bin/fsha

# 设置目录权限（假设安装目录为当前解压目录）
chmod -R 755 .
chown -R kingbase:kingbase .
```

### 2.3 验证安装完整性
安装完成后，需验证基础环境是否就绪。执行 `fspm validate` 命令校验配置文件语法，该命令只校验 `flysync.ini`，不带其他参数。

```bash
# 执行配置校验
fspm validate
```

**预期结果**：若无语法错误，命令应返回校验通过信息；若报错，请根据提示修正 `flysync.ini` 中的配置项。

## 3. 高可用配置步骤

### 3.1 核心配置文件 `config.properties` 详解
KFS-HA 的核心配置位于 HA 包 `conf` 目录下的 `config.properties` 文件中。该文件仅包含四个关键键值对，用于定义集群身份与数据路径。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

*   **groupId**：集群组 ID，同一集群内所有节点必须一致。
*   **nodeId**：当前节点的唯一标识，格式为 `IP:PORT::PRIORITY`。
*   **nodeLists**：集群中所有节点的 `nodeId` 列表，必须与 `nodeId` 集合完全一致。
*   **dataPath**：HA 数据存放路径。

### 3.2 关键参数配置：集群模式与节点标识
除了 `config.properties`，还需在 `flysync.ini` 中配置 HA 集群模式及源/目标集群列表。

```ini
[defaults]
# 开启 HA 集群模式
repl_ha_cluster_mode=true
# 目标端本地集群组 ID
repl_ha_local_cluster_group_id=kfsha_target
# 目标端集群服务器列表
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
# 当前节点 ID
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群服务器列表
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

**注意**：`repl_ha_local_cluster_server_lists` 用于配置目标端集群成员，`repl_ha_master_cluster_server_lists` 用于配置源端集群成员，两者不得混淆。

### 3.3 高级参数：故障恢复与延迟设置
为防止网络抖动导致误切换，需合理设置自动恢复参数。

```ini
# 自动恢复最大尝试次数
repl_auto_recovery_max_attempts=30
# 自动恢复延迟间隔（示例值，可根据网络稳定性调整）
repl_auto_recovery_delay_interval=60s
# 自动恢复重置间隔
repl_auto_recovery_reset_interval=300s
```

**预期结果**：参数设置后，KFS 在检测到主节点故障时，会等待 `repl_auto_recovery_delay_interval` 时间再进行切换尝试，最多重试 `repl_auto_recovery_max_attempts` 次。

### 3.4 端口配置注意事项（8081 vs 8089）
在配置示例中，节点 ID 常使用 **8081** 端口。**需特别注意：8081 仅为示例端口，并非官方默认端口**。KFS 管控平台默认端口为 8089，服务中心为 8090。若生产环境使用 8081，请务必确认该端口未被其他服务（如 Zabbix、Prometheus 等）占用，并在防火墙中放行相关端口范围（11000-11001, 3112, 8089-8091 等）。

## 4. 启动服务与验证测试

### 4.1 启动 KFS-HA 服务
配置完成后，使用专用命令启动 HA 服务。

```bash
# 进入 KFS-HA 安装目录
cd /opt/kfs/install

# 启动 KFS-HA 服务
./fsha start
```

### 4.2 验证集群状态与节点通信
启动后，需验证集群是否成功组建及节点状态。

```bash
# 查看服务状态
fsrepctl services
```

**预期结果**：输出中应包含 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查 `fsrepsvc.log` 日志文件，排查网络连通性或 `config.properties` 配置错误。

### 4.3 故障模拟与自动切换测试
为验证 HA 功能，可模拟主节点宕机。

1.  **停止主节点**：在源端主节点执行 `./fsha stop`。
2.  **观察切换**：在备节点执行 `fsrepctl services`，观察 `state` 是否从 `OFFLINE` 变为 `ONLINE`。
3.  **验证同步**：在目标端检查数据同步是否继续，`appliedLastSeqno` 是否持续增长。

**⚠️ 警告**：生产环境执行故障模拟前，请确保有回滚方案，并确认业务允许短暂的数据同步延迟。

## 5. 常见问题与最佳实践

### 5.1 FAQ：HA 启动失败常见原因

### Q：KFS-HA 的默认监听端口是多少？配置文件中写的 8081 是默认值吗？
A：官方默认端口通常涉及 **8089**（管控平台）。示例中的 **8081** 仅为配置示例值，并非官方定义的默认值。若使用 8081，请确保该端口未被其他服务占用，且防火墙策略已开放。

### Q：源端和目标端是否都需要部署 KFS-HA？
A：是的。KFS 的高可用部署要求源端和目标端均部署 KFS 程序及 KFS-HA 组件，以实现各自链路的主备切换。

### Q：`repl_ha_cluster_mode` 参数设为 true 后，还需要配置哪些关键参数？
A：必须配置 `repl_ha_local_cluster_node_id`（当前节点 ID）、`repl_ha_local_cluster_group_id`（集群组 ID，所有节点需一致）以及 `repl_ha_local_cluster_server_lists`（集群所有节点 ID 列表）。

### Q：如何防止网络抖动导致 KFS-HA 误切换？
A：可通过调整 `repl_auto_recovery_delay_interval`（延迟间隔）和 `repl_auto_recovery_reset_interval`（重置间隔）来平滑故障判定。例如，设置 `repl_auto_recovery_delay_interval = 10s` 给系统缓冲时间。

### Q：启动 KFS-HA 的命令是什么？与 KFS 主程序启动命令有何区别？
A：启动 KFS-HA 使用 `./fsha start`。KFS 主程序同步任务通常使用 `./fsync start` 或其他对应命令。两者需分别启动，但 HA 组件负责监控和接管主程序。

### 5.2 最佳实践：生产环境 HA 调优建议

💡 **建议**：在配置 `nodeLists` 时，确保包含至少 2 台物理机器加 1 个虚拟节点（端口写 -1，如 `DB_HOST:-1::0`），仅参与仲裁不承载同步，以提高集群的容错能力。

💡 **建议**：定期检查 `fsrepsvc.log` 和 `failure_record_file.log`，关注 `appliedLatency` 指标。若延迟持续升高，可能是网络带宽瓶颈或源端数据库负载过高，需及时介入排查。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
