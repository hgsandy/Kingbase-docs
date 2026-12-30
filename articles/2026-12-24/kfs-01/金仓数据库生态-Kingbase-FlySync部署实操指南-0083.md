# 金仓数据库生态｜Kingbase FlySync部署实操指南

本文旨在帮助运维人员完成金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的基础环境安装与最小化同步链路搭建。KFS 是一款面向异构数据平台间实时、增量数据同步的产品，基于数据库物理日志解析技术，实现异构数据平台间任意方向按需流转，保证数据不丢失、状态可监控、流转数据量可统计、数据一致性可保障。

## 操作目标

本文档适用于已采购 KFS 的 DBA 和运维工程师，重点解决“如何快速跑通同步链路”的问题。操作目标包括：
1. 完成 KFS 服务端在 Linux 环境下的安装与基础配置。
2. 配置源端（如 MySQL）与目标端（如 KingbaseES）的连接参数。
3. 创建并启动同步链路，实现从源库到目标库的实时增量同步。
4. 通过可视化管控平台验证同步状态、延迟及数据一致性。

## 环境准备

在开始安装前，请确保满足以下环境与前置条件。

### 系统与环境要求
- <strong>操作系统</strong>：Linux 操作系统（建议 CentOS 7+ 或 Ubuntu 18.04+）。
- <strong>Java 环境</strong>：KFS 服务端依赖 Java 环境，需安装 JDK 1.8 或更高版本。
- <strong>网络与时间</strong>：确保源端、目标端与 KFS 服务器之间网络互通，且时间同步准确（建议配置 NTP）。

### 前置检查清单
1. <strong>源端日志开启</strong>：
   - <strong>Oracle</strong>：需开启归档日志（Archive Log）。
   - <strong>MySQL</strong>：需开启 Binlog，且格式为 ROW。
   - <strong>SQL Server</strong>：需开启事务日志备份。
2. <strong>端口规划</strong>：
   - <strong>RMI 端口</strong>：KFS 实例 RMI 端口默认 <strong>11000</strong>。
   - <strong>KUFL 端口</strong>：源端与目标端 KFS 服务 KUFL 端口默认 <strong>3112</strong>。
   - ⚠️ <strong>警告</strong>：请确保这些端口未被其他进程占用，否则会导致服务启动失败。

## 安装部署

### 步骤 1：解压安装包
将 KFS 安装包解压至指定目录（如 `/opt/`）。

```bash
tar -zxvf kingbase_flysync.tar.gz -C /opt/
```

<strong>预期结果</strong>：生成 `kingbase_flysync` 目录，包含 `bin`、`conf`、`lib` 等子目录。
<strong>验证方法</strong>：执行 `ls -l /opt/kingbase_flysync/` 检查文件完整性。

### 步骤 2：配置 Java 环境变量
确保 `JAVA_HOME` 已正确设置并加入 `PATH`。

```bash
export JAVA_HOME=/path/to/jdk
export PATH=$JAVA_HOME/bin:$PATH
```

<strong>预期结果</strong>：执行 `java -version` 返回正确版本信息。

### 步骤 3：启动 KFS 实例服务
进入安装目录的 `bin` 文件夹，启动 KFS 服务端。

```bash
cd /opt/kingbase_flysync/bin
./kfs-server.sh start
```

<strong>预期结果</strong>：日志中出现 "Server started successfully"，端口 11000 处于监听状态。
<strong>验证方法</strong>：执行 `netstat -tuln | grep 11000` 或 `curl [内部地址已省略]` 确认服务响应。

## 配置步骤

### 步骤 1：注册源端数据源（以 MySQL 为例）
在 KFS 管控平台或配置文件中注册源端 MySQL 数据源。

<strong>关键配置</strong>：
- <strong>Server ID</strong>：若为 MySQL 集群，需确保每个节点的 `serverId` 唯一。可通过修改 `property=replicator.extractor.dbms.serverId` 解决冲突。
- <strong>异构同步配置</strong>：为避免 MySQL 解析字符串出现乱码，需设置 `enable-heterogeneous-master=true`。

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
property=replicator.extractor.dbms.serverId=1001
```

<strong>验证方法</strong>：在管控平台查看源端注册状态为“在线”。

### 步骤 2：配置目标端数据源
配置目标端 KingbaseES 的连接信息。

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

<strong>验证方法</strong>：在管控平台执行“测试连接”，确认连通性成功。

### 步骤 3：创建同步链路
在管控平台创建同步任务，指定同步范围。

<strong>关键配置</strong>：
- <strong>同步范围</strong>：通过 `property=replicator.filter.replicate.do` 指定同步的库或表。例如，`flysync.*` 表示同步 flysync 库下所有表的 DML。
- <strong>过滤规则</strong>：支持模式名、表名映射，以及基于对象类型/名称过滤 DDL。

<strong>验证方法</strong>：检查同步链路配置保存成功，状态显示为“已配置”。

### 步骤 4：启动同步进程
在管控平台启动 Extract 和 Replicator 进程。

<strong>预期结果</strong>：进程状态由 "Stopped" 变为 "Running"。
<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看 `state: ONLINE`。

## 验证测试

### 基础连通性验证
- <strong>方法</strong>：检查管控平台拓扑图，确认链路状态为绿色/正常。
- <strong>预期结果</strong>：所有节点状态显示为 `ONLINE`，无红色告警。

### 数据一致性验证
- <strong>方法</strong>：在源端 MySQL 插入测试数据。
- <strong>预期结果</strong>：目标端 KingbaseES 在 <strong>50ms</strong> 至 <strong>1s</strong> 内同步成功，数据完全一致。
- <strong>监控指标</strong>：在管控平台查看“实时同步延迟时间”和“同步成功率”。

### 断点续传验证（可选）
- <strong>方法</strong>：重启 KFS 服务或源端数据库。
- <strong>预期结果</strong>：进程恢复后，自动从断点处继续同步，<strong>无数据丢失</strong>，延迟迅速收敛。
- <strong>注意</strong>：KFS 支持数据库重启后的断点续传，以及同步软件故障自动恢复。

## 常见问题

### Q：源端 MySQL 注册时报错或数据乱码。
A：检查配置 `enable-heterogeneous-master=true`，并确保源端与目标端字符集一致。

### Q：同步进程启动失败，提示端口占用。
A：检查端口 11000 (RMI) 和 3112 (KUFL) 是否被其他进程占用，修改配置文件中的端口号。

### Q：目标端服务器 ID 冲突。
A：修改 `property=replicator.extractor.dbms.serverId`，确保集群内每个节点 ID 唯一。

### Q：同步延迟高或 CPU 占用超过 5%。
A：检查源端归档日志生成速度，优化同步规则，避免全表扫描。KFS 同步进程对源系统的 CPU 占用率应控制在 <strong>5%</strong> 以内。

### Q：无法查看同步链路日志。
A：确认 KFS 日志目录权限，检查 `kfs-server.sh` 启动参数中日志路径配置是否正确。常见日志文件包括 `fsrepsvc.log`、`failure_record_file.log`。

## 最佳实践

💡 <strong>建议</strong>：在生产环境中，务必配置<strong>资源配额</strong>，防止同步进程占用过多源端 CPU（建议控制在 5% 以内），并开启<strong>小事务合并入库</strong>功能，以提升高并发写入场景下的性能。

💡 <strong>建议</strong>：利用管控平台实时监控“最大延迟时间”和“同步成功率”，设置告警阈值。KFS 支持查看历史同步数据量、日均同步量、今日/昨日累计同步数据量等详细审计信息。

💡 <strong>建议</strong>：定期下载同步链路的日志和故障记录，进行合规性审计和故障复盘。KFS 支持查看系统故障信息（总故障数量、已处理/忽略故障个数、故障处理率），便于运维排查。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
