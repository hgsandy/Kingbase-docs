# 金仓数据库生态｜Kingbase FlySync异构数据同步部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导运维人员完成[电科金仓](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）的基础环境部署、核心组件安装及基本同步链路的配置与验证。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，主要面向异地容灾、数据集中共享与分发、数据分析平台建设及云迁移等场景。本文适用于需要进行异构数据实时同步、[数据迁移](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)或异地容灾搭建的初期环境准备阶段，操作对象为熟悉Linux基础操作及具备数据库管理经验的DBA和系统运维工程师。

## 环境准备与前置检查

在开始安装前，需确保运行环境满足基础要求。KFS服务端通常运行在主流Linux发行版上，并依赖Java运行环境（JRE/JDK）。具体版本兼容性需结合现场实际确认，建议查阅对应版本的官方部署手册以获取精确的OS和JDK版本要求。

<strong>网络与端口规划</strong>
KFS组件间通信及与数据库交互涉及多个关键端口，部署前必须确保这些端口未被占用且防火墙已放行。
- <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于KFS实例间的远程调用。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于KFS服务与数据源之间的日志捕获通信。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>，用于Web控制台访问。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>，用于管理服务。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>，用于数据一致性校验。

<strong>数据库前置条件</strong>
- <strong>源端</strong>：必须开启物理日志归档（如Oracle的Archive Log、MySQL的Binlog），并确保同步用户具备读取日志及CDC（Change Data Capture）权限。
- <strong>目标端</strong>：需具备相应的读写权限，以便接收同步数据。
- <strong>资源预留</strong>：根据数据量预估CPU、内存及磁盘IO。对于全量搬迁场景，官方口径为 <strong>文档给出的全量搬迁口径</strong>；而在1C2G环境下，增量同步能力约为文档给出的吞吐口径/天，具体性能需结合现场硬件配置评估。

## 安装部署流程

KFS的安装遵循标准链路：解压安装包 → 配置 `flysync.ini` → 校验 → 安装 → 复制License → 启动服务。所有配置均写入安装用户 `$HOME` 目录下的 `flysync.ini` 文件中，由安装程序自动更新环境变量，无需手动导出 `KFS_HOME` 等变量。

### 1. 初始化配置与校验

在安装目录下，编写 `flysync.ini` 配置文件。该文件定义了安装路径、RMI端口、HA集群模式及源/目标端连接信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 示例HA配置，实际需根据拓扑调整
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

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

⚠️ <strong>警告</strong>：HA配置中，`repl_ha_local_cluster_server_lists`（目标端集群）与 `repl_ha_master_cluster_server_lists`（源端集群）必须严格区分，不得混列。虚拟节点（如 `DB_HOST:-1::0`）仅参与仲裁，不承载同步。

执行校验命令，确保配置文件语法无误：
```bash
fspm validate
```
<strong>预期结果</strong>：命令执行无报错，输出校验通过信息。

### 2. 安装与启动

执行安装命令，将配置写入系统：
```bash
fspm install
```
将 `license.dat` 文件复制到 `install-directory` 目录下。最后启动同步程序：
```bash
replicator start
```

<strong>验证方法</strong>：
使用 `fsrepctl` 命令检查服务状态：
```bash
fsrepctl services
# 或检查特定服务
fsrepctl -service replicator status
```
<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `ERROR` 或 `OFFLINE`，需检查日志。

## 核心配置与同步控制

KFS通过 `flysync.ini` 中的参数控制同步行为。理解以下关键参数对于实现精准同步至关重要。

### 同步范围控制

默认情况下，KFS可能同步所有数据。为减少网络负载和性能损耗，必须通过过滤参数指定同步范围。
- <strong>参数</strong>：`property=replicator.filter.replicate.do`
- <strong>示例</strong>：`flysync.*` 表示仅同步 `flysync` 库下的所有表DML操作。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 高可用与恢复参数

KFS支持高容错和断点续传。恢复参数默认值如下，可根据网络稳定性调整：
- `repl_auto_recovery_max_attempts`：最大重试次数，默认 <strong>30</strong>（示例值，可调整）。
- `repl_auto_recovery_delay_interval`：重试延迟，默认 <strong>60s</strong>。
- `repl_auto_recovery_reset_interval`：重置间隔，默认 <strong>300s</strong>。

💡 <strong>建议</strong>：在弱网环境下，可适当增加 `repl_auto_recovery_max_attempts` 和 `repl_auto_recovery_delay_interval`，以避免因短暂网络抖动导致同步中断。

## 验证测试与监控

部署完成后，需通过多维度验证确保同步链路通畅。

### 1. 服务与端口验证
- 检查进程：`ps -ef | grep replicator`
- 检查端口：`netstat -anp | grep -E '11000|3112|8089|8090|8091'`
<strong>预期结果</strong>：进程存活，关键端口处于 `LISTEN` 状态。

### 2. 连通性与任务创建
登录管控平台（Console，默认端口8089），创建同步任务，添加源端和目标端实例，执行连通性测试。
<strong>预期结果</strong>：测试通过，无连接超时或认证失败报错。

### 3. 数据同步验证
在源端插入少量测试数据，观察目标端。
- <strong>延迟监控</strong>：KFS具备实时数据复制能力，典型场景下可实现“亚秒”级同步。
- <strong>状态监控</strong>：在管控平台查看同步任务状态，应显示 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在低位。
- <strong>日志检查</strong>：查看 `replicator-user.log` 和 `fsrepsvc.log`，确认无 `ERROR` 级别日志，且有成功同步记录。

## 常见问题与最佳实践

### Q: 安装后端口被占用怎么办？
A: 修改 `flysync.ini` 中的 `rmi-port` (11000) 或 `kufl-port` (3112) 为其他可用端口，并重启服务。注意确保防火墙同步放行新端口。

### Q: 同步任务启动失败，提示权限错误？
A: 检查数据库用户是否具备读取源端物理日志（CDC权限）及在目标端写入数据的权限。源端需开启归档，目标端需有建表/插入权限。

### Q: 如何查看同步延迟和详细日志？
A: 登录管控平台（Console）查看实时监控面板；或在服务器端查看Replicator组件的日志文件（通常位于安装目录下的 `logs` 目录，如 `replicator-user.log`）。

### Q: 是否支持DDL同步？
A: 是的，KFS支持同构/异构DDL同步。需在配置中明确开启DDL同步选项，并确保源端和目标端的DDL语法兼容。

### Q: 断点续传是否自动开启？
A: KFS支持高容错能力和断点续传。只要未禁用相关容错选项，网络中断恢复后，同步程序会自动从断点继续，保证数据不丢失。

### 最佳实践建议
1. <strong>性能优化</strong>：合理配置过滤规则，仅同步必要的表和字段。利用其 <strong>文档给出的全量搬迁口径</strong> 级别的全量搬迁能力进行数据初始化，后续使用增量同步。
2. <strong>安全加固</strong>：修改默认端口（11000, 3112）以避免常见端口扫描风险。确保配置文件（如 `flysync.ini`）权限受限（如 `chmod 600`），防止密码泄露。
3. <strong>监控维护</strong>：定期监控同步延迟指标，确保在“亚秒”级目标范围内。定期备份KFS配置文件，防止误操作导致配置丢失。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
