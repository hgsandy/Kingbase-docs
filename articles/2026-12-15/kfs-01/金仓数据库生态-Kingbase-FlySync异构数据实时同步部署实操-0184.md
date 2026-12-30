# 金仓数据库生态｜Kingbase FlySync异构数据实时同步部署实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导运维工程师与DBA完成<strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)</strong>的部署与配置。KFS是一款基于物理日志解析技术的异构数据实时/增量同步工具，支持多源异构数据（如Oracle、MySQL、SQL Server、KingbaseES等）及多种同步拓扑（主备、双活、湖仓汇聚等）。通过本指南，用户可掌握从环境准备、服务安装到CDC链路配置的全流程，实现从传统ETL批处理向实时同步的转型。

## 1. 操作目标与适用环境

### 1.1 本文档目标
本文档的核心目标是帮助读者在异构数据库环境中快速搭建KFS同步链路。重点解决<strong>源端与目标端数据库版本兼容性</strong>、<strong>CDC捕获进程配置</strong>以及<strong>同步链路验证</strong>等实操问题。通过标准化步骤，确保数据在流转过程中状态可监控、数据不丢失。

### 1.2 适用场景与版本支持
KFS适用于同城/异地容灾、数据库平滑升级替换、数据集中共享与分发、数据分析平台建设等场景。
- <strong>源端/目标端支持</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体包括Oracle（10g至19c）、MySQL（5.5.48至8.0）、SQL Server（2008至2022）及KingbaseES（V7至V9）。
- <strong>环境支持</strong>：兼容X86_64、鲲鹏、飞腾、龙芯等CPU架构；支持CentOS、Redhat、Kylin、UOS、AIX等主流操作系统。

## 2. 环境准备与前置检查

### 2.1 系统资源与操作系统要求
在部署前，请确认服务器满足以下基础要求：
- <strong>操作系统</strong>：确保系统已安装必要的依赖库（如glibc、libaio等）。
- <strong>用户权限</strong>：建议使用专用用户（如`kfs`）进行安装，避免使用root用户直接运行同步服务。
- <strong>网络连通性</strong>：确保源数据库、目标数据库及KFS各组件间网络互通，防火墙已放行相关端口。

### 2.2 数据库源端/目标端前置检查
- <strong>源端</strong>：
  - <strong>Oracle</strong>：需开启归档日志（Archive Log），并配置逻辑日志（Supplemental Logging）以支持CDC捕获。
  - <strong>MySQL</strong>：需开启Binlog，且格式为`ROW`，确保`binlog_format=ROW`。
  - <strong>KingbaseES</strong>：需开启WAL日志，确保`wal_level`设置为`logical`或`replica`。
- <strong>目标端</strong>：
  - 确保目标数据库用户具有足够的DDL/DML权限，以便KFS执行数据写入和表结构变更。

## 3. KFS 安装部署实操

### 3.1 组件说明与安装包获取
KFS安装包通常包含图形化安装程序及手动部署包。主要组件包括：
- <strong>管控平台</strong>：提供可视化界面，用于监控同步任务、查看日志及配置管理。
- <strong>服务中心</strong>：负责协调各同步节点的状态与管理。
- <strong>比对服务</strong>：用于数据一致性校验与修复。
- <strong>同步程序</strong>：核心引擎，负责数据的抽取、转换与加载。

### 3.2 图形化/手动安装步骤
以下步骤以手动部署为例，适用于标准命令行环境。

<strong>步骤 1：解压安装包</strong>
将安装包上传至服务器，并解压至指定目录。
```bash
tar -zxvf KFS_Install_Package.tar.gz -C /opt/kfs/
```
*预期结果*：`/opt/kfs/` 目录下生成 `install`、`bin` 等子目录。

<strong>步骤 2：编写配置文件</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
⚠️ <strong>警告</strong>：配置文件中的密码字段建议使用占位符，避免明文存储敏感信息。

<strong>步骤 3：校验配置</strong>
执行 `fspm validate` 命令校验配置文件语法。
```bash
cd <安装包解压目录>/tools
./fspm validate
```
*预期结果*：若无报错，提示校验通过。

<strong>步骤 4：安装服务</strong>
执行安装命令，将服务注册到系统。
```bash
./fspm install
```
*预期结果*：服务安装成功，生成相应的启动脚本。

<strong>步骤 5：部署License</strong>
将获取的 `license.dat` 文件复制到安装目录。
```bash
cp license.dat /opt/kfs/install/
```

<strong>步骤 6：启动服务</strong>
启动同步服务。
```bash
./replicator start
```
*预期结果*：服务启动，后台进程运行。

<strong>验证方法</strong>：
执行以下命令检查服务状态，应看到 `state: ONLINE`。
```bash
./fsrepctl services
# 或
./fsrepctl -service <服务名> status
```

## 4. 核心配置：CDC 同步链路搭建

### 4.1 源端捕获进程配置 (Extract)
在 `flysync.ini` 中配置源端（Master）信息。以MySQL为例：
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
# 指定同步范围，例如只同步 flysync 库下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
*说明*：`repl_auto_recovery_*` 参数为恢复参数默认值，确保同步中断后能自动重试。

### 4.2 目标端复制进程配置 (Replicat)
配置目标端（Slave）信息，以KingbaseES为例：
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

### 4.3 异构数据映射与过滤配置
- <strong>同步范围控制</strong>：通过 `property=replicator.filter.replicate.do` 指定需要同步的库表模式。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- <strong>HA集群配置</strong>：若需高可用，需在 `[defaults]` 段配置HA参数，并在目标端 `conf` 目录下创建 `config.properties`。
```properties
# config.properties 内容
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
*注意*：HA至少需要2台机器加1个虚拟节点。虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。

## 5. 验证测试与一致性检查

### 5.1 服务状态验证
启动服务后，使用 `fsrepctl` 命令检查各组件状态。
```bash
./fsrepctl wait -state ONLINE -limit 60
```
*预期结果*：命令执行后，若服务在60秒内启动成功，将返回成功提示。

### 5.2 数据同步链路验证
1. <strong>源端写入测试数据</strong>：在源库插入一条测试记录。
2. <strong>监控同步状态</strong>：在管控平台或命令行查看 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围内。
3. <strong>目标端核对</strong>：查询目标库，确认数据已同步且一致。

<strong>验证方法</strong>：
执行 `fsrepctl status`，确认同步状态为 `state: ONLINE` 且延迟值稳定。

## 6. 常见问题排查

### 6.1 端口冲突与服务启动失败
KFS各组件默认端口如下，请确保防火墙放行：
- <strong>管控平台</strong>：默认HTTP端口 <strong>8089</strong>
- <strong>服务中心</strong>：默认端口 <strong>8090</strong>
- <strong>比对服务</strong>：默认端口 <strong>8091</strong>
- <strong>RMI/JMX</strong>：端口 <strong>11000/11001</strong>
- <strong>KUFL</strong>：端口 <strong>3112/3113</strong>

⚠️ <strong>警告</strong>：`8088` 非官方默认端口，若端口冲突，需在 `flysync.ini` 或 `config.properties` 中自定义端口，并同步修改防火墙规则。

### 6.2 同步延迟与断点续传
- <strong>断点续传</strong>：KFS支持断点续传。当网络中断恢复后，同步进程会自动从上次断点继续。
- <strong>延迟排查</strong>：若同步延迟高，检查源端日志解析压力、网络带宽及目标端写入性能。确保源端数据库未处于高负载状态。

## 7. 最佳实践建议

### 7.1 异构同步性能优化
- <strong>过滤配置</strong>：在 `flysync.ini` 中精确配置 `replicator.filter.replicate.do`，避免同步不必要的大表或日志表，减少网络与存储开销。
- <strong>批量提交</strong>：适当调整源端与目标端的批量提交大小，平衡实时性与吞吐量。

### 7.2 高可用 (HA) 集群配置建议
- <strong>节点数量</strong>：HA集群至少包含2个物理节点和1个虚拟节点。虚拟节点仅参与选主仲裁，不处理数据同步。
- <strong>配置一致性</strong>：确保 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 包含相同的集群成员集合，避免脑裂或切换失败。
- <strong>选主条件</strong>：只有当半数以上节点在线时，HA才会进行选主切换。请确保集群节点数量满足多数派要求。

💡 <strong>建议</strong>：在生产环境中，建议定期执行数据一致性比对，利用KFS的比对修复功能自动纠正差异数据，确保容灾场景下的数据准确性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
