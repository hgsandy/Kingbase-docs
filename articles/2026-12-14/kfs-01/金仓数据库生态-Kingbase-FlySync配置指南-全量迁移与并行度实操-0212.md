# 金仓数据库生态｜Kingbase FlySync配置指南：全量迁移与并行度实操

本文档旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的全量迁移配置及并行环境下的关键参数设置。适用环境为异构数据源（如多种主流关系型数据库）到金仓数据库（KingbaseES）的初始数据搬迁。通过正确配置，可实现存量数据的高效快照传输、并行处理及冲突解决，确保数据迁移任务的稳定执行。

## 环境准备与安装部署

在开始配置前，需确保源端数据库已开启必要的日志功能（如 MySQL 的 binlog 或 KingbaseES 的 WAL），并保证网络连通性。KFS 的安装与启动流程遵循标准命令行形态，具体步骤如下：

1. 解压安装包至目标服务器。
2. 在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
3. 执行校验命令：`fspm validate`（整行不带参数）。
4. 执行安装命令：`fspm install`。
5. 复制 `license.dat` 到 `install-directory` 目录。
6. 启动服务：`replicator start`。

<strong>预期结果</strong>：服务启动后，通过 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看状态，应显示 `state: ONLINE`。

<strong>验证方法</strong>：执行 `fsrepctl wait -state ONLINE -limit 60`，若命令在 60 秒内返回，则说明服务已成功上线。

⚠️ <strong>警告</strong>：请勿臆造 `start.sh` 或 `<安装包解压目录>/tools` 等路径；KFS 没有 `KFS_HOME` 或 `RMI_PORT` 等环境变量，配置均写在 `flysync.ini` 的 `[defaults]` 段中，由 `fspm install` 自动更新 profile-script。

## 全量迁移配置（KDTS 集成）

KFS 支持通过[金仓数据迁移工具 KDTS](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/) 实现高效的全量初始搬迁。该过程利用快照传输机制，将源库当前数据整体传输到目标系统进行加载。

<strong>操作步骤</strong>：
1. 使用 KDTS 工具连接源端数据库，创建迁移任务。
2. 配置目标端为 KingbaseES，选择“全量搬迁”模式。
3. 执行迁移任务，KDTS 会自动完成快照生成、传输与加载。

<strong>预期结果</strong>：存量数据完整迁移至目标库，迁移过程具备容错处理能力。

<strong>验证方法</strong>：对比源端与目标端的记录总数，确保数据一致。若迁移过程中出现个别错误，KFS 支持忽略错误继续搬迁，并将出错数据单独保存，便于后续进行二次搬迁。

## 并行处理与冲突解决

在分布式或多节点环境下，KFS 通过配置源端数据库节点的唯一标识来解决冲突，这是实现并行处理的关键。

<strong>关键配置</strong>：
在 `flysync.ini` 中，使用 `property=replicator.extractor.dbms.serverId` 参数指定源端节点的 ID。

<strong>配置示例</strong>：
```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
# 指定源端 MySQL 节点 serverId，要求必须唯一，不能重复
property=replicator.extractor.dbms.serverId=1001
```

<strong>预期结果</strong>：每个源端节点拥有唯一的 `serverId`，避免多节点同步时产生 ID 冲突，确保并行处理链路稳定。

<strong>验证方法</strong>：检查 `fsrepsvc.log`，确认无 `serverId conflict` 相关报错。若遇到与数据库冲突，可通过修改该参数值来解决。

<strong>💡 建议</strong>：在多节点环境中，务必确保所有节点的 `serverId` 全局唯一，这是并行同步稳定性的基础。

## 同步范围过滤

KFS 解析 DML 时，默认会解析所有表对象的 DML 语句。若需指定同步范围，可通过 `property=replicator.filter.replicate.do` 参数进行过滤。

<strong>配置示例</strong>：
```ini
[mysql_master]
# 仅同步 flysync 模式下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>预期结果</strong>：仅同步配置中指定的表对象，其他表对象的 DML 语句将被过滤，不进入同步链路。

<strong>验证方法</strong>：在源端执行非指定表的 DML 操作，观察目标端数据是否未发生变化。

## 常见问题

### Q：KFS 全量迁移是否支持断点续传？
A：KFS 配合 KDTS 进行全量迁移时，具备强大的容错处理能力，支持忽略错误继续搬迁。对于出错数据，可单独保存进行二次搬迁，间接实现了断点续传的效果。

### Q：如何配置 KFS 的并行度以提高迁移速度？
A：KFS 的并行处理能力主要通过配置源端数据库节点的唯一 `serverId` 来实现。在多节点环境下，确保每个节点配置唯一的 `serverId`，即可利用多节点并行传输能力。

### Q：配置 `serverId` 时如果重复了会有什么后果？
A：如果 `serverId` 重复，会导致同步冲突，KFS 无法正确区分数据源，可能导致同步中断或数据不一致。必须确保 `serverId` 全局唯一。

### Q：如何只同步特定表的数据，忽略其他表？
A：通过配置 `property=replicator.filter.replicate.do` 参数指定同步范围。例如 `property=replicator.filter.replicate.do=flysync.*` 仅同步指定模式下的表。

### Q：KFS 默认端口号是多少？如果端口被占用如何修改？
A：管控平台默认端口为 8089，服务中心默认端口为 8090，比对服务默认端口为 8091。RMI/JMX 端口为 11000/11001，KUFL 端口为 3112。若端口被占用，需在 `flysync.ini` 中自定义对应端口，并更新防火墙规则。

## 最佳实践

<strong>💡 建议</strong>：
1. <strong>全量迁移性能优化</strong>：全量搬迁对外口径为 文档给出的全量搬迁口径（基于 1C2G 环境的增量同步能力为 文档给出的吞吐口径/天，全量与增量指标不同，不可线性外推）。实际性能受硬件配置影响，建议根据现场资源评估迁移窗口。
2. <strong>并行配置规范</strong>：在多节点同步场景中，务必严格检查 `serverId` 的唯一性，并合理配置 `replicator.filter.replicate.do` 以缩小同步范围，减少不必要的网络开销。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
