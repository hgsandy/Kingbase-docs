# 金仓数据库生态｜Oracle到金仓同步：Kingbase FlySync LogMiner部署指南

本文旨在为运维工程师提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>基于LogMiner技术从Oracle数据库迁移至金仓数据库的实操指南。通过本指南，您可以完成从Oracle RAC、DG或ADG环境到金仓数据库的增量数据同步部署。

**核心能力说明**：KFS支持基于Oracle RAC、Oracle DG主机、Oracle ADG主机作为源端，使用LogMiner方式进行增量数据同步。该方式对源端性能影响较小，但需对源端进行特定配置。

## 1. 操作目标

### 1.1 适用场景与环境

本指南适用于需要将Oracle数据库数据实时同步至金仓数据库的场景。
**适用环境**：
- **源端**：支持Oracle RAC、Oracle Data Guard (DG)、Oracle Active Data Guard (ADG) 架构。
- **目标端**：金仓数据库（KingbaseES）。
- **同步模式**：基于LogMiner解析在线日志的增量同步。

**核心结论**：KFS使用LogMiner方式同步时，同步工具与源数据库分离部署，无需额外占用数据库的CPU和内存资源。正常同步工具占用CPU为单颗CPU的10%以下，内存一般设置128MB以下。

### 1.2 核心能力说明

KFS通过LogMiner接口获取Oracle redo日志中的具体内容，实现数据变更捕获。
- **解析方式**：基于解析在线日志的形式，由LogMiner做日志解析。
- **适用性**：在Oracle离线日志解析场景中，KFS支持LogMiner工具获取Oracle redo日志中的具体内容。
- **特殊场景**：对于压缩表、加密表、加密表空间中的表，Redo不能解析，必须使用LogMiner解析。

## 2. 环境准备

在部署KFS之前，必须对Oracle源端进行必要的配置，以确保LogMiner能够正常捕获数据变更。

### 2.1 系统要求与前置检查清单

- 确认Oracle数据库版本（10g/11g/12c等）。
- 确认Oracle数据库处于归档模式（Archive Log Mode）。
- 确认有足够的磁盘空间存放Oracle的alter日志文件，因为LogMiner打开后在Oracle端会产生日志文件，需定期清理。

### 2.2 Oracle源端关键配置步骤

#### 2.2.1 安装LogMiner包

在Oracle数据库中执行以下脚本以安装LogMiner相关包：

```sql
@?/rdbms/admin/dbmslm.sql
@?/rdbms/admin/dbmslmd.sql
@?/rdbms/admin/dbmslms.sql
```

**预期结果**：执行无报错，数据库中存在LogMiner相关视图和包。

#### 2.2.2 开启附加日志

执行以下SQL开启数据库级别的附加日志：

```sql
ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
```

**预期结果**：提示Database altered，表示附加日志已开启。

#### 2.2.3 创建同步用户并授权

创建用于同步的用户并赋予特定权限：

```sql
CREATE USER sync_user IDENTIFIED BY <password>;
GRANT CONNECT, CREATE SESSION TO sync_user;
GRANT CREATE MINING MODEL TO sync_user;
GRANT LOGMINING TO sync_user;
GRANT SELECT ON V_$LOG TO sync_user;
GRANT SELECT ON V_$LOGFILE TO sync_user;
GRANT SELECT ON V_$ARCHIVED_LOG TO sync_user;
GRANT SELECT ON V_$DATABASE TO sync_user;
GRANT SELECT ON V_$LOGMNR_CONTENTS TO sync_user;
```

**预期结果**：用户创建成功，权限授予无报错。

#### 2.2.4 设置NLS_DATE_FORMAT

为确保日期格式解析正确，需设置NLS_DATE_FORMAT并重启数据库（或重启会话）：

```sql
ALTER SYSTEM SET NLS_DATE_FORMAT='YYYY-MM-DD HH24:MI:SS' SCOPE=BOTH;
```

**预期结果**：配置生效，后续会话中日期格式统一。

## 3. 安装部署

### 3.1 KFS组件安装概述

KFS的安装遵循标准命令行形态。
1. 解压安装包。
2. 在安装用户 $HOME 写 `flysync.ini`。
3. 执行 `fspm validate`（整行不带参数）校验配置。
4. 执行 `fspm install` 安装组件。
5. 复制 `license.dat` 到 install-directory。
6. 启动服务：`replicator start`。

**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到 `state: ONLINE`。

### 3.2 配置LogMiner同步链路

#### 3.2.1 源端连接配置

在 `flysync.ini` 中配置源端Oracle连接信息。由于知识库未提供具体版本下的完整配置模板，此处仅列出关键配置项逻辑：
- 指定 `datasource-type=mysql` 或 `kingbase` 等目标类型。
datasource-mysql-conf=<my.cnf 路径>
- 配置 `replication-host` 为Oracle IP，`replication-port` 为Oracle端口（如1521）。
- 配置 `replication-user` 和 `replication-password` 为前述创建的用户凭证。
- 启用LogMiner解析模式（具体参数名需参考对应版本手册，通常涉及 `enable-heterogeneous-master` 等标志位）。

#### 3.2.2 目标端（KES/KFS）配置

配置目标端KES的连接信息，包括主机、端口、用户及密码。确保目标端数据库已创建对应的表结构（可通过KFS的DDL同步功能或手动创建）。

**验证方法**：启动KFS后，检查 `fsrepsvc.log` 和 `replicator-user.log`，确认无连接错误。

## 4. 配置步骤

### 4.1 关键参数详解

- **解析模式**：LogMiner是Oracle官方接口，KFS视为黑盒，无法修复自带BUG。
- **性能限制**：LogMiner解析性能不高，一般情况下解析不足2M/S。
- **日志依赖**：Oracle归档文件被删除会导致LogMiner解析找不到SCN，从而报错停机。

### 4.2 版本适配性说明

- **Oracle 12C+**：LogMiner功能在12C中逐渐被替代，不再维护。需评估版本兼容性。
- **特殊表类型**：压缩表、加密表、加密表空间中的表，Redo不能解析，必须使用LogMiner解析。

## 5. 验证测试

### 5.1 连接性验证

执行 `fsrepctl wait -state ONLINE -limit <秒>` 等待服务上线。
**预期结果**：服务状态变为 `ONLINE`。

### 5.2 同步链路验证

在源端Oracle进行少量数据更新，观察目标端KES是否同步。
**预期结果**：目标端数据变更，`appliedLastSeqno` 增长，`appliedLatency` 保持在合理范围。

### 5.3 性能与日志验证

监控Oracle源端的CPU和内存占用。
**预期结果**：同步工具占用CPU < 10%，内存 < 128MB。Oracle端alter日志文件正常生成。

## 6. 常见问题

### Q：KFS使用LogMiner同步时，对Oracle源端的性能影响有多大？
A：影响较小。同步工具与源数据库分离部署，正常占用CPU为单颗CPU的10%以下，内存一般设置128MB以下。

### Q：如何在Oracle端配置以支持KFS的LogMiner同步？
A：需执行以下步骤：1. 安装LogMiner包（dbmslm.sql等）；2. 开启附加日志（ALTER DATABASE ADD SUPPLEMENTAL LOG DATA）；3. 创建同步用户并赋予CONNECT, CREATE SESSION, CREATE MINING MODEL, LOGMINING, SELECT ON V_$LOG等权限；4. 设置NLS_DATE_FORMAT并重启数据库。

### Q：遇到归档日志被删除导致同步中断，该如何处理？
A：LogMiner解析依赖归档日志。若归档日志被删除，会导致解析找不到SCN而报错停机。需配置Oracle日志保留策略，避免磁盘满或日志被过早清理。

### Q：压缩表或加密表是否支持通过LogMiner同步？
A：支持，但必须使用LogMiner解析。Oracle数据库存在压缩表、加密表、加密表空间中的表，Redo不能解析，只能使用LogMiner解析。

### Q：Oracle 12C及以上版本是否推荐使用LogMiner同步？
A：需谨慎。Oracle 12C中LogMiner功能逐渐被替代，不再维护。建议评估版本兼容性，若存在替代方案（如GoldenGate等），可考虑迁移；若必须使用KFS，需确认当前版本对12C+ LogMiner的支持情况。

## 7. 最佳实践

### 7.1 性能优化建议

- **解析性能瓶颈**：LogMiner解析性能一般不足2M/S。对于高吞吐场景，需评估瓶颈，必要时考虑分库分表或增加同步链路。
- **资源分配**：合理分配KFS同步工具的内存和CPU资源，避免过度占用。

### 7.2 日志管理与清理策略

- **定期清理**：LogMiner打开后在Oracle端产生日志文件（alter日志文件），需定期清理，避免磁盘满。
- **保留策略**：配置Oracle归档日志保留策略，确保KFS能获取到完整的SCN序列。

### 7.3 监控与告警设置

- **监控指标**：监控同步延迟、错误日志、资源使用情况。
- **告警设置**：配置告警以便及时处理中断或性能下降。重点关注 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log` 中的ERROR级别日志。

### 💡 建议
**在主键表使用update+1更新主键时，LogMiner日志顺序可能反向，导致目标端冲突。建议避免此类操作或调整同步策略，确保数据一致性。**

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
