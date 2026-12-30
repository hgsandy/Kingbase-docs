# 金仓数据库生态｜Kingbase FlySync 异构数据同步软件：异地容灾与实时同步部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/6e839f82-b09c-4d30-9950-a5e08de312dd.webp)

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师，在异地容灾或数据迁移场景下，完成 KFS 的安装、配置及验证。KFS 是一款面向异构数据平台间实现实时、增量数据同步的工具类产品，支持物理日志解析技术，具备断点续传、数据一致性比对修复及多种部署方式。在异地网络环境下，建议采用分离部署模式以确保同步链路的稳定性。

## 1. 环境准备与前置检查

在开始部署前，需确认目标环境的操作系统、硬件平台及网络状况。KFS 支持多种主流操作系统（如中标麒麟、银河麒麟、其他 Linux 发行版）及硬件平台（X86、龙芯、飞腾、鲲鹏）。

### 系统与环境要求
- <strong>操作系统</strong>：确保源端和目标端数据库服务器运行在受支持的 Linux 发行版或国产操作系统上。
- <strong>网络连通性</strong>：异地同步对网络延迟和带宽有一定要求。建议评估源库与目标库之间的网络延迟，确保在可接受范围内。若网络波动较大，后续配置中需启用传输压缩功能。
- <strong>数据库前置条件</strong>：
    - <strong>源数据库</strong>：需开启物理日志或归档模式（如 MySQL 的 redolog、Oracle 的 Archive Log），以便 KFS 进行日志解析。
    - <strong>目标数据库</strong>：需创建专用的同步用户，并赋予相应的写入权限。

> 💡 <strong>建议</strong>：具体兼容性建议查阅对应版本的官方安装手册或联系厂商确认，确保源库与目标库版本在 KFS 支持的异构数据源列表中。

## 2. 安装部署流程

KFS 支持集中部署（KFS 与数据库在同一机器）和分离部署。在异地同步场景中，为了降低对源库和目标库业务性能的影响，<strong>推荐采用分离部署模式</strong>，即 KFS 服务独立部署在中间节点或专用服务器上。

### 步骤 1：解压安装包
在安装用户 `$HOME` 目录下解压 KFS 安装包。

```bash
# 示例：解压安装包至指定目录
tar -zxvf KingbaseFlySync-<version>.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：目录结构生成，包含 `bin`、`conf`、`lib` 等目录。

### 步骤 2：初始化环境配置
KFS 不依赖 `KFS_HOME` 等环境变量，而是通过 `flysync.ini` 配置文件进行初始化。

1. 在安装用户 `$HOME` 下创建或编辑 `flysync.ini` 文件。
2. 配置基本安装路径及 RMI 端口。

```ini
# flysync.ini 示例片段
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

<strong>预期结果</strong>：配置文件写入成功，路径指向正确的安装目录。

### 步骤 3：验证与安装
使用 `fspm` 工具进行配置校验和安装。

```bash
# 1. 校验配置
fspm validate

# 2. 执行安装
fspm install
```

<strong>预期结果</strong>：校验无报错，安装程序完成基础环境初始化。

### 步骤 4：部署 License
将 `license.dat` 文件复制到 KFS 的安装目录下。

```bash
cp license.dat /opt/kfs/install/
```

<strong>预期结果</strong>：License 文件存在于安装目录，后续启动服务时将被读取。

## 3. 同步链路配置

KFS 的核心能力在于基于物理日志解析的实时同步。配置主要分为源端捕获（Extractor）和目标端应用（Replicator）两部分。以下以 <strong>MySQL 源端</strong> 同步至 <strong>KingbaseES 目标端</strong> 为例。

### 步骤 1：配置源端捕获进程
在 `flysync.ini` 中定义源端服务，配置日志解析参数。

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
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键参数说明</strong>：
- `datasource-type`：指定源库类型。
- `replication-user/password`：用于读取物理日志的数据库账号。
- `repl_auto_recovery_*`：故障自动恢复参数，默认值分别为 30 次、60秒、300秒。

### 步骤 2：配置目标端应用进程
定义目标端服务，指向目标数据库。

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

<strong>预期结果</strong>：源端与目标端配置完成，KUFL 端口（如 3112/3113）已预留。

### 步骤 3：配置高可用（HA）拓扑
若需部署高可用集群，需在 `flysync.ini` 和 HA 包的 `conf/config.properties` 中分别配置。

1. <strong>flysync.ini 配置</strong>：
   目标端集群配置 `repl_ha_local_cluster_*`，源端集群配置 `repl_ha_master_cluster_*`。

   ```ini
   repl_ha_cluster_mode=true
   repl_ha_local_cluster_group_id=kfsha_target
   repl_ha_local_cluster_server_lists=DB_HOST:8081::100
   repl_ha_local_cluster_node_id=DB_HOST:8081::100
   repl_ha_master_cluster_group_id=kfsha_source
   repl_ha_master_cluster_server_lists=DB_HOST:8081::100
   ```

2. <strong>config.properties 配置</strong>（位于 HA 包 conf 目录）：
   仅包含 `dataPath`、`groupId`、`nodeId`、`nodeLists` 四个键。

   ```properties
   dataPath=../data
   groupId=kfsha_target
   nodeId=DB_HOST:8081::100
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
   ```

<strong>⚠️ 警告</strong>：
- `nodeId` 和 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致。
- 目标端 `local` 列表放目标集群成员，`master` 列表放源集群成员，<strong>两者不得混列</strong>。
- HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点。虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
- 未达到半数节点在线时，HA 不会进行选主切换。

## 4. 启动与验证测试

### 步骤 1：启动同步服务
使用 `replicator` 命令启动服务。

```bash
replicator start
```

<strong>预期结果</strong>：服务启动，无报错信息。

### 步骤 2：检查服务状态
使用 `fsrepctl` 命令检查服务状态。

```bash
fsrepctl services
# 或检查特定服务状态
fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：
- 服务状态显示为 `state: ONLINE`。
- 日志文件 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log` 中无 ERROR 级别日志。
- <strong>注意</strong>：状态值应为 `ONLINE` / `OFFLINE` / `ERROR`，不得使用 `running` 或 `active` 等非标准表述。

### 步骤 3：验证同步延迟与进度
KFS 企业版支持最小数据同步延迟 <strong>50ms</strong>。

1. 观察 `appliedLastSeqno` 是否持续增长。
2. 监控 `appliedLatency` 指标。

```bash
# 等待服务达到 ONLINE 状态，超时时间设为 60 秒
fsrepctl wait -state ONLINE -limit 60
```

<strong>预期结果</strong>：服务在 60 秒内达到 `ONLINE` 状态，且日志中显示同步延迟接近基准线。

### 步骤 4：数据一致性校验
KFS 支持数据一致性比对和修复功能。在同步稳定后，可执行一致性校验任务。

<strong>预期结果</strong>：比对任务完成，结果显示“一致”或自动修复差异数据。

## 5. 常见问题

### Q：同步进程启动失败，提示连接被拒绝？
A：请检查源库或目标库的防火墙是否放行了数据库端口（如 3306、54321）及 KFS 的 KUFL 端口（默认 3112/3113）和 RMI 端口（默认 11000）。同时确认 `flysync.ini` 中的 `replication-host` 和 `replication-port` 配置正确。

### Q：异地网络波动导致同步中断，如何恢复？
A：KFS 支持断点续传。当网络恢复后，同步进程会自动从上次中断的日志位置继续解析。若涉及主备切换，KFS 也支持在集群切换后自动恢复同步。可通过 `fsrepctl status` 确认状态是否自动恢复为 `ONLINE`。

### Q：同步过程中出现数据不一致，KFS 提供哪些修复手段？
A：KFS 内置数据一致性比对和修复功能。可在控制台或命令行触发一致性校验任务，系统会自动检测源端与目标端的差异，并根据配置策略进行修复。

### Q：如何查看当前同步的 LSN 或日志位置？
A：通过查看 `replicator-user.log` 或执行 `fsrepctl status` 命令，可以获取当前应用的序列号（Seqno）和延迟时间（Latency）。

### Q：CPU 占用率超过 5% 阈值，如何优化？
A：KFS 设计目标是将同步进程对源系统 CPU 占用率控制在 <strong>5% 以内</strong>。若超过阈值，建议检查是否开启了过多解析线程，或启用小事务合并入库、数据传输压缩等高级特性以降低资源消耗。

## 6. 最佳实践

- <strong>网络优化</strong>：在异地同步场景中，建议在配置中启用 <strong>KUFL 中间文件存储/传输压缩</strong>，以减少带宽占用，提高传输效率。
- <strong>资源配额</strong>：根据源库的性能瓶颈，合理设置解析线程数。避免单线程解析大事务，可启用 <strong>大事务分片同步</strong> 和 <strong>多线程并行解析</strong>。
- <strong>监控告警</strong>：配置对 `appliedLatency` 和队列长度的监控告警。建议将延迟阈值设定在 50ms 附近，以便及时发现网络或性能问题。
- <strong>定期维护</strong>：定期清理过期的 KUFL 中间文件，防止磁盘空间耗尽。具体清理策略可根据业务容忍度配置。

> 💡 <strong>建议</strong>：具体版本兼容性、默认端口（如管控平台 8089、服务中心 8090、比对服务 8091）及授权模式，建议查阅对应版本的官方安装手册或联系厂商确认。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
