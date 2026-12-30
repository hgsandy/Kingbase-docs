# 金仓数据库生态｜Kingbase FlySync实时数据集成：高可用部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/b17cb404-f83b-458e-a2ec-606618dc58cd.webp)

本文旨在为DBA和运维工程师提供<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>的高可用（HA）部署实操指南。KFS基于增量日志解析技术，支持异构数据源之间的实时数据集成、容灾及平滑迁移。通过配置HA集群，可实现主备自动切换与断点续传，解决单点故障风险，确保<strong>端到端的事务级数据完整性</strong>。

## 1. 操作目标

### 1.1 本文目标
本文档指导用户完成KFS的安装、HA集群配置及验证。重点在于通过`repl_ha_cluster_mode`及相关节点列表配置，实现<strong>主备自动切换</strong>能力。部署完成后，需验证同步链路在节点故障后的自动恢复及数据连续性。

### 1.2 适用场景与环境
- <strong>适用场景</strong>：同城/异地灾备、数据库平滑迁移、数据集中共享与分发、应用上云迁移。
- <strong>适用环境</strong>：支持中标麒麟、银河麒麟及其他Linux操作系统；支持X86、龙芯、飞腾、鲲鹏等CPU硬件体系结构。
- <strong>数据源支持</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。

## 2. 环境准备

### 2.1 系统硬件与OS要求
KFS对资源占用极少，同步进程对源系统的CPU占用率通常控制在较低水平。需确保服务器操作系统为支持的Linux发行版，并具备足够的磁盘I/O性能以支撑实时日志解析。

### 2.2 依赖组件与前置检查
安装前请确认已安装JDK环境（若使用图形化安装程序需GUI支持，静默安装无需GUI）。检查源数据库是否开启归档日志及最小附加日志（Supplemental Logging），这是KFS进行增量日志解析的前提。

### 2.3 端口规划清单
需确保以下端口在防火墙中开放，且未被其他服务占用：
- <strong>RMI/JMX端口</strong>：默认11000/11001（配置在`flysync.ini`的`rmi-port`）。
- <strong>KUFL端口</strong>：默认3112（用于日志采集）。
- <strong>管控平台</strong>：默认8089。
- <strong>服务中心</strong>：默认8090。
- <strong>比对服务</strong>：默认8091。
- <strong>HA示例端口</strong>：配置示例中常出现8081，此为示例端口，实际部署请根据环境规划，避免与管控平台默认端口混淆。

## 3. 安装部署

### 3.1 下载与解压安装包
在目标服务器解压KFS安装包至指定目录。安装包包含图形化安装程序、服务中心（manager）、管控平台（console）、比对服务（compare）及同步程序（replicator）。

### 3.2 执行静默安装
推荐使用静默安装方式，便于自动化运维。
1. 在安装用户 `$HOME` 目录下编写 `flysync.ini` 配置文件。
2. 执行校验命令：
```bash
fspm validate
```
3. 执行安装命令：
```bash
fspm install
```
4. 复制 `license.dat` 到安装目录 `install-directory`。

⚠️ <strong>警告</strong>：严禁在命令中臆造 `start.sh` 或 `<安装包解压目录>/tools` 等路径，所有配置应写入 `flysync.ini` 的 `[defaults]` 段，由 `fspm install` 自动更新 profile-script。

### 3.3 关键组件启动验证
启动同步服务并检查状态：
```bash
replicator start
fsrepctl services
```
预期结果：看到各服务 `state: ONLINE`。若状态为 `ERROR` 或 `OFFLINE`，请检查日志 `fsrepsvc.log` 及 `failure_record_file.log`。

## 4. 配置步骤

### 4.1 基础同步配置（Filter与Extractor）
在 `flysync.ini` 中配置源端和目标端的基本信息。
- <strong>指定同步范围</strong>：使用 `property=replicator.filter.replicate.do` 控制同步对象，如 `flysync.*` 表示同步该库下所有表的DML。
- <strong>避免乱码</strong>：在源端为MySQL时，设置 `enable-heterogeneous-master=true` 以避免字符串解析乱码。

### 4.2 HA集群模式配置
HA配置是核心，需区分源端集群（Master）和目标端集群（Local）。

<strong>目标端配置示例（`flysync.ini`）：</strong>
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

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

<strong>HA包 `config.properties` 配置（位于conf目录）：</strong>
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
⚠️ <strong>注意</strong>：`nodeId`/`nodeLists` 仅出现在 `config.properties` 中；`flysync.ini` 中的HA键为 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*`。源端和目标端集群成员不得混列。HA至少需2台机器加1个虚拟节点，虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁。

### 4.3 源端唯一性标识配置
在源端（如MySQL）配置中，必须设置唯一的 `serverId`：
```ini
property=replicator.extractor.dbms.serverId=1001
```
该值需与MySQL数据库节点的 `serverId` 唯一，避免冲突。

## 5. 验证测试

### 5.1 安装完整性验证
执行 `fsrepctl services`，确认所有组件状态为 `ONLINE`。检查日志文件 `fsrepsvc.log` 无报错启动信息。

### 5.2 HA高可用切换验证
1. 模拟主节点宕机。
2. 观察剩余节点是否自动选主。
3. 执行以下命令等待状态恢复：
```bash
fsrepctl wait -state ONLINE -limit 300
```
预期结果：新主节点状态恢复为 `ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 短暂升高后恢复正常。

### 5.3 数据同步一致性验证
在源端插入测试数据，确认目标端实时出现。断开网络或重启源数据库，恢复后检查KFS是否自动断点续传，确保<strong>数据不丢失</strong>。

## 6. 常见问题

### Q: HA切换后同步中断
A: 检查 `failure_record_file.log`。若因网络抖动导致，KFS支持自动恢复。若长时间未恢复，检查 `repl_auto_recovery_max_attempts`（默认30次）是否耗尽，可适当调大。

### Q: 异构数据乱码问题
A: 确保源端为MySQL时，`flysync.ini` 中配置了 `enable-heterogeneous-master=true`。同时检查源端和目标端的字符集设置是否一致。

### Q: 源端ServerId冲突
A: 报错提示 `serverId` 重复。请检查 `property=replicator.extractor.dbms.serverId` 是否与源数据库实例的 `serverId` 冲突，确保全局唯一。

### Q: 端口占用错误
A: 检查 `rmi-port` (11000)、`kufl-port` (3112) 及管控/服务中心端口（8089/8090）是否被占用。HA示例中的8081端口若被占用，请修改为规划端口。

### Q: 同步延迟过高
A: 检查网络带宽及源端数据库I/O。KFS最小延迟可达50ms，若延迟高，需排查源端日志生成速度或网络传输瓶颈。

## 7. 最佳实践

💡 <strong>建议</strong>：在配置HA集群时，务必确保 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 包含的节点集合完全一致，避免因成员列表不一致导致选主失败。

💡 <strong>建议</strong>：定期监控 `appliedLatency` 指标。若发现延迟持续升高，应检查源端归档日志是否及时清理，以及目标端写入性能是否成为瓶颈。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
