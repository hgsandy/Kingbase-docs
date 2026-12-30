# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置指南：环境准备

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/67ba3a82-b5c5-4fc2-a75f-353fb2459a24.webp)

本文档旨在为 DBA 和运维工程师提供电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）的标准部署与配置指南。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专注于异构数据平台间的实时同步、增量同步、断点续传及数据一致性校验。通过本指南，您将掌握[从环境准备](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)、安装部署、参数配置到链路验证的全流程操作，确保同步链路稳定运行。

## 1. 操作目标

本指南适用于已采购 KFS 的运维团队。核心目标是完成 KFS 服务的安装、基础网络与端口配置、同步链路建立及连通性验证。

### 1.1 适用场景
KFS 主要面向以下场景：
- <strong>异构数据同步</strong>：实现多种主流数据库及数据源间的实时或增量数据流转。
- <strong>容灾与共享</strong>：支持同城/异地容灾场景下的数据同步，以及数据集中共享场景。
- <strong>平滑升级与迁移</strong>：在应用上云或数据库版本升级过程中，保障数据一致性并实现平滑过渡。

### 1.2 目标读者与环境假设
- <strong>读者</strong>：具备 Linux 基础操作能力、熟悉主流关系型数据库基本配置的 DBA 或运维工程师。
- <strong>环境假设</strong>：
  - 操作系统：主流 Linux 发行版（如 CentOS 7+、RedHat 8+、Ubuntu 18.04+）。
  - 网络：源端数据库、目标端数据库与 KFS 部署节点之间网络互通，所需端口已开放。
  - 权限：执行安装的用户具备 sudo 权限或 root 权限，且对安装目录有读写权限。

## 2. 环境准备

在开始安装前，请确保满足以下环境与前置条件。

### 2.1 系统与环境要求
- <strong>JDK 环境</strong>：KFS 基于 Java 开发，需安装 JDK 8 或更高版本。执行 `java -version` 确认版本。
- <strong>磁盘空间</strong>：确保安装目录及数据目录有足够空间。建议预留至少 10GB 用于软件安装及初期日志存储。
- <strong>资源占用预期</strong>：正常同步状态下，KFS 同步进程对源系统的 CPU 占用率通常控制在 <strong>5% 以内</strong>，对业务系统影响极小。

### 2.2 前置检查清单
1. <strong>端口检查</strong>：确认以下默认端口未被占用：
   - <strong>RMI 端口</strong>：默认 <strong>11000</strong>（用于服务间通信，可在配置中自定义）。
   - <strong>KUFL 端口</strong>：默认 <strong>3112</strong>（用于日志解析与传输，可在配置中自定义）。
   - <strong>管控平台端口</strong>：默认 <strong>8089</strong>（Web 管理界面）。
   - <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
   - <strong>比对服务端口</strong>：默认 <strong>8091</strong>。
2. <strong>数据库权限</strong>：
   - 源端：需具备读取数据库日志（如 binlog、redo log）的权限，以及创建同步专用用户（如 `sync_user`）的权限。
   - 目标端：需具备目标库的读写权限，以及创建/修改同步目标表的权限。
3. <strong>网络连通性</strong>：确保 KFS 节点能 ping 通源端和目标端数据库 IP。

## 3. 安装部署

### 3.1 安装包获取与解压
将 KFS 安装包上传至目标服务器，并在安装用户（如 `kfs`）的 `$HOME` 目录下进行解压。

```bash
# 示例：解压安装包
tar -zxvf Kingbase_FlySync_Linux_x64.tar.gz -C /opt/kfs/
```

### 3.2 初始化与启动服务
1. <strong>编写配置文件</strong>：在安装目录下的 `flysync.ini` 中配置基础参数。
   ⚠️ <strong>警告</strong>：配置文件中的 `install-directory` 必须与实际解压路径一致。
2. <strong>校验配置</strong>：执行 `fspm validate` 命令检查配置合法性。
   ```bash
   cd <安装包解压目录>/tools
   ./fspm validate
   ```
   预期结果：输出 `Validation passed` 或类似成功提示，无错误信息。
3. <strong>安装服务</strong>：执行安装命令。
   ```bash
   ./fspm install
   ```
4. <strong>部署 License</strong>：将获取的 `license.dat` 文件复制到安装目录。
   ```bash
   cp license.dat /opt/kfs/install/
   ```
5. <strong>启动服务</strong>：
   ```bash
   ./replicator start
   ```

### 3.3 验证服务启动状态
启动后，检查服务状态。

```bash
./fsrepctl services
```
预期结果：
- 看到 `state: ONLINE` 表示服务正常运行。
- 若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

💡 <strong>建议</strong>：不要使用 `running` 或 `active` 等通用状态词，KFS 官方状态标识为 `ONLINE`、`OFFLINE` 或 `ERROR`。

## 4. 配置步骤

KFS 的核心配置集中在 `flysync.ini` 文件中。

### 4.1 核心配置文件解析
在 `flysync.ini` 的 `[defaults]` 段中，关键参数如下：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 其他HA参数...
```

- <strong>rmi-port</strong>：默认 11000。若端口冲突，可自定义（如 11003）。
- <strong>repl_ha_cluster_mode</strong>：是否启用高可用模式。

### 4.2 源端与目标端连接配置
在 `flysync.ini` 中分别定义源端（master）和目标端（slave）的连接信息。

<strong>源端配置示例（MySQL）：</strong>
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
datasource-mysql-conf=/etc/my.cnf
```

<strong>目标端配置示例（KingbaseES）：</strong>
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

### 4.3 同步任务与过滤规则配置
通过 `property` 参数控制同步范围。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围由 `replicator.filter.replicate.do` 控制。

### 4.4 高可用与自动恢复参数配置
配置自动重连与恢复参数，确保网络抖动或数据库重启后的自愈能力。

```ini
# 自动重连配置
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

- <strong>repl_auto_recovery_max_attempts</strong>：默认 30 次。
- <strong>repl_auto_recovery_delay_interval</strong>：默认 60 秒。
- <strong>repl_auto_recovery_reset_interval</strong>：默认 300 秒。

💡 <strong>建议</strong>：这些参数确保了在同步软件故障或数据库重启后，KFS 能自动尝试恢复，保证数据不丢失。

## 5. 验证测试

### 5.1 管控平台登录与基础监控
访问管控平台（默认端口 8089），登录后可查看：
- <strong>实时同步速度</strong>：条数/分钟。
- <strong>实时延迟时间</strong>：应接近 <strong>50ms</strong>。
- <strong>同步成功率</strong>：应接近 100%。
- <strong>数据量变化趋势</strong>：查看历史/今日累计同步量。

### 5.2 同步链路连通性测试
在管控平台创建同步任务后，观察日志。

```bash
tail -f /opt/kfs/install/logs/replicator-user.log
```
预期结果：看到类似 `Sync started` 或 `Applied seqno: XXXX` 的输出，且 `appliedLastSeqno` 持续增长。

### 5.3 数据一致性验证
KFS 支持数据一致性比对和修复。在同步稳定后，可执行一致性校验任务。
- 支持分区子表校验、大表分片校验。
- 支持针对逻辑增删改标记的数据进行一致性校验和修复。

## 6. 常见问题

### Q: KFS 部署时默认的 RMI 和 KUFL 端口是多少？如果被占用如何修改？
A: 默认 RMI 端口为 <strong>11000</strong>，KUFL 端口为 <strong>3112</strong>。可在 `flysync.ini` 配置文件中自定义，例如将 `rmi-port` 改为 11003，`kufl-port` 改为 4754。

### Q: KFS 支持哪些数据库作为源端和目标端？
A: 支持广泛，包括多种主流数据库及数据源，如 KingbaseES (V9)、Oracle (10g-19c RAC/ADG)、MySQL (5.7/8.0)、国产数据库、DB2、PostgreSQL、SQL Server 等。

### Q: 如何验证 KFS 同步任务是否正常运行？
A: 登录可视化管控平台，查看“实时同步速度”、“实时延迟时间”及“同步成功率”。正常状态下，延迟应接近 50ms，成功率应接近 100%。同时可通过 `fsrepctl services` 查看 `state: ONLINE`。

### Q: 同步过程中网络中断或数据库重启，数据会丢失吗？
A: 不会。KFS 支持断点续传和自动恢复。在数据库重启、主备切换或软件故障恢复后，同步进程会自动从断点继续，保证数据不丢失。

### Q: KFS 的性能极限是多少？对源库 CPU 有影响吗？
A: 极限同步性能为单个数据源日增归档量 <strong>≤5TB</strong>，最小延迟 <strong>50ms</strong>。同步进程对源系统的 CPU 占用率通常控制在 <strong>5% 以内</strong>，影响极小。

## 7. 最佳实践

### 7.1 性能调优建议
- <strong>并行处理</strong>：启用多处理器、多线程并行解析和并行入库，提升吞吐量。
- <strong>压缩传输</strong>：启用 KUFL 中间文件存储/数据传输压缩，减少网络带宽占用。
- <strong>小事务合并</strong>：配置小事务合并入库，减少目标端写入压力。

### 7.2 运维监控与备份策略
- <strong>定期校验</strong>：建议定期执行数据一致性比对，发现不一致及时修复。
- <strong>日志监控</strong>：定期检查 `fsrepsvc.log` 和 `failure_record_file.log`，关注错误信息。
- <strong>资源监控</strong>：监控源端 CPU 占用率，确保不超过 5% 的阈值，避免影响业务。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
