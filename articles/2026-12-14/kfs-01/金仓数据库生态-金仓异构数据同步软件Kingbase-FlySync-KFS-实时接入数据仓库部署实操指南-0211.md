# 金仓数据库生态｜金仓异构数据同步软件Kingbase FlySync（KFS）实时接入数据仓库部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/02b87a20-b04a-43ed-9c6c-7f1a221e71ce.webp)

本文旨在为DBA和运维工程师提供一份<strong>“跟着做就能跑通”</strong>的实操指南。我们将以<strong>电科[金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>为核心工具，演示如何从异构源数据库（如Oracle、MySQL、PostgreSQL等）向数据仓库（如Greenplum、KingbaseES等）搭建实时同步链路。通过本指南，你将掌握KFS的安装、配置、验证及故障排查全流程，确保数据仓库能够以<strong>亚秒级</strong>延迟接收实时数据。

## 1. 操作目标与环境准备

### 1.1 操作目标
本指南的核心目标是完成从异构源端到目标数据仓库的实时同步链路搭建。KFS基于物理日志解析技术（CDC），支持断点续传和事务级数据完整性，非常适合数据集中共享、分析及容灾场景。

### 1.2 环境准备与前置检查
在开始安装前，请确保环境满足以下基础要求：

1.  <strong>操作系统</strong>：支持主流Linux发行版（如CentOS 7/8, Ubuntu 20.04等）。
2.  <strong>网络连通性</strong>：源端、目标端及KFS管控节点之间需保持低延迟互通。
3.  <strong>源端配置</strong>：
    *   <strong>Oracle</strong>：需开启归档日志（Archive Log）并补充日志（Supplemental Logging）。
    *   <strong>MySQL</strong>：需开启Binlog并设置`binlog_format=ROW`。
    *   <strong>PostgreSQL</strong>：需开启`wal_level=logical`并创建复制槽。
4.  <strong>目标端配置</strong>：确保目标数据仓库用户具有足够的写入权限。
5.  <strong>时间同步</strong>：所有节点必须配置NTP，确保时间误差在秒级以内，避免事务回放异常。

⚠️ <strong>警告</strong>：若源端日志保留策略过于激进，导致KFS解析所需的日志被提前清理，同步将中断且无法自动恢复。请务必配置合理的日志保留周期。

## 2. KFS安装部署实操

KFS采用服务端（Replicator）与管控平台分离的架构。以下以Linux环境为例，演示标准安装流程。

### 2.1 服务端安装
服务端负责日志捕获与数据投递，是同步链路的核心。

<strong>步骤1：解压安装包</strong>
将KFS安装包解压至指定目录，例如 `/opt/kfs`。

<strong>步骤2：初始化配置</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是KFS的核心配置，定义了源端、目标端及HA集群信息。

```ini
# 示例：flysync.ini 关键片段
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000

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

[kes_slave]
role=slave
master=DB_HOST
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

<strong>步骤3：执行安装与校验</strong>
使用 `fspm` 工具进行校验和安装。

```bash
# 校验配置文件语法
fspm validate

# 执行安装
fspm install
```

<strong>预期结果</strong>：安装完成后，`/opt/kfs/install` 目录下生成相应的服务脚本和日志目录。

<strong>验证方法</strong>：执行 `fspm status` 查看服务状态，或通过 `ps -ef | grep replicator` 确认进程存在。

### 2.2 管控平台启动
KFS提供统一的可视化管控平台，用于监控同步状态。

<strong>步骤1：启动管控服务</strong>
```bash
# 启动管控平台（默认端口8089）
# 启动服务中心（默认端口8090）
# 启动比对服务（默认端口8091）
```

<strong>步骤2：启动Replicator服务</strong>
```bash
replicator start
```

<strong>预期结果</strong>：服务进程启动，管控平台Web界面可访问。

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

## 3. 实时同步配置步骤

配置的核心在于定义数据流向、过滤规则及高可用拓扑。

### 3.1 关键配置解析
在 `flysync.ini` 中，需重点关注以下参数：

*   <strong>`datasource-type`</strong>：指定源端或目标端的数据库类型（如 `mysql`, `kingbase`, `oracle`）。
*   <strong>`property=replicator.filter.replicate.do`</strong>：定义同步的对象范围，例如 `flysync.*` 表示同步特定Schema下的所有表。
*   <strong>`repl_auto_recovery_max_attempts`</strong>：设置自动恢复尝试次数，默认建议值为30。
*   <strong>`repl_auto_recovery_delay_interval`</strong>：设置恢复间隔，默认建议值为60s。

⚠️ <strong>警告</strong>：修改关键配置前，务必备份 `flysync.ini`。若同步范围配置错误（如误同步系统表），可能导致目标数据仓库性能严重下降。

### 3.2 高可用（HA）拓扑配置
对于数据仓库场景，建议配置HA以保障服务连续性。HA至少需要2台机器加1个虚拟节点。

<strong>步骤1：配置HA集群信息</strong>
在 `flysync.ini` 的 `[defaults]` 段中配置HA集群列表。

```ini
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>步骤2：配置 `config.properties`</strong>
在HA包的 `conf` 目录下创建 `config.properties`，仅包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>预期结果</strong>：源端和目的端集群分别独立运行，虚拟节点（端口为-1）仅参与仲裁，不承载同步流量。

<strong>验证方法</strong>：启动服务后，通过管控平台查看HA拓扑图，确认主备节点状态为 `ONLINE`。

### 3.3 针对数据仓库的优化建议
虽然KFS支持多种异构数据源，但针对数据仓库的大批量写入场景，建议进行以下通用优化：

1.  <strong>批量提交大小</strong>：根据目标库性能调整 `batch_size`，避免单次提交过大导致锁表或内存溢出。
2.  <strong>网络带宽限制</strong>：在 `flysync.ini` 中配置 `network_bandwidth_limit`，防止同步流量挤占业务网络带宽。
3.  <strong>断点续传</strong>：确保 `enable_heterogeneous_master=true` 及恢复参数配置正确，以应对网络抖动。

💡 <strong>建议</strong>：在正式同步前，先进行小批量数据的<strong>全量+增量</strong>测试，验证延迟和一致性，再逐步扩大同步范围。

## 4. 验证测试与监控

### 4.1 安装成功验证
*   <strong>服务状态</strong>：执行 `fsrepctl services`，所有服务状态应为 `state: ONLINE`。
*   <strong>日志检查</strong>：查看 `/opt/kfs/install/logs/fsrepsvc.log`，确认无 `ERROR` 级别报错。

### 4.2 同步链路验证
<strong>步骤1：静态数据验证</strong>
在全量同步完成后，比对源端与目标端的记录数及关键字段一致性。

<strong>步骤2：实时性验证</strong>
1.  在源端插入一条带时间戳的测试数据。
2.  在目标端立即查询该数据。
3.  计算时间差。

<strong>预期结果</strong>：
*   普通版：<strong>亚秒级</strong>同步延迟。
*   企业版：最小数据同步延迟可达 <strong>50ms</strong>。

<strong>验证方法</strong>：
*   登录管控平台，查看“同步延迟”指标。
*   或通过脚本记录源端插入时间 `T1` 和目标端查询到数据的时间 `T2`，计算 `T2-T1`。

### 4.3 监控指标解读
管控平台提供以下关键指标：
*   <strong>同步速率</strong>：反映当前吞吐量，单位通常为 MB/s 或 rows/s。
*   <strong>拓扑状态</strong>：显示源端与目标端的连接状态及HA主备切换情况。
*   <strong>延迟时间</strong>：数据从源端捕获到目标端应用的时间差。
*   <strong>同步成功率</strong>：反映数据投递的稳定性，若低于100%需排查错误日志。

## 5. 常见问题与解决方案

### Q: KFS支持哪些版本的Oracle和MySQL作为源端？
A: KFS支持主流版本的Oracle (11g/12c/19c等) 和 MySQL (5.7/8.0等)。具体兼容性矩阵需参考最新官方文档，建议在生产环境使用前进行目标版本的兼容性测试。

### Q: 如何验证KFS是否实现了“亚秒级”同步？
A: 通过管控平台查看“同步延迟”指标，或在源端插入带时间戳的数据，在目标端查询并计算差值。企业版可承诺最小50ms延迟。

### Q: 同步过程中源端日志被清理了怎么办？
A: 如果启用了断点续传，KFS会尝试从最近的可用日志位点恢复。若日志完全缺失，需重新进行全量同步。建议配置源端日志保留策略，确保日志保留时间大于KFS最大可能中断时间。

### Q: KFS与KingbaseES (KES) 是什么关系？
A: KFS是异构数据同步软件，KES是数据库产品。KFS可以将数据从其他数据库同步到KES，也可以从KES同步到其他数据库，两者是独立产品，不可混淆。

### Q: 数据仓库同步时，如何保证数据一致性？
A: KFS支持事务级数据完整性，并提供数据一致性比对和修复功能。建议在同步完成后使用内置比对工具进行校验，或在 `flysync.ini` 中配置一致性检查任务。

## 6. 最佳实践

1.  <strong>架构设计</strong>：根据数据量选择拓扑结构。对于大规模数据仓库，建议使用<strong>级联</strong>或<strong>一对多</strong>拓扑，避免单点瓶颈。
2.  <strong>运维监控</strong>：定期清理KFS的无效日志文件，监控磁盘空间。建议配置监控告警，当同步延迟超过阈值（如10秒）或成功率低于99%时触发告警。
3.  <strong>性能调优</strong>：针对大数据量场景（如日增TB级），建议分批次同步，或增加并行通道（Extract/Pump并发数）。
4.  <strong>安全加固</strong>：生产环境中，建议修改KFS管控平台的默认端口（8089/8090/8091），并启用HTTPS访问，确保管理流量加密。

通过以上步骤，您已成功搭建起基于KFS的实时数据仓库接入链路。在实际运维中，请持续关注监控指标，并根据业务负载动态调整同步参数，以确保数据仓库的稳定性和实时性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
