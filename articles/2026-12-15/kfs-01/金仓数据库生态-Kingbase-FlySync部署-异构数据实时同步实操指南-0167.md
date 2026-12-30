# 金仓数据库生态｜Kingbase FlySync部署：异构数据实时同步实操指南

本文档旨在为运维工程师提供电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/news/details_584_22155.html)（简称KFS）的标准部署与配置指南。KFS是一款基于物理日志解析技术的[异构数据同步产品](https://www.kingbase.com.cn/product/details_552_584.html)，支持实时同步、断点续传及数据一致性比对修复。通过本指南，您将完成从环境准备、组件安装到同步链路验证的全流程操作，确保数据在异构数据库间安全、高效流转。

## 1. 环境准备

在开始安装前，需确认运行环境符合KFS的兼容性要求。KFS支持多种主流操作系统，包括中标麒麟、银河麒麟及其他Linux发行版。在硬件架构方面，KFS兼容X86、龙芯、飞腾、鲲鹏等多种CPU架构，能够适应不同的基础设施环境。

需提前检查目标服务器的磁盘空间，确保安装目录及数据目录有足够的剩余空间。同时，需确认网络端口连通性。根据KFS的组件架构，需开放以下端口：RMI/JMX通信端口（11000/11001）、[KUFL中间件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)端口（3112/3113）、管控平台端口（8089）、服务中心端口（8090）及比对服务端口（8091）。<strong>请务必确保源端与目标端数据库端口及KFS组件端口之间网络互通，否则会导致同步链路建立失败。</strong>

## 2. 安装部署

KFS包含四个核心组件：服务中心（Manager）、管控平台（Console）、比对服务（Compare）和同步程序（Replicator）。支持图形化安装程序（Linux/Windows）和手动部署包两种方式。以下以Linux环境下手动部署为例，展示标准安装链路。

### 2.1 解压与初始化

首先，将安装包解压至目标目录。在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是KFS的核心配置，需定义安装路径、HA集群信息及源/目标端连接参数。

```ini
# flysync.ini 示例片段
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 注意：HA配置需根据实际拓扑填写，此处仅为结构示例
```

### 2.2 校验与安装

使用 `fspm` 工具进行配置校验和安装。`fspm validate` 命令用于检查 `flysync.ini` 语法是否正确，不带任何参数执行。校验通过后，执行安装命令。

```bash
# 校验配置
fspm validate

# 执行安装
fspm install
```

⚠️ <strong>警告</strong>：安装过程中会更新用户环境变量，请确保当前会话已加载 `profile-script` 指定的脚本（如 `~/.bash_profile`），否则后续命令可能无法识别。

### 2.3 启动服务

安装完成后，将 `license.dat` 复制到安装目录的指定位置。随后启动同步程序。

```bash
# 启动同步程序
replicator start
```

<strong>预期结果</strong>：所有组件进程正常启动，无报错日志。
<strong>验证方法</strong>：执行 `ps -ef | grep flysync` 或查看安装目录下的 `fsrepsvc.log`，确认各进程状态正常。

## 3. 配置步骤

KFS支持一对一、一对多、多对一及级联等多种同步拓扑结构。配置的核心在于 `flysync.ini` 中的源端与目标端定义，以及同步范围过滤。

### 3.1 源端与目标端配置

在 `flysync.ini` 中，需分别定义源端（Master）和目标端（Slave）的连接信息。以MySQL源端同步至KingbaseES目标端为例：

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
# 同步范围过滤：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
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

<strong>关键配置说明</strong>：
- `property=replicator.filter.replicate.do`：用于指定同步范围。例如 `flysync.*` 表示同步该库下所有表的DML操作。
- `repl_auto_recovery_*`：恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。这些是官方默认值，若需调整请根据实际网络状况修改。

### 3.2 HA集群配置（可选）

若部署高可用集群，需在 `config.properties` 中配置集群信息。`config.properties` 仅存放 `dataPath`、`groupId`、`nodeId` 和 `nodeLists` 四个键。

```properties
# config.properties 示例
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：HA集群至少需要2台机器加1个虚拟节点。虚拟节点的端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步任务。<strong>严禁将源端和目标端机器混入同一个 `local` 列表</strong>，目标端集群成员应放入 `repl_ha_local_cluster_server_lists`，源端集群成员放入 `repl_ha_master_cluster_server_lists`。

## 4. 验证测试

配置完成后，需通过以下步骤验证同步链路是否打通及数据一致性。

### 4.1 服务状态验证

使用 `fsrepctl` 工具检查服务状态。

```bash
# 查看所有服务状态
fsrepctl services

# 或检查特定服务
fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：服务状态应显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log` 或 `failure_record_file.log`。

### 4.2 同步链路验证

启动同步任务后，观察同步延迟和数据流转量。KFS企业版支持最小数据同步延迟50ms（具体性能取决于测试环境配置，如硬件、网络带宽及数据源类型）。

```bash
# 等待服务进入ONLINE状态，最多等待60秒
fsrepctl wait -state ONLINE -limit 60
```

<strong>验证方法</strong>：通过管控平台（Console）查看同步延迟指标及 `appliedLastSeqno` 的增长情况。同时，可通过比对服务（Compare）进行数据一致性校验，确保源端与目标端数据一致。

## 5. 常见问题

### Q: 服务启动失败如何处理？
A: 首先检查 `flysync.ini` 配置是否正确，特别是端口是否被占用。其次查看 `fsrepsvc.log` 获取详细错误信息。确保 `license.dat` 已正确放置且未过期。

### Q: 同步中断后如何断点续传？
A: KFS支持高容错机制。当同步软件故障、数据库重启或主备集群切换后，重启同步程序即可自动从断点处继续传输，无需从头开始。

### Q: 如何查看同步延迟和吞吐量？
A: 登录管控平台（Console），在同步任务监控页面可查看实时延迟、吞吐量及 `appliedLatency`。也可通过 `fsrepctl` 命令查看序列号增长情况。

### Q: 异构数据库驱动缺失怎么办？
A: 确保安装目录下 `lib` 文件夹中包含对应数据库的JDBC驱动。若为自定义数据库，需手动将驱动JAR包放入指定目录并重启服务。

### Q: 配置文件修改后如何生效？
A: 修改 `flysync.ini` 后，需重启同步程序（`replicator restart`）使配置生效。修改HA配置后，需重启相关集群服务。

## 6. 最佳实践

### 💡 建议：优化同步性能
在生产环境中，建议启用多线程并行解析和入库功能，以充分利用服务器资源。同时，开启数据传输压缩和KUFL中间文件存储/传输压缩，可显著降低网络带宽占用。<strong>KFS同步进程对源系统CPU占用率通常控制在5%以内</strong>，若发现CPU占用过高，可检查是否开启了不必要的详细日志或调整并行线程数。

### 💡 建议：资源配额管理
对于多租户或资源受限环境，建议配置资源配额，限制单个同步任务的CPU和内存使用，避免影响源端数据库性能。通过管控平台可实时监控各任务资源使用情况，动态调整。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
