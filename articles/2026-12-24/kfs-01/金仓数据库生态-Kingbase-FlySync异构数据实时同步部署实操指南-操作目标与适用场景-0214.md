# 金仓数据库生态｜Kingbase FlySync异构数据实时同步部署实操指南：操作目标与适用场景

本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份标准化的部署与验证指南。KFS是一款面向异构数据源实时同步、容灾及迁移的数据同步产品，基于增量日志解析技术，具备低延迟、高可用及可视化管控能力。本指南将详细阐述从环境准备、安装部署、参数配置到链路验证的全流程操作，帮助用户快速构建多种主流数据库及数据源之间的实时同步链路，满足同城/异地灾备、数据库平滑迁移/升级及数据集中共享等场景需求。

## 1. 操作目标与适用场景

### 1.1 本文目标
本指南提供KFS从环境检查到链路验证的标准操作流程。重点解决异构数据源（如Oracle/MySQL到KingbaseES或其他库）的实时同步部署问题，确保业务平滑迁移或容灾可用。

### 1.2 适用场景
KFS主要适用于以下场景：
- <strong>同城/异地灾备</strong>：实现数据库级别的实时容灾，保障业务连续性。
- <strong>数据库平滑迁移/升级</strong>：在不停服或低停服的情况下，将数据从旧版本或异构数据库迁移至金仓数据库。
- <strong>数据集中共享与分发</strong>：将分散在各业务库的数据实时同步至数据仓库或分析平台。
- <strong>应用上云迁移</strong>：支持从本地数据中心向云数据库环境的实时同步。

### 1.3 适用版本与环境
本文基于KFS企业版编写。操作系统环境通常为Linux，具体兼容性列表建议查阅官方技术资料。

## 2. 环境准备与前置检查

在开始安装前，必须完成环境检查，这是确保同步链路稳定的基础。

### 2.1 系统资源与依赖检查
由于官方文档未提供具体的CPU/内存硬性数值，请根据实际业务吞吐量规划资源。
- <strong>JDK版本</strong>：KFS服务端依赖Java运行环境，请确保已安装兼容版本的JDK。
- <strong>磁盘IO</strong>：同步过程涉及大量日志读取与写入，建议使用SSD或高性能磁盘阵列。
- <strong>网络连通性</strong>：确保源端、目标端与KFS服务端之间的网络延迟低且稳定。

### 2.2 端口预留检查
KFS运行依赖多个关键端口，部署前必须确认这些端口未被其他进程占用。
- <strong>KFS实例RMI端口</strong>：默认 <strong>11000</strong>
- <strong>KFS服务KUFL端口</strong>：默认 <strong>3112</strong>
- <strong>KFS-HA集群节点配置端口</strong>：默认 <strong>8081</strong>
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>

<strong>验证方法</strong>：在Linux环境中执行 `netstat -anp | grep <端口>` 检查端口占用情况。若端口被占用，需在 `flysync.ini` 中修改为其他可用端口。

### 2.3 数据库源端/目标端配置检查
不同源数据库的配置要求不同，需提前准备：
- <strong>Oracle</strong>：需开启归档日志（Archive Log），并配置附加日志（Supplemental Logging）以支持增量捕获。
- <strong>MySQL</strong>：需开启Binlog，设置 `binlog_format=ROW`，并创建具有读取权限的同步账号。
- <strong>KingbaseES/PostgreSQL</strong>：需配置WAL日志及 `wal_level=logical`（若支持逻辑解码），并创建同步账号。

### 2.4 数据源兼容性确认清单
KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列。
- <strong>正式支持列表</strong>：Oracle (10g-19c), MySQL (5.5.48-8.0), MariaDB (5.x-10), SQL Server (2008-2022), KingbaseES (V7-V9R1), 国产数据库, DB2, Kafka, PostgreSQL等。
- <strong>POC/测试状态</strong>：国产数据库DB , GreatSQL (万里)目前处于POC状态。这些数据库可能不具备生产级稳定性保证，建议生产环境仅使用正式支持列表中的数据库。

## 3. 安装部署实操

### 3.1 安装前准备
1. 解压KFS安装包至指定目录。
2. 规划安装目录（建议与数据目录分离，如 `/opt/kfs/install`）。
3. 配置环境变量（如 `JAVA_HOME`），确保安装用户具有读写权限。

### 3.2 服务端安装步骤
KFS采用命令行方式进行安装，遵循标准链路：解压安装包 → 在安装用户 `$HOME` 写 `flysync.ini` → `fspm validate`（整行不带参数）→ `fspm install`。

<strong>验证方法</strong>：安装完成后，检查日志显示“Installation successful”，并确认服务进程已启动。

### 3.3 管控平台部署
1. 启动可视化管控平台服务。
2. 访问Web界面，默认端口通常为 <strong>8089</strong>。
3. 使用管理员账号登录，完成初始化管理。

<strong>验证方法</strong>：浏览器访问 `http://<IP>:8089`，若能正常显示登录界面，则管控平台部署成功。

## 4. 配置步骤与参数调优

### 4.1 创建同步实例
在管控平台或通过命令行创建Extract（抽取）和Replicat（加载）实例。
- <strong>指定同步范围</strong>：使用 `property=replicator.filter.replicate.do=flysync.*` 指定同步的库表范围。
svc-extractor-filters=replicate
- <strong>指定源端日志位置</strong>：配置源端数据库的日志起始点（如SCN或时间戳）。

### 4.2 HA集群配置（可选）
若部署高可用集群，需配置节点间通信参数。
- <strong>关键端口</strong>：确认HA节点间使用 <strong>8081</strong> 端口进行配置同步。
- <strong>断点续传机制</strong>：确保配置中启用了断点续传功能，以应对网络抖动或重启。
- <strong>HA拓扑约束</strong>：HA至少需要2台机器加1个可ping通的虚拟节点。虚拟节点的端口应写为 `-1`（形如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，查看输出中 `state: ONLINE`。

### 4.3 性能与安全配置
具体安全特性（如加密传输、审计日志）的详细配置需查阅官方文档。
- 建议配置传输加密（SSL/TLS）以保障数据在传输过程中的安全。
- 建议配置审计日志，以便追踪同步操作和排查问题。

## 5. 验证测试与链路监控

### 5.1 基础连通性验证
1. 启动Extract和Replicat进程。
2. 查看日志文件（如 `fsrepsvc.log`、`replicator-user.log`），确认无“Connect failed”或“Log file not found”错误。
3. <strong>预期结果</strong>：进程状态显示 `state: ONLINE`，且 `appliedLastSeqno` 持续增长。

### 5.2 数据一致性验证
- <strong>初始加载阶段</strong>：对比源端和目标端初始数据总量（Count），确保一致。
- <strong>增量同步阶段</strong>：
    1. 在源端执行DML操作（Insert/Update/Delete）。
    2. 在目标端查询对应数据，确认延迟时间（Latency）在可接受范围内（通常为秒级）。
    3. 使用KFS内置的一致性比对工具进行校验，确保无数据差异。

### 5.3 故障切换演练（HA场景）
模拟主节点宕机，观察从节点是否自动接管。<strong>注意</strong>：未达到半数节点在线时HA不会选主，演练前需确认节点数量与在线状态。

## 6. 常见问题 (FAQ)

### Q：启动Extract进程时报错“Log file not found”或“SCN gap”？
A：检查源端归档日志是否完整，是否已清理旧日志。确认起始SCN或时间戳是否正确，并确保源端数据库开启了必要的日志模式。

### Q：目标端数据延迟较高？
A：检查网络带宽，确认目标端数据库写入性能，检查Replicat进程是否因主键冲突或约束报错而暂停。可查看 `appliedLatency` 指标定位瓶颈。

### Q：如何同步特定表或排除某些表？
A：使用过滤参数 `replicator.filter.replicate.do` 指定需要同步的表，使用 `replicator.filter.replicate.exclude` 指定排除的表。

### Q：HA集群中节点无法通信？
A：检查防火墙是否放行 <strong>8081</strong> 端口，确认各节点配置文件中的IP和端口一致，且 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 成员集合完全一致。

### Q：是否支持国产数据库DB或GreatSQL的生产环境同步？
A：目前这两个数据库处于POC状态，不建议用于关键生产环境，除非经过充分测试并确认官方支持等级。生产环境建议使用正式支持列表中的数据库。

## 7. 最佳实践

### 7.1 监控告警配置
建议对进程状态、延迟时间、队列长度配置监控告警，实现主动运维。重点关注 `state: ONLINE` 和 `appliedLatency`。

### 7.2 定期清理归档日志
避免源端磁盘写满导致同步中断，需配置合理的日志保留策略，并定期清理已同步的归档日志。

### 7.3 变更数据测试
在业务低峰期进行小批量数据变更测试，验证同步链路稳定性后再全量切换。

### 7.4 备份策略
KFS同步不替代备份。仍需定期对源端和目标端数据库进行独立备份，以应对误删除或逻辑错误。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
