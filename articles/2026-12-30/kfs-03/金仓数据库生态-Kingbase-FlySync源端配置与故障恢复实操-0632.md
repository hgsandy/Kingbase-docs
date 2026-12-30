# 金仓数据库生态｜Kingbase FlySync源端配置与故障恢复实操

![文章示意图](https://ewidget.top/media/e8bc1e622ab539b64cdd4136.png)

本文档面向已采购[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）的DBA和运维工程师，提供源端配置与故障恢复的标准操作指南。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询。在开始操作前，请务必确认源端数据库类型。KFS目前<strong>不支持</strong> SQL Server 作为源端，仅支持 MySQL 和 PostgreSQL。若需同步 SQL Server 数据，请先将其迁移至 KFS 支持的源端数据库，或使用其他兼容工具。本文以 MySQL 和 PostgreSQL 为例，详述源端配置、故障模拟及自动恢复验证流程，帮助运维团队建立标准化的故障响应机制。

## 1. 兼容性说明与前置检查

在实施 KFS 同步任务前，必须严格核对源端数据库的兼容性列表。KFS 的源端支持范围明确限定为 MySQL 和 PostgreSQL，<strong>不支持 SQL Server</strong>。这一限制是产品架构决定的，无法通过配置变更突破。如果业务场景涉及 SQL Server，运维人员需首先评估[数据迁移](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)方案，将数据先行迁移至 MySQL 或 PostgreSQL，再配置 KFS 进行实时同步。

### 1.1 KFS 源端支持范围澄清

KFS 的核心能力在于异构数据源的实时同步、断点续传与数据校验。其源端适配层针对 MySQL 和 PostgreSQL 的日志解析机制进行了深度优化。对于 MySQL，KFS 依赖 Binlog 进行增量捕获；对于 PostgreSQL，则基于 WAL 日志进行解析。由于 SQL Server 的日志机制（如 CDC 或 Log Shipping）与 KFS 的解析引擎不兼容，因此无法直接作为源端接入。

<strong>操作建议</strong>：在规划同步拓扑时，若源端为 SQL Server，请暂停 KFS 配置，转而使用其他兼容工具进行离线迁移评估，或寻找支持 SQL Server 的专用同步工具。切勿在 KFS 配置中强行添加 SQL Server 源端，这将导致 `fspm validate` 校验失败或同步任务启动后立即报错。

### 1.2 故障恢复前置条件检查清单

在配置源端前，需确保网络连通性与权限正确。KFS 的故障恢复机制高度依赖底层网络的稳定性与数据库账号的权限完整性。

<strong>前置检查清单</strong>：
1. <strong>网络连通性</strong>：KFS Agent 所在服务器必须能通过网络访问源端数据库的监听端口（如 MySQL 的 3306 或 PostgreSQL 的 5432）。
2. <strong>账号权限</strong>：同步账号需具备读取 Binlog/WAL 的权限。MySQL 需 `REPLICATION SLAVE` 和 `REPLICATION CLIENT` 权限；PostgreSQL 需 `REPLICATION` 权限及读取系统表的权限。
3. <strong>时间同步</strong>：源端数据库与 KFS 服务器时间偏差应控制在秒级以内，避免事务回放顺序错乱。
4. <strong>资源预留</strong>：确保 KFS 服务器有足够的 I/O 和 CPU 资源处理日志解析，特别是在源端高并发写入场景下。

## 2. 源端配置核心步骤（以 MySQL/PG 为例）

源端配置是 KFS 稳定运行的基石。配置错误会导致同步中断或数据不一致。以下以 MySQL 为例，展示关键配置项及其作用。PostgreSQL 的配置逻辑类似，主要区别在于数据源类型标识和日志读取参数。

### 2.1 关键参数配置与版本适配

在 `flysync.ini` 配置文件中，源端部分需明确定义数据库连接信息与同步角色。以下是 MySQL 源端的关键配置片段：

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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
```

<strong>关键参数说明</strong>：
- `replication-host`：源端数据库的实际 IP 地址。
- `replication-port`：源端数据库监听端口，默认为 3306。
- `replication-user`：用于连接数据库执行同步操作的账号。
- `datasource-type`：必须指定为 `mysql`，以加载对应的解析插件。

⚠️ <strong>警告</strong>：`replication-password` 必须准确无误。密码错误会导致 KFS 无法连接数据库，任务状态将显示为 `ERROR`。配置完成后，务必使用 `fspm validate` 命令校验配置文件的语法正确性。

### 2.2 CDC 启用与同步范围控制

KFS 通过 CDC（Change Data Capture）机制捕获源端变更。对于 MySQL，需确保 Binlog 格式为 `ROW` 模式，并保留足够的 Binlog 文件以供回溯。同步范围由 `property=replicator.filter.replicate.do` 参数控制，例如 `flysync.*` 表示同步 `flysync` 库下的所有表。

<strong>serverId 唯一性要求</strong>：在 MySQL 集群环境中，必须确保每个节点的 `serverId` 全局唯一。若 `serverId` 冲突，KFS 在解析 Binlog 时会出现事务回放冲突，导致同步停滞。

```ini
property=replicator.extractor.dbms.serverId=1001
```

<strong>操作建议</strong>：在配置前，先查询源端 MySQL 的 `server_id` 变量，确保 KFS 配置的 `serverId` 与之不冲突。若为多主同步，每个主库的 `serverId` 必须不同。

## 3. 故障恢复实操：恢复演练操作卡

KFS 设计有强大的自动重连与恢复机制。当源端数据库宕机或网络中断时，KFS 会进入等待状态，一旦源端恢复，KFS 会自动重新连接并同步积压数据，<strong>无需人工执行数据回退或补偿操作</strong>。运维人员需掌握故障模拟与恢复验证的标准流程。

### 3.1 故障模拟与自动重连机制

为了验证 KFS 的鲁棒性，建议定期进行故障恢复演练。可以通过 `iptables` 模拟网络中断，观察 KFS 的行为。

<strong>故障模拟命令</strong>：
```bash
# 模拟源端数据库 IP 被丢弃数据包，持续 300 秒
iptables -I INPUT -s [源端数据库IP] -j DROP; sleep 300; iptables -D INPUT -s [源端数据库IP] -j DROP
```

<strong>预期行为</strong>：
1. 网络中断后，KFS 日志中会出现连接超时或断开提示。
2. 任务状态变为 `OFFLINE` 或 `ERROR`。
3. 网络恢复后，KFS 自动尝试重连，并在连接成功后自动追赶同步进度。

### 3.2 恢复确认与核验责任

故障恢复后，必须通过插入测试数据来验证同步链路的完整性。这是确认恢复成功的唯一标准方法。

<strong>恢复验证步骤</strong>：
1. <strong>执行插入</strong>：在源端数据库执行一条简单的 `INSERT` 语句。
   ```sql
   INSERT INTO test_table (id, name) VALUES (9999, 'recovery_test');
   ```
2. <strong>观察同步</strong>：等待数秒后，检查目标端数据库是否出现该条记录。
3. <strong>检查状态</strong>：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看任务状态。
   - 预期输出：`state: ONLINE`
   - 辅助指标：`appliedLastSeqno` 应持续增长，`appliedLatency` 应回归正常范围。

<strong>核验责任</strong>：
- <strong>运维工程师</strong>：负责执行插入测试，并监控目标端数据一致性。
- <strong>DBA</strong>：负责检查 KFS 日志（`fsrepsvc.log`、`replicator-user.log`），确认无异常报错。
- <strong>测试人员</strong>：若为正式环境，需记录恢复时间（RTO）和数据一致性结果，形成报告。

## 4. 常见问题与最佳实践

### 4.1 高频故障排查指南

<strong>Q: KFS 是否支持 SQL Server 作为源端？</strong>
A: 不支持。KFS 目前仅支持 MySQL 和 PostgreSQL 作为源端数据库。若需同步 SQL Server 数据，建议先迁移至支持的源端或使用其他兼容工具。

<strong>Q: 源端数据库故障恢复后，需要人工执行数据回退或补偿操作吗？</strong>
A: 不需要。KFS 依赖自动重连机制。源端恢复后，KFS 会自动重新连接并同步故障期间积压或新插入的数据，无需人工干预回退。

<strong>Q: 如何验证故障恢复后同步链路是否正常？</strong>
A: 标准验证方法是向源端数据库插入1条测试数据，观察 KFS 是否自动将其同步至目标端。若目标端出现该数据，则验证成功。

<strong>Q: 配置 MySQL 源端时，`serverId` 冲突会导致什么问题？</strong>
A: 会导致同步失败或数据混乱。必须确保源端 MySQL 实例的 `serverId` 在集群中唯一。若冲突，需修改该参数并重启同步任务。

<strong>Q: 如何模拟网络故障以测试 KFS 的自动恢复能力？</strong>
A: 可使用 `iptables` 命令模拟。例如：`iptables -I INPUT -s [KFS_IP] -j DROP; sleep 300; iptables -D INPUT -s [KFS_IP] -j DROP`，观察网络中断后的自动重连行为。

### 4.2 运维最佳实践建议

💡 <strong>建议</strong>：定期执行恢复演练。
<strong>原因</strong>：KFS 的自动恢复机制依赖于底层网络和数据库的稳定性。定期演练可以验证网络策略、防火墙规则及数据库账号权限是否影响 KFS 的重连行为。通过插入测试数据验证，可以量化恢复时间，确保在真实故障发生时，运维团队能快速确认业务数据的一致性。

💡 <strong>建议</strong>：监控 `appliedLatency` 指标。
<strong>原因</strong>：`appliedLatency` 反映了数据从源端捕获到目标端应用的时间差。该指标是衡量同步链路健康度的核心参数。若该值持续升高，说明目标端处理压力大或网络存在瓶颈，需提前介入优化，而非等待故障发生后再处理。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
