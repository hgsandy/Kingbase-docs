# 金仓数据库生态｜Kingbase FlySync异构数据同步：环境搭建与参数配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/aa62371f-e5fd-4733-b5af-27fdb012a206.webp)

本文档旨在指导已采购电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的DBA和运维工程师，快速完成KFS的安装部署、核心参数配置及同步链路验证。KFS是基于物理日志解析技术（CDC）的异构数据同步平台，支持多种主流数据库及数据源间的实时/增量同步。通过本文档，读者将掌握从基础环境检查到服务状态验证的全流程操作，确保同步链路稳定运行。

## 操作目标与环境准备

### 1.1 本文档适用范围与目标

本指南适用于需要进行异构数据实时同步、容灾备份或数据集中共享场景的运维人员。操作目标包括：
1. 完成KFS服务端的基础安装与环境检查。
2. 配置RMI端口（默认11000）和KUFL端口（默认3112），确保服务端口无冲突。
3. 配置源端（Master）与目标端（Slave）连接信息及同步范围。
4. 验证Replicator服务状态为`ONLINE`，并确认同步链路通畅。

### 1.2 系统与环境前置检查清单

在开始安装前，请确保目标服务器满足以下基础条件：
- <strong>操作系统</strong>：支持主流Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04等）。
- <strong>Java环境</strong>：确保系统已安装兼容版本的JDK（通常建议JDK 8或更高版本），并正确配置`JAVA_HOME`环境变量。
- <strong>端口可用性</strong>：检查以下默认端口是否被占用，若冲突需修改`flysync.ini`中的对应配置：
  - <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
  - <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于日志捕获与传输。
  - <strong>管控平台端口</strong>：默认 <strong>8089</strong>，用于Web管理界面访问。
  - <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
  - <strong>比对服务端口</strong>：默认 <strong>8091</strong>。
- <strong>网络连通性</strong>：确保源数据库服务器与KFS服务器、目标数据库服务器与KFS服务器之间网络互通，且数据库监听端口（如Oracle 1521, MySQL 3306, Kingbase 54321等）对KFS服务器开放。

⚠️ <strong>警告</strong>：请勿使用已被其他服务占用的端口，否则会导致KFS服务启动失败或通信异常。

## 安装部署指南

### 2.1 服务端安装与目录结构

KFS采用命令行方式进行部署，核心组件包括管控平台、服务中心、比对服务和同步程序（Replicator）。

1. <strong>解压安装包</strong>：
   将下载的安装包解压至指定目录，例如 `/opt/kfs/`。

2. <strong>创建配置文件</strong>：
   在安装用户（如`kfs`用户）的 `$HOME` 目录下创建 `flysync.ini` 文件。该文件是KFS的核心配置入口，所有服务参数均在此定义。

   ```ini
   [defaults]
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   ```

3. <strong>校验配置</strong>：
   使用 `fspm` 工具校验配置文件语法是否正确。此步骤不带任何参数，仅校验 `flysync.ini` 的格式。

   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：若无报错，输出显示校验通过；若有错误，请根据提示修正 `flysync.ini`。

4. <strong>执行安装</strong>：
   执行安装命令，将服务注册到系统中。

   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：安装脚本会自动更新 `profile-script` 指定的环境变量，并生成相应的服务启动脚本。

5. <strong>部署License</strong>：
   将获取的 `license.dat` 文件复制到 `install-directory` 目录下。

   ```bash
   cp license.dat /opt/kfs/install/
   ```

### 2.2 基础服务配置（端口与角色）

KFS采用主从架构，源端配置为 `master` 角色，目标端配置为 `slave` 角色。每个角色需独立配置 `flysync.ini`。

<strong>源端配置示例（MySQL Master）：</strong>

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
```

<strong>目标端配置示例（KingbaseES Slave）：</strong>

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

<strong>关键配置项说明：</strong>
- `role`：定义节点角色，源端为 `master`，目标端为 `slave`。
- `replication-host/port/user/password`：指向实际数据库的连接信息。
- `datasource-type`：指定数据源类型，如 `mysql`、`kingbase`、`oracle` 等。
- `kufl-port`：KUFL监听端口，源端和目标端需确保端口不冲突。

## 关键参数配置实操

### 3.1 数据源连接配置

在 `flysync.ini` 中，需准确填写源端和目标端的数据库连接信息。对于异构同步（如MySQL到KingbaseES），需特别注意字符集和驱动兼容性。

- <strong>源端连接</strong>：确保 `replication-user` 拥有足够的权限读取日志（如MySQL的 `REPLICATION CLIENT` 和 `REPLICATION SLAVE` 权限）。
- <strong>目标端连接</strong>：确保 `replication-user` 拥有写入目标库的权限。

### 3.2 同步范围与特殊参数处理

默认情况下，KFS可能同步所有库表。通过配置过滤参数，可以精确控制同步范围。

1. <strong>指定同步表/库</strong>：
   使用 `property=replicator.filter.replicate.do` 参数指定需要同步的对象。例如，只同步 `flysync` 库下的所有表：

   ```ini
   property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
   ```
   <strong>预期结果</strong>：Replicator 仅捕获并传输符合该规则的数据变更。

2. <strong>解决MySQL ServerID冲突</strong>：
   当源端MySQL存在多个节点（如MGR集群）时，需为每个KFS实例配置唯一的 `serverId`，避免冲突：

   ```ini
   property=replicator.extractor.dbms.serverId=1001
   ```

3. <strong>处理异构乱码</strong>：
   在MySQL作为源端时，建议启用异构主库解析优化，避免字符串解析乱码：

   ```ini
   enable-heterogeneous-master=true
   ```

💡 <strong>建议</strong>：在生产环境中，<strong>务必通过 `property` 参数精确控制同步范围</strong>，避免全库同步带来的网络带宽压力和目标库负载风险。

## 验证测试与链路检查

### 4.1 服务状态验证

安装并配置完成后，需启动Replicator服务并验证其状态。

1. <strong>启动服务</strong>：

   ```bash
   replicator start
   ```

2. <strong>检查服务状态</strong>：
   使用 `fsrepctl` 命令查看服务状态。

   ```bash
   fsrepctl services
   ```
   或针对特定服务检查：

   ```bash
   fsrepctl -service replicator status
   ```

   <strong>预期结果</strong>：
   - 输出中应包含 `state: ONLINE`。
   - 若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `replicator-user.log` 排查原因。
   - 确认 `appliedLastSeqno` 数值在数据变化时持续增长，且 `appliedLatency` 保持在较低水平（亚秒级）。

3. <strong>等待服务就绪</strong>：
   在脚本自动化部署中，可使用以下命令等待服务进入在线状态：

   ```bash
   fsrepctl wait -state ONLINE -limit 300
   ```

### 4.2 同步功能连通性测试

1. <strong>源端写入测试数据</strong>：
   在源数据库（如MySQL）中执行简单的插入操作。

   ```sql
   INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_sync');
   ```

2. <strong>目标端验证数据</strong>：
   在目标数据库（如KingbaseES）中查询对应表。

   ```sql
   SELECT * FROM flysync.test_table WHERE id = 1;
   ```

   <strong>预期结果</strong>：
   - 目标端应能立即或亚秒级内看到插入的数据。
   - 若数据未同步，请检查网络连通性、端口配置及日志中的错误信息。

## 常见问题与快速排查

### Q：KFS的RMI端口和KUFL端口默认是多少？如果冲突如何修改？
<strong>A</strong>：RMI端口默认为 <strong>11000</strong>，KUFL端口默认为 <strong>3112</strong>。若端口冲突，请修改 `flysync.ini` 中对应服务段（如 `[defaults]` 或 `[mysql_master]`）的 `rmi-port` 或 `kufl-port` 值，并重启相关服务。

### Q：在异构同步中，源端和目标端分别应该配置为什么角色？
<strong>A</strong>：源端配置为 `role=master`，目标端配置为 `role=slave`。这是KFS基于CDC技术进行日志捕获和回放的标准架构。

### Q：如何指定只同步特定的数据库表，而不是全库同步？
<strong>A</strong>：在 `flysync.ini` 的配置段中添加 `property=replicator.filter.replicate.do=库名.表名` 或 `property=replicator.filter.replicate.do=库名.*` 来指定同步范围。

### Q：当源端MySQL存在多个节点导致serverId冲突时，KFS如何配置？
<strong>A</strong>：在源端配置段中添加 `property=replicator.extractor.dbms.serverId=<唯一整数>`，确保每个KFS实例的serverId唯一。

### Q：如何验证KFS服务已正常启动且具备同步能力？
<strong>A</strong>：执行 `fsrepctl services`，确认状态为 `state: ONLINE`。同时观察 `appliedLastSeqno` 是否随源端数据变更而增长，并通过 `appliedLatency` 评估延迟。

## 最佳实践建议

💡 <strong>建议</strong>：在生产环境中，<strong>建议启用HA（高可用）集群部署</strong>，至少配置2台机器加1个虚拟节点，以确保单点故障时同步服务不中断。同时，定期使用KFS提供的比对服务对源端和目标端数据进行一致性校验，确保数据零差异。

💡 <strong>建议</strong>：对于大表同步，<strong>建议先进行全量数据搬迁，再开启增量同步</strong>，以避免增量同步初期产生大量回放日志，影响性能。全量搬迁性能受硬件影响较大，建议根据实际环境进行压测评估。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
