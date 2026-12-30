# 金仓数据库生态｜Kingbase FlySync异构数据同步：从零搭建与配置指南

本文旨在指导已完成采购的DBA和运维工程师，在Linux环境下从零搭建电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）的同步环境。KFS是一款独立于数据库运行[的数据同步](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)软件，不承载业务数据存储与查询，专为同城/异地容灾、数据集中共享、云迁移及负载均衡等场景设计，实现异构数据平台间的实时、增量数据同步。

## 1. 操作目标与适用环境

本指南的操作目标是完成KFS服务的安装、基础配置及链路验证，确保源端与目标端数据库之间的数据能够稳定同步。适用环境为Linux操作系统，需确保源端与目标端网络互通。

在开始之前，请确认以下前置条件：
- <strong>源端数据库配置</strong>：源端数据库（如多种主流关系型数据库及数据源）必须已开启归档日志（Archive Log）或二进制日志（Binlog），这是KFS进行实时同步的基础。
- <strong>目标端环境</strong>：目标端数据库空间充足，且已创建用于接收数据的用户及表结构（若为DDL同步场景）。
- <strong>网络与端口</strong>：检查防火墙设置，确保KFS所需的RMI端口（默认11000）及Kufl端口（默认3112）已开放，且源/目标数据库端口可达。

## 2. 安装部署流程

KFS的安装过程标准化，需使用具备相应权限的用户执行。请确保JDK环境已正确安装并配置环境变量。

<strong>步骤1：解压安装包</strong>
将KFS安装包上传至服务器，并解压至指定目录。建议自定义安装目录以便管理。

```bash
# 示例：解压至 /opt/kfs/install
tar -zxvf KingbaseFlySync.tar.gz -C /opt/kfs/install
```

<strong>步骤2：编写配置文件</strong>
在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是KFS的核心配置，需包含 `[defaults]` 及具体的源/目标端服务段。

⚠️ <strong>警告</strong>：配置文件中的密码等敏感信息需妥善保管，避免明文泄露。

<strong>步骤3：校验配置</strong>
使用 `fspm validate` 命令检查 `flysync.ini` 的语法正确性。此命令不带任何参数，仅校验当前目录下的配置文件。

```bash
cd /opt/kfs/install
./fspm validate
```

<strong>预期结果</strong>：命令执行后无报错信息，提示配置校验通过。

<strong>步骤4：安装服务</strong>
执行安装命令，将KFS注册为系统服务。

```bash
./fspm install
```

<strong>步骤5：启动服务</strong>
复制有效的 `license.dat` 到安装目录，然后启动Replicator服务。

```bash
cp license.dat /opt/kfs/install/
./replicator start
```

<strong>验证方法</strong>：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。若看到 `state: ONLINE`，则表明服务启动成功。

## 3. 关键配置详解

KFS的配置主要通过 `flysync.ini` 文件完成。配置需严格遵循KFS的规范，特别是HA集群模式下的参数设置。

### 3.1 基础参数配置

在 `[defaults]` 段中，需配置安装目录、RMI端口及HA集群相关参数。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端HA集群配置示例
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端HA集群配置示例
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>注意</strong>：
- <strong>RMI端口</strong>：默认值为11000，若端口冲突需修改。
- <strong>HA集群列表</strong>：`repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 分别对应目标端和源端的集群节点列表。<strong>严禁将源端和目标端机器混入同一个local列表</strong>。
- <strong>虚拟节点</strong>：若需参与仲裁但不承载同步，端口可写为 `-1`（如 `DB_HOST:-1::0`）。

### 3.2 源端与目标端连接配置

在具体的服务段（如 `[mysql_master]` 和 `[kes_slave]`）中，配置数据库连接信息及同步规则。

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
enable-heterogeneous-master=true
# 同步范围控制
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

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

<strong>关键配置项说明</strong>：
- <strong>Kufl端口</strong>：源端默认3112，目标端需配置不同端口（如3113）以避免冲突。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- <strong>恢复参数</strong>：默认恢复尝试次数为30次，延迟间隔60秒，重置间隔300秒。这些是默认值，可根据现场情况调整。

## 4. 验证测试与监控

配置完成后，必须通过多维度验证确保同步链路正常。

### 4.1 连接与状态验证

执行 `fsrepctl wait -state ONLINE -limit 60` 命令，等待服务进入在线状态。

<strong>验证方法</strong>：
1. <strong>状态检查</strong>：使用 `fsrepctl services` 确认所有服务状态为 `state: ONLINE`。
2. <strong>日志检查</strong>：查看 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，确保无连接错误或认证失败记录。

### 4.2 数据同步验证

1. <strong>初始数据搬迁</strong>：执行全量同步任务，对比源端与目标端的行数及关键字段，确保数据一致。
2. <strong>实时同步测试</strong>：在源端插入测试数据，观察目标端是否在<strong>亚秒级</strong>内出现。KFS支持基于物理日志解析的实时同步，延迟极低。
3. <strong>断点续传测试</strong>：模拟网络中断或服务重启，恢复后检查同步位点是否从断点继续，而非从头开始。

<strong>💡 建议</strong>：在生产环境中，建议定期启用<strong>数据校验</strong>功能，利用KFS内置的校验与修复机制，确保异构数据平台间的数据一致性。

## 5. 常见问题排查

### Q: 连接源端数据库失败？
<strong>A:</strong> 请检查网络连通性、源端监听状态、同步用户权限及驱动配置。确保 `replication-user` 具备足够的读取权限（如Oracle的SELECT ANY TABLE，MySQL的REPLICATION SLAVE等）。

### Q: Kufl端口3112无法通信？
<strong>A:</strong> 检查防火墙设置、SELinux状态及Kufl服务是否启动。确认源端和目标端的Kufl端口未冲突，且网络策略允许KFS服务间通信。

### Q: 初始数据搬迁速度慢？
<strong>A:</strong> 检查目标端索引是否已创建（建议先建表后同步，或同步后重建索引）、是否启用批量加载模式及网络带宽。对于大规模数据，全量搬迁对外口径约为文档给出的全量搬迁口径，具体性能受硬件配置影响。

### Q: 异构类型转换错误？
<strong>A:</strong> 检查源端与目标端数据类型映射配置。KFS支持多种异构数据同步，但部分特殊类型可能需要手动映射或调整目标端结构。

### Q: 同步链路中断后如何恢复？
<strong>A:</strong> KFS支持断点续传。检查日志定位断点位置，重启同步任务即可从断点继续，无需重新全量同步。

## 6. 最佳实践

- <strong>启用数据校验</strong>：定期运行数据校验任务，利用KFS的校验与修复能力，及时发现并修复不一致数据。
- <strong>监控与告警</strong>：利用KFS的可视化监控工具，实时观察同步延迟（appliedLatency）和数据量（appliedLastSeqno）。设置告警阈值，当延迟超过预期时及时介入。
- <strong>资源管理</strong>：定期清理源端归档日志，避免磁盘爆满影响同步。对于高并发场景，建议调整KFS线程池参数以优化吞吐量。
- <strong>HA配置核对</strong>：在配置HA集群时，务必核对 `repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 的成员集合完全一致，且未达到半数节点在线时HA不会选主，确保配置逻辑正确。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
