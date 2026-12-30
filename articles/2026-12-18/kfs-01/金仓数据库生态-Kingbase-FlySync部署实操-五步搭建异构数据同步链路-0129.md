# 金仓数据库生态｜Kingbase FlySync部署实操：五步搭建异构数据同步链路

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c3fd4fe4-6f7f-4e34-b58d-f27954868be3.webp)

电科金仓异构数据同步软件Kingbase FlySync（简称KFS）是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询。本文档面向已采购KFS的DBA和运维工程师，提供从环境准备到链路验证的标准部署指南。KFS支持多种主流关系型数据库及开源数据库间的实时同步，具备断点续传、数据校验及可视化监控能力。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作旨在通过命令行方式完成KFS服务的安装与基础配置，建立源端与目标端之间的数据同步链路。操作完成后，需确保同步进程状态为`ONLINE`，并能通过端到端测试验证数据一致性。

### 1.2 环境要求与前置检查
KFS软件本身对操作系统和硬件无特定强制版本要求，但需确保网络连通性。
- <strong>网络连通</strong>：源端、目标端及KFS管控节点之间需保持网络互通，确保相关端口（如RMI端口、KUFL端口、数据库端口）未被防火墙拦截。
- <strong>数据库权限</strong>：源端数据库需开启日志模式（如Oracle的归档日志、MySQL的binlog），并创建具备CDC读取权限的专用同步用户。
- <strong>资源预留</strong>：同步进程对源系统CPU占用率应控制在 <strong>5%以内</strong>，建议预留足够的内存用于事务缓存。

## 2. 安装部署实操

### 2.1 解压与目录初始化
使用具备安装权限的用户（如`kfs`）执行解压操作，并创建安装目录。

```bash
# 假设安装包为 flysync.tar.gz
tar -zxvf flysync.tar.gz -C /opt/
# 创建安装目录
mkdir -p /opt/kfs/install
```

### 2.2 关键配置文件`flysync.ini`详解
KFS的核心配置位于`flysync.ini`，需根据源端和目标端的实际网络拓扑填写。
<strong>关键配置项说明</strong>：
- `install-directory`：KFS的安装路径。
- `rmi-port`：RMI通信端口，默认 <strong>11000</strong>。
- `kufl-port`：KUFL中间件端口，默认 <strong>3112</strong>。
- `datasource-type`：数据源类型，如`mysql`、`kingbase`、`oracle`等。
- `replication-host/port/user/password`：目标端数据库的连接信息。

⚠️ <strong>警告</strong>：配置文件中涉及密码的字段，生产环境建议使用加密存储或环境变量注入，避免明文硬编码。

## 3. 配置步骤：构建同步链路

### 3.1 源端配置（Source）
在源端服务器编写`flysync.ini`，定义源数据库连接及同步过滤规则。以下以MySQL源端为例，配置同步特定库下的所有表。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000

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
# 同步范围配置：只同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 源端ServerID，需唯一
property=replicator.extractor.dbms.serverId=1001
```

### 3.2 目标端配置（Target）
在目标端服务器编写`flysync.ini`，指向源端IP，并配置目标数据库连接。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000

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

### 3.3 双向同步特殊配置
若需实现双向同步（如双活容灾），需在两端分别搭建KFS实例，并互为对方的`master`与`slave`。<strong>关键约束</strong>：必须配置`serverId`或等效的唯一标识，避免循环同步冲突。

💡 <strong>建议</strong>：在配置双向同步时，务必在两端设置不同的`serverId`，并在过滤规则中排除对方产生的事务日志，防止数据环路。

## 4. 启动与验证测试

### 4.1 服务启动与状态检查
配置完成后，需校验配置合法性并启动服务。

1. <strong>校验配置</strong>：
   ```bash
   # 进入安装目录，执行校验命令
   cd /opt/kfs/install
   ./fspm validate
   ```
   预期结果：输出`Validation passed`或类似成功提示。

2. <strong>安装服务</strong>：
   ```bash
   ./fspm install
   ```
   预期结果：服务注册成功，生成相应的系统服务脚本。

3. <strong>启动同步进程</strong>：
   ```bash
   ./replicator start
   ```

4. <strong>检查状态</strong>：
   ```bash
   # 查看服务状态，确认state为ONLINE
   ./fsrepctl services
   ```
   预期结果：输出中应包含 `state: ONLINE`。若显示`ERROR`或`OFFLINE`，请检查日志文件`fsrepsvc.log`。

### 4.2 端到端同步验证
在源端插入测试数据，观察目标端是否同步。

1. <strong>源端插入</strong>：
   ```sql
   INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_sync');
   ```
2. <strong>目标端查询</strong>：
   ```sql
   SELECT * FROM test_table WHERE id = 1;
   ```
   预期结果：目标端应能立即或极短时间内（最小延迟 <strong>50ms</strong>）查询到该条记录。

3. <strong>断点续传验证</strong>：
   模拟KFS进程停止，重启后观察日志`replicator-user.log`，确认同步位点未丢失，继续从断点处恢复同步。

## 5. 常见问题与最佳实践

### 5.1 高频故障排查（FAQ）

### Q：KFS部署对操作系统和JDK版本有哪些具体兼容性要求？
A：KFS支持主流Linux发行版（如CentOS、RedHat、Kylin等）。具体JDK版本建议参照KFS安装包内附带的`README`或联系厂商确认，通常要求JDK 1.8或以上版本。

### Q：配置`flysync.ini`时，`datasource-type`和`datasource-version`应如何准确填写？
A：`datasource-type`需严格对应数据库类型，如`mysql`、`oracle`、`kingbase`等。`datasource-version`通常可留空或填写主要版本（如`8.0`、`19c`），KFS会根据类型自动适配解析器。若遇解析异常，需查阅对应数据库的兼容性列表。

### Q：源端数据库需要开启哪些日志模式或权限才能支持CDC捕获？
A：
- <strong>Oracle</strong>：需开启归档模式（Archive Log），并授予同步用户`SELECT ANY TRANSACTION`、`FLASHBACK ANY TABLE`等权限。
- <strong>MySQL</strong>：需开启`binlog`，格式设为`ROW`，并授予`REPLICATION SLAVE`、`REPLICATION CLIENT`权限。
- <strong>KingbaseES</strong>：需开启WAL日志，并授予相应读取权限。

### Q：启动KFS服务后，如何判断进程是否正常运行且端口监听正确？
A：执行`./fsrepctl services`查看状态是否为`ONLINE`。同时使用`netstat -tlnp | grep <port>`检查RMI端口（默认11000）和KUFL端口（默认3112）是否处于监听状态。

### Q：同步链路建立后，如何快速验证数据是否从源端成功同步到目标端？
A：在源端执行少量DML操作（INSERT/UPDATE/DELETE），在目标端立即查询对应数据。同时监控`fsrepctl services`输出中的`appliedLastSeqno`是否增长，以及`appliedLatency`是否保持在毫秒级。

### 5.2 运维最佳实践

💡 <strong>建议</strong>：定期监控同步延迟（Latency）和队列积压情况。KFS支持<strong>资源配额</strong>功能，建议在高峰期限制同步进程的CPU和内存使用，避免影响源端业务性能。

💡 <strong>建议</strong>：对于大表同步，建议开启<strong>大事务分片同步</strong>和<strong>小事务合并入库</strong>特性，以提升吞吐量并减少目标端锁竞争。

💡 <strong>建议</strong>：在生产环境中，务必配置<strong>断点续传</strong>和<strong>自动恢复</strong>参数（如`repl_auto_recovery_max_attempts=30`），确保在网络抖动或服务重启后，同步链路能自动恢复，无需人工干预。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
