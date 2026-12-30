# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与运维指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导已采购 <strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师完成标准部署、基础配置及链路验证。KFS 是一款面向异构数据源实时同步的产品，不承载业务数据存储与查询，独立于数据库运行。本文档适用于异构数据库实时同步、[平滑迁移](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)及同城/异地灾备场景。

## 环境准备与前置检查

在开始部署前，请确保运行环境满足以下基础要求。KFS 对操作系统无特殊限制，推荐在 Linux 发行版（如 CentOS 7+ 或 Ubuntu 18.04+）上运行，并确保内核参数允许足够的文件描述符和内存映射。

<strong>关键前置检查清单：</strong>
1.  <strong>源端日志开启</strong>：源数据库必须开启归档日志（如 Oracle Archive Log、MySQL Binlog）以支持增量解析。
2.  <strong>网络连通性</strong>：确保 KFS 服务器与源端、目标端数据库之间的网络互通，特别是管理端口和数据传输端口。
3.  <strong>防火墙策略</strong>：放行默认端口。RMI 管理端口默认为 <strong>11000</strong>，KUFL 中间文件传输端口默认为 <strong>3112</strong>，HA 集群节点通信端口默认为 <strong>8081</strong>。

⚠️ <strong>警告</strong>：若使用自定义端口，请确保在 `flysync.ini` 中同步修改配置，并在防火墙中开放对应端口，否则会导致服务启动失败或心跳检测超时。

## 安装部署步骤

KFS 的安装采用标准命令行形态，无需复杂的依赖安装，主要依赖 JDK 运行环境。请按照以下步骤在目标服务器执行操作。

<strong>步骤 1：解压安装包</strong>
将安装包上传至服务器，并在安装用户（如 `kfs`）的 `$HOME` 目录下解压。

```bash
# 假设安装包名为 KingbaseFlySync.tar.gz
tar -zxvf KingbaseFlySync.tar.gz
```
<strong>预期结果</strong>：生成 `KFS_HOME` 目录（默认为解压后的目录），包含 `bin`、`conf`、`lib` 等子目录。

<strong>步骤 2：初始化配置</strong>
在安装用户 `$HOME` 下创建 `flysync.ini` 配置文件。这是 KFS 的核心配置文件，所有服务参数均在此定义。

```bash
# 创建配置文件
touch ~/flysync.ini
```

<strong>步骤 3：校验与安装</strong>
使用 `fspm` 工具进行配置校验和安装。注意 `fspm validate` 不带参数，仅校验当前目录下的 `flysync.ini`。

```bash
# 进入安装目录
cd <install-directory>

# 校验配置
./fspm validate

# 执行安装，此步骤会更新 profile-script
./fspm install
```
<strong>预期结果</strong>：校验通过无报错，安装成功后会在用户 `.bash_profile` 中自动注入 `KFS_HOME` 环境变量。

<strong>步骤 4：部署 License</strong>
将购买的 `license.dat` 文件复制到安装目录。

```bash
cp /path/to/license.dat <install-directory>/
```

<strong>步骤 5：启动服务</strong>
使用 `replicator` 命令启动同步服务。

```bash
# 启动同步服务
replicator start
```

## 核心配置详解

KFS 的配置集中在 `flysync.ini` 文件中。对于异构同步场景，需明确源端（Master）和目标端（Slave）的角色及连接信息。

### 1. 基础与 HA 配置
在高可用（HA）部署模式下，需配置集群模式及节点列表。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```
<strong>关键点</strong>：
- `rmi-port`：默认 <strong>11000</strong>，用于管理服务通信。
- `repl_ha_local_cluster_*`：定义目标端集群成员，端口示例为 <strong>8081</strong>。
- `repl_ha_master_cluster_*`：定义源端集群成员，端口示例为 <strong>8081</strong>。
- 注意：源端和目的端的集群列表不得混列，必须严格区分。

### 2. 数据源配置
以 MySQL 为源、KingbaseES 为目标为例，配置具体的连接参数。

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
# 过滤规则示例：仅同步 flysync 库下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001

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
<strong>关键点</strong>：
- `kufl-port`：默认 <strong>3112</strong>，用于中间文件传输。
- `replication-*`：填写源端数据库的实际 IP、端口、用户及密码。
- `property=replicator.filter.replicate.do`：控制同步范围，此处示例为同步 `flysync` 库下的所有表。

💡 <strong>建议</strong>：在配置 `replication-password` 时，建议使用特殊字符或定期轮换，避免明文硬编码带来的安全风险。

## 验证测试与状态监控

部署完成后，必须通过以下步骤验证服务状态及同步链路是否正常。

### 1. 服务状态验证
使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看所有服务状态
fsrepctl services

# 或检查特定服务状态
fsrepctl -service replicator status
```
<strong>预期结果</strong>：
- 输出中应包含 `state: ONLINE`。
- 若显示 `ERROR` 或 `OFFLINE`，请检查 `fsrepsvc.log` 或 `replicator-user.log` 日志文件排查错误。
- 注意：KFS 的状态标识为 `ONLINE/OFFLINE/ERROR`，而非 `running/active`。

### 2. 同步链路验证
在源端插入测试数据，观察目标端是否实时同步。

1.  在源端 MySQL 执行：`INSERT INTO flysync.test_table VALUES (1, 'test_data');`
2.  在目标端 KingbaseES 查询：`SELECT * FROM flysync.test_table;`
3.  <strong>预期结果</strong>：目标端应几乎实时（延迟 <50ms）出现该条记录。

### 3. 高可用验证（如启用 HA）
模拟主节点故障，验证备节点接管能力。
1.  停止主节点 KFS 服务：`replicator stop`
2.  观察备节点状态是否自动切换为 `ONLINE`。
3.  在主节点恢复后，验证是否支持断点续传，无需重新全量同步。

## 常见问题排查

### Q: 启动失败，提示端口占用？
<strong>A:</strong> 检查默认端口 11000 (RMI)、3112 (KUFL)、8081 (HA) 是否被其他进程占用。可使用 `netstat -tlnp | grep -E '11000|3112|8081'` 查看。若被占用，请修改 `flysync.ini` 中的端口配置或终止占用进程。

### Q: 源端数据库权限不足？
<strong>A:</strong> KFS 需要读取源端日志，请确保源端用户具备相应权限。例如 Oracle 需具备读取归档日志的权限，MySQL 需具备 `REPLICATION SLAVE` 权限。具体权限要求请参考各数据库官方文档。

### Q: 同步延迟高或 CPU 占用高？
<strong>A:</strong> 正常同步进程对源系统的 CPU 占用率应控制在 <strong>5% 以内</strong>。若占用过高，请检查是否开启了多线程并行解析/入库，或源端日志量过大。若延迟高，请检查网络带宽及目标端写入性能。

### Q: HA 集群节点通信失败？
<strong>A:</strong> 检查防火墙是否放行 HA 通信端口（默认示例端口 8081）。同时确认各节点时间同步（NTP）正常，时间差过大会导致心跳检测失败。

## 最佳实践

1.  <strong>资源隔离</strong>：建议在独立服务器或容器内运行 KFS，避免与源库争抢 CPU/IO 资源，确保同步稳定性。
2.  <strong>监控告警</strong>：结合 Prometheus/Grafana 监控 KFS 的同步延迟、队列深度及服务状态。重点关注 `appliedLatency` 指标。
3.  <strong>定期清理</strong>：KUFL 中间文件会占用磁盘空间，建议配置定期清理策略，避免磁盘写满导致同步中断。
4.  <strong>备份配置</strong>：定期备份 `flysync.ini` 及 `config.properties`（HA 模式下），确保在故障恢复时能快速重建同步链路。

💡 <strong>建议</strong>：对于大规模数据同步场景，建议利用 KFS 的[多线程并行解析与入库能力](https://www.kingbase.com.cn/news/details_584_21972.html)，并开启数据传输压缩，以最大化吞吐量并降低网络带宽压力。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
