# 金仓数据库生态｜Kingbase FlySync增量同步实操：配置与参数调优指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7af55155-3c5c-4554-b380-b12847127b0e.webp)

本文档旨在指导 DBA 和运维工程师完成<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>增量同步链路的配置与验证。适用场景为多种主流数据库间的实时增量同步及数据迁移后的持续同步。KFS 在存量数据搬迁完成后，会持续对源端数据库解析采集，识别不断产生的增量变化数据，并在目标端进行数据加载。

## 1. 环境准备

在进行增量同步配置前，必须确保源端数据库处于正确的归档模式，并确保证据中提到的 <strong>[Kingbase xlogical 日志](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)</strong> 可用。KFS 支持基于 Kingbase xlogical 形式的数据同步，通过解析 Kingbase 的 xlogical 日志来进行数据的增量解析。

<strong>前置检查清单：</strong>
1. 确认源端 Kingbase 数据库已开启归档模式。
2. 确认 xlogical 日志文件生成正常，且路径对 KFS 安装用户可读。
3. 确保网络连通性，特别是源端与 KFS 组件之间关于 KUFL 传输的端口通畅。

> 💡 建议：在正式开启增量同步前，先执行一次全量数据搬迁。全量搬迁是增量同步的基础，确保初始状态一致。

## 2. 安装部署

KFS 的安装需确保 KUFL 存储路径及权限正确，因为 KFS 通过内部统一格式的加密跟踪文件 (KUFL) 进行数据信息端到端的传输。

<strong>步骤 1：解压与初始化</strong>
使用 `fspm validate` 校验 `flysync.ini`，随后执行 `fspm install` 安装组件。

<strong>步骤 2：启动服务</strong>
复制 license.dat 到安装目录后，执行 `replicator start` 启动服务。

<strong>预期结果：</strong>
服务进程正常启动，无报错信息。

<strong>验证方法：</strong>
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

> ⚠️ 警告：请勿使用非官方的启动脚本（如 start.sh）或随意设置环境变量（如 KFS_HOME），KFS 配置应写在 `flysync.ini` 的 [defaults] 中，由 `fspm install` 自动更新 profile-script。

## 3. 配置步骤：增量同步核心参数

增量同步的核心在于配置源端解析机制及同步范围。KFS 企业版具备具体的增量同步性能指标，<strong>最小数据同步延迟为 50ms</strong>，极限同步性能为单个数据源日增归档量 ≤ 5TB。

<strong>步骤 1：配置源端 Extract</strong>
在 `flysync.ini` 的源端服务段（如 `[mysql_master]` 或 Kingbase 源端段），确保启用了对应数据源的解析。虽然配置示例中使用了 MySQL 源端，但原理相同，需确保 `datasource-type` 与源端类型一致，并正确配置 `replication-host` 等连接信息。

<strong>步骤 2：控制同步范围</strong>
使用 `property=replicator.filter.replicate.do` 参数用于指定同步的范围。默认情况下，KFS 解析所有表对象的 DML 语句。若需仅同步特定表，需在此参数中指定表对象进行解析或过滤。

```ini
[mysql_master]
# ... 其他配置
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 若需过滤特定表，可调整为：
# property=replicator.filter.replicate.do=flysync.tableA,flysync.tableB
```

<strong>步骤 3：KUFL 传输配置</strong>
确保 `kufl-port` 配置正确，这是 KFS 内部加密跟踪文件传输的关键端口。在 HA 集群模式下，还需配置 `repl_ha_local_cluster_*` 相关参数，确保源端与目标端集群成员列表一致。

<strong>预期结果：</strong>
KFS 能够识别源端产生的增量日志，并通过 KUFL 文件传输至目标端。

<strong>验证方法：</strong>
观察日志文件 `fsrepsvc.log` 或 `replicator-user.log`，确认有 KUFL 文件生成及传输记录。

## 4. 验证测试

验证增量同步链路是否正常，需从链路连通性、数据捕获及延迟三个维度进行测试。

<strong>步骤 1：链路连通性验证</strong>
确保源端数据库与 KFS 组件之间的网络及端口（如 KUFL 端口、RMI 端口 11000/11001）通畅。

<strong>步骤 2：增量数据捕获验证</strong>
在源端插入测试数据，观察目标端是否实时出现相同数据。KFS 在存量数据搬迁完成后，会持续对源端数据库解析采集，识别不断产生的增量变化数据，在目标端进行数据加载。

<strong>步骤 3：延迟验证</strong>
确认同步延迟是否在 50ms 级别。可通过监控 `appliedLatency` 指标来评估实时性。

> 💡 建议：在高并发场景下，建议参考官方文档中关于“资源消耗”章节，通常建议监控源端 CPU 及 I/O 使用情况，并依据实际业务负载进行压测评估，以确保持续的低延迟同步。

## 5. 常见问题

### Q：KFS 实现增量同步的底层原理是什么？是否依赖 Kingbase 的 xlogical 日志？
A：是的。KFS 通过解析源端 Kingbase 数据库的 xlogical 物理日志来识别增量变化，并通过内部加密跟踪文件 (KUFL) 进行端到端传输，确保数据实时同步。

### Q：如何配置 KFS 仅同步特定的几张表，而不是全量表？
A：在 Replicator 配置中使用 `property=replicator.filter.replicate.do` 参数。默认情况下它解析所有表对象的 DML，通过此参数可以指定需要同步的具体表对象，实现过滤效果。

### Q：KFS 增量同步的性能指标是多少？能支持多大的数据量？
A：根据企业版指标，最小数据同步延迟为 50ms。极限同步性能支持单个数据源日增归档量 ≤ 5TB。

### Q：增量同步过程中，如何验证链路是否正常且数据已同步？
A：可通过在源端插入测试数据进行验证，观察目标端是否实时出现相同数据。同时检查 KFS 日志中关于 KUFL 文件的生成与传输状态，确认无阻塞。

### Q：增量同步对源端数据库的性能影响大吗？
A：知识库召回不足。建议参考官方文档中关于“资源消耗”章节，通常建议监控源端 CPU 及 I/O 使用情况，并依据实际业务负载进行压测评估。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
