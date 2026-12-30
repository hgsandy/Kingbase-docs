# 金仓数据库生态｜Kingbase FlySync实现业务不停机数据同步部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/dfc130d4-5635-469b-baa3-c51114eb5f23.webp)

本指南面向已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师，旨在提供一套<strong>业务不停机迁移</strong>的实操方案。核心操作目标是通过“[存量数据初始搬迁 + 增量数据实时同步](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/migration_step)”的组合策略，实现从源数据库到目标数据库的无缝切换。适用环境为异构数据源（如多种主流关系型数据库、开源数据库、云数据库等）向金仓数据库（KingbaseES）的迁移场景。

## 1. 操作目标与架构概述

### 1.1 适用场景与目标
本方案适用于对业务连续性要求极高的核心系统迁移。传统全量搬迁需停机窗口，而KFS通过并行处理机制，在源库业务持续运行的前提下完成数据搬迁。

### 1.2 迁移架构概述（存量+增量）
KFS的不停机迁移架构由两个并行阶段组成：
1.  <strong>存量数据搬迁</strong>：利用快照技术或集成工具（如KDTS或KFS Loader）对源库当前数据进行整体传输和加载。
2.  <strong>增量数据同步</strong>：基于物理日志解析技术，从指定位置开始捕获增量数据，经过转换、过滤、序列化处理，批量载入目标端。

<strong>关键机制</strong>：在存量搬迁过程中，KFS同步捕获新产生的增量数据。最终一站式完成存量数据和增量数据的迁移，保证数据无丢失。

## 2. 环境准备

### 2.1 系统与依赖要求
确保源库和目标库的网络互通，且目标库（KingbaseES）已就绪。KFS作为独立于数据库运行的数据同步软件，需部署在具备足够I/O吞吐能力的中间节点或目标库所在节点。

### 2.2 源库与目标库兼容性检查
KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。具体版本兼容性建议向厂商确认。

### 2.3 前置检查清单
- <strong>日志模式</strong>：源库需开启物理日志记录（如WAL或Redo日志），以支持增量捕获。
- <strong>权限</strong>：同步用户需具备读取源库日志及目标库写入权限。
- <strong>资源</strong>：确保迁移期间源库CPU和IO资源充足，避免影响业务查询。

## 3. 安装部署

### 3.1 KFS 服务端安装
1.  解压安装包至指定目录。
2.  在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。
3.  执行校验命令：
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：无报错输出，提示配置校验通过。

4.  执行安装命令：
    ```bash
    fspm install
    ```
    <strong>预期结果</strong>：安装完成，生成服务脚本。

5.  复制 `license.dat` 到安装目录 `install-directory`。

### 3.2 启动与验证
启动同步服务并验证状态：
```bash
replicator start
fsrepctl services
```
<strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。

⚠️ <strong>警告</strong>：不要使用 `start.sh` 或 `<安装包解压目录>/tools` 等未授权路径启动服务；不要导出 `KFS_HOME` 等不存在的环境变量，配置应写入 `flysync.ini` 的 `[defaults]` 段。

## 4. 配置步骤

### 4.1 配置存量数据搬迁
存量搬迁通常配合KDTS或KFS内置Loader执行。在 `flysync.ini` 中配置源端和目标端信息。

<strong>示例配置片段</strong>：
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
```

### 4.2 配置增量同步链路（CDC）
增量同步依赖物理日志解析。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- `property=replicator.filter.replicate.do`：控制同步对象范围（如 `flysync.*`）。

### 4.3 关键参数说明（断点续传、错误处理）
为确保迁移稳定性，需配置容错与恢复参数：

```ini
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
<strong>注意</strong>：上述参数为默认值。若需调整，请根据实际网络状况修改。

## 5. 验证测试

### 5.1 存量数据一致性校验
启动搬迁任务后，监控统计信息。KFS支持统计展现搬迁模式、条目数、结果状态及异常信息。

<strong>验证方法</strong>：
执行 `fsrepctl wait -state ONLINE -limit 300` 等待服务稳定。
检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`，确认无大量错误记录。

### 5.2 增量同步延迟与稳定性测试
通过监控 `appliedLastSeqno` 的增长和 `appliedLatency` 来评估同步延迟。

<strong>验证方法</strong>：
在源库执行少量DML操作，观察目标库是否实时同步。
<strong>预期结果</strong>：同步状态保持 `state: ONLINE`，延迟在可接受范围内。

### 5.3 业务切换前的最终验证
在正式切换前，建议进行全量校验。KFS支持校验/修复功能，确保数据一致性。

## 6. 常见问题

### Q：KFS实现不停机迁移的核心原理是什么？
A：核心原理是“存量快照搬迁 + 增量物理日志解析”。存量数据通过快照整体传输，同时KFS从指定位置捕获增量数据，通过转换、过滤、序列化后批量载入目标端，实现业务零中断。

### Q：存量数据搬迁时，如何确保不影响源库的正常业务查询？
A：KFS通过异步读取物理日志和快照技术，避免对源库施加排他锁。建议监控源库IO和CPU，必要时进行限流。

### Q：如果迁移过程中发生网络中断，KFS是否支持断点续传？
A：支持。KFS具备断点续传能力，网络恢复后可从上次中断点继续同步，无需重新全量搬迁。

### Q：如何监控增量同步的实时延迟？
A：通过 `fsrepctl` 命令查看 `appliedLatency` 字段，或监控日志中的 `appliedLastSeqno` 增长速率。

### Q：遇到少量数据转换错误时，系统如何处理以保证迁移继续？
A：KFS支持忽略错误继续搬迁。出错数据会单独保存在 `failure_record_file.log` 中，不影响其他数据的同步进度。

## 7. 最佳实践

### 7.1 迁移窗口规划建议
虽然支持不停机，但建议在业务低峰期启动大规模存量搬迁，以减少对源库资源的竞争。

### 7.2 资源隔离与限流策略
<strong>💡 建议</strong>：在 `flysync.ini` 中配置合理的线程数和批量大小，避免同步进程耗尽源库连接池或IO带宽。

### 7.3 回滚方案准备
在切换前，保留源库的只读副本或快照，以便在出现严重数据不一致时快速回滚。

💡 <strong>建议</strong>：定期备份迁移过程中的配置和日志，便于故障排查。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
