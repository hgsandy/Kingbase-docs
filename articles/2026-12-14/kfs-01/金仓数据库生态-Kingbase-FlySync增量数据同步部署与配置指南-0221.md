# 金仓数据库生态｜Kingbase FlySync增量数据同步部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ba25a83b-1ff5-488c-a8b0-a45d44c4f26b.webp)

本文旨在指导已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，在异构数据环境下完成增量同步链路的部署与验证。KFS通过[物理日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，实现数据在不同平台间的任意方向按需流转，保证<strong>数据不丢失、状态可监控、流转量可统计、一致性可保障</strong>。本文涵盖从环境准备、安装部署到配置验证的全流程操作，确保用户能够“跟着做就能跑通”增量同步链路。

## 1. 操作目标与适用环境

本指南的操作目标是完成KFS服务的安装，并配置源端到目标端的增量同步任务。适用环境包括实时数据同步、异地容灾、数据集中共享以及云迁移等场景。

在开始之前，请确认以下适用环境：
*   <strong>操作系统</strong>：Linux操作系统基础环境。
*   <strong>源端数据库</strong>：需开启归档模式及补充日志（Supplemental Logging），确保物理日志可被解析。
*   <strong>目标端数据库</strong>：已创建好接收数据的库表结构。
*   <strong>网络环境</strong>：源端与目标端网络互通，且防火墙已开放KFS所需的通信端口。

## 2. 安装部署

KFS的安装基于命令行工具 `fspm`，请确保以安装用户身份执行以下操作。

### 步骤1：解压安装包并初始化环境

将KFS安装包解压至指定目录，并初始化基础配置。

```bash
# 解压安装包（示例）
tar -zxvf KFS_Install_Package.tar.gz -C /opt/kfs/

# 进入安装目录
cd /opt/kfs/
```

*   <strong>预期结果</strong>：`/opt/kfs/` 目录下生成完整的KFS目录结构，包含 `bin`、`conf`、`lib` 等子目录。

### 步骤2：编写配置文件 flysync.ini

在安装用户的 `$HOME` 目录下创建 `flysync.ini` 文件。该文件定义了KFS的全局参数及具体的同步链路配置。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他全局参数...
```

*   <strong>预期结果</strong>：`flysync.ini` 文件创建成功，包含 `[defaults]` 段。

### 步骤3：校验配置

执行校验命令，确保配置文件语法正确且依赖项满足要求。

```bash
# 执行校验（整行不带参数）
fspm validate
```

*   <strong>预期结果</strong>：命令行输出 `Validation successful` 或类似成功提示，无报错信息。

### 步骤4：安装服务

执行安装命令，将KFS注册为系统服务。

```bash
fspm install
```

*   <strong>预期结果</strong>：服务安装完成，系统提示服务已注册。

### 步骤5：复制License并启动

将购买的 `license.dat` 文件复制到安装目录，并启动KFS服务。

```bash
# 复制License
cp license.dat /opt/kfs/install/

# 启动Replicator服务
replicator start
```

*   <strong>预期结果</strong>：服务启动成功，后台进程运行。

## 3. 配置增量同步链路

增量同步的核心在于配置源端抽取（Extract）和目的端加载（Replicat）进程，并通过加密跟踪文件（KUFL）进行传输。

### 步骤1：配置源端抽取进程

在 `flysync.ini` 中配置源端数据库的连接信息及日志解析参数。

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
# 定义同步范围
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

*   <strong>预期结果</strong>：源端配置段 `[mysql_master]` 写入完成，指定了源库类型、连接信息及同步对象范围。

### 步骤2：配置目的端加载进程

配置目标端数据库的连接信息及数据映射规则。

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

*   <strong>预期结果</strong>：目的端配置段 `[kes_slave]` 写入完成，指向目标KingbaseES数据库。

### 步骤3：配置HA集群（可选但推荐）

若需高可用，需在 `flysync.ini` 和 `config.properties` 中配置集群信息。

在 `flysync.ini` 的 `[defaults]` 段添加：
```ini
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

在HA包 `conf` 目录下的 `config.properties` 中添加：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

*   <strong>预期结果</strong>：HA集群配置生效，确保源端和目的端集群成员列表一致。

## 4. 验证测试

配置完成后，需验证增量同步链路是否正常工作，并确认延迟和一致性指标。

### 步骤1：检查服务状态

使用 `fsrepctl` 命令检查服务运行状态。

```bash
# 查看所有服务状态
fsrepctl services
# 或检查特定服务
fsrepctl -service replicator status
```

*   <strong>验证方法</strong>：输出中应看到 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log`。

### 步骤2：启动同步并监控延迟

启动同步任务后，观察同步延迟指标。

```bash
# 等待服务达到ONLINE状态，超时限制为60秒
fsrepctl wait -state ONLINE -limit 60
```

*   <strong>验证方法</strong>：命令返回成功，且后续监控中 <strong>最小数据同步延迟为50ms</strong>，大数据量下保持亚秒级同步。

### 步骤3：数据一致性校验

在源端插入测试数据，观察目标端是否同步，并校验数据完整性。

```sql
-- 源端插入测试数据
INSERT INTO test_table (id, name) VALUES (1, 'test_kfs');
```

*   <strong>验证方法</strong>：在目标端查询 `test_table`，应能立即查到新插入的数据。KFS支持事务级完整性和一致性保护，可通过比对源端与目标端的数据行数及关键字段确认一致性。

## 5. 常见问题

### Q: KFS在增量同步中的最大延迟是多少？如何监控？
A: KFS支持亚秒级同步，最小延迟可达50ms。可通过KFS管理控制台或命令行工具查看当前进程的延迟指标和队列积压情况。

### Q: 如果同步过程中源端数据库发生主备切换，数据会丢失吗？
A: 不会。KFS支持断点续传功能，在数据库主备集群切换或同步软件故障恢复后，能够自动从断点继续同步，保证数据不丢失。

### Q: 增量同步对源数据库的性能影响大吗？
A: 影响较小。KFS通过物理日志解析技术工作，同步进程对源系统的CPU占用率通常控制在5%以内，且支持资源配额管理。

### Q: 如何确认增量同步的数据一致性？
A: KFS支持事务级完整性和一致性保护，并提供数据校验与修复机制。可通过验证源端与目的端的数据行数及关键业务字段一致性来确认。

### Q: 单个数据源的日增归档量上限是多少？
A: KFS的极限同步性能为单个数据源日增归档量≤5TB，具体性能取决于网络带宽和硬件配置。

## 6. 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议启用资源配额管理，限制同步进程对源系统CPU的占用，确保业务数据库性能稳定。同时，利用KFS的多线程并行解析与入库能力，针对大表同步场景调整并行度，以提升吞吐量。对于跨机房同步，建议使用专线网络以降低网络抖动对同步延迟的影响。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
