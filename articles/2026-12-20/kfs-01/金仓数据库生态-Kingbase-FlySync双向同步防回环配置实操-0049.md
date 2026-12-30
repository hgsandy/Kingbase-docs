# 金仓数据库生态｜Kingbase FlySync双向同步防回环配置实操

本文旨在指导运维工程师在电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)中配置双向同步链路，并通过关键参数防止数据回环。本操作基于 KFS V001R006C003B20220107 版本，适用于需要在两个独立数据库节点间进行实时双向数据同步的场景。

## 操作目标与原理

在双向同步架构中，数据需要从节点 A 同步到节点 B，同时也需要从节点 B 同步到节点 A。这种互为源端和目标端的拓扑结构极易引发“数据回环”问题：即 A 端产生的变更同步到 B 端后，B 端若再次将该变更作为源数据同步回 A 端，导致数据重复或主键冲突。

KFS 的防回环机制核心在于<strong>切断二次同步路径</strong>。通过建立两条独立的一对一单向同步链路（A->B 和 B->A），并在<strong>接收端</strong>（即作为目标端的节点）配置特定参数，禁止同步服务将自身作为源端捕获到的变更再次写入自身的 redo log。这样，即使数据从 A 到达 B，B 端也不会将其视为新的源变更进行反向同步，从而确保数据一致性。

## 环境准备与前置检查

在开始配置前，必须确认环境满足双向同步的基础要求。

1. <strong>适用版本确认</strong>
   本指南基于 Kingbase FlySync V001R006C003B20220107 版本。若使用其他版本，请务必查阅对应版本的官方文档确认参数兼容性。

2. <strong>网络与端口规划</strong>
   确保节点 A 和节点 B 之间的网络互通。双向同步需要建立两条独立的链路，因此需要规划以下端口资源：
   - <strong>KUFL 端口</strong>：用于源端与目标端之间的数据抽取与推送，默认端口为 3112。
   - <strong>RMI 端口</strong>：用于服务间通信，默认端口为 11000。
   - <strong>管控平台端口</strong>：默认端口为 8089。

   确保防火墙已放行这些端口，避免同步链路建立失败。

## 安装部署与基础配置

假设我们有两个节点：节点 A（IP: DB_HOST）和节点 B（IP: DB_HOST）。两者均已完成 KFS 的基础安装，并配置了 `flysync.ini`。

### 1. 节点 A 配置（作为 B 的源端）

在节点 A 的 `flysync.ini` 中，定义一个指向节点 B 的同步任务。

```ini
[mysql_to_ks]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
```

### 2. 节点 B 配置（作为 A 的源端）

在节点 B 的 `flysync.ini` 中，定义一个指向节点 A 的同步任务。

```ini
[ks_to_mysql]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

## 防回环关键配置步骤

这是防止数据回环的核心环节。必须在<strong>目标端</strong>配置防回环参数。

### 1. 配置节点 A（作为 B 的目标时）

当节点 B 的数据同步到节点 A 时，节点 A 是目标端。需要在节点 A 的 `flysync.ini` 中，针对接收 B 端数据的同步任务配置防回环参数。

在节点 A 的 `flysync.ini` 中，找到接收 B 端数据的任务段（例如 `[ks_to_mysql]`），添加以下配置：

```ini
[ks_to_mysql]
# ... 其他配置 ...
# 关键防回环配置：禁止将自身捕获的更新再次同步
property=replicator.log.slave.updates=false
```

<strong>预期结果</strong>：节点 A 在接收来自节点 B 的数据变更时，不会将这些变更视为本地源数据再次同步出去。

### 2. 配置节点 B（作为 A 的目标时）

同理，当节点 A 的数据同步到节点 B 时，节点 B 是目标端。需要在节点 B 的 `flysync.ini` 中，针对接收 A 端数据的同步任务配置防回环参数。

在节点 B 的 `flysync.ini` 中，找到接收 A 端数据的任务段（例如 `[mysql_to_ks]`），添加以下配置：

```ini
[mysql_to_ks]
# ... 其他配置 ...
# 关键防回环配置：禁止将自身捕获的更新再次同步
property=replicator.log.slave.updates=false
```

<strong>预期结果</strong>：节点 B 在接收来自节点 A 的数据变更时，不会将这些变更视为本地源数据再次同步出去。

### 3. 参数解析

`property=replicator.log.slave.updates=false` 的作用是禁用同步服务将自身作为源端捕获到的变更再次写入自身的 redo log。在双向同步中，这有效地<strong>切断了回环路径</strong>，确保数据只沿指定方向流动一次。

## 验证测试

配置完成后，必须通过以下步骤验证同步链路是否正常工作且无回环现象。

### 1. 启动同步进程并检查状态

在节点 A 和节点 B 上分别启动同步服务，并检查状态是否为 `ONLINE`。

```bash
# 在节点 A 和节点 B 上执行
replicator start
fsrepctl services
```

<strong>预期结果</strong>：输出中应显示相关服务的 `state: ONLINE`。

### 2. 数据一致性验证

- <strong>写入 A 查 B</strong>：在节点 A 的数据库中插入一条测试记录，然后在节点 B 中查询该记录是否存在。
- <strong>写入 B 查 A</strong>：在节点 B 的数据库中插入一条测试记录，然后在节点 A 中查询该记录是否存在。

<strong>预期结果</strong>：两条链路的数据均能实时同步，且数据内容一致。

### 3. 回环阻断验证

- 在节点 A 插入一条新记录。
- 等待同步完成后，检查节点 A 中该记录的数量。
- 在节点 B 插入一条新记录。
- 等待同步完成后，检查节点 B 中该记录的数量。

<strong>预期结果</strong>：每条记录在各自节点中<strong>只存在一份</strong>，没有出现因回环导致的重复记录。如果防回环配置生效，节点 A 不会收到来自节点 B 的“自己之前插入的数据”的回环副本。

## 常见问题与排查

### Q：KFS 双向同步中，`replicator.log.slave.updates` 参数应该设置在源端还是目标端？
A：该参数必须设置在<strong>目标端</strong>（即接收数据的一方）。在双向同步中，每个节点既是源端也是目标端，因此需要在每个节点的 `flysync.ini` 中，针对其作为目标端的同步任务配置此参数。

### Q：如果我只配置了单向同步，是否需要设置防回环参数？
A：不需要。单向同步只有一条数据流动路径，不存在回环风险。防回环参数仅在双向同步或复杂多源同步场景中需要配置。

### Q：配置防回环后，如果业务需要双向写入，是否会互相冲突？
A：防回环参数仅控制同步服务是否将捕获的变更再次同步，<strong>不控制业务层的写入冲突</strong>。如果两个节点同时写入同一行数据，仍可能产生业务逻辑冲突。建议在应用层或数据库层设置主键冲突处理策略（如忽略、覆盖或报错）。

### Q：如何确认防回环参数已生效且未报错？
A：检查同步日志文件（如 `fsrepsvc.log`），确认没有因回环导致的重复插入错误或主键冲突错误。同时，通过数据比对工具验证两端数据的一致性。

### Q：不同版本的 KFS 中，防回环参数的名称或位置是否有变化？
A：不同版本可能存在差异。本指南基于 V001R006C003B20220107 版本。若使用其他版本，请务必查阅对应版本的官方文档确认参数兼容性。

## 最佳实践

💡 <strong>建议</strong>：在配置双向同步前，务必在测试环境中充分验证防回环机制的有效性。建议在业务低峰期进行首次全量同步，并密切监控同步延迟和数据一致性。

💡 <strong>建议</strong>：定期备份 `flysync.ini` 配置文件，并在每次修改后使用 `fspm validate` 命令校验配置文件的语法正确性，避免因配置错误导致同步中断。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
