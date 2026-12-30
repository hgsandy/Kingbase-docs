# 金仓数据库生态｜Kingbase FlySync实现异构数据分发：部署实操指南

本文旨在为已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师提供一份“跟着做就能跑通”的实操指南。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，与KingbaseES互补。我们将聚焦于<strong>数据分发</strong>这一核心场景，详细讲解如何搭建从异构源端（如Oracle、MySQL）到目标端（如KingbaseES、MySQL）的实时同步链路，涵盖安装、配置、拓扑分发（一对多/级联）、验证及监控全流程。

适用环境：Linux操作系统（CentOS 7+ / RHEL 7+），KFS服务端与客户端节点网络互通，源端与目标端数据库服务正常。

## 1. 操作目标与环境准备

### 1.1 本文目标与适用场景

本指南的目标是帮助用户快速完成KFS的安装与基础配置，实现异构数据平台间的实时、增量数据同步与分发。KFS支持数据集中共享与分发，适用于<strong>异地容灾、数据集中共享与分发、数据分析平台建设、云迁移、数据库负载均衡、双轨并行、实时数据仓库</strong>等场景。

KFS的核心能力包括：
- <strong>异构同步</strong>：支持多种主流关系型数据库、开源数据库及云数据库间的实时增量同步。
- <strong>复杂拓扑</strong>：支持一对一、一对多、多对一、级联等多种同步拓扑结构。
- <strong>高可靠机制</strong>：具备断点续传、数据一致性比对与修复能力。
- <strong>可视化监控</strong>：提供Web管理平台，实时监控同步链路状态。

### 1.2 系统要求与依赖项检查清单

在开始部署前，请确保满足以下基础条件：
1. <strong>操作系统</strong>：Linux发行版，内核版本建议3.10以上。
2. <strong>Java环境</strong>：服务端需安装JDK 1.8或以上版本。
3. <strong>网络端口</strong>：确保防火墙放行KFS默认端口（管控平台8089、服务中心8090、比对服务8091、RMI端口11000等）。
4. <strong>源端数据库权限</strong>：源端需开通用于同步的账号权限，并开启归档日志（如Oracle归档、MySQL binlog）。
5. <strong>资源评估</strong>：同步进程对源系统的CPU占用率通常控制在<strong>5%以内</strong>，最小同步延迟可达<strong>50ms</strong>。

## 2. KFS 安装部署实操

### 2.1 服务端安装与初始化

以下操作以Linux命令行形态进行，假设安装包为 `kfs-server.tar.gz`。

<strong>步骤1：解压安装包</strong>
```bash
tar -zxvf kfs-server.tar.gz -C /opt/kfs/
```

<strong>步骤2：编写配置文件</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini`。这是KFS的核心配置文件，需根据实际拓扑填写源端（Extract）和目标端（Replicat/Target）信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他默认配置...

[mysql_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<your_password>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 过滤规则示例：只同步flysync库下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

[kes_target]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<your_password>
datasource-type=kingbase
```

<strong>步骤3：校验配置</strong>
使用 `fspm validate` 命令检查配置文件的语法正确性。

```bash
cd <安装包解压目录>/tools
./fspm validate
```
<strong>预期结果</strong>：输出 `Validation successful` 或类似成功提示，无报错信息。

<strong>步骤4：安装服务</strong>
```bash
./fspm install
```

<strong>步骤5：部署License</strong>
将获取的 `license.dat` 文件复制到安装目录。
```bash
cp license.dat /opt/kfs/install/
```

<strong>步骤6：启动服务</strong>
```bash
./replicator start
```

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认所有服务状态为 `state: ONLINE`。

### 2.2 客户端/适配器部署

客户端（Adapter）通常部署在源端数据库服务器上，用于捕获日志。
1. 解压KFS客户端包。
2. 配置 `flysync.ini`，指向服务端地址。
3. 启动客户端进程。
*注：具体客户端命令因版本和部署模式略有差异，请参考对应版本的《安装手册》。*

## 3. 异构数据分发配置指南

### 3.1 源端捕获任务配置 (Extract)

源端配置重点在于指定数据源类型和同步范围。
- <strong>datasource-type</strong>：指定源数据库类型（如 `mysql`, `oracle`, `kingbase`）。
- <strong>property=replicator.filter.replicate.do</strong>：定义同步对象范围。例如 `flysync.*` 表示同步 `flysync` 库下的所有表。若需同步多库，可使用通配符或逗号分隔。
- <strong>enable-heterogeneous-master=true</strong>：启用异构同步支持，允许源端与目标端数据库类型不同。

### 3.2 目标端投递任务配置 (Replicat)

目标端配置重点在于连接目标数据库并应用数据。
- <strong>datasource-type</strong>：指定目标数据库类型（如 `kingbase`, `mysql`）。
- <strong>replication-host/port/user/password</strong>：填写目标数据库的连接信息。
- <strong>kufl-port</strong>：KUFL（Kingbase Unified File Log）端口，用于与源端通信。

### 3.3 分发拓扑配置 (一对多/级联示例)

KFS支持灵活的数据分发拓扑。

<strong>场景A：一对多分发（1源 -> N目标）</strong>
在 `flysync.ini` 中，定义一个 `role=master` 的源端，和多个 `role=slave` 的目标端。每个目标端独立配置其 `replication-host` 指向不同的目标数据库实例。
- <strong>源端</strong>：只需配置一次Extract任务。
- <strong>目标端</strong>：每个目标节点独立安装并配置Replicat任务，指向同一个源端Master。

<strong>场景B：级联分发（Chain Replication）</strong>
适用于跨地域或网络受限场景。
- 第一跳：源端 -> 中间节点A
- 第二跳：中间节点A -> 最终目标B
- <strong>配置要点</strong>：中间节点A既是某个任务的Slave，又是另一个任务的Master。需在A上部署两个KFS实例或配置多角色，确保KUFL端口不冲突。

<strong>⚠️ 警告</strong>：在配置级联拓扑时，务必确保中间节点的磁盘空间和日志保留策略，避免日志堆积导致同步中断。

## 4. 验证测试与数据监控

### 4.1 链路连通性与数据一致性验证

<strong>步骤1：启动同步任务</strong>
```bash
fsrepctl start -service <服务名>
```

<strong>步骤2：验证数据同步</strong>
在源端插入测试数据，观察目标端是否实时出现。
```sql
-- 源端插入
INSERT INTO test_table (id, name) VALUES (1, 'test_kfs');
-- 目标端查询
SELECT * FROM test_table WHERE id = 1;
```

<strong>步骤3：一致性比对</strong>
使用KFS内置的比对服务或命令行工具进行全量/增量数据比对，确保源端与目标端数据一致。
```bash
fsrepctl compare -service <服务名>
```
<strong>预期结果</strong>：比对结果显示 `Consistent` 或无差异报告。

### 4.2 实时监控指标解读

通过KFS提供的<strong>可视化Web管理平台</strong>（默认端口8089）进行监控：
1. <strong>同步数据量</strong>：查看历史/今日/昨日累计同步量，以及日环比变化。
2. <strong>延迟监控</strong>：查看最大延迟时间及<strong>延迟时间TOP10</strong>链路。正常生产环境下，延迟应保持在毫秒级。
3. <strong>实时速度</strong>：监控实时同步速度（条数/分钟），评估链路负载。
4. <strong>同步成功率</strong>：确保成功率接近100%，若有失败，需点击详情查看错误日志。

## 5. 常见问题排查 (FAQ)

### Q：KFS是否支持从Oracle到MySQL的异构数据分发？
A：是的，KFS核心能力即为异构数据同步，明确支持Oracle (10g/11g/12c/19c) 到MySQL (5.5.48/5.7/8.0) 的实时增量同步。配置时需分别指定 `datasource-type` 为 `oracle` 和 `mysql`，并启用 `enable-heterogeneous-master=true`。

### Q：在数据分发场景中，KFS的最大并发链路数或节点数限制是多少？
A：官方文档未明确单实例最大并发链路数的具体固定值。该限制主要取决于硬件配置（CPU/内存）及网络带宽。通常支持多节点同步场景，<strong>具体限制取决于资源分配</strong>。建议参考官方基准测试报告或联系技术支持获取特定架构下的最大节点数建议。

### Q：如果同步链路中断，KFS是否支持自动恢复？
A：支持。KFS具备<strong>断点续传</strong>功能。当网络抖动或目标端短暂不可用导致同步中断后，链路恢复时，KFS会自动从断点处继续同步，无需全量重传，确保数据连续性和完整性。

### Q：KFS对源数据库的性能影响有多大？
A：影响极低。同步进程对源系统的CPU占用率通常控制在<strong>5%以内</strong>，且最小同步延迟可达<strong>50ms</strong>，适合生产环境实时分发，不会对源库业务造成显著干扰。

### Q：如何监控数据分发的实时状态和延迟？
A：通过KFS提供的<strong>可视化Web管理平台</strong>。可实时查看同步速度（条数/分钟）、延迟时间、同步成功率、链路数据量及<strong>延迟时间TOP10</strong>等详细指标，帮助运维人员快速定位瓶颈链路。

## 6. 最佳实践建议

### 6.1 高可用与断点续传配置

为确保数据分发的可靠性，建议在生产环境中部署KFS高可用（HA）集群。
- <strong>HA拓扑</strong>：至少部署2台服务器+1个虚拟仲裁节点。
- <strong>配置要点</strong>：在 `flysync.ini` 中配置 `repl_ha_cluster_mode=true`，并正确设置 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists`。
- <strong>优势</strong>：当主节点故障时，KFS会自动切换至备用节点，实现<strong>零中断</strong>或<strong>最小中断</strong>的数据同步，保障业务连续性。

### 6.2 性能调优建议

1. <strong>批量提交</strong>：在源端配置合适的批量提交大小（Batch Size），平衡IO压力与同步延迟。
2. <strong>网络优化</strong>：确保源端、KFS服务端、目标端之间网络带宽充足，延迟低。对于<strong>单数据源日增归档量≤5TB</strong>的大规模场景，建议专线传输。
3. <strong>资源隔离</strong>：将KFS进程部署在独立服务器或容器中，避免与源库业务争抢CPU和内存资源。
4. <strong>定期比对</strong>：建议定期（如每日凌晨）执行全量数据比对，确保长期运行后的数据一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
