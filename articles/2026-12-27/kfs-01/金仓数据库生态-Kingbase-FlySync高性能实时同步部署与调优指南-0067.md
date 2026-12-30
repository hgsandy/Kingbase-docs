# 金仓数据库生态｜Kingbase FlySync高性能实时同步部署与调优指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/804c728d-7a4a-4675-95d8-a497883e4d52.webp)

本文档旨在指导运维工程师完成电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）的部署与性能调优。KFS 是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专为异构数据源的实时同步、断点续传及校验修复设计。通过合理的并行处理、资源配额控制及传输压缩配置，可实现最小 50ms 的同步延迟，并有效控制源端资源占用。

## 1. 操作目标

### 1.1 适用场景与目标
本指南适用于需要构建<strong>高可用异构数据同步链路</strong>的场景，包括同城/异地灾备、数据库平滑迁移与升级、数据集中共享与分发、应用上云迁移及数据库负载均衡。核心目标是建立一条低延迟、高吞吐且具备自动故障恢复能力的同步链路，确保在源端数据库重启、主备切换或软件故障时，数据同步不中断或能快速恢复。

### 1.2 目标读者与环境要求
目标读者为已采购 KFS 的 DBA 和运维工程师。环境要求包括：
- <strong>源端</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- <strong>目标端</strong>：支持 KingbaseES 及其他主流数据库。
- <strong>网络</strong>：源端、目标端与 KFS 服务器之间需保持低延迟网络连通，确保日志传输与数据同步的实时性。

## 2. 环境准备

### 2.1 系统与网络前置检查清单
在部署前，需确认 KFS 服务器与源/目标数据库之间的网络连通性。检查防火墙策略，确保以下端口开放：
- <strong>管控平台</strong>：默认 8089
- <strong>服务中心</strong>：默认 8090
- <strong>比对服务</strong>：默认 8091
- <strong>RMI/JMX</strong>：默认 11000/11001
- <strong>KUFL</strong>：默认 3112/3113
- <strong>HA 示例端口</strong>：8081（示例值，实际配置需一致）

⚠️ <strong>警告</strong>：官方依据中未将其列为默认值。

### 2.2 异构数据源兼容性确认
KFS 支持广泛的异构数据源。具体兼容性建议联系厂商确认，通常涵盖 Oracle、MySQL、SQL Server 等主流关系型数据库及开源数据库。在配置前，请确保源端数据库已开启必要的日志模式（如 Oracle 的 Archive Log 或 MySQL 的 Binlog），并创建专用的同步用户。

## 3. 安装部署

### 3.1 KFS 服务端安装步骤
1.  <strong>解压安装包</strong>：将 KFS 安装包解压至指定目录。
2.  <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini`，配置各服务段的参数（参考附录 B）。
3.  <strong>校验配置</strong>：执行 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。
4.  <strong>安装服务</strong>：执行 `fspm install` 安装 KFS 服务。
5.  <strong>部署 License</strong>：将 `license.dat` 复制到安装目录 `install-directory`。
6.  <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。

### 3.2 源端与目标端连接器配置
在 `flysync.ini` 中，需分别定义源端（Master）和目标端（Slave）的连接信息。
- <strong>源端配置</strong>：指定 `datasource-type`、`replication-host`、`replication-port` 及认证信息。
- <strong>目标端配置</strong>：指定目标数据库类型及连接参数。
- <strong>HA 配置</strong>：若启用高可用，需在 `[defaults]` 段配置 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*` 参数，确保源端和目的端集群节点列表正确分离。

### 3.3 验证安装完整性
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认服务状态显示为 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，需检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log` 排查原因。

## 4. 配置步骤（性能调优核心）

### 4.1 并行处理与资源配额配置
为实现高性能，需启用 KFS 的并行处理能力。在 `flysync.ini` 中，确保启用多线程并行解析与并行入库。
- <strong>并行解析</strong>：利用多处理器优势，并行读取源端日志。
- <strong>并行入库</strong>：多线程并行写入目标端，提升吞吐量。
- <strong>小事务合并</strong>：启用小事务合并入库，减少目标端 I/O 压力。
- <strong>资源配额</strong>：KFS 具备资源配额控制能力，可将同步进程对源系统的 CPU 占用率控制在 <strong>5% 以内</strong>，避免影响源端业务性能。

### 4.2 传输压缩与存储优化
为降低网络带宽占用并提升传输效率，建议启用传输压缩。
- <strong>数据传输压缩</strong>：在同步过程中对传输数据进行压缩。
- <strong>KUFL 中间文件压缩</strong>：启用 KUFL（Kingbase Unified File Log）中间文件的存储与传输压缩，减少磁盘 I/O 和网络传输量。

### 4.3 高可用与容错机制配置（断点续传）
KFS 内置强大的容错机制，支持多种故障场景下的<strong>断点续传</strong>：
- <strong>数据库重启</strong>：支持源端或目标端数据库重启后的断点续传。
- <strong>主备切换</strong>：支持主备集群切换后的断点续传，确保切换期间数据不丢失。
- <strong>软件故障恢复</strong>：支持同步软件故障自动恢复及恢复后的断点续传。
- <strong>恢复参数</strong>：默认恢复尝试次数 `repl_auto_recovery_max_attempts=30`，首次恢复延迟 `repl_auto_recovery_delay_interval=60s`，重置间隔 `repl_auto_recovery_reset_interval=300s`（注：手册中示例值可能不同，请以实际配置为准，建议根据业务容忍度调整）。

## 5. 验证测试

### 5.1 同步链路连通性验证
配置完成后，使用 `fsrepctl wait -state ONLINE -limit <秒>` 命令等待服务上线，确认状态稳定为 `ONLINE`。检查 `appliedLastSeqno` 是否持续增长，以验证数据同步是否正常推进。

### 5.2 性能指标验证（延迟与吞吐量）
- <strong>延迟验证</strong>：在正常负载下，KFS 的最小数据同步延迟可低至 <strong>50ms</strong>。可通过监控 `appliedLatency` 指标进行验证。
- <strong>吞吐量验证</strong>：KFS 的极限同步性能指标为单个数据源日增归档量 <strong>≤5TB</strong>。在实际测试中，可根据硬件配置评估具体吞吐量，但需避免线性外推性能承诺。

### 5.3 故障恢复与断点续传测试
模拟源端数据库重启或主备切换场景，观察 KFS 是否能自动检测故障并恢复同步。验证恢复后，数据是否从断点处继续同步，确保<strong>数据一致性</strong>无丢失。

## 6. 常见问题

### Q: KFS 在异构数据同步中，如何确保源端数据库的性能影响最小？
A: KFS 支持无侵入式远程日志解析（如针对 Oracle），将日志传输至第三方服务器进行增量捕获，并将同步进程对源系统的 CPU 占用率控制在 5% 以内。

### Q: 如何配置 KFS 以实现最高的实时同步性能？
A: 需启用并行处理能力（多线程并行解析、多线程并行入库、小事务合并入库）以及传输压缩功能（同步数据传输压缩、KUFL 中间文件存储/数据传输压缩）。

### Q: 在发生数据库重启或主备切换时，同步任务会丢失数据吗？
A: 不会。KFS 支持数据库重启后的断点续传、主备集群切换后的断点续传，以及同步软件故障自动恢复及恢复后的断点续传。

### Q: KFS 的极限同步性能指标是多少？
A: 单个数据源日增归档量极限支持 ≤5TB，最小数据同步延迟可低至 50ms。

### Q: 全量搬迁的性能指标是多少？
A: 全量搬迁性能受硬件配置影响较大，具体速率需参考实际环境下的基准测试数据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
