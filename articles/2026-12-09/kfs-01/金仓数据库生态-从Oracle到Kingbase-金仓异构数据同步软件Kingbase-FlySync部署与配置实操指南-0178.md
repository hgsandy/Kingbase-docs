# 金仓数据库生态｜从Oracle到Kingbase：金仓异构数据同步软件Kingbase FlySync部署与配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8afb0a4e-a27e-4f6e-9f9e-1f1afe33f1a3.webp)

本文面向已采购<strong>电科[金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的DBA和运维工程师，旨在提供从 Oracle 源端到 KingbaseES（KES）目标端的异构数据同步实操指南。操作目标是通过标准化流程完成 KFS 的安装部署，重点解决 Oracle 源端（特别是 RAC/Redo 解析模式）的连接配置、同步范围控制及链路验证。KFS 企业版完全支持 Oracle 10g/11g/12c/19c 版本，并兼容 RAC、DataGuard、Active DataGuard 等主流架构，确保在高并发场景下通过 Redo 日志解析实现数据的实时捕获与同步。

## 1. 操作目标

### 1.1 本文适用范围
本指南适用于在 Linux 环境下，将 Oracle 数据库数据实时同步至金仓数据库（KingbaseES）的场景。操作环境需满足 KFS 服务端的基础资源要求，且源端 Oracle 数据库已开启归档模式（Archive Log），以确保 Redo 日志的完整性。

### 1.2 预期成果
完成本文操作后，您将实现：
1. <strong>KFS 服务正常运行</strong>：管控平台、服务中心及比对服务端口（默认 HTTP 8089、8090、8091）正常监听。
2. <strong>Oracle 源端连通</strong>：KFS 能够通过 Redo 解析方式成功连接 Oracle 源端，并捕获变更数据。
3. <strong>同步链路打通</strong>：测试数据能从 Oracle 实时同步至 KingbaseES 目标端，且状态显示为 `state: ONLINE`。

## 2. 环境准备

### 2.1 系统与环境要求
确保操作系统内核版本符合 KFS 安装包要求，关闭防火墙或开放必要端口。源端 Oracle 数据库需具备足够的归档日志空间，并配置好用于同步的用户权限（如 `sync_user`）。

### 2.2 前置检查清单
- <strong>Oracle 源端</strong>：确认数据库版本在 10g-19c 范围内；确认已开启归档模式；确认 RAC 或 DG 架构配置无误。
- <strong>KFS 服务端</strong>：检查 `11000`（RMI）、`3112`（KUFL）及 HA 集群端口是否被占用。
- <strong>网络连通性</strong>：确保 KFS 服务端与 Oracle 源端、KingbaseES 目标端之间的网络互通。

### 2.3 网络与端口规划
KFS 默认使用以下端口，请确保这些端口在服务器防火墙中已放行：
- <strong>RMI 端口</strong>：`11000`（默认）
- <strong>KUFL 端口</strong>：`3112`（默认）
- <strong>管控平台</strong>：`8089`（HTTP）
- <strong>服务中心</strong>：`8090`
- <strong>比对服务</strong>：`8091`

⚠️ <strong>注意</strong>：HA 集群配置示例中常出现 `8081` 端口，此为示例值而非全局默认端口。实际部署中，请根据网络规划自定义 HA 节点通信端口，避免与现有服务冲突。

## 3. 安装部署

### 3.1 安装包获取与解压
将 KFS 安装包上传至服务器指定目录，并使用 `tar` 命令解压。解压后，在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。

### 3.2 服务初始化与启动
1. <strong>校验配置</strong>：执行 `fspm validate` 命令（整行不带参数）校验 `flysync.ini` 语法。
2. <strong>安装服务</strong>：执行 `fspm install` 完成服务注册。
3. <strong>部署 License</strong>：将 `license.dat` 复制到 KFS 安装目录。
4. <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。

### 3.3 预期结果与验证
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到输出中包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 排查原因。

## 4. 配置步骤

### 4.1 核心配置文件修改
在 `flysync.ini` 中，需配置 `[defaults]` 段的基础参数，包括 `install-directory`、`rmi-port` 及 HA 集群相关参数。

### 4.2 Oracle 源端 Redo 解析配置
针对 Oracle 源端，需在配置文件中明确指定数据源类型为 Oracle，并启用 Redo 解析模式。

```ini
[oracle_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
# 启用异构主库支持
enable-heterogeneous-master=true
# 示例恢复参数（需根据实际环境调整）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
<strong>关键配置</strong>：`datasource-type=oracle` 标识数据源类型；`repl_auto_recovery_*` 参数控制断点续传行为，默认最大尝试次数为 30 次，延迟间隔 60 秒，重置间隔 300 秒。

### 4.3 同步范围与过滤策略配置
默认情况下，KFS 会解析所有表对象的 DML。若需精准控制同步范围，使用 `property=replicator.filter.replicate.do` 参数。

```ini
# 示例：仅同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
通过修改 `do` 后的值，可指定特定库或表模式，避免同步无关数据，提升同步效率。

### 4.4 高可用（HA）集群节点配置
HA 配置需区分源端集群与目标端集群。`repl_ha_local_cluster_*` 用于配置本地目标集群，`repl_ha_master_cluster_*` 用于配置源端集群。

```ini
[defaults]
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```
⚠️ <strong>警告</strong>：HA 至少需要 2 台机器加 1 个虚拟节点。虚拟节点端口应设为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁不承载同步。若未达到半数节点在线，HA 不会进行主节点切换。

## 5. 验证测试

### 5.1 服务状态验证
再次执行 `fsrepctl services`，确认所有服务状态为 `state: ONLINE`。检查 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否处于合理范围。

### 5.2 同步链路连通性测试
在 Oracle 源端执行简单的 `INSERT` 或 `UPDATE` 操作，观察 KingbaseES 目标端是否能在短时间内同步到相同数据。

### 5.3 数据一致性验证
对比源端与目标端的记录数及关键字段值，确保数据完整一致。若发现数据不一致，请检查 `failure_record_file.log` 中的错误记录。

## 6. 常见问题

### Q：KFS 支持哪些版本的 Oracle 数据库和架构？
A：KFS 企业版支持 Oracle 10g, 11g, 12c, 19c 版本，并支持 RAC, DataGuard, Active DataGuard, RAC OneNode 等架构。

### Q：安装 KFS 时，默认的 RMI 和 KUFL 端口是多少？如何避免冲突？
A：默认 RMI 端口为 11000，KUFL 端口为 3112。部署前需检查这些端口是否被占用。注意区分 HA 集群示例中使用的节点通信端口（如 8081）与管控平台默认端口（HTTP 8089, 服务 8090, 比对 8091），8081 仅为示例值，非全局默认。

### Q：如何配置 KFS 以支持 Oracle 源端的 Redo 日志解析？
A：在源端配置中，需指定 `datasource-type=oracle` 并确保 Oracle 数据库处于归档模式。这能确保捕获 Oracle 数据库的高并发变更，具体配置需参考源端连接配置项。

### Q：如何精确控制同步的表范围，避免同步所有表？
A：使用参数 `property=replicator.filter.replicate.do`。例如，配置 `flysync.*` 可指定同步 flysync 库下的所有表；通过该参数可指定特定表对象进行解析或过滤，默认情况下会解析所有表对象的 DML。

### Q：在 HA 集群配置中，节点 ID 的格式是什么？
A：格式为 `IP:PORT::PRIORITY`。例如 `DB_HOST:8081::100`，其中 IP 为当前机器 IP，8081 为示例端口（实际需根据规划配置），100 为优先级编号。

## 7. 最佳实践

### 7.1 生产环境端口规划建议
建议在生产环境中对 KFS 使用的端口进行统一规划，避免与业务系统端口冲突。<strong>务必区分 RMI/KUFL 默认端口与 HA 示例端口</strong>，确保网络策略覆盖所有必要端口。

### 7.2 Oracle 源端性能优化提示
对于高并发场景，建议合理设置 `repl_auto_recovery_*` 参数，以平衡恢复速度与系统负载。同时，确保 Oracle 归档日志的生成速度能够满足 KFS 的解析需求。

### 7.3 监控与日志管理
定期巡检 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，及时发现并处理同步异常。建议配置日志轮转策略，避免日志文件占用过多磁盘空间。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
