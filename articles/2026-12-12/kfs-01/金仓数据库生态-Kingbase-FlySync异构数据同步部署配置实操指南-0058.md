# 金仓数据库生态｜Kingbase FlySync异构数据同步部署配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在为已采购[金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称 KFS）的 DBA 和运维工程师提供一份“跟着做就能跑通”的实操指南。我们将重点讲解从环境准备、安装部署到核心配置及验证的全流程，确保您能快速搭建起高可靠的异构数据同步链路。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作的目标是完成金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的基础部署与配置，建立源端（如 MySQL/Oracle/多种主流数据库）到目标端（如 KingbaseES V9/多种主流数据库）的稳定同步通道。KFS 基于增量日志解析技术，支持亚秒级实时同步与断点续传，适用于同城/异地灾备、数据库平滑迁移及数据集中分发等场景。

### 1.2 环境准备与前置检查
在开始安装前，请确保服务器满足以下基础条件：
- <strong>操作系统</strong>：主流 Linux 发行版（如 CentOS 7/8, Ubuntu 18.04/20.04）。
- <strong>网络环境</strong>：源端数据库、目标端数据库及 KFS 部署节点之间网络互通，<strong>关键端口（RMI:11000, KUFL:3112, 管控平台:8089 等）需在防火墙中放行</strong>。
- <strong>资源要求</strong>：KFS 对源系统资源占用极低，同步进程 CPU 占用率通常控制在 5% 以内。建议部署节点配置不低于 2C4G，具体资源规划需根据同步数据量评估。
- <strong>数据库权限</strong>：源端需具备读取归档日志或 Binlog 的权限；目标端需具备建表、插入数据的权限。

## 2. KFS安装部署实操

### 2.1 安装包获取与解压
请登录金仓官方支持门户或内部仓库，下载最新稳定版的 KFS 安装包（通常为 `.tar.gz` 格式）。

```bash
# 切换到安装用户（建议创建专用用户如 kfs_admin）
su - kfs_admin

# 解压安装包至指定目录
tar -zxvf kfs-installer-x.x.x.tar.gz -C /opt/
```

<strong>预期结果</strong>：`/opt/` 目录下生成 `kfs-installer` 目录，包含 `fspm` 等核心命令。

### 2.2 基础环境初始化
KFS 依赖特定的 Java 运行环境及系统库。请确保 `JAVA_HOME` 已正确配置。

```bash
# 检查 Java 版本（建议 JDK 1.8 或 11）
java -version

# 设置环境变量（示例）
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk
export PATH=$JAVA_HOME/bin:$PATH
```

<strong>验证方法</strong>：执行 `java -version` 应输出明确的版本信息，无报错。

## 3. 核心配置步骤

### 3.1 关键配置文件 `flysync.ini` 解析
KFS 的核心配置位于 `$HOME/flysync.ini`。该文件定义了同步拓扑、网络端口及 HA 集群信息。<strong>注意：KFS 版本序列独立于数据库产品，配置时请以实际下载包为准，不编造具体版本号。</strong>

<strong>⚠️ 警告</strong>：配置文件中涉及密码等敏感信息，请确保文件权限设置为 `600`，仅限安装用户读写。

### 3.2 源端与目标端参数配置示例
以下配置展示了一个典型的 MySQL 源端至 KingbaseES 目标端的同步场景，包含 HA 集群配置。

```ini
[defaults]
# 安装目录与 profile 脚本
install-directory=/opt/kfs/install
profile-script=~/.bash_profile

# RMI 端口（默认 11000），用于组件间通信
rmi-port=11000

# HA 集群模式配置
repl_ha_cluster_mode=true
# 目标端 HA 集群组 ID
repl_ha_local_cluster_group_id=kfsha_target
# 目标端集群节点列表（IP:端口::节点ID）
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端 HA 集群组 ID
repl_ha_master_cluster_group_id=kfsha_source
# 源端集群节点列表
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

[mysql_master]
# 角色定义
role=master
# 源端数据库地址
master=DB_HOST
members=DB_HOST
# KUFL 端口（默认 3112），用于日志传输
kufl-port=3112
# 源端数据库连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<替换为实际密码>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf

# 数据转换与过滤配置
enable-heterogeneous-master=true
svc-extractor-filters=replicate
# 同步范围控制：仅同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
# 服务器 ID，需唯一
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值，实际请根据业务容忍度调整）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

[kes_slave]
# 角色定义
role=slave
# 指向源端 master
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
# 目标端 KingbaseES 连接信息
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<替换为实际密码>
datasource-type=kingbase
```

<strong>💡 建议</strong>：`property=replicator.filter.replicate.do` 是控制同步范围的关键。若需全量同步，请谨慎使用 `*` 或明确列出表名，避免误同步大表导致性能抖动。

## 4. 验证测试与链路确认

### 4.1 服务启动与进程检查
配置完成后，需通过 `fspm` 工具进行校验并启动服务。

```bash
# 1. 校验配置文件语法
fspm validate

# 2. 安装配置（更新 profile 脚本等）
fspm install

# 3. 复制 license 文件（若适用）
cp license.dat /opt/kfs/install/

# 4. 启动 replicator 服务
replicator start
```

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service replicator status`。
<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `/opt/kfs/install/logs/fsrepsvc.log` 及 `failure_record_file.log`。

### 4.2 数据同步一致性验证
启动后，观察同步状态及延迟。

```bash
# 查看同步状态
fsrepctl status
```

<strong>预期结果</strong>：
- `state` 应为 `ONLINE`。
- `appliedLastSeqno` 应随源端数据写入而持续增长。
- `appliedLatency` 应保持在毫秒级（如 < 100ms），体现 KFS 亚秒级同步能力。

<strong>💡 建议</strong>：在业务低峰期进行首次全量同步验证，确认数据行数一致后，再观察增量同步的实时性。

## 5. 常见问题排查 (FAQ)

### Q：同步延迟高或中断
<strong>A：</strong> 首先检查 `appliedLatency` 指标。若延迟高，检查源端数据库负载（KFS CPU 占用应 < 5%）及网络带宽。若中断，检查 `failure_record_file.log` 中的错误码，常见原因为源端日志过期或网络抖动。KFS 支持断点续传，网络恢复后通常会自动重连。

### Q：端口冲突或连接拒绝
<strong>A：</strong> 确保防火墙开放了 RMI 端口（默认 11000）、KUFL 端口（默认 3112）以及管控平台端口（默认 8089）。若提示连接拒绝，请检查源/目标端数据库监听状态及 KFS 配置的 IP/端口是否正确。

### Q：数据转换异常
<strong>A：</strong> 检查 `flysync.ini` 中的 `property=replicator.filter.replicate.do` 配置。若源端表名大小写敏感而目标端不敏感，需在配置中进行映射转换。同时，确认源端是否开启了必要的日志模式（如 MySQL 的 binlog，Oracle 的 Archive Log）。

## 6. 最佳实践建议

- <strong>HA 集群部署</strong>：生产环境强烈建议启用 HA 模式。配置 `repl_ha_cluster_mode=true` 并确保至少 2 台物理节点加 1 个虚拟节点，以实现高可用。<strong>注意</strong>：HA 节点列表在源端和目标端配置中需严格区分，不得混列。
- <strong>资源隔离</strong>：KFS 部署节点建议与源/目标数据库物理隔离，避免争抢 CPU 和 IO 资源，确保同步稳定性。
- <strong>定期校验</strong>：利用 KFS 内置的数据校验功能，定期对关键表进行一致性比对，及时发现并修复数据差异。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
