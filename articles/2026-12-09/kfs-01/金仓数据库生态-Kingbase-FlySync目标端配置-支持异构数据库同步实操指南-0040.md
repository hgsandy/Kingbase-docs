# 金仓数据库生态｜Kingbase FlySync目标端配置：支持异构数据库同步实操指南

本指南旨在帮助运维工程师完成电科金仓异构数据同步软件Kingbase FlySync（简称KFS）目标端的配置工作。通过本手册，您可以快速掌握如何配置KFS以连接Oracle、PostgreSQL、MySQL等多种异构数据库，并解决异构同步中常见的DDL语法兼容及同步范围控制问题。

## 1. 操作目标

### 1.1 适用场景与目标

本操作适用于需要将源端数据实时同步至多种异构数据库环境的场景。<strong>核心目标是配置KFS目标端连接参数，确保数据链路畅通，并针对异构数据库的特性处理DDL同步限制与数据过滤需求。</strong>

适用环境包括已安装KFS服务端的Linux服务器，以及待作为目标端的各类关系型数据库实例。操作前请确保目标数据库实例已启动，且具备用于同步的专用账号权限。

## 2. 环境准备

### 2.1 目标数据库前置要求

在配置KFS前，需确保目标数据库满足基础运行条件。
- <strong>账号权限</strong>：创建专用的同步账号（如 `sync_user`），赋予其目标库的读写权限。若涉及DDL同步，需额外赋予结构修改权限。
- <strong>字符集</strong>：建议目标端与源端字符集保持一致，以避免乱码。
- <strong>版本兼容性</strong>：KFS支持多种主流关系型数据库、开源数据库及云数据库作为目标端。具体版本兼容性建议向厂商确认。

### 2.2 网络与端口检查

确保KFS服务端与目标数据库之间的网络连通性。
- <strong>防火墙策略</strong>：开放目标数据库的服务端口（如MySQL的3306、KingbaseES的54321等）以及KFS内部通信端口。
- <strong>连通性测试</strong>：使用 `telnet` 或 `nc` 命令测试KFS服务器到目标数据库IP和端口的连通性。

## 3. 目标端连接配置实操

### 3.1 通用配置结构说明

KFS的目标端配置主要通过 `flysync.ini` 文件完成。每个目标端实例对应一个配置段（如 `[kes_slave]` 或 `[mysql_slave]`）。关键配置项包括角色定义、主库连接信息、同步账号及数据源类型。

### 3.2 异构目标端特定配置示例

#### 3.2.1 Oracle系列（单机/ADG/DG/RAC/RAC One Node）

Oracle系列数据库作为目标端时，连接IP的选择至关重要。
- <strong>单机/ADG/DG</strong>：连接IP必须填写<strong>主机IP</strong>。ADG环境需确保物理备库处于同步状态。
- <strong>RAC</strong>：连接IP必须填写<strong>Scan IP</strong>，并在配置中启用集群相关参数。
- <strong>RAC One Node</strong>：连接IP填写<strong>Scan IP</strong>，无需配置复杂的集群参数。

⚠️ <strong>警告</strong>：RAC配置错误可能导致同步中断或主备切换失败。

#### 3.2.2 PostgreSQL与KingbaseES V7

PostgreSQL和KingbaseES V7作为目标端时，配置相对标准。
- <strong>连接方式</strong>：使用标准的TCP/IP连接。
- <strong>驱动类型</strong>：在 `datasource-type` 中指定为 `kingbase` 或 `postgresql`。
- <strong>账号要求</strong>：同步账号需具备 `CONNECT` 和 `CREATE` 权限，以便创建同步所需的中间表或日志表。

#### 3.2.3 MySQL与MariaDB

MySQL和MariaDB的配置与PostgreSQL类似，但需注意字符集设置。
- <strong>连接配置</strong>：指定 `replication-host` 和 `replication-port`。
- <strong>特殊注意</strong>：若源端为Oracle，同步至MySQL时，需特别注意日期格式和自增主键的处理。

## 4. 同步范围与DDL处理配置

### 4.1 指定同步范围（DML过滤）

默认情况下，KFS会解析所有表对象的DML语句。若需缩小同步范围，可通过参数指定。
- <strong>参数</strong>：`property=replicator.filter.replicate.do`
- <strong>示例</strong>：`property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
svc-extractor-filters=replicate

### 4.2 异构DDL同步限制与异常处理

KFS在异构数据库间同步DDL时存在限制，默认不支持直接同步。
- <strong>开启DDL同步</strong>：需在目标端配置 `ddlSupport` 过滤器。
- <strong>异常处理</strong>：若因DDL语法不兼容导致目标端执行失败，同步服务会暂停。
- <strong>恢复步骤</strong>：
  1. 在目标端手动执行转换后的DDL语句。
  2. 执行命令 `fsrepctl online -skip-seqno <seqno>` 跳过出错的序列号。
  3. 同步服务将自动恢复。

⚠️ <strong>警告</strong>：异构DDL同步为临时功能，<strong>业务处理完成后必须关闭此功能</strong>，以避免潜在的语法错误影响生产稳定性。

## 5. 验证测试

### 5.1 链路连通性验证

配置完成后，需验证KFS服务状态。
- <strong>命令</strong>：`fsrepctl services` 或 `fsrepctl -service <服务名> status`
- <strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `flysync.ini` 配置及网络连接。

### 5.2 数据同步验证

- <strong>操作</strong>：在源端插入测试数据。
- <strong>验证</strong>：在目标端查询对应表，确认数据已实时同步。
- <strong>监控</strong>：观察 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在正常范围内。

## 6. 常见问题

### Q：KFS支持哪些异构数据库作为目标端？
A：KFS支持多种异构数据库作为目标端，包括Oracle（单机、ADG、DG、RAC、RAC One Node）、PostgreSQL（单机）、KingbaseES V7（单机）、MariaDB（单机）和MySQL（单机）等。

### Q：配置Oracle RAC作为目标端时，连接IP应该填什么？
A：配置Oracle RAC作为目标端时，连接IP必须填写<strong>Scan IP</strong>，并在配置中启用集群相关参数。

### Q：异构同步时遇到DDL语法错误导致同步中断，如何快速恢复？
A：首先需在目标端手动执行转换后的DDL语句以修复结构问题，然后执行命令 `fsrepctl online -skip-seqno <出错的seqno>` 跳过错误序列号，同步服务即可恢复。

### Q：如何配置KFS只同步特定数据库下的表，而不同步其他表？
A：通过配置参数 `property=replicator.filter.replicate.do` 指定同步范围。例如，设置为 `flysync.*` 可仅同步 `flysync` 库下的所有表。

### Q：异构DDL同步功能开启后，业务稳定后是否需要关闭？
A：<strong>是的</strong>。异构DDL同步为临时功能，业务处理完成后必须关闭此功能，以避免潜在的语法错误影响生产稳定性。

## 7. 最佳实践

💡 <strong>建议</strong>：在生产环境中，<strong>建议通过 `property=replicator.filter.replicate.do` 精确控制同步范围</strong>，避免全量同步带来的性能损耗和数据安全风险。同时，<strong>异构DDL同步功能应在业务稳定后及时关闭</strong>，以确保同步链路的长期稳定性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
