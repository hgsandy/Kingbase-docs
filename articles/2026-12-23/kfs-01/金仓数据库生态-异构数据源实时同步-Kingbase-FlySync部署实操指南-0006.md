# 金仓数据库生态｜异构数据源实时同步：Kingbase FlySync部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1b67dbe6-a7f5-465f-9ea1-2dc499d2edf6.webp)

本指南旨在帮助已采购<strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的DBA和运维工程师，从零开始完成KFS在异构数据源环境下的部署、配置与验证。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过解析物理日志实现异构数据平台间的实时/增量同步，支持断点续传、数据一致性比对修复及可视化管控。

适用环境：
- <strong>操作系统</strong>：中标麒麟、银河麒麟或其他主流Linux发行版。
- <strong>硬件平台</strong>：X86、龙芯、飞腾、鲲鹏等。
- <strong>网络环境</strong>：源端数据库、目标端数据库与KFS部署节点之间网络互通，防火墙已放行相关端口。
- <strong>前置条件</strong>：源端数据库已开启必要的日志归档模式，并具备同步账号权限。

## 1. 环境准备

在开始安装前，请确认目标服务器满足以下基础要求，以确保KFS组件稳定运行。

<strong>1.1 操作系统与硬件兼容性检查</strong>
KFS支持多种主流操作系统和硬件架构。请确保服务器已安装JDK 8或更高版本（具体版本建议向厂商确认），并检查磁盘空间，建议预留至少10GB用于安装目录及日志存储。

<strong>1.2 端口与依赖检查</strong>
KFS各组件运行依赖特定端口，安装前请确保以下端口未被占用：
- <strong>管控平台（Console）</strong>：默认HTTP端口 <strong>8089</strong>。
- <strong>服务中心（Manager）</strong>：默认端口 <strong>8090</strong>。
- <strong>比对服务（Compare）</strong>：默认端口 <strong>8091</strong>。
- <strong>RMI/JMX通信</strong>：默认端口 <strong>11000/11001</strong>。
- <strong>KUFL中间件</strong>：默认端口 <strong>3112</strong>（示例值，实际依配置而定）。

⚠️ <strong>警告</strong>：若上述端口被其他服务占用，请在安装前修改KFS配置或停止冲突服务，否则会导致服务启动失败。

## 2. 安装部署

KFS支持集中部署（KFS与数据库同机）和分离部署（KFS与数据库异机）。以下以分离部署为例，展示标准命令行安装链路。

<strong>2.1 安装包解压与初始化</strong>
将KFS安装包上传至服务器，并在安装用户（如`kfs`）的 `$HOME` 目录下解压。

```bash
# 假设安装包名为 flysync.tar.gz
tar -zxvf flysync.tar.gz
cd flysync
```

<strong>2.2 编写配置文件 flysync.ini</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是KFS的核心配置，必须包含 `[defaults]` 及源/目标端服务段。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端HA集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端HA集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

# 源端配置示例（如MySQL）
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
# 同步范围控制：同步flysync库下所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例值
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

# 目标端配置示例（如KingbaseES）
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

<strong>2.3 校验与安装</strong>
使用 `fspm` 工具进行配置校验和安装。`fspm validate` 仅校验 `flysync.ini` 语法，不带参数。

```bash
# 校验配置
fspm validate

# 执行安装（将生成profile-script等基础环境）
fspm install
```

<strong>2.4 部署HA配置（如适用）</strong>
若部署高可用（HA）模式，需在HA包的 `conf` 目录下创建 `config.properties`，仅包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
⚠️ <strong>注意</strong>：`nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_*` 列表成员完全一致。HA至少需要2台机器加1个虚拟节点（端口写-1，如 `DB_HOST:-1::0`）参与仲裁。

<strong>2.5 启动服务</strong>
复制 `license.dat` 到安装目录，然后启动同步程序。

```bash
# 复制许可证
cp license.dat /opt/kfs/install/

# 启动replicator服务
replicator start
```

<strong>预期结果</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service replicator status`，应看到 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志。

## 3. 验证测试

部署完成后，需通过以下步骤验证同步链路的通畅性与数据一致性。

<strong>3.1 服务健康检查</strong>
检查关键日志文件，确认无报错：
- `fsrepsvc.log`：服务运行日志。
- `failure_record_file.log`：故障记录。
- `replicator-user.log`：同步程序日志。

<strong>3.2 管控平台可视化验证</strong>
登录管控平台（默认端口8089），查看同步任务状态。
- <strong>预期现象</strong>：任务状态显示为“运行中”，且 `appliedLastSeqno`（已应用序列号）持续增长，`appliedLatency`（延迟）保持在毫秒级。
- <strong>关键指标</strong>：在1C2G环境下，增量同步能力可达文档给出的吞吐口径/天；全量搬迁对外口径为文档给出的全量搬迁口径。具体性能需结合现场硬件确认。

<strong>3.3 数据一致性验证</strong>
1. <strong>初始数据搬迁</strong>：在管控平台启动“初始数据搬迁”任务，观察进度条直至完成。
2. <strong>实时同步测试</strong>：在源端插入测试数据，检查目标端是否在 <strong>50ms</strong> 级别内可见（最小同步延迟）。
3. <strong>一致性比对</strong>：使用KFS内置的比对服务（端口8091）或第三方工具，对源端和目标端关键表进行抽样比对，确保数据一致。

<strong>3.4 高可用切换测试（如部署HA）</strong>
模拟主节点故障，观察虚拟节点是否触发选主，新主节点是否自动接管同步任务，且 `state` 恢复为 `ONLINE`。

## 4. 常见问题

### Q：KFS支持哪些具体的异构数据库版本？
A：KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体版本兼容性建议向厂商确认，通常涵盖Oracle、MySQL、SQL Server及KingbaseES等。

### Q：同步任务启动后立即停止，如何排查？
A：首先检查 `replicator-user.log` 中的错误码。常见原因包括：源端日志归档未开启、同步账号权限不足、网络不通或配置文件中 `replication-password` 错误。确保 `state` 不是 `ERROR`。

### Q：如何配置同步范围，只同步部分表？
A：在 `flysync.ini` 的对应服务段中，修改 `property=replicator.filter.replicate.do` 参数。例如，`flysync.*` 表示同步该库下所有表；若需过滤，可使用正则表达式指定具体表名，如 `flysync.tableA,flysync.tableB`。

### Q：部署过程中端口冲突怎么办？
A：KFS的管控平台（8089）、服务中心（8090）、比对服务（8091）及RMI端口（11000）均为默认值。若冲突，请在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port` 或通过管控平台配置界面修改其他端口，重启服务生效。

### Q：断点续传失效，数据重复怎么办？
A：KFS支持断点续传，包括数据库重启、主备切换后的恢复。若出现重复，请检查 `repl_auto_recovery_max_attempts`（默认30次）和 `repl_auto_recovery_delay_interval`（默认60s）配置。确保源端日志未被过早清理，导致KFS无法解析到断点位置。

## 5. 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议采用<strong>分离部署</strong>架构，将KFS组件与数据库业务进程隔离，避免同步解析日志对源库性能造成过大影响。KFS同步进程对源系统的CPU占用率应控制在 <strong>5%</strong> 以内。

💡 <strong>建议</strong>：对于大事务场景，启用<strong>小事务合并入库</strong>和<strong>多线程并行解析</strong>功能，可显著提升同步吞吐量。同时，开启KUFL中间文件存储/数据传输压缩，可降低网络带宽占用。

💡 <strong>建议</strong>：定期使用KFS的<strong>数据一致性比对修复</strong>功能，特别是在网络抖动或主备切换后，确保源端与目标端数据完全一致，保障容灾场景下的数据可靠性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
