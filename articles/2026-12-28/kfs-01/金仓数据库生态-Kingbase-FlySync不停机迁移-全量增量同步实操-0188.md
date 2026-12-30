# 金仓数据库生态｜Kingbase FlySync不停机迁移：全量增量同步实操

本文档面向已采购电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一套<strong>业务无感知的不停机迁移</strong>实操指南。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过“存量数据快照搬迁 + 增量[数据实时同步](https://www.kingbase.com.cn/product/details_552_584.html)”的技术架构，实现异构数据库（如Oracle、MySQL等）向金仓数据库（KingbaseES）的平滑迁移。

操作目标是在业务持续运行的前提下，完成初始数据的全量加载，并实时捕获源库变更，最终通过一致性比对确保数据零丢失。适用环境包括Linux服务器集群，源端支持多种主流关系型数据库，目标端为KingbaseES V9。

## 1. 操作目标与原理概述

### 1.1 不停机迁移适用场景
不停机迁移适用于核心业务系统升级、跨版本升级或从其他商业数据库迁移至金仓数据库的场景。传统全量搬迁通常要求停机窗口，而KFS通过并行执行全量搬迁与增量同步，<strong>将停机时间压缩至最终切换瞬间</strong>，极大降低业务中断风险。

### 1.2 技术原理：快照搬迁与物理日志解析
KFS实现不停机迁移的核心在于两个阶段的协同：
1.  <strong>存量数据搬迁</strong>：配合金仓的数据迁移工具KDTS，对源库当前数据建立快照并整体传输至目标系统加载。此过程在后台异步进行，不阻塞前端业务读写。
2.  <strong>增量数据同步</strong>：KFS基于数据库物理日志解析技术，实时捕获源库产生的增量数据，将其转换为内部协议KUFL后批量载入目标端。

<strong>关键机制</strong>：在存量搬迁期间，KFS持续解析增量日志，确保搬迁期间产生的新数据也能被同步。最终切换时，只需等待增量追平，即可实现数据无丢失切换。

## 2. 环境准备与前置检查

### 2.1 系统与环境要求
确保源库与目标库网络互通，且目标端KingbaseES V9已就绪。KFS服务端需部署在具备足够I/O性能的服务器上，建议预留足够的磁盘空间用于KUFL协议数据的缓存与日志存储。

### 2.2 网络与权限配置检查
检查源库与目标库之间的防火墙策略，确保KFS服务端口（默认RMI端口11000/11001，KUFL端口3112等）畅通。源库需创建专用的同步账号，赋予读取日志及查询元数据的权限；目标库需创建对应的同步账号及数据加载权限。

### 2.3 迁移工具选型确认（KDTS vs Loader）
存量搬迁阶段，KFS可配合金仓的数据迁移工具KDTS，或使用集成在KFS中的ETL工具Flysync Loader。
-   <strong>KDTS</strong>：作为独立组件，适用于复杂的对象转换与大规模数据搬迁，支持多种主流关系型数据库。
-   <strong>Flysync Loader</strong>：集成于KFS内部，配置更轻量，适用于特定场景的批量数据加载。

<strong>建议</strong>：具体选型需结合版本兼容性确认。若需处理复杂的异构对象转换，优先使用KDTS；若仅需高效数据加载，可评估Flysync Loader。两者均支持断点续传与错误忽略机制。

## 3. 安装部署与配置

### 3.1 KFS服务安装与基础配置
1.  解压KFS安装包。
2.  在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3.  执行 `fspm validate` 校验配置合法性（整行不带参数）。
4.  执行 `fspm install` 安装服务。
5.  复制 `license.dat` 至 `install-directory`。
6.  启动服务：`replicator start`。

<strong>预期结果</strong>：服务启动后，通过 `fsrepctl services` 查看状态，应显示 `state: ONLINE`。

### 3.2 存量搬迁任务配置（全量阶段）
在 `flysync.ini` 中配置源端与目标端连接信息。对于全量搬迁，需指定KDTS或Loader任务参数。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 3.3 增量同步链路配置（增量阶段）
增量同步依赖源库的物理日志。确保源库开启归档模式，并配置KFS的KUFL端口以接收日志流。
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
<strong>验证方法</strong>：启动后，观察 `fsrepsvc.log` 日志，确认KUFL连接建立成功，且无报错信息。

## 4. 验证测试与一致性比对

### 4.1 全量数据加载验证
全量搬迁启动后，KFS支持统计搬迁模式、条目数及结果状态。
-   <strong>监控</strong>：通过管控平台或命令行工具查看任务进度。
-   <strong>容错</strong>：若遇到错误数据，KFS支持忽略错误继续搬迁，并将出错数据单独保存至 `failure_record_file.log`，确保整体任务不中断。

### 4.2 增量同步延迟与一致性监控
增量同步过程中，需重点关注同步延迟与数据一致性。
-   <strong>状态检查</strong>：执行 `fsrepctl services`，确认 `state` 为 `ONLINE`。
-   <strong>延迟监控</strong>：观察 `appliedLastSeqno` 的增长情况与 `appliedLatency`。
-   <strong>日志验证</strong>：查看 `replicator-user.log`，确认解析与加载过程正常。

<strong>关键指标</strong>：在1C2G环境下，增量同步能力约为文档给出的吞吐口径/天；全量搬迁对外口径为文档给出的全量搬迁口径。具体性能受现场硬件与网络影响。

### 4.3 业务切换与断点续传测试
在业务切换前，建议进行断点续传测试。
1.  模拟KFS服务中断。
2.  重启服务，KFS应能从断点处继续同步，无需重新全量搬迁。
3.  <strong>一致性比对</strong>：使用KFS内置的比对服务（默认端口8091）进行数据一致性校验。若发现差异，可使用比对修复功能自动修复数据。

⚠️ <strong>警告</strong>：最终切换业务前，务必确认增量同步已完全追平，且比对服务显示数据一致。

## 5. 常见问题排查

### 5.1 存量搬迁工具选择困惑
<strong>Q:</strong> KFS不停机迁移中，存量数据搬迁是必须使用KDTS还是可以使用Flysync Loader？
<strong>A:</strong> 并非必须二选一。KDTS适用于复杂对象转换的大规模搬迁；Flysync Loader是KFS集成的ETL工具，适用于轻量级加载。具体选择需根据版本兼容性及业务对象复杂度确认，两者均支持断点续传。

### 5.2 增量同步延迟过高
<strong>Q:</strong> 增量同步延迟过高如何处理？
<strong>A:</strong> 检查源库日志生成速率是否超过KFS解析能力；检查网络带宽是否瓶颈；确认目标端KingbaseES的写入性能。若日志积压严重，可临时增加KFS解析线程数（若版本支持）或优化源库日志归档策略。

### 5.3 数据一致性校验失败处理
<strong>Q:</strong> 如何验证全量搬迁数据与目标库数据完全一致？
<strong>A:</strong> 使用KFS比对服务（端口8091）进行全量或增量数据比对。若发现不一致，KFS支持基于比对结果的自动修复功能，确保目标端数据与源端最终一致。

### 5.4 源库日志归档配置问题
<strong>Q:</strong> 增量同步基于什么日志解析？如何配置以确保捕获所有变更？
<strong>A:</strong> KFS基于数据库物理日志解析。需确保源库开启归档模式，且归档路径可访问。对于Oracle，需配置 `archive_log_dest`；对于MySQL，需确保 `binlog` 格式为 `ROW` 且开启 `binlog_row_image=FULL`。

### 5.5 异构源类型兼容性报错
<strong>Q:</strong> 如果源库是Oracle或MySQL，KFS的异构同步有哪些特殊注意事项？
<strong>A:</strong> Oracle需注意日志归档策略及字符集转换；MySQL需注意时区设置及 `binlog` 配置。具体兼容性建议联系厂商确认，KFS支持多种主流关系型数据库的异构同步，但特定版本特性需验证。

## 6. 最佳实践建议

### 6.1 迁移窗口与性能优化
-   <strong>错峰执行</strong>：全量搬迁建议在业务低峰期启动，减少对源库性能影响。
-   <strong>资源隔离</strong>：KFS服务应部署在独立服务器，避免与业务数据库争抢CPU/IO资源。
-   <strong>批量提交</strong>：优化KFS的批量加载参数，平衡内存使用与写入性能。

### 6.2 监控告警与容错机制
-   <strong>全面监控</strong>：启用KFS管控平台（默认端口8089）监控同步状态、延迟及错误率。
-   <strong>告警配置</strong>：配置 `state: ERROR` 或延迟超过阈值时的告警通知，确保运维人员及时介入。
-   <strong>定期比对</strong>：在迁移过程中，定期执行数据一致性比对，尽早发现并修复数据差异，避免累积错误。

💡 <strong>建议</strong>：在最终切换业务前，务必进行<strong>全链路压测</strong>与<strong>一致性比对</strong>，确保KFS在目标负载下稳定运行，且数据零丢失。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
