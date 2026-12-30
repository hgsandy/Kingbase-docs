# 金仓数据库生态｜Kingbase FlySync单通道配置：核心参数与实操指南

本指南面向已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操手册。我们将重点讲解在<strong>单通道同步模式</strong>下，如何通过修改核心配置文件 `flysync.ini`，建立源端（Master）与目标端（Slave）之间的稳定连接。

<strong>适用环境</strong>：
- <strong>场景</strong>：测试环境验证、低并发数据同步、非高可用要求的生产环境。
- <strong>产品</strong>：KFS（独立于数据库运行的数据同步软件，不承载业务数据存储与查询）。

<strong>操作目标</strong>：
1. 正确配置 `flysync.ini` 中的基础环境、源/目标端角色及数据库连接信息。
2. 设置同步过滤规则，精确控制同步的库表范围。
3. 启动服务并验证同步链路状态，确保数据实时同步。

---

## 1. 操作目标与环境准备

在开始配置前，请确保服务器环境满足以下基础要求。单通道配置虽然结构简单，但网络连通性和权限管理是同步成功的前提。

### 1.1 适用场景

单通道模式适用于对高可用性要求不高，或仅需进行数据抽取、测试验证的场景。<strong>注意：KFS 是数据同步工具，与 KingbaseES 数据库内核是不同产品。</strong>

### 1.2 前置检查清单（端口与权限）

请确认以下端口未被占用，且防火墙已放行：
- <strong>RMI 端口</strong>：默认 `11000`（用于 KFS 内部组件通信）。
- <strong>KUFL 端口</strong>：默认 `3112`（用于源端与 KFS 实例间的 CDC 数据捕获）。
- <strong>数据库端口</strong>：源端数据库（如 MySQL `3306`）和目标端数据库（如 KingbaseES `54321`）端口需互通。

⚠️ <strong>警告</strong>：请确保执行安装的用户对安装目录拥有读写权限，否则后续 `fspm install` 步骤将失败。

---

## 2. KFS 单通道安装与初始化

KFS 的安装过程标准化，主要涉及解压、配置初始化及服务启动。

### 2.1 解压与目录结构说明

将安装包解压至指定目录，例如 `/opt/kfs/install`。安装目录下应包含 `bin`、`conf`、`lib` 等标准子目录。

### 2.2 初始化同步服务

在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是单通道配置的核心文件。

<strong>步骤 1：编写 `flysync.ini` 基础配置</strong>

在 `flysync.ini` 中，首先定义 `[defaults]` 段，指定安装路径和环境变量文件。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
# RMI 端口，默认 11000，若冲突请修改为可用端口
rmi-port=11000
```

<strong>步骤 2：执行校验与安装</strong>

使用 `fspm` 工具进行配置校验和安装。`fspm validate` 仅校验 `flysync.ini` 语法，不带任何参数。

```bash
# 1. 校验配置文件语法
fspm validate

# 2. 执行安装，生成 profile-script 等必要文件
fspm install
```

<strong>预期结果</strong>：
- `fspm validate` 无报错输出。
- `fspm install` 完成后，`~/.bash_profile` 中应包含 KFS 的环境变量配置。

<strong>验证方法</strong>：
执行 `source ~/.bash_profile` 后，检查 `echo <install-directory>` 是否指向安装目录。

---

## 3. 核心配置步骤（flysync.ini）

单通道配置的关键在于 `flysync.ini` 中源端（Master）和目标端（Slave）段的详细定义。

### 3.1 基础环境参数配置

在 `[defaults]` 段中，除了安装目录，还需配置 RMI 端口。若使用默认端口 `11000`，可省略或显式声明。

### 3.2 源端（Master）关键参数详解

源端负责捕获数据变更。以下是一个典型的 MySQL 源端配置示例：

```ini
[mysql_master]
role=master
# 源端 KFS 服务所在服务器的 IP
master=DB_HOST
# 当前服务器 IP
members=DB_HOST
# KUFL 端口，默认 3112
kufl-port=3112
# 源端数据库连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<您的密码>
datasource-type=mysql
# MySQL 配置文件路径，用于解析字符集等
datasource-mysql-conf=/etc/my.cnf
# 启用异构主库支持，避免 MySQL 到 Kingbase 同步时的字符串乱码
enable-heterogeneous-master=true
# 指定同步范围：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 源端 MySQL 节点 ServerId，必须唯一
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值，默认 repl_auto_recovery_max_attempts=30, delay=60s, reset=300s）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键点说明</strong>：
- <strong>`role=master`</strong>：明确标识该节点为数据源。
- <strong>`enable-heterogeneous-master=true`</strong>：在 MySQL 到 Kingbase 的异构同步中，此参数至关重要，可有效解决字符集解析导致的乱码问题。
- <strong>`property=replicator.filter.replicate.do`</strong>：控制同步对象范围。`flysync.*` 表示同步 `flysync` 库下的所有表。

### 3.3 目标端（Slave）关键参数详解

目标端负责接收并应用数据变更。以下是 KingbaseES 目标端的配置示例：

```ini
[kes_slave]
role=slave
# 指向源端 KFS 服务的 IP
master=DB_HOST
# 源端 KFS 的 KUFL 端口，需与源端配置一致
master-kufl-port=3112
# 当前服务器 IP
members=DB_HOST
# 目标端 KUFL 端口
kufl-port=3113
# 目标端数据库连接信息
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<您的密码>
datasource-type=kingbase
# 目标端数据库版本
datasource-version=8
# 目标端数据库名称
kingbase-dbname=flysync_db
```

<strong>关键点说明</strong>：
- <strong>`role=slave`</strong>：明确标识该节点为数据接收方。
- <strong>`master-kufl-port`</strong>：必须与源端 `[mysql_master]` 段中的 `kufl-port` 保持一致，确保 KFS 实例间通信正常。

### 3.4 同步过滤与性能调优参数

除了基本的库表过滤，还可配置以下参数优化性能或跳过特定检查：

- <strong>大小写转换</strong>：`property=replicator.filter.casetransform.to_upper_case=true`（如需统一大写）。
- <strong>行批处理优化</strong>：`property=replicator.applier.dbms.maxRowBatchSize=5000`（示例值，可根据性能调整）。
- <strong>跳过验证</strong>：`skip_validation_check=MySQLDumpCheck,MySQLPermissionsCheck`（仅在测试环境或确认权限无误时使用，生产环境需谨慎）。

---

## 4. 启动服务与链路验证

配置完成后，启动同步服务并验证链路状态。

### 4.1 启动 KFS 同步服务

使用 `replicator` 命令启动服务。

```bash
# 启动同步服务
replicator start
```

### 4.2 验证同步状态（核心指标检查）

启动后，使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看服务状态
fsrepctl services
```

<strong>预期结果</strong>：
- 输出中应包含 `state: ONLINE`。
- 观察 `appliedLastSeqno` 是否持续增长，`appliedLatency` 保持在较低水平。

<strong>验证方法</strong>：
1. 在源端 MySQL 的 `flysync` 库中插入一条测试数据。
2. 在目标端 KingbaseES 中查询同一表，确认数据已同步。
3. 查看日志文件 `fsrepsvc.log` 和 `replicator-user.log`，确保无 `ERROR` 级别报错。

---

## 5. 常见问题排查

### 5.1 连接超时或拒绝连接

- <strong>现象</strong>：服务启动后状态为 `OFFLINE` 或 `ERROR`，日志显示连接超时。
- <strong>排查</strong>：
  1. 检查 `replication-host` 和 `replication-port` 是否正确，源/目标数据库是否允许 KFS 服务器 IP 访问。
  2. 检查防火墙是否放行 RMI (`11000`) 和 KUFL (`3112/3113`) 端口。
  3. 确认 `master-kufl-port` 与源端 `kufl-port` 一致。

### 5.2 同步乱码或类型不匹配

- <strong>现象</strong>：数据同步成功，但中文字符显示为乱码。
- <strong>排查</strong>：
  1. 确保源端 `flysync.ini` 中 `[mysql_master]` 段已设置 `enable-heterogeneous-master=true`。
  2. 检查源端 `datasource-mysql-conf` 指向的 `my.cnf` 中字符集配置是否正确。

### 5.3 端口冲突处理

- <strong>现象</strong>：启动时报端口占用错误。
- <strong>排查</strong>：
  1. 修改 `flysync.ini` 中的 `rmi-port`（默认 `11000`）和 `kufl-port`（默认 `3112`）为其他可用端口。
  2. 若修改了端口，需确保所有相关配置（如 `master-kufl-port`）同步更新。

---

## 6. 最佳实践建议

💡 <strong>建议</strong>：在生产环境部署前，务必使用 `fspm validate` 进行配置校验，并先在测试环境验证 `replicator.filter.replicate.do` 定义的同步范围是否符合预期，避免误同步大表或无关数据。

💡 <strong>建议</strong>：对于异构同步（如 MySQL 到 Kingbase），建议始终启用 `enable-heterogeneous-master=true`，以规避潜在的字符集解析风险。

💡 <strong>建议</strong>：定期监控 `appliedLatency` 指标，若延迟持续升高，可尝试调整 `maxRowBatchSize` 等性能参数，或检查源端数据库负载。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
