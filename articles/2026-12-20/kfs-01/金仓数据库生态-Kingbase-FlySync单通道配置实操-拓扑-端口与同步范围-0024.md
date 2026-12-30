# 金仓数据库生态｜Kingbase FlySync单通道配置实操：拓扑、端口与同步范围

本文面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份<strong>“跟着做就能跑通”</strong>的单通道配置指南。单通道是KFS最基础的同步拓扑，适用于从源数据库实时同步数据到目标数据库的标准链路搭建。通过本文，您将掌握源端（Master）与目标端（Slave）的角色定义、网络端口规划（区分HA与非HA模式）、同步范围过滤规则以及链路验证方法。

## 操作目标

在开始配置前，请确认您的操作目标：搭建一条<strong>单向、实时</strong>的数据同步链路。KFS单通道配置的核心在于明确源端与目标端的角色，正确区分HA集群与非HA单机模式的端口策略，并通过过滤参数精确控制同步范围，避免全量数据同步导致的带宽瓶颈。

## 环境准备

在部署KFS之前，请确保满足以下前置条件：

1.  <strong>系统依赖</strong>：源端和目标端服务器需安装兼容版本的JDK（通常要求JDK 8或以上），并确保时区设置一致。
2.  <strong>网络连通性</strong>：源端与目标端之间需保持网络互通。根据部署模式（HA或非HA），需开放相应的通信端口（详见下文端口规划）。
3.  <strong>数据库账号</strong>：源端数据库需具备用于读取日志或CDC数据的专用账号（如`sync_user`），目标端数据库需具备写入权限。
4.  <strong>安装目录权限</strong>：确保安装用户（如`kfs`）对`$HOME`目录及安装目录拥有读写权限。

## 安装部署

KFS的安装部署遵循标准命令行形态，请严格按照以下步骤执行。

### 1. 解压与初始化

将安装包解压至目标目录，并在安装用户`$HOME`下创建`flysync.ini`配置文件。

```bash
# 假设安装包为 flysync.tar.gz
tar -zxvf flysync.tar.gz -C /opt/kfs/

# 进入安装目录
cd /opt/kfs/install

# 在 $HOME 下创建配置文件
touch ~/flysync.ini
```

### 2. 校验与安装

执行`fspm validate`校验配置文件语法，随后执行`fspm install`完成服务注册。

```bash
# 校验 flysync.ini 配置
fspm validate

# 安装 KFS 服务
fspm install
```

⚠️ <strong>警告</strong>：`fspm validate`仅校验`flysync.ini`语法，<strong>不带</strong>安装包或目录参数。若校验失败，请检查INI文件中的键值对格式。

### 3. 部署License

将获取的`license.dat`文件复制到KFS的安装目录下。

```bash
cp license.dat /opt/kfs/install/
```

### 4. 启动服务

启动Replicator服务，并验证状态。

```bash
# 启动 replicator 服务
replicator start

# 验证服务状态，应看到 state: ONLINE
fsrepctl services
```

## 配置步骤（核心）

单通道配置的核心在于`flysync.ini`文件。请根据部署模式（HA集群或单机）选择对应的配置模板。

### 4.1 角色定义与拓扑配置

KFS单通道拓扑中，源端服务角色配置为`master`，目标端配置为`slave`。

<strong>源端（Master）配置示例：</strong>

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 非HA模式下，HA相关参数可留空或按实际集群配置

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

<strong>目标端（Slave）配置示例：</strong>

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

> <strong>验证方法</strong>：配置完成后，执行`fspm validate`，若无报错则说明INI语法正确。

### 4.2 端口规划：HA集群 vs 非HA实例

端口配置是单通道连通性的关键，<strong>HA模式与非HA模式的默认端口完全不同</strong>，请勿混淆。

#### 非HA模式（单机/独立实例）

在非HA模式下，KFS实例使用独立的RMI和KUFL端口。

*   <strong>RMI端口 (`rmi-port`)</strong>：默认值为 <strong>11000</strong>。用于服务间注册与发现。
*   <strong>KUFL端口 (`kufl-port`)</strong>：默认值为 <strong>3112</strong>（源端）或 <strong>3113</strong>（目标端）。用于端到端的数据传输。

⚠️ <strong>警告</strong>：若使用非HA模式，请确保防火墙开放了`11000`和`3112/3113`端口。

#### HA模式（高可用集群）

若部署HA集群，需额外配置`config.properties`和`flysync.ini`中的HA参数。

1.  <strong>`config.properties`</strong>（位于HA包conf目录）：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

*   <strong>端口格式</strong>：`nodeId`和`nodeLists`中的端口格式为`IP:PORT::PRIORITY`。
*   <strong>示例端口</strong>：HA集群节点间通信示例端口为 <strong>8081</strong>。
*   <strong>虚拟节点</strong>：若需参与仲裁但不承载同步，端口可写为`-1`（如`DB_HOST:-1::0`）。

2.  <strong>`flysync.ini`中的HA参数</strong>：

```ini
[defaults]
# ... 其他参数
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

> <strong>注意</strong>：`repl_ha_local_cluster_*`指向目标端集群，`repl_ha_master_cluster_*`指向源端集群，两者不得混列。

### 4.3 同步范围过滤：精准控制数据流

为避免同步全量数据导致带宽瓶颈，必须通过`property=replicator.filter.replicate.do`参数指定同步范围。

*   <strong>语法格式</strong>：`库名.表名`
*   <strong>示例</strong>：`flysync.*` 表示同步`flysync`库下的所有表。
*   <strong>多库/多表</strong>：可使用逗号分隔，如`db1.*,db2.table_a`。

💡 <strong>建议</strong>：在生产环境中，<strong>显式指定同步范围</strong>而非使用通配符`*`，以减少不必要的日志解析开销并提高安全性。

## 验证测试

配置完成后，请按以下步骤验证链路连通性与同步状态。

### 1. 检查服务状态

执行以下命令，确认Replicator服务状态为`ONLINE`。

```bash
fsrepctl services
```

<strong>预期结果</strong>：
```text
SERVICE_NAME    STATE
replicator      ONLINE
```

### 2. 检查同步进度与延迟

查看同步日志，确认数据正在传输且延迟在可接受范围内。

```bash
tail -f /opt/kfs/install/logs/replicator-user.log
```

<strong>关键指标</strong>：
*   <strong>`appliedLastSeqno`</strong>：应持续增长。
*   <strong>`appliedLatency`</strong>：应保持在较低水平（如毫秒级或秒级，视网络而定）。

### 3. 验证数据一致性

在源端插入测试数据，观察目标端是否实时出现。

```sql
-- 源端执行
INSERT INTO flysync.test_table VALUES (1, 'test_data');

-- 目标端查询
SELECT * FROM flysync.test_table;
```

<strong>预期结果</strong>：目标端应能查询到刚插入的记录。

## 常见问题

### Q: 配置时HA集群和非HA模式的端口有什么区别？
A: HA集群模式下，节点配置格式为`IP:PORT::PRIORITY`，示例默认端口为`8081`；非HA（单机）模式下，`rmi-port`默认为`11000`，端到端传输端口`kufl-port`默认为`3112`。请根据实际部署模式选择。

### Q: 如何只同步某个特定数据库下的表？
A: 在配置文件中修改`replicator.filter.replicate.do`参数。例如，若需同步名为`testdb`的数据库，配置为`testdb.*`。注意语法需符合KFS过滤规则。

### Q: 配置完`flysync.ini`后如何重启生效？
A: 修改`$HOME/flysync.ini`后，需重启对应的KFS服务进程。建议先停止服务，再启动服务以加载新配置。

### Q: 源端和目标端的角色可以互换吗？
A: 不可以。在单通道同步中，源端必须配置为`master`，目标端必须配置为`slave`。角色定义错误会导致同步链路无法建立或数据流向异常。

### Q: 防火墙需要开放哪些端口？
A: 需根据部署模式开放对应端口。若为非HA模式，需开放`11000`（RMI通信）和`3112`（数据同步）；若为HA模式，需开放集群间通信端口（如`8081`）及数据同步端口。

## 最佳实践

💡 <strong>建议</strong>：
1.  <strong>显式指定端口</strong>：生产环境建议显式指定`rmi-port`和`kufl-port`，而非依赖默认值，以避免与其他服务冲突。
2.  <strong>恢复参数调优</strong>：KFS的恢复参数默认值为`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。若网络不稳定，可适当增加`repl_auto_recovery_max_attempts`，但需根据实际场景调整，<strong>示例值仅供参考</strong>。
3.  <strong>日志监控</strong>：定期监控`fsrepsvc.log`和`failure_record_file.log`，及时发现同步异常。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
