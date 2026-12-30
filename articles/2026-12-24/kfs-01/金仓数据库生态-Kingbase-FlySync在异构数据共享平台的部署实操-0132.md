# 金仓数据库生态｜Kingbase FlySync在异构数据共享平台的部署实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f4b8e970-bdb4-43f8-8172-06a30f2abc53.webp)

本文档旨在指导运维工程师在构建数据共享交换平台时，快速搭建并跑通基于[金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的同步链路。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过解析物理日志实现异构数据平台间的实时、增量数据同步。本文覆盖从环境准备、组件安装、链路配置到一致性验证的全流程操作，确保数据流转过程中状态可监控、数据不丢失且一致性可保障。

## 1. 操作目标与适用环境

### 1.1 本文档目标
本指南的核心目标是帮助DBA和运维工程师在异构数据源（如Oracle、MySQL、SQL Server等）与目标数据库（如KingbaseES）之间建立稳定的数据同步通道。通过标准化的部署步骤，实现亚秒级的数据延迟同步，满足同城/异地容灾、数据库平滑升级替换以及数据集中共享与分发等场景需求。

### 1.2 适用场景与架构定位
KFS适用于多种业务场景，包括数据库负载均衡、应用上云迁移及数据分析平台建设。在数据共享交换平台架构中，KFS作为中间同步层，解耦源端与目标端，支持一对一、一对多、多对一及级联等多种拓扑结构。它通过提供统一的可视化管控平台，实现对同步任务的全生命周期管理。

### 1.3 支持的环境与组件说明
KFS支持集中部署（KFS与数据库同机）和分离部署（KFS与数据库异机）。主要组件包括：
- <strong>服务中心（Manager）</strong>：负责集群管理、任务调度及配置下发。
- <strong>管控平台（Console）</strong>：提供Web可视化界面，用于监控同步状态及配置管理。
- <strong>比对服务（Compare）</strong>：负责源端与目标端的数据一致性比对及修复。
- <strong>同步程序（Replicator）</strong>：核心执行组件，负责数据的抽取、转换与加载。

支持操作系统包括中标麒麟、银河麒麟、其他Linux版本及Windows；支持X86、龙芯、飞腾、鲲鹏等硬件体系结构。

## 2. 环境准备与前置检查

### 2.1 系统资源与依赖要求
在部署前，请确保服务器满足基本资源要求。对于增量同步场景，在1C2G配置下，系统可处理约文档给出的吞吐口径B/天的数据量；对于全量搬迁场景，对外标准性能指标为200GB/小时。请注意，具体性能表现受网络带宽、磁盘IO及源端数据库负载影响，建议在实际生产环境中进行压测确认。

### 2.2 源端数据库前置配置（关键）
不同源端数据库需开启特定日志模式以支持KFS解析：
- <strong>Oracle</strong>：需开启Archive Log模式，并设置`FORCE LOGGING`。确保`UNDO_RETENTION`足够大以保留KFS抽取所需的归档日志。
- <strong>MySQL</strong>：需开启`binlog`，模式设置为`ROW`或`MIXED`，并设置`binlog_format=ROW`。
- <strong>KingbaseES</strong>：需开启WAL日志，确保`wal_level`设置为`logical`或`replica`（视版本而定）。

⚠️ <strong>警告</strong>：修改源端数据库日志配置可能导致数据库重启或性能波动，请在维护窗口期操作，并提前备份配置文件。

### 2.3 网络与防火墙检查清单
确保KFS各组件间及KFS与源/目标数据库间的网络互通。需开放以下默认端口（若使用自定义端口，请相应调整）：
- <strong>管控平台</strong>：8089
- <strong>服务中心</strong>：8090
- <strong>比对服务</strong>：8091
- <strong>RMI/JMX通信</strong>：11000/11001
- <strong>KUFL通信</strong>：3112（示例值，具体依配置而定）

## 3. 安装部署指南

### 3.1 安装包获取与解压
从官方渠道获取Kingbase FlySync安装包。在安装用户（如`kfs`）的`$HOME`目录下解压安装包。解压后，目录结构应包含`bin`、`conf`、`lib`等标准子目录。

### 3.2 服务中心（Manager）部署
服务中心是KFS集群的大脑。解压后，进入安装目录，执行初始化脚本。若采用分离部署，需确保Manager所在节点能访问所有Replicator节点。

### 3.3 管控平台（Console）部署
管控平台依赖服务中心运行。部署时，需配置`console`指向`manager`的地址。启动后，通过浏览器访问管控平台地址（默认端口8089）进行登录。

### 3.4 同步服务（Replicator）部署
Replicator是实际执行数据同步的组件。在每个需要同步的源端或目标端节点上安装Replicator。安装过程中，需指定`install-directory`，并确保该目录下有写入`license.dat`的权限。

## 4. 配置步骤与链路搭建

### 4.1 全局参数配置
在安装用户`$HOME`目录下创建`flysync.ini`文件。该文件是KFS的核心配置文件，包含全局参数及各个服务段的配置。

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

### 4.2 源端抽取器（Extract）配置
在`flysync.ini`中定义源端数据库连接信息。以MySQL为例：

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```
<strong>注意</strong>：`replication-password`需替换为实际密码。`property=replicator.filter.replicate.do`用于控制同步对象范围，此处示例为同步`flysync`库下的所有表。

### 4.3 目标端复制器（Replicator）配置
定义目标端数据库连接信息。以KingbaseES为例：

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

### 4.4 数据一致性比对服务配置
比对服务用于校验源端与目标端数据的一致性。在管控平台中配置比对任务时，需指定源端和目标端的连接信息及比对范围。KFS支持全量比对和增量比对，建议在业务低峰期执行全量比对，业务运行期间执行增量比对。

## 5. 验证测试与链路监控

### 5.1 服务状态验证
安装完成后，需验证各组件状态。使用`fspm validate`校验`flysync.ini`配置的正确性，不带任何参数执行：
```bash
fspm validate
```
若无报错，则配置语法正确。随后执行安装命令：
```bash
fspm install
```
将`license.dat`复制到`install-directory`后，启动Replicator：
```bash
replicator start
```
使用`fsrepctl`检查服务状态，预期结果应为`state: ONLINE`：
```bash
fsrepctl services
# 或
fsrepctl -service replicator status
```

### 5.2 同步链路连通性测试
在管控平台中创建同步任务，启动后观察日志文件`fsrepsvc.log`和`replicator-user.log`。若同步正常，`appliedLastSeqno`应持续增长，`appliedLatency`保持在较低水平。

### 5.3 数据一致性验证方法
执行比对任务，KFS将输出源端与目标端的数据差异报告。若发现不一致，可启用修复功能进行自动修复。<strong>数据一致性可保障</strong>是KFS的核心能力之一，确保在同步过程中数据不丢失、不重复。

## 6. 常见问题与解决方案

### 6.1 源端日志开启失败
<strong>Q</strong>: 启动抽取器时报错，提示无法读取日志。
<strong>A</strong>: 检查源端数据库是否开启了必要的日志模式（如Oracle的Archive Log，MySQL的Binlog）。确保日志保留时间足够长，避免KFS抽取时日志被清理。

### 6.2 同步链路断开与断点续传
<strong>Q</strong>: 网络中断后，KFS是否支持断点续传？
<strong>A</strong>: 支持。KFS具备高容错能力，网络恢复后，Replicator会自动从断点处继续同步，无需重新全量初始化。

### 6.3 权限不足导致的同步失败
<strong>Q</strong>: 同步任务启动失败，日志提示权限错误。
<strong>A</strong>: 检查`replication-user`是否具有读取源端日志及写入目标端数据的权限。确保目标端表结构已预先创建，或KFS具备自动建表权限。

### 6.4 管控平台无法连接服务中心
<strong>Q</strong>: 管控平台页面显示服务中心连接失败。
<strong>A</strong>: 检查服务中心（Manager）是否正常运行，端口8090是否开放。确认`flysync.ini`中`manager`地址配置正确。

### 6.5 异构类型转换错误
<strong>Q</strong>: 同步过程中出现数据类型转换错误。
<strong>A</strong>: 检查源端与目标端的数据类型映射。KFS支持丰富的异构数据源，但部分特殊类型可能需要手动配置转换规则。

## 7. 最佳实践建议

### 7.1 高可用架构部署建议
建议采用高可用（HA）拓扑部署。HA至少需要2台机器加1个虚拟节点。虚拟节点仅参与仲裁，不承载同步。确保`repl_ha_local_cluster_server_lists`与`config.properties`中的`nodeLists`成员集合完全一致。<strong>未达到半数节点在线时，HA不会进行主备切换</strong>，请在切换前核对节点状态。

### 7.2 性能调优注意事项
对于大数据量场景，建议调整`replicator`的并发线程数。同时，确保源端数据库的IO性能不会成为瓶颈。避免在业务高峰期执行大规模全量比对任务。

### 7.3 监控与告警配置建议
利用管控平台的监控功能，配置关键指标的告警阈值，如同步延迟超过10秒、服务状态变为`OFFLINE`或`ERROR`时触发告警。定期检查`failure_record_file.log`，及时发现并处理同步异常。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
