# 金仓数据库生态｜Kingbase FlySync在异构数据集成场景下的部署实操

本文旨在为DBA和运维工程师提供一套<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>在异构数据集成场景下的标准化部署指南。KFS是一款面向同城/异地灾备、数据库平滑迁移/升级、数据集中共享与分发、应用上云迁移、数据库负载均衡等场景的实时数据同步产品。基于增量日志/物理日志解析技术，KFS能够实现异构数据源之间大规模增量数据的任意方向流转和实时同步。本文将以<strong>Oracle到KingbaseES</strong>的典型异构迁移场景为例，详细拆解从环境准备、安装部署、参数配置到一致性校验的全流程操作，帮助读者快速搭建高可用的数据同步链路。

## 1. 操作目标与适用环境

本次实操的核心目标是完成KFS服务的安装、基础配置及链路验证，确保源端数据库的变更能实时、准确地同步至目标端。

<strong>适用环境：</strong>
- <strong>源端数据库</strong>：多种主流关系型数据库（如Oracle、MySQL、MariaDB、SQL Server等），需具备CDC读取权限。
- <strong>目标端数据库</strong>：KingbaseES V9（需具备写入权限及DDL执行权限）。
- <strong>操作系统</strong>：Linux（CentOS 7/8 或 Ubuntu 20.04+），确保已安装JDK 8或更高版本。
- <strong>网络环境</strong>：KFS服务器需与源/目标数据库网络互通，且防火墙已开放相关端口。

<strong>关键前提</strong>：KFS作为数据同步工具，独立于数据库运行，不承载业务数据存储与查询。部署前请确保源库和目标库的字符集、时区等基础环境一致，以减少异构转换带来的潜在风险。

## 2. 环境准备

在正式安装KFS之前，必须完成以下前置检查，这是保障同步链路稳定运行的基石。

### 2.1 系统依赖与权限检查
确保服务器已安装JDK 8+。创建专用的KFS运行用户（如`kfs_user`），并赋予其安装目录的读写权限。

```bash
# 创建用户并设置密码
useradd -m kfs_user
passwd kfs_user
```

### 2.2 数据库账号权限准备
<strong>源端（以Oracle为例）</strong>：同步账号需具备读取归档日志或在线日志的权限，以及查询特定表的权限。
<strong>目标端（以KingbaseES为例）</strong>：同步账号需具备`sync_user`角色的写入权限，以及执行DDL语句的权限（若开启DDL同步）。

<strong>⚠️ 警告</strong>：请勿使用`SYS`或`SYSTEM`等超级管理员账号进行同步配置，应遵循最小权限原则，创建专用的同步账号。

### 2.3 网络连通性测试
确保KFS服务器与源/目标数据库之间的端口互通。KFS服务默认使用以下端口，需确保未被占用且防火墙已放行：
- <strong>RMI端口</strong>：默认 <strong>11000</strong>（用于服务间通信）。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>（用于日志解析通信）。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>（用于Web管理界面）。

## 3. 安装部署

KFS的安装过程标准化程度较高，主要涉及解压、初始化配置及服务启动。

### 步骤1：解压安装包
将下载好的KFS安装包上传至服务器，并在`/opt`目录下解压。

```bash
# 切换至安装目录
cd /opt
# 解压安装包（假设文件名为 kingbase_flysync.tar.gz）
tar -zxvf kingbase_flysync.tar.gz
```

<strong>预期结果</strong>：生成`bin`（脚本）、`lib`（依赖库）、`conf`（配置文件）、`data`（数据目录）等标准目录结构。

### 步骤2：初始化配置
进入安装目录，创建`flysync.ini`配置文件。该文件是KFS的核心配置，定义了源端、目标端及同步参数。

```bash
cd /opt/kfs/install
# 创建配置文件
touch flysync.ini
```

<strong>验证方法</strong>：执行`ls -l flysync.ini`确认文件已创建。

## 4. 配置步骤

配置阶段是异构同步的核心，需精确设置源端、目标端连接信息及同步范围。

### 关键配置1：定义源端与目标端
在`flysync.ini`中分别定义源端（Master）和目标端（Slave）的连接信息。以下配置示例展示了从MySQL源端到KingbaseES目标端的异构同步配置（注：若为Oracle源端，`datasource-type`需改为`oracle`，并配置相应的日志解析参数）。

```ini
[defaults]
# 基础安装路径
install-directory=/opt/kfs/install
# RMI端口，默认11000
rmi-port=11000

[mysql_master]
# 角色定义
role=master
# 源端IP
master=DB_HOST
# 数据库类型
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 同步账号信息
replication-user=sync_user
replication-password=<替换为实际密码>
# 连接端口，MySQL默认3306
replication-port=3306

[kes_slave]
# 角色定义
role=slave
# 目标端IP
master=DB_HOST
# 数据库类型
datasource-type=kingbase
# 同步账号信息
replication-user=sync_user
replication-password=<替换为实际密码>
# 连接端口，KES默认54321
replication-port=54321
```

<strong>验证方法</strong>：使用`fspm validate`命令校验配置文件的语法正确性。

```bash
# 执行配置校验
./fspm validate
```
<strong>预期结果</strong>：若无报错输出，说明配置文件语法正确；若有错误，请根据提示修正`flysync.ini`。

### 关键配置2：指定同步范围
KFS默认会解析所有表对象的DML语句，这在生产环境中可能导致性能损耗。建议通过`property=replicator.filter.replicate.do`参数精确指定同步范围。

```ini
# 在 [mysql_master] 或 [defaults] 段落下添加
# 示例：仅同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>⚠️ 警告</strong>：若未配置此参数，KFS将尝试同步源库中所有表的数据变更，请务必根据业务需求配置具体的表名或模式，避免无效数据同步。

### 关键配置3：安装与启动
配置完成后，执行安装命令并启动服务。

```bash
# 安装KFS服务
./fspm install

# 启动Replicator服务
./replicator start
```

<strong>验证方法</strong>：检查服务状态。

```bash
# 查看服务状态
./fsrepctl services
```
<strong>预期结果</strong>：输出中应包含`state: ONLINE`，表示服务已正常运行。若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`日志文件排查原因。

## 5. 验证测试

部署完成后，需通过连通性测试和数据一致性校验来验证同步链路的可用性。

### 5.1 连通性验证
使用KFS提供的工具测试与源/目标数据库的连接。

```bash
# 测试数据库连接
./fsctl test-connection -source mysql_master
./fsctl test-connection -target kes_slave
```
<strong>预期结果</strong>：返回`Connection successful`或类似成功提示。

### 5.2 数据一致性校验
KFS企业版支持多种校验模式，包括图形化界面校验、命令行校验及MD5模式校验。建议在同步稳定后，定期执行全量或抽样校验，确保数据一致性。

<strong>命令行校验示例（MD5模式）：</strong>
```bash
# 执行MD5模式校验
./fsctl verify -mode md5 -source mysql_master -target kes_slave -table flysync.test_table
```

<strong>预期结果</strong>：校验工具将比对源端和目标端的数据MD5值。若一致，输出`Consistent`；若不一致，可根据配置自动修复差异数据（需开启自动修复功能）。

<strong>💡 建议</strong>：在生产环境中，建议开启<strong>断点续传</strong>和<strong>自动恢复</strong>功能，以提高同步链路的容错能力。配置参数`repl_auto_recovery_max_attempts=30`等可确保在网络波动时自动重试，减少人工干预。

## 6. 常见问题

<strong>Q: 端口冲突导致启动失败？</strong>
A: 检查11000（RMI）和3112（KUFL）端口是否被其他进程占用。可使用`netstat -tlnp | grep 11000`查看端口占用情况，并修改`flysync.ini`中的`rmi-port`或`kufl-port`为其他可用端口。

<strong>Q: 同步范围未生效？</strong>
A: 检查`property=replicator.filter.replicate.do`参数配置格式是否正确。注意，该参数区分大小写，且需确保源库中存在对应的库和表。若配置为`flysync.*`，请确认源库中存在名为`flysync`的数据库。

<strong>Q: 异构类型转换错误？</strong>
A: 确认源端与目标端的数据类型映射配置。例如，Oracle的`CLOB`类型在MySQL中通常映射为`TEXT`。若遇到转换错误，请检查目标表结构是否与源表结构兼容，或在KFS配置中指定类型转换规则。

<strong>Q: HA集群节点无法通信？</strong>
A: 在HA部署中，需确保节点间防火墙开放了通信端口（如示例中的8081）。检查`config.properties`中的`nodeLists`配置是否正确列出了所有集群节点，且网络互通。

<strong>Q: 校验工具报错？</strong>
A: 确认数据库快照权限及网络延迟。KFS基于数据库快照进行比对，需确保同步账号具备创建和读取快照的权限。若网络延迟较大，可适当增加校验超时时间。

## 7. 最佳实践

- <strong>资源隔离</strong>：建议将KFS部署在与数据库服务器分离的独立节点上，避免同步过程争抢数据库服务器的CPU和IO资源，影响业务性能。
- <strong>增量同步优先</strong>：充分利用KFS的CDC（变更数据捕获）技术，仅同步变更数据，减少网络带宽压力和数据库负载。全量同步仅用于初始化或定期校验。
- <strong>监控告警</strong>：对同步延迟（Lag）和队列积压设置阈值告警。KFS提供`appliedLatency`等指标，可结合Prometheus+Grafana等监控工具，实现实时可视化的运维监控。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
