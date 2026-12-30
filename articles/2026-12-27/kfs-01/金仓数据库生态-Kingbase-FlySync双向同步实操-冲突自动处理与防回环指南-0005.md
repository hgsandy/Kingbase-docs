# 金仓数据库生态｜Kingbase FlySync双向同步实操：冲突自动处理与防回环指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/5256f3cb-4226-44cf-bb42-4605477db3db.webp)

本文旨在指导运维工程师在异构数据库环境中搭建基于电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）的双向同步链路。核心目标是解决双向同步场景下的<strong>数据回环防止</strong>及<strong>冲突数据自动处理</strong>问题，确保源端与目标端数据库的数据一致性与业务连续性。

## 1. 操作目标与适用环境

双向同步是指通过在两个数据库系统分别搭建 KFS，使其互为源端和目标端，实现数据的双向流动。该场景常用于双活数据中心或异地容灾架构。

<strong>适用环境：</strong>
- <strong>源端与目标端</strong>：多种主流数据库及数据源（包括关系型数据库、开源数据库、云数据库等）。
- <strong>软件组件</strong>：两端均已安装并初始化 KFS 服务。
- <strong>网络要求</strong>：源端与目标端 KFS 服务器之间网络互通，关键端口（如 RMI、KUFL、管控平台端口）需保持连通。

## 2. 环境准备与前置检查

在开始配置前，需确认两端环境满足双向同步的基本条件。

1. <strong>版本兼容性确认</strong>：KFS 支持异构同步，建议源端与目标端数据库版本处于官方支持的兼容范围内，以减少潜在的类型转换风险。
2. <strong>KFS 服务状态检查</strong>：确保两端 KFS 服务进程正常运行。
3. <strong>同步用户权限</strong>：确保用于同步的数据库用户（如 `sync_user`）在源端和目标端均具备读取归档日志及写入数据的权限。

> 💡 <strong>建议</strong>：在双向同步前，建议对两端现有数据进行一致性校验，确保初始状态无差异，避免同步初期产生大量冲突。

## 3. 安装部署

KFS 的安装部署遵循标准命令行流程。以下以源端为例，目标端操作类似。

<strong>步骤1：解压与初始化配置</strong>

在 `$HOME` 目录下创建 `flysync.ini` 配置文件。确保配置中包含正确的安装目录、RMI 端口及 HA 集群信息（若启用 HA）。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 若启用 HA，需配置集群相关参数
repl_ha_cluster_mode=true
```

<strong>步骤2：校验与安装</strong>

执行校验命令，确保配置文件语法正确：

```bash
fspm validate
```

执行安装命令，将配置写入系统：

```bash
fspm install
```

<strong>步骤3：启动服务</strong>

复制 `license.dat` 到安装目录，并启动 replicator 服务：

```bash
replicator start
```

<strong>预期结果</strong>：服务启动成功，无报错日志。

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service replicator status`，查看输出中 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志排查原因。

## 4. 配置步骤（核心）

双向同步的配置核心在于建立两条互为源目标的链路，并配置防回环与冲突处理机制。

### 4.1 配置源端捕获进程（Extract）

在源端数据库对应的 KFS 配置中，定义 Extract 进程以捕获源库变更。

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
# 其他必要参数...
```

### 4.2 配置目标端投递与加载进程（Replicator）

在目标端 KFS 配置中，定义 Replicator 进程指向源端。<strong>关键步骤</strong>是必须配置防回环参数，防止目标端产生的更新日志再次被同步回源端，形成死循环。

<strong>⚠️ 警告</strong>：若未配置防回环参数，双向同步将导致数据无限循环复制，迅速耗尽磁盘空间并导致数据库负载飙升。

在目标端的 Replicator 配置段中，添加以下参数：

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
# 防回环关键配置
property=replicator.log.slave.updates=false
```

<strong>说明</strong>：
- `property=replicator.log.slave.updates=false`：此参数用于标识该节点为 Slave 端，禁止将其应用的更新日志再次捕获并同步回 Master 端。
- 在双向同步架构中，两端互为 Master 和 Slave，因此<strong>两端</strong>的 Replicator 配置中均需确保此逻辑正确生效（通常通过角色定义或特定参数控制）。

### 4.3 配置冲突处理策略

KFS 支持自动冲突检测与处理。当两端同时更新同一行数据时，KFS 会识别冲突并根据预设规则处理，在双向同步、数据汇聚等场景可实现无人工介入的自动冲突处理，保证实时同步业务的连续性和源端、目标端数据库数据的一致性。

具体冲突策略（如“以源端为准”或“以目标端为准”）的配置参数依赖于具体版本和产品手册，建议操作如下：

1. 查阅当前 KFS 版本的产品手册，找到冲突处理相关参数组（通常涉及 `conflict-handler` 或类似关键字）。
2. 配置具体的冲突解决规则。例如，若希望保留源端数据，需配置相应的优先级参数。
3. 若未明确指定，KFS 默认可能记录冲突日志或采取预设的保守策略。

<strong>验证方法</strong>：检查配置文件语法，重启进程后观察日志是否报错。

## 5. 验证测试

配置完成后，需通过以下步骤验证双向同步、防回环及冲突处理是否生效。

<strong>测试1：基础双向同步验证</strong>

1. 在源端插入一条新记录，检查目标端是否实时同步。
2. 在目标端插入一条新记录，检查源端是否实时同步。

<strong>预期结果</strong>：两端数据均能实时可见，无遗漏。

<strong>测试2：防回环验证</strong>

1. 观察 KFS 日志（如 `replicator-user.log`）。
2. 确认没有重复同步同一事务的现象。
3. 确认参数 `replicator.log.slave.updates=false` 已生效，日志中未出现因回环导致的异常捕获记录。

<strong>测试3：冲突处理验证</strong>

1. 在两端同时对同一主键记录进行修改。
2. 检查目标端最终数据状态是否符合预设的冲突解决策略。
3. 查看 KFS 日志，确认是否记录了冲突检测与处理动作，而非同步中断。

<strong>预期结果</strong>：<strong>同步业务保持连续</strong>，数据一致性得到保障，无死循环现象。

## 6. 常见问题

### Q: 双向同步出现数据死循环怎么办？
A: 检查 Replicator 进程配置，确保 `property=replicator.log.slave.updates=false` 已正确设置。若两端均配置为 Master 且未正确标识 Slave 更新，可能导致回环。

### Q: 冲突数据如何处理？
A: KFS 支持自动冲突检测。具体策略需根据产品手册配置。默认情况下，建议配置为“以源端为准”或“记录冲突日志”，避免数据静默丢失。

### Q: 双向同步延迟较高？
A: 双向同步会增加网络流量和冲突检测开销。建议优化网络带宽，并调整 KFS 的批量提交参数（具体参数需参考性能调优文档）。

### Q: 源端和目标端版本不一致是否支持？
A: 需确认数据库版本兼容性矩阵。通常建议两端版本一致或处于官方支持的兼容范围内。

### Q: 如何确认冲突处理策略已生效？
A: 通过构造冲突场景（两端同时修改同一行），查看 KFS 日志中的冲突处理记录及最终数据状态。

## 7. 最佳实践

- <strong>配置规范</strong>：在双向同步中，务必明确数据流向的主从关系，即使物理上是双向的，逻辑上应有明确的“首选源”概念以简化冲突处理。
- <strong>监控告警</strong>：配置 KFS 对冲突事件的监控告警，以便 DBA 能及时发现并介入复杂冲突场景。
- <strong>定期维护</strong>：定期检查 KFS 日志，清理过期的同步日志文件，防止磁盘占满。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
