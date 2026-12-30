# 金仓数据库生态｜Kingbase FlySync实时数据集成：部署实操指南

本文档旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师提供一份标准化的部署与验证指南。KFS是基于物理日志解析技术的[异构数据实时同步软件](https://www.kingbase.com.cn/product/details_552_584.html)，独立于数据库运行，不承载业务数据存储与查询。本指南覆盖从环境准备、安装部署、配置调优到验证测试的全流程，帮助读者快速构建稳定、低延迟的数据同步链路。

## 1. 操作目标

### 1.1 适用场景与目标
KFS主要面向同城/异地灾备、数据平滑迁移、数据集中共享与分发等场景。其核心目标是实现异构数据源之间大规模增量数据的任意方向流转和实时同步。通过支持端到端的事务级数据完整性，KFS能够确保在源库发生主备切换、重启或软件故障时，同步链路具备高容错能力，并通过断点续传机制保障数据一致性。

### 1.2 前置准备清单
在开始部署前，请确认以下事项：
- <strong>源/目标数据库兼容性</strong>：确认源端和目标端数据库版本在支持矩阵内。例如，源端支持多种主流关系型数据库及云数据库；目标端支持多种主流数据库及数据源。
- <strong>网络连通性</strong>：确保同步服务器与源/目标数据库之间的网络互通，且防火墙已开放所需端口。
- <strong>资源评估</strong>：KFS设计为低资源占用，同步进程对源系统的CPU占用率通常控制在 <strong>5%以内</strong>。但在高并发场景下，仍需评估目标端的写入压力。

## 2. 环境准备

### 2.1 系统与依赖要求
KFS提供Linux和Windows一体化安装包。建议在Linux环境下部署以获得更好的性能表现。确保操作系统内核版本稳定，并安装必要的依赖库（如JDK环境，若使用图形化管控平台）。

### 2.2 端口规划与防火墙检查
端口规划是部署的关键，错误配置会导致服务无法启动或通信失败。
- <strong>HA节点默认监听端口</strong>：<strong>8081</strong>（用于高可用集群内部通信）。
- <strong>管控平台默认端口</strong>：<strong>8089</strong>。
- <strong>服务中心默认端口</strong>：<strong>8090</strong>。
- <strong>比对服务默认端口</strong>：<strong>8091</strong>。
- <strong>RMI/JMX端口</strong>：<strong>11000/11001</strong>。
- <strong>KUFL端口</strong>：<strong>3112</strong>（示例值，实际需根据配置调整）。

⚠️ <strong>警告</strong>：请勿将上述端口与其他业务服务冲突。若需自定义端口，请在配置文件中修改，并确保防火墙规则同步更新。

### 2.3 数据库源端/目标端配置前置检查
- <strong>源端</strong>：确保数据库开启了归档日志（Archive Log）或Binlog，并创建了具有读取权限的同步账号（如 `sync_user`）。
- <strong>目标端</strong>：确保目标数据库实例运行正常，且具备写入权限。若涉及异构同步，需确认目标库兼容源库的数据类型。

## 3. 安装部署

### 3.1 安装包获取与解压
从官方渠道获取KFS安装包（Linux/Windows一体化包）。在目标服务器上执行解压操作，将文件解压至指定目录（如 `/opt/kfs`）。

### 3.2 服务组件启动与验证
KFS包含服务中心、管控平台、比对服务和同步程序。安装完成后，需通过命令行工具进行初始化校验和启动。
1.  <strong>校验配置</strong>：在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件，执行 `fspm validate` 命令校验配置合法性。
2.  <strong>安装服务</strong>：执行 `fspm install` 安装服务组件。
3.  <strong>部署License</strong>：将 `license.dat` 复制到安装目录。
4.  <strong>启动同步服务</strong>：执行 `replicator start` 启动同步进程。

### 3.3 HA高可用部署特别说明
若需部署高可用架构，需至少准备 <strong>2台机器 + 1个虚拟节点</strong>。
- <strong>虚拟节点配置</strong>：虚拟节点的 `nodeId` 端口应设置为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步任务。
- <strong>节点列表一致性</strong>：`flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 必须与 `config.properties` 中的 `nodeLists` 完全一致，不得混列源端和目标端节点。
- <strong>选主机制</strong>：当未达到半数节点在线时，HA不会进行选主切换。

## 4. 配置步骤

### 4.1 关键配置文件定位
核心配置文件为 `flysync.ini`，位于安装用户的主目录下。该文件定义了源端、目标端及HA集群的详细参数。

### 4.2 同步范围与过滤配置
为避免同步整个数据库，需通过过滤参数指定同步范围。
- <strong>同步范围控制</strong>：使用 `property=replicator.filter.replicate.do` 参数指定需要同步的表或Schema。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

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
# 指定同步范围
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

### 4.3 版本适配性注意事项
KFS版本序列与数据库产品相互独立。配置时，请确保源端和目标端的数据库版本在KFS支持矩阵内。对于非HA模式，请查阅对应组件的默认配置，避免端口冲突。

## 5. 验证测试

### 5.1 服务进程与端口检查
启动服务后，首先检查进程状态和端口监听情况。
- 执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。
- 预期结果：服务状态应显示为 `state: ONLINE`。

### 5.2 同步链路连通性测试
通过管控平台或命令行工具发起一次测试同步任务，观察日志输出。
- 检查 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log` 是否有ERROR级别报错。
- 监控 `appliedLastSeqno` 是否增长，以及 `appliedLatency` 是否保持在低水平。

### 5.3 数据一致性初步验证
- <strong>延迟验证</strong>：KFS最小同步延迟可达 <strong>50ms</strong>。在测试环境中，可通过对比源端和目标端的数据时间戳来验证实时性。
- <strong>断点续传验证</strong>：模拟源库重启或网络中断，恢复后检查同步是否从断点处继续，而非重新开始全量同步。

## 6. 常见问题

### Q: KFS安装包解压后，主要的服务进程有哪些？默认端口分别是多少？
A: 主要包含服务中心、管控平台、比对服务、同步程序。在HA部署模式下，HA节点默认监听端口为 <strong>8081</strong>；管控平台通常为 <strong>8089</strong>，服务中心为 <strong>8090</strong>，比对服务为 <strong>8091</strong>。

### Q: 安装KFS后，如何确认服务已经成功启动且端口监听正常？
A: 可通过查看服务日志文件确认无ERROR级别报错。同时使用 `ss -tlnp | grep <端口号>` 检查对应端口是否处于LISTEN状态。执行 `fsrepctl services` 应看到 `state: ONLINE`。

### Q: 如何配置只同步特定的表或Schema，避免同步整个数据库？
A: 在 `flysync.ini` 的对应数据源段中，配置 `property=replicator.filter.replicate.do` 参数，例如 `property=replicator.filter.replicate.do=myschema.*`。

### Q: 如果数据库发生主备切换或重启，KFS同步会中断吗？数据会丢吗？
A: KFS支持高可用及断点续传功能。在数据库重启、主备切换或软件故障后，KFS具备自动恢复能力，并支持断点续传，确保数据一致性，不会造成数据丢失（前提是源端日志保留完整）。

### Q: KFS对源数据库的性能影响有多大？是否支持大并发场景？
A: KFS设计为低资源占用，同步进程对源系统的CPU占用率通常控制在 <strong>5%以内</strong>。支持多线程并行解析和并行入库，单个数据源日增归档处理极限可达 <strong>5TB</strong>，适合大规模增量数据的实时同步场景。

## 7. 最佳实践

### 7.1 小事务合并优化
在高并发小事务场景下，建议开启小事务合并入库功能。这能显著减少目标端的I/O压力，提升整体同步吞吐量。

### 7.2 断点续传机制理解
理解KFS的断点续传机制有助于故障排查。KFS会记录已同步的最后序列号（Seqno），在故障恢复后，从该Seqno继续解析日志，避免全量重传，节省带宽和时间。

### 7.3 监控与审计建议
- <strong>资源配额</strong>：建议在配置中设置资源配额，防止同步进程占用过多源库资源。
- <strong>审计日志</strong>：启用同步记录审计功能，便于追踪数据变更历史，满足合规要求。
- <strong>日志轮转</strong>：配置日志轮转策略，避免 `fsrepsvc.log` 等日志文件占用过多磁盘空间。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
