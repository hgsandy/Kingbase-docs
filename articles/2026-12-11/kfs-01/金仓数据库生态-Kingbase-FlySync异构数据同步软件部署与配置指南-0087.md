# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在为DBA和运维工程师提供<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的安装部署与配置实操指南。KFS是一款面向异构数据平台的实时、增量数据同步产品，支持异地容灾、数据集中共享及云迁移等场景。通过物理日志解析技术，KFS能够保证数据不丢失、状态可监控、流转量可统计且一致性可保障。本文基于标准命令行形态，指导读者完成从解压部署、核心配置到服务验证的全过程，确保同步链路快速跑通。

## 1. 操作目标

本指南适用于已采购KFS的DBA和运维工程师，目标是在Linux环境下完成KFS的基础安装与单链路配置。操作环境要求为标准的Linux发行版（如CentOS 7+或Ubuntu 18.04+），需具备root或sudo权限。

<strong>适用场景</strong>：
- <strong>异构数据同步</strong>：支持源端与目标端为不同数据库类型（如MySQL至KingbaseES，或Oracle至MySQL）。
- <strong>高可用容灾</strong>：利用断点续传与数据校验能力，构建稳定的数据备份链路。
- <strong>实时增量同步</strong>：满足亚秒级延迟要求，适用于对数据时效性敏感的业务场景。

<strong>前置条件</strong>：
- 源端与目标端网络互通，且防火墙已放行KFS所需端口。
- 源端数据库已开启日志解析功能（如MySQL开启binlog，Oracle开启归档日志）。
- 目标端数据库已创建同步专用的用户账号，并赋予相应的读写权限。

## 2. 环境准备

在开始安装前，需确保操作系统满足基本依赖，并检查网络端口可用性。

### 2.1 系统依赖与前置检查

KFS基于Java运行，需确保系统中已安装JDK 1.8或以上版本。同时，需检查源端和目标端数据库的网络连通性及版本兼容性。

<strong>执行步骤</strong>：
1. 检查Java版本：
```bash
java -version
```
预期结果：输出Java版本信息，版本号为1.8或更高。

2. 检查端口占用：
KFS默认使用以下端口，需确保这些端口未被其他服务占用：
- <strong>RMI端口</strong>：11000（默认）
- <strong>KUFL端口</strong>：3112（默认）
- <strong>管控平台端口</strong>：8089（默认）
- <strong>服务中心端口</strong>：8090（默认）
- <strong>比对服务端口</strong>：8091（默认）

```bash
netstat -tuln | grep -E '(11000|3112|8089|8090|8091)'
```
预期结果：上述端口无输出或仅显示KFS相关进程占用，若无输出则说明端口空闲。

⚠️ <strong>警告</strong>：若端口被占用，请勿强行修改KFS默认端口，建议调整其他服务端口或联系KFS厂商确认自定义端口配置方法，避免配置冲突导致服务启动失败。

## 3. 安装部署

KFS采用解压部署方式，无需复杂的安装程序，只需解压安装包并配置基础环境即可。

### 3.1 解压与目录初始化

<strong>执行步骤</strong>：
1. 将KFS安装包上传至服务器指定目录，例如 `/opt/kfs/`。
2. 解压安装包：
```bash
cd /opt/kfs/
tar -zxvf KFS_Install_Package.tar.gz
```
预期结果：解压后生成 `install` 目录及 `flysync.ini` 模板文件。

3. 创建安装用户（可选，若以root运行可跳过）：
```bash
useradd -m kfs_user
chown -R kfs_user:kfs_user /opt/kfs/
```

### 3.2 服务启动验证

在安装前，需通过 `fspm` 工具校验配置文件。

<strong>执行步骤</strong>：
1. 进入安装目录：
```bash
cd /opt/kfs/install
```
2. 执行配置校验：
```bash
./fspm validate
```
预期结果：输出 `Validate successful` 或类似成功提示，表示 `flysync.ini` 语法正确。

3. 执行安装：
```bash
./fspm install
```
预期结果：输出 `Install successful`，并提示配置文件已生效。

4. 复制License文件：
将获取的 `license.dat` 文件复制到安装目录：
```bash
cp /path/to/license.dat /opt/kfs/install/
```

## 4. 配置步骤

KFS的核心配置集中在 `flysync.ini` 文件中，需明确定义源端（Master）和目标端（Slave）的角色、连接信息及同步规则。

### 4.1 核心配置文件 `flysync.ini` 详解

<strong>执行步骤</strong>：
编辑 `/opt/kfs/install/flysync.ini`，参照以下模板配置源端与目标端。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群模式配置（若无需HA可设为false）
repl_ha_cluster_mode=false

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<your_password>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 同步范围过滤：仅同步flysync库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<your_password>
datasource-type=kingbase
```

<strong>关键参数说明</strong>：
- `role`：定义节点角色，`master`为源端，`slave`为目标端。
- `replication-host/port`：源端或目标端数据库的实际连接地址与端口。
- `property=replicator.filter.replicate.do`：控制同步对象范围，支持正则表达式，如 `flysync.*` 表示同步 `flysync` 库下的所有表。

### 4.2 关键参数与端口配置

<strong>执行步骤</strong>：
1. 确保 `rmi-port` 与 `kufl-port` 在源端和目标端不冲突。
2. 若启用HA（高可用），需在 `[defaults]` 中配置 `repl_ha_cluster_mode=true`，并在目标端 `conf/config.properties` 中配置 `groupId`、`nodeId` 和 `nodeLists`。

⚠️ <strong>警告</strong>：HA配置中，`nodeId` 和 `nodeLists` 必须包含集群所有成员节点，且虚拟节点（不参与选主的节点）端口应设为 `-1`。若HA节点数未达到半数，服务不会切换主节点，可能导致同步中断。

## 5. 验证测试

配置完成后，需启动服务并验证同步链路状态。

### 5.1 服务端口连通性测试

<strong>执行步骤</strong>：
1. 启动KFS服务：
```bash
./replicator start
```
预期结果：输出 `Replicator started successfully`。

2. 检查服务状态：
```bash
./fsrepctl services
```
预期结果：查看各服务状态，应显示 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查日志。

### 5.2 同步链路状态检查

<strong>执行步骤</strong>：
1. 查看同步日志，确认数据开始传输：
```bash
tail -f /opt/kfs/install/logs/replicator-user.log
```
预期结果：日志中出现 `Extracting data` 或 `Applying data` 字样，且 `appliedLastSeqno` 数值持续增长。

2. 验证数据一致性：
在源端和目标端分别执行查询，对比数据量或关键字段。
```sql
-- 源端
SELECT COUNT(*) FROM flysync.test_table;
-- 目标端
SELECT COUNT(*) FROM flysync.test_table;
```
预期结果：两端查询结果一致。

💡 <strong>建议</strong>：在生产环境部署时，建议开启KFS的<strong>数据校验</strong>功能。KFS支持自动校验差异并提供修复，可有效防止因网络抖动或配置错误导致的数据不一致问题。

## 6. 常见问题

### Q：KFS默认使用的RMI端口和KUFL端口分别是多少？
A：RMI端口默认为 <strong>11000</strong>，KUFL端口默认为 <strong>3112</strong>。若需修改，需在 `flysync.ini` 的 `[defaults]` 段中调整 `rmi-port`，并在各节点段中调整 `kufl-port`。

### Q：如何修改KFS的主从角色及IP地址配置？
A：在 `flysync.ini` 中，`role=master` 表示源端，`role=slave` 表示目标端。IP地址通过 `master`、`members`、`replication-host` 等参数配置。修改后需重启服务生效。

### Q：配置 `flysync.ini` 时，如何指定源端和目标端的数据库连接信息？
A：通过 `replication-host`、`replication-port`、`replication-user` 和 `replication-password` 四个参数配置。注意 `datasource-type` 需与实际数据库类型匹配（如 `mysql` 或 `kingbase`）。

### Q：安装后如何验证KFS服务是否成功启动？
A：执行 `./fsrepctl services`，若看到 `state: ONLINE` 且 `appliedLastSeqno` 持续增长，则服务启动成功。同时检查 `fsrepsvc.log` 是否有报错。

### Q：如果遇到端口冲突，应如何调整KFS的配置？
A：修改 `flysync.ini` 中对应的端口参数（如 `rmi-port` 或 `kufl-port`），并确保新端口在防火墙中已放行。修改后需重启服务。

## 7. 最佳实践

### 7.1 监控与性能优化建议

1. <strong>资源配额管理</strong>：KFS支持资源配额限制，建议在生产环境中为同步进程设置CPU和内存上限，避免同步任务占用过多系统资源，影响源端业务数据库性能。KFS同步进程对源系统CPU占用率通常控制在 <strong>5%以内</strong>。
2. <strong>并行解析与入库</strong>：启用多处理器、多线程并行解析/入库功能，可显著提升同步性能。对于日增量较大的场景（如单数据源日增归档量≤5TB），建议根据硬件配置调整线程数。
3. <strong>断点续传与自动恢复</strong>：KFS具备断点续传能力，节点故障重启后可自动恢复同步。建议配置 `repl_auto_recovery_max_attempts` 等参数，设置合理的重试次数（默认30次）和间隔时间（默认60秒），以应对临时网络波动。
4. <strong>可视化监控</strong>：利用KFS提供的可视化监控看板，实时观察同步延迟、吞吐量及错误率。最小数据同步延迟可达 <strong>50ms</strong>，建议定期巡检监控指标，确保同步链路健康。

💡 <strong>建议</strong>：对于关键业务数据同步，建议采用<strong>双向同步</strong>或<strong>多链路备份</strong>拓扑，结合KFS的数据校验功能，构建高可靠的数据同步架构。具体兼容性建议联系厂商确认。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
