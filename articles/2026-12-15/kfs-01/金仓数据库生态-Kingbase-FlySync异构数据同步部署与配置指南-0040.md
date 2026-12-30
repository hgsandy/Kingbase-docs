# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置指南

本文旨在指导DBA和运维工程师完成<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的部署与基础配置。KFS是一款面向异构数据平台的实时增量数据同步软件，支持多种主流关系型数据库、开源数据库及云数据库之间的实时同步。通过本文，您将掌握从环境准备、安装部署、核心参数配置到链路验证的完整实操步骤，确保同步链路稳定运行。

## 1. 操作目标与适用环境

本指南适用于已采购KFS的DBA和运维工程师。核心目标是实现源端数据库（如Oracle、MySQL、SQL Server等）到目标端数据库（如KingbaseES、MySQL、Oracle等）的<strong>实时/增量数据同步</strong>。

KFS基于增量日志解析技术，具备以下关键特性：
- <strong>低延迟</strong>：最小数据同步延迟可达50ms。
- <strong>高可靠</strong>：支持断点续传、数据校验及可视化监控。
- <strong>低资源占用</strong>：同步进程对源系统的CPU占用率控制在5%以内。
- <strong>高性能</strong>：单个数据源日增归档量支持≤5TB。

## 2. 环境准备

在开始安装前，请确保满足以下环境与前置条件。

### 2.1 系统与环境要求
- <strong>操作系统</strong>：支持主流Linux发行版（如CentOS、RHEL、Ubuntu等），需确保系统内核版本兼容。
- <strong>运行依赖</strong>：KFS基于Java开发，请确保服务器已安装JDK环境（具体版本建议参考官方兼容性列表，通常需Java 8及以上）。
- <strong>资源评估</strong>：
  - <strong>CPU</strong>：确保源端数据库所在服务器的CPU资源充足，KFS同步进程预计占用源系统CPU <5%。
  - <strong>网络</strong>：源端、目标端与KFS服务器之间网络互通，防火墙需放行相关端口。

### 2.2 数据库前置配置

不同源端数据库需开启相应的日志模式以支持增量解析：
- <strong>Oracle</strong>：必须开启归档模式（Archive Log），并配置KFS服务器对归档日志目录的读取权限。
- <strong>MySQL</strong>：必须开启Binlog，并设置`binlog_format=ROW`及`binlog_row_image=FULL`。
- <strong>KingbaseES/PostgreSQL</strong>：需开启WAL日志，并配置`wal_level=logical`（若支持逻辑解码）。
- <strong>SQL Server</strong>：需开启事务日志备份，并配置相应的同步用户权限。

⚠️ <strong>注意</strong>：请提前核实源端数据库版本是否在KFS支持列表中。例如，Oracle源端通常支持10g、11g、12c等版本；目标端支持更广泛的版本，包括Oracle 19c、KingbaseES V9等。具体兼容性建议向厂商确认。

## 3. 安装部署

请按照以下步骤在目标服务器上安装KFS服务组件。

### 步骤1：获取与解压安装包
将KFS安装包上传至服务器，并在安装用户（如`kfs`）的`$HOME`目录下执行解压。

```bash
# 示例命令，具体文件名请替换为实际安装包名称
tar -zxvf kingbase_flysync_xxx.tar.gz
```

<strong>预期结果</strong>：当前目录下生成`kingbase_flysync`（或类似名称）的安装目录。

### 步骤2：初始化配置文件
在安装用户`$HOME`目录下创建`flysync.ini`配置文件。该文件是KFS的核心配置入口，需定义安装路径、端口及HA集群信息。

<strong>预期结果</strong>：`$HOME/flysync.ini`文件创建成功。

### 步骤3：验证与安装
使用`fspm`工具进行配置校验并安装服务。

```bash
# 1. 校验配置文件语法
fspm validate

# 2. 执行安装（根据提示完成后续步骤）
fspm install
```

<strong>预期结果</strong>：终端输出校验通过信息，无语法错误提示。

### 步骤4：部署License
将获得的`license.dat`文件复制到KFS的安装目录下。

```bash
# 假设安装目录为 /opt/kfs/install，请根据实际路径调整
cp license.dat /opt/kfs/install/
```

### 步骤5：启动服务
启动KFS同步服务。

```bash
# 启动同步服务
replicator start
```

<strong>验证方法</strong>：
执行以下命令检查服务状态，确认状态为`ONLINE`。

```bash
fsrepctl services
# 或检查特定服务状态
fsrepctl -service replicator status
```

<strong>预期结果</strong>：输出中应显示`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查日志文件（如`fsrepsvc.log`）排查原因。

## 4. 配置步骤

KFS的配置主要通过`flysync.ini`文件完成。以下是关键参数说明及配置示例。

### 4.1 核心端口配置
- <strong>RMI端口</strong>：默认`11000`，用于KFS组件间的远程通信。
- <strong>KUFL端口</strong>：默认`3112`，用于中间文件（KUFL）的传输。
- <strong>管控平台端口</strong>：默认`8089`。
- <strong>服务中心端口</strong>：默认`8090`。
- <strong>比对服务端口</strong>：默认`8091`。

⚠️ <strong>注意</strong>：请确保这些端口在防火墙中已开放，且未被其他进程占用。自定义端口需在`flysync.ini`中统一修改。

### 4.2 flysync.ini 配置示例
以下是一个典型的异构同步配置片段，包含源端（MySQL）和目标端（KingbaseES）的定义。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群配置示例，请根据实际IP修改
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
replication-password=<您的数据库密码>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 同步范围控制，此处示例同步flysync库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数示例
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
replication-password=<您的数据库密码>
datasource-type=kingbase
```

<strong>关键参数说明</strong>：
- `role`：定义角色，`master`为源端，`slave`为目标端。
- `replication-host/port/user/password`：目标端数据库的连接信息。
- `property=replicator.filter.replicate.do`：控制同步的对象范围，支持通配符。
- `repl_auto_recovery_*`：自动恢复参数，默认值如`repl_auto_recovery_max_attempts=30`等，可根据业务容忍度调整。

## 5. 验证测试

配置完成后，需进行链路连通性和数据同步验证。

### 5.1 链路连通性验证
使用`fspm`工具或命令行工具测试源端和目标端的连接。

```bash
# 示例：测试源端连接
fspm test-source mysql_master

# 示例：测试目标端连接
fspm test-target kes_slave
```

<strong>预期结果</strong>：终端输出`Connection Successful`或类似成功标识，无超时或认证失败错误。

### 5.2 数据同步验证
1. <strong>插入测试数据</strong>：在源端数据库（如MySQL）的指定表中插入一条测试记录。
2. <strong>观察同步延迟</strong>：在目标端数据库（如KingbaseES）中查询该记录。
3. <strong>监控检查</strong>：登录KFS可视化监控平台，查看同步延迟指标。

<strong>预期结果</strong>：
- 目标端应在<strong>亚秒级</strong>（理想状态<50ms）内出现该测试数据。
- 监控界面显示同步状态为`ONLINE`，且`appliedLastSeqno`持续增长。
- 日志文件（`replicator-user.log`）中无`ERROR`级别日志。

## 6. 常见问题

### Q: 启动KFS服务失败，提示端口占用？
<strong>A</strong>: 检查11000（RMI）和3112（KUFL）端口是否被其他进程占用。可使用`netstat -nltp | grep 11000`查看。若被占用，请修改`flysync.ini`中的端口配置并重启服务。

### Q: 源端Oracle数据库配置无误，但无法解析日志？
<strong>A</strong>: 请确认：1. Oracle是否开启归档模式；2. KFS服务器对Oracle归档日志目录是否有读取权限；3. Oracle版本是否在KFS支持列表中（如10g-12c）。

### Q: 同步延迟高，超过预期？
<strong>A</strong>: 检查网络带宽是否瓶颈；确认源系统CPU占用率是否超过5%阈值；检查是否有大事务未处理或网络抖动导致重传。

### Q: 异构表结构不一致导致同步失败？
<strong>A</strong>: 检查是否开启了“忽略冲突”配置或配置了“模式名/表名映射”。对于列名大小写敏感或类型不兼容的情况，需在`flysync.ini`中配置相应的转换规则。

### Q: 如何查看同步记录审计信息？
<strong>A</strong>: KFS支持同步记录审计。请检查`flysync.ini`中审计相关配置（如有），并查看日志输出目录下的审计日志文件。

## 7. 最佳实践

💡 <strong>建议</strong>：
1. <strong>资源隔离</strong>：建议将KFS部署在独立服务器或容器中，避免与生产数据库争抢CPU和IO资源，确保源系统CPU占用率保持在5%以内。
2. <strong>利用断点续传</strong>：KFS支持断点续传，网络抖动或重启后无需重新全量同步，利用此特性提升同步链路的稳定性。
3. <strong>小事务合并</strong>：对于高并发小事务场景，启用“小事务合并入库”功能，以降低目标端数据库的写入压力。
4. <strong>监控常态化</strong>：利用KFS提供的可视化监控功能，定期查看同步链路状态、数据延迟及错误日志，做到故障早发现、早处理。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
