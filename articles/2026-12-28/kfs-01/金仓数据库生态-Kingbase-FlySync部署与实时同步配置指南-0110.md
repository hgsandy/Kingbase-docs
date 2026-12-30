# 金仓数据库生态｜Kingbase FlySync部署与实时同步配置指南

本文档旨在指导已采购电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）的DBA和运维工程师，快速完成KFS的标准化安装、源端与目标端配置以及同步链路验证。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专门用于实现异构数据平台间的实时、增量数据同步。通过本指南，您将掌握基于物理日志解析的同步链路搭建方法，确保数据在多种主流数据库及数据源之间的一致性传输。

## 操作目标与环境准备

### 操作目标

本操作的核心目标是搭建一个稳定[的异构数据](https://www.kingbase.com.cn/product/details_552_584.html)同步环境。KFS支持多种同步拓扑结构，包括一对一、一对多、多对一及级联同步，能够满足同城/异地容灾、数据集中共享与分发、数据分析平台建设等场景需求。通过正确配置，您可以实现大数据量下的亚秒级实时同步，并以事务为单位保证交易完整性和一致性。

### 系统与环境要求

在开始部署前，请确保目标服务器满足以下基础环境要求：

- <strong>操作系统</strong>：支持主流Linux发行版（如CentOS 7+/Ubuntu 18.04+）。
- <strong>Java环境</strong>：KFS基于Java开发，需安装JDK 8或更高版本，并配置好`JAVA_HOME`环境变量。
- <strong>网络连通性</strong>：源端与目标端服务器之间需保持网络互通，确保RMI端口、KUFL端口及数据库业务端口（如MySQL 3306、KingbaseES 54321等）可相互访问。
- <strong>权限要求</strong>：建议使用非root用户进行安装和配置，该用户需对安装目录拥有读写权限。

## 安装部署步骤

### 安装包解压与目录初始化

首先，将KFS安装包上传至目标服务器。解压安装包后，需在安装用户的主目录下初始化配置文件。

1. 解压安装包至指定目录。
2. 在安装用户 `$HOME` 目录下创建并编辑 `flysync.ini` 配置文件。该文件是KFS的核心配置，需定义安装路径、端口及集群信息。

```ini
# 示例：flysync.ini [defaults] 部分
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
```

⚠️ <strong>警告</strong>：请勿随意修改 `install-directory` 路径，否则可能导致服务启动失败或日志路径混乱。

### 服务启动与状态检查

配置完成后，使用 `fspm` 工具进行校验和安装，最后启动同步服务。

1. 执行校验命令，确保 `flysync.ini` 配置无误：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：无错误输出，提示配置校验通过。

2. 执行安装命令，生成必要的启动脚本和环境变量：
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：安装完成，提示需刷新环境变量。

3. 将 `license.dat` 文件复制到 `install-directory` 目录下。

4. 启动同步服务：
   ```bash
   replicator start
   ```

5. 检查服务状态：
   ```bash
   fsrepctl services
   ```
   <strong>预期结果</strong>：应看到服务状态为 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

## 配置步骤

### 源端（Master）角色配置

源端负责解析数据库的物理日志（如Oracle Redo、MySQL Binlog），并将其转换为KFS内部格式。在 `flysync.ini` 中配置源端为 `master` 角色。

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<您的密码>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
```

<strong>关键参数说明</strong>：
- `role=master`：标识该节点为源端。
- `kufl-port`：KUFL服务端口，默认为 <strong>3112</strong>。
- `datasource-type`：指定源数据库类型，如 `mysql`、`oracle`、`kingbase` 等。

### 目的端（Slave）角色配置

目的端接收源端发送的数据并写入目标数据库。在 `flysync.ini` 中配置目的端为 `slave` 角色。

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
replication-password=<您的密码>
datasource-type=kingbase
```

<strong>关键参数说明</strong>：
- `role=slave`：标识该节点为目的端。
- `master-kufl-port`：必须与源端的 `kufl-port` 一致，确保链路连通。
- `datasource-type`：指定目标数据库类型。

### 关键参数与过滤规则设置

KFS支持通过过滤规则精确控制同步范围，避免同步不必要的系统表或日志表。

1. <strong>同步范围控制</strong>：
   使用 `property=replicator.filter.replicate.do` 参数指定同步的库和表。例如，同步 `flysync` 库下的所有表：
   ```ini
   property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
   ```

2. <strong>恢复参数配置</strong>：
   为确保网络抖动或短暂故障时同步不中断，需配置自动恢复参数。默认值如下，可根据实际网络情况调整：
   ```ini
   repl_auto_recovery_max_attempts=30
   repl_auto_recovery_delay_interval=60s
   repl_auto_recovery_reset_interval=300s
   ```
   <strong>注意</strong>：上述值为示例配置，实际生产环境中建议根据网络稳定性进行微调。

3. <strong>RMI端口配置</strong>：
   KFS内部服务通信使用RMI协议，默认端口为 <strong>11000</strong>。若端口冲突，需在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port`。

## 验证测试

### 服务启动验证

完成配置后，重启服务并检查状态。

1. 执行重启命令：
   ```bash
   replicator restart
   ```
2. 使用 `fsrepctl` 命令等待服务上线：
   ```bash
   fsrepctl wait -state ONLINE -limit 60
   ```
   <strong>预期结果</strong>：命令在60秒内返回成功，表示服务已进入 `ONLINE` 状态。

### 同步链路连通性测试

1. 检查拓扑状态：
   ```bash
   fsrepctl status
   ```
   <strong>预期结果</strong>：应显示源端与目的端的连接状态为 `ONLINE`，且 `appliedLastSeqno` 持续增长。

2. 查看实时速率：
   通过KFS提供的可视化监控看板，可以实时查看同步拓扑、各节点状态及数据同步速率。这是确认同步链路畅通最直观的方法。

### 数据一致性校验

KFS支持同步结果的自动校验。若发现数据不一致，可通过校验工具查看差异并提供修复手段。

1. 在源端和目标端同时执行相同查询，对比结果。
2. 若使用KFS内置校验功能，执行校验任务后查看报告。
   <strong>预期结果</strong>：校验报告应显示“一致”或列出差异记录。对于差异记录，可使用KFS提供的修复工具进行同步修复。

## 常见问题

### Q：KFS默认的管理端口（RMI和KUFL）是多少？如何修改？
A：RMI端口默认为 <strong>11000</strong>，KUFL端口默认为 <strong>3112</strong>。修改方法是在 `flysync.ini` 的对应服务段或 `[defaults]` 段中更改 `rmi-port` 或 `kufl-port` 的值，并重启服务。

### Q：配置同步范围时，`replicate.do`参数具体语法是什么？
A：语法格式为 `库名.表名`。使用 `*` 表示通配符。例如 `flysync.*` 表示同步 `flysync` 库下的所有表；`flysync.t_user` 表示仅同步 `t_user` 表。

### Q：源端和目标端必须安装相同版本的KFS吗？
A：建议源端和目标端安装相同版本的KFS，以确保协议兼容性和功能一致性。具体版本兼容性建议向厂商确认。

### Q：如何查看当前的同步拓扑结构和实时速率？
A：通过KFS提供的可视化监控看板查看。看板展示拓扑结构、各节点状态、同步速率及延迟信息。

### Q：初始全量搬迁完成后，增量同步何时开始？
A：初始全量搬迁（快照传输）完成后，KFS会自动从全量搬迁结束点的日志位置开始解析增量数据，实现无缝衔接的实时同步。

## 最佳实践

### 性能优化建议

- <strong>合理配置过滤规则</strong>：仅同步业务所需的库和表，避免同步系统表或大日志表，以减少网络带宽和CPU开销。
- <strong>调整恢复参数</strong>：在网络环境较差的情况下，可适当增加 `repl_auto_recovery_max_attempts` 和 `repl_auto_recovery_delay_interval`，以提高同步链路的稳定性。

### 监控与告警配置

- <strong>启用可视化监控</strong>：充分利用KFS的可视化监控看板，实时监控同步拓扑和速率。
- <strong>配置告警</strong>：结合监控工具，对 `state: OFFLINE` 或 `appliedLatency` 超过阈值的情况配置告警，以便及时发现并处理同步中断或延迟问题。

💡 <strong>建议</strong>：在生产环境中，建议定期执行数据一致性校验，确保同步链路的长期可靠性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
