# 金仓数据库生态｜Kingbase FlySync双向同步防回环配置实操指南

本文旨在为运维工程师和DBA提供一份可落地的操作指南，解决<strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)</strong>在双向同步场景下遇到的“数据回环”问题。数据回环是指数据从节点A同步至节点B后，节点B又将其同步回节点A，导致数据重复或循环同步。本文基于<strong>Kingbase FlySync V001R006C003B20220107</strong>版本，详细讲解如何通过关键参数配置打破循环，确保数据链路稳定。

## 1. 操作目标与适用环境

在构建A端与B端的双向同步链路时，KFS会建立两条独立的数据传输路径：A->B 和 B->A。若不加控制，A产生的变更同步到B后，B会将其视为本地变更再次同步回A，形成死循环。

<strong>操作目标</strong>：通过配置防回环参数，确保节点在作为“从端（Slave）”接收数据时，不将接收到的变更再次写入日志供上游消费，从而阻断回环路径。

<strong>适用环境</strong>：
- <strong>软件版本</strong>：Kingbase FlySync V001R006C003B20220107。
- <strong>拓扑结构</strong>：双向同步（A<->B）。
- <strong>前置条件</strong>：A端和B端的KFS服务已安装并启动，基础数据已同步一致。

## 2. 环境准备与前置检查

在修改配置前，请确保运行环境满足以下要求，以避免因权限或版本问题导致配置失效。

### 2.1 权限与用户检查
KFS服务通常以专用用户（如 `kfs` 或 `root`）运行。请确认当前操作用户拥有 `flysync.ini` 及配置目录的读写权限。

### 2.2 链路状态确认
执行以下命令检查KFS服务状态，确保服务处于 `ONLINE` 状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：输出中各服务 `state` 显示为 `ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请先排查网络或服务异常，勿直接修改配置。

### 2.3 数据一致性校验
⚠️ <strong>警告</strong>：双向同步配置修改期间可能涉及服务重启。请确保A端和B端的初始数据已通过全量同步完成且一致，否则重启后可能触发全量重传，造成短暂的性能抖动。

## 3. 防回环配置详解

防回环的核心逻辑是<strong>区分源端（Source）和从端（Slave）的日志记录策略</strong>。在双向拓扑中，每个节点既是源也是从。为了防止B端将A端同步过来的数据再次同步回A端，必须配置B端在作为“从端”时，不记录接收到的更新日志。

### 3.1 关键参数说明
在KFS的Replicator配置中，使用以下参数控制从端是否将接收到的更新写入日志：
- <strong>参数名</strong>：`property=replicator.log.slave.updates=false`
- <strong>作用</strong>：当值为 `false` 时，从端（Slave）接收到的复制数据<strong>不会</strong>被再次日志化，从而不会被其他节点捕获，有效防止回环。

### 3.2 配置步骤

请在A端和B端的 `flysync.ini` 或对应的Replicator配置文件中，找到各自作为“从端”接收数据的部分进行配置。

#### 步骤 1：编辑B端配置（作为A的从端）
在B端的配置文件中，确保包含以下配置项。这表示B端在接收A端数据时，不记录日志。
```ini
[replicator]
# 防止将接收到的更新再次同步回源端
property=replicator.log.slave.updates=false
```

#### 步骤 2：编辑A端配置（作为B的从端）
同理，在A端的配置文件中，作为B端数据接收方，也需添加相同配置：
```ini
[replicator]
# 防止将接收到的更新再次同步回源端
property=replicator.log.slave.updates=false
```

<strong>注意</strong>：在双向同步中，A和B互为源和从。因此，<strong>两端都需要配置此参数</strong>，以确保各自作为“从端”时都能阻断回环。

#### 步骤 3：验证配置语法
修改配置后，使用 `fspm validate` 工具检查配置文件的语法正确性。
```bash
fspm validate
```
<strong>预期结果</strong>：命令执行无报错，输出显示 `Validation passed` 或类似成功提示。若报错，请检查拼写及缩进。

## 4. 验证与测试

配置生效后，必须通过实际数据变更验证防回环机制是否起作用。

### 4.1 服务重启
使配置生效，需重启KFS Replicator服务：
```bash
replicator stop
replicator start
```

### 4.2 功能验证测试

1.  <strong>在A端插入测试数据</strong>：
    在A端数据库中插入一条唯一标识的记录，例如 `Test_Ring_001`。
2.  <strong>观察B端同步</strong>：
    确认B端已同步到 `Test_Ring_001`。
3.  <strong>检查A端是否回环</strong>：
    观察A端数据库，确认 `Test_Ring_001` 没有因为B->A的同步而再次被插入或更新（即数据量未异常增加，日志中无重复处理记录）。
4.  <strong>反向测试</strong>：
    在B端插入 `Test_Ring_002`，确认A端同步成功，且A端日志中无B端同步数据的二次处理记录。

<strong>预期结果</strong>：A端和B端数据保持一致，且<strong>无重复数据插入</strong>，Replicator日志中未出现由对端同步过来的数据的二次日志记录。

## 5. 常见问题 (FAQ)

### Q：双向同步中，A和B都需要配置这个参数吗？
<strong>A</strong>：是的。因为在双向拓扑中，A是B的从端，B也是A的从端。双方作为“从端”接收数据时，都应关闭将接收到的更新日志化，以防止再次广播。

### Q：如果配置后数据不同步了怎么办？
<strong>A</strong>：首先检查参数拼写，确认是否误配在源端（Source）而非从端（Slave）。源端通常不应用此限制，否则无法捕获自身变更。若配置正确，请检查网络连接及数据库权限。

### Q：这个参数在其他KFS版本中是否通用？
<strong>A</strong>：证据仅支持 `V001R006C003B20220107`。其他版本可能使用不同参数或机制，请勿盲目套用。建议查阅对应版本的官方文档。

### Q：除了双向同步，级联同步需要此配置吗？
<strong>A</strong>：证据未涵盖级联同步。通常级联中，中间节点也需类似配置以防止回环，但具体参数需查阅对应文档。

### Q：启用此参数会影响同步性能吗？
<strong>A</strong>：证据未提及性能影响。通常关闭日志记录会减少磁盘I/O，可能轻微提升性能，但需监控同步延迟。

## 6. 最佳实践

- <strong>拓扑规划</strong>：在规划双向同步前，明确数据流向，避免形成多环。
- <strong>监控日志</strong>：定期监控Replicator日志，关注 `slave.updates` 相关警告或错误。
- <strong>版本管理</strong>：保持KFS组件版本一致，避免跨版本配置差异导致的问题。
- <strong>测试先行</strong>：在生产环境启用防回环配置前，务必在测试环境进行双向数据变更测试。

<strong>💡 建议</strong>：在配置防回环参数时，建议结合 `property=replicator.filter.replicate.do` 等过滤规则，精确控制需要同步的对象范围，进一步降低回环风险及性能开销。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
