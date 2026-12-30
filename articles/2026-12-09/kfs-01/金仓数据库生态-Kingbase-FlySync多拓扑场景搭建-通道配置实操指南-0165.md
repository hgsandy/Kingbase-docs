# 金仓数据库生态｜Kingbase FlySync多拓扑场景搭建：通道配置实操指南

本文面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份<strong>跟着做就能跑通</strong>的多拓扑场景配置指南。KFS利用灵活软件架构，原生支持1对1、1对多、多对1、级联、双向及跨网段、跨隔离装置等多种同步复制拓扑结构。通过修改 `flysync.ini` 配置文件，您可以精准定义源端与目标端连接、控制同步范围，并配置自动恢复机制，从而构建稳定高效的数据同步链路。

## 1. 操作目标与适用环境

### 1.1 本文目标
本指南的核心目标是帮助读者在已部署KFS基础环境的前提下，通过配置多通道实现复杂的同步拓扑。重点解决以下决策问题：
1.  <strong>拓扑选择</strong>：根据业务需求选择1对多或级联等拓扑，并通过配置落地。
2.  <strong>配置细节</strong>：在 `flysync.ini` 中准确配置源端（Master）和目标端（Slave）的连接信息及角色。
3.  <strong>范围控制</strong>：仅同步特定的库或表，避免全量同步带来的性能压力。
4.  <strong>端口规划</strong>：在多通道或集群环境下，合理分配RMI和KUFL端口以避免冲突。
5.  <strong>故障恢复</strong>：配置增量同步的自动恢复参数，减少网络波动导致的中断影响。

### 1.2 适用场景与版本说明
本文适用于多种主流关系型数据库、开源数据库、云数据库及消息队列之间的异构数据同步场景。KFS版本序列与数据库产品相互独立，本文配置逻辑基于通用KFS架构，具体兼容性建议向厂商确认。

## 2. 环境准备与前置检查

### 2.1 系统与环境要求
在开始配置前，请确保源端和目标端数据库网络互通，且KFS安装用户具备对配置目录的读写权限。

### 2.2 前置检查清单
- [ ] 确认源端数据库已开启归档日志或二进制日志（Binlog/WAL），这是增量同步的基础。
- [ ] 确认目标端数据库已创建对应的同步用户，并赋予必要的读取权限。
- [ ] 检查防火墙或安全组策略，确保KFS所需端口（如RMI、KUFL、管控平台端口）已放行。
- [ ] 备份现有的 `flysync.ini` 配置文件，以防配置错误导致服务异常。

## 3. 多拓扑场景安装部署

### 3.1 基础服务部署
若尚未安装KFS，请遵循标准安装链路：解压安装包 → 在安装用户 $HOME 写 `flysync.ini` → 执行 `fspm validate`（整行不带参数）→ 执行 `fspm install` → 复制 `license.dat` 到安装目录 → 启动服务 `replicator start`。

### 3.2 多节点部署准备
对于1对多或多对1拓扑，需要在同一台或多台服务器上部署多个KFS实例。每个实例需拥有独立的安装目录、配置文件及端口规划。

## 4. 核心配置步骤：多通道与拓扑搭建

### 4.1 配置文件定位与备份
KFS的核心配置文件为 `flysync.ini`，通常位于安装目录或用户主目录下。
<strong>预期结果</strong>：能够成功读取并备份当前配置。
```bash
# 备份现有配置
cp ~/flysync.ini ~/flysync.ini.bak
```

### 4.2 定义源端（Master）连接参数
在 `flysync.ini` 中，使用 `[mysql_master]` 节点定义源端。无论源端实际是Oracle、MySQL还是其他数据库，统一使用 `master` 角色标识。

<strong>关键配置点</strong>：
- `role=master`：标识为源端。
- `master=<源端IP>`：源端KFS服务IP。
- `replication-host=<源端数据库IP>`：源端数据库实际地址。
- `datasource-type=<数据库类型>`：如mysql, kingbase等。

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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
<strong>验证方法</strong>：执行 `fspm validate`，确保无语法错误。

### 4.3 定义目标端（Slave）连接参数
使用 `[kes_slave]` 节点定义目标端。

<strong>关键配置点</strong>：
- `role=slave`：标识为目标端。
- `master=<源端IP>`：指向源端KFS服务IP。
- `replication-host=<目标端数据库IP>`：目标端数据库实际地址。
- `replication-port=<目标端数据库端口>`：目标端数据库端口。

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
<strong>预期结果</strong>：配置文件中源端与目标端角色区分明确，IP和端口指向正确。

### 4.4 指定同步范围（库/表过滤）
默认情况下，KFS会解析所有表对象的DML语句。为避免性能压力，建议使用 `property=replicator.filter.replicate.do` 指定同步范围。

<strong>示例</strong>：仅同步 `flysync` 库下的所有表。
```ini
# 在 [mysql_master] 或全局 [defaults] 中配置
property=replicator.filter.replicate.do=flysync.*
```
<strong>验证方法</strong>：在源端 `flysync` 库执行INSERT/UPDATE/DELETE，检查目标端是否仅该库数据发生变化。

### 4.5 配置网络端口（RMI/KUFL）
在多通道或集群部署中，端口冲突是常见问题。
- <strong>RMI端口</strong>：默认11000，用于KFS实例间的RMI通信。
- <strong>KUFL端口</strong>：默认3112，用于源端捕获服务与目标端应用服务间的通信。

<strong>操作建议</strong>：
若部署多个实例，请在 `flysync.ini` 的 `[defaults]` 或各节点中修改 `rmi-port` 和 `kufl-port`，确保唯一性。
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000  # 确保每个实例唯一
repl_ha_cluster_mode=true
# ... 其他HA配置
```
<strong>验证方法</strong>：使用 `netstat -tuln | grep <端口>` 确认端口未被占用。

### 4.6 配置增量同步自动恢复
为应对网络波动，需配置自动恢复参数。

<strong>关键参数</strong>：
- `repl_auto_recovery_max_attempts`：自动恢复最大尝试次数（默认30，示例值）。
- `repl_auto_recovery_delay_interval`：自动恢复延迟间隔（默认60s，示例值）。
- `repl_auto_recovery_reset_interval`：自动恢复重置间隔（默认300s，示例值）。

```ini
# 在源端节点配置
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
<strong>预期结果</strong>：网络中断后，KFS服务能自动重试连接，无需人工干预重启。

## 5. 验证测试：链路连通性与同步验证

### 5.1 服务状态检查
安装并配置完成后，启动服务并检查状态。
```bash
# 检查服务状态
fsrepctl services
```
<strong>预期结果</strong>：看到 `state: ONLINE`。若为 `OFFLINE` 或 `ERROR`，需检查日志 `fsrepsvc.log` 或 `failure_record_file.log`。

### 5.2 同步链路连通性测试
使用 `fsrepctl wait` 命令等待服务达到指定状态。
```bash
# 等待服务进入ONLINE状态，超时时间60秒
fsrepctl wait -state ONLINE -limit 60
```
<strong>验证方法</strong>：命令执行成功返回，且服务状态显示为 `ONLINE`。

### 5.3 数据同步效果验证
在源端执行DML操作，观察目标端数据变化及同步延迟。
<strong>验证方法</strong>：
1. 源端插入一条测试记录。
2. 检查目标端是否出现该记录。
3. 使用 `fsrepctl -service <服务名> status` 查看 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围。

## 6. 常见问题 (FAQ)

### Q：在 `flysync.ini` 中，如何正确区分源端数据库和目标端数据库的角色配置？
A：在配置文件中，使用 `[mysql_master]` 节点配置源端数据库信息，使用 `[mysql_slave]` 节点配置目标端数据库信息。需确保 `master` 参数指向源端IP，`replication-host` 指向目标端IP。

### Q：我希望只同步 `flysync` 库下的所有表，应该如何配置过滤参数？
A：在配置文件中添加或修改参数 `property=replicator.filter.replicate.do=flysync.*`，这将指示KFS仅解析和同步 `flysync` 库下的所有表对象DML。

### Q：部署多通道时，RMI 端口和 KUFL 端口冲突怎么办？
A：KFS 默认 RMI 端口为 11000，KUFL 端口为 3112。在多实例或多通道部署时，必须在 `flysync.ini` 中为不同的实例配置唯一的 `rmi-port` 和 `kufl-port`，避免端口占用冲突。

### Q：同步链路因网络波动中断，如何配置自动恢复机制？
A：配置 `repl_auto_recovery_max_attempts` 设置最大重试次数，`repl_auto_recovery_delay_interval` 设置重试延迟间隔，以及 `repl_auto_recovery_reset_interval` 设置重置间隔，以实现增量同步的自动断点续传。

### Q：KFS 支持哪些复杂的同步拓扑结构？
A：KFS 支持 1对1、1对多、多对1、级联同步、双向同步，以及跨网段、跨网络隔离装置（如单向通信光闸、物理隔离网络、防火墙）的同步场景。

## 7. 最佳实践

### 7.1 拓扑规划建议
<strong>💡 建议</strong>：在进行1对多或多对1拓扑规划时，务必确保源端和目标端的网络带宽足以支撑峰值同步流量。对于跨网段或跨隔离装置场景，建议先进行小批量数据同步测试，验证延迟和丢包情况，再逐步扩大同步范围。

### 7.2 配置管理规范
<strong>💡 建议</strong>：建立配置文件版本管理制度。每次修改 `flysync.ini` 前，务必执行 `fspm validate` 校验语法，并备份旧配置。对于生产环境，建议将同步范围（`property=replicator.filter.replicate.do`）配置得尽可能精确，以减少不必要的网络传输和数据库负载。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
