# 金仓数据库生态｜Kingbase FlySync异构数据同步性能调优实操指南

![文章示意图](https://ewidget.top/media/f341f2bc2b636b115495bf05.png)

本文档面向已采购电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一套“跟着做就能跑通”的性能调优指南。KFS 是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，与 KingbaseES（KES）互补。本指南将详细阐述如何通过配置调整、环境准备和监控验证，确保 KFS 在高并发、大流量场景下达到官方宣称的高吞吐、低延迟（如亚秒级）和高处理能力。

## 1. 操作目标

### 1.1 指南适用范围
本指南适用于使用 KFS 进行异构数据实时同步、增量同步及数据一致性校验的场景。KFS 支持一对一、一对多、多对一、级联及双向同步拓扑，并支持按需定制同步（模式、表、字段级过滤）及 DDL 同步。

### 1.2 预期达到的性能指标
基于企业版规格，调优后的 KFS 应达到以下核心性能基准：
- <strong>最小数据同步延迟</strong>：50ms（亚秒级）。
- <strong>极限同步性能</strong>：单个数据源日增归档量处理能力可达 5TB。
- <strong>资源占用</strong>：同步进程对源系统 CPU 占用率控制在 5% 以内。
- <strong>并发处理</strong>：支持多处理器、多线程并行解析、多线程并行入库及小事务合并入库。

## 2. 环境准备与前置检查

### 2.1 系统资源要求
确保 KFS 部署节点具备足够的 CPU 和内存资源以支撑多线程并行解析。网络带宽需满足源端日志传输至目标端的峰值需求。

### 2.2 源端与目标端兼容性检查
KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。在配置前，需确认源端数据库已开启必要的日志记录功能（如物理日志解析所需的归档日志），并确保源端与目标端的网络连通性及防火墙策略允许 KFS 访问相关端口。

### 2.3 前置依赖项与权限配置
确保安装用户拥有足够的权限执行安装及配置文件修改操作。源端数据库需创建专用的同步用户（如 `sync_user`），并赋予其读取日志及同步相关对象的权限。

## 3. 安装部署与基础配置

### 3.1 KFS 服务组件安装
1. <strong>解压安装包</strong>：将 KFS 安装包解压至指定目录。
2. <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3. <strong>校验配置</strong>：执行 `fspm validate`（整行不带参数）校验 `flysync.ini` 语法及逻辑正确性。
4. <strong>执行安装</strong>：执行 `fspm install` 完成服务组件安装。
5. <strong>部署 License</strong>：复制 `license.dat` 到 `install-directory`。
6. <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。

### 3.2 关键性能参数初始化配置
在 `flysync.ini` 中，需根据实际硬件资源调整并行处理参数。虽然 KFS 默认配置已优化，但在高负载场景下，建议显式配置并行线程数以匹配 CPU 核心数。

### 3.3 同步拓扑与过滤规则配置
利用 `property=replicator.filter.replicate.do` 参数指定同步范围（如 `flysync.*`），通过模式、表或字段级过滤减少无效数据传输，从而降低网络 IO 和解析压力。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 集群配置示例
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 关键过滤参数
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例（需根据实际调整）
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

## 4. 性能调优实操步骤

### 4.1 并行处理策略配置
KFS 的核心性能优势在于<strong>多线程并行解析</strong>与<strong>多线程并行入库</strong>。在 `flysync.ini` 中，确保解析器（Extractor）和复制器（Replicator）的线程数配置与服务器 CPU 核心数相匹配。对于高并发场景，增加并行线程数可显著提升吞吐量。同时，启用<strong>小事务合并入库</strong>机制，将多个小事务合并为一个大事务提交，减少源端锁竞争和提交开销。

### 4.2 网络传输优化
通过字段级过滤（`property=replicator.filter.replicate.do`）仅同步必要字段，避免传输大文本或二进制大对象（BLOB）等非必要数据，从而降低网络带宽占用。对于大表同步，建议启用分片校验和同步机制，避免单条大事务导致的锁等待和日志积压。

### 4.3 数据校验与修复机制的性能平衡
KFS 支持同构/异构数据一致性校验及自动修复。为避免校验过程对生产性能造成过大影响，建议：
1. <strong>错峰执行</strong>：在业务低峰期执行全量或增量校验。
2. <strong>分片校验</strong>：对大表启用分片校验，避免全表锁。
3. <strong>出错跳过</strong>：配置出错跳过策略，确保同步链路不因个别数据错误而中断。

## 5. 验证测试与监控

### 5.1 安装成功与链路连通性验证
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 检查服务状态。预期结果应显示 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，需检查日志文件 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log` 排查原因。

### 5.2 性能指标验证
1. <strong>延迟验证</strong>：监控端到端事务级一致性延迟。企业版应达到最小 50ms 延迟。可通过监控面板查看实时延迟曲线，或使用压测工具验证端到端事务提交到目标端可见的时间差。
2. <strong>吞吐量验证</strong>：模拟高并发写入场景，观察单源日增归档量处理能力。在理想环境下，应接近 5TB/天的极限性能指标。
3. <strong>资源占用验证</strong>：监控源端数据库 CPU 占用率，确保 KFS 同步进程对源系统 CPU 占用率控制在 5% 以内。

### 5.3 实时监控看板与日志分析
利用 KFS 管控平台（默认 HTTP 端口 8089）查看同步状态、延迟、吞吐量等关键指标。重点关注 `appliedLastSeqno` 的增长情况与 `appliedLatency`。若延迟持续升高，需检查网络带宽、源端日志生成速率及目标端[入库性能](https://www.kingbase.com.cn/news/details_584_21972.html)。

## 6. 常见问题与故障排查

### 6.1 同步延迟高于预期（>50ms）
<strong>Q: 同步延迟高于预期，如何排查？</strong>
<strong>A:</strong> 首先检查网络带宽是否瓶颈；其次确认源端日志生成速率是否超过 KFS 消费速率；最后检查目标端入库线程是否满载。若为高并发小事务场景，确认是否已启用小事务合并入库。

### 6.2 源端 CPU 占用率过高
<strong>Q: 如何保证对源端数据库的 CPU 占用率控制在 5% 以内？</strong>
<strong>A:</strong> KFS 通过多线程并行解析和独立进程运行实现资源隔离。建议配置合理的解析线程数，避免单线程过载。同时，利用字段级过滤减少解析数据量，从而降低 CPU 消耗。

### 6.3 大表同步性能瓶颈与分片校验
<strong>Q: 如何配置 KFS 以优化大表同步性能？</strong>
<strong>A:</strong> 开启多线程并行入库，并在配置中启用字段级过滤。对于超大表，建议启用分片校验和同步，避免单条大事务导致的性能抖动。

### 6.4 断点续传失效处理
<strong>Q: 如果同步链路出现中断，KFS 是否支持断点续传？</strong>
<strong>A:</strong> 支持。KFS 基于物理日志解析，记录同步位点。断点续传无需全量重传，仅传输中断期间的增量日志。若失效，请检查 `failure_record_file.log` 中的错误码，确认源端日志是否已被清理或损坏。

### 6.5 异构数据一致性校验失败
<strong>Q: 校验失败如何处理？</strong>
<strong>A:</strong> KFS 支持自动修复校验失败任务及出错跳过。若自动修复失败，需人工介入检查数据差异，确认是数据不一致还是同步配置错误，并调整过滤规则或重新执行校验。

## 7. 最佳实践建议

### 7.1 高并发场景下的资源隔离策略
KFS 作为独立进程运行，建议将其部署在专用服务器上，避免与业务数据库争抢 CPU 和内存资源。在高并发场景下，通过调整并行线程数和启用小事务合并，确保同步任务高效且不干扰源端业务。

### 7.2 定期健康检查与日志归档建议
定期执行数据一致性校验，确保数据完整性。建议配置日志自动归档策略，避免日志文件占用过多磁盘空间。对于 HA 集群，定期检查节点在线状态，确保未达到半数节点在线时不触发不必要的切换。

### 7.3 版本升级与兼容性注意事项
KFS 版本序列与数据库产品相互独立。升级 KFS 前，需确认新版本对源端和目标端数据库版本的兼容性。建议在生产环境升级前，先在测试环境中验证同步链路及性能指标。具体版本兼容性建议向厂商确认。

💡 <strong>建议</strong>：在配置 `flysync.ini` 时，务必使用 `fspm validate` 进行预校验，避免因配置错误导致服务启动失败或同步异常。对于 HA 集群，确保 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 中的节点列表与实际部署一致，且虚拟节点配置正确（端口写 -1，形如 `DB_HOST:-1::0`），仅参与仲裁。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
