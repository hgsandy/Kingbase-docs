# 金仓数据库生态｜Kingbase FlySync 数据同步范围过滤与 HA 集群隔离配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0eb5d9b0-a84c-4bd2-a255-66fc06234eee.webp)

本文档旨在指导运维工程师配置电科金仓异构数据同步软件[Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）中的<strong>数据同步范围过滤</strong>与<strong>HA集群通信隔离</strong>机制。在异构数据同步场景中，常需将特定数据库实例或表对象从同步链路中剔除，或仅允许特定实例参与集群通信。这种通过配置实现“排除特定对象/实例”或“隔离特定通信路径”的操作，即为本指南所指的隔离配置。

我们将基于 `flysync.ini` 中的过滤参数与 HA 集群的网络配置，完成从环境准备、安装部署到配置生效、验证测试的全流程操作。通过精确控制同步范围与集群节点通信，确保数据同步的精准性与高可用集群的稳定性。

## 1. 操作目标

### 1.1 目标说明
本操作的核心目标是实现<strong>数据同步的精准过滤</strong>与<strong>HA集群通信的隔离</strong>。
1.  <strong>同步范围隔离</strong>：通过配置 `replicator.filter.replicate.do` 参数，实现“反向”逻辑，即仅同步指定库下的特定表对象，而排除其他无关对象。这避免了全量同步带来的网络带宽浪费与目标库存储压力。
2.  <strong>集群通信隔离</strong>：在 HA 集群部署中，通过配置 `repl_ha_local_cluster_server_lists` 等参数，明确指定参与选主的节点列表，隔离未配置或故障节点，确保集群脑裂防护与主备切换的可靠性。

### 1.2 适用场景
- <strong>多业务库隔离</strong>：源端数据库包含多个业务库，仅需同步核心业务库（如 `flysync` 库）的数据，需隔离非核心库的同步。
- <strong>HA 集群节点管理</strong>：在由多台机器组成的 HA 集群中，需将特定机器（如测试机或故障机）从同步主集群中隔离，仅保留生产节点参与选主。
- <strong>网络策略限制</strong>：在防火墙严格限制的环境中，需确保 KFS 实例间的 RMI、Kufl 及 HA 通信端口（11000、3112、8081）仅对授权 IP 开放。

## 2. 环境准备

### 2.1 系统要求与版本适配
- <strong>操作系统</strong>：Linux（CentOS 7.6+ 或 Ubuntu 18.04+）。
- <strong>KFS 版本</strong>：请依据实际采购版本部署。若知识库无明确版本证据，不写具体版本号，仅描述通用配置逻辑。
- <strong>资源要求</strong>：
  - <strong>增量同步能力</strong>：在 1C2G 环境下，增量同步能力约为 文档给出的吞吐口径B/天。
  - <strong>全量搬迁能力</strong>：对外口径为 200GB/小时。
  - <strong>注意</strong>：性能指标受硬件配置、网络带宽及源端数据库负载影响，<strong>不得承诺线性外推</strong>，具体性能需结合现场环境测试确认。

### 2.2 前置检查清单（端口与网络）
在配置反向隔离前，必须确保以下默认端口在防火墙中正确开放或隔离：
1.  <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于 KFS 实例间的远程管理通信。
2.  <strong>Kufl 端口</strong>：默认 <strong>3112</strong>，用于源端/目标端数据捕获与分发。
3.  <strong>HA 集群通信端口</strong>：默认 <strong>8081</strong>，用于 HA 集群节点间的心跳与状态同步。
4.  <strong>管控平台端口</strong>：默认 <strong>8089</strong>。
5.  <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
6.  <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

⚠️ <strong>警告</strong>：若防火墙阻挡了 8081 端口，HA 集群节点间心跳将失败，可能导致集群分裂脑或主备切换异常。请务必确保集群节点间 8081 端口双向可达。

## 3. 安装部署

### 3.1 基础组件安装
1.  解压安装包至指定目录。
2.  在安装用户 `$HOME` 下创建 `flysync.ini` 配置文件。
3.  执行 `fspm validate` 校验配置文件语法（整行不带参数）。
4.  执行 `fspm install` 安装服务。
5.  复制 `license.dat` 到安装目录 `install-directory`。

### 3.2 实例初始化
1.  启动服务：`replicator start`。
2.  验证服务状态：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
3.  <strong>预期结果</strong>：看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查日志 `fsrepsvc.log` 或 `replicator-user.log`。

## 4. 配置步骤：反向隔离实现

### 4.1 核心配置文件解析
KFS 的核心配置位于 `flysync.ini`。配置分为 `[defaults]` 全局参数与 `[mysql_master]`、`[kes_slave]` 等具体服务段。
- <strong>`[defaults]`</strong>：定义安装目录、RMI 端口、HA 集群模式等全局参数。
- <strong>服务段</strong>：定义源端（master）与目标端（slave）的连接信息、同步用户及过滤规则。

### 4.2 配置同步范围过滤（反向隔离核心）
要实现“反向隔离”（即排除非目标对象，仅同步特定对象），需修改目标端服务段（如 `[kes_slave]`）的过滤参数。

<strong>操作步骤</strong>：
1.  编辑 `flysync.ini`，找到目标端服务段（例如 `[kes_slave]`）。
2.  添加或修改 `property=replicator.filter.replicate.do` 参数。
3.  使用正则表达式指定需同步的对象。例如，仅同步 `flysync` 库下的所有表：
    ```ini
    [kes_slave]
    role=slave
    master=DB_HOST
    # ... 其他配置 ...
    # 关键配置：仅同步 flysync 库下的所有表对象 DML
    property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
    ```
4.  <strong>预期结果</strong>：KFS 将仅捕获并同步 `flysync` 库下的表变更，其他库（如 `test_db`）的变更将被“隔离”（忽略）。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围必须由 `property=replicator.filter.replicate.do` 控制。

### 4.3 HA 集群节点通信隔离配置
在 HA 集群中，通过配置 `repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 实现节点通信隔离。

<strong>操作步骤</strong>：
1.  在 `[defaults]` 段中配置目标端集群成员：
    ```ini
    [defaults]
    repl_ha_cluster_mode=true
    # 目标端集群成员列表：IP:端口::优先级
    repl_ha_local_cluster_group_id=kfsha_target
    repl_ha_local_cluster_server_lists=DB_HOST:8081::100
    repl_ha_local_cluster_node_id=DB_HOST:8081::100
    ```
2.  配置源端集群成员：
    ```ini
    repl_ha_master_cluster_group_id=kfsha_source
    repl_ha_master_cluster_server_lists=DB_HOST:8081::100
    ```
3.  <strong>隔离逻辑</strong>：
    - 仅将 `repl_ha_local_cluster_server_lists` 中列出的节点视为目标集群成员。
    - 未列入该列表的节点将被隔离，不参与目标集群的选主与数据同步。
    - <strong>注意</strong>：HA 至少需要 2 台机器加 1 个可 ping 通的虚拟节点。虚拟节点 `nodeId` 的端口应写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。

### 4.4 配置生效与重载
1.  保存 `flysync.ini` 文件。
2.  重启 KFS 服务以加载新配置：`replicator stop` 然后 `replicator start`。
3.  <strong>预期结果</strong>：服务启动后，通过 `fsrepctl -service <服务名> status` 确认 `state: ONLINE`。

## 5. 验证测试

### 5.1 同步链路验证
1.  在源端 `flysync` 库中创建测试表并插入数据。
2.  在目标端检查数据是否同步。
3.  在源端其他非 `flysync` 库中插入数据。
4.  <strong>预期结果</strong>：目标端仅出现 `flysync` 库的数据，其他库数据被成功隔离。

### 5.2 隔离效果验证
1.  查看日志文件 `replicator-user.log` 或 `fsrepsvc.log`。
2.  搜索关键词 `filter` 或 `replicate`。
3.  <strong>预期结果</strong>：日志中应显示已加载的过滤规则，如 `Filter rule applied: flysync.*`。若配置错误，日志中可能出现 `No matching rule` 或同步延迟激增。

## 6. 常见问题

### Q: KFS 中“反向隔离”具体如何配置？是排除特定表还是排除特定实例？
A: KFS 主要通过 `replicator.filter.replicate.do` 参数配置同步范围。若要实现“反向”隔离（即排除某些表），需配置为排除规则或确保包含规则仅覆盖目标表。具体语法参考官方文档关于 `replicate.do` 的正则表达式用法。

### Q: 配置反向隔离后，如何确认 KFS 实例是否正在应用该过滤规则？
A: 查看 KFS 实例的日志文件，搜索关键词 "filter" 或 "replicate"，确认日志中显示已加载的过滤规则。同时，对未被隔离的表进行 DML 操作，观察同步链路中是否有对应记录生成。

### Q: KFS HA 集群中，节点间通信端口 8081 被防火墙阻挡，会导致什么后果？
A: HA 集群节点间心跳和状态同步将失败，可能导致集群分裂脑或主备切换异常。需确保防火墙允许 8081 端口在集群节点间双向通信。

### Q: 修改 `replicator.filter.replicate.do` 参数后，是否需要重启 KFS 服务？
A: 通常建议重启 KFS 实例以确保配置完全加载。部分版本可能支持热重载，但为稳妥起见，生产环境建议先停止服务，修改配置，再启动服务，并观察日志无报错。

### Q: KFS 的 RMI 端口 11000 和 Kufl 端口 3112 在反向隔离配置中起什么作用？
A: 这两个端口主要用于 KFS 内部组件通信和外部管理连接，与数据同步的“反向隔离”逻辑无直接关联。但在配置网络隔离时，需确保这些端口在安全策略中不被错误阻断，以免影响管理功能。

## 7. 最佳实践

### 7.1 配置备份与版本管理
每次修改 `flysync.ini` 前，务必备份原文件。建议使用版本控制系统管理配置文件，以便在配置错误导致同步中断时快速回滚。

### 7.2 性能优化建议
- <strong>正则表达式效率</strong>：`replicator.filter.replicate.do` 使用正则表达式，过于复杂的正则可能导致 CPU 开销增加。建议尽量使用简单的模式匹配（如 `db.table`）。
- <strong>过滤规则位置</strong>：确保过滤规则配置在正确的服务段（源端或目标端），通常建议在目标端进行最终过滤，以减少网络传输。

### 7.3 监控与告警
- <strong>监控指标</strong>：关注 `appliedLastSeqno` 的增长与 `appliedLatency`。若隔离配置生效，非目标库的延迟应无显著变化，目标库延迟应正常。
- <strong>告警配置</strong>：对 `state: OFFLINE` 或 `state: ERROR` 设置告警，以便及时发现因隔离配置错误导致的同步中断。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
