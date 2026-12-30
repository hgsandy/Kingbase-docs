# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与一致性校验指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/75b26238-275e-4952-a401-bfd527a97d53.webp)

## 1. 操作目标

### 1.1 适用场景
本文档面向已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的增量同步部署与校验指南。KFS 独立于数据库运行，不承载业务数据存储与查询，专为异构数据平台提供实时、增量数据同步能力。

适用场景包括：
- <strong>实时复制</strong>：基于 Kingbase xlogical 日志解析的增量数据同步，支持多种主流数据库及数据源。
- <strong>高可用容灾</strong>：在数据库重启、主备切换或软件故障后，利用断点续传机制保证数据不丢失。
- <strong>数据一致性保障</strong>：通过内置的高级校验功能，对分区子表、大表分片及复杂逻辑标记场景进行比对与修复。

### 1.2 预期成果
完成本指南操作后，您将实现：
- 成功配置 KFS 增量同步链路，明确指定同步范围（如特定 Schema）。
- 验证同步链路的连通性，确保源端与目标端连接正常。
- 执行数据一致性校验，识别并修复不一致数据，确保同步状态稳定。

## 2. 环境准备

### 2.1 系统与环境要求
在部署 KFS 前，请确保运行环境满足以下基础要求：
- <strong>操作系统</strong>：支持主流 Linux 发行版（如 CentOS、Ubuntu、Kylin 等）。
- <strong>网络连通性</strong>：KFS 管控节点、源数据库、目标数据库之间需保持网络互通。
- <strong>资源预留</strong>：KFS 企业版具备高性能同步特性，对源系统的 CPU 占用率控制在 <strong>5% 以内</strong>。建议预留足够的磁盘空间用于 KUFL 中间文件存储及日志归档。

### 2.2 前置检查清单
- [ ] 确认源端和目标端数据库版本及兼容性（具体兼容性建议联系厂商确认）。
- [ ] 确认防火墙已开放 KFS 所需端口（RMI 端口默认 11000，KUFL 端口默认 3112，管控平台默认 8089 等）。
- [ ] 确保源端数据库已开启必要的日志解析权限（如 Kingbase xlogical 日志）。
- [ ] 准备具有相应权限的数据库同步用户（sync_user）。

## 3. 安装部署

### 3.1 组件安装与初始化
1. 解压 KFS 安装包至指定目录。
2. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3. 执行校验命令，确保配置无误：
   ```bash
   fspm validate
   ```
4. 执行安装命令：
   ```bash
   fspm install
   ```
5. 将 `license.dat` 复制到安装目录。
6. 启动 replicator 服务：
   ```bash
   replicator start
   ```

### 3.2 关键参数配置
在 `flysync.ini` 中，需配置 `[defaults]` 段及源/目标端服务段。关键配置项包括：
- <strong>RMI 端口</strong>：默认 11000。
- <strong>KUFL 端口</strong>：默认 3112。
- <strong>同步范围</strong>：通过 `property=replicator.filter.replicate.do` 指定，例如 `flysync.*`。
- <strong>Server ID</strong>：确保 `property=replicator.extractor.dbms.serverId` 全局唯一。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围必须通过 `replicator.filter.replicate.do` 控制。

### 3.3 增量同步链路配置
配置源端（Master）与目标端（Slave）的连接参数。以下以 MySQL 源端至 Kingbase 目标端为例：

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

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

💡 <strong>建议</strong>：`repl_auto_recovery_max_attempts` 等恢复参数默认值为 `30`、`60s`、`300s`，此处为示例值，可根据实际业务容忍度调整。

## 4. 验证测试

### 4.1 基础连通性验证
1. 启动服务后，检查服务状态：
   ```bash
   fsrepctl services
   ```
   或
   ```bash
   fsrepctl -service <服务名> status
   ```
   <strong>预期结果</strong>：看到 `state: ONLINE`。不得使用 `running` 或 `active` 等非标准状态描述。
2. 等待同步链路建立：
   ```bash
   fsrepctl wait -state ONLINE -limit 300
   ```
   <strong>预期结果</strong>：命令返回成功，表示链路已就绪。

### 4.2 数据一致性校验与修复
KFS 企业版支持高级数据校验功能，包括分区子表校验、大表分片校验及逻辑标记场景校验。

1. <strong>执行校验任务</strong>：
   支持单次手动、定时或定期周期执行。
2. <strong>查看校验结果</strong>：
   - 支持校验时间毫秒值、按名称搜索比对对象。
   - 支持结果筛选、详情查看及校验同步记录日志。
3. <strong>修复不一致数据</strong>：
   - <strong>自动修复</strong>：配置自动修复校验失败的任务。
   - <strong>跳过策略</strong>：支持校验修复出错跳过。

<strong>验证方法</strong>：执行校验后，应看到 `appliedLastSeqno` 增长及 `appliedLatency` 指标正常，且无 ERROR 状态记录。

## 5. 常见问题

### 5.1 同步延迟过高排查
- <strong>现象</strong>：同步延迟超过预期。
- <strong>排查</strong>：
  - 检查网络带宽及 KUFL 中间文件传输压缩状态。
  - 检查源端数据库日志生成速度及 KFS 多线程并行解析性能。
  - <strong>性能基线</strong>：KFS 企业版最小数据同步延迟为 <strong>50ms</strong>，单源日增归档量上限 <strong>5TB</strong>。若超出此范围，需评估资源扩容。

### 5.2 数据一致性校验失败处理
- <strong>现象</strong>：校验发现数据不一致。
- <strong>处理</strong>：
  - 查看校验日志，定位不一致对象。
  - 根据业务容忍度选择“自动修复”或“跳过”。
  - 对于复杂场景（如目标端增加时间戳/操作类型列仅做 I/D/U 标记），确保校验规则配置正确。

### 5.3 断点续传机制验证
- <strong>场景</strong>：源端数据库重启、主备切换或软件故障。
- <strong>验证</strong>：
  - 故障恢复后，KFS 应自动从断点处继续同步。
  - 检查日志 `fsrepsvc.log` 或 `replicator-user.log`，确认无数据丢失记录，`state` 恢复为 `ONLINE`。

### 5.4 资源占用异常排查
- <strong>现象</strong>：KFS 进程 CPU 占用率超过 5%。
- <strong>排查</strong>：
  - 检查是否配置了过多的并行解析线程。
  - 检查是否同步了超大事务或未优化的复杂查询。
  - 确认是否开启了不必要的日志级别调试。

### 5.5 异构同步中的 DDL 支持
- <strong>说明</strong>：KFS 支持丰富的异构数据源及 DDL 同步。
- <strong>注意</strong>：具体 DDL 兼容性需结合源库与目标库版本确认。若遇到 DDL 同步失败，请检查源库日志解析权限及目标库语法兼容性。

## 6. 最佳实践

### 6.1 性能优化建议
- <strong>并行处理</strong>：启用多处理器、多线程并行解析与入库，提升吞吐量。
- <strong>压缩传输</strong>：启用小事务合并入库及 KUFL 中间文件存储/传输压缩，降低网络带宽占用。
- <strong>资源隔离</strong>：确保 KFS 进程与业务数据库进程资源隔离，避免相互影响。

### 6.2 监控与告警配置
利用 KFS 统一可视化管控平台，配置以下关键监控指标：
- <strong>同步量统计</strong>：历史/今日/昨日累计同步量、日环比。
- <strong>性能指标</strong>：实时同步速度、最大延迟时间、成功率。
- <strong>系统状态</strong>：系统运行天数、延迟 TOP10 列表。

💡 <strong>建议</strong>：定期审查“延迟 TOP10”列表，针对高延迟对象进行专项优化或调整同步策略。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
