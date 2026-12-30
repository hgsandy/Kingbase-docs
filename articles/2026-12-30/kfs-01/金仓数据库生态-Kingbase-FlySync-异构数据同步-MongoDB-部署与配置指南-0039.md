# 金仓数据库生态｜Kingbase FlySync 异构数据同步 MongoDB 部署与配置指南

![文章示意图](https://ewidget.top/media/f1b0dd3df5078867177322bf.png)

本文旨在指导已采购 <strong>电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师，完成从 MongoDB 到目标数据库的异构数据同步链路搭建。KFS 作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专门用于解决异构数据源间的实时同步、断点续传与数据校验问题。

<strong>适用环境</strong>：KFS 企业版 V5 或 V6 版本。根据官方支持矩阵，KFS 明确支持 MongoDB 作为数据源，但当前状态为 <strong>POC（概念验证）</strong> 阶段。这意味着在生产环境大规模使用前，必须进行充分的兼容性测试，并建议联系技术支持获取最新的兼容性列表与最佳实践指导。

## 1. 环境准备与前置检查

在开始部署 KFS 之前，确保源端 MongoDB 和目标端数据库环境满足基本连通性与权限要求。由于 MongoDB 同步涉及副本集配置与权限管理，前置检查至关重要。

### 1.1 源端 MongoDB 环境检查
1.  <strong>服务状态确认</strong>：确保 MongoDB 服务正常运行，且副本集（Replica Set）状态健康。
2.  <strong>权限验证</strong>：同步用户需具备读取 Oplog 或特定变更流（Change Stream）的权限。
    *   ⚠️ <strong>警告</strong>：请勿使用具有写权限的账户进行同步配置，遵循最小权限原则。
3.  <strong>网络连通性</strong>：确认 KFS 服务器能够访问 MongoDB 的监听端口（默认 27017 或自定义端口）。

### 1.2 目标端环境检查
1.  <strong>数据库实例</strong>：确保目标数据库实例可用，且已创建好对应的同步目标库。
2.  <strong>磁盘空间</strong>：确保目标库有足够的空间存储初始全量数据及后续增量数据。

## 2. KFS 安装与部署

KFS 的安装遵循标准命令行流程。请确保在安装用户 `$HOME` 目录下有写入权限。

### 2.1 安装步骤
1.  <strong>解压安装包</strong>：将 KFS 安装包解压至指定目录。
2.  <strong>配置 flysync.ini</strong>：在安装用户 `$HOME` 下编写 `flysync.ini` 配置文件。
    *   注意：KFS 没有 `KFS_HOME` 或 `RMI_PORT` 等环境变量，所有配置均在 `flysync.ini` 的 `[defaults]` 段中定义，由 `fspm install` 命令更新 profile-script。
3.  <strong>校验配置</strong>：执行整行命令 `fspm validate` 校验 `flysync.ini` 语法。
4.  <strong>安装服务</strong>：执行 `fspm install` 安装 KFS 服务。
5.  <strong>部署 License</strong>：将 `license.dat` 复制到 `install-directory` 目录下。
6.  <strong>启动服务</strong>：执行 `replicator start` 启动同步引擎。

### 2.2 验证安装
执行以下命令检查服务状态，确保所有关键服务状态为 `ONLINE`：
```bash
fsrepctl services
# 或检查特定服务状态
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若出现 `ERROR` 或 `OFFLINE`，请检查 `fsrepsvc.log` 日志文件。

## 3. 配置 MongoDB 同步链路

由于 KFS 对 MongoDB 的支持处于 POC 阶段，具体参数（如 CDC 模式、连接字符串格式）需参考 KFS 官方最新文档。以下提供<strong>通用配置框架</strong>，重点展示结构逻辑。

### 3.1 源端配置框架
在 `flysync.ini` 中定义 MongoDB 源端。需注意，KFS 通过 `datasource-type` 识别源库类型。

```ini
[mongodb_source]
role=master
# 源端连接信息，具体参数需参照官方 POC 文档
master=<MongoDB_IP>
members=<MongoDB_IP>
# 示例：指定数据源类型为 MongoDB
datasource-type=mongodb
# 注意：具体的连接参数、认证方式、Oplog 读取配置等，
# 请务必查阅 KFS 针对 MongoDB 的最新配置指南
# replication-host=<MongoDB_IP>
# replication-port=27017
# replication-user=sync_user
# replication-password=<password>
```

### 3.2 目标端配置框架
定义目标数据库的连接信息。

```ini
[target_db]
role=slave
# 指向源端 master 信息
master=<MongoDB_IP>
# 目标端连接信息
replication-host=<Target_DB_IP>
replication-port=<Target_DB_Port>
replication-user=sync_user
replication-password=<password>
datasource-type=<Target_DB_Type>
```

### 3.3 同步任务与过滤
通过 `property` 参数控制同步范围。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围由 `replicator.filter.replicate.do` 控制，请仔细核对以避免数据泄露或同步错误。

## 4. 验证测试与故障排查

配置完成后，需通过以下步骤验证同步链路的有效性。

### 4.1 连通性与状态验证
1.  <strong>启动同步任务</strong>：在 KFS 管控平台或通过 CLI 创建并启动同步任务。
2.  <strong>检查服务状态</strong>：
    ```bash
    fsrepctl wait -state ONLINE -limit 60
    ```
    <strong>预期结果</strong>：命令等待后返回成功，且 `fsrepctl services` 显示 `state: ONLINE`。

### 4.2 数据一致性验证
1.  <strong>源端插入测试数据</strong>：在 MongoDB 中插入一条测试记录。
2.  <strong>观察目标端</strong>：等待片刻（根据网络和处理能力，通常秒级），查询目标库对应表。
3.  <strong>日志检查</strong>：查看 `replicator-user.log`，确认是否有数据拉取和写入日志。
    *   <strong>预期结果</strong>：目标端应出现新插入的记录，且日志中无 `ERROR` 级别报错。

### 4.3 常见问题排查 (FAQ)

### Q：KFS 目前对 MongoDB 的支持程度如何？
A：根据官方支持矩阵，KFS 企业版 V5 和 V6 版本支持 MongoDB 作为数据源，但当前状态为 <strong>POC（概念验证）</strong>。建议在生产环境使用前充分测试并联系技术支持获取最新兼容性列表。

### Q：同步 MongoDB 数据需要哪些特殊权限？
A：由于缺乏具体 CDC 实现细节，通常需要同步用户具备读取 MongoDB Oplog 或特定变更流的权限。请务必查阅 KFS 官方文档中关于 MongoDB 源端权限的具体要求，并确保用户具有足够的读取权限。

### Q：如何验证 KFS 与 MongoDB 之间的同步链路是否正常？
A：建议执行以下步骤：1. 确认 KFS 服务状态正常；2. 检查 KFS 日志中是否有连接 MongoDB 的成功记录；3. 在源端 MongoDB 插入测试数据，观察目标端是否及时出现；4. 检查同步任务状态是否为“Running”且无报错。

### Q：如果遇到同步延迟高的问题，该如何排查？
A：请检查：1. 网络带宽和延迟；2. MongoDB 源端的负载情况；3. 目标端的写入性能；4. KFS 配置中的批处理大小和并发线程数。由于缺乏具体性能指标证据，建议调整参数并监控日志中的处理耗时。

### Q：KFS 同步 MongoDB 时，是否支持 DDL 变更同步？
A：当前证据未明确说明是否支持 DDL 同步。鉴于状态为 POC，建议先测试 DDL 操作的影响。如需 DDL 支持，请务必咨询技术支持或查阅最新版的 KFS 功能矩阵。

## 5. 最佳实践建议

为确保 MongoDB 同步链路的稳定运行，建议遵循以下最佳实践：

💡 <strong>建议</strong>：<strong>权限最小化原则配置源端用户</strong>。
仅授予同步账户读取 Oplog 或变更流的必要权限，避免使用 root 或 admin 账户，以降低安全风险。

💡 <strong>建议</strong>：<strong>配置监控与告警</strong>。
利用 KFS 管控平台监控同步延迟（`appliedLatency`）和数据量增长（`appliedLastSeqno`）。由于 MongoDB 同步涉及副本集切换等复杂场景，建议配置延迟阈值告警，以便及时发现同步中断或延迟过高的问题。

💡 <strong>建议</strong>：<strong>重视断点续传配置</strong>。
在 `flysync.ini` 中合理设置 `repl_auto_recovery_max_attempts`、`repl_auto_recovery_delay_interval` 和 `repl_auto_recovery_reset_interval` 等恢复参数，确保在网络抖动或源端短暂不可用时，同步任务能自动恢复，减少人工干预成本。具体参数默认值可参考 KFS 官方文档，示例值需标注为“示例”。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
