# 金仓数据库生态｜Kingbase FlySync反向隔离配置：同步范围实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导运维工程师在异构数据同步场景中，通过配置<strong>同步范围过滤</strong>实现数据的精准捕获。在电科金仓异构数据同步软件Kingbase FlySync（简称KFS）中，所谓的“反向隔离”并非独立的网络隔离模块，而是指通过配置参数显式指定需要同步的数据库对象范围，从而实现对非目标数据的逻辑隔离。本指南基于 HA 部署环境，详细说明如何配置 `replicator.filter.replicate.do` 参数，确保仅同步指定库表（如 `flysync.*`），同时保障 HA 集群内部通信（默认端口 8081）的稳定性。

## 1. 操作目标与适用环境

本操作的核心目标是<strong>实现 KFS 对特定数据库对象的精准同步，从而“隔离”无关数据</strong>。通过配置同步范围过滤，您可以避免全量同步带来的性能损耗和数据冗余。

<strong>适用环境：</strong>
- 已安装并启动 KFS 服务的 Linux 环境。
- 源端与目标端数据库网络连通。
- KFS 处于 HA（高可用）部署模式，需关注集群内部通信端口配置。

## 2. 环境准备与前置检查

在修改同步配置前，必须确保基础环境就绪，特别是 HA 集群的端口占用情况。

1.  <strong>检查 HA 集群端口占用</strong>
    KFS 在 HA 部署场景下，其内部通信（如节点间心跳、元数据同步）默认使用端口 <strong>8081</strong>。请确保该端口未被其他进程占用，否则会导致集群组建失败。
    ```bash
    # 检查端口 8081 占用情况
    netstat -tlnp | grep 8081
    ```
    <strong>预期结果</strong>：若端口空闲，则无输出；若被占用，需先释放端口或修改 HA 配置中的端口号。

2.  <strong>确认源端表结构</strong>
    确保源数据库中需要同步的表（例如 `flysync` 库下的表）已创建且结构稳定。KFS 仅捕获 DML（增删改）变更，不自动创建目标端对象。

## 3. 安装部署（HA 场景特别说明）

在 HA 模式下，节点间的通信配置是同步任务正常运行的基础。请确保 `flysync.ini` 中的 HA 相关参数配置正确。

<strong>步骤 1：配置 HA 节点 ID 与端口</strong>
在 `flysync.ini` 中，HA 集群节点通过 `nodeId` 指定通信地址和端口。
```ini
[defaults]
# 示例：目标端本地集群节点配置
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 示例：源端主集群节点配置
repl_ha_master_cluster_node_id=DB_HOST:8081::100
```
<strong>预期结果</strong>：节点间能正常建立连接，无端口冲突报错。

<strong>步骤 2：验证 HA 服务状态</strong>
使用 `fspm` 工具验证配置并启动服务。
```bash
# 验证配置文件语法
fspm validate

# 安装/更新配置
fspm install

# 启动 replicator 服务
replicator start
```
<strong>验证方法</strong>：执行 `fsrepctl services`，观察输出中各服务的 `state` 字段应为 `ONLINE`。

## 4. 配置步骤：同步范围（反向隔离）实操

这是实现“反向隔离”的核心步骤。通过修改 `flysync.ini` 中的属性参数，指定需要同步的库表模式。

<strong>步骤 1：定位配置文件</strong>
编辑 KFS 安装目录下的 `flysync.ini` 文件。

<strong>步骤 2：配置同步范围参数</strong>
在对应的数据源配置段（如 `[mysql_master]` 或 `[kes_slave]`）中，添加或修改以下参数：
```ini
[mysql_master]
# ... 其他配置 ...

# 关键参数：指定同步范围
# flysync.* 表示同步 flysync 库下的所有表
# 若需同步多个库，可写为 flysync.*,test_db.*
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
⚠️ <strong>警告</strong>：若未配置 `property=replicator.filter.replicate.do` 参数，KFS 默认会解析并同步<strong>所有表对象</strong>的 DML 数据。在生产环境中，这可能导致非业务表的数据被无意同步，增加网络带宽和存储开销。

<strong>步骤 3：应用配置</strong>
保存文件后，需重启 KFS 服务以加载新配置。
```bash
# 重启 replicator 服务使配置生效
replicator stop
replicator start
```
<strong>预期结果</strong>：服务重启无报错，日志中显示加载了新的过滤规则。

## 5. 验证测试

配置完成后，必须通过实际数据插入操作验证“反向隔离”是否生效。

<strong>测试用例 1：确认同步范围过滤生效</strong>
1.  在源端数据库的 `flysync` 库中插入一条测试数据。
2.  在源端数据库的<strong>其他库</strong>（如 `test_db`）中插入一条测试数据。
3.  观察目标端数据库。

<strong>预期结果</strong>：目标端仅出现 `flysync` 库中的测试数据，`test_db` 中的数据<strong>未出现</strong>。这证明过滤规则已生效，实现了非目标数据的隔离。

<strong>测试用例 2：确认 HA 内部通信正常</strong>
在同步数据的同时，监控 HA 节点间的通信。
```bash
# 监控端口 8081 的流量或连接状态
watch -n 1 'netstat -an | grep 8081'
```
<strong>预期结果</strong>：端口 8081 上有持续的心跳和数据包交互，且同步任务状态保持 `ONLINE`。

## 6. 常见问题

### Q：配置了过滤参数后，部分表仍未同步？
A：请检查 `property=replicator.filter.replicate.do` 的值是否准确匹配了库名和表名模式。KFS 的过滤语法通常基于库名/模式名。如果表名包含特殊字符，可能需要使用转义或确认通配符 `*` 是否被正确解析。此外，确认该表在源端确实发生了 DML 变更。

### Q：HA 模式下，端口 8081 被占用如何处理？
A：KFS HA 内部通信默认使用 8081 端口。若被占用，需在 `flysync.ini` 的 `[defaults]` 段中修改 `repl_ha_local_cluster_node_id` 和 `repl_ha_master_cluster_node_id` 中的端口号为其他空闲端口（如 8082），并确保所有集群节点配置一致。

### Q：`replicator.filter.replicate.do` 支持通配符的具体语法是什么？
A：该参数通常支持标准通配符 `*` 来匹配所有对象。例如 `flysync.*` 表示 `flysync` 库下的所有表。具体语法细节建议参考官方技术资料，并在测试环境验证。

### Q：修改同步范围配置后，需要重启所有节点吗？
A：是的。修改核心属性配置后，通常需要重启 KFS 服务（`replicator`）才能使新配置生效。在 HA 集群中，建议按顺序重启节点以避免服务中断。

## 7. 最佳实践

💡 <strong>建议在生产环境使用前，先在测试环境验证过滤规则的正则表达式或通配符语法。</strong> 错误的过滤规则可能导致数据丢失或同步失败，测试环境是验证 `property=replicator.filter.replicate.do` 语法的最佳场所。

💡 <strong>建议定期审查同步范围配置。</strong> 随着业务扩展，新的表可能不断产生。定期审查 `flysync.*` 等配置，确保其覆盖了新增的业务表，同时避免将不需要的测试表纳入同步范围。

💡 <strong>建议监控 KFS 资源占用。</strong> 虽然同步过滤减少了数据量，但 KFS 仍需解析源端日志。确保源端数据库性能足以支撑 KFS 的实时解析需求，避免对源端业务造成瓶颈。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
