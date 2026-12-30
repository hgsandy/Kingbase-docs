# 金仓数据库生态｜从零搭建Kingbase FlySync异构数据同步

本文档旨在为数据库管理员（DBA）和运维工程师提供一份<strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的实操部署指南。KFS 是一款基于物理日志解析技术的异构数据同步软件，支持 Oracle、MySQL、SQL Server 等多种主流关系型数据库、开源数据库、云数据库及消息队列向[金仓数据库/KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/) 的实时、增量数据同步。

通过本文，读者将掌握从环境准备、服务端安装、配置文件编写到链路验证的完整流程。核心目标是构建一个具备<strong>断点续传、数据一致性校验及可视化监控</strong>能力的稳定同步链路，满足[同城/异地容灾](https://www.kingbase.com.cn/news/details_584_22155.html)、平滑升级及数据共享分发场景的需求。

## 1. 操作目标

### 1.1 本文适用范围
本文适用于已采购 KFS 软件许可证，且目标是将异构数据源（如 Oracle、MySQL 等）迁移或实时同步至金仓数据库（KingbaseES）的场景。KFS 独立于数据库运行，不承载业务数据存储与查询，与 KingbaseES 互补。

### 1.2 预期成果
完成部署后，您将实现以下目标：
- <strong>实时同步能力</strong>：实现源端到目标端的实时数据流转，最小同步延迟可达 50ms。
- <strong>高可用保障</strong>：在数据库重启、主备切换或软件故障后，同步链路具备自动恢复与断点续传能力。
- <strong>可视化管控</strong>：通过管控平台直观查看同步拓扑、速率、延迟及成功率，确保状态可监控。

## 2. 环境准备

### 2.1 系统与环境要求
- <strong>操作系统</strong>：支持主流 Linux 发行版（如 CentOS 7/8, Ubuntu 18.04/20.04 等）。
- <strong>Java 环境</strong>：需安装与 KFS 安装包匹配的 JDK 版本（具体版本请以官方安装介质说明为准）。
- <strong>网络连通</strong>：确保 KFS 服务端与源/目标数据库之间网络互通，且防火墙开放必要端口。

### 2.2 前置检查清单
在开始安装前，请确认以下事项：
- <strong>源端日志开启</strong>：Oracle 需开启归档日志（Archive Log）及补充日志（Supplemental Logging）；MySQL 需开启 Binlog 且格式为 ROW。
- <strong>同步用户权限</strong>：在源端和目标端分别创建同步专用用户，赋予必要的读取权限。
- <strong>资源预留</strong>：KFS 同步进程对源系统的 CPU 占用率应控制在 5% 以内，请预留相应计算资源。

### 2.3 数据源兼容性确认
KFS 支持广泛的异构数据源，具体兼容性建议向厂商确认。一般支持列表包括：
- <strong>源端</strong>：Oracle (10g-19c, 含 RAC/DG)、MySQL (5.5.48-8.0)、MariaDB (5.x-10)、SQL Server (2008-2022)。
- <strong>目标端</strong>：金仓数据库/KingbaseES (V7-V9R1，支持读写分离集群及多种兼容模式)。

## 3. 安装部署

### 3.1 服务端安装
1. <strong>解压安装包</strong>：将 KFS 安装包上传至服务器，并在安装用户 `$HOME` 目录下解压。
2. <strong>编写配置文件</strong>：在安装目录下创建 `flysync.ini` 配置文件。

⚠️ <strong>警告</strong>：配置文件中的端口和 IP 地址需根据实际网络环境修改，严禁直接复制示例中的 IP。

3. <strong>校验配置</strong>：执行 `fspm validate`（整行不带参数）校验 `flysync.ini` 语法。
4. <strong>安装服务</strong>：执行 `fspm install` 安装 KFS 服务。
5. <strong>部署 License</strong>：将 `license.dat` 复制到安装目录。
6. <strong>启动服务</strong>：执行 `replicator start` 启动同步进程。

### 3.2 管控平台部署
管控平台通常随服务端一同安装或独立部署。启动后，通过浏览器访问管控平台地址。

### 3.3 安装验证
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
<strong>预期结果</strong>：服务状态显示为 `state: ONLINE`，表明服务已成功启动。

## 4. 配置步骤

### 4.1 源端数据库配置（以 MySQL 为例）
在 `flysync.ini` 中定义源端连接信息。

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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键参数说明</strong>：
- `kufl-port`：KUFL 通信端口，默认 3112。
- `repl_auto_recovery_*`：自动恢复参数，示例值为 30/60s/300s，实际生产环境请根据业务容忍度调整。

### 4.2 目标端数据库配置（以 KingbaseES 为例）
定义目标端连接信息。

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

### 4.3 创建同步任务与映射
1. <strong>登录管控平台</strong>：使用管理员账号登录可视化管控界面。
2. <strong>新建同步任务</strong>：选择已配置的源端和目标端。
3. <strong>配置映射规则</strong>：
   - <strong>表/列映射</strong>：指定需要同步的表和列，支持模式级映射。
   - <strong>DDL 过滤</strong>：可根据对象类型或名称过滤 DDL 语句。
   - <strong>高级特性</strong>：如需处理大事务或长事务，可在任务属性中开启相应分片或优化选项。

## 5. 验证测试

### 5.1 链路连通性验证
在管控平台中查看拓扑图，确认源端与目标端连接状态为绿色。
<strong>验证方法</strong>：执行 `fsrepctl wait -state ONLINE -limit 60`，等待服务进入 ONLINE 状态。

### 5.2 数据同步一致性校验
KFS 支持数据一致性比对和修复。
1. 在管控平台执行“数据一致性校验”任务。
2. 查看差异报告，确认是否存在数据不一致。
3. 若存在差异，使用平台提供的修复手段（如重新同步特定表）进行修复。

### 5.3 性能与延迟监控
- <strong>延迟监控</strong>：在管控平台查看 `appliedLatency`，确保延迟在预期范围内（最小理论值 50ms）。
- <strong>资源监控</strong>：监控源端 CPU 占用率，确保同步进程占用不超过 5%。
- <strong>日志检查</strong>：检查 `fsrepsvc.log`、`failure_record_file.log` 及 `replicator-user.log`，确认无报错信息。

## 6. 常见问题

### Q：KFS 安装后，管控平台和服务端默认端口是多少？如何修改？
A：服务端 RMI 端口默认为 11000，KUFL 端口默认为 3112。管控平台 HTTP 端口、服务中心端口及比对服务端口通常分别为 8089、8090、8091（具体以实际安装配置为准）。若端口冲突，需修改 `flysync.ini` 或相关配置文件中的端口设置，并重启服务。

### Q：我的源数据库是 Oracle 11g RAC，目标库是金仓数据库 V8R6，支持实时同步吗？
A：支持。KFS 明确支持 Oracle 10g-19c（包括 RAC）作为源端，以及金仓数据库/KingbaseES V7-V9R1 作为目标端。需确保源端已开启归档日志并配置好日志解析权限。

### Q：同步过程中数据不一致怎么办？如何修复？
A：KFS 支持数据一致性比对和修复。在管控平台中，可以执行数据一致性校验任务，查看差异报告，并根据提供的修复手段（如重新同步特定表或执行修复脚本）进行修复，确保最终一致性。

### Q：为什么同步延迟会超过 50ms？如何优化？
A：50ms 为最小理论延迟。实际延迟受网络、源端日志生成速度、目标端写入压力影响。建议检查源端日志是否充足，目标端写入是否有瓶颈，并监控同步进程 CPU 占用率（应保持在 5% 以内），必要时调整同步线程数或优化源端/目标端性能。

### Q：如果同步链路中断，数据会丢失吗？
A：不会。KFS 支持断点续传和自动恢复。在数据库重启、主备切换或软件故障后，KFS 会自动从上次检查点继续同步，保证事务级数据完整性，无需人工介入重传所有数据。

## 7. 最佳实践

### 7.1 资源预留与监控
- <strong>CPU 控制</strong>：监控同步进程对源库 CPU 的占用，确保不超过 5%，避免影响业务性能。
- <strong>带宽规划</strong>：根据日增归档量（极限性能单个数据源日增归档量≤5TB）规划网络带宽。

### 7.2 高可用架构建议
- <strong>拓扑选择</strong>：利用 KFS 支持的一对一、一对多、多对一及级联拓扑，设计适合业务的高可用架构。
- <strong>HA 配置</strong>：若部署高可用集群，需确保至少 2 台机器加 1 个虚拟节点，且节点列表配置一致。

### 7.3 数据校验与修复策略
- <strong>定期校验</strong>：建议定期执行数据一致性校验，及时发现并修复差异。
- <strong>备份策略</strong>：虽然 KFS 具备断点续传能力，但仍建议对源端和目标端数据进行定期备份，以应对极端故障。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
