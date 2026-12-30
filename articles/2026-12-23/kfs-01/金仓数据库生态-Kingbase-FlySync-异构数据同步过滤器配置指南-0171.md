# 金仓数据库生态｜Kingbase FlySync 异构数据同步过滤器配置指南

本文旨在指导数据库管理员（DBA）和运维工程师，通过精细化配置 <strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的过滤器功能，解决异构数据同步中的特定业务需求。我们将深入探讨五种核心场景：同步类型过滤、基于值的过滤、列结构过滤、延迟同步以及高级字符与 DDL 处理。通过合理的部署位置选择（源端或目标端），在保障数据一致性的同时，最大化同步链路性能。

## 1. 操作目标与适用环境

本指南适用于异构数据源（如 MySQL、Oracle、SQL Server 等多种主流数据库及数据源）向目标库进行实时或准实时同步的场景。操作目标是实现基于操作类型、字段值、列结构的精准同步，并支持误操作后的数据找回。

<strong>适用环境</strong>：
- 已部署 KFS 同步链路，源端与目标端网络连通。
- 具备 KFS 管理权限及源/目标数据库的 DML/DDL 执行权限。
- 熟悉 `flysync.ini` 配置文件结构及 JSON 语法。

## 2. 环境准备与前置检查

在配置过滤器之前，请完成以下检查：

1.  <strong>确认 KFS 运行状态</strong>：确保同步服务处于正常运行状态。
2.  <strong>备份配置文件</strong>：修改 `flysync.ini` 前，务必备份原文件，以便出错时快速回滚。
3.  <strong>JSON 编辑器准备</strong>：准备任意文本编辑器编写过滤器规则的 JSON 定义文件。
4.  <strong>权限确认</strong>：确保同步用户具备读取源库数据及写入目标库数据的权限。

⚠️ <strong>注意</strong>：修改配置文件后必须重启同步服务或重新加载配置，否则新规则不会生效。错误配置可能导致同步链路中断或数据丢失。

## 3. 过滤器功能概览与部署原则

KFS 的过滤器机制允许在数据抽取、转换和加载的不同阶段进行干预。核心原则是：<strong>源端过滤以减少传输量，目标端过滤以增强控制力</strong>。

### 3.1 关键配置文件入口

所有过滤器均在 `flysync.ini` 中通过以下参数启用：

-   <strong>源端过滤器入口</strong>：`svc-remote-filters`
    -   作用于源端抽取后、存储为源端 KUFL 之前。
    -   适用于 `skipeventbytype`（同步类型过滤）、`skipeventbyvalue`（值过滤）等，旨在减少网络带宽消耗。
-   <strong>目标端过滤器入口</strong>：`svc-applier-filters`
    -   作用于 KUFL 传输到目标端、存储为目标端 KUFL 之前。
    -   适用于 `delay`（延迟同步）、`dropcolumn`（列过滤）等，用于实现数据找回或结构适配。

### 3.2 验证方法

配置完成后，执行以下命令检查服务状态，确保配置已加载：

```bash
# 检查同步服务状态
fsrepctl services
```

预期结果：输出中应包含 `state: ONLINE`。若状态异常，请检查 `fsrepsvc.log` 日志中的报错信息。

## 4. 配置步骤：五类核心场景实操

### 4.1 场景一：同步类型过滤（仅同步 INSERT/UPDATE）

<strong>业务场景</strong>：仅需同步特定表的新增或更新操作，忽略删除操作。

<strong>配置步骤</strong>：
1.  在 `flysync.ini` 的源端服务段（如 `[mysql_master]`）添加过滤器配置：
    ```ini
    svc-remote-filters=skipeventbytype
    ```
2.  创建对应的 JSON 定义文件（如 `skipeventbytype.json`），定义过滤规则。
3.  重启同步服务使配置生效。

<strong>验证方法</strong>：在源端监控 KUFL 存储量，确认删除操作未被记录或传输。

### 4.2 场景二：基于值的过滤（数据脱敏/跳过特定值）

<strong>业务场景</strong>：跳过包含特定敏感值（如身份证号为特定范围）的记录，或实现数据脱敏。

<strong>配置步骤</strong>：
1.  建议在<strong>源端</strong>配置以提升效率。
2.  在 `flysync.ini` 中添加：
    ```ini
    svc-remote-filters=skipeventbyvalue
    ```
3.  编写 `skipeventbyvalue.json`，定义字段值匹配规则。

<strong>注意</strong>：该过滤器仅支持正向过滤，即匹配规则的数据将被跳过。

### 4.3 场景三：列过滤（DDL 转换与列删除）

<strong>业务场景</strong>：目标库表结构与源库不一致，需删除多余列或调整列顺序。

<strong>配置步骤</strong>：
1.  建议在<strong>目标端</strong>配置，以确保解析出的 SQL 在目标库执行时结构正确。
2.  在 `flysync.ini` 的目标端服务段（如 `[kes_slave]`）添加：
    ```ini
    svc-applier-filters=dropcolumn
    ```
3.  编写 `dropcolumn.json`，指定需要删除的列名。

⚠️ <strong>重要</strong>：`dropcolumn` 过滤器必须写在所有过滤器配置的<strong>最后</strong>，以避免与其他转换逻辑冲突。

### 4.4 场景四：延迟同步（误操作数据找回）

<strong>业务场景</strong>：源端发生误删或误更新，需通过时间差机制在目标端保留历史数据，以便恢复。

<strong>配置步骤</strong>：
1.  建议在<strong>目标端</strong>配置。
2.  在 `flysync.ini` 的目标端服务段添加：
    ```ini
    svc-applier-filters=delay
    ```
3.  配置延迟时间参数，定义保留历史数据的时间窗口。

<strong>验证方法</strong>：在源端执行误操作后，检查目标端对应时间段的数据是否被延迟写入或保留。

### 4.5 场景五：其他高级过滤器

<strong>业务场景</strong>：处理特殊字符、记录 DDL 操作或处理时间窗口。

<strong>配置要点</strong>：
-   <strong>`specialCharHandle`</strong>：处理源库中存在但目标库不支持的特殊字符（如某些数据库不支持的不可见字符）。
-   <strong>`logddl`</strong>：记录 DDL 操作但不执行入库，用于审计或分析。
-   <strong>`connectionIntervals`</strong>：指定特定时间段允许数据入库，其他时间暂停。
-   <strong>`custompkey`</strong>：保留指定列作为 where 条件。
-   <strong>`triming`</strong>：去除字段值中的空格。
-   <strong>`replaceStatement`</strong>：通过正则表达式转换 DDL 语句。

## 5. 验证测试与故障排查

### 5.1 源端过滤验证
检查源端 KUFL 存储量及传输日志。若配置了 `skipeventbytype`，应观察到删除操作未产生 KUFL 文件或传输数据量显著减少。

### 5.2 目标端过滤验证
检查目标端数据完整性及延迟时间。若配置了 `delay`，应观察到数据写入时间与源端存在设定偏差。

### 5.3 故障排查
若过滤器不生效，请按以下步骤排查：
1.  <strong>检查 JSON 格式</strong>：确保 JSON 文件语法正确，无多余逗号或括号。
2.  <strong>检查过滤器顺序</strong>：确认 `dropcolumn` 是否位于最后。
3.  <strong>检查日志</strong>：查看 `fsrepsvc.log` 和 `failure_record_file.log`，寻找 `filter` 相关的报错信息。

## 6. 常见问题 (FAQ)

### Q：过滤器配置后不生效，如何检查优先级？
A：首先确认 JSON 文件格式正确。其次，检查 `flysync.ini` 中 `svc-remote-filters` 或 `svc-applier-filters` 的值是否包含对应的过滤器名称。最后，查看日志中是否有过滤器解析失败的报错。

### Q：`dropcolumn` 过滤器必须写在最后吗？为什么？
A：是的，必须写在最后。因为列删除操作应在所有其他转换（如值过滤、类型过滤）完成后执行，以避免因列结构不一致导致的后续转换错误。

### Q：延迟同步配置后，数据恢复的时间窗口如何计算？
A：时间窗口取决于 `delay` 过滤器配置的具体延迟参数。通常，源端操作后，目标端会在设定的延迟时间后写入数据。具体窗口需参考 `delay` 配置的参数定义。

### Q：源端过滤和目标端过滤对性能影响有多大？
A：源端过滤能显著减少网络传输量和源端存储压力，提升整体同步效率。目标端过滤则主要用于处理源端无法控制的复杂逻辑。具体性能提升幅度取决于数据量和过滤规则复杂度，建议通过实测评估。

### Q：如何调试 JSON 配置文件格式错误？
A：使用标准的 JSON 验证工具检查文件格式。确保键值对格式正确，字符串使用双引号，无尾随逗号。KFS 日志中通常会明确指出 JSON 解析错误的位置。

## 7. 最佳实践

### 7.1 “源端过滤优先”原则
尽可能将过滤规则配置在源端。这能<strong>从源头减少无效数据的传输和存储</strong>，降低网络带宽消耗和源端数据库负载。

### 7.2 过滤器顺序规范
严格遵守过滤器执行顺序。特别是 `dropcolumn` 等结构变更类过滤器，应置于最后执行，避免逻辑冲突。

### 7.3 定期审计过滤器配置
随着业务变更，同步需求可能调整。建议定期审计 `flysync.ini` 及 JSON 配置文件，确保过滤规则与当前业务逻辑一致，并及时清理废弃规则。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
