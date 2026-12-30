# 金仓数据库生态｜Kingbase FlySync双轨并行容灾部署与配置指南

本文档面向已采购 <strong>电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，提供KFS企业版“双轨并行”容灾场景的标准化部署与配置指南。双轨并行方案属于通用无中间库平滑迁移体系，主要应用于同城或异地容灾场景。通过本指南，您可以完成源端与目标端的组件安装、核心参数配置及链路验证，确保在双轨运行期间数据的一致性保障。

## 1. 操作目标

### 1.1 方案定位与适用场景
<strong>双轨并行</strong>是指源端业务系统与目标端（容灾/备用）系统同时运行，KFS在后台实时同步数据，待目标端数据达到最终一致且业务验证通过后，进行应用切换的方案。该方案属于KFS企业版支持项，与单向主备实时容灾、双中心双活实时容灾并列。它适用于对数据一致性要求极高、允许短暂双写或需业务层配合切换的同城/异地容灾场景。

### 1.2 预期成果
完成部署后，您将实现：
- 源端数据库变更实时捕获并传输至目标端。
- <strong>KFS服务状态稳定在 ONLINE</strong>，同步延迟保持在可接受范围。
- 具备在紧急情况下快速切换至目标端的能力，或随时回退至源端。

## 2. 环境准备

### 2.1 系统与环境要求
- <strong>操作系统</strong>：建议采用主流Linux发行版（如CentOS 7/8, RedHat 8/9, Kylin V10等），确保内核版本稳定。
- <strong>网络环境</strong>：源端与目标端之间网络延迟应低于毫秒级，带宽需满足峰值数据同步需求。
- <strong>防火墙</strong>：放行KFS服务端口（默认管控8089、服务8090、比对8091）及数据库端口。

### 2.2 KFS 版本与兼容性检查
- <strong>版本要求</strong>：双轨并行方案仅在 <strong>KFS企业版</strong> 中支持。请确认已采购并安装对应License。
- <strong>数据库兼容性</strong>：源端与目标端需为KFS支持的主流关系型数据库。具体兼容性列表请参考官方最新支持矩阵。

### 2.3 前置依赖清单
- 确保源端数据库开启归档日志（如Oracle归档、MySQL Binlog、KingbaseES WAL等）。
- 准备专用的同步用户，具备读取归档日志/日志流及在目标端执行DDL/DML的权限。
- 检查服务器时间同步（NTP），确保源端与目标端时间偏差在秒级以内，避免事务序列号冲突。

## 3. 安装部署

### 3.1 源端 KFS 组件安装
1. <strong>解压安装包</strong>：将KFS企业版安装包上传至源端服务器，解压至指定目录。
2. <strong>配置 flysync.ini</strong>：在安装用户 `$HOME` 下编写 `flysync.ini`。
   - 配置 `[defaults]` 段，设置 `install-directory`、`rmi-port`（默认11000）及HA集群相关参数。
   - 配置源端捕获服务段（如 `[mysql_master]` 或对应源库类型），指定 `role=master`。
   - ⚠️ <strong>警告</strong>：`repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 需根据实际集群节点填写，<strong>不得混列源端与目标端节点</strong>。
3. <strong>校验配置</strong>：执行 `fspm validate` 命令校验 `flysync.ini` 语法。

### 3.2 目标端 KFS 组件安装
1. <strong>解压与配置</strong>：在目标端执行相同解压操作。
2. <strong>配置 flysync.ini</strong>：
   - 配置目标端应用服务段（如 `[kes_slave]`），指定 `role=slave`。
   - 确保 `master` 字段指向源端KFS节点IP。
   - 配置HA相关参数，`repl_ha_local_cluster_server_lists` 填写目标端集群节点。
3. <strong>校验配置</strong>：执行 `fspm validate`。

### 3.3 服务启动与状态检查
1. <strong>安装服务</strong>：在源端和目标端分别执行 `fspm install`。
2. <strong>部署License</strong>：将 `license.dat` 复制到安装目录。
3. <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。
4. <strong>验证状态</strong>：
   - 执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
   - <strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。若为 `ERROR` 或 `OFFLINE`，请检查日志。

## 4. 配置步骤

### 4.1 源端捕获配置（Extract）
在 `flysync.ini` 的源端配置段中，需明确数据源连接信息：
- `replication-host` / `replication-port`：源数据库地址。
- `replication-user` / `replication-password`：同步账号。
- `datasource-type`：指定源库类型（如 `mysql`, `kingbase`）。
- `enable-heterogeneous-master=true`：启用异构源支持。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.2 目标端应用配置（Replicat）
在目标端配置段中：
- `master-kufl-port`：指向源端KUFL端口（默认3112）。
- `replication-host` / `replication-port`：目标数据库地址。
- `datasource-type`：指定目标库类型。
- 确保目标端数据库已创建对应Schema，或配置自动建表（若支持）。

### 4.3 双轨并行关键参数说明
- <strong>恢复参数</strong>：默认 `repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。这些参数控制同步中断后的自动恢复尝试，<strong>示例值仅供参考，请根据实际网络稳定性调整</strong>。
- <strong>HA集群</strong>：双轨并行常结合HA使用。HA至少需2台机器+1个虚拟节点。虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁。
- <strong>数据一致性</strong>：双轨期间，<strong>数据一致性需通过应用层或数据库层机制保障最终一致性</strong>，KFS负责传输层的实时同步。

## 5. 验证测试

### 5.1 链路连通性验证
- 执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务上线。
- 检查 `fsrepsvc.log` 和 `replicator-user.log`，确认无连接拒绝或认证失败错误。

### 5.2 数据同步延迟监控
- 通过管控平台或CLI查看 `appliedLastSeqno` 是否持续增长。
- 监控 `appliedLatency`，确保延迟在业务容忍范围内。
- <strong>预期结果</strong>：`state: ONLINE` 且 `appliedLatency` 稳定在低值。

### 5.3 故障切换与回退模拟（概念性）
- <strong>切换测试</strong>：模拟源端故障，验证目标端是否可接管写入（需配合HA或应用层配置）。
- <strong>回退测试</strong>：若切换失败，需具备快速回退至源端的能力，确保业务不中断。
- ⚠️ <strong>警告</strong>：生产环境切换前务必在测试环境完成全流程演练，并备份当前数据。

## 6. 常见问题

### Q：KFS企业版的“双轨并行”方案与普通的单向同步有何区别？
A：普通单向同步通常用于数据仓库或单向数据流动；双轨并行特指在容灾场景下，源端与目标端同时承载业务或保持热备，KFS负责实时同步以支撑快速切换，强调高可用与最终一致性保障。

### Q：在双轨并行期间，如果源端发生写入，目标端如何保证数据最终一致？
A：KFS负责实时捕获源端变更并应用至目标端。在双轨运行期间，目标端通常处于只读或同步写入状态。<strong>最终一致性需结合应用层逻辑（如双写、路由切换）或数据库层事务机制来保障</strong>，KFS确保数据变更不丢失。

### Q：部署 KFS 双轨并行架构前，需要检查源端和目标端数据库的哪些关键参数？
A：需检查源端归档日志开启状态、同步用户权限、数据库字符集兼容性、时区设置及最大连接数。具体参数要求请参照官方支持矩阵。

### Q：如何监控 KFS 进程状态以确认同步链路健康？
A：使用 `fsrepctl services` 查看服务状态，关注 `state: ONLINE`。同时监控日志文件 `fsrepsvc.log` 中的错误信息，以及 `appliedLastSeqno` 的增长情况。

### Q：当同步出现较大延迟时，应优先检查哪些组件或网络环节？
A：优先检查网络带宽与延迟、源端数据库性能（如锁等待、慢查询）、目标端写入性能，以及KFS服务器CPU/内存使用率。

## 7. 最佳实践

### 7.1 监控与告警配置建议
- 配置对 `state: OFFLINE` 或 `ERROR` 的实时告警。
- 监控 `appliedLatency`，设置阈值告警，防止同步积压。
- 定期检查 `failure_record_file.log`，排查重复失败记录。

### 7.2 性能调优注意事项
- 根据数据量调整 `replicator` 的并发线程数。
- 确保源端与目标端网络带宽充足，避免成为瓶颈。
- <strong>1C2G环境一天文档给出的吞吐口径描述增量同步能力，不是全量搬迁指标。全量搬迁对外口径为文档给出的全量搬迁口径</strong>；请勿线性外推性能。

### 7.3 容灾演练规范
- 定期执行切换演练，验证双轨并行下的数据一致性与切换时间。
- 记录演练中的延迟数据与故障点，优化配置。
- 确保回退方案经过验证，避免切换失败导致业务长时间中断。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
