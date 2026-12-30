# 金仓数据库生态｜Kingbase FlySync基于Oracle LogMiner的数据同步实操指南

本文档旨在指导运维工程师和DBA在 <strong>金仓异构数据同步软件 Kingbase FlySync（简称KFS）</strong> 环境中，基于 Oracle 数据库实现高效、稳定的数据同步。KFS 支持通过 LogMiner 方式解析 Oracle 在线日志，适用于 Oracle RAC、Oracle Data Guard (DG) 及 Oracle Active Data Guard (ADG) 等多种架构。本指南涵盖从 Oracle 源端配置到 KFS 参数调优的全链路实操步骤，确保同步链路通畅且对源端性能影响最小化。

## 1. 操作目标

### 1.1 适用场景
本指南适用于需要将 Oracle 数据库数据实时同步至目标库（如 KingbaseES、MySQL 等）的场景。KFS 采用 <strong>分离部署</strong> 模式，同步工具独立于 Oracle 数据库运行，通过读取归档日志或在线日志进行解析。这种方式避免了在 Oracle 数据库内部创建触发器或存储过程，从而 <strong>确保源端数据库的纯净性与稳定性</strong>。

### 1.2 同步架构说明
在 LogMiner 模式下，KFS 作为抽取器（Extractor）直接连接 Oracle 实例。
- <strong>源端</strong>：Oracle RAC、Oracle Data Guard (DG) 或 Oracle Active Data Guard (ADG)。
- <strong>解析方式</strong>：基于 Oracle 提供的 LogMiner 技术，解析 redo log 中的 DML/DDL 变更。
- <strong>性能影响</strong>：根据技术资料，该方式对源端性能影响极小，通常占用 <strong>CPU 低于 10%</strong>，<strong>内存低于 128MB</strong>。

## 2. 环境准备

### 2.1 系统与环境要求
- <strong>KFS 服务器</strong>：建议配置不低于 2C4G，确保有足够的 I/O 带宽处理日志解析。
- <strong>网络连通性</strong>：KFS 服务器需能访问 Oracle 源端的监听端口（默认 1521）以及数据同步的目标端端口。
- <strong>权限要求</strong>：执行 KFS 安装的用户需具备 sudo 权限，以便配置系统服务。

### 2.2 前置检查清单
在开始配置前，请确认以下事项：
1. Oracle 数据库版本符合 KFS 兼容性要求（具体版本建议联系厂商确认）。
2. Oracle 数据库处于归档模式（Archive Log Mode）。
3. 目标端数据库已创建，并具备相应的表空间权限。
4. <strong>关键配置</strong>：KFS 安装包已下载至服务器，且 `flysync.ini` 配置文件模板已就绪。

## 3. Oracle 源端配置（关键前置步骤）

LogMiner 方式对 Oracle 源端的配置有严格要求，配置不当会导致同步失败或解析错误。

### 3.1 安装 LogMiner 组件
Oracle 数据库需安装 LogMiner 相关包。以 sys 用户登录数据库，执行以下脚本：
```sql
-- 执行 LogMiner 包安装脚本
@?/rdbms/admin/dbmslm.sql
@?/rdbms/admin/dbmslmd.sql
@?/rdbms/admin/dbmslms.sql
```
> <strong>预期结果</strong>：执行后无报错，PL/SQL 过程已成功创建。

### 3.2 开启附加日志与参数设置
LogMiner 需要读取完整的行变更数据，因此必须开启补充日志（Supplemental Log Data）。同时，需统一日期格式以避免解析异常。

```sql
-- 开启补充日志
ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;

-- 设置 NLS 日期格式，确保 KFS 解析时间字段时格式一致
ALTER SYSTEM SET NLS_DATE_FORMAT='YYYY-MM-DD' SCOPE=BOTH;
```
⚠️ <strong>警告</strong>：修改 `NLS_DATE_FORMAT` 可能影响其他依赖该格式的应用，建议在维护窗口操作或确认应用兼容性。修改后需重启数据库生效，或在会话级别设置。

### 3.3 创建同步用户与授权
创建一个专用用户用于 LogMiner 数据抽取，并赋予最小必要权限。

```sql
-- 创建同步用户
CREATE USER KFS_USER IDENTIFIED BY <strong>StrongPassword123!</strong>;

-- 授予必要权限
GRANT CONNECT, CREATE SESSION TO KFS_USER;
GRANT CREATE MINING MODEL TO KFS_USER;
GRANT LOGMINING TO KFS_USER;
GRANT EXECUTE ON DBMS_FLASHBACK TO KFS_USER;
GRANT EXECUTE ON DBMS_LOGMNR TO KFS_USER;

-- 授予查询 V_$ 视图权限（LogMiner 内部使用）
GRANT SELECT ANY DICTIONARY TO KFS_USER;
GRANT SELECT ON V_$DATABASE TO KFS_USER;
GRANT SELECT ON V_$LOG TO KFS_USER;
GRANT SELECT ON V_$LOGFILE TO KFS_USER;
GRANT SELECT ON V_$LOGMNR_CONTENTS TO KFS_USER;
GRANT SELECT ON V_$LOGMNR_LOGS TO KFS_USER;
```
> <strong>预期结果</strong>：用户 `KFS_USER` 创建成功，且拥有查询数据字典和日志视图的权限。

## 4. KFS 配置步骤

### 4.1 抽取器核心配置
在 KFS 的 `flysync.ini` 配置文件中，源端（Extractor）配置需指定使用 `logminer` 方式。

```ini
[oracle_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1521
replication-user=KFS_USER
replication-password=<strong>StrongPassword123!</strong>
datasource-type=oracle
# 关键配置：指定抽取方法为 logminer
oracle-extractor-method=logminer
```

### 4.2 性能优化参数配置
LogMiner 查询数据时，若 SCN（系统更改号）跨度太大，可能导致性能下降。KFS 提供了 `scnSegmentationThreshold` 参数来控制每次查询的 SCN 范围。

```ini
# 在 [defaults] 或抽取器配置段中
# 默认值为 5000，用于避免大跨度 SCN 查询影响性能
replicator.extractor.dbms.scnSegmentationThreshold=5000
```
<strong>💡 建议</strong>：保持默认值 5000 通常能平衡性能与延迟。若源端事务极小且频繁，可适当调小；若事务极大，可适当调大以减少查询次数，但需监控源端 CPU。

### 4.3 过滤与 DDL 控制
通过配置过滤规则，仅同步业务相关表，减少网络传输和解析开销。

```ini
# 仅同步 flysync 模式下的特定表
property=replicator.filter.replicate.do=flysync.orders,flysync.users

# 控制 DDL 同步行为
svc-extractor-filters=replicate
```
> <strong>预期结果</strong>：KFS 启动后，仅解析配置表中的变更，其他表变更被忽略。

## 5. 验证测试

### 5.1 链路连通性验证
使用 `fspm validate` 命令校验配置文件语法及网络连通性。

```bash
# 执行配置校验
fspm validate
```
> <strong>预期结果</strong>：输出 `Validation passed`，无报错信息。

### 5.2 同步功能与性能验证
启动 KFS 服务，观察日志和状态。

```bash
# 启动 replicator 服务
replicator start

# 检查服务状态
fsrepctl services
```
> <strong>预期结果</strong>：
> 1. 服务状态显示 `state: ONLINE`。
> 2. 查看 `fsrepsvc.log`，应看到 LogMiner 启动日志，且无权限或解析错误。
> 3. 在 Oracle 端插入测试数据，目标端应能实时看到数据变更。
> 4. 监控 Oracle 源端 CPU 和内存，确认资源占用符合预期（CPU < 10%）。

## 6. 常见问题

### Q: KFS 使用 LogMiner 方式同步时，Oracle 端必须安装哪些 SQL 脚本？
A: 必须安装 `dbmslm.sql`、`dbmslmd.sql` 和 `dbmslms.sql`。这些脚本位于 Oracle 安装目录的 `rdbms/admin` 下，需以 sys 用户执行。

### Q: 为什么需要设置 `NLS_DATE_FORMAT='YYYY-MM-DD'`？不设置会有什么后果？
A: LogMiner 解析出的日期字符串格式依赖于数据库的 NLS 设置。若格式不统一，KFS 解析时间字段时可能报错或数据错误。设置为标准格式可确保解析兼容性。

### Q: KFS 配置中的 `scnSegmentationThreshold` 参数默认值是多少，调大或调小对性能有何影响？
A: 默认值为 5000。调小会增加 LogMiner 查询次数，可能增加源端负载；调大可能因单次查询数据量过大导致超时或性能抖动。建议保持默认，除非有明确的性能调优需求。

### Q: LogMiner 方式会在 Oracle 端产生大量日志文件，最佳清理策略是什么？
A: LogMiner 本身不直接删除归档日志，而是依赖 Oracle 的 RMAN 或 `ALTER SYSTEM SWITCH LOGFILE` 机制。建议配置 RMAN 定期清理过期归档日志，并监控表空间使用率，<strong>避免归档日志写满导致数据库挂起</strong>。

### Q: 如果 Oracle 源端是 RAC 架构，LogMiner 抽取方式是否受限？
A: 不受限。KFS 支持从 Oracle RAC 的任何节点进行抽取。建议配置 VIP 或通过负载均衡器连接，确保高可用性。需确保所有节点的归档日志均可被 KFS 访问。

## 7. 最佳实践

### 7.1 源端性能保护策略
- <strong>分离部署</strong>：务必将 KFS 部署在与 Oracle 不同的物理机或虚拟机上，避免资源争抢。
- <strong>监控阈值</strong>：建立监控告警，当 Oracle 源端 CPU 持续高于 10% 或内存占用超过 128MB 时，检查是否有大事务或配置不当。

### 7.2 日志清理与维护建议
- <strong>定期清理</strong>：配置 Oracle 自动清理过期归档日志的策略，防止磁盘空间耗尽。
- <strong>版本一致性</strong>：确保 KFS 与 Oracle 驱动版本兼容，<strong>具体兼容性建议向厂商确认</strong>。
- <strong>断点续传</strong>：KFS 支持断点续传，若同步中断，重启服务后可自动从上次 SCN 继续，无需全量重传。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
