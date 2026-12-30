# 金仓数据库生态｜从零搭建Kingbase FlySync源端：Master配置与端口校验

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2aedef3f-639b-435f-b793-0cb327a7bc17.webp)

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的源端配置实操指南。我们将聚焦于KFS源端服务的核心角色配置、默认端口校验以及同步范围的精细化控制。通过本文档，您将掌握如何正确配置 `role=master`，识别并处理RMI与KUFL端口的连通性，并利用过滤器参数避免全量解析带来的性能损耗。<strong>操作前请确认源端数据库类型</strong>，因为不同源端（如MySQL、PostgreSQL、SQL Server等）在连接参数上存在差异，但KFS的同步服务角色定义是统一的。

## 1. 操作目标

### 1.1 本文档适用范围
本文档适用于电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的源端节点部署与配置。主要覆盖以下场景：
- <strong>源端角色定义</strong>：明确KFS源端服务必须配置为 `master` 角色。
- <strong>端口规划与校验</strong>：确认RMI端口（默认11000）和KUFL端口（默认3112）的配置与连通性检查。
- <strong>同步范围控制</strong>：通过参数配置实现指定库或表的同步，而非默认的全表解析。
- <strong>异构源端适配</strong>：针对MySQL等常见源端的特殊参数（如乱码处理、ID冲突）提供配置建议。

<strong>注意</strong>：现有公开证据主要覆盖PG、SQL Server、MariaDB等源端配置。若您的源端为Oracle，请务必查阅专门的Oracle支持文档或联系厂商确认版本兼容性，严禁直接套用本文档中的通用参数。

### 1.2 预期结果
完成本文档操作后，您将实现以下目标：
- KFS源端服务成功启动，状态显示为 `state: ONLINE`。
- 源端服务正确识别为 `master` 角色，并能通过RMI端口（11000）与管控平台通信。
- KUFL端口（3112）正常监听，用于捕获源端数据库的变更日志。
- 同步链路仅解析配置的特定对象（如 `flysync.*`），避免不必要的资源消耗。

## 2. 环境准备与前置检查

### 2.1 系统与环境要求
在开始配置前，请确保源端服务器满足以下基本要求：
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04等）。
- <strong>Java环境</strong>：KFS依赖Java运行环境，请确保已安装JDK 8或更高版本，并配置 `JAVA_HOME`。
- <strong>网络连通性</strong>：源端服务器需与KFS管控平台（默认端口8089）及目标端服务器保持网络互通。
- <strong>源端数据库支持</strong>：KFS支持多种主流关系型数据库作为源端，包括PostgreSQL、SQL Server、MariaDB、MySQL等。<strong>具体兼容性建议向厂商确认</strong>，特别是对于Oracle等特殊源端。

### 2.2 源端角色与端口预检清单
在修改配置文件前，请执行以下预检：
1. <strong>端口占用检查</strong>：
   - 检查端口 <strong>11000</strong>（RMI）是否被占用。
   - 检查端口 <strong>3112</strong>（KUFL）是否被占用。
   - 若端口被占用，需修改 `flysync.ini` 中的对应端口号，并确保防火墙放行。
2. <strong>源端数据库权限</strong>：
   - 确保同步用户（`replication-user`）具备读取源端数据库日志或变更数据的权限。
   - 对于MySQL源端，需确保 `server_id` 与KFS配置的 `serverId` 不冲突。

## 3. 安装部署与源端配置

### 3.1 配置同步服务角色为 Master
KFS通过 `flysync.ini` 配置文件定义同步服务的角色。<strong>源端必须配置为 `master`</strong>，目标端配置为 `slave`。

在 `$HOME` 目录下创建或编辑 `flysync.ini` 文件，确保源端服务段包含以下关键配置：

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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>预期结果</strong>：配置文件语法正确，无拼写错误。

### 3.2 关键端口参数确认（RMI & KUFL）
在 `[defaults]` 段中，需配置RMI端口和KUFL端口。根据官方证据，<strong>RMI端口默认为11000，KUFL端口默认为3112</strong>。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 其他HA配置...
```

<strong>验证方法</strong>：
执行 `netstat -tulnp | grep 11000` 和 `netstat -tulnp | grep 3112`，确认端口处于 `LISTEN` 状态。

⚠️ <strong>警告</strong>：请勿将HA部署中出现的 `8081` 端口误认为是源端默认端口。8081仅用于HA节点间的通信示例，源端默认RMI端口为11000，KUFL端口为3112。

### 3.3 配置同步范围过滤（以 `replicate.do` 为例）
默认情况下，KFS可能解析所有表对象，这会导致性能下降。<strong>建议通过 `property=replicator.filter.replicate.do` 参数指定同步范围</strong>。

在 `[mysql_master]` 段中，添加以下配置：
```ini
property=replicator.filter.replicate.do=flysync.*
```
此配置表示仅同步 `flysync` 库下的所有表。若需同步特定表，可调整为 `flysync.table1,flysync.table2`。

<strong>验证方法</strong>：
启动服务后，检查日志 `replicator-user.log`，确认仅捕获了指定表的DML操作。

### 3.4 特殊源端注意事项（MySQL/PG等）
不同源端在配置上存在细微差异，以下是MySQL源端的特有注意事项：

1. <strong>Server ID冲突</strong>：
   MySQL数据库本身有 `server_id` 参数，KFS也有 `serverId` 参数。<strong>两者必须唯一，不能重复</strong>。
   ```ini
   property=replicator.extractor.dbms.serverId=1001
   ```
   若源端MySQL的 `server_id` 也是1001，请修改KFS配置中的值。

2. <strong>乱码处理</strong>：
   MySQL源端在异构解析时可能出现字符串乱码。请开启以下参数：
   ```ini
   enable-heterogeneous-master=true
   ```
   该参数专门用于避免MySQL解析字符串时出现的乱码问题。

## 4. 验证测试

### 4.1 角色与端口连通性验证
完成配置后，执行以下命令验证服务状态：

```bash
cd /opt/kfs/install
./fspm validate
./fspm install
# 复制 license.dat 到 install-directory
cp license.dat /opt/kfs/install/
./replicator start
```

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service mysql_master status`，应看到输出中包含：
```
state: ONLINE
```
若状态为 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件，排查端口占用或配置错误。

### 4.2 同步链路状态检查
检查同步链路是否正常启动，并观察 `appliedLastSeqno` 是否增长。

```bash
fsrepctl status
```

<strong>预期结果</strong>：
- 链路状态为 `ONLINE`。
- `appliedLatency` 保持在较低水平。
- `appliedLastSeqno` 随源端数据变更而持续增长。

## 5. 常见问题 (FAQ)

### Q：在KFS源端配置中，`role` 参数应该填写什么值？
A：源端必须配置为 `master`。这是KFS源端同步服务的标准角色标识，目标端则配置为 `slave`。

### Q：KFS源端默认的RMI和KUFL端口是多少？如果端口被占用怎么办？
A：默认RMI端口为 <strong>11000</strong>，KUFL端口为 <strong>3112</strong>。如果端口被占用，请在 `flysync.ini` 的 `[defaults]` 和对应服务段中修改这两个端口号为其他未被占用的端口，并确保防火墙放行。

### Q：我的源端是MySQL，为什么同步过来的数据字符串会出现乱码？
A：请在KFS源端配置中开启 `enable-heterogeneous-master=true` 参数，该参数专门用于避免MySQL在异构解析时出现的字符串乱码问题。

### Q：配置KFS源端时，`serverId` 参数有什么特殊要求？
A：`serverId` 必须保证在全网唯一，且不能与源端MySQL数据库本身的 `server_id` 冲突。建议为KFS实例分配一个独立的、唯一的ID值，如1001。

### Q：KFS是否支持Oracle作为源端？
A：<strong>当前公开证据未包含Oracle源端配置信息。</strong> 现有文档主要涵盖PG、SQL Server和MariaDB源端配置。请确认您的KFS版本是否支持Oracle源端，并查阅专门的Oracle源端配置指南（如有）。严禁使用本文档中的通用参数直接配置Oracle，以免配置错误。

## 6. 最佳实践

### 6.1 端口规划建议
- <strong>避免默认端口冲突</strong>：虽然11000和3112是默认端口，但在多实例部署或已有服务占用时，建议自定义端口。
- <strong>端口白名单</strong>：确保防火墙放行RMI端口（11000/11001）、KUFL端口（3112）以及管控平台端口（8089/8090/8091）。

### 6.2 同步范围精细化控制
- <strong>最小权限原则</strong>：通过 `property=replicator.filter.replicate.do` 精确指定需要同步的库和表，避免全表解析带来的性能开销。
- <strong>定期清理日志</strong>：监控 `fsrepsvc.log` 和 `failure_record_file.log`，及时处理同步错误，避免日志文件过大影响性能。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
