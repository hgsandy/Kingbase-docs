# 金仓数据库生态｜Kingbase FlySync异构数据实时同步环境部署实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1bc7cc25-1c72-4617-b1c5-475316c822f4.webp)

本文档旨在为已采购<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的DBA和运维工程师提供一套标准化的部署与配置指南。KFS是一款基于增量日志解析技术的异构数据实时同步软件，支持多种主流数据库及数据源之间的任意方向实时同步。

<strong>核心优势在于无侵入式远程日志解析（降低源端性能影响，CPU占用<5%）、高容错断点续传、可视化管控及丰富的拓扑结构（一对一/多对一/级联等）。</strong> 本文不涉及产品营销，仅聚焦于从异构源到目标库的数据同步链路搭建实操。

## 1. 操作目标与适用环境

本指南适用于已完成KFS软件采购及基础环境准备的用户。操作目标是在Linux环境下完成KFS的安装、基础配置及链路验证，实现异构数据源的实时同步。

<strong>适用场景</strong>：[同城/异地灾备](https://www.kingbase.com.cn/solution/details_556_751.html)、数据库平滑迁移/升级、数据集中共享与分发、应用上云迁移、数据库负载均衡等。

<strong>前置检查清单</strong>：
1.  <strong>源端配置</strong>：关系型数据库需开启归档日志或Binlog（如MySQL需设置`binlog_format=ROW`）。
2.  <strong>目标端配置</strong>：创建同步专用账号，确保表空间充足。
3.  <strong>网络与环境</strong>：确保源库、目标库、KFS节点间端口互通；<strong>所有服务器必须配置NTP时间同步</strong>，时间偏差需控制在秒级以内，否则可能导致同步异常。

## 2. 安装部署

### 步骤 1：解压与目录规划
将KFS安装包解压至指定目录。建议规划独立的安装用户（如`kfsadmin`）和目录结构。

```bash
# 示例：解压安装包
tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：`/opt/kfs/` 目录下生成 `bin`, `conf`, `lib`, `logs` 等标准目录。

### 步骤 2：权限配置
确保安装用户对目录拥有读写执行权限。

```bash
chown -R kfsadmin:kfsadmin /opt/kfs/
chmod -R 755 /opt/kfs/
```

<strong>验证方法</strong>：执行 `ls -ld /opt/kfs/`，确认所有者为 `kfsadmin`。

### 步骤 3：服务初始化
执行初始化脚本生成默认配置文件结构。

<strong>预期结果</strong>：`conf` 目录下生成 `flysync.ini` 等核心配置文件。

## 3. 配置步骤

KFS的配置核心在于 `flysync.ini` 文件。需根据源端和目标端类型配置相应的服务段。

### 步骤 1：配置核心参数
编辑 `flysync.ini`，配置安装目录、RMI端口及HA集群信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群配置示例
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>注意</strong>：HA配置中，`repl_ha_local_cluster_*` 用于目标端集群，`repl_ha_master_cluster_*` 用于源端集群，<strong>两者不得混列</strong>。

### 步骤 2：配置源端（以MySQL为例）
配置抽取器（Extractor）连接源库。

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
# 关键：避免MySQL解析字符串乱码
enable-heterogeneous-master=true
# 关键：指定同步范围，默认解析所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 关键：MySQL集群需确保ServerID唯一
property=replicator.extractor.dbms.serverId=1001
```

<strong>预期结果</strong>：KFS能成功连接源MySQL，并解析Binlog。

### 步骤 3：配置目标端（以KingbaseES为例）
配置复制器（Replicator）连接目标库。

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

<strong>预期结果</strong>：KFS能成功连接目标KingbaseES，并准备接收数据。

## 4. 验证测试

### 步骤 1：启动服务
使用 `fspm` 工具进行校验和安装，随后启动服务。

```bash
# 校验配置
fspm validate

# 安装服务
fspm install

# 启动复制服务
replicator start
```

<strong>验证方法</strong>：执行 `fsrepctl services`，应看到服务状态为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `logs/fsrepsvc.log`。

### 步骤 2：链路连通性测试
通过管控平台（默认HTTP端口8089）添加源端和目标端连接，测试连通性。

<strong>预期结果</strong>：管控平台显示源端和目标端状态为“正常”或“已连接”。

### 步骤 3：同步功能验证
1.  <strong>初始搬迁</strong>：配置任务并启动，观察日志中 `appliedLastSeqno` 是否增长。
2.  <strong>实时同步</strong>：在源端插入测试数据，观察目标端是否实时出现。
3.  <strong>性能监控</strong>：监控源端CPU占用率，<strong>KFS设计同步进程对源系统的CPU占用率应控制在5%以内</strong>。

## 5. 常见问题

### Q: MySQL同步出现乱码怎么办？
A: 检查 `flysync.ini` 中源端配置是否包含 `enable-heterogeneous-master=true`。该参数专门用于避免MySQL解析字符串时出现乱码。

### Q: MySQL集群同步冲突或报错？
A: 检查 `property=replicator.extractor.dbms.serverId` 是否唯一。在MySQL集群环境下，<strong>源端MySQL与MySQL数据库节点的ServerID必须唯一，不可重复</strong>，否则会导致同步冲突。

### Q: 如何限制只同步特定表？
A: 配置 `property=replicator.filter.replicate.do` 参数。默认情况下KFS解析所有表对象，通过该参数可指定需同步的表对象（如 `flysync.*` 或具体表名），实现精确过滤。

### Q: 同步进程CPU占用过高？
A: KFS支持多线程并行解析与入库。若CPU占用超过5%，请检查网络延迟，并确认是否启用了多线程并行处理参数。同时，<strong>支持小事务合并入库</strong>功能可提升高并发写入性能，建议启用。

### Q: 服务启动失败，日志报错端口占用？
A: 检查管控平台及内部服务端口（如管控平台8089、服务中心8090、比对服务8091、RMI端口11000等）是否被占用。修改配置中的端口号或停止冲突进程后重启。

## 6. 最佳实践

💡 <strong>建议启用资源配额管理</strong>：利用KFS的资源配额功能，限制同步任务对源端和目标端的资源消耗，避免同步任务影响生产业务性能。

💡 <strong>建议启用数据传输压缩</strong>：在跨广域网或带宽受限场景下，启用KUFL中间文件存储/数据传输压缩，可显著降低网络带宽压力。

💡 <strong>建议开启同步记录审计</strong>：KFS支持同步记录审计，定期查看同步延迟和一致性比对报告，确保数据一致性与可追溯性。

💡 <strong>建议配置断点续传参数</strong>：KFS支持数据库重启、主备集群切换后的断点续传。配置 `repl_auto_recovery_max_attempts=30` 等参数，确保在网络抖动或服务重启后能快速恢复同步，<strong>无需重新全量搬迁</strong>。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
