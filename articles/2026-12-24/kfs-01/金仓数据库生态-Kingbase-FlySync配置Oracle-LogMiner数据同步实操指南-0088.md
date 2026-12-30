# 金仓数据库生态｜Kingbase FlySync配置Oracle LogMiner数据同步实操指南

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一套<strong>可落地的操作指南</strong>，指导用户完成基于 Oracle LogMiner 技术的数据同步链路搭建。本指南适用于 Oracle RAC、Data Guard (DG) 及 Active Data Guard (ADG) 等主流架构，重点解决源端预处理、KFS 关键参数配置及链路验证等核心运维问题。

## 1. 操作目标与环境准备

### 1.1 操作目标
本操作旨在通过配置 KFS 的 LogMiner 抽取器，实现从 Oracle 源端到目标库的实时数据同步。<strong>核心目标</strong>是确保在源端性能影响最小的前提下，建立稳定、低延迟的数据同步通道。

### 1.2 环境准备与前置检查
在开始配置前，需确认以下环境条件已满足：
- <strong>网络连通性</strong>：KFS 服务器与 Oracle 源端网络互通，确保能访问 Oracle 的归档日志路径或 Redo Log 路径。
- <strong>依赖项检查</strong>：
  - 确认 Oracle 源端已安装 LogMiner 支持包（`dbmslm.sql` 等）。
  - 确认 Oracle 数据库已开启最小附加日志（Supplemental Log Data）。
  - 确认同步专用用户已创建并赋予必要权限。
- <strong>注意事项</strong>：LogMiner 方式解析<strong>无需配置 ASM 相关参数</strong>，简化了部署复杂度。此外，Oracle 开启 LogMiner 后会产生 alter 日志文件，需建立定期清理机制以避免磁盘满导致同步中断。

## 2. Oracle 源端配置（前置步骤）

此阶段需在 Oracle 源端数据库执行，建议由具备 DBA 权限的人员操作。

### 2.1 安装 LogMiner 支持包
KFS 依赖 Oracle 原生的 LogMiner 接口解析日志，因此必须先安装相关 PL/SQL 包。

<strong>操作命令</strong>：
```sql
-- 以 sys 或具有 DBA 权限的用户登录
@?/rdbms/admin/dbmslm.sql
@?/rdbms/admin/dbmslmd.sql
@?/rdbms/admin/dbmslms.sql
```

<strong>验证方法</strong>：
执行以下 SQL 查询，确认包状态为 `VALID`：
```sql
SELECT object_name, status FROM dba_objects
WHERE object_name IN ('DBMS_LOGMNR', 'DBMS_LOGMNR_D', 'DBMS_LOGMNR_INTERNAL');
```

### 2.2 开启附加日志与日期格式设置
为了捕获完整的行变更数据，必须开启附加日志。

<strong>操作命令</strong>：
```sql
-- 开启最小附加日志
ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;

-- 可选：设置会话日期格式以匹配 KFS 预期，避免解析错误
ALTER SESSION SET NLS_DATE_FORMAT='YYYY-MM-DD';
```

<strong>验证方法</strong>：
查询 `V$DATABASE` 视图，确认 `SUPPLEMENTAL_LOG_DATA_MIN` 列为 `YES`：
```sql
SELECT supplemental_log_data_min FROM v$database;
```

### 2.3 创建同步用户并赋予权限
创建一个专用的同步用户，并赋予最小必要权限，遵循安全最小化原则。

<strong>操作步骤</strong>：
1. 创建同步用户（示例用户名为 `kfs_sync_user`）：
   ```sql
   CREATE USER kfs_sync_user IDENTIFIED BY <strong>your_strong_password</strong>;
   ```
2. 赋予权限：
   ```sql
   GRANT CONNECT, CREATE SESSION TO kfs_sync_user;
   GRANT CREATE MINING MODEL TO kfs_sync_user;
   GRANT LOGMINING TO kfs_sync_user;
   GRANT EXECUTE ON DBMS_FLASHBACK TO kfs_sync_user;
   GRANT EXECUTE ON DBMS_LOGMNR TO kfs_sync_user;
   GRANT SELECT ON V_$LOG TO kfs_sync_user;
   GRANT SELECT ON V_$LOGMNR_CONTENTS TO kfs_sync_user;
   ```

## 3. KFS 安装部署与基础配置

### 3.1 安装部署
按照标准流程解压 KFS 安装包，并在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。

<strong>关键步骤</strong>：
1. 执行 `fspm validate` 校验配置文件语法。
2. 执行 `fspm install` 安装服务。
3. 复制 `license.dat` 到安装目录。
4. 启动服务：`replicator start`。

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认服务状态为 `state: ONLINE`。

### 3.2 关键配置文件修改
在 `flysync.ini` 中配置 Oracle 源端抽取器参数。

<strong>配置示例</strong>：
```ini
[oracle_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1521
replication-user=kfs_sync_user
replication-password=<strong>your_strong_password</strong>
datasource-type=oracle
# 关键配置：指定使用 LogMiner 方式
oracle-extractor-method=logminer
# 关键配置：SCN 阈值控制，默认 5000，避免大跨度 SCN 影响性能
replicator.extractor.dbms.scnSegmentationThreshold=5000
enable-heterogeneous-master=true
```

<strong>参数说明</strong>：
- <strong>`oracle-extractor-method=logminer`</strong>：明确指定使用 LogMiner 解析方式，这是支持 RAC/DG/ADG 环境的关键。
- <strong>`scnSegmentationThreshold`</strong>：控制 LogMiner 查询数据的阈值。<strong>默认值为 5000</strong>，可根据实际数据量调整以平衡性能与稳定性。

<strong>版本适配性</strong>：
请确保配置语法与当前 KFS 版本的官方文档一致。KFS 版本序列与数据库产品相互独立，具体版本兼容性建议向厂商确认。

## 4. 启动同步与验证测试

### 4.1 启动同步链路
配置完成后，通过命令行或管理界面启动 Extract 和 Replicator 进程。

<strong>操作</strong>：
```bash
# 启动提取器
fsrepctl start extractor
# 启动复制器
fsrepctl start replicator
```

<strong>预期结果</strong>：
Extract 进程状态变为 `Running`，开始捕获 Redo Log 或 Archive Log，日志中应出现 `LogMiner session started` 记录。

### 4.2 数据一致性验证
通过以下步骤验证同步链路是否正常工作：

1. <strong>日志监控</strong>：
   检查 KFS 日志文件（如 `fsrepsvc.log`），确认 LogMiner 会话已启动，且 `appliedLastSeqno` 持续增长。

2. <strong>数据比对</strong>：
   - 在 Oracle 源端插入一条测试数据。
   - 观察目标端是否在秒级内同步该数据。
   - 对比源端与目标端的 SCN 号，确认无滞后过大。

<strong>验证方法</strong>：
执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务稳定，并检查 `appliedLatency` 指标。

## 5. 常见问题与最佳实践

### 5.1 常见问题 (FAQ)

### Q: 在 Oracle RAC 环境下，KFS LogMiner 同步是否支持所有节点？
A: 是的，KFS 支持基于 Oracle RAC 作为源端。需确保 KFS 能访问所有节点的归档日志路径，或配置统一归档位置。

### Q: 配置 LogMiner 同步时，是否需要修改 Oracle 的 ASM 相关参数？
A: 不需要。LogMiner 方式解析不需要配置 ASM 相关参数，这简化了部署流程。

### Q: 同步用户对 Oracle 数据库有哪些最小权限要求？
A: 至少需要 `CONNECT`, `CREATE SESSION`, `CREATE MINING MODEL`, `LOGMINING`，以及对 `V_$LOG`, `V_$LOGMNR_CONTENTS` 的 SELECT 权限和 `DBMS_LOGMNR` 的执行权限。

### Q: 如何判断 KFS LogMiner 同步链路是否正常工作？
A: 检查 KFS 日志中是否有 LogMiner 会话启动记录，观察 Extract 进程的 SCN 是否随源端日志推进而增加，并通过业务数据插入测试验证端到端延迟。

### Q: LogMiner 方式对 Oracle 源端的性能影响有多大？
A: 影响较小。同步工具与源数据库分离部署，经验显示 CPU 占用 <10%，内存占用 <128MB。

### 5.2 最佳实践

💡 <strong>建议定期清理归档日志</strong>：Oracle 开启 LogMiner 后会产生 alter 日志文件，建议设置定时任务清理旧日志，避免磁盘满导致同步停止。

💡 <strong>建议权限最小化</strong>：同步用户仅赋予必要权限，不赋予 DBA 权限，以降低安全风险。

💡 <strong>建议配置监控告警</strong>：配置 KFS 对 Extract/Replicator 状态及延迟的监控告警，确保故障及时发现。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
