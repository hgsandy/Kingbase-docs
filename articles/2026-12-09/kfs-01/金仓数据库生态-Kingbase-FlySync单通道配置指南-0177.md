# 金仓数据库生态｜Kingbase FlySync单通道配置指南

本文旨在指导运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的单通道同步链路配置。单通道配置是指建立从单一源数据库实例到单一目标数据库实例的实时数据同步链路。通过正确编写 `flysync.ini` 配置文件，定义源端与目标端的连接参数、服务通信端口及数据过滤规则，即可实现稳定的异构数据同步。

## 1. 操作目标与适用环境

本指南的操作目标是完成 KFS 单通道同步链路的配置与验证。该配置适用于需要将单一数据库实例的数据实时同步至另一单一数据库实例的场景，例如主备同步、跨机房数据分发或特定业务库的实时同步。

在开始配置前，请确保已满足以下环境准备要求：
- <strong>网络连通性</strong>：源数据库和目标数据库所在服务器之间网络互通，防火墙已开放 KFS 服务所需的通信端口。
- <strong>数据库权限</strong>：源库需开启二进制日志（Binlog）或 WAL 功能（具体取决于源库类型），并为同步账号授予相应的读取权限；目标库需已创建，且同步账号具备写入权限。
- <strong>资源评估</strong>：建议参考官方硬件推荐清单或根据实际数据量级进行压测确定资源需求。

## 2. 安装部署

在配置单通道之前，需完成 KFS 软件的基础安装。请遵循以下标准命令行形态进行操作：

### 步骤 1：解压与初始化
将 KFS 安装包解压至指定目录。在 Linux 环境下，通常解压至 `/opt/kfs` 或类似路径。

```bash
tar -zxvf KFS_Linux_x86_64.tar.gz -C /opt/kfs/
```

### 步骤 2：创建配置文件
在安装用户 `$HOME` 目录下创建或复制 `flysync.ini` 配置文件。该文件是 KFS 核心配置载体。

<strong>预期结果</strong>：目录下存在 `flysync.ini` 文件，且文件内容符合 INI 格式规范。

### 步骤 3：配置校验
使用 `fspm validate` 命令校验配置文件语法。注意，该命令整行执行，不带额外参数。

```bash
fspm validate
```

<strong>验证方法</strong>：执行后若返回 `Validation successful` 或类似成功提示，说明配置文件语法无误。若报错，请根据提示修正 `flysync.ini` 中的语法错误。

⚠️ <strong>警告</strong>：在修改配置文件前，建议备份原始文件，以防配置错误导致服务无法启动。

## 3. 配置单通道链路

单通道配置的核心在于 `flysync.ini` 文件中源端（如 `[mysql_master]`）与目标端（如 `[kes_slave]`）节点的准确定义。请根据实际环境修改以下关键参数。

### 步骤 1：配置源端节点
在 `flysync.ini` 中定义源端节点。以 MySQL 源端为例，配置如下：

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
```

<strong>关键参数说明</strong>：
- `master`：源端服务器 IP 地址。
- `replication-host`：目标端数据库 IP 地址。
- `kufl-port`：KFS 服务间通信端口，<strong>默认值为 3112</strong>。

### 步骤 2：配置目标端节点
定义目标端节点。以 KingbaseES 目标端为例：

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

<strong>关键参数说明</strong>：
- `master`：指向源端节点 ID 或 IP。
- `kufl-port`：目标端 KFS 服务端口，<strong>默认值为 3113</strong>（需与源端区分，避免冲突）。
- `replication-host`：目标端数据库 IP 地址。

### 步骤 3：配置服务通信端口
确保 `rmi-port` 和 `kufl-port` 未被占用。
- `rmi-port`：KFS 实例 RMI 端口，<strong>默认值为 11000</strong>。
- `kufl-port`：KFS 服务端口，<strong>默认值为 3112</strong>。

⚠️ <strong>警告</strong>：若默认端口（11000, 3112, 3113）被其他服务占用，需修改为其他空闲端口，并确保源端和目标端的配置保持一致，否则会导致服务间通信失败。

### 步骤 4：配置同步过滤规则（可选）
通过 `property=replicator.filter.replicate.do` 参数控制同步范围。默认情况下，KFS 解析所有表对象的 DML 语句。若需指定特定库或表，可配置如下：

```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>说明</strong>：上述配置表示仅同步 `flysync` 库下的所有对象。若需同步多个库，可使用逗号分隔或通配符规则。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 4. 安装与启动

配置完成后，需执行安装并启动服务。

### 步骤 1：执行安装
使用 `fspm install` 命令将配置写入系统。

```bash
fspm install
```

<strong>预期结果</strong>：系统提示安装成功，并在 `~/.bash_profile` 中更新环境变量。

### 步骤 2：复制 License
将有效的 `license.dat` 文件复制到 KFS 的安装目录（`install-directory`）。

### 步骤 3：启动服务
使用 `replicator start` 命令启动同步服务。

```bash
replicator start
```

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，检查服务状态。

<strong>预期结果</strong>：服务状态应显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志。

## 5. 验证测试

配置生效后，需通过以下步骤验证链路连通性及数据同步效果。

### 步骤 1：检查同步链路状态
查看同步任务的状态信息。

<strong>验证方法</strong>：
- 执行 `fsrepctl status` 或查看日志 `fsrepsvc.log`。
- 确认日志中无 `ERROR` 级别报错。
- 观察 `appliedLastSeqno` 是否持续增长，`appliedLatency` 保持在较低水平。

### 步骤 2：数据一致性验证
在源库插入测试数据。

```sql
-- 在源库执行
INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_data');
```

<strong>验证方法</strong>：
- 在目标库查询该数据。
- <strong>预期结果</strong>：目标库中能实时查询到上述插入的数据，证明单通道同步链路建立成功。

### 步骤 3：检查日志文件
KFS 的主要日志文件包括 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。定期检查这些日志文件，确保无异常连接断开或同步失败记录。

## 6. 常见问题

### Q：启动失败，提示端口冲突？
A：检查 `flysync.ini` 中配置的 `kufl-port`（默认 3112）和 `rmi-port`（默认 11000）是否被其他进程占用。可使用 `netstat -tlnp` 命令查看端口占用情况，并修改为空闲端口。

### Q：连接源库失败？
A：检查 `master` IP 是否正确，以及源库同步账号是否具有读取二进制日志的权限。同时确认源库是否已开启 Binlog 或 WAL。

### Q：数据未同步？
A：检查 `property=replicator.filter.replicate.do` 过滤规则是否匹配目标表。默认解析所有表，若配置了过滤规则，请确保规则包含需要同步的对象。

### Q：如何查看同步延迟？
A：查看日志中的 `appliedLatency` 指标，或监控源端 Checkpoint 与目标端 Checkpoint 的时间差。

## 7. 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议修改默认的 `kufl-port` 和 `rmi-port`，避免使用默认端口（3112, 11000 等），以减少被扫描发现的风险，提升安全性。

💡 <strong>建议</strong>：定期轮转日志文件（如 `fsrepsvc.log`），避免日志文件过大影响磁盘性能或导致日志轮转失败。可配置日志轮转策略，保留最近 N 天的日志。

💡 <strong>建议</strong>：关于断点续传机制，KFS 支持自动恢复策略。具体参数如 `repl_auto_recovery_max_attempts` 的默认值及生效条件，建议启用默认自动恢复策略并监控重试次数。若需自定义恢复行为，请查阅最新版用户手册或联系技术支持获取详细故障恢复策略。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
