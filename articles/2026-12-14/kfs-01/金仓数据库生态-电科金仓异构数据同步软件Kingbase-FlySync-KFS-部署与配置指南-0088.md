# 金仓数据库生态｜电科金仓异构数据同步软件Kingbase FlySync（KFS）部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0a586f1f-5d14-4685-b895-9637092dd2a3.webp)

本文档旨在指导运维工程师完成[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的部署配置。操作目标是建立一条高可靠的异构数据实时同步链路，实现源端（如Oracle、MySQL等）到目标端（如KingbaseES、PostgreSQL等）的增量数据同步。适用环境为Linux操作系统，需确保源端数据库已开启归档日志或Binlog模式，且网络端口连通性满足要求。

## 环境准备

在开始安装前，请确认服务器满足最低硬件要求，并检查以下前置条件：
1. <strong>系统依赖</strong>：安装兼容版本的JDK环境。
2. <strong>源端配置</strong>：确认源数据库（如Oracle归档模式、MySQL Binlog模式）已开启，并创建具有日志读取权限的同步用户。
3. <strong>网络检查</strong>：确保源端、目标端与KFS服务器之间的RMI端口、KUFL端口及数据库端口双向互通。

## 安装部署

### 步骤1：解压安装包
将安装包上传至服务器指定目录，并解压。
```bash
# 解压KFS安装包
tar -zxvf KFS安装包.tar.gz
```
<strong>预期结果</strong>：生成KFS主目录及子目录结构，包含配置文件、脚本及依赖库。

### 步骤2：初始化服务配置
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
```bash
# 复制默认配置模板（如有）或新建文件
touch ~/flysync.ini
```
<strong>预期结果</strong>：配置文件创建成功，等待填入关键参数。

## 配置步骤

### 步骤1：配置 `flysync.ini` 核心参数
编辑 `flysync.ini`，配置基础服务端口及HA集群信息。
<strong>注意</strong>：管控平台默认端口8089，服务中心默认端口8090，比对服务默认端口8091。RMI端口默认11000，KUFL端口默认3112。生产环境建议自定义RMI和KUFL端口以避免冲突。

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
<strong>预期结果</strong>：配置文件语法正确，端口未被占用。

### 步骤2：配置数据源连接
在 `flysync.ini` 中分别定义源端（Master）和目标端（Slave）的连接信息。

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
# 指定同步范围，例如同步flysync库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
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
<strong>预期结果</strong>：源端与目标端连接参数配置完毕，同步范围明确。

### 步骤3：配置高可靠与容错
上述配置中已包含自动恢复参数：`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。这些参数确保节点故障重启后能自动尝试恢复连接。

<strong>预期结果</strong>：容错策略生效，支持断点续传。

## 验证测试

### 步骤1：安装并启动服务
执行安装命令，复制License文件，并启动服务。
```bash
# 1. 校验配置
fspm validate

# 2. 安装服务
fspm install

# 3. 复制License文件到安装目录
cp license.dat /opt/kfs/install/

# 4. 启动Replicator服务
replicator start
```
<strong>预期结果</strong>：服务启动无报错，进程存活。

### 步骤2：检查服务状态
使用 `fsrepctl` 命令检查服务状态。
```bash
# 检查所有服务状态
fsrepctl services

# 或检查特定服务状态
fsrepctl -service replicator status
```
<strong>预期结果</strong>：输出中包含 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，需检查日志。

### 步骤3：管控平台验证
登录可视化管控平台（默认端口8089），查看同步拓扑图。
<strong>预期结果</strong>：拓扑图中源端与目标端连接正常，同步任务状态显示为“运行中”，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在亚秒级。

### 步骤4：数据一致性校验
在源端插入测试数据，观察目标端同步延迟及数据准确性。
<strong>预期结果</strong>：目标端在极短时间内（亚秒级）同步新增数据，数据内容一致。

## 常见问题

### Q：KFS默认的RMI端口和KUFL端口是多少？生产环境建议如何修改？
A：RMI端口默认11000，KUFL端口默认3112。生产环境中，为避免端口冲突及提高安全性，建议在 `flysync.ini` 中自定义这两个端口，并确保防火墙开放新端口。

### Q：如何配置KFS以同步Oracle数据库到KingbaseES？
A：在 `flysync.ini` 的源端配置段中，设置 `datasource-type=oracle`，指定 `replication-host`、`replication-port` 及认证信息。同时确保Oracle数据库开启归档模式，并配置正确的日志解析路径。目标端配置 `datasource-type=kingbase` 并填写KingbaseES连接信息。

### Q：同步过程中如果发生网络中断，KFS是否支持断点续传？
A：是的，KFS支持断点续传。配置了 `repl_auto_recovery_max_attempts` 等参数后，网络恢复后服务会自动尝试重连并从中断点继续同步，无需重新全量搬迁。

### Q：如何在管控平台上查看实时的同步延迟和数据差异？
A：登录管控平台，进入“监控中心”或“同步任务”页面。查看 `appliedLatency` 字段获取实时延迟；若数据不一致，可查看“数据校验”模块，平台会自动检测差异并提供修复建议或报告。

### Q：如果同步某张表失败，如何将出错数据单独保存并重新搬迁？
A：KFS支持忽略错误继续同步，并将出错数据记录在 `failure_record_file.log` 中。可在管控平台查看失败详情，针对特定表使用“全量搬迁”功能重新同步，或根据错误日志修复源端/目标端数据后重试。

## 最佳实践

💡 <strong>建议</strong>：在生产环境中，<strong>务必自定义 `rmi-port` 和 `kufl-port`</strong>，避免与系统其他服务或默认端口冲突。同时，建议初期仅同步少量关键表，验证链路通畅及数据一致性后，再扩大同步范围。利用管控平台设置同步延迟和错误率告警，确保高可用性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
