# 金仓数据库生态｜MongoDB到Kingbase FlySync异构数据同步架构设计

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/aaa4c02b-621d-4b98-8bd1-7991d2b32b9c.webp)


<strong>背景与挑战</strong>

在金融、互联网及物联网行业的数字化转型深水区，业务系统往往采用“异构多源”架构：核心交易或日志可能沉淀在 <strong>MongoDB</strong> 这类文档型数据库中，以应对高并发写入与非结构化数据；而风控、报表、监管报送等系统则依赖 <strong>KingbaseES（KES）</strong> 关系型数据库，以保障数据的一致性与ACID特性。

这种架构带来的核心痛点是：<strong>数据孤岛与实时性割裂</strong>。
- MongoDB 中的实时行为数据（如用户点击流、设备状态）无法及时进入 KES 用于实时风控分析。
- 手动 ETL 或批量同步存在小时级延迟，导致监管报表滞后。
- 异构数据结构差异大（文档 vs 关系表），传统方案难以处理嵌套字段与 Schema 变更。

<strong>解决方案</strong>：引入 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>，构建从 MongoDB 到 KingbaseES 的实时异构数据同步链路。KFS 作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专门解决异构源到目标库的实时同步、断点续传与数据校验问题。

---

## 一、 架构设计全景：为什么选择 KFS 而非传统方案？

### 1.1 架构拓扑

```mermaid
graph LR
    subgraph Source
    A[MongoDB Cluster]
    end

    subgraph KFS Layer
    B[KFS Source Connector]
    C[KFS CDC Engine]
    D[KFS Transform Engine]
    E[KFS Target Connector]
    end

    subgraph Target
    F[KingbaseES V9]
    end

    A -->|OpLog / ChangeStream| B
    B --> C
    C -->|Raw Events| D
    D -->|Mapped Rows| E
    E --> F

    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#ccf,stroke:#333,stroke-width:2px
```

### 1.2 核心组件职责

- <strong>Source Connector</strong>：监听 MongoDB 的 <strong>Change Streams</strong>（变更流），捕获 INSERT、UPDATE、DELETE、REPLACE 等操作。
- <strong>CDC Engine</strong>：将非结构化 JSON 文档解析为内部事件流，支持断点续传（Offset 机制）。
- <strong>Transform Engine</strong>：执行异构映射，将 MongoDB 的嵌套文档（Nested Document）展平或聚合为 KES 的关系型字段。
- <strong>Target Connector</strong>：批量写入 KingbaseES，利用 KES 的 COPY 协议优化吞吐量。

### 1.3 架构决策：为什么选 KFS？

| 维度 | 传统方案（如 Kettle/DataX） | KFS 实时同步 | 选择理由 |
|------|---------------------------|--------------|----------|
| <strong>延迟</strong> | 分钟~小时级（批处理） | <strong>秒级~毫秒级</strong> | 监管与风控场景要求近实时数据 |
| <strong>异构处理</strong> | 需手动编写复杂脚本 | <strong>内置异构映射引擎</strong> | 降低维护成本，支持 Schema 自动探测 |
| <strong>一致性</strong> | 最终一致性，易丢数据 | <strong>事务级一致性 + 校验</strong> | 金融场景不可接受数据丢失 |
| <strong>运维复杂度</strong> | 高（需维护调度系统） | <strong>低（可视化配置）</strong> | 实施团队可快速交付 |

<strong>⚠️ 注意</strong>：传统方案适合 T+1 报表，但无法支撑实时风控。KFS 的 <strong>CDC 引擎</strong> 基于 MongoDB 原生变更流，无需修改业务代码，对源端性能影响极低。

---

## 二、 关键实施步骤与坑点预警

### 阶段一：源端准备与 Change Stream 配置

<strong>做什么</strong>：
1. 确保 MongoDB 副本集（Replica Set）或分片集群（Sharded Cluster）已部署，<strong>单机 MongoDB 不支持 Change Streams</strong>。
2. 配置 KFS Source Connector，指定数据库、集合（Collection）及字段映射。

<strong>耗时</strong>：2-4 小时

<strong>⚠️ 坑点预警</strong>：
- <strong>MongoDB 版本兼容性</strong>：KFS 支持 MongoDB V5、V6 的 POC 验证。若源端为更高版本，需联系厂商确认兼容性。
- <strong>Change Stream 限制</strong>：MongoDB 的 Change Stream 仅捕获集合级变更，若需库级监控，需额外配置。
- <strong>网络延迟</strong>：KFS 与 MongoDB 之间网络延迟应 < 1ms，否则可能触发超时重连，导致同步中断。

### 阶段二：异构映射与数据转换

<strong>做什么</strong>：
1. <strong>Schema 映射</strong>：将 MongoDB 的 `JSON` 结构映射为 KES 的 `VARCHAR`、`NUMERIC`、`TIMESTAMP` 等类型。
2. <strong>嵌套字段展平</strong>：例如 `user.profile.address.city` 映射为 `user_city` 字段。
3. <strong>数据类型转换</strong>：处理 MongoDB 的 `ObjectId` 与 KES 的 `UUID` 或 `VARCHAR` 转换。

<strong>耗时</strong>：4-8 小时（取决于字段复杂度）

<strong>⚠️ 坑点预警</strong>：
- <strong>数据类型丢失风险</strong>：MongoDB 的 `Double` 精度可能高于 KES 的 `DOUBLE PRECISION`，需显式配置精度转换规则。
- <strong>空值处理</strong>：MongoDB 中 `null` 字段在 KES 中需映射为 `NULL` 或默认值，避免约束冲突。
- <strong>大对象处理</strong>：若文档中包含 `BSON` 二进制数据，需配置 KFS 的 <strong>Binary 转换插件</strong>，否则同步会失败。

### 阶段三：目标端 KingbaseES 适配与校验

<strong>做什么</strong>：
1. 在 KES V9 中创建目标表，确保字段类型与映射规则一致。
2. 配置 KFS 的 <strong>校验服务</strong>（默认端口 8091），启用 MD5/Sum 校验。
3. 启动同步任务，观察延迟与吞吐量。

<strong>耗时</strong>：2-4 小时

<strong>⚠️ 坑点预警</strong>：
- <strong>主键冲突</strong>：MongoDB 的 `_id` 与 KES 主键可能冲突，需配置 <strong>主键映射策略</strong>（如忽略、覆盖、报错）。
- <strong>校验性能</strong>：全量校验耗时较长，建议首次同步后启用 <strong>增量校验</strong>，仅校验变更部分。
- <strong>端口配置</strong>：KFS 管控平台默认 HTTP 端口 <strong>8089</strong>，服务中心默认 <strong>8090</strong>，比对服务默认 <strong>8091</strong>。若端口冲突，需自定义配置。

---

## 三、 性能指标与验收标准

### 3.1 性能基线（参考值）

| 指标 | 条件 | 预期值 | 说明 |
|------|------|--------|------|
| <strong>全量同步速度</strong> | 1C2G 环境 | <strong>200G/小时</strong> | 对外口径，非 1C2G 环境线性外推 |
| <strong>增量同步延迟</strong> | 1C2G 环境 | <strong>< 5 秒</strong> | 基于 50G/天增量数据 |
| <strong>吞吐量</strong> | 集群环境 | <strong>10W+ TPS</strong> | 取决于网络与目标库写入能力 |

<strong>⚠️ 注意</strong>：
- <strong>1C2G 环境一天 50G</strong> 描述的是增量同步能力，<strong>不是</strong>全量搬迁指标。
- 全量搬迁对外口径为 <strong>200G/小时</strong>，但这是在优化环境下的理论值，实际生产环境需根据硬件配置调整。
- 性能指标需结合具体版本与测试条件确认，缺失具体证据时，以实际压测为准。

### 3.2 验收标准

1. <strong>数据一致性</strong>：源端与目标端数据行数、MD5 校验值一致（误差率 < 0.01%）。
2. <strong>延迟达标</strong>：95% 的变更在 <strong>5 秒内</strong> 同步至 KES。
3. <strong>无数据丢失</strong>：在 KFS 服务重启后，通过 <strong>断点续传</strong> 机制恢复同步，无数据遗漏。
4. <strong>资源占用</strong>：KFS 进程 CPU 使用率 < 30%，内存使用率 < 50%。

---

## 四、 运维与监控

### 4.1 监控指标

- <strong>同步延迟</strong>：通过 KFS 管控平台（端口 8089）监控源端到目标端的延迟时间。
- <strong>吞吐量</strong>：监控每秒同步记录数（TPS）与数据量（MB/s）。
- <strong>错误率</strong>：监控同步失败任务数，重点关注 <strong>类型转换错误</strong> 与 <strong>主键冲突</strong>。

### 4.2 故障恢复

- <strong>断点续传</strong>：KFS 基于 <strong>Offset 机制</strong> 记录同步位点，服务重启后自动从断点恢复，无需重新全量同步。
- <strong>数据修复</strong>：若发现数据不一致，可通过 KFS 的 <strong>校验服务</strong>（端口 8091）生成修复任务，自动修正目标端数据。

---

## FAQ

### Q：KFS 同步 MongoDB 是否支持 CDC？
<strong>A：支持。</strong> KFS 基于 MongoDB 原生的 <strong>Change Streams</strong> 实现 CDC 捕获，无需修改业务代码，对源端性能影响极低。

### Q：KFS 如何处理 MongoDB 的嵌套文档结构？
<strong>A：通过异构映射引擎展平。</strong> KFS 支持将嵌套 JSON 字段展平为关系型字段，或映射为 KES 的 `JSONB` 类型，具体取决于目标表设计。

### Q：同步延迟是多少？
<strong>A：秒级。</strong> 在 1C2G 环境下，增量同步延迟通常 < 5 秒。全量同步速度约为 200G/小时（优化环境），实际性能需结合硬件配置确认。

### Q：KFS 是否支持从 MongoDB 到 KingbaseES 的实时同步？
<strong>A：支持。</strong> KFS 专为异构数据同步设计，支持 MongoDB 到 KingbaseES 的实时同步，具备断点续传与数据校验能力。

### Q：KFS 的默认端口是多少？
<strong>A：管控平台 8089，服务中心 8090，比对服务 8091。</strong> 若端口冲突，需自定义配置。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
