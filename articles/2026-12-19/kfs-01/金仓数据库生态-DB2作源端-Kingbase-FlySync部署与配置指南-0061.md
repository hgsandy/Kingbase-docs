# 金仓数据库生态｜DB2作源端：Kingbase FlySync部署与配置指南

本文档旨在指导运维工程师将 DB2 数据库配置为电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的源端，实现变更数据捕获（CDC）与实时同步。操作环境要求 DB2 数据库服务正常运行，且 KFS 服务端已完成解压部署。

## 操作目标

核心目标是通过调整 DB2 数据库参数、开启表级 CDC 属性，并在 KFS 中配置正确的连接信息与同步范围，建立从 DB2 到目标库的稳定同步链路。

## 前置检查

在开始配置前，请确认以下环境条件已满足：
- <strong>系统兼容性</strong>：确认操作系统与 KFS 版本兼容。
- <strong>数据库状态</strong>：DB2 实例运行正常，网络可达。
- <strong>权限准备</strong>：具备 DB2 数据库管理员（DBA）权限，或具备非 DBA 权限但需配合特定命令执行。
- <strong>KFS 就绪</strong>：KFS 安装包已解压，安装用户拥有执行权限。

## 步骤 1：DB2 数据库参数调整

DB2 作为源端支持 CDC 功能，需确保数据库日志模式已正确配置以捕获变更。具体参数调整需参考 DB2 官方 CDC 文档，通常涉及日志保留策略等设置。

<strong>验证方法</strong>：检查数据库日志模式状态，确保日志记录功能正常开启。

## 步骤 2：开启表级 CDC 属性

KFS 通过读取数据库变更日志来捕获数据变化，因此必须对需要同步的表开启 `DATA CAPTURE CHANGES` 属性。

执行以下 SQL 语句，将指定模式下的表设置为捕获变更状态：

```sql
ALTER TABLE "模式名"."表名" DATA CAPTURE CHANGES;
```

<strong>预期结果</strong>：表属性更改成功，系统支持对该表的变更捕获。
<strong>验证方法</strong>：查询 DB2 系统目录视图，确认 `DATA CAPTURE` 状态显示为已开启。

## 步骤 3：配置 CDC 脚本参数

KFS 在解压目录下提供了 DB2 专用的 CDC 配置脚本。需根据用户权限类型调整 `setupCDC.conf` 中的关键参数。

文件路径位于：`{KFS解压目录}/flysync-replicator/extractors/db2-cdc/setupCDC.conf`

<strong>关键配置差异</strong>：
- <strong>DBA 权限用户</strong>：通常可设置自动配置参数为允许自动执行的状态。
- <strong>非 DBA 权限用户</strong>：需特别注意权限限制。若权限不足，<strong>必须</strong>将 `auto_setup` 设置为 `false` 或相应禁用值，并手动配合 `asnccmd` 命令执行相关 CDC 初始化操作，以避免因权限不足导致的配置失败。

此外，需在 `flysync.tables` 文件中明确定义需要同步的表对象列表。

## 步骤 4：配置 KFS 主配置文件

在 `flysync.ini` 中定义源端角色、网络端口及数据库连接信息。这是建立同步链路的核心配置。

<strong>1. 公共参数配置</strong>
在 `[defaults]` 段落下，确保以下基础参数正确：
- `user`：KFS 安装用户。
- `install-directory`：KFS 安装路径。
- `profile-script`：环境变量文件路径。
- `rmi-port`：RMI 端口，默认值为 <strong>11000</strong>。

<strong>2. 源端服务配置</strong>
在源端服务段（角色为 `master`）中，配置以下关键信息：

```ini
[db2_source]
role=master
master=<DB2_IP>
members=<DB2_IP>
kufl-port=3112
replication-host=<DB2_IP>
replication-port=<DB2_PORT>
replication-user=<sync_user>
replication-password=<password>
datasource-type=db2
```

- `kufl-port`：KUFL 端口，默认值为 <strong>3112</strong>。
- `datasource-type`：指定数据源类型为 `db2`。
- `replication-*`：填写 DB2 的实际 IP、端口及同步用户密码。

<strong>3. 同步范围控制</strong>
通过 `property` 参数指定同步范围，避免全库同步带来的性能压力。例如：

```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

此配置表示仅同步 `flysync` 库下的所有表对象 DML。默认情况下 KFS 可能解析所有表对象，建议通过此参数进行精确过滤。

<strong>验证方法</strong>：配置完成后，执行语法预检，确保无格式错误。

## 步骤 5：更新配置并重启服务

配置修改后，必须通知 KFS 服务重新加载配置并重启，以确保新设置生效。

1. 执行更新命令：
   ```bash
   fspm update
   ```
   该命令用于校验并应用 `flysync.ini` 中的变更。

2. 重启 KFS 服务：
   执行标准的 KFS 服务重启流程，确保提取器和复制器进程重新启动。

<strong>预期结果</strong>：服务重启后，源端连接正常，CDC 进程启动。

## 步骤 6：链路状态检查

服务启动后，需验证同步链路是否已建立并正常运行。

1. <strong>检查日志</strong>：查看 KFS 日志文件（如 `fsrepsvc.log` 等），确认无连接拒绝或权限错误日志。
2. <strong>检查状态</strong>：使用状态检查命令确认服务状态。
   ```bash
   fsrepctl services
   ```
   或针对特定服务：
   ```bash
   fsrepctl -service <服务名> status
   ```
   <strong>预期结果</strong>：输出中应显示 `state: ONLINE`，且 `appliedLastSeqno` 数值随时间增长，`appliedLatency` 保持在合理范围。

3. <strong>数据同步验证</strong>：
   在 DB2 源端执行插入或更新测试数据，观察目标端是否实时同步。

## 常见问题

### Q：非 DBA 用户配置 CDC 时报权限错误？
A：检查 `setupCDC.conf` 中 `auto_setup` 的设置。非 DBA 用户通常需将其设置为 `false`，并手动使用 `asnccmd` 命令执行 CDC 相关的初始化操作，以规避权限不足的问题。

### Q：同步链路无法建立，提示连接拒绝？
A：首先检查 `flysync.ini` 中的 `replication-host` 和 `replication-port` 是否与 DB2 实际地址一致。其次，确认防火墙是否放行了 RMI 端口（默认 <strong>11000</strong>）和 KUFL 端口（默认 <strong>3112</strong>）。

### Q：目标端未收到数据？
A：重点检查 `property=replicator.filter.replicate.do` 配置是否与实际需要同步的 Schema 和表名匹配。同时确认 `flysync.tables` 文件中是否包含了目标表。

### Q：DB2 表未开启 CDC 导致同步失败？
A：确认已对需要同步的表执行了 `ALTER TABLE ... DATA CAPTURE CHANGES` 命令。未开启此属性的表，KFS 无法捕获其变更数据。

### Q：如何精确控制同步的数据表范围？
A：通过修改 `flysync.ini` 中的 `property=replicator.filter.replicate.do` 参数。例如，设置为 `schema_name.table_name` 可精确同步指定表，避免使用通配符同步全库，从而减少性能开销。

## 最佳实践

- <strong>权限最小化原则</strong>：若非 DBA 用户，建议通过 `asnccmd` 等专用工具执行 CDC 相关操作，避免直接使用高权限账号进行日常同步配置，降低安全风险。
- <strong>同步范围精细化</strong>：不要使用宽泛的通配符同步全库。应通过 `replicate.do` 精确指定需要同步的 Schema 和表，这不仅有助于提升同步性能，也能减少不必要的网络传输。
- <strong>配置备份</strong>：在修改 `flysync.ini` 和 CDC 配置文件前，务必备份原文件。一旦配置错误导致服务异常，可快速回滚至已知可用状态。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
