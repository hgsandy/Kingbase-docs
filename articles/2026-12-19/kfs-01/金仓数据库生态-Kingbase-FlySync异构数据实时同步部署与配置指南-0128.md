# 金仓数据库生态｜Kingbase FlySync异构数据实时同步部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ffcd2655-b8e1-44ad-9693-0b0822913b70.webp)

本文档旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师提供一套标准化的部署与配置指南。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，主要基于[物理日志解析技术](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，解决异构数据平台间数据任意方向的实时移动流转问题，保证数据不丢失、状态可监控、流转数据量可统计。

操作目标是完成从源端到目标端的链路搭建、参数配置及状态验证。适用环境包括中标麒麟、银河麒麟、Linux 等操作系统，以及 X86、龙芯、飞腾、鲲鹏等硬件架构。

## 1. 操作目标与适用范围

### 1.1 操作目标
本次操作的核心目标是构建稳定、实时的异构数据同步链路。通过部署 KFS，实现多种主流数据库及数据源之间的双向实时同步、容灾及数据分发。操作将涵盖环境检查、服务安装、HA 高可用配置及链路验证。

### 1.2 适用环境与前提条件
- <strong>操作系统</strong>：支持中标麒麟、银河麒麟、Linux 等主流操作系统。
- <strong>硬件架构</strong>：支持 X86、龙芯、飞腾、鲲鹏等架构。
- <strong>网络环境</strong>：源端与目标端网络互通，防火墙已放行必要端口。
- <strong>权限要求</strong>：执行安装及配置操作的用户需具备相应目录的读写权限及系统管理权限。

## 2. 环境准备与前置检查

### 2.1 操作系统与硬件兼容性
KFS 具备无缝互操作能力，部署前请确认服务器操作系统版本及 CPU 架构在支持列表内。<strong>务必确保操作系统内核版本与 KFS 安装包兼容</strong>，建议在测试环境中先行验证。

### 2.2 数据源支持清单
KFS 企业版支持多种源端和目标端数据源，包括但不限于：
- <strong>关系型数据库</strong>：Oracle (10g-19c)、MySQL (5.5-8.0)、MariaDB、SQL Server、KingbaseES (V7-V9R1)、国产数据库DB、GreatSQL、DB2、PostgreSQL 等。
- <strong>其他数据源</strong>：Kafka、KADB、Greenplum 等。

*注意：具体兼容性建议向厂商确认，特别是对于较新版本或非主流数据库，需核实官方支持矩阵。*

### 2.3 网络与端口规划（关键）
部署前需规划并开放以下核心端口，避免与本地其他服务冲突：
- <strong>RMI 端口</strong>：默认 `11000`，用于服务间通信。
- <strong>KUFL 端口</strong>：默认 `3112`，用于物理日志解析与捕获。
- <strong>HA 管理端口</strong>：示例中常用 `8081`，用于高可用集群节点间通信。

⚠️ <strong>警告</strong>：请确保这些端口在源端和目标端服务器上均未被占用，且防火墙规则已正确配置以允许跨节点通信。

## 3. 安装部署步骤

### 3.1 安装包获取与解压
将 KFS 安装包上传至服务器指定目录，并使用解压工具进行解压。解压后，安装包目录结构将包含必要的二进制文件及配置模板。

### 3.2 服务组件初始化
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是 KFS 的核心配置，需根据实际环境填写源端、目标端及 HA 集群信息。

执行以下命令进行配置校验：
```bash
# 校验 flysync.ini 配置合法性
fspm validate
```
校验通过后，执行安装命令：
```bash
# 执行安装，更新 profile-script
fspm install
```

### 3.3 关键端口配置说明
在 `flysync.ini` 中，需明确配置 `rmi-port` 和 `kufl-port`。
- `rmi-port`：默认 `11000`。
- `kufl-port`：默认 `3112`。

安装完成后，将 `license.dat` 文件复制到安装目录 `install-directory` 下。

## 4. 核心配置指南

### 4.1 同步源与目标定义
在 `flysync.ini` 中定义源端（Master）和目标端（Slave）的连接信息。以下是一个典型的 MySQL 源端至 KingbaseES 目标端的配置片段：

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

### 4.2 同步范围过滤配置（关键参数）
为避免全量同步带来的性能压力，需通过参数精确控制同步范围。默认情况下，KFS 解析 DML 时可能解析所有表对象，建议显式配置过滤规则。

使用 `property=replicator.filter.replicate.do` 参数指定同步的库或表。例如，设置值为 `flysync.*` 表示仅同步 `flysync` 库下的所有表 DML 变更。

<strong>💡 建议</strong>：在生产环境中，务必通过该参数限制同步对象范围，仅同步业务必需的数据，以减少网络带宽占用和目标库写入压力。

### 4.3 HA 高可用节点配置示例
若需部署高可用（HA）集群，需在 `flysync.ini` 和 `config.properties` 中分别配置源端集群和目标端集群信息。

<strong>HA 拓扑硬约束</strong>：
- HA 至少包含 2 台物理机器 + 1 个虚拟节点。
- 虚拟节点 `nodeId` 的端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
- `repl_ha_local_cluster_server_lists` 存放目标集群成员。
- `repl_ha_master_cluster_server_lists` 存放源集群成员。

`config.properties` 配置示例（仅包含四个关键键）：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：`nodeId`、`nodeLists`、`groupId`、`dataPath` 仅出现在 `config.properties` 中。`flysync.ini` 中的 HA 键为 `repl_ha_local_cluster_*` 与 `repl_ha_master_cluster_*`，两者不得互换，源端和目标端机器不得混入同一个 local 列表。

## 5. 验证测试与故障排查

### 5.1 服务状态验证
启动服务后，需验证服务是否处于在线状态。执行以下命令检查服务状态：

```bash
# 查看服务状态
fsrepctl services
```
<strong>预期结果</strong>：关键服务的 `state` 应显示为 `ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 或 `failure_record_file.log` 日志。

### 5.2 数据同步链路验证
链路连通后，需在源端插入测试数据，观察目标端是否实时同步。同时，可通过监控工具查看 `appliedLastSeqno` 是否增长及 `appliedLatency` 是否在合理范围内。

<strong>💡 建议</strong>：在验证阶段，建议先同步少量测试数据，确认数据一致性后再开启全量业务同步。

### 5.3 常见问题与解决方案 (FAQ)

### Q：KFS 支持哪些操作系统和 CPU 架构？我的麒麟 V10 SP1 + 鲲鹏 920 是否兼容？
A：兼容。KFS 明确支持中标麒麟、银河麒麟等操作系统，以及 X86、龙芯、飞腾、鲲鹏等硬件架构。

### Q：安装 KFS 时，默认需要开放哪些端口？如何避免冲突？
A：需关注 `rmi-port` (默认 11000) 和 `kufl-port` (默认 3112)。HA 配置中常用 8081 端口。请在防火墙中放行这些端口，并确保不与本地其他服务冲突。

### Q：如何配置只同步特定库或表，避免全量同步带来的性能压力？
A：使用参数 `property=replicator.filter.replicate.do`。例如，设置值为 `flysync.*` 可仅同步 `flysync` 库下的所有表 DML 变更。

### Q：KFS 的 HA 高可用配置中，节点地址的格式是什么？
A：格式为 `IP:PORT::PRIORITY`。例如：`DB_HOST:8081::100`。请确保优先级数值配置正确以决定主备关系。

### Q：如何确认 KFS 服务已正常启动且正在监听端口？
A：检查服务进程状态，并使用 `netstat -tlnp` 或 `lsof` 检查 11000, 3112 及 HA 管理端口（如 8081）是否处于 LISTEN 状态。

## 6. 最佳实践建议

### 6.1 性能调优注意事项
- <strong>恢复参数调整</strong>：默认的恢复参数为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。若网络波动较大，可适当调整这些参数，但需根据实际测试环境确定，手册中的示例值仅供参考。
- <strong>同步范围控制</strong>：始终通过 `replicate.do` 限制同步对象，避免同步无关的大表或日志表。

### 6.2 安全与监控建议
- <strong>日志监控</strong>：定期检查 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，及时发现同步异常。
- <strong>端口安全</strong>：除必要端口外，关闭其他非必要端口，限制管理 IP 访问，防止未授权配置修改。
- <strong>HA 节点状态</strong>：HA 切换依赖于半数以上节点在线。在维护期间，务必确保集群节点数量满足选主条件，避免脑裂或无效切换。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
