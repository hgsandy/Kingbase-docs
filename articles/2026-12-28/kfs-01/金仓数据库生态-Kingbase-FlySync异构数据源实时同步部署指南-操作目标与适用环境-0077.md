# 金仓数据库生态｜Kingbase FlySync异构数据源实时同步部署指南：操作目标与适用环境

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/4ed3c7a6-b847-44a0-b413-50992b21a0c8.webp)

本文档面向已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。KFS是一款基于物理日志解析技术[的异构数据](https://www.kingbase.com.cn/product/details_552_584.html)同步软件，独立于数据库运行，不承载业务数据存储与查询。本文聚焦于如何在异构数据源（[如Oracle](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)、MySQL、KingbaseES等）之间建立实时同步链路，涵盖环境准备、端口配置、HA部署及常见报错处理，确保数据同步链路的稳定运行。

## 1. 操作目标与适用环境

### 1.1 操作目标
本指南的核心目标是帮助运维人员快速完成KFS的安装部署，配置RMI与KUFL端口，搭建高可用（HA）集群，并解决异构同步中常见的Server ID冲突与乱码问题。通过标准化部署流程，实现<strong>数据不丢失、状态可监控、流转数据量可统计</strong>的实时同步能力。

### 1.2 适用环境与架构支持
KFS具备广泛的兼容性，支持多种主流关系型数据库、开源数据库、云数据库及消息队列。在基础设施层面，KFS支持中标麒麟、银河麒麟、其他Linux等操作系统，以及X86、龙芯、飞腾、鲲鹏等CPU硬件体系结构。这种跨平台特性确保了在信创环境或混合IT架构下的无缝部署能力。

## 2. 环境准备与前置检查

### 2.1 操作系统与硬件兼容性
在部署前，请确认目标服务器操作系统版本符合KFS支持列表。虽然KFS支持广泛的Linux发行版，但建议优先使用中标麒麟或银河麒麟等经过认证的操作系统，以确保内核模块与系统调用的最佳兼容性。硬件方面，无论底层是X86架构还是ARM架构（如鲲鹏、飞腾），KFS均能提供一致的性能表现。

### 2.2 数据源兼容性确认
KFS支持源端和目标端为多种异构数据库。
- <strong>源端支持</strong>：包括Oracle（10g/11g/12c/19c，支持RAC/DataGuard等）、MySQL（5.5.48/5.7/8.0，支持集群）、MariaDB、SQL Server、KingbaseES、国产数据库DB、GreatSQL等。
- <strong>目标端支持</strong>：包括Oracle、MySQL、MariaDB、SQL Server、KingbaseES、国产数据库、DB2、Kafka、KADB、Greenplum、PostgreSQL、RDS云数据库等。

<strong>注意</strong>：具体兼容性建议向厂商确认，特别是针对特定小版本或云数据库实例，需确保源端已开启必要的日志解析权限。

### 2.3 前置检查清单
1. <strong>网络连通性</strong>：确保源库、目标库与KFS部署节点之间的网络互通，特别是RMI端口（默认11000）和KUFL端口（默认3112）及HA管理端口（示例中为8081）的防火墙策略已放行。
2. <strong>用户权限</strong>：确保执行安装的用户拥有对安装目录的读写权限，以及配置`profile-script`所需的Shell环境变量写入权限。
3. <strong>资源评估</strong>：根据同步数据量评估服务器资源。虽然KFS支持增量同步与全量搬迁，但具体性能指标需结合现场硬件配置进行测试，不可盲目线性外推。

## 3. 安装部署步骤

### 3.1 安装包获取与环境解压
将KFS安装包上传至目标服务器，并在安装用户的 `$HOME` 目录下进行解压。解压后，需在该目录下创建 `flysync.ini` 配置文件。

### 3.2 关键端口配置说明
KFS涉及多个关键端口，配置错误将导致服务无法启动或节点间通信失败。
- <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于服务间远程调用。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于物理日志解析与数据抽取。
- <strong>HA管理端口</strong>：示例中使用 <strong>8081</strong>，用于高可用集群节点间的心跳与状态同步。

⚠️ <strong>警告</strong>：请勿将RMI端口或KUFL端口与其他业务服务冲突。若需自定义端口，需在 `flysync.ini` 中统一修改，并确保防火墙同步开放。

### 3.3 服务启动与状态检查
完成配置后，执行以下命令进行校验与安装：
1. 校验配置：`fspm validate`（整行不带参数，仅校验 `flysync.ini`）。
2. 执行安装：`fspm install`。
3. 复制License：将 `license.dat` 复制到安装目录。
4. 启动服务：`replicator start`。

## 4. 核心配置指南

### 4.1 基础同步参数配置
在 `flysync.ini` 中，需定义源端与目标端的连接信息。以下是一个典型的MySQL源至KingbaseES目标的配置片段：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

<strong>关键点</strong>：
- `enable-heterogeneous-master=true`：用于解决MySQL异构同步时的字符串乱码问题。
- `property=replicator.extractor.dbms.serverId=1001`：用于解决MySQL集群环境下的Server ID冲突。
- `property=replicator.filter.replicate.do=flysync.*`：指定同步范围，仅同步 `flysync` 库下的对象，实现精细化控制。

### 4.2 HA高可用集群配置
KFS支持高可用部署，需配置 `config.properties` 文件（位于HA包conf目录）。该文件仅包含四个关键键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

- `nodeId`：格式为 `IP:PORT::PRIORITY`，数字越大优先级越高。
- `nodeLists`：列出集群所有节点，包括虚拟节点。
- <strong>HA拓扑约束</strong>：HA至少需要2台机器加1个可ping通的虚拟节点。虚拟节点的端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
- <strong>一致性要求</strong>：`config.properties` 中的 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 成员集合完全一致，不得混列源端与目标端节点。

### 4.3 异构场景特殊参数处理
- <strong>MySQL Server ID冲突</strong>：在MySQL RAC或集群环境中，必须为每个KFS实例配置唯一的 `serverId`，否则会导致日志解析冲突。
- <strong>字符串乱码</strong>：当源端为MySQL且包含特殊字符时，务必启用 `enable-heterogeneous-master=true`。
- <strong>恢复参数</strong>：默认恢复尝试次数为30次，延迟间隔60秒，重置间隔300秒。这些是默认值，可根据业务容忍度调整，但需确保网络稳定性。

## 5. 验证测试与链路确认

### 5.1 服务进程验证
服务启动后，使用以下命令检查服务状态：
```bash
fsrepctl services
```
或针对特定服务：
```bash
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：应看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志。

### 5.2 同步链路连通性测试
1. <strong>日志检查</strong>：查看 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`，确认无报错信息。
2. <strong>状态监控</strong>：使用 `fsrepctl wait -state ONLINE -limit <秒>` 等待服务完全就绪。
3. <strong>数据验证</strong>：在源端插入测试数据，观察目标端是否在秒级内同步完成。检查 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围内。

## 6. 常见问题与解决方案

### Q：KFS支持哪些操作系统和硬件架构？
A：KFS支持中标麒麟、银河麒麟、其他Linux等操作系统，以及X86、龙芯、飞腾、鲲鹏等CPU硬件体系结构。

### Q：KFS默认的RMI和KUFL端口是多少？如何修改？
A：RMI默认端口为 <strong>11000</strong>，KUFL默认端口为 <strong>3112</strong>。修改需在 `flysync.ini` 的 `[defaults]` 或对应服务段中更改 `rmi-port` 或 `kufl-port`，并同步修改防火墙策略。

### Q：在部署KFS HA集群时，`nodeId` 的配置格式是什么？
A：格式为 `IP:PORT::PRIORITY`。例如 `DB_HOST:8081::100`。虚拟节点端口可设为 `-1` 仅参与仲裁。

### Q：同步MySQL数据时出现Server ID冲突怎么办？
A：在 `flysync.ini` 的源端配置段中添加 `property=replicator.extractor.dbms.serverId=<唯一ID>`，确保每个实例ID唯一。

### Q：如何解决异构同步中MySQL到KingbaseES的字符串乱码问题？
A：在源端配置段中添加 `enable-heterogeneous-master=true`，该参数可优化异构环境下的字符集解析。

## 7. 最佳实践建议

### 7.1 同步范围精细化控制
建议始终使用 `property=replicator.filter.replicate.do` 明确指定同步的库或表。避免同步全量数据，以减少网络带宽占用和目标库写入压力。例如，仅同步业务所需的 `flysync.*` 对象。

### 7.2 监控与日志管理建议
- <strong>日志轮转</strong>：定期清理 `fsrepsvc.log` 等日志文件，避免磁盘占满。
- <strong>状态监控</strong>：建立对 `state: ONLINE` 和 `appliedLatency` 的监控告警。若延迟超过阈值，需立即排查网络或源端日志解析瓶颈。
- <strong>HA切换测试</strong>：在生产环境正式使用前，务必进行HA切换演练，确认未达到半数节点在线时HA不会错误选主，确保数据一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
