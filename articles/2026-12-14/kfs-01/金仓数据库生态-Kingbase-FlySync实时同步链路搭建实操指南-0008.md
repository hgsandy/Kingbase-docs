# 金仓数据库生态｜Kingbase FlySync实时同步链路搭建实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/6d457218-5ec9-409d-8de0-c4f7bd9a69a2.webp)

本文旨在指导DBA和运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的部署、基础配置及实时同步链路验证。适用环境为Linux操作系统，已安装源端和目标端数据库（如多种主流关系型数据库、开源数据库及云数据库等）。通过本指南，您将掌握KFS的安装流程、核心参数配置及故障排查方法，确保异构数据平台间实现实时、增量数据同步。

## 1. 环境准备与端口规划

在开始安装前，需确保目标服务器满足基本的系统资源要求。KFS同步进程对源系统的CPU占用率通常控制在5%以内，但需根据实际数据吞吐量预留足够的磁盘I/O和网络带宽。

<strong>前置检查清单：</strong>
1. <strong>日志模式检查</strong>：源端数据库必须开启归档日志模式（如Oracle的Archive Log，MySQL的Binlog），这是增量同步的基础。
2. <strong>网络连通性</strong>：确保KFS服务器、源端数据库服务器、目标端数据库服务器之间网络互通。
3. <strong>依赖组件</strong>：确保系统已安装Java运行环境（具体版本需参考安装包说明）。

<strong>端口规划：</strong>
KFS依赖多个内部通信端口，需在防火墙中开放相应端口。
- <strong>源端RMI端口</strong>：默认 <strong>11000</strong>。用于源端服务与主控服务通信。
- <strong>目标端KUFL端口</strong>：默认 <strong>3112</strong>。用于中间文件传输。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

⚠️ <strong>警告</strong>：请确保所有相关配置文件同步更新，并验证防火墙策略。

## 2. 安装部署

KFS的安装过程标准化，主要通过命令行工具完成。请确保以非root用户（如`kfsadmin`）执行以下操作。

### 步骤1：解压安装包
将KFS安装包上传至服务器，并解压至指定目录。
```bash
# 示例命令，具体解压参数视安装包格式而定
tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/
```
<strong>预期结果</strong>：`/opt/kfs/`目录下生成完整的KFS安装目录结构。

### 步骤2：初始化配置
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是KFS的核心配置文件，所有服务参数均在此定义。
```bash
# 创建配置文件
touch ~/flysync.ini
```

### 步骤3：服务安装与License部署
使用`fspm`工具进行服务安装，并部署License文件。
```bash
# 进入安装目录
cd /opt/kfs/install

# 执行安装（需根据实际路径调整）
./fspm install

# 复制License文件到安装目录
cp license.dat /opt/kfs/install/
```
<strong>预期结果</strong>：`fspm install` 执行无报错，安装目录下生成相应的服务脚本和配置文件。

## 3. 配置同步链路

配置的核心在于 `flysync.ini`。以下提供一个典型的异构同步配置模板（源端MySQL，目标端KingbaseES）。

### 配置模板
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 若启用HA，需配置以下HA相关参数
# repl_ha_cluster_mode=true
# repl_ha_local_cluster_group_id=kfsha_target
# repl_ha_local_cluster_server_lists=DB_HOST:8081::100
# repl_ha_local_cluster_node_id=DB_HOST:8081::100
# repl_ha_master_cluster_group_id=kfsha_source
# repl_ha_master_cluster_server_lists=DB_HOST:8081::100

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

### 关键参数说明
1. <strong>角色定义</strong>：`role=master` 表示源端，`role=slave` 表示目标端。
2. <strong>连接信息</strong>：`replication-host`、`replication-port`、`replication-user` 和 `replication-password` 用于连接源端数据库。
3. <strong>同步范围</strong>：`property=replicator.filter.replicate.do=flysync.*` 定义了同步的表范围，此处示例为同步 `flysync` 模式下的所有表。
4. <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts=30` 等参数控制断点续传的尝试次数和间隔。
   - <strong>注意</strong>：手册中的 `100/10s/300s` 为示例值，实际部署中请使用默认值 <strong>30/60s/300s</strong> 或根据业务容忍度调整。

⚠️ <strong>警告</strong>：修改配置前请备份原文件。确保源端数据库用户具备读取日志和表的权限（如Oracle的 `SELECT ANY TABLE`）。

## 4. 启动与验证

配置完成后，启动KFS服务并验证链路状态。

### 步骤1：启动服务
```bash
# 启动Replicator服务
replicator start
```

### 步骤2：验证状态
使用 `fsrepctl` 命令检查服务状态。
```bash
# 查看服务状态
fsrepctl services
```
<strong>预期结果</strong>：
- 服务状态显示为 `state: ONLINE`。
- 日志文件 `fsrepsvc.log` 中无 `ERROR` 级别报错。
- 若配置了HA，需确保集群中半数以上节点在线，否则不会发生主备切换。

### 步骤3：功能验证
1. <strong>源端操作</strong>：在源端数据库执行 `INSERT` 或 `UPDATE` 操作。
2. <strong>目标端检查</strong>：查询目标端数据库，确认数据是否同步。
3. <strong>延迟监控</strong>：企业版支持最小数据同步延迟 <strong>50ms</strong>，可通过监控工具观察 `appliedLatency` 指标。

<strong>验证方法</strong>：执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全就绪，超时将返回错误。

## 5. 常见问题排查

### Q：源端日志解析失败
<strong>A</strong>：通常因源端归档日志未开启或同步用户权限不足导致。请检查Oracle的Archive Log状态或MySQL的Binlog配置，并确保用户拥有读取日志的权限。

### Q：连接超时（Port 11000/3112）
<strong>A</strong>：检查防火墙是否放行RMI端口（默认11000）和KUFL端口（默认3112）。使用 `telnet <IP> <PORT>` 测试连通性，并核对 `flysync.ini` 中的端口配置是否与源端一致。

### Q：数据同步延迟高
<strong>A</strong>：延迟高可能源于网络波动或目标端写入压力大。建议检查网络带宽，优化目标端索引，并适当调整KFS的线程池配置以利用多线程并行解析能力。

### Q：表名大小写不一致导致同步失败
<strong>A</strong>：源端和目标端数据库的大小写敏感策略不同可能导致对象识别失败。可在 `flysync.ini` 中配置 `case_insensitive` 或表名映射规则来解决。

### Q：KFS服务启动失败
<strong>A</strong>：常见原因包括环境变量未生效或端口被占用。请重新 `source` 环境变量，并使用 `netstat -anp | grep <PORT>` 检查端口占用情况。

## 6. 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议定期测试断点续传功能，确保在意外中断后能快速恢复同步。同时，启用可视化监控工具，设置同步延迟阈值告警（如超过1分钟），以便及时发现异常。对于高并发场景，可利用KFS的多线程并行解析能力，合理调整线程池大小以匹配源端日志生成速度，从而提升同步性能。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
