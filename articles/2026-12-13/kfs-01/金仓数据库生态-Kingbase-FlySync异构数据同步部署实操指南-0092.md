# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南

本文档旨在指导运维工程师和DBA在Linux环境下快速部署<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>。KFS是一款面向异构数据平台间实现实时、增量数据同步的产品，主要面向[异地容灾](https://www.kingbase.com.cn/news/details_584_22155.html)、数据集中共享与分发、数据分析平台建设及云迁移等场景。通过本指南，您将掌握从安装、配置到验证的完整链路，确保源端（如多种主流关系型数据库、开源数据库）与目标端（如多种主流数据库及数据源）之间的数据高效、一致同步。

## 1. 操作目标与环境准备

### 1.1 操作目标
本指南的核心目标是搭建一条稳定、低延迟的异构数据同步链路。KFS支持<strong>亚秒级</strong>的实时同步能力，以事务为单位完全保证交易完整性和一致性。通过配置源端（Master）与目标端（Slave），实现数据从多种主流关系型数据库、开源数据库向目标数据库的实时同步。

### 1.2 系统与环境要求
- <strong>操作系统</strong>：推荐Linux发行版（如CentOS 7+、Ubuntu 18.04+），确保内核版本稳定。
- <strong>Java环境</strong>：KFS运行依赖Java环境，请确保已安装JDK 8或更高版本，并正确配置`JAVA_HOME`。
- <strong>网络连通性</strong>：源端与目标端之间需保持网络互通，特别是RMI端口（默认11000）和KUFL端口（默认3112）需开放防火墙策略。
- <strong>数据库权限</strong>：
  - <strong>源端</strong>：需具备读取日志的权限（如关系型数据库的Archive Log，开源数据库的Binlog），以及用于同步的用户账号（如`sync_user`）。
  - <strong>目标端</strong>：需具备写入数据的权限，且目标库结构需预先创建或配置自动建表。

### 1.3 前置检查清单
在开始安装前，请确认以下事项：
1. 确认源数据库版本是否在支持列表中（如多种主流关系型数据库、开源数据库等）。
2. 确认目标端数据库版本兼容（默认支持主流版本，具体需参考兼容性列表）。
3. 检查服务器磁盘空间，确保足够存储KFS安装文件及同步日志。
4. <strong>⚠️警告</strong>：请勿在正在运行的生产环境数据库上直接进行高风险配置修改，建议先在测试环境验证拓扑结构。

## 2. 安装部署实操

KFS的安装过程标准化，分为解压、初始化配置、校验、安装及启动五个步骤。以下以Linux环境为例，展示标准命令行形态。

### 2.1 源端（Master）安装步骤

<strong>步骤1：解压安装包</strong>
将KFS安装包上传至服务器，并解压到指定目录。
```bash
# 示例：解压安装包到当前目录
tar -zxvf KFS_Linux_x86_64.tar.gz
```

<strong>步骤2：编写配置文件 `flysync.ini`</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini`。该文件是KFS的核心配置，需定义安装路径、端口及HA集群信息。
```ini
# flysync.ini 示例片段
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA集群配置，需根据实际拓扑填写
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```
> <strong>预期结果</strong>：文件保存成功，无语法错误。

<strong>步骤3：校验配置</strong>
执行校验命令，确保配置文件的语法和参数正确。
```bash
# 执行校验，不带额外参数
fspm validate
```
> <strong>验证方法</strong>：执行后应看到 `Validation passed` 或类似的成功提示。若失败，请根据报错信息修正 `flysync.ini`。

<strong>步骤4：执行安装</strong>
```bash
fspm install
```
> <strong>预期结果</strong>：安装程序将初始化目录结构，并生成必要的脚本文件。

<strong>步骤5：部署License</strong>
将获取的 `license.dat` 文件复制到安装目录。
```bash
cp license.dat /opt/kfs/install/
```

<strong>步骤6：启动服务</strong>
```bash
replicator start
```
> <strong>验证方法</strong>：使用以下命令检查服务状态，确保所有服务均为 `ONLINE`。
```bash
fsrepctl services
# 或检查特定服务
fsrepctl -service replicator status
# 预期输出中包含 state: ONLINE
```

### 2.2 目标端（Slave）安装
目标端的安装步骤与源端完全一致，同样遵循“解压 → 配置 → 校验 → 安装 → 启动”的流程。区别仅在于 `flysync.ini` 中的角色配置不同。

### 2.3 关键组件与端口说明
- <strong>RMI端口（默认11000）</strong>：用于KFS内部组件间的远程调用通信。
- <strong>KUFL端口（默认3112）</strong>：用于捕获源端数据库日志。
- <strong>管控平台（默认8089）</strong>：Web管理界面端口。
- <strong>服务中心（默认8090）</strong>：核心服务端口。
- <strong>比对服务（默认8091）</strong>：数据一致性校验服务端口。
> <strong>注意</strong>：若服务器已占用这些端口，需在 `flysync.ini` 中自定义端口，并确保防火墙放行。

## 3. 配置步骤详解

配置的核心在于定义源端和目标端的角色，并精确控制同步范围。

### 3.1 源端配置：捕获日志与定义源
在源端 `flysync.ini` 中，需定义 `[mysql_master]` 或 `[oracle_master]` 等段。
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
enable-heterogeneous-master=true
```
- <strong>datasource-type</strong>：指定源端数据库类型，如 `mysql`、`oracle`、`kingbase` 等。
- <strong>replication-user/password</strong>：用于读取日志的数据库账号。

### 3.2 目标端配置：应用日志与定义目标
在目标端 `flysync.ini` 中，定义 `[kes_slave]` 段。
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
- <strong>master</strong>：指向源端的IP地址。
- <strong>master-kufl-port</strong>：源端的KUFL端口，需与源端配置一致。

### 3.3 同步规则与过滤配置
KFS支持通过正则表达式精确控制同步对象，避免全表同步带来的性能压力。
```ini
# 在 flysync.ini 的对应服务段中添加
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```
- <strong>replicator.filter.replicate.do</strong>：指定同步的表或模式。例如 `flysync.*` 表示同步 `flysync` 模式下的所有对象。
- <strong>serverId</strong>：唯一标识符，源端和目标端不能重复。

> <strong>💡 建议</strong>：在生产环境中，建议先配置少量关键表进行同步测试，确认无误后再扩大同步范围，以降低对源端数据库的压力。

### 3.4 版本适配性注意事项
- <strong>目标数据库</strong>：默认支持主流版本，若使用特定历史版本，请确保KFS版本兼容，并参考官方兼容性列表。
- <strong>源端数据库</strong>：KFS支持多种主流关系型数据库及开源数据库等多种版本，具体兼容性建议向厂商确认。

## 4. 验证测试与链路监控

配置完成后，必须通过以下步骤验证同步链路的连通性和数据一致性。

### 4.1 服务状态验证
确保所有服务组件状态正常。
```bash
fsrepctl services
```
> <strong>预期结果</strong>：所有服务的 `state` 应为 `ONLINE`。若出现 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`。

### 4.2 同步链路连通性测试
等待服务启动并建立连接。
```bash
# 等待服务进入ONLINE状态，最多等待300秒
fsrepctl wait -state ONLINE -limit 300
```
> <strong>预期结果</strong>：命令执行后无报错，表示服务已就绪并建立连接。

### 4.3 数据一致性校验
KFS支持同步结果的自动校验。在源端插入测试数据，观察目标端是否实时出现。
```sql
-- 源端执行
INSERT INTO test_table (id, name) VALUES (1, 'test_kfs');
```
> <strong>验证方法</strong>：
> 1. 在目标端查询 `test_table`，应能看到新插入的数据。
> 2. 检查 `appliedLastSeqno` 是否增长，`appliedLatency` 应保持较低水平（亚秒级）。
> 3. 若数据不一致，KFS提供修复手段，可通过比对服务定位差异。

## 5. 常见问题与快速解决方案

### Q: KFS支持哪些版本的数据库作为异构数据源？
A: KFS支持多种主流关系型数据库及开源数据库的主流版本。具体兼容性建议联系厂商确认。

### Q: 安装KFS时，RMI端口11000和KUFL端口3112被占用该如何处理？
A: 在 `flysync.ini` 的 `[defaults]` 或对应服务段中修改 `rmi-port` 和 `kufl-port` 为未被占用的端口，并确保防火墙放行新端口。

### Q: 如何配置KFS只同步特定数据库中的某几张表？
A: 使用 `property=replicator.filter.replicate.do` 参数。例如，同步 `db1` 库下的 `table_a` 和 `table_b`，可配置为 `db1.table_a,db1.table_b`。

### Q: 源端和目标端之间网络不通，如何快速排查端口连通性？
A: 使用 `telnet` 或 `nc` 命令测试端口连通性。例如：`telnet <目标IP> 11000`。若不通，检查防火墙策略及网络路由。

### Q: KFS的“亚秒级”同步延迟在实际生产环境中受哪些因素影响？
A: 延迟受网络带宽、源端日志生成速度、目标端写入性能及数据量大小影响。建议优化网络链路，并合理配置批处理参数。

## 6. 最佳实践

### 6.1 性能调优建议
- <strong>批量提交</strong>：适当调整事务提交频率，平衡实时性与数据库负载。
- <strong>资源隔离</strong>：建议KFS部署在独立服务器上，避免与业务数据库争抢CPU和IO资源。

### 6.2 高可用拓扑构建建议
KFS支持一对一、一对多、多对一及级联拓扑。在生产环境中，建议构建<strong>高可用（HA）集群</strong>：
- <strong>HA要求</strong>：至少2台机器 + 1个虚拟节点。
- <strong>配置要点</strong>：在 `config.properties` 中配置 `groupId`、`nodeId` 和 `nodeLists`，确保节点集合一致。
- <strong>故障切换</strong>：当半数以上节点在线时，系统自动选主切换，保证同步不中断。

> <strong>💡 建议</strong>：对于关键业务，建议采用“主备”或“双活”拓扑，并定期演练故障切换流程，确保容灾能力有效。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
