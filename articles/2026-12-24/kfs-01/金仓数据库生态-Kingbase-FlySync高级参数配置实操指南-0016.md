# 金仓数据库生态｜Kingbase FlySync高级参数配置实操指南

本文档面向已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>企业版的DBA和运维工程师。在实时数据同步场景中，默认的全量对象同步往往带来不必要的资源消耗。通过配置<strong>同步范围过滤参数</strong>及<strong>节点高级参数</strong>，可以精准控制数据流向，优化同步链路性能。本指南将演示如何在[KFS企业版](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)中配置核心过滤参数，并验证配置生效状态。

## 1. 操作目标

### 1.1 本文档适用场景
本操作适用于KFS企业版环境。目标是通过配置 `replicator.filter.replicate.do` 等高级参数，实现<strong>指定库或表的精准同步</strong>，避免无关数据占用网络带宽与目标端存储资源。

### 1.2 核心能力概览
KFS企业版支持对同步链路进行细粒度控制。核心能力包括：
- <strong>同步范围过滤</strong>：通过属性配置指定同步的表对象，默认解析所有表对象DML，该参数可指定或过滤特定表。
- <strong>节点高级参数</strong>：支持对KFS节点设置高级参数，调整内部运行行为。
- <strong>端点高级参数</strong>：支持配置源端和目标端的高级参数，适配多种主流数据库及数据源的特性。

## 2. 环境准备

### 2.1 系统与环境要求
- <strong>操作系统</strong>：CentOS 7+ 或 Ubuntu 18.04+。
- <strong>JDK版本</strong>：依据KFS部署规范，确保JDK环境就绪。
- <strong>版本要求</strong>：<strong>必须为KFS企业版</strong>。标准版不支持源端/目标端高级参数及高级过滤配置。

### 2.2 前置检查清单
1.  <strong>连通性检查</strong>：确认管控平台（默认端口 <strong>8089</strong>）与服务中心（默认端口 <strong>8090</strong>）网络连通。
    - ⚠️ <strong>警告</strong>：配置高级参数可能影响同步链路稳定性，请务必在<strong>测试环境</strong>先行验证，严禁直接在生产环境盲操。
2.  <strong>数据库连接</strong>：确认源端和目标端数据库连接正常，同步用户具备相应权限。
3.  <strong>端口规范</strong>：
    - 管控平台默认端口：<strong>8089</strong>
    - 服务中心默认端口：<strong>8090</strong>
    - 比对服务默认端口：<strong>8091</strong>
    - 注意：HA部署示例中出现的 `8081` 仅为 `IP:PORT` 格式展示，<strong>非官方默认端口</strong>，实际配置请以部署文档为准。

## 3. 安装部署（回顾与确认）

### 3.1 企业版特性确认
KFS企业版安装后，配置文件通常位于安装目录下的 `conf` 或 `config` 子目录中。请确认 `flysync.ini` 或对应服务的配置文件存在，这是配置高级参数的基础。

### 3.2 依赖项检查
- 确认JDK环境变量已配置。
- 确认源端和目标端的数据库驱动包已放置在KFS的lib目录下，避免同步时因驱动缺失报错。

## 4. 配置步骤：高级参数设置

### 4.1 同步范围过滤配置（核心实操）
这是优化同步性能最关键的一步，用于指定同步哪些库或表。

1.  <strong>进入配置界面</strong>：在KFS管控平台中选择对应的同步链路，或编辑 `flysync.ini` 配置文件。
2.  <strong>定位过滤节点</strong>：找到 `replicator.filter` 相关配置段。
3.  <strong>添加过滤参数</strong>：
    添加属性 `property=replicator.filter.replicate.do`。
4.  <strong>赋值示例</strong>：
    若需同步 `flysync` 库下的所有表，配置如下：
    ```ini
    property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
    ```
    - `flysync.*` 表示同步该库下所有表的DML。
    - 若需同步特定表，可写为 `flysync.table_name`。

<strong>预期结果</strong>：同步任务仅捕获指定库/表的变更，其他对象被过滤，不再产生同步日志。

### 4.2 节点与端点高级参数配置
KFS企业版支持对节点、源端、目标端分别设置高级参数。

1.  <strong>节点高级参数</strong>：
    在管控平台的“节点配置”或 `flysync.ini` 的 `[defaults]` 段中，添加节点级高级参数。例如调整重试机制或HA相关参数（具体参数名需参考技术资料）。
2.  <strong>源端/目标端高级参数</strong>：
    - 在同步链路配置的“源端属性”或“目标端属性”标签页中。
    - 添加键值对 `key=value`。
    - <strong>注意事项</strong>：
        - 参数格式严格遵循 `key=value`。
        - 不同数据库源端（如关系型数据库、开源数据库）支持的参数不同，需查阅对应数据源的适配文档。
        - 若知识库未提供具体参数列表，请联系技术支持获取最新矩阵。

### 4.3 配置文件修改规范
- ⚠️ <strong>警告</strong>：直接修改配置文件前，<strong>必须备份</strong>原文件（如 `cp flysync.ini flysync.ini.bak`）。
- 配置修改后，需确保文件格式无误，无多余空格或非法字符。
- 若涉及HA集群配置，请确保 `nodeId`、`nodeLists` 与 `groupId` 在各节点间保持一致，且端口配置符合实际部署（避免误用示例端口8081）。

## 5. 验证测试

### 5.1 配置生效验证
1.  <strong>重启同步链路</strong>：使新配置生效。
2.  <strong>源端操作</strong>：在源端指定库（如 `flysync`）中执行DML操作（INSERT/UPDATE/DELETE）。
    - 操作A：修改 `flysync.test_table` 的数据。
    - 操作B：修改 `flysync.other_table` 的数据（若未配置过滤）。
3.  <strong>目标端检查</strong>：
    - 检查 `flysync.test_table` 是否同步变更。
    - 检查 `flysync.other_table` <strong>是否未同步</strong>。
    - <strong>预期</strong>：仅配置过滤的表发生同步，其他表无变化。

### 5.2 链路健康度检查
- <strong>查看状态</strong>：执行 `fsrepctl services` 或查看管控平台，确认同步链路状态为 `state: ONLINE`。
- <strong>检查日志</strong>：查看 `replicator-user.log` 或 `fsrepsvc.log`，确认无因参数错误导致的解析异常或报错。
- <strong>监控指标</strong>：确认 `appliedLastSeqno` 持续增长，`appliedLatency` 在合理范围内。

## 6. 常见问题

### Q：KFS标准版是否支持 `replicator.filter.replicate.do` 等高级参数配置？
A：不支持。该功能及源/目标端高级参数配置仅适用于 <strong>KFS企业版</strong>。标准版用户需升级许可证或联系厂商确认。

### Q：配置 `replicator.filter.replicate.do` 时，语法格式是什么？
A：格式为 `property=replicator.filter.replicate.do`，值通常为 `database.table` 或 `database.*` 模式。具体正则规则请参考技术资料。

### Q：我在HA部署示例中看到了端口8081，这是KFS的默认管控端口吗？
A：不是。8081仅为配置示例中的 `IP:PORT` 格式展示。<strong>KFS官方默认管控平台端口为8089</strong>，服务中心为8090，比对服务为8091。请依据实际部署文档配置。

### Q：如果我想同步除了表A以外的所有表，该如何配置过滤参数？
A：需查阅技术资料中关于 `replicator.filter.replicate.do` 的正则排除语法。知识库未提供具体排除语法示例，建议联系技术支持获取最新规则。

### Q：修改高级参数后，是否需要重启整个KFS集群？
A：通常只需重启对应的<strong>同步链路（Sync Link）</strong>或应用配置即可，无需重启整个KFS服务。具体操作依据管控平台提示或 `fsrepctl` 命令执行。

## 7. 最佳实践

💡 <strong>建议：精细化过滤提升性能</strong>
建议仅在必要时使用 `replicator.filter.replicate.do`。避免使用过于复杂的正则表达式，以免增加解析开销，影响同步延迟。

💡 <strong>建议：参数变更的回滚机制</strong>
在修改关键高级参数前，务必记录旧配置或备份配置文件。一旦新配置导致同步异常，可快速回滚至稳定状态，保障业务连续性。

💡 <strong>建议：定期审计同步配置</strong>
定期检查同步链路配置，确保过滤规则与业务需求一致。防止因业务表结构变更导致同步中断，或因配置错误导致敏感数据泄露或资源浪费。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
