# 金仓数据库生态｜Kingbase FlySync高级参数配置与运维实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0113ba51-eabd-424d-a0c5-e0ed550d35a1.webp)

本文旨在为已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师提供一套<strong>可落地的精细化配置指南</strong>。在基础环境部署完成后，面对生产环境中复杂的同步需求（如指定表同步、[HA高可用容错](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/haoverview/haoverview-03)、异常恢复），仅靠默认配置往往无法满足稳定性与性能要求。本文将通过具体的参数配置、命令操作及验证方法，帮助读者掌握KFS的高级运维能力，确保数据同步链路的<strong>高可用与高可靠</strong>。

## 1. 操作目标与适用环境

本指南的核心目标是解决KFS部署后的<strong>精细化控制问题</strong>。通过配置高级参数，实现同步范围的精确过滤、HA集群的自动故障转移以及同步异常的自动恢复与跳过。

<strong>适用环境：</strong>
- 已完成KFS基础组件安装与初始化的生产或准生产环境。
- 源端与目标端数据库网络连通性正常，且已创建具备相应权限的同步用户。
- 读者需具备Linux命令行操作能力及基础数据库管理知识。

## 2. 环境准备与前置检查

在配置高级参数前，必须确保基础环境符合以下要求，否则高级参数可能无法生效或引发冲突。

1.  <strong>服务状态确认</strong>：确保KFS基础服务已安装，且`fspm validate`校验通过。
2.  <strong>权限检查</strong>：同步用户需具备源端指定表的`SELECT`权限及目标端对应对象的`INSERT/UPDATE/DELETE`权限。
3.  <strong>端口连通性</strong>：确认源端数据库端口、KFS的KUFL端口（默认3112）及管控平台端口（默认8089）在防火墙策略中已开放。

> 💡 <strong>建议</strong>：在修改任何同步范围或HA参数前，建议先在测试环境验证配置文件的语法正确性，避免直接在生产环境重启服务导致的中断。

## 3. 安装部署回顾（简述）

虽然本文聚焦于高级参数，但所有高级配置均依赖于正确的安装链路。请确保您已完成以下标准步骤：
1.  解压安装包，在安装用户 `$HOME` 目录下编写 `flysync.ini`。
2.  执行 `fspm validate` 校验配置文件。
3.  执行 `fspm install` 安装服务。
4.  复制 `license.dat` 至安装目录。
5.  执行 `replicator start` 启动服务。

若基础安装未完成，高级参数配置将无从谈起。

## 4. 配置步骤：高级参数详解

KFS的高级参数主要分布在 `flysync.ini` 中，涵盖同步范围过滤、HA集群配置及容错策略。

### 4.1 同步范围过滤配置（Filter）

默认情况下，KFS会解析所有表对象的DML语句。若需仅同步特定业务表，需配置过滤参数。

<strong>场景</strong>：仅同步 `flysync` 库下的所有表，忽略其他库。

<strong>配置操作</strong>：
在 `flysync.ini` 的对应服务段（如 `[mysql_master]`）中添加或修改以下参数：

```ini
[mysql_master]
# ... 其他基础配置 ...
# 指定同步范围：flysync库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>验证方法</strong>：
启动服务后，观察 `replicator-user.log`。若配置成功，日志中应仅出现 `flysync` 库下表的解析记录，其他库的表不应出现在同步解析日志中。

### 4.2 HA集群与容错配置

在高可用（HA）架构下，KFS通过配置节点优先级和自动恢复策略来确保服务连续性。

<strong>场景</strong>：构建双机热备同步链路，当主节点故障时，自动切换至备节点。

<strong>关键参数说明</strong>：

1.  <strong>节点优先级配置</strong>：
    格式为 `IP:Port::Priority`。数字越大，优先级越高，KFS-HA会自动选择优先级高的节点作为主机。
    ```ini
    # 示例：目标端集群配置
    repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
    repl_ha_local_cluster_node_id=DB_HOST:8081::100
    ```

2.  <strong>自动恢复策略</strong>：
    控制HA故障转移时的重试行为。
    ```ini
    # 自动恢复最大尝试次数（示例值，默认可能不同，请以实际环境为准）
    repl_auto_recovery_max_attempts=100
    # 恢复延迟间隔
    repl_auto_recovery_delay_interval=10s
    # 重置间隔
    repl_auto_recovery_reset_interval=300s
    ```

3.  <strong>KV前缀一致性</strong>：
    `property=ha.KVPrefix=前缀名`。此参数用于存储时判断前缀，<strong>源端和目标端必须严格保持一致</strong>，否则会导致数据不一致或同步失败。

4.  <strong>远程序列化检查</strong>：
    ```ini
    # 远程序列化检查最大尝试次数
    property=replicator.extractor.kufl-remote.maxAttempts=2
    ```

<strong>验证方法</strong>：
模拟主节点（高优先级节点）宕机，观察VIP（虚拟IP）是否漂移至备节点，并检查 `fsrepsvc.log` 中是否有自动切换的日志记录。

## 5. 验证测试：服务状态与链路检查

配置完成后，需通过命令行工具验证服务状态及高级运维能力。

### 5.1 服务状态管理

KFS提供了丰富的服务管理命令，用于处理服务异常。

-   <strong>查询服务状态</strong>：
    使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务详情。
    <strong>预期结果</strong>：正常服务状态应显示 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，则需进一步排查。

-   <strong>上线/下线操作</strong>：
    -   对状态为“异常”的服务执行<strong>上线</strong>操作。
    -   对状态为“正常”的服务执行<strong>下线</strong>操作。
    -   对状态为“正常-正在连接源端”的服务可执行上线或下线。

-   <strong>重置服务</strong>：
    对运行异常的服务执行<strong>重置</strong>操作，以清除临时状态。

> ⚠️ <strong>警告</strong>：重置服务可能导致短暂的同步中断，请在业务低峰期操作，并确保目标端数据一致性已得到保障。

### 5.2 同步范围变更与断点续传

-   <strong>在线变更同步范围</strong>：
    对服务角色为“正常”的服务，支持在线变更同步范围（如增加或减少同步表）。此操作无需重启服务。
    <strong>验证</strong>：变更后，检查日志确认新配置的表开始被解析，旧配置的表停止解析。

-   <strong>断点启动</strong>：
    对服务角色为“源端”的服务，支持<strong>断点启动</strong>操作。这允许服务从上次停止的位置继续同步，而非从头开始。
    <strong>适用场景</strong>：网络中断恢复后，避免重复同步大量数据。

-   <strong>重试上线</strong>：
    对启动失败的服务，可使用<strong>重试上线</strong>命令，尝试重新建立连接。

### 5.3 异常处理配置

-   <strong>跳过错误继续同步</strong>：
    当遇到非致命错误（如单行数据格式异常）时，可配置跳过该错误继续同步后续数据，避免整个链路阻塞。
    <strong>操作</strong>：通过管理界面或命令行配置跳过特定错误类型。

-   <strong>忽略故障提示</strong>：
    配置忽略某个特定故障且不再提示，避免日志文件中充斥着重复的错误信息，便于排查关键问题。

## 6. 常见问题（FAQ）

### Q：KFS中如何配置只同步特定库下的特定表，而不同步其他表？
A：在 `flysync.ini` 的源端配置段中，设置 `property=replicator.filter.replicate.do=数据库名.表名`。例如 `property=replicator.filter.replicate.do=flysync.user_info` 表示仅同步 `flysync` 库下的 `user_info` 表。若需同步多个表，可使用通配符或逗号分隔（具体语法需参考对应版本文档）。

### Q：在HA集群配置中，`nodeId` 的优先级数值越大代表主机优先级越高吗？
A：是的。KFS-HA默认选择优先级数值较大的节点作为主机。例如 `DB_HOST:8081::100` 的优先级高于 `DB_HOST:8081::90`。

### Q：`ha.KVPrefix` 参数在源端和目标端的配置有什么特殊要求？
A：`ha.KVPrefix` 用于存储时判断前缀，<strong>源端和目标端必须配置完全一致的值</strong>。如果不一致，会导致HA集群无法正确识别数据归属，引发同步错误或数据不一致。

### Q：当同步服务出现“异常”状态时，有哪些标准的恢复操作流程？
A：标准流程为：1. 使用 `fsrepctl services` 查看具体错误日志；2. 尝试执行<strong>重置服务</strong>操作以清除临时状态；3. 若重置无效，检查网络及数据库连通性后，执行<strong>重试上线</strong>或<strong>断点启动</strong>；4. 若仍失败，考虑<strong>跳过错误</strong>继续同步或手动介入修复数据。

### Q：如何确认HA节点的优先级是否生效？
A：查看 `fsrepsvc.log` 或执行 `fsrepctl -service <服务名> status`。在HA切换日志中，应能看到系统根据优先级选择了高优先级节点作为Master。也可通过模拟低优先级节点宕机，观察高优先级节点是否成功接管。

## 7. 最佳实践

-   <strong>参数一致性检查</strong>：在HA部署中，务必在部署脚本中加入 `ha.KVPrefix` 的一致性校验，防止人为配置错误。
-   <strong>定期刷新列表</strong>：建议定期执行刷新同步程序服务列表的操作，及时发现并处理“异常”状态的服务，避免故障累积。
-   <strong>变更窗口管理</strong>：虽然KFS支持在线变更同步范围，但在高负载时段进行此类操作仍可能引起短暂的CPU或IO波动，建议在业务低峰期进行大规模范围变更。
-   <strong>日志监控</strong>：重点关注 `replicator-user.log` 中的错误码，结合“跳过错误”配置，实现<strong>自动化故障恢复</strong>，减少人工干预成本。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
