# 金仓数据库生态｜Kingbase FlySync集成Debezium实时同步配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ca0d1bf1-1499-49ad-891f-14a13d38b96a.webp)

本文档面向已采购<strong>电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过集成Flink CDC连接器支持Debezium技术，实现从异构数据源到[金仓数据库](https://www.kingbase.com.cn/news/details_584_21972.html)（KingbaseES）的亚秒级实时同步。

## 1. 操作目标

### 1.1 适用场景与目标
本指南适用于需要将MySQL、Oracle等异构数据源的数据实时同步至KingbaseES的场景。KFS具备实时同步、断点续传及数据校验能力，能够应对数据库重启、主备切换或软件故障后的数据恢复需求。

### 1.2 架构概述
KFS通过Flink SQL创建同步表，使用`kingbase-cdc`连接器对接源端。底层集成Debezium技术解析变更数据捕获（CDC）日志。同步进程对源系统CPU占用率控制在5%以内，最小数据同步延迟可达50ms。

## 2. 环境准备

### 2.1 系统资源要求
KFS的性能表现与硬件配置密切相关。在1C2G（1核2G）环境下，KFS的增量同步能力约为文档给出的吞吐口径/天，这并非全量搬迁指标，全量搬迁对外口径为文档给出的全量搬迁口径。请勿将低配环境的增量指标线性外推至全量场景。

### 2.2 前置依赖检查
确保源数据库已开启归档日志（如MySQL的binlog，Oracle的Archive Log）。KFS依赖Flink CDC连接器，需确认Flink集群版本与连接器兼容性。

### 2.3 网络与端口规划
部署前需规划以下默认端口，确保防火墙放行：
- <strong>Kufl端口</strong>：默认3112，用于KFS内部服务通信。
- <strong>RMI端口</strong>：默认11000，用于远程接口调用。
- <strong>管控平台端口</strong>：默认8089。
- <strong>服务中心端口</strong>：默认8090。
- <strong>比对服务端口</strong>：默认8091。
⚠️ <strong>警告</strong>：8088端口无官方默认依据，请勿将其配置为默认管控端口。若需自定义端口，请确保不与现有服务冲突。

## 3. 安装部署

### 3.1 KFS服务安装与启动
1. <strong>解压安装包</strong>：将KFS安装包解压至指定目录。
2. <strong>编写配置文件</strong>：在安装用户的 `$HOME` 目录下编写 `flysync.ini`。
3. <strong>校验配置</strong>：执行 `fspm validate` 命令校验 `flysync.ini` 语法。
4. <strong>安装服务</strong>：执行 `fspm install` 安装KFS服务。
5. <strong>部署License</strong>：复制 `license.dat` 到安装目录。
6. <strong>启动服务</strong>：执行 `replicator start` 启动同步进程。

### 3.2 Flink CDC环境配置
KFS通过Flink SQL任务集成Debezium。需确保Flink集群已安装`kingbase-cdc`连接器依赖包。

## 4. 配置步骤

### 4.1 创建同步任务（Flink SQL示例）
在Flink SQL客户端中创建同步表，指定源端为Debezium兼容的CDC连接器，目标端为KingbaseES。

```sql
CREATE TABLE source_table (
    id INT,
    name STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'connector' = 'kingbase-cdc',
    'hostname' = 'DB_HOST',
    'port' = '3306',
    'username' = 'sync_user',
    'password' = '<占位符>',
    'database-name' = 'source_db',
    'table-name' = 'source_table'
);

CREATE TABLE target_table (
    id INT,
    name STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'connector' = 'kingbase',
    'hostname' = 'DB_HOST',
    'port' = '54321',
    'username' = 'sync_user',
    'password' = '<占位符>',
    'database-name' = 'target_db',
    'table-name' = 'target_table'
);

INSERT INTO target_table SELECT * FROM source_table;
```

### 4.2 关键参数详解
在`flysync.ini`或Flink SQL中，需配置Debezium相关参数以控制同步行为：
- <strong>`debezium.snapshot.mode`</strong>：控制初始快照模式。首次同步建议设为`initial`，后续增量同步设为`never`以提升性能。
- <strong>`replication-host/port/user`</strong>：指定源端数据库连接信息。
- <strong>`datasource-type`</strong>：指定源端类型，如`mysql`或`oracle`。

### 4.3 拓扑结构配置
KFS支持1对1、1对N、N对1、双向及级联等多种拓扑结构。在`flysync.ini`中通过`role`（master/slave）和`members`列表定义节点角色。

## 5. 验证测试

### 5.1 服务状态验证
执行以下命令检查KFS服务状态：
```bash
fsrepctl services
```
预期结果：所有同步服务状态显示为 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，需检查日志。

### 5.2 实时同步链路验证
在源端插入测试数据，观察目标端是否实时出现。同时监控同步延迟指标，正常情况下的最小延迟应接近50ms。

### 5.3 数据一致性校验
KFS具备自动校验与修复能力。执行校验任务后，系统会自动比对源端与目标端数据。若发现不一致，KFS会根据配置策略进行修复或记录差异。

## 6. 常见问题

### 6.1 同步延迟过高排查
若延迟超过50ms，首先检查源端CPU占用率。KFS设计目标为源端CPU占用率低于5%。若占用率高，需优化源端查询或增加KFS资源。

### 6.2 断点续传失败处理
KFS支持断点续传。若同步中断，重启服务后应自动从最后提交的Checkpoint恢复。若失败，检查`failure_record_file.log`日志，确认网络或源端连接状态。

### 6.3 连接器兼容性问题
确保Flink CDC连接器版本与源端数据库版本兼容。例如，MySQL 8.0需使用支持其新认证方式的连接器版本。

### 6.4 端口冲突解决
若默认端口（3112, 11000等）被占用，需在`flysync.ini`中修改对应端口，并确保防火墙放行新端口。

### 6.5 数据校验异常处理
若校验发现大量不一致，检查源端是否有未提交事务或并发写入冲突。KFS的修复机制需配置`enable-heterogeneous-master`等参数以支持异构修复。

## 7. 最佳实践

### 7.1 性能优化建议
- <strong>合理配置快照模式</strong>：生产环境增量同步时，将`debezium.snapshot.mode`设为`never`，避免重复全量扫描。
- <strong>控制并发度</strong>：根据源端承受能力，调整Flink任务的并行度，避免对源库造成过大压力。

### 7.2 高可用与故障恢复
KFS支持高可用部署。在HA模式下，至少需2台机器加1个虚拟节点。当主节点故障时，系统会自动切换至备用节点，确保同步链路不中断。恢复参数默认值为：最大尝试次数30次，延迟间隔60秒，重置间隔300秒。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
