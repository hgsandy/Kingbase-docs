# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/3a1268a5-97c1-48b0-a111-7ba3a59baaf1.webp)

本文旨在指导DBA和运维工程师在多种国产及通用Linux发行版上完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的基础部署、核心参数配置及基础同步链路验证。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，其部署重点在于环境兼容性确认、关键端口规划及同步范围控制。

## 1. 操作目标与环境准备

在开始部署前，必须确认运行环境符合KFS的兼容性要求。KFS支持在多种64位Linux发行版上安装部署，包括CentOS 6.X、CentOS 7.X、Kylin 4.0、普华5.0、UOS 20、凝思6.0、湖南麒麟3.x以及专用机海光CPU + 中科方德OS等。

<strong>适用数据库源端/目标端</strong>：
根据现有资料，KFS明确支持DB2 V9.X/V10.X/V11.X及SQLServer 2008/2014/2016/2017版本。对于其他主流关系型数据库、开源数据库、云数据库及消息队列，具体兼容性建议联系厂商确认。

<strong>前置检查清单</strong>：
1.  <strong>系统架构</strong>：确认Linux内核版本及64位架构。
2.  <strong>数据库版本</strong>：确认源端/目标端数据库版本在支持列表中。
3.  <strong>网络端口</strong>：检查防火墙及关键端口是否放行。KFS涉及的关键端口包括：
    *   RMI端口：默认 `11000`
    *   KUFL端口：默认 `3112`
    *   HA集群节点通信端口：示例默认 `8081`

## 2. 安装部署步骤

请按照以下标准命令行形态执行安装链路。

### 2.1 解压与目录规划

将安装包解压至指定目录。建议创建专用的数据目录和日志目录，并设置正确的权限（建议非root用户运行）。

```bash
# 示例：解压安装包
tar -zxvf flysync-installer.tar.gz -C /opt/kingbase/flysync
```

<strong>预期结果</strong>：
目录 `/opt/kingbase/flysync` 下生成完整的KFS安装文件结构。

### 2.2 服务初始化与配置

在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。该文件包含KFS实例的核心参数，如RMI端口、KUFL端口及HA集群配置。

<strong>⚠️ 警告</strong>：
<安装包解压目录>/tools` 等路径。
*   不要 `export KFS_HOME`、`RMI_PORT` 或 `KUFL_PORT`，KFS没有这些环境变量，配置均写在 `flysync.ini` 的 `[defaults]` 段中，由 `fspm install` 更新 profile-script。

以下是一个标准的 `flysync.ini` 模板示例，涵盖了HA集群所需的键值：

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

<strong>配置说明</strong>：
*   `rmi-port`：KFS实例的RMI端口号，默认为 `11000`。
*   `kufl-port`：KFS服务的KUFL端口号，默认为 `3112`。
*   `repl_ha_local_cluster_*`：目标端集群配置。
*   `repl_ha_master_cluster_*`：源端集群配置。
*   <strong>HA拓扑硬约束</strong>：HA至少需要2台机器加1个可ping通的虚拟节点。虚拟节点 `nodeId` 的端口写 `-1`（形如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。`repl_ha_local_cluster_server_lists` 与 `config.properties` 的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致。

执行验证与安装命令：

```bash
# 1. 校验配置
fspm validate

# 2. 执行安装
fspm install

# 3. 复制许可证
# 将 license.dat 复制到 install-directory
cp license.dat /opt/kfs/install/
```

<strong>预期结果</strong>：
`fspm validate` 输出校验通过信息；`fspm install` 完成服务注册及配置文件写入。

## 3. 关键配置步骤

### 3.1 HA集群节点配置

在HA包 `conf` 目录下，仅放置 `config.properties` 文件，且只包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>配置要点</strong>：
*   `nodeId` 格式为 `IP:PORT::PRIORITY`。示例中 `8081` 为节点通信端口，`100` 为优先级。
*   `nodeLists` 列出集群所有节点。
*   <strong>注意</strong>：HA示例端口 `8081` 需标明是示例值，实际部署请根据网络规划调整。

### 3.2 同步范围过滤配置

KFS默认解析所有表对象的DML语句。若需指定同步范围，使用 `property=replicator.filter.replicate.do` 参数。

```ini
# 示例：仅同步 flysync 模式下的所有表
property=replicator.filter.replicate.do=flysync.*
```

<strong>预期结果</strong>：
配置语法符合 `key=value` 格式，KFS仅捕获指定范围内的数据变更。

## 4. 验证测试

部署完成后，请按以下步骤验证KFS服务状态及同步链路。

### 4.1 服务启动验证

启动KFS服务：

```bash
replicator start
```

<strong>验证方法</strong>：
使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。

<strong>预期输出</strong>：
应看到 `state: ONLINE`。
*   注意：同步状态只使用 `state: ONLINE / OFFLINE / ERROR`，配合 `appliedLastSeqno` 增长与 `appliedLatency` 判断。不得使用 `running/active/UP` 等非标准状态。

### 4.2 端口连通性验证

使用 `telnet` 或 `nc` 测试关键端口：

```bash
telnet <IP> 11000 # RMI端口
telnet <IP> 3112  # KUFL端口
telnet <IP> 8081  # HA节点通信端口
```

<strong>预期结果</strong>：
端口连通，无拒绝连接错误。

### 4.3 基础同步链路验证

配置一个最简单的源-目标同步任务，在源端插入测试数据。

<strong>验证方法</strong>：
1.  观察目标端是否实时出现数据。
2.  查看日志文件：`fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`。
    *   <strong>注意</strong>：避免写 `flysync.log`，这是非标准日志名。
3.  检查日志中是否有 "Started successfully" 或类似成功标识，以及捕获/应用状态正常。

## 5. 常见问题 (FAQ)

### Q：KFS默认RMI端口和KUFL端口是多少？如果端口冲突怎么办？
A：RMI默认端口为11000，KUFL默认端口为3112。若冲突，需在 `flysync.ini` 中修改这两个端口值，并确保防火墙允许新端口通信。

### Q：在HA集群配置中，`nodeId` 的正确格式是什么？示例值是多少？
A：格式为 `IP:PORT::PRIORITY`。示例值为 `DB_HOST:8081::100`，其中8081为节点通信端口，100为优先级。

### Q：如何配置KFS以仅同步特定表，而不是所有表？
A：修改 `flysync.ini` 中的 `property=replicator.filter.replicate.do` 参数，指定具体的表名或Schema，默认情况下该参数为空或通配时会解析所有表对象的DML。

### Q：KFS支持在哪些Linux操作系统上部署？
A：支持CentOS 6.X/7.X、Kylin 4.0、普华5.0、UOS 20、凝思6.0、湖南麒麟3.x、中科方德OS等64位发行版本。

### Q：部署KFS前，需要确认源端数据库的哪些版本兼容性？
A：需确认源端为DB2 V9.X/V10.X/V11.X 或 SQLServer 2008/2014/2016/2017。其他数据库支持情况需额外查阅文档。

## 6. 最佳实践

💡 <strong>建议</strong>：
1.  <strong>端口规划</strong>：在多实例或HA部署前，预先规划RMI、KUFL及节点通信端口，避免默认端口冲突。
2.  <strong>日志监控</strong>：定期轮转日志文件，监控 `fsrepsvc.log` 和 `replicator-user.log` 中的错误级别信息，特别是端口绑定失败和数据库连接异常。
3.  <strong>最小化同步</strong>：生产环境中，建议通过 `replicator.filter.replicate.do` 精确指定需要同步的表和Schema，避免全量同步带来的性能开销和数据泄露风险。

<strong>恢复参数默认值说明</strong>：
*   `repl_auto_recovery_max_attempts`：默认 `30`。
*   `repl_auto_recovery_delay_interval`：默认 `60s`。
*   `repl_auto_recovery_reset_interval`：默认 `300s`。
*   *注：手册里的 100/10s/300s 是示例值，*

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
