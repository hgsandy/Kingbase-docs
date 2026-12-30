# 金仓数据库生态｜Kingbase FlySync 断点续传配置与故障恢复实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a076e848-ce9f-43d0-996d-c7e8c4f014b3.webp)

本文旨在指导已采购电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的 DBA 和运维工程师，在 Linux/Unix 环境下配置和验证 KFS 的断点续传机制。KFS 作为独立于数据库运行的数据同步软件，具备高容错能力，能在源端/目标端服务器故障、数据库故障、网络中断或同步程序故障等异常场景下，自动重启或重连并从断点处继续解析/同步，保证数据不重复、不丢失。本指南基于官方技术资料编写，适用于需要保障数据连续性的生产环境。

## 1. 环境准备与安装验证

在配置断点续传前，需确保运行环境稳定。KFS 依赖稳定的日志存储和元数据存储环境，建议检查操作系统内核版本是否符合 KFS 安装要求，并确保源端和目标端数据库的网络连通性及同步用户权限正常。

<strong>步骤 1：解压与安装 KFS 软件包</strong>

使用具有安装权限的用户登录服务器，解压 KFS 安装包。在安装用户 `$HOME` 目录下初始化运行环境，编写 `flysync.ini` 配置文件。

```bash
# 示例：解压安装包
tar -zxvf kfsversion.tar.gz

# 进入安装目录
cd install-directory
```

<strong>步骤 2：初始化配置与校验</strong>

在 `flysync.ini` 中配置基础参数，包括安装目录、RMI 端口及同步链路信息。执行 `fspm validate` 命令校验配置文件的语法正确性，该命令仅校验 `flysync.ini`，不带其他参数。

```bash
# 校验配置
fspm validate
```

<strong>预期结果</strong>：校验通过无报错。

<strong>步骤 3：安装与启动服务</strong>

执行 `fspm install` 安装服务，复制 `license.dat` 到安装目录，启动复制器服务。

```bash
# 安装服务
fspm install

# 启动复制器
replicator start
```

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认服务状态显示为 `state: ONLINE`。同时执行 `kfs --version` 确认版本及特性支持情况，确保所购版本（如企业版）包含断点续传特性。

## 2. 断点续传机制配置

KFS 的断点续传能力主要依赖于对源端数据库日志（如 Redo/Archive Log）的持续捕获。KFS 通过记录详细的日志位点或事务 ID 作为断点信息，存储在 KFS 本地的元数据文件或数据库表中。当发生异常时，KFS 实例会自动重启或重连，并从记录的断点处继续解析。

<strong>步骤 1：配置抽取（Extract）进程</strong>

在 `flysync.ini` 中配置源端数据库连接信息，启用日志捕获。确保 `datasource-type` 正确指向源库类型。

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
```

<strong>步骤 2：配置投递（Replicat）进程与容错参数</strong>

配置目标端连接信息，并设置全局容错参数。KFS 默认配置了自动恢复参数，确保在故障恢复后能正确接续。

```ini
[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

<strong>关键参数说明</strong>：
- `repl_auto_recovery_max_attempts=30`：最大自动恢复尝试次数（示例值）。
- `repl_auto_recovery_delay_interval=60s`：恢复尝试间隔（示例值）。
- `repl_auto_recovery_reset_interval=300s`：重置间隔（示例值）。

<strong>预期结果</strong>：配置文件语法正确，服务启动后能正常连接源和目标库。

## 3. 故障恢复验证测试

为验证断点续传功能是否正常工作，需模拟不同故障场景，观察 KFS 的自动重连及数据一致性。

<strong>场景 1：模拟同步进程崩溃</strong>

停止 KFS 复制器服务，模拟程序故障。

```bash
replicator stop
```

<strong>验证方法</strong>：重新启动 `replicator start`。检查 KFS 日志（如 `fsrepsvc.log`、`replicator-user.log`），应看到进程自动重启并从特定位置（Checkpoint/Log Position）继续同步。日志中不应出现数据重复或丢失的错误。

<strong>场景 2：模拟网络中断后恢复</strong>

切断源端或目标端网络，模拟网络异常。

<strong>验证方法</strong>：恢复网络后，观察 KFS 服务状态。KFS 应能自动重连，并从断点处继续解析数据。检查 `appliedLastSeqno` 是否持续增长，`appliedLatency` 是否恢复正常。

<strong>场景 3：模拟数据库宕机后重启</strong>

重启源端或目标端数据库实例。

<strong>验证方法</strong>：数据库重启后，KFS 实例应能自动重连。企业版支持数据库主备集群切换后的断点续传。比对源端与目标端在故障恢复后的数据差异，确保最终一致性。

<strong>场景 4：模拟服务器故障（HA 接管）</strong>

若部署了 HA 架构，模拟主节点服务器故障。

<strong>验证方法</strong>：备份实例应自动接管同步任务，接续同步。检查接管后的服务状态是否为 `state: ONLINE`，并验证数据连续性。

## 4. 常见问题排查

<strong>Q: KFS 的断点续传是自动生效的吗？需要手动干预吗？</strong>
A: 是的，KFS 具备高容错能力。当发生服务器掉电、数据库异常、网络异常或同步程序故障时，KFS 实例会自动重启或重连，并从断点处继续解析/同步，无需手动干预数据重传。

<strong>Q: 如果源端数据库宕机重启，KFS 如何保证数据不丢失且不重复？</strong>
A: KFS 通过记录详细的日志位点或事务 ID 作为断点信息。当数据库重启后，KFS 能从上次记录的断点处重新读取日志，通过去重机制确保数据不重复，通过完整捕获确保数据不丢失。

<strong>Q: 企业版与标准版在断点续传功能上有什么区别？</strong>
A: 根据企业版规格清单，企业版明确支持更复杂的断点续传场景，包括：支持数据库重启后的断点续传、支持数据库主备集群切换后的断点续传、支持同步软件故障自动恢复及恢复后的断点续传。标准版可能仅支持基础的程序重启续传，具体需参考购买版本的规格说明。

<strong>Q: 如何验证 KFS 的断点续传功能是否正常工作？</strong>
A: 可以通过模拟故障（如停止 KFS 进程、重启源端数据库或切断网络）后观察 KFS 日志。如果日志显示进程自动重启并从特定位置（Checkpoint/Log Position）继续同步，且源端与目标端数据最终一致，则证明断点续传功能正常。

<strong>Q: 如果发生存储介质损坏，KFS 的断点信息会丢失吗？如何恢复？</strong>
A: 在极端故障场景（如存储介质损坏）下的具体恢复机制和数据一致性保障策略未在通用文档中详细展开。建议用户定期备份 KFS 的元数据目录及断点信息文件。若发生介质损坏，需参考官方灾难恢复手册进行数据恢复，并检查备份的断点信息是否可用。

## 5. 最佳实践

💡 建议定期备份 KFS 的元数据及断点信息文件，确保在极端故障下能快速恢复同步状态。

💡 监控同步延迟，及时发现并处理导致中断的潜在风险。通过监控 `appliedLatency` 等指标，可提前预警同步链路异常。

💡 在生产环境变更前，先在测试环境验证断点续传机制。模拟各类故障场景，确认 KFS 能按预期自动恢复，避免生产事故。

💡 关注 KFS 日志文件（`fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`），日志中记录了断点位置、恢复尝试次数等关键信息，是排查断点续传失效的重要依据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
