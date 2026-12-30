# 金仓数据库生态｜MySQL到KingbaseES实时同步：Kingbase FlySync同步方案解析

当企业核心业务运行在 MySQL 上，而数据分析、报表展示或新业务系统需要基于 KingbaseES（KES）构建时，数据同步的实时性与稳定性往往成为架构升级的关键。传统的批量迁移无法应对高频交易产生的数据变更，而基于主从复制的改造又可能引入额外的延迟与运维复杂度。

<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 提供了一套独立的异构数据同步解决方案。它不依赖数据库内核的深度修改，而是通过捕获 MySQL 的增量日志，将变化实时、准确地同步至目标 KES 数据库。本文将深入解析 KFS 如何实现这一过程，以及在实际部署中需要关注的配置细节与边界条件。

## 核心原理：基于 Binlog 的增量捕获机制

KFS 的核心价值在于其能够以极低的侵入性实现异构数据源的实时同步。与全量搬迁不同，<strong>KFS 通过伪装成 MySQL 从机（Slave）获取 binlog 日志进行增量解析</strong>，从而实现对数据库变更的实时追踪。

这种机制意味着生产库无需安装额外的插件或代理，业务系统几乎无感知。KFS 利用 MySQL 提供的主从同步 API，捕获主数据库生成的 binlog 日志，将其解析为事件（Event），并封装成 DBMS 数据流，通过 Kingbase Unified Flow Layer (KUFL) 传递到目标端数据库。

### 源端工作流详解

在源端（MySQL 侧），KFS 的处理流程分为三个阶段，确保数据的高效抽取与转换：

1.  <strong>binlog-to-q</strong>：从数据库日志中抽取增量数据，解析并封装为 DBMSEvent 存入内存队列。
2.  <strong>q-to-kufl</strong>：将内存中的数据转化为 KUFL 格式，持久化到外存，确保断点续传能力。
3.  <strong>kufl-to-q</strong>：将 KUFL 数据读回内存，准备通过网络传输至目标端。

这种分层处理机制不仅提高了数据解析的效率，还通过持久化中间状态，保障了在网络波动或服务重启后的数据一致性。

## 部署关键：初始化与断点续传配置

在实际场景中，同步任务往往需要在业务不停机的情况下启动或恢复。KFS 提供了灵活的断点续传机制，允许从特定的 binlog 日志点开始同步，避免重复全量迁移带来的资源浪费。

### 启动与重置流程

若 KFS 之前已经运行过，再次启动前必须执行重置命令，以清除中间表、KUFL 文件等残留状态，确保同步环境的纯净。

<strong>重置源端和目标端：</strong>
```bash
fsrepctl –service XXX reset -all -y
```

<strong>启动源端 KFS 到 Offline 状态：</strong>
```bash
replicator start offline
```

<strong>指定偏移量启动 Online 同步：</strong>
启动时需指定 `-from-event` 参数，该参数值为 binlog 日志文件及其偏移量（Position）。例如：
```bash
fsrepctl -service mysql online -from-event mysql-bin.000016:154
```
这里的 `mysql-bin.000016:154` 表示从该 binlog 文件的第 154 字节开始同步。<strong>这一配置的关键点在于指定迁移存量数据时的偏移量</strong>，让同步程序从该偏移量后连续同步数据，从而保证数据不丢不重。

### 目标端状态监控

启动目标端 KFS 后，系统会自动追赶增量数据。判断同步是否追平的标准是查看 `appliedLastSeqno` 和 `appliedLatency`。当源端无新数据产生，且延迟时间为 0 时，即表示数据已完全同步。

## 配置细节：规避常见陷阱

在配置 KFS 连接 MySQL 源端时，有几个常见的陷阱需要特别注意，尤其是 binlog 文件命名规则与主从环境的影响。

### Binlog 文件前缀问题

MySQL 的 `log-bin` 参数如果设置为 `on`（而非默认的 `mysql-bin`），会导致生成的 binlog 文件前缀名变为 `on`。然而，<strong>KFS 同步程序默认以 `mysql-bin` 为前缀去查找 binlog 文件</strong>。如果源端文件前缀不一致，KFS 将查找不到日志，导致同步报错。

<strong>解决方案：</strong>
在 KFS 配置中显式指定 binlog 文件模式：
```properties
property=replicator.extractor.dbms.binlog_file_pattern=mysql-bin
```
*注意：若源端 binlog 前缀确实被修改为非标准格式，需确认 KFS 版本是否支持自定义前缀匹配，否则建议调整 MySQL 配置以符合标准规范。*

### 主从环境对业务的影响

KFS 基于数据库增量日志的同步本身对线上业务无影响。但是，如果 MySQL 架构中采用了读写分离，且 KFS 从从库（Slave）读取 binlog，需注意以下影响：

1.  <strong>存量数据迁移期间</strong>：如果需要使用从库进行存量数据的全量迁移，可能需要临时暂停 MySQL 主从集群的同步，直到从库数据迁移完成。
2.  <strong>读写分离延迟</strong>：在主从同步暂停期间，若业务系统通过从库读取数据，将导致获取的数据不及时。

<strong>建议：</strong> 对于高实时性要求的读写分离场景，建议在业务低峰期执行存量迁移，或评估主从延迟对业务的影响。

## 参数配置指南

以下是 KFS 同步 MySQL 到 KES 的核心配置参数说明，分为源端与目标端两部分。

### 源端（MySQL）配置

| 配置项 | 说明 | 示例/备注 |
| :--- | :--- | :--- |
| `[mysql_master]` | 指定服务名 | 用户自定义 |
| `role` | 指定同步角色 | 源端使用 `master` |
| `master` | 源端 KFS 服务器 IP | 例如 `DB_HOST` |
| `master-kufl-port` | 源端 KFS 的 KUFL 端口 | 默认值需按实际配置 |
| `datasource-type` | 源端数据库类型 | `mysql` |
| `datasource-mysql-conf` | MySQL my.conf 路径 | 例如 `/etc/my.cnf` |
| `serverId` | 源端 MySQL 节点 ID | <strong>不能与现有 MySQL 节点重复</strong> |
| `enable-heterogeneous-master` | 避免字符串乱码 | 设为 `true` |
| `binlog_dir` | binlog 日志目录 | 例如 `/var/log/mysql/relay` |
| `binlogReadTimeout` | binlog 读取超时时间 | 例如 `120` 秒 |
| `replicate.do` | 同步范围过滤 | 例如 `flysync.*` 表示同步 flysync 库下所有表的 DML |

### 目标端（KES）配置

| 配置项 | 说明 | 示例/备注 |
| :--- | :--- | :--- |
| `replication-host` | 目标端数据库 IP | 例如 `DB_HOST` |
| `replication-port` | 目标端数据库端口 | 默认通常为 `54321` 或 `5432` |
| `replication-user` | 目标端数据库用户 | 需具备同步权限 |
| `replication-password` | 目标端数据库密码 | 加密存储 |
| `datasource-type` | 目标端数据库类型 | `kingbasees` 或 `kes` |
| `datasource-version` | KES 版本号 | 例如 `V9` |
| `kingbase-dbname` | KES 中同步的数据库名 | 需预先创建 |

## 价值总结

通过 KFS 实现 MySQL 到 KES 的实时同步，企业能够获得以下核心价值：

1.  <strong>低侵入性</strong>：无需修改 MySQL 内核或部署复杂代理，基于标准 Binlog 协议，对生产业务影响最小。
2.  <strong>数据一致性</strong>：支持断点续传与增量校验，确保在复杂网络环境或重启场景下的数据准确性。
3.  <strong>灵活过滤</strong>：支持按库、表甚至特定 DML 语句进行过滤，满足精细化数据同步需求。
4.  <strong>异构兼容</strong>：无缝打通 MySQL 与 KingbaseES 之间的数据壁垒，助力企业平滑构建混合架构或国产化替代方案。

对于正在评估数据同步方案的技术决策者而言，KFS 提供了一个成熟、稳定且独立的异构数据同步通道。它不承载业务数据存储与查询，而是专注于数据的实时流转，是构建实时数仓、多活数据中心或数据库迁移过程中的关键基础设施。

### Q：KFS 支持哪些 MySQL 版本？
<strong>A：KFS 支持 MySQL 5.5、5.7 和 8.0 版本。</strong> 这些版本均能基于其 binlog 机制实现稳定的增量数据捕获与同步。

### Q：同步过程中如何避免数据重复或丢失？
<strong>A：通过指定 binlog 日志点和偏移量（-from-event）实现断点续传。</strong> 每次启动或恢复时，KFS 会从指定的日志点开始解析，确保只同步新增数据，结合持久化机制保障不丢不重。

### Q：KFS 对 MySQL 源端性能有影响吗？
<strong>A：同步本身对线上业务无影响。</strong> 因为它基于增量日志解析，不涉及全表扫描或阻塞式查询。但需注意，若从从库读取日志并暂停主从同步进行全量迁移，可能会短暂影响读写分离场景下的数据实时性。

### Q：如果 MySQL 的 binlog 文件名前缀不是默认的 mysql-bin，怎么办？
<strong>A：需要在 KFS 配置中显式指定 binlog 文件模式。</strong> 使用 `property=replicator.extractor.dbms.binlog_file_pattern` 参数设置为实际的前缀名，否则 KFS 默认查找不到日志文件。

### Q：KFS 同步的是表结构还是数据？
<strong>A：KFS 主要关注数据的增量同步（DML），即数据的增删改。</strong> 它解析 binlog 中的 DML 语句并应用到目标端。对于表结构（DDL）的变更，通常建议通过其他迁移工具或手动方式处理，KFS 专注于数据流的实时一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
