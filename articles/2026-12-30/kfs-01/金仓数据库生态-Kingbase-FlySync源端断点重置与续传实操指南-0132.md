# 金仓数据库生态｜Kingbase FlySync源端断点重置与续传实操指南

![文章示意图](https://ewidget.top/media/395ee2fe0ff6670f6a7bdfdc.png)

本文旨在指导已采购 <strong>电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，在源端同步异常、中断或需要重新规划同步起点时，通过命令行工具安全地重置源端服务状态，并指定新的断点位置以实现断点续传。

本指南适用于 <strong>KFS 企业版</strong>，源端数据库为 <strong>MySQL</strong> 或 <strong>SQLServer</strong> 的场景。操作涉及清除中间状态和重新指定起始位置，<strong>⚠️警告：此操作将清除当前服务的同步上下文，仅在同步中断、异常或需手动干预时使用，正常同步中严禁执行重置操作。</strong>

## 操作目标与适用环境

在异构[数据同步](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)过程中，可能遇到数据库重启、主备集群切换或同步软件故障等情况，导致同步链路中断。此时，运维人员需要快速恢复同步，且希望从特定的日志位置（如特定的 binlog 文件或 EventID）开始增量同步，而非从头全量同步。

<strong>适用环境：</strong>
- <strong>软件版本</strong>：KFS 企业版。
- <strong>源端支持</strong>：MySQL、SQLServer（其他数据库源端命令格式需参考对应官方文档，本文未提供 Oracle/PostgreSQL 的具体命令，<strong>需结合版本/组件确认</strong>）。
- <strong>权限要求</strong>：具备操作系统 root 或 kfsadmin 权限。

## 环境准备与前置检查

在执行断点重置前，必须确认源端数据库的日志文件有效，且 KFS 服务处于可操作状态。

1. <strong>确认源端日志有效性</strong>
   - <strong>MySQL</strong>：确认指定的 binlog 文件（如 `mysql-bin.000016`）在源端磁盘上存在，且未被清理。
   - <strong>SQLServer</strong>：确认指定的 EventID 有效，通常来源于全量备份转换或之前的同步日志。

2. <strong>检查 KFS 服务状态</strong>
   执行以下命令检查源端服务当前状态，建议服务处于 `stopped` 或 `error` 状态，以便进行重置。

```bash
# 查看指定服务状态
fsrepctl -service <service_name> status
```

<strong>预期结果</strong>：服务当前状态非 `ONLINE`，或处于异常状态。

## 配置步骤：源端断点重置与指定

KFS 支持通过 `fsrepctl` 工具对源端服务进行断点重置与重新指定。操作流程分为两步：首先执行 `reset -all -y` 清除当前服务的中间状态；随后执行 `online` 命令并附加 `-from-event` 参数，指定新的起始位置。

### 通用重置流程

无论源端为何种数据库，第一步都是清除服务的中间状态。

```bash
# 清除指定服务的所有中间状态
fsrepctl -service <service_name> reset -all -y
```

<strong>预期结果</strong>：服务状态被重置为初始状态，之前的同步上下文被清除。

<strong>⚠️警告</strong>：此操作不可逆，会清除当前的同步进度记录。请确保已备份相关配置或日志。

### MySQL 源端断点指定

在 MySQL 源端场景下，断点由 binlog 文件名和偏移量组成。

1. <strong>执行在线启动并指定断点</strong>

```bash
# 指定 binlog 文件及偏移量作为新的起始断点
fsrepctl -service mysql online -from-event mysql-bin.000016:154
```

- <strong>参数详解</strong>：
  - `mysql-bin.000016`：binlog 日志文件名。
  - `154`：该文件内的偏移量（Position）。

<strong>预期结果</strong>：服务启动，并开始从指定的 binlog 位置和偏移量开始捕获增量变更。

### SQLServer 源端断点指定

在 SQLServer 源端场景下，断点由 EventID 标识，通常从全量备份转换而来。

1. <strong>执行在线启动并指定断点</strong>

```bash
# 指定 EventID 作为新的起始断点
fsrepctl -service sqlserver online -from-event 1234567890
```

- <strong>参数详解</strong>：
  - `1234567890`：从全量备份转换而来的唯一标识符（EventID）。

<strong>预期结果</strong>：服务启动，并开始从指定的 EventID 位置开始捕获增量变更。

### 其他源端数据库（Oracle/PostgreSQL）

<strong>注意</strong>：知识库中未提供 Oracle 或 PostgreSQL 源端使用 `-from-event` 参数的具体命令格式。

- <strong>操作建议</strong>：请查阅对应数据库源端的官方文档或 KFS 版本说明，确认 `online` 命令是否支持 `-from-event` 或类似参数（如 `--from-position`）。通常需参考源端日志的起始位置格式，并<strong>需结合版本/组件确认</strong>具体命令语法。

## 验证测试

完成断点重置与指定后，必须验证同步链路是否恢复正常，确保数据从指定断点开始正确同步。

### 服务状态验证

检查源端服务是否成功进入在线状态。

```bash
# 查看服务状态
fsrepctl -service <service_name> status
```

<strong>预期结果</strong>：服务状态显示为 `state: ONLINE`，且无错误日志。

### 同步链路验证

1. <strong>插入测试数据</strong>
   在源端数据库插入一条测试记录。

2. <strong>检查目标端</strong>
   在目标端数据库查询该测试记录。

<strong>预期结果</strong>：目标端出现新插入的数据，且同步延迟在正常范围内。

### 断点续传验证

检查 KFS 日志，确认同步起点是否为用户指定的断点。

```bash
# 查看同步日志
tail -f /opt/kfs/install/log/replicator-user.log
```

<strong>预期结果</strong>：日志中显示从指定断点（如 `mysql-bin.000016:154` 或指定 EventID）开始捕获变更，而非从头开始全量同步。

## 常见问题（FAQ）

### Q: 执行 `reset -all` 后，之前的同步进度会丢失吗？

A: 是的，`reset -all` 会清除中间状态。但 KFS 企业版支持断点续传，只要重新指定了有效的断点，即可从该点恢复，无需全量重新同步。

### Q: MySQL 的 binlog 文件不存在了怎么办？

A: 如果指定的断点所在的 binlog 文件已被清理，同步将失败。需确保源端 binlog 保留策略覆盖该断点位置，或选择更早的有效断点。

### Q: SQLServer 的 EventID 如何获取？

A: 通常通过全量备份工具转换或从 KFS 之前的同步日志中提取。具体命令格式需参考 SQLServer 源端配置文档。

### Q: 非企业版是否支持断点续传？

A: 根据现有证据，断点续传特性明确标注为 KFS 企业版功能。标准版支持情况未明确，建议升级至企业版以享受完整的断点管理功能。

### Q: 断点指定错误会导致数据丢失吗？

A: 不会导致源端数据丢失，但可能导致目标端数据不一致或同步报错。请仔细核对断点参数。

## 最佳实践

- <strong>定期清理无效断点</strong>：在同步正常结束后，定期清理过期的 binlog 或日志文件，避免存储空间耗尽。
- <strong>监控断点位置</strong>：在监控系统中记录当前的同步断点位置，以便在故障时快速定位恢复点。
- <strong>测试环境验证</strong>：在生产环境执行 `reset` 和 `online` 操作前，建议在测试环境中模拟断点重置流程，验证命令格式和预期结果。
- <strong>保留日志证据</strong>：在执行断点重置操作前后，保存 KFS 日志和源端数据库日志，以便故障排查。

💡 <strong>建议</strong>：在执行断点重置前，务必确认源端日志的保留策略，确保指定断点的日志文件未被清理，否则同步将失败。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
