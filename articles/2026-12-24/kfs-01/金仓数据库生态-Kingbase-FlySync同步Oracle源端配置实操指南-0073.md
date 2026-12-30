# 金仓数据库生态｜Kingbase FlySync同步Oracle源端配置实操指南

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，提供从环境准备到链路验证的完整实操指南。操作目标是配置KFS以同步Oracle数据库数据，重点解决Oracle RAC、DataGuard及ASM架构下的适配问题。适用环境为Oracle 10g/11g/12c/19c版本，目标端为KingbaseES。

## 1. 操作目标

### 1.1 本文档适用范围
本文档适用于需要将Oracle数据库数据实时同步至金仓数据库的场景。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，与KingbaseES互补。本文档涵盖Oracle源端的Redo日志解析配置、高可用架构适配及迁移验证。

### 1.2 预期达成效果
通过本指南，用户应能完成KFS在Oracle源端的代理部署，配置正确的Redo解析参数，并验证同步链路的连通性与数据一致性。最终实现Oracle到KingbaseES的不停机迁移或实时同步。

## 2. 环境准备

### 2.1 系统与环境要求
确保KFS服务端与Oracle源端服务器网络互通，防火墙开放KFS默认端口（管控平台8089、服务中心8090、比对服务8091）及Oracle监听端口。Oracle源端需开启归档模式，并配置足够的Redo日志空间。

### 2.2 前置检查清单（Oracle 端）
1. 确认Oracle数据库处于归档模式（Archive Mode）。
2. 创建专用的同步用户，并授予必要的权限（如`SELECT ANY TABLE`, `FLASHBACK ANY TABLE`等，具体权限视解析方式而定）。
3. 确保Oracle实例已开启补充日志（Supplemental Logging），以支持基于Redo的变更捕获。

### 2.3 兼容性确认（版本与架构）
KFS企业版全面支持Oracle 10g/11g/12c/19c版本。对于高可用架构，KFS原生支持RAC、Oracle DataGuard主备机、Oracle Active DataGuard及Oracle RAC OneNode。

## 3. 安装部署

### 3.1 KFS 组件安装
1. 解压KFS安装包至指定目录。
2. 在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。
3. 执行 `fspm validate` 校验配置文件的语法正确性。
4. 执行 `fspm install` 完成组件安装。
5. 复制 `license.dat` 到安装目录。
6. 启动服务：`replicator start`。

### 3.2 Oracle 源端代理部署
在Oracle源端服务器部署KFS的源端代理组件。代理组件负责读取Oracle Redo日志并转换为KFS内部格式。需确保代理用户具有读取Redo日志的权限，并正确配置Oracle客户端库路径。

### 3.3 部署验证
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认服务状态为 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，需检查日志文件 `fsrepsvc.log` 排查启动失败原因。

## 4. 配置步骤

### 4.1 关键配置文件参数说明
在 `flysync.ini` 中，需配置源端Oracle数据源的基本信息。关键字段包括 `datasource-type`、`replication-host`、`replication-port` 等。

### 4.2 Redo 解析方式配置
KFS对Oracle源端推荐并支持采用 <strong>Redo 日志解析方式</strong>进行数据捕获。在配置中，需明确指定解析类型为Redo，并确保Oracle端已开启必要的日志记录。

```ini
[oracle_source]
role=master
master=<Oracle_IP>
members=<Oracle_IP>
datasource-type=oracle
replication-host=<Oracle_IP>
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
# 指定使用Redo解析方式
parsing-mode=redo
```

### 4.3 数据源连接配置
配置Oracle数据源的连接参数，包括主机、端口、用户名和密码。对于RAC环境，需配置SCAN IP或VIP地址，并确保KFS能访问所有节点。

### 4.4 版本适配注意事项
不同Oracle版本在Redo日志结构上可能存在细微差异。KFS V001R006C003B20220107 版本已在Oracle 11.2.0.4.0环境下验证通过。若使用其他版本，建议先在测试环境验证兼容性。

## 5. 验证测试

### 5.1 服务状态检查
使用 `fsrepctl services` 检查所有组件状态。确保源端代理、提取器、加载器等组件均处于 `ONLINE` 状态。

### 5.2 同步链路连通性测试
执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全启动。通过KFS管控平台查看源端Oracle的连接状态，确认链路已建立。

### 5.3 数据一致性校验
启动同步任务后，在源端Oracle和目标端KingbaseES分别执行相同的查询语句，比对结果集是否一致。可使用KFS内置的校验工具进行数据比对，确保数据完整性和准确性。

## 6. 常见问题

### Q：KFS 是否支持我当前的 Oracle 版本（如 12c 或 19c）？
A：是的，KFS 企业版明确支持 Oracle 10g/11g/12c/19c 版本。

### Q：我的 Oracle 是 RAC 或 DataGuard 架构，KFS 能直接同步吗？
A：可以。KFS 支持 RAC、Oracle DataGuard 主备机、Oracle Active DataGuard 以及 Oracle RAC OneNode 等高可用架构的数据同步。

### Q：配置 Oracle 源端时，解析方式有什么要求或推荐？
A：根据官方部署示例，Oracle 源端建议并支持采用 <strong>Redo 日志解析方式</strong>进行数据捕获。

### Q：KFS 是否支持从 Oracle 迁移数据到 KingbaseES？
A：是的，KFS 支持 Oracle 到 KingbaseES 的不停机迁移场景，可作为数据集成和迁移的核心工具。

### Q：在部署 KFS 数据分发时，有哪些已验证的版本组合？
A：官方文档已验证 Kingbase FlySync V001R006C003B20220107 版本与 Oracle 11.2.0.4.0 版本的兼容性，可作为参考基准。

## 7. 最佳实践

### 7.1 高可用架构下的配置建议
在RAC或DataGuard环境中，建议配置KFS的HA集群模式，以实现源端代理的高可用。确保KFS集群节点与Oracle节点的网络延迟最小化，避免同步延迟。

### 7.2 迁移过程中的数据一致性保障
在执行不停机迁移时，建议在业务低峰期启动全量同步，并在业务高峰期仅进行增量同步。迁移切换前，务必进行多轮数据一致性校验，确保源端与目标端数据完全一致。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
