# 金仓数据库生态｜Kingbase FlySync 源端配置指南：参数调整与 flysync.ini 实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/31e2d9ea-eaff-4a21-a018-c0403e80d96a.webp)

本文档面向已采购电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的 DBA 和运维工程师，提供从源端数据库参数调整到 KFS 核心配置文件 `flysync.ini` 的完整实操指南。KFS 作为独立于数据库运行的数据同步软件，支持多种主流关系型数据库及数据源作为源端。配置过程分为两步：首先确保源端数据库开启必要的日志模式并创建同步用户，其次在 KFS 安装目录下编写 `flysync.ini` 文件，定义角色、端口及过滤规则。本文重点讲解 `flysync.ini` 中 `rmi-port`、`kufl-port`、`role` 及过滤参数的配置逻辑，并涵盖异构同步时的特殊处理及 HA 部署下的端口规范。

## 1. 操作目标与环境准备

### 1.1 配置目标与适用范围
本次操作的目标是完成 KFS 源端节点的基础配置，使其能够正确连接并捕获源端数据库的变更数据。KFS 支持的源端类型包括 KingbaseES V7 单机版、PostgreSQL、MariaDB 以及 MySQL 等多种主流数据库及数据源。在开始配置前，请确认源端数据库版本符合 KFS 兼容性列表要求，且网络互通性正常。

### 1.2 源端数据库前置检查清单
在修改 KFS 配置之前，必须完成源端数据库层面的前置准备。由于不同数据库引擎的日志机制差异较大，具体参数调整需参考各数据源的相关配置章节。通用检查项包括：
- <strong>日志模式确认</strong>：确保源端数据库已开启 WAL 日志（KingbaseES/PostgreSQL）或 Binlog 日志（MySQL/MariaDB），这是 KFS 捕获数据变更的基础。
- <strong>同步用户创建</strong>：创建一个具有只读权限的专用同步用户，赋予其读取日志或二进制日志的权限。
- <strong>网络连通性</strong>：确保 KFS 安装主机能够访问源端数据库的监听端口以及 KFS 服务所需的通信端口。

## 2. 源端数据库参数调整（通用框架）

### 2.1 KingbaseES V7 源端关键参数
对于 KingbaseES V7 作为源端的场景，需重点关注 WAL 归档配置。核心原则是确保归档日志可被外部进程读取。具体 SQL 命令需依据实际环境调整，建议参考官方技术资料确认具体版本的参数兼容性。

### 2.2 PostgreSQL 源端关键参数
PostgreSQL 源端需配置 `postgresql.conf` 中的 WAL 相关参数，如 `wal_level` 设置为 `replica` 或 `logical`，并确保护理进程（wal sender）允许 KFS 同步用户连接。具体参数值建议参考 PostgreSQL 官方文档，以匹配当前 PG 版本的最佳实践。

### 2.3 MySQL/MariaDB 源端关键参数
MySQL 和 MariaDB 源端需开启 Binlog，并设置 `binlog_format` 为 `ROW` 模式，以确保数据变更的精确捕获。同时，需配置 `server-id` 并确保其全局唯一。这些基础参数的调整是 KFS 正常工作的先决条件，具体语法请参考 MySQL 官方文档。

### 2.4 同步用户权限要求
无论源端为何种数据库，同步用户必须具备读取数据字典和日志文件的权限。在 KFS 配置中，我们将通过 `replication-user` 和 `replication-password` 指定该用户。请勿使用具有写权限或管理权限的高权账户，遵循最小权限原则以降低安全风险。

## 3. KFS 源端核心配置 (`flysync.ini`)

KFS 的配置集中在安装目录下的 `flysync.ini` 文件中。以下配置基于标准命令行形态，适用于 KFS 环境。

### 3.1 基础通信参数配置
在 `[defaults]` 段中，必须正确配置 RMI 端口和安装目录。RMI 端口用于服务间的远程调用，默认值为 <strong>11000</strong>。
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```
⚠️ <strong>注意</strong>：请勿随意修改 `install-directory`，除非你已同步更新所有相关路径。确保该端口未被其他服务占用。

### 3.2 角色定义与服务端口
在源端配置段（如 `[mysql_master]` 或 `[kes_master]` 作为源时），必须指定 `role=master`。这是 KFS 识别源端角色的关键参数。同时，需配置 KUFL 端口，默认值为 <strong>3112</strong>，用于 KFS 内部服务通信。
```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
```
在 HA 部署场景中，节点标识 `nodeId` 的格式通常为 `IP:8081::优先级`，其中 <strong>8081</strong> 为 HA 场景下的示例端口，需确保该端口在防火墙中开放。

### 3.3 数据过滤与同步范围配置
通过 `svc-extractor-filters` 和 `property` 参数控制同步范围。
- `svc-extractor-filters=replicate`：启用基于对象名称的过滤器。
- `property=replicator.filter.replicate.do=flysync.*`：指定需要同步的模式和表，例如同步 `flysync` 模式下的所有对象。
- `property=replicator.filter.replicate.ignore`：指定忽略同步的对象。

<strong>建议</strong>：在生产环境中，务必明确指定 `do` 列表，避免同步全库导致不必要的网络负载。

### 3.4 异构同步特殊参数处理
当源端为 MySQL 且目标端为非 MySQL 数据库时，为避免字符串解析乱码，必须开启异构同步支持。
```ini
enable-heterogeneous-master=true
```
此外，对于 MySQL 源端，还需配置 `serverId` 以确保唯一性：
```ini
property=replicator.extractor.dbms.serverId=1001
```
此参数对于避免 MySQL 主从冲突至关重要，<strong>务必保证全局唯一</strong>。

## 4. 验证与测试

### 4.1 服务启动验证
完成 `flysync.ini` 配置后，执行 `fspm validate` 校验配置文件语法。校验通过后，执行 `fspm install` 安装服务，并将 `license.dat` 复制到安装目录。最后启动复制服务：
```bash
replicator start
```
启动后，使用以下命令检查服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：应看到服务状态显示为 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log` 排查原因。

### 4.2 链路连通性测试
使用 `fsrepctl wait` 命令等待服务进入稳定状态：
```bash
fsrepctl wait -state ONLINE -limit 60
```
执行后应看到服务在 60 秒内进入 `ONLINE` 状态。同时，观察 `appliedLastSeqno` 是否持续增长，以及 `appliedLatency` 是否保持在合理范围，这标志着源端数据捕获链路已正常连通。

## 5. 常见问题 (FAQ)

### Q：KFS 源端配置的 `flysync.ini` 中，默认的 RMI 端口和 KUFL 端口分别是多少？
A：默认 `rmi-port` 为 <strong>11000</strong>，`kufl-port` 为 <strong>3112</strong>。若使用 HA 部署，需注意 `nodeId` 中可能涉及 <strong>8081</strong> 端口，该端口为 HA 场景下的示例端口，非管控平台默认端口（管控平台默认 8089）。

### Q：在 `flysync.ini` 中，如何指定源端角色并配置需要同步的表？
A：在源端配置段设置 `role=master`。使用 `property=replicator.filter.replicate.do=模式名.表名`（如 `test1.*`）指定同步范围，使用 `property=replicator.filter.replicate.ignore` 指定忽略对象。

### Q：当源端为 MySQL 且目标端为其他数据库时，出现字符串乱码如何解决？
A：在源端配置段中添加 `enable-heterogeneous-master=true` 参数。此参数专门用于解决异构同步时的字符集解析问题，避免乱码。

### Q：如果源端数据库端口被占用，或者需要修改默认端口，应该如何操作？
A：修改 `flysync.ini` 中的 `rmi-port` 和 `kufl-port` 为可用端口。同时，确保源端数据库防火墙允许 KFS 主机访问新的数据库端口，且 KFS 主机防火墙允许访问新的 RMI/KUFL 端口。

### Q：在 KFS-HA 部署模式下，源端配置的 `nodeId` 格式有什么特殊要求？
A：HA 场景下，`nodeId` 格式通常为 `IP:8081::优先级`。需注意，HA 至少需要 2 台机器加 1 个虚拟节点，虚拟节点的端口应写为 <strong>-1</strong>（如 `DB_HOST:-1::0`），仅参与仲裁不承载同步。

## 6. 最佳实践

### 6.1 配置备份与版本管理
每次修改 `flysync.ini` 前，建议复制一份作为备份（如 `flysync.ini.bak`）。KFS 配置与数据库版本紧密相关，<strong>务必记录当前 KFS 版本及源端数据库版本</strong>，以便在升级或故障恢复时快速回滚。

### 6.2 监控与日志排查建议
日常运维中，重点监控 `fsrepsvc.log` 和 `replicator-user.log`。若发现同步延迟增加，首先检查 `appliedLatency` 指标。若服务状态频繁切换，检查 HA 集群的节点在线数量，<strong>未达到半数节点在线时 HA 不会选主</strong>，这是正常的保护机制，无需过度干预。具体兼容性建议参考官方技术资料。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
