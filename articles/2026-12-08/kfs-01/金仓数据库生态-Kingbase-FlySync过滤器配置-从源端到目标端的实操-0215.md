# 金仓数据库生态｜Kingbase FlySync过滤器配置：从源端到目标端的实操

本文旨在指导运维工程师针对特定业务场景，在电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)中配置数据过滤器。通过精细化的过滤策略，解决数据清洗、误操作回滚及特定列同步需求。适用环境为已部署KFS的异构数据同步链路，涉及源端抽取与目标端入库两个关键阶段。

## 操作目标与环境准备

### 本文目标与适用场景

KFS 支持多种过滤器配置，包括同步类型过滤、延迟同步、列过滤及值过滤等。核心操作目标是实现对同步数据的精细化控制。<strong>建议在源端配置类型过滤以减少传输开销，在目标端配置延迟同步以应对误操作风险。</strong> 本文适用于需要屏蔽特定操作类型、剔除冗余列或保留历史数据快照的场景。

### 前置检查清单

在配置过滤器前，请确保完成以下检查：
1. <strong>配置文件权限</strong>：确认 `flysync.ini` 及关联的 JSON 配置文件对 KFS 运行用户可读可写。
2. <strong>JSON 文件路径</strong>：确保 JSON 配置文件路径在 `flysync.ini` 中引用正确，且文件内容符合 JSON 规范。
3. <strong>服务状态</strong>：确认 KFS 服务处于 `ONLINE` 状态，且源端与目标端连接正常。

## 核心过滤器配置指南

### 同步类型过滤 (skipeventbytype) - 源端优化

`skipeventbytype` 用于控制不同表允许同步的操作类型（如仅允许 INSERT，或允许 INSERT 和 UPDATE）。

<strong>建议配置在源端</strong>，以尽早过滤不需要的操作，减少源端存储压力和中间链路的数据传输量。

在 `flysync.ini` 中，通过 `svc-remote-filters` 参数启用。具体 JSON 配置需定义表名与允许的操作类型映射。

### 列过滤 (dropcolumn) - 结构清洗

`dropcolumn` 用于从解析出的 SQL 中删除指定列。此过滤器作用于 SQL 解析后的结构，因此<strong>必须配置在所有过滤器的最后</strong>。

在 `flysync.ini` 中启用 `dropcolumn`，并指定对应的 JSON 配置文件路径。JSON 文件中需定义需要剔除的表及列名。

### 延迟同步 (delay) - 误操作容灾

`delay` 过滤器允许源端和目标端保持时间差，用于源端误操作后的数据找回。

<strong>建议配置在目标端</strong>。通过设置延迟时间，目标端会保留一段时间内的历史数据状态，以便在源端发生误删或误更新时，能够从目标端恢复数据。

### 值过滤 (skipeventbyvalue) - 内容过滤

`skipeventbyvalue` 支持基于列值的过滤。该过滤器<strong>仅支持正向过滤</strong>（即只同步符合条件的数据），不支持反向过滤（排除某些值）。如需反向逻辑，需通过应用层或其他手段处理。

## 高级过滤器与JSON配置详解

### 关键JSON文件结构示例

虽然具体 JSON 字段名可能随版本微调，但逻辑结构通常包含表名、列名或值匹配规则。

对于 `dropcolumn`，JSON 文件通常定义表与列的映射关系：
```json
{
  "tables": [
    {
      "name": "table_name",
      "columns": ["col_to_drop1", "col_to_drop2"]
    }
  ]
}
```
请确保 JSON 格式合法，且列名与源数据库中的实际列名一致。

### 其他高级过滤器概览

KFS 还提供多种高级过滤器，可根据需求组合使用：
- <strong>`custompkey`</strong>：保留指定列作为 WHERE 条件，用于主键或唯一键的自定义处理。
- <strong>`triming`</strong>：自动去除字符串类型数据的前后空格。
- <strong>`replaceStatement`</strong>：通过正则表达式转换 DDL 语句，适应目标库语法差异。
- <strong>`logddl`</strong>：记录 DDL 操作但不入库，用于审计或日志分析。
- <strong>`specialCharHandle`</strong>：处理特殊字符，防止同步中断。
- <strong>`connectionIntervals`</strong>：指定时间段开启入库，用于业务低峰期同步。

<strong>注意</strong>：多个过滤器同时配置时，执行顺序至关重要。结构类过滤（如 `dropcolumn`）应放在最后，逻辑类过滤（如 `skipeventbytype`）应放在前面。

## 验证测试与故障排查

### 配置生效验证方法

配置完成后，通过以下步骤验证过滤器是否生效：
1. <strong>检查日志</strong>：查看 `fsrepsvc.log` 和 `replicator-user.log`，确认过滤器加载无报错。
2. <strong>数据比对</strong>：在源端执行特定操作（如 INSERT 或 UPDATE 被过滤的操作），检查目标端是否未同步该数据。
3. <strong>列检查</strong>：在目标端查询表结构，确认指定列是否已被剔除。
4. <strong>延迟验证</strong>：在源端执行误操作，检查目标端在延迟时间内是否保留旧数据。

### 常见问题与解决方案

### Q：`dropcolumn`过滤器配置在`flysync.ini`中的顺序有什么严格要求吗？
A：是的。根据官方建议，`dropcolumn`必须配置在所有过滤器的最后，因为它作用于SQL解析后的结构，需在其他逻辑处理之后执行。

### Q：我应该将`skipeventbytype`配置在源端还是目标端？
A：建议配置在<strong>源端</strong>。这样可以尽早过滤掉不需要同步的操作类型，减少源端存储压力和中间链路的数据传输量，提高同步效率。

### Q：`skipeventbyvalue`支持反向过滤（即排除某些值）吗？
A：不支持。`skipeventbyvalue`仅支持正向过滤（即只同步符合条件的数据），如需反向逻辑需通过其他手段或应用层处理。

### Q：如何配置延迟同步来防止误删数据？
A：建议在<strong>目标端</strong>配置`delay`过滤器。它允许源端和目标端保持一定的时间差，当源端发生误操作时，可以通过目标端的延迟数据找回丢失的数据。

### Q：配置了多个过滤器，如果发生冲突怎么办？
A：过滤器按配置顺序执行。虽然文档未明确列出所有冲突场景，但通常建议将结构类过滤（如`dropcolumn`）放在最后，逻辑类过滤（如`skipeventbytype`）放在前面，以避免解析冲突。

## 最佳实践建议

💡 <strong>建议将过滤逻辑尽量前置</strong>：在源端配置 `skipeventbytype` 和 `skipeventbyvalue`，可以显著减少网络传输量和目标端存储压力。

💡 <strong>结构过滤后置</strong>：`dropcolumn` 等涉及 SQL 结构修改的过滤器，务必放在配置列表末尾，确保在逻辑过滤完成后执行，避免解析冲突。

💡 <strong>定期验证过滤规则</strong>：随着业务表结构变更，需及时更新 JSON 配置文件，并验证过滤规则是否仍然生效，防止因列名变更导致的同步错误。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
