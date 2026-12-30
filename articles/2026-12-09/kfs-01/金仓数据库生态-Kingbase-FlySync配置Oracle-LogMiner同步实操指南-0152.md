# 金仓数据库生态｜Kingbase FlySync配置Oracle LogMiner同步实操指南

本文旨在指导运维工程师和DBA在已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的环境中，完成基于Oracle源端的LogMiner解析模式配置。通过本文操作，读者将掌握如何在Oracle RAC、Data Guard (DG) 或 Active Data Guard (ADG) 环境下，利用LogMiner技术实现高效、低影响的增量数据同步。

<strong>适用环境</strong>：
- <strong>源端</strong>：Oracle数据库（支持单机、RAC、DG、ADG）。
- <strong>目标端</strong>：支持多种主流关系型数据库、开源数据库及云数据库。
- <strong>KFS版本</strong>：标准命令行部署环境。

## 1. 操作目标与适用环境

### 1.1 操作目标
本指南的核心目标是配置KFS使用LogMiner解析方式，从Oracle源端捕获增量数据变更。LogMiner基于解析在线日志工作，对源端性能影响较小，且支持断点续传，便于控制解析位置和速度。

### 1.2 适用场景
<strong>关键结论</strong>：LogMiner解析方式特别适用于Oracle数据库中存在<strong>压缩表、加密表或加密表空间中的表</strong>的场景。在这些特殊表类型下，redo方式无法解析，必须使用LogMiner解析方式。此外，当客户不允许KFS与数据库部署在同一台机器上时，也需使用LogMiner工具获取redo日志内容，实现源端与同步工具的物理隔离。

## 2. 环境准备与前置检查

在配置KFS之前，必须确保Oracle源端满足以下前置条件。这些配置是LogMiner正常工作的基础，缺失任何一项都可能导致同步失败或数据不一致。

### 2.1 安装LogMiner组件
Oracle数据库需安装LogMiner相关包。请确保已执行以下SQL脚本以启用相关功能：
```sql
@?/rdbms/admin/dbmslm.sql
@?/rdbms/admin/dbmslmd.sql
@?/rdbms/admin/dbmslms.sql
```
执行后应无报错信息，表明LogMiner接口已就绪。

### 2.2 开启附加日志
为了捕获完整的变更数据，必须开启数据库的附加日志。执行以下命令：
```sql
ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
```
<strong>预期结果</strong>：数据库成功开启附加日志，确保所有列的变更都能被LogMiner捕获。

### 2.3 无需配置ASM参数
与redo方式不同，<strong>LogMiner解析方式不需要配置ASM相关参数</strong>。这简化了部署流程，特别是对于使用ASM存储的Oracle数据库，无需额外处理ASM实例的连接配置。

## 3. KFS安装部署

KFS的安装遵循标准命令行形态。请确保在安装用户 `$HOME` 目录下拥有写权限。

### 3.1 安装链路
1.  <strong>解压安装包</strong>：将KFS安装包解压至指定目录。
2.  <strong>编写配置</strong>：在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。
3.  <strong>校验配置</strong>：执行整行不带参数的校验命令：
    ```bash
    fspm validate
    ```
4.  <strong>执行安装</strong>：执行安装命令：
    ```bash
    fspm install
    ```
5.  <strong>部署License</strong>：将 `license.dat` 复制到 `install-directory` 下。
6.  <strong>启动服务</strong>：启动复制器服务：
    ```bash
    replicator start
    ```

### 3.2 验证安装状态
执行以下命令检查服务状态，确认服务处于在线状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志排查原因。

## 4. KFS配置步骤

### 4.1 创建同步用户与权限分配
在Oracle源端创建专用的同步用户，并赋予必要的权限。权限包括连接、会话创建、LogMining权限以及对视图的查询权限。

<strong>关键权限清单</strong>：
- `CONNECT`, `CREATE SESSION`
- `LOGMINING`
- `SELECT ON V_$LOG` 及相关视图权限

请确保同步用户具备读取归档日志和在线日志的权限。

### 4.2 KFS同步链路配置
在 `flysync.ini` 中配置源端为Oracle，目标端为目标数据库。对于LogMiner模式，需确保配置了正确的解析参数。

虽然具体的 `flysync.ini` 内容因环境而异，但需确保以下关键点：
1.  <strong>数据源类型</strong>：设置为Oracle。
2.  <strong>解析方式</strong>：指定为LogMiner。
3.  <strong>断点续传配置</strong>：确保配置了合理的 `repl_auto_recovery_max_attempts` 等参数，以支持断点续传。

<strong>验证方法</strong>：配置完成后，重启KFS服务，观察日志中是否有LogMiner启动成功的提示。

## 5. 验证测试

### 5.1 链路连通性验证
执行以下命令等待服务进入在线状态：
```bash
fsrepctl wait -state ONLINE -limit 60
```
<strong>预期结果</strong>：命令在60秒内返回成功，且服务状态为 `state: ONLINE`。

### 5.2 数据同步一致性验证
在Oracle源端进行少量数据变更（INSERT/UPDATE/DELETE），并在目标端查询验证数据是否同步。

<strong>Oracle端验证SQL</strong>：
可以通过以下SQL验证LogMiner是否能正常捕获变更：
```sql
SELECT sql_redo, sql_undo, seg_owner FROM v$logmnr_contents;
```
<strong>预期结果</strong>：能查询到最近的DML操作记录，表明LogMiner解析正常。

## 6. 常见问题排查

### 6.1 归档日志删除导致同步中断
<strong>问题描述</strong>：Oracle归档文件被删除会导致LogMiner解析找不到对应SCN，从而报错停机。
<strong>解决方案</strong>：
1.  确保KFS的断点续传机制能正确记录解析位置。
2.  在清理Oracle归档日志前，确认KFS已解析到最新的SCN。
3.  建议配置自动化脚本，在清理归档前检查KFS的同步进度。

### 6.2 主键更新导致的目标端冲突
<strong>问题描述</strong>：主键表使用 `update+1` 更新主键时，LogMiner日志顺序可能反转，导致目标端冲突。
<strong>解决方案</strong>：
1.  避免在高频场景下直接更新主键。
2.  若必须更新，需在目标端配置相应的冲突解决策略（如最后写入获胜或手动干预）。
3.  监控 `failure_record_file.log` 日志，及时发现并处理冲突记录。

### 6.3 大对象表数据完整性保障
<strong>问题描述</strong>：大对象表在某些复杂使用场景下可能存在不记录大对象的情况。
<strong>解决方案</strong>：
1.  对于包含大对象（LOB）的表，需进行专项测试，验证数据完整性。
2.  若发现数据丢失，需评估是否需采用其他同步方式或应用层补偿机制。
3.  具体兼容性建议联系厂商确认，因为不同Oracle版本对LOB的支持可能存在差异。

## 7. 最佳实践

### 7.1 性能监控与资源限制
<strong>关键建议</strong>：LogMiner方式同步工具与源数据库分离部署时，无需额外占用数据库CPU和内存资源。但需注意，<strong>官方接口LogMiner解析性能不高</strong>，受机器影响，一般情况下解析不足 <strong>2M/S</strong>。

<strong>资源监控指标</strong>：
- <strong>CPU占用</strong>：正常同步工具占用CPU为单颗CPU的 <strong>10%以下</strong>。
- <strong>内存占用</strong>：一般设置 <strong>128MB以下</strong>。

建议定期监控KFS服务的资源占用情况，若超过上述阈值，需考虑扩容或优化同步链路。

### 7.2 日志管理与断点续传建议
<strong>日志管理</strong>：LogMiner打开后在Oracle端产生alter日志，需定期清理。<strong>日志记录功能无法关闭</strong>（Oracle 10.2.05版本引入），因此需制定严格的归档日志清理策略，避免磁盘空间耗尽。

<strong>断点续传</strong>：
1.  确保 `flysync.ini` 中配置了合理的 `repl_auto_recovery_max_attempts`（默认30次）、`repl_auto_recovery_delay_interval`（默认60s）和 `repl_auto_recovery_reset_interval`（默认300s）。
2.  这些参数确保了在短暂的网络中断或Oracle日志不可用时，KFS能自动重试并恢复同步，无需人工干预。

<strong>💡 建议</strong>：在生产环境中，建议将KFS的监控指标（如 `appliedLatency`、`appliedLastSeqno`）接入统一的监控平台，以便及时发现同步延迟或停滞问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
