# 金仓数据库生态｜Kingbase FlySync部署实操：数据同步环境搭建与配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档面向已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。KFS 是独立于 KingbaseES 数据库的数据同步工具，核心机制是通过解析 Kingbase 的 `xlogical` 日志实现增量数据同步，具备实时复制、断点续传、数据一致性比对修复及可视化管控能力。

<strong>操作目标</strong>是完成 KFS 服务端与客户端的安装部署，配置基于 `xlogical` 的增量同步链路，并验证服务状态与数据一致性。

<strong>适用环境</strong>：
- 操作系统：Linux 主流发行版（需满足 Java 运行环境要求）。
- 数据库：多种主流数据库及数据源（作为源端或目标端）。
- 网络：源端与目标端之间网络互通，端口无防火墙拦截。
- 权限：具备 root 或 sudo 权限以进行安装，具备数据库同步用户权限。

## 1. 环境准备

在开始安装前，必须确保运行环境满足 KFS 的基本要求。KFS 依赖 Java 环境运行，且需要足够的磁盘空间用于存储 KUFL 中间文件。

### 1.1 系统要求与依赖检查

首先检查 Java 版本。KFS 基于 Java 开发，需确保已安装 JDK 1.8 或更高版本。

```bash
# 检查 Java 版本
java -version
```

<strong>预期结果</strong>：输出 JDK 版本信息，版本号为 1.8 或更高。

接着检查磁盘空间。KUFL 中间文件会占用磁盘，需确保 `/opt/kfs` 所在分区有足够剩余空间（建议预留源端日增量 1.5 倍以上空间）。

```bash
# 检查磁盘空间
df -h /opt
```

<strong>预期结果</strong>：显示可用空间大于 文档给出的吞吐口径B（建议值）。

### 1.2 前置检查清单

1. <strong>源端数据库配置</strong>：确保源端数据库已开启相应的日志解析功能。具体参数需参考对应数据库官方文档，通常涉及 WAL 或 Redo 日志相关参数。
2. <strong>同步用户权限</strong>：在源端和/或目标端创建用于同步的数据库用户（如 `sync_user`），并赋予相应的读取权限。
3. <strong>端口连通性</strong>：确保 KFS 所需端口（RMI: 11000, KUFL: 3112）未被占用且防火墙允许通过。

<strong>验证方法</strong>：
在源端数据库执行 SQL，确认同步用户存在且可登录。

```sql
-- 在源端数据库中执行
SELECT usename FROM pg_user WHERE usename = 'sync_user';
```

<strong>预期结果</strong>：返回一行记录，包含 `sync_user`。

## 2. 安装部署

KFS 的安装采用解压即用的方式，通过 `fspm` 工具进行服务管理。

### 2.1 服务端安装

1. <strong>解压安装包</strong>：将 KFS 安装包上传至服务器，并解压到指定目录。

```bash
# 假设安装包为 kfs_install.tar.gz
tar -zxvf kfs_install.tar.gz -C /opt/kfs/
```

2. <strong>创建配置文件</strong>：在安装用户（如 `kfs`）的 `$HOME` 目录下创建 `flysync.ini` 配置文件。

<strong>⚠️ 警告</strong>：配置文件路径错误会导致服务启动失败。请确保配置文件位于安装用户的家目录下。

3. <strong>初始化配置</strong>：使用 `fspm` 工具验证并安装服务。

```bash
# 进入安装目录
cd /opt/kfs/install

# 验证配置
fspm validate

# 安装服务
fspm install
```

<strong>预期结果</strong>：
- `fspm validate` 输出 `Validation successful`。
- `fspm install` 输出服务注册成功信息，并在 `/etc/init.d/` 或 systemd 中生成服务脚本。

### 2.2 客户端安装

客户端安装步骤与服务端类似，需分别在源端和目标端服务器执行解压和安装操作。确保源端客户端能解析日志，目标端客户端能写入数据。

```bash
# 在目标端服务器执行
tar -zxvf kfs_install.tar.gz -C /opt/kfs/
cd /opt/kfs/install
fspm validate
fspm install
```

<strong>预期结果</strong>：目标端服务注册成功。

### 2.3 预期结果与验证

安装完成后，需复制 License 文件并启动服务。

```bash
# 复制 License 文件
cp license.dat /opt/kfs/install/

# 启动服务
replicator start
```

<strong>验证方法</strong>：
使用 `fsrepctl` 命令检查服务状态。

```bash
# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：
输出中包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 排查原因。

## 3. 配置步骤

KFS 的核心配置集中在 `flysync.ini` 文件中。配置需区分源端（Master）和目标端（Slave），并明确同步范围。

### 3.1 核心配置文件解析

`flysync.ini` 包含 `[defaults]`、`[mysql_master]`（源端示例）、`[kes_slave]`（目标端示例）等段。

<strong>关键参数说明</strong>：
- `rmi-port`：RMI 通信端口，默认为 <strong>11000</strong>。
- `kufl-port`：KUFL 中间文件端口，默认为 <strong>3112</strong>。
- `property=replicator.filter.replicate.do`：指定同步范围，如 `flysync.*` 表示同步 `flysync` 用户下的所有对象。

### 3.2 增量同步基础配置

以下为一个典型的异构同步配置示例（源端 MySQL，目标端 Kingbase）。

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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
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

<strong>⚠️ 警告</strong>：
- `replication-password` 需替换为实际密码。
- `property=replicator.filter.replicate.do` 控制同步对象范围，修改后需重启同步任务。
- `repl_auto_recovery_*` 参数为断点续传和自动恢复配置，默认值 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s` 为示例值，可根据实际环境调整。

### 3.3 端口与网络配置

确保防火墙开放以下端口：
- <strong>11000/11001</strong>：RMI/JMX 通信端口。
- <strong>3112</strong>：KUFL 中间文件传输端口。
- <strong>8089/8090/8091</strong>：管控平台、服务中心、比对服务端口（若启用可视化管控）。

<strong>验证方法</strong>：
在源端和目标端分别执行 `netstat -tlnp | grep <端口号>`，确认端口处于 `LISTEN` 状态。

## 4. 验证测试

配置完成后，需进行全面的验证测试，确保同步链路通畅且数据一致。

### 4.1 服务状态验证

再次检查服务状态，确保所有服务均为 `ONLINE`。

```bash
fsrepctl services
```

<strong>预期结果</strong>：
所有服务的 `state` 字段均为 `ONLINE`。

### 4.2 同步链路连通性测试

1. <strong>启动同步任务</strong>：
   在管控平台或通过命令行启动同步任务。

2. <strong>监控同步状态</strong>：
   观察 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围内。

<strong>预期结果</strong>：
- `appliedLastSeqno` 持续增加。
- <strong>最小同步延迟约 50ms</strong>，单源日增归档量极限 ≤5TB，同步进程对源系统的 CPU 占用率在 <strong>5% 以内</strong>。

3. <strong>断点续传测试</strong>：
   模拟服务重启或网络中断，观察服务恢复后是否能从断点继续同步，无需重新全量同步。

<strong>预期结果</strong>：
服务恢复后，同步任务自动从上次断点继续，`state` 恢复为 `ONLINE`。

## 5. 常见问题

### Q: KFS 默认使用的 RMI 和 KUFL 端口是多少？如果冲突如何修改？
A: 默认 RMI 端口为 <strong>11000</strong>，KUFL 端口为 <strong>3112</strong>。若冲突，需在 `flysync.ini` 中修改对应端口参数并重启服务。

### Q: 如何配置 KFS 以实现对特定表（如 flysync 用户下的表）的增量同步？
A: 在 `flysync.ini` 的 `[mysql_master]` 段中设置 `property=replicator.filter.replicate.do=flysync.*` 来指定同步范围。

### Q: 安装完成后，如何验证 KFS 是否成功解析了 Kingbase 的 xlogical 日志？
A: 通过可视化管控平台查看同步任务状态，检查“实时同步速度”和“延迟”指标是否正常，并确认源端 `xlogical` 日志解析线程是否活跃。

### Q: KFS 支持断点续传吗？在数据库主备切换后能自动恢复吗？
A: 支持。KFS 具备断点续传能力，在数据库重启、主备集群切换或同步软件故障后，支持自动恢复同步，无需重新全量同步。

### Q: 在标准硬件配置下，KFS 的性能表现如何？CPU 占用率大概多少？
A: 最小同步延迟约 <strong>50ms</strong>；单源日增归档量极限 ≤5TB；同步进程对源系统的 CPU 占用率通常控制在 <strong>5% 以内</strong>。

## 6. 最佳实践

### 💡 建议：性能调优
- 启用多线程并行解析和并行入库，提升大数据量下的同步效率。
- 配置小事务合并入库，减少目标端数据库的 I/O 压力。
- 启用数据传输压缩和 KUFL 中间文件压缩，降低网络带宽占用。

### 💡 建议：高可用运维
- 定期使用可视化管控平台查看同步记录审计，关注延迟 TOP10 和数据量变化趋势。
- 定期执行数据一致性比对修复，确保源端和目标端数据完全一致。
- 在 HA 集群部署中，确保至少半数节点在线，以保障选主机制正常运行。

<strong>⚠️ 警告</strong>：
- 修改配置前务必备份 `flysync.ini` 和 License 文件。
- 生产环境中，建议在低峰期进行配置变更和服务重启。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
