# 金仓数据库生态｜Kingbase FlySync数据同步实操：从零搭建实时同步链路

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师，从零开始搭建基于 Kingbase `xlogical` 日志解析的实时数据同步链路。KFS 是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，与 KingbaseES 互补。本文覆盖环境准备、安装部署、核心配置、链路验证及常见问题排查，确保在同城/异地容灾、平滑升级或异构数据平台间实现<strong>数据不丢失、状态可监控、流转数据量可统计、一致性可保障</strong>的目标。

## 1. 操作目标与适用环境

本指南的操作目标是完成 KFS 的安装、配置与验证，建立从源端到目标端的实时增量同步链路。

<strong>适用环境</strong>：
- <strong>源端</strong>：支持 `xlogical` 日志解析的 Kingbase 数据库或其他主流关系型数据库。
- <strong>目标端</strong>：KingbaseES 或其他兼容的目标数据库。
- <strong>网络</strong>：源端、KFS 服务端、目标端之间网络互通，关键端口（RMI、KUFL、管控平台等）未被占用。
- <strong>版本</strong>：本文基于 KFS 通用版本编写，具体兼容性建议向厂商确认。

## 2. 环境准备

在部署 KFS 之前，必须完成以下前置检查，以确保同步链路的稳定性。

### 2.1 系统与环境要求

1.  <strong>操作系统</strong>：确认服务器操作系统版本在 KFS 支持范围内（通常为主流 Linux 发行版）。
2.  <strong>数据库版本</strong>：源端数据库需开启归档日志，并确保支持 `xlogical` 格式日志解析（Kingbase 环境默认支持）。
3.  <strong>端口预留</strong>：
    -   <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
    -   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于日志文件传输。
    -   <strong>管控平台端口</strong>：默认 <strong>8089</strong>，用于可视化监控。
    -   <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
    -   <strong>比对服务端口</strong>：默认 <strong>8091</strong>。
    -   ⚠️ <strong>警告</strong>：请确保上述端口在源端、KFS 服务端及目标端均未被其他进程占用，否则会导致服务启动失败或通信中断。

### 2.2 前置检查清单

-   <strong>源端日志模式</strong>：确认源端数据库已开启归档模式，且 `xlogical` 日志生成正常。
-   <strong>目标端空间</strong>：确认目标端数据库有足够的表空间用于接收初始搬迁数据及增量数据。
-   <strong>权限检查</strong>：运行 KFS 进程的用户需具备对源端日志文件的读取权限，以及对目标端数据库的写入权限。

## 3. 安装部署

KFS 的安装采用命令行方式，通过 `fspm` 工具进行包管理。

### 3.1 KFS 服务端安装

1.  <strong>解压安装包</strong>：将 KFS 安装包解压至安装目录。
2.  <strong>配置环境变量</strong>：在安装用户的 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3.  <strong>校验配置</strong>：执行 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。
4.  <strong>执行安装</strong>：执行 `fspm install` 完成服务安装。
5.  <strong>部署 License</strong>：将 `license.dat` 复制到安装目录 (`install-directory`)。
6.  <strong>启动服务</strong>：执行 `replicator start` 启动同步进程。

<strong>预期结果</strong>：安装目录生成，可执行文件权限正确，License 加载成功。

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，查看输出中 `state` 字段是否为 `ONLINE`。

### 3.2 服务启动与初始化

启动后，KFS 将监听配置的 RMI 和 KUFL 端口。

<strong>预期结果</strong>：服务监听指定端口，日志显示服务就绪。

<strong>验证方法</strong>：
使用 `netstat -anp | grep 11000` 和 `netstat -anp | grep 3112` 确认端口处于 `LISTEN` 状态。

## 4. 配置步骤

KFS 的核心配置集中在 `flysync.ini` 文件中，需分别配置源端（Master）和目标端（Slave）。

### 4.1 源端捕获配置 (Extract)

在 `flysync.ini` 中配置源端信息，指定同步范围和日志解析参数。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 相关配置示例，实际需根据拓扑调整
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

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
# 指定同步范围，例如同步 flysync 模式下的所有对象
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数示例
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键点</strong>：
-   `property=replicator.filter.replicate.do`：用于指定同步范围，如 `flysync.*`。
-   `kufl-port`：KUFL 传输端口，默认 3112。
-   ⚠️ <strong>警告</strong>：修改配置前请备份原文件。`repl_auto_recovery_*` 参数为示例值，实际生产环境建议根据业务容忍度调整。

### 4.2 目标端投递配置 (Replicat)

配置目标端连接信息及接收参数。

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

<strong>预期结果</strong>：目标端配置完成，能够连接源端并接收日志。

### 4.3 同步链路连接测试

在启动服务前，建议测试网络连通性。

<strong>验证方法</strong>：
检查源端到 KFS 服务端、KFS 服务端到目标端的网络连通性，确保端口可达。

## 5. 验证测试

配置完成后，需通过功能、一致性和容灾能力验证同步链路。

### 5.1 功能验证

在源端执行 DML 操作，观察目标端数据延迟。

<strong>预期结果</strong>：
-   企业版支持最小数据同步延迟 <strong>50ms</strong>。
-   目标端数据在极短时间内更新。

<strong>验证方法</strong>：
对比源端和目标端的时间戳及数据记录，或通过可视化管控平台查看“实时同步速度”和“延迟 TOP10”。

### 5.2 一致性校验

KFS 支持数据一致性比对和修复，确保同步数据的准确性。

<strong>预期结果</strong>：
-   校验结果显示“一致”或修复成功。
-   支持分区子表校验、大表分片校验。

<strong>验证方法</strong>：
使用 KFS 数据校验工具进行校验，查看校验报告及可视化平台上的“一致性”指标。

### 5.3 断点续传验证

模拟服务重启或网络中断，观察恢复情况。

<strong>预期结果</strong>：
-   服务恢复后自动从断点继续同步，<strong>无数据丢失</strong>。
-   支持数据库重启、主备切换、软件故障后的断点续传及自动恢复。

<strong>验证方法</strong>：
停止 KFS 服务，模拟故障后重启，检查日志中是否有自动恢复记录，并确认同步序列号 (`appliedLastSeqno`) 连续增长。

## 6. 常见问题

### Q: KFS 服务启动失败，提示端口占用？
<strong>A:</strong> 检查 RMI (11000) 和 KUFL (3112) 端口是否被其他进程占用，修改 `flysync.ini` 中的端口配置或释放端口。

### Q: 同步延迟过高，超过 50ms？
<strong>A:</strong> 检查网络带宽、源端日志生成速度及目标端写入压力；确认是否启用企业版多线程优化特性。

### Q: 目标端数据缺失或重复？
<strong>A:</strong> 检查初始搬迁是否完成；使用数据校验工具排查并修复。

### Q: 无法解析 xlogical 日志？
<strong>A:</strong> 确认源端 Kingbase 日志配置正确，且 KFS 版本支持当前日志格式。

### Q: 异构数据源连接失败？
<strong>A:</strong> 检查目标端数据库驱动兼容性，确认支持的异构数据源列表（具体兼容性建议联系厂商确认）。

## 7. 最佳实践

-   <strong>性能优化</strong>：利用企业版<strong>多线程并行解析/入库</strong>、小事务合并入库及数据传输压缩特性，提升吞吐能力。单个数据源日增归档量可达 <strong>5TB</strong>（企业版）。
-   <strong>监控管理</strong>：定期查看可视化管控平台上的“延迟 TOP10”和“故障信息”，提前预警。平台支持查看历史/今日/昨日累计同步量、日环比、运行天数等指标。
-   <strong>资源配额</strong>：在生产环境中配置资源配额，防止同步进程占用过多源端 CPU，建议控制在 <strong>5% 以内</strong>。
-   <strong>HA 部署</strong>：建议采用高可用拓扑，至少 2 台机器加 1 个可 ping 通的虚拟节点，确保未达到半数节点在线时不切换，提高系统可靠性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
