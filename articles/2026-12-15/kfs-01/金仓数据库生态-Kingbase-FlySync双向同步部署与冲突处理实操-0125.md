# 金仓数据库生态｜Kingbase FlySync双向同步部署与冲突处理实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/37876745-4f36-4f90-93c8-aa4f6cb84e38.webp)

本文档旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的双向同步环境搭建。核心目标是通过建立两条互为源端和目标端的单向链路，实现数据库间的双向数据同步。在双向同步场景中，<strong>数据一致性</strong>与<strong>业务连续性</strong>是首要考量，本文将重点解决如何防止数据在节点间无限循环（防回环），以及如何配置自动冲突检测与处理策略，以应对双写场景下的数据冲突。

适用环境：已采购KFS的DBA和运维工程师，源端与目标端均为支持异构同步的关系型数据库（如MySQL、KingbaseES等），网络互通且具备相应数据库权限。

## 1. 环境准备

在开始部署前，需确保基础环境满足KFS运行要求。双向同步拓扑通常涉及两个独立的数据库实例，分别作为源端和目标端。

<strong>前置检查清单：</strong>
1.  <strong>网络连通性</strong>：确保源端与目标端服务器之间网络互通，且防火墙已开放KFS所需的端口（如RMI端口、KUFL端口及管控平台端口）。
2.  <strong>数据库权限</strong>：源端数据库需具备读取权限（如`REPLICATION`、`SUPERUSER`或特定表的`SELECT/INSERT/UPDATE/DELETE`权限）；目标端需具备写入权限。
3.  <strong>组件安装</strong>：确保两端服务器已解压KFS安装包，并拥有安装用户（如`kfs`用户）的操作权限。

<strong>预期结果</strong>：两端服务器时间同步，数据库连接正常，KFS安装包已解压至指定目录。

## 2. 安装部署

KFS的双向同步并非单一组件的“双向模式”，而是通过<strong>建立两条互为源端和目标端的一对一数据链路</strong>来实现。这意味着你需要在两台服务器上分别安装并配置KFS服务。

<strong>步骤 1：安装KFS服务</strong>
在源端和目标端服务器上，分别执行以下安装命令。确保在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。

```bash
# 假设安装包已解压至 /opt/kfs
cd /opt/kfs
# 执行安装命令，根据提示完成初始化
fspm install
```

<strong>步骤 2：配置双向链路</strong>
在源端服务器（Server A）上，配置目标为Server B的数据库；在目标端服务器（Server B）上，配置目标为Server A的数据库。

*   <strong>Server A (`flysync.ini`)</strong>：配置 `[mysql_master]` 为源，指向Server B的数据库作为目标。
*   <strong>Server B (`flysync.ini`)</strong>：配置 `[kes_slave]` 为源，指向Server A的数据库作为目标。

<strong>步骤 3：启动服务</strong>
复制 `license.dat` 到安装目录后，启动服务。

```bash
# 启动 replicator 服务
replicator start
```

<strong>预期结果</strong>：两端服务均成功启动，无报错信息。

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

## 3. 配置步骤

双向同步的核心难点在于<strong>防回环</strong>和<strong>冲突处理</strong>。KFS内置了自动冲突检测能力，但具体策略需通过配置显式指定。

### 3.1 防回环配置

为防止数据在两个节点间无限循环，必须配置防回环参数。

<strong>关键配置</strong>：
在 `flysync.ini` 的 `[defaults]` 或对应服务段中，添加以下参数：

```ini
property=replicator.log.slave.updates=false
```

<strong>作用说明</strong>：该参数用于禁止从库更新日志中的主键更新传播，从而避免数据在双向链路中形成环路。

<strong>预期结果</strong>：配置生效后，KFS将自动识别并丢弃由对端同步过来的、可能导致回环的更新操作。

### 3.2 冲突处理策略配置

在双向同步或数据汇聚场景中，两端可能同时修改同一行数据，产生双写冲突。KFS支持<strong>自动冲突检测</strong>，但处理策略（如跳过、覆盖、告警）需根据业务需求配置。

<strong>配置示例</strong>：
在 `flysync.ini` 中配置冲突处理规则。虽然具体策略名称可能因版本而异，但通常通过 `property` 参数定义。

```ini
# 示例：配置冲突处理策略
# 注意：具体策略值需参考对应版本的官方文档，此处仅为配置结构示例
property=replicator.filter.conflict.action=skip
```

<strong>说明</strong>：
- <strong>冲突识别</strong>：KFS通过比对主键或唯一索引自动检测冲突。
- <strong>处理逻辑</strong>：根据配置，系统可对同步失败的操作进行进一步处理，如跳过冲突记录、以源端为准覆盖、或以目标端为准保留。

<strong>预期结果</strong>：当发生双写冲突时，KFS将根据配置的策略执行相应操作，并记录日志。

<strong>验证方法</strong>：
查看日志文件 `fsrepsvc.log` 或 `failure_record_file.log`，确认是否有冲突处理记录。

## 4. 验证测试

部署完成后，必须进行严格的验证，确保双向同步连通性及冲突处理机制生效。

<strong>步骤 1：连通性测试</strong>
在源端插入一条数据，检查目标端是否同步；在目标端插入一条数据，检查源端是否同步。

<strong>步骤 2：冲突模拟测试</strong>
1.  在两端同时修改同一行数据的主键或唯一索引字段。
2.  观察目标端数据状态是否符合预期策略（如是否被覆盖或跳过）。
3.  检查KFS日志中的冲突处理记录。

<strong>步骤 3：回环检测验证</strong>
持续进行双向数据更新，观察是否出现重复数据插入或同步停滞。

<strong>预期结果</strong>：
- 双向数据同步正常，无重复数据。
- 冲突发生时，系统按配置策略处理，<strong>保障业务连续性和数据一致性</strong>。

<strong>验证方法</strong>：
执行 `fsrepctl wait -state ONLINE -limit 60`，确认服务状态稳定。检查 `appliedLastSeqno` 增长正常，`appliedLatency` 在合理范围内。

## 5. 常见问题

### Q: 双向同步中数据不一致如何处理？
A: 首先检查KFS日志中的冲突处理记录，确认是否因冲突策略导致数据未同步。若需人工干预，可暂停同步链路，手动修正数据后重启同步。

### Q: 如何判断是配置错误导致的同步失败还是真实业务冲突？
A: 查看 `failure_record_file.log`。若日志中明确标记为 `conflict` 或类似关键词，则为业务冲突；若为连接超时或权限错误，则为配置或网络问题。

### Q: 防回环参数修改后是否需要重启服务？
A: 是的，修改 `flysync.ini` 中的核心参数后，需重启 `replicator` 服务以生效。

### Q: 冲突处理对同步性能有何影响？
A: 自动冲突检测会引入少量CPU开销，但通常可忽略不计。具体性能影响需参考具体版本的性能基准测试文档。

### Q: 日志中如何排查冲突记录？
A: 检查 `fsrepsvc.log` 和 `failure_record_file.log`，搜索 `conflict` 或 `skip` 等关键词。

## 6. 最佳实践

💡 <strong>建议</strong>：
1.  <strong>拓扑结构</strong>：双向同步推荐采用<strong>双节点星型拓扑</strong>，避免复杂网状结构，以降低冲突概率和管理复杂度。
2.  <strong>策略选择</strong>：若业务要求强一致性，建议选择“以源端为准”或“人工介入”策略；若允许最终一致性，可选择“跳过”或“以目标端为准”。
3.  <strong>监控告警</strong>：配置KFS管控平台的告警规则，对 `state: ERROR` 或冲突频率突增进行实时监控，确保问题及时发现。

<strong>注意</strong>：KFS版本序列与数据库产品相互独立，具体配置参数请以对应版本的官方文档为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
