# 金仓数据库生态｜Kingbase FlySync过滤器配置：类型DDL表列级实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d3da7090-6d2b-47e3-9dd1-02be2c2b5da6.webp)

本文旨在指导已采购 <strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师，通过精细化配置过滤器，实现针对DDL变更、特定表/列及事件类型的同步控制。KFS作为独立于数据库运行的数据同步软件，其过滤器机制允许用户根据业务需求屏蔽无用数据或保护核心表结构。操作前请确保源端与目标端网络连通，且已具备KFS安装目录的读写权限。

## 操作目标与适用环境

本指南适用于异构数据同步场景，重点解决以下问题：
1. <strong>性能优化</strong>：通过源端过滤减少网络传输与解析开销。
2. <strong>合规与安全</strong>：通过目标端过滤确保敏感列或特定操作不落地。
3. <strong>容灾与找回</strong>：利用延迟同步机制应对源端误操作。

<strong>适用环境</strong>：
- 源端：多种主流数据库及数据源。
- 目标端：KingbaseES或其他关系型数据库。
- 组件：KFS同步组件（Extract/Replicator）。

## 环境准备与前置检查

在配置过滤器前，需完成以下检查：

1. <strong>版本一致性确认</strong>
   确保源端与目标端KFS组件版本匹配，避免因协议差异导致解析失败。

2. <strong>权限与依赖</strong>
   确认运行KFS的用户对`flysync.ini`及配置文件目录拥有读写权限。若使用DDL过滤，需准备对应的JSON映射文件（如`ddl_support.json`）。

3. <strong>网络连通性</strong>
   验证源库与目标库的网络端口可达性，特别是KUFL端口（默认3112/3113）及RMI端口（默认11000/11001）。

## 过滤器配置实操

KFS的过滤器配置主要位于`flysync.ini`中，通过`property`参数注入。配置原则为：<strong>源端过滤提升性能，目标端过滤保证可追溯性</strong>。

### 同步类型过滤：`skipeventbytype`

该过滤器用于控制特定表的同步操作类型（如仅同步INSERT，或仅同步UPDATE）。

<strong>配置步骤</strong>：
1. 编辑源端Extract组件的`flysync.ini`。
2. 在对应数据源段落下添加`skipeventbytype`属性。

```ini
# 示例：仅允许INSERT操作同步，跳过UPDATE和DELETE
[property=replicator.filter.skipeventbytype.do]
table_name=public.test_table
events=INSERT
```

<strong>预期结果</strong>：
- 源端Extract仅解析INSERT事件，显著降低CPU和网络带宽占用。
- 目标端仅接收INSERT数据，UPDATE/DELETE将被丢弃。

<strong>验证方法</strong>：
- 在源端执行UPDATE操作，检查目标端数据是否未变更。
- 查看`fsrepsvc.log`，确认日志中无对应UPDATE事件的解析记录。

### DDL同步控制：`ddlSupport` 与 `dropstatementdata`

KFS支持通过`ddl_support.json`文件精细控制DDL同步范围，避免全量同步所有对象。

<strong>配置步骤</strong>：
1. 准备`ddl_support.json`文件，定义需要同步的对象类型（如TABLE、INDEX）。
2. 在`flysync.ini`中启用`ddlSupport`并指向该文件。

```ini
# 启用DDL支持
[property=replicator.filter.ddlSupport.do]
config-file=ddl_support.json

# 控制是否解析DDL语句（默认true，设为false可跳过DDL解析）
[property=replicator.filter.dropstatementdata.do]
enabled=false
```

<strong>`ddl_support.json` 结构指引</strong>：
具体JSON结构需参考官方文档，通常包含对象类型白名单。例如，仅同步TABLE和INDEX：
```json
{
  "objects": [
    {"type": "TABLE", "action": "CREATE,ALTER,DROP"},
    {"type": "INDEX", "action": "CREATE,DROP"}
  ]
}
```

<strong>预期结果</strong>：
- 仅同步指定的DDL对象，TRIGGER、VIEW等未配置对象将被忽略。
- 目标端数据库结构变更与源端保持部分一致，减少无效DDL执行。

### 表/列级过滤与映射

针对敏感数据或特定业务表，可进行列级过滤或表名映射。

<strong>列过滤示例</strong>：
```ini
# 过滤掉特定列（如password列）
[property=replicator.filter.dropcolumn.do]
table_name=public.user_info
columns=password,salt
```

<strong>表名映射示例</strong>：
```ini
# 将源端public.user_info映射为目标端ods.user_info
[property=replicator.filter.tablenamemapping.do]
source=public.user_info
target=ods.user_info
```

<strong>预期结果</strong>：
- 同步数据中不包含被过滤的列，保护隐私数据。
- 目标端表名符合规范，便于后续业务接入。

### 延迟同步配置：`delay`

`delay`过滤器允许源端和目标端保持时间差，用于源端误操作后的数据找回。

<strong>配置步骤</strong>：
1. 在目标端Replicator组件配置`delay`。
2. 设置延迟时间（如1小时）。

```ini
[property=replicator.filter.delay.do]
delay_time=3600
```

<strong>预期结果</strong>：
- 目标端数据滞后源端1小时。
- 若源端发生误删，可在1小时内通过KFS回放机制或手动干预恢复。

## 验证测试

配置完成后，必须进行验证以确保过滤器生效且未影响核心业务。

### 组件状态检查

执行以下命令检查同步组件状态：

```bash
fsrepctl services
```

<strong>预期输出</strong>：
- Extract和Replicator组件状态均为`state: ONLINE`。
- 若状态为`ERROR`，需查看`failure_record_file.log`获取错误详情。

### 数据一致性验证

1. <strong>模拟变更</strong>：
   在源端执行INSERT、UPDATE、DELETE及DDL操作。
2. <strong>观察目标端</strong>：
   - 检查目标端是否仅同步了配置允许的操作。
   - 检查目标端表结构是否仅包含配置的DDL对象。
3. <strong>日志监控</strong>：
   查看`replicator-user.log`，确认过滤规则命中日志。

<strong>验证标准</strong>：
- 目标端数据与源端在过滤规则下的预期结果一致。
- 无报错日志，同步链路稳定。

## 常见问题

### Q: `skipeventbytype`过滤器应该配置在源端还是目标端？为什么？

A: <strong>建议配置在源端</strong>。因为源端过滤可以减少网络传输量和目标端的解析负载，提升整体同步性能。若配置在目标端，虽然也能实现过滤，但源端已产生不必要的网络开销。

### Q: 如何配置KFS以仅同步特定类型的DDL（如仅TABLE，不同步TRIGGER）？

A: 使用`ddlSupport`过滤器配合`ddl_support.json`文件。在JSON中明确指定`TABLE`为允许对象，不配置`TRIGGER`。同时设置`dropstatementdata`为`false`以避免解析未授权的DDL。

### Q: `ddl_support.json`文件的结构是怎样的？如何指定需要同步的对象？

A: 具体JSON结构需参考技术资料。通常包含`objects`数组，每个对象指定`type`（如TABLE、INDEX）和`action`（如CREATE、DROP）。

### Q: 使用`delay`过滤器时，如何确保源端误操作后的数据可找回？

A: `delay`过滤器使目标端数据滞后。若源端误操作，可在延迟时间内通过KFS的断点续传或手动干预，将目标端数据回滚或重新同步。需确保延迟时间覆盖业务恢复窗口。

### Q: 当过滤器配置不生效时，应优先检查哪些日志或配置项？

A: 优先检查`fsrepsvc.log`和`replicator-user.log`。确认`flysync.ini`中`property`参数格式正确，且JSON文件路径无误。若配置在源端，检查源端Extract组件状态；若在目标端，检查Replicator状态。

## 最佳实践

### 过滤器位置选择原则

- <strong>源端</strong>：配置`skipeventbytype`、表级过滤、列级过滤（若目标端无需保留原始数据）。目的是<strong>提升性能</strong>，减少无效数据传输。
- <strong>目标端</strong>：配置`delay`、`replicate`、`dropcolumn`（若目标端需保留原始数据但业务层无需展示）。目的是<strong>保证可追溯性</strong>，确保数据在目标端落地前的完整性。

### 配置备份与变更管理

- <strong>备份配置</strong>：每次修改`flysync.ini`前，备份原文件。
- <strong>灰度发布</strong>：新过滤器配置先在测试环境验证，确认无误后再应用于生产环境。
- <strong>监控告警</strong>：配置同步延迟和错误率告警，及时发现过滤器配置错误导致的数据不一致。

通过上述配置与验证，可实现KFS的高效、安全数据同步。具体兼容性建议联系厂商确认。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
