# 金仓数据库生态｜Kingbase FlySync异构数据同步环境搭建与配置指南

![文章示意图](https://ewidget.top/media/8c567dccd52599f1e58f2dcd.png)

本文档面向已采购金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html) Kingbase FlySync（简称KFS）的DBA和运维工程师，提供从环境准备、安装部署到任务配置及验证的完整实操指南。KFS是一款基于物理日志解析技术的异构数据同步软件，独立于数据库运行，不承载业务数据存储与查询，旨在实现源端到目标端的实时增量同步、断点续传及数据一致性校验。

## 1. 操作目标与环境准备

### 1.1 操作目标与适用场景
本指南旨在帮助运维人员快速搭建KFS运行环境，完成源端（如Oracle、MySQL等）到目标端（如[KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)等）的同步链路配置。KFS适用于异构数据平台间的实时数据同步、灾备切换及数据集成场景，支持一对一、一对多、多对一及级联等多种拓扑结构。

### 1.2 系统与环境要求

#### 1.2.1 操作系统兼容性
KFS支持主流Linux发行版（如CentOS、RedHat、Kylin等）。建议操作系统内核版本不低于2.6.32，并确保系统时区、NTP时间同步一致，以避免因时间偏差导致同步任务异常。

#### 1.2.2 数据库源/目标端支持列表
KFS支持广泛的异构数据源，源端和目标端支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体包括Oracle（10g-19c, RAC/ADG等）、MySQL（5.7/8.0）、KingbaseES（V7-V9）、国产数据库、DB2、PostgreSQL、SQL Server、MariaDBDB、GreatSQL、Kafka、Greenplum、KADB等。<strong>具体兼容性建议联系厂商确认</strong>，以确保版本匹配。

### 1.3 前置检查清单

#### 1.3.1 网络连通性检查
确保[KFS部署](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)节点与源端、目标端数据库之间的网络互通。需开放KFS管控平台（默认8089）、服务中心（默认8090）、比对服务（默认8091）及RMI端口（默认11000/11001）。<strong>注意：避免写成默认端口；HA示例端口8081需标明是示例。</strong>

#### 1.3.2 数据库权限与日志检查
- <strong>源端</strong>：必须开启归档日志（Oracle Redo Log/Archive Log，MySQL Binlog，KingbaseES WAL等），并创建具有只读权限的同步用户，赋予SELECT权限及必要的日志解析权限。
- <strong>目标端</strong>：创建同步用户，赋予INSERT/UPDATE/DELETE及DDL操作权限。若启用DDL同步，需确保目标库兼容源库语法。

## 2. 安装部署

### 2.1 下载与解压
从官方渠道下载KFS安装包（通常为tar.gz格式）。在安装用户 $HOME 目录下解压安装包：
```bash
tar -zxvf KingbaseFlySync-Vxxx.tar.gz
```

### 2.2 图形化安装向导
KFS支持图形化安装程序，也可通过命令行配置。推荐使用图形化向导降低配置错误率。运行安装脚本，按照提示选择安装目录（默认 `/opt/kfs/install`）。

<strong>⚠️ 警告</strong>：安装目录需具备足够的磁盘空间，建议预留至少20GB用于日志及临时文件。

### 2.3 服务组件验证
安装完成后，需验证核心组件是否正常运行。KFS包含图形化安装程序、服务中心、管控平台、比对服务、同步程序（replicator）等组件。

执行以下命令检查服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：应看到各服务状态为 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件排查原因。

## 3. 配置步骤

### 3.1 配置源端连接器（Source）
在 `$HOME` 目录下创建或编辑 `flysync.ini` 配置文件。

#### 3.1.1 Oracle源端配置示例
针对Oracle源端，需配置RMI端口、KUFL端口及日志解析参数。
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
<strong>注意</strong>：`repl_auto_recovery_max_attempts` 默认值为30，`repl_auto_recovery_delay_interval` 默认60s，`repl_auto_recovery_reset_interval` 默认300s。手册里的100/10s/300s是示例值。

### 3.2 配置目标端连接器（Target）

#### 3.2.1 KingbaseES目标端配置示例
目标端配置需指定同步写入的目标数据库连接信息及角色。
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

### 3.3 配置同步任务（Sync Task）

#### 3.3.1 创建全量+增量同步任务
在管控平台或通过命令行创建同步任务。KFS支持断点续传，包括数据库重启、主备切换、软件故障后的恢复。<strong>节点故障可自动恢复</strong>，保证事务级数据完整性。

#### 3.3.2 配置数据过滤与转换规则
通过 `property=replicator.filter.replicate.do` 控制同步对象范围。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。支持模式/表/列映射、DDL过滤等数据转换过滤规则。

## 4. 验证测试

### 4.1 组件状态验证
执行 `fsrepctl services` 确认所有组件状态为 `ONLINE`。

### 4.2 同步链路连通性测试
使用 `fsrepctl wait -state ONLINE -limit <秒>` 等待同步链路就绪。<strong>预期结果</strong>：命令返回成功，且日志中显示 `appliedLastSeqno` 增长，`appliedLatency` 处于正常范围。

### 4.3 数据一致性校验
KFS提供数据一致性比对和修复功能。在管控平台执行一致性校验任务，查看差异报告。若发现不一致，可使用内置修复手段进行修复，确保数据一致性可保障。

## 5. 常见问题

### Q：源端日志解析失败怎么办？
A：检查源端归档日志是否开启，同步用户权限是否足够，以及KUFL端口是否被防火墙拦截。查看 `replicator-user.log` 获取详细错误码。

### Q：目标端写入冲突或权限拒绝？
A：确认目标端同步用户具有DML及DDL权限。若启用DDL同步，确保目标库版本兼容源库语法。检查 `failure_record_file.log` 中的具体报错。

### Q：同步延迟过高？
A：检查网络带宽及源端日志生成速率。企业版支持最小数据同步延迟50ms，若延迟较高，可尝试调整多线程并行解析参数或优化源端日志归档策略。

### Q：断点续传失效？
A：断点续传依赖于日志序列号。若源端日志被过早清理，可能导致续传失败。建议配置源端日志保留策略，确保日志覆盖范围大于同步任务的最大可能延迟时间。

### Q：管控平台无法访问？
A：检查防火墙是否开放8089端口。确认服务中心（8090）和比对服务（8091）正常运行。若使用自定义端口，需检查 `flysync.ini` 中的端口配置是否正确。

## 6. 最佳实践

### 6.1 性能调优建议
- <strong>资源配额</strong>：建议配置CPU占用率限制（如<5%），避免同步任务影响业务数据库性能。
- <strong>多线程并行</strong>：企业版支持多线程并行解析/入库，可根据服务器CPU核心数调整并行度。
- <strong>大事务处理</strong>：企业版支持大事务分片，对于长事务场景，建议启用分片功能以提升解析效率。

### 6.2 高可用部署建议
KFS支持高可用部署，需至少2台机器加1个虚拟节点。<strong>虚拟节点 nodeId 的端口写-1（形如 DB_HOST:-1::0），只参与仲裁，不承载同步。</strong> 未达到半数节点在线时HA不会选主，请确保集群节点数量满足要求。HA至少2台机器加1个可ping通的虚拟节点，未达半数节点在线不切换。

💡 <strong>建议</strong>：在生产环境中，建议将KFS管控平台与同步服务分离部署，并定期备份 `flysync.ini` 及 `dbselector.db` 配置文件，以便故障快速恢复。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
