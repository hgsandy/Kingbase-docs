# 金仓数据库生态｜异构数据集成实操：Kingbase FlySync部署与同步

本文档面向已采购金仓异构数据同步软件 Kingbase FlySync（简称KFS）的DBA和运维工程师，提供从环境准备、安装部署到HA高可用配置及验证的完整实操指南。KFS是基于物理[日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)[的异构数据](https://www.kingbase.com.cn/product/details_552_584.html)同步软件，独立于数据库运行，不承载业务数据存储与查询，专为同城/异地容灾、数据共享分发及云迁移场景设计。

## 1. 操作目标

### 1.1 适用场景与版本
本指南适用于需要将多种主流关系型数据库、开源数据库、云数据库等异构数据源实时同步至金仓数据库（KingbaseES）或其他目标库的场景。KFS支持实时/增量同步，具备高可靠性、断点续传、数据校验及可视化监控能力。

<strong>核心能力概览</strong>：KFS通过解析源端物理日志实现增量捕获，支持同构/异构数据库的一致性校验与自动修复。部署时需遵循标准Linux环境要求，重点配置RMI端口、KUFL端口及HA集群节点IP。

### 1.2 核心能力概览
- <strong>实时同步</strong>：基于CDC技术，支持毫秒级延迟的实时数据复制。
- <strong>高可用部署</strong>：支持主备集群模式，确保同步服务在节点故障时自动切换。
- <strong>数据校验</strong>：提供图形化、命令行及MD5模式校验，支持差异数据自动修复。

## 2. 环境准备

### 2.1 系统要求与依赖项
KFS服务端运行需基于标准Linux操作系统。建议参考官方最新硬件兼容性列表进行资源规划，确保服务器具备足够的IOPS以支撑日志解析与网络传输。

### 2.2 数据源支持矩阵
KFS支持广泛的源端与目标端数据库，涵盖多种主流关系型数据库、开源数据库、云数据库及消息队列。

<strong>源端支持</strong>：
- <strong>Oracle</strong>：10g/11g/12c/19c，支持RAC/DataGuard等集群架构。
- <strong>MySQL</strong>：5.5.48/5.7/8.0，支持集群部署。
- <strong>SQL Server</strong>：2008-2022版本，支持主备集群。
- <strong>KingbaseES</strong>：V7-V9R1，支持读写分离集群。

<strong>目标端支持</strong>：
- <strong>KingbaseES</strong>：V7-V9全版本。
- <strong>Oracle</strong>：10g-19c，支持RAC/DataGuard。
- <strong>MySQL</strong>：5.7/8.0，支持集群。
- <strong>其他</strong>：国产数据库、DB2、KADB、Greenplum、PostgreSQL、Kafka等。

### 2.3 前置检查清单
在执行安装前，请确保：
1. 源端与目标端网络互通，防火墙已放行KFS所需端口。
2. 同步账号具备读取源端日志及写入目标端的权限。
3. 服务器时间同步准确，避免日志解析时间戳偏差。

## 3. 安装部署

### 3.1 服务端安装步骤
请在使用者 $HOME 目录下解压安装包，并编写 `flysync.ini` 配置文件。

<strong>步骤 1：解压与初始化配置</strong>
```bash
# 解压安装包
tar -zxvf kfs_install_package.tar.gz

# 进入安装目录
cd install-directory

# 编写 flysync.ini 配置文件
# 注意：[defaults] 段必须包含 profile-script 指向 ~/.bash_profile
```

<strong>步骤 2：校验配置</strong>
执行 `fspm validate` 命令校验 `flysync.ini` 语法。
```bash
# 整行不带参数
fspm validate
```
<strong>预期结果</strong>：输出 `Validation passed` 或无错误提示。

<strong>步骤 3：安装服务</strong>
```bash
fspm install
```
<strong>预期结果</strong>：服务注册成功，生成对应的系统服务脚本。

<strong>步骤 4：部署License</strong>
将 `license.dat` 复制到安装目录。
```bash
cp license.dat install-directory/
```

### 3.2 客户端安装步骤
客户端安装逻辑与服务端类似，需确保客户端能解析源端日志并连接目标端。若采用分离部署，需在目标端节点重复上述解压与安装步骤，并配置对应的 `slave` 角色段。

### 3.3 验证安装状态
启动服务并检查状态。
```bash
# 启动 replicator 服务
replicator start

# 检查服务状态
fsrepctl services
```
<strong>预期结果</strong>：看到 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

## 4. 配置步骤

### 4.1 关键配置文件解析
核心配置文件为 `flysync.ini`，每个服务段需包含以下关键键值：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA集群配置见下文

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
# 同步范围过滤
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>关键端口说明</strong>：
- <strong>RMI端口</strong>：默认 `11000`，用于服务间通信。
- <strong>KUFL端口</strong>：默认 `3112`，用于日志解析通信。
- <strong>管控平台端口</strong>：默认 `8089`。
- <strong>服务中心端口</strong>：默认 `8090`。
- <strong>比对服务端口</strong>：默认 `8091`。

⚠️ <strong>警告</strong>：

### 4.2 HA高可用部署配置
KFS支持HA高可用部署，需配置 `config.properties` 和 `flysync.ini` 中的HA相关参数。

<strong>步骤 1：配置 config.properties</strong>
该文件位于HA包 `conf` 目录，仅包含四个键：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
<strong>注意</strong>：`nodeId` 和 `nodeLists` 需列出同一集群的全部节点，成员集合必须完全一致。虚拟节点端口可写 `-1` 表示仅参与仲裁。

<strong>步骤 2：配置 flysync.ini HA段</strong>
```ini
[defaults]
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```
<strong>约束</strong>：目标端 `local` 列表放目标集群成员，`master` 列表放源集群成员，两者不得混列。HA至少需2台机器加1个虚拟节点，未达半数节点在线时不切换。

### 4.3 同步范围与过滤配置
通过 `property` 参数指定同步的库表范围，避免全量同步带来的性能损耗。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 5. 验证测试

### 5.1 服务连通性验证
执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务上线。
<strong>预期结果</strong>：命令返回后，服务状态确认为 `ONLINE`。

### 5.2 同步链路功能验证
在源端插入测试数据，观察目标端是否实时出现。
<strong>验证方法</strong>：
1. 源端执行 `INSERT INTO test_table VALUES (1);`
2. 目标端查询 `SELECT * FROM test_table;`
3. <strong>关键指标</strong>：检查日志中 `appliedLastSeqno` 是否增长，`appliedLatency` 是否保持在低位。

### 5.3 数据一致性校验
KFS提供强大的校验与修复功能。
<strong>操作</strong>：
1. 使用图形化界面或命令行工具启动校验任务。
2. 选择“MD5模式”或“快照比对”模式。
3. 查看校验报告，若发现差异，启用“自动修复”功能。

<strong>预期结果</strong>：校验任务完成，差异数据被自动修复，两端数据一致。

## 6. 常见问题

### 6.1 端口冲突与网络连通性
<strong>Q: 启动服务时报端口占用错误？</strong>
A: 检查 `flysync.ini` 中配置的 `rmi-port` (默认11000) 和 `kufl-port` (默认3112) 是否被其他进程占用。修改配置后需重启服务。若使用自定义端口，请确保防火墙已放行。

### 6.2 HA切换失败排查
<strong>Q: HA集群中节点下线后未发生切换？</strong>
A: 首先检查在线节点数量是否达到半数以上。若未达半数，HA不会选主。其次检查 `config.properties` 中 `nodeLists` 是否包含所有节点，且 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 与之完全一致。

### 6.3 同步延迟与断点续传
<strong>Q: 服务重启后如何恢复同步？</strong>
A: KFS支持断点续传。重启服务后，KFS会自动从上次记录的 `appliedLastSeqno` 位置继续同步。恢复参数默认值为：`repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`（手册中示例值可能不同，请以实际配置为准）。

## 7. 最佳实践

### 7.1 资源规划建议
<strong>💡 建议</strong>：在配置 `flysync.ini` 时，务必根据源端数据库的日志生成速率调整 `kufl-port` 相关的缓冲区大小。对于高并发写入场景，建议单独部署KFS服务节点，避免与业务数据库争抢I/O资源。

### 7.2 监控与运维建议
<strong>💡 建议</strong>：利用KFS提供的可视化管控平台（默认端口8089）监控同步链路状态。重点关注 `appliedLatency` 指标，若延迟持续升高，需检查网络带宽或目标端写入性能。定期执行数据一致性校验，确保异构数据间的最终一致性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
