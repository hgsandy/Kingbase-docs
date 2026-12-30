# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南｜1. 操作目标

本文档旨在指导已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，完成从环境准备、安装部署到验证同步链路的完整实操。KFS是一款基于物理日志解析的异构数据同步软件，支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的实时/增量数据同步。通过本文档，您将掌握如何正确配置源端日志解析、目标端映射以及高可用集群参数，并利用可视化管控平台监控同步延迟与数据一致性，确保数据流转不丢失、状态可监控。

## 1. 操作目标

本次部署的核心目标是建立一条稳定、高效的异构数据同步链路。[KFS具备断点续传、数据一致性校验修复及可视化管控能力](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，适用于数据初始搬迁后的实时增量同步场景。

<strong>适用环境</strong>：
- <strong>源端</strong>：支持多种主流关系型数据库（如Oracle、SQL Server、MySQL等）及Kingbase数据库。
- <strong>目标端</strong>：支持Kingbase数据库及其他主流异构数据库。
- <strong>网络环境</strong>：源端、目标端与KFS服务端之间需保证低延迟网络连通，特定端口（如RMI、KUFL、管控平台端口）需放行。

<strong>预期成果</strong>：
完成KFS服务安装，配置源端日志解析（如SQL Server CDC、Oracle远程日志），建立同步任务，并通过管控平台确认数据同步延迟在可接受范围内（最小50ms），数据一致性得到保障。

## 2. 环境准备

在开始部署前，请确保服务器环境满足以下要求，并检查前置条件。

### 2.1 系统与环境要求

- <strong>操作系统</strong>：建议采用主流Linux发行版（如CentOS 7+、Ubuntu 18.04+等）。
- <strong>JDK环境</strong>：需安装兼容版本的JDK/JRE。具体版本要求请参照技术资料中的“系统要求”章节，通常需确保Java运行环境版本与KFS安装包兼容。
- <strong>磁盘空间</strong>：预留足够空间用于安装文件、日志文件（`fsrepsvc.log`、`failure_record_file.log`等）及数据缓冲。

### 2.2 前置检查清单

1. <strong>源端数据库权限检查</strong>：
   - <strong>SQL Server</strong>：需启用CDC功能，并赋予KFS服务账号相应的读取权限。
   - <strong>Oracle</strong>：需确保归档日志可达，并配置远程日志解析权限。
   - <strong>Kingbase/MySQL</strong>：需赋予同步用户`REPLICATION`或相应读取权限。
2. <strong>网络连通性检查</strong>：
   - 确保源端、目标端与KFS服务端之间的端口互通。
   - <strong>关键端口白名单</strong>：
     - RMI/JMX端口：默认 <strong>11000</strong> / <strong>11001</strong>
     - KUFL端口：默认 <strong>3112</strong>
     - 管控平台端口：默认 <strong>8089</strong>
     - 服务中心端口：默认 <strong>8090</strong>
     - 比对服务端口：默认 <strong>8091</strong>
   - ⚠️ <strong>警告</strong>：若修改默认端口，请确保防火墙规则同步更新，否则服务将无法启动或心跳失败。

## 3. 安装部署

请按照标准命令行形态执行安装链路。

### 3.1 解压与目录结构

将安装包上传至服务器，并在安装用户 `$HOME` 目录下解压。

```bash
# 示例：解压安装包
tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：解压后目录结构完整，包含 `bin`、`conf`、`lib`、`logs` 等标准子目录，无报错信息。

### 3.2 服务初始化与配置

在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。该文件是KFS的核心配置，必须包含 `[defaults]` 及源端/目标端服务段。

<strong>关键配置项说明</strong>：
- `install-directory`：安装路径。
- `rmi-port`：RMI通信端口，默认11000。
- `kufl-port`：KUFL通信端口，默认3112。
- `replication-host/port/user/password`：源端或目标端数据库连接信息。

```ini
# flysync.ini 示例片段
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# ... 其他默认配置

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
# 指定同步范围
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

### 3.3 安装与启动

执行 `fspm` 工具进行校验和安装，随后启动服务。

```bash
# 1. 校验配置
fspm validate

# 2. 执行安装
fspm install

# 3. 复制License文件
# 将 license.dat 复制到 install-directory 下
cp license.dat /opt/kfs/install/

# 4. 启动Replicator服务
replicator start

# 5. 验证服务状态
fsrepctl services
```

<strong>预期结果</strong>：
- `fspm validate` 无报错。
- `fsrepctl services` 输出中，服务 `state` 显示为 <strong>`ONLINE`</strong>。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

## 4. 配置步骤

### 4.1 源端配置（异构源示例）

KFS通过物理日志解析技术实现异构数据同步，不同源端配置方式不同。

- <strong>SQL Server源端</strong>：
  1. 在SQL Server数据库中启用CDC功能。
  2. 在 `flysync.ini` 的 `[sqlserver_master]` 段中配置 `datasource-type=sqlserver` 及连接参数。
  3. 确保KFS服务账号有权限读取CDC元数据及日志表。

- <strong>Oracle源端</strong>：
  1. 配置远程日志解析，确保归档日志路径可达。
  2. 设置 `datasource-type=oracle` 及相应的归档日志解析参数。

- <strong>同步范围控制</strong>：
  使用 `property=replicator.filter.replicate.do` 指定需要同步的Schema或表，例如 `flysync.*`。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.2 高可用（HA）配置

若部署HA集群，需在 `flysync.ini` 和HA包的 `conf/config.properties` 中分别配置。

<strong>`flysync.ini` 中的HA配置</strong>：
```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>`config.properties` 中的HA配置</strong>（仅放四个键）：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：
- `nodeId` / `nodeLists` / `groupId` / `dataPath` 只出现在 `config.properties`。
- `flysync.ini` 的HA键是 `repl_ha_local_cluster_*`（目标端集群）与 `repl_ha_master_cluster_*`（源端集群），两边不得互换。
- HA至少需要2台机器加1个虚拟节点。虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
- 未达到半数节点在线时，HA不会选主，同步将暂停，需人工介入或等待节点恢复。

### 4.3 恢复参数配置

配置自动恢复参数，确保服务故障后能自动重试。

```ini
[defaults]
# 示例值，实际请根据业务容忍度调整
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>预期结果</strong>：服务重启或故障后，KFS将在30次尝试内，每隔60秒自动恢复同步，每次重置间隔300秒。

## 5. 验证测试

### 5.1 服务状态验证

执行以下命令检查服务状态：

```bash
fsrepctl services
```

<strong>预期结果</strong>：
- 看到 `state: ONLINE`。
- 检查 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否在合理范围。
- 禁止使用 `running`、`active`、`UP` 等非标准状态描述。

### 5.2 同步链路验证

1. <strong>启动同步任务</strong>：通过管控平台或命令行启动同步任务。
2. <strong>源端插入测试数据</strong>：在源端数据库插入一条测试记录。
3. <strong>目标端查询</strong>：在目标端数据库查询该记录。

<strong>预期结果</strong>：
- 目标端能查询到源端插入的数据。
- <strong>同步延迟</strong>：通过管控平台查看，最小延迟应可达 <strong>50ms</strong>。
- <strong>数据一致性</strong>：若数据不一致，可使用KFS的一致性校验工具进行比对和修复。

### 5.3 管控平台验证

登录可视化管控平台（默认端口 <strong>8089</strong>），查看以下指标：
- <strong>同步延迟</strong>：确认延迟在秒级或毫秒级范围内。
- <strong>同步速度</strong>：观察吞吐量趋势。
- <strong>成功率</strong>：确认无红色告警，成功率接近100%。
- <strong>故障信息</strong>：检查是否有断点续传或连接失败的告警。

## 6. 常见问题

### Q: KFS支持哪些版本的Kingbase、Oracle、MySQL和SQL Server作为源端？
A: 具体版本兼容性矩阵需参考官方最新文档，通常支持主流企业版及长期支持版本。建议联系厂商确认具体版本的兼容性。

### Q: 部署KFS需要安装哪些具体的依赖软件？JDK版本有严格要求吗？
A: 需安装特定版本的JDK/JRE。具体版本要求请查阅技术资料中的“系统要求”章节，确保Java环境版本与KFS安装包兼容。

### Q: 如果源端是SQL Server，如何正确配置以启用KFS的CDC功能？
A: 需在SQL Server数据库中启用CDC功能，并赋予KFS服务账号相应的读取权限。参考《源端SQL Server配置》手册。

### Q: 同步链路建立后，如何判断同步延迟是否在正常范围内？
A: 通过KFS可视化管控平台查看“同步延迟”指标，官方标准最小延迟为50ms。若延迟过高，需检查网络带宽及源端日志生成速度。

### Q: 同步过程中发生数据库重启，KFS能否自动恢复同步？如何验证？
A: 能。KFS支持断点续传。验证方法：重启源端或目标端数据库后，观察管控平台同步任务状态是否自动恢复，并对比中断点前后的数据一致性。

## 7. 最佳实践

💡 <strong>建议</strong>：
1. <strong>性能调优</strong>：启用多线程并行解析/入库，配置小事务合并策略，以显著提升同步吞吐量。
2. <strong>高可用配置</strong>：在HA集群中，确保节点数量满足半数以上在线，避免脑裂或选主失败。
3. <strong>监控告警</strong>：配置关键指标（延迟、成功率）告警，及时发现同步中断或延迟飙升问题。
4. <strong>数据一致性</strong>：定期执行一致性校验，利用KFS的自动修复功能处理校验失败的任务，确保数据最终一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
