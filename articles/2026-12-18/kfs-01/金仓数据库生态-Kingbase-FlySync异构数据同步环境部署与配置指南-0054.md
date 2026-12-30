# 金仓数据库生态｜Kingbase FlySync异构数据同步环境部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1dfef39e-4dd0-4a85-96d0-06eaaf709a9b.webp)

本文档旨在为DBA和运维工程师提供<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的端到端部署与配置指南。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专为同城/异地灾备、平滑迁移及数据共享分发场景设计。通过本指南，读者将掌握从环境准备、服务安装、参数配置到链路验证的标准操作流程，确保实现亚秒级延迟的实时/增量同步，并具备断点续传、数据校验及事务一致性保障能力。

## 1. 操作目标

### 1.1 本文档适用范围
本指南适用于已采购KFS的DBA和运维工程师。内容涵盖KFS在异构数据源（如多种主流关系型数据库、开源数据库、云数据库等）之间的实时同步链路搭建。文档严格遵循标准命令行形态，确保操作可复现。

### 1.2 适用场景与核心能力简述
KFS的核心能力在于处理<strong>异构数据源间的实时/增量同步</strong>。其关键特性包括：
- <strong>低延迟与高吞吐</strong>：最小同步延迟可达50ms，极限同步性能支持单个数据源日增归档量≤5TB。
- <strong>事务一致性</strong>：保证事务级数据完整性和一致性，支持大事务分片同步、长事务同步及无主键表虚拟主键同步。
- <strong>断点续传与校验</strong>：网络中断后自动断点续传，支持单次/定时/周期执行数据校验，并具备大表分片校验及自动修复能力。

## 2. 环境准备

### 2.1 系统与环境要求
KFS运行依赖于稳定的操作系统环境及Java运行环境。
- <strong>操作系统</strong>：支持主流Linux发行版（如CentOS、RedHat、Ubuntu等）。
- <strong>Java环境</strong>：需安装兼容的JDK版本（具体版本建议参照安装包内的README文档，通常需JDK 8或更高版本）。
- <strong>网络要求</strong>：源端数据库、目标端数据库及KFS服务器之间需保持低延迟网络连通，确保KUFL端口（默认3112）及RMI端口（默认11000）可互通。

### 2.2 前置依赖检查清单
在部署前，请确认以下依赖项已就绪：
1. <strong>JDK安装</strong>：执行 `java -version` 确认版本符合要求。
2. <strong>端口占用检查</strong>：确认目标服务器未占用 `rmi-port` (11000) 和 `kufl-port` (3112)，以及管控平台默认端口8089、服务中心8090等。
3. <strong>磁盘空间</strong>：确保安装目录及数据路径有足够空间，特别是同步日志和数据缓冲区。

### 2.3 数据库源端/目标端前置准备
- <strong>源端数据库</strong>：需开启归档模式（针对Oracle/PostgreSQL等），并创建具有只读权限的同步用户（如 `sync_user`），授予相关表的SELECT权限及必要的日志解析权限。
- <strong>目标端数据库</strong>：需创建对应的目标库及表结构（若为DDL同步则无需手动建表），并创建具有写入权限的同步用户。
- <strong>兼容性确认</strong>：KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源/目标端。具体兼容性建议联系厂商确认。

## 3. 安装部署

### 3.1 安装包获取与解压
1. 从官方渠道获取KFS安装包（通常为 `.tar.gz` 格式）。
2. 将安装包上传至目标服务器指定目录。
3. 执行解压命令，将文件解压至安装用户 `$HOME` 下的指定目录。

```bash
# 示例：解压安装包
tar -zxvf kfs-install-package.tar.gz -C /opt/kfs/
```

### 3.2 服务启动与端口验证
KFS的安装与启动遵循标准链路：解压安装包 → 配置 `flysync.ini` → `fspm validate` → `fspm install` → 复制 `license.dat` → `replicator start`。

<strong>⚠️ 警告</strong>：在安装前，务必确保 `license.dat` 文件已正确放置于安装目录，否则服务将无法启动。

1. <strong>编写配置文件</strong>：在安装用户 `$HOME` 下创建 `flysync.ini`，配置RMI端口、KUFL端口及源/目标连接信息。
2. <strong>校验配置</strong>：执行 `fspm validate`（整行不带参数）校验 `flysync.ini` 语法。
3. <strong>安装服务</strong>：执行 `fspm install` 安装服务。
4. <strong>启动服务</strong>：执行 `replicator start` 启动同步进程。

### 3.3 预期结果与验证方法
- <strong>预期结果</strong>：服务启动后，RMI端口（11000）和KUFL端口（3112）应处于监听状态。
- <strong>验证方法</strong>：
  1. 执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
  2. 检查输出中是否包含 `state: ONLINE`。
  3. 若状态为 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log`。

## 4. 配置步骤

### 4.1 核心配置文件详解
KFS的核心配置位于 `flysync.ini` 文件中。每个服务段（如 `[mysql_master]` 或 `[kes_slave]`）必须包含以下关键键值，缺失将导致服务启动失败。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 其他HA配置...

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
# 同步范围过滤
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 恢复参数示例
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

### 4.2 源端/目标端连接参数配置
- <strong>replication-host/port</strong>：指定源端或目标端数据库的实际IP和端口。
- <strong>replication-user/password</strong>：同步账号及密码。
- <strong>datasource-type</strong>：指定数据源类型（如 `mysql`, `kingbase`, `oracle` 等）。
- <strong>datasource-mysql-conf</strong>：指定源端数据库配置文件路径（用于解析连接信息）。

### 4.3 同步规则与过滤策略配置
- <strong>同步范围控制</strong>：使用 `property=replicator.filter.replicate.do` 控制同步对象。例如 `flysync.*` 表示同步该库下所有表的DML。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- <strong>数据转换</strong>：支持模式/表/列名映射、大小写转换及DDL过滤。
- <strong>性能调优参数</strong>：
  - `property=replicator.applier.dbms.maxRowBatchSize`：行批处理大小，示例为5000，可根据源系统CPU占用率（建议保持在5%以内）调整。
  - `property=replicator.global.buffer.size`：全局缓冲区大小，示例为1。

### 4.4 版本适配性说明
KFS版本序列与数据库产品相互独立。不同源数据库版本（如Oracle 10g/11g/12c/19c, MySQL 5.7/8.0, KingbaseES V7/V8/V9）的兼容性需参照官方最新兼容性列表。若涉及特定旧版本，需结合版本组件确认。

## 5. 验证测试

### 5.1 服务状态检查
安装配置完成后，首先验证服务状态。
- <strong>命令</strong>：`fsrepctl services`
- <strong>预期输出</strong>：关键服务状态显示为 `state: ONLINE`。避免使用 `running` 或 `active` 等非标准状态词。

### 5.2 同步链路连通性测试
1. <strong>KUFL连通性</strong>：确保KFS服务器能访问源端KUFL端口（默认3112）。
2. <strong>数据库连通性</strong>：使用配置的 `replication-user` 测试源端和目标端数据库连接。
3. <strong>等待同步启动</strong>：执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全就绪。

### 5.3 数据同步一致性验证
1. <strong>源端插入测试数据</strong>：在源库执行少量INSERT/UPDATE操作。
2. <strong>检查目标端</strong>：查询目标库对应表，确认数据已同步。
3. <strong>监控延迟</strong>：通过监控工具查看 `appliedLastSeqno` 增长情况与 `appliedLatency`，确保延迟在预期范围内（如亚秒级）。

## 6. 常见问题 (FAQ)

### Q：KFS默认端口是多少？如果端口被占用如何修改？
A：默认 `rmi-port` 为11000，`kufl-port` 为3112。管控平台默认端口8089，服务中心8090，比对服务8091。若端口冲突，需在 `flysync.ini` 的 `[defaults]` 段修改对应端口号，并重启服务。

### Q：如何配置只同步特定表或特定库的数据？
A：使用 `property=replicator.filter.replicate.do` 参数。例如设置为 `flysync.*` 同步该库下所有表，或指定具体表名如 `flysync.table1, flysync.table2`。

### Q：同步性能瓶颈在哪里？如何优化？
A：主要瓶颈在于源端CPU占用和目标端写入性能。可通过调整 `maxRowBatchSize`（示例5000）和 `global.buffer.size` 优化批量插入。确保源端CPU占用率保持在5%以内，利用多线程并行解析和小事务合并入库。

### Q：KFS支持哪些数据库作为源端？
A：支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体包括Oracle (10g-19c)、MySQL (5.7/8.0)、KingbaseES (V7-V9)、国产数据库、DB2、PostgreSQL、SQL Server等。

### Q：如果同步中断，KFS如何保证数据一致性？
A：KFS具备断点续传机制，中断后自动从断点继续。同时支持数据校验，包括单次/定时/周期执行、大表分片校验及自动修复，确保事务级数据一致性。

## 7. 最佳实践

### 7.1 性能调优建议
- <strong>批量插入优化</strong>：根据目标库性能调整 `maxRowBatchSize`，避免过小导致I/O频繁，或过大导致内存溢出。
- <strong>并行解析</strong>：启用多线程并行解析源端日志，提升CDC捕获效率。
- <strong>资源监控</strong>：持续监控源端CPU占用率，确保KFS同步进程不超过5%，避免影响业务数据库性能。

### 7.2 高可用与监控建议
- <strong>HA部署</strong>：建议采用至少2台机器加1个虚拟节点的HA拓扑。虚拟节点仅参与仲裁，不承载同步。
- <strong>监控集成</strong>：利用KFS提供的可视化监控能力，关注 `appliedLatency` 和 `state` 状态。
- <strong>定期校验</strong>：配置定时数据校验任务，定期执行大表分片校验，及时发现并修复数据不一致问题。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
