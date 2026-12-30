# 金仓数据库生态｜Kingbase FlySync高可用故障自动切换配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1e0be006-e895-4f9b-98bd-d17db0230e27.webp)

本文旨在指导运维工程师配置<strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong>，以实现高可用（HA）环境下的故障自动切换与数据一致性保障。在数据库主备集群切换或同步组件发生异常的场景中，KFS 具备同步软件层面的故障自动恢复能力及断点续传机制，无需人工干预即可重新建立同步链路。

## 操作目标

本文的操作目标是配置 KFS 在主备数据库切换场景下的自动故障恢复与断点续传功能。通过合理的 HA 架构部署，确保当源端或目标端数据库发生主备切换时，KFS 能够自动检测变化并恢复同步，<strong>避免全量重传导致的数据积压和网络拥塞</strong>。

适用环境为 Linux 操作系统，已部署主备数据库集群（如 KingbaseES 或其他主流关系型数据库），且 KFS 组件已按照高可用模式安装。

## 环境准备

在开始配置前，必须确保底层基础设施满足高可用运行的基本条件。KFS 的自动切换能力依赖于稳定的网络环境和正确的集群节点配置。

### 系统要求与依赖项

确保服务器操作系统内核版本兼容，并关闭防火墙或开放 KFS 所需端口。KFS 运行依赖 Java 环境，请确保已安装 JDK 1.8 或更高版本。

### 前置检查清单

1. <strong>数据库主备状态</strong>：确认源端和目标端数据库主备角色正常，主库可写，备库可读且同步延迟在允许范围内。
2. <strong>网络连通性</strong>：KFS 各节点之间、KFS 与数据库之间网络必须互通。特别是 HA 集群节点间的 RMI 端口（默认 11000/11001）和 KUFL 端口（默认 3112/3113）需开放。
3. <strong>KFS 组件状态</strong>：确保所有 KFS 节点时间同步（NTP 服务正常），避免日志时间戳错乱影响故障判断。

## 安装部署

KFS 的高可用部署需要至少两个节点，建议采用奇数节点以支持仲裁。以下以标准命令行形态展示安装流程。

### KFS 高可用节点安装

在所有 KFS 节点上执行以下操作。假设安装用户为 `kfsadmin`，安装目录为 `/opt/kfs/install`。

1. <strong>解压安装包</strong>

```bash
# 解压 KFS 安装包到指定目录
tar -zxvf KingbaseFlySync.tar.gz -C /opt/kfs/
```

2. <strong>编写配置文件</strong>

在安装用户的 `$HOME` 目录下创建 `flysync.ini`。这是 KFS 的核心配置文件，必须包含 `[defaults]`、源端角色段（如 `[mysql_master]`）和目标端角色段（如 `[kes_slave]`）。

⚠️ <strong>警告</strong>：配置文件中涉及密码等敏感信息，请确保文件权限设置为 `600`，仅安装用户可读写。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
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

3. <strong>验证配置</strong>

```bash
# 进入安装目录执行校验
cd /opt/kfs/install
./fspm validate
```

<strong>预期结果</strong>：命令执行后无报错输出，提示配置校验通过。

4. <strong>安装与启动</strong>

```bash
# 执行安装
./fspm install

# 复制 license.dat 到安装目录
cp license.dat /opt/kfs/install/

# 启动服务
./replicator start
```

5. <strong>验证服务状态</strong>

```bash
# 检查服务状态
./fsrepctl services
```

<strong>预期结果</strong>：所有服务状态显示为 `state: ONLINE`。

💡 <strong>建议</strong>：HA 集群中，`nodeId` 和 `nodeLists` 在 `config.properties` 中必须与 `flysync.ini` 中的 `repl_ha_*` 列表保持一致，且需包含至少一个虚拟节点（端口为 -1）参与仲裁，以确保在节点故障时能正确选主。

## 配置步骤

KFS 的自动切换能力主要通过配置自动恢复参数和高可用集群模式来实现。

### 关键配置文件与参数说明

在 `flysync.ini` 中，以下参数决定了故障恢复的行为：

*   `repl_ha_cluster_mode=true`：启用高可用集群模式。
*   `repl_auto_recovery_max_attempts=30`：自动恢复最大尝试次数。
*   `repl_auto_recovery_delay_interval=60s`：每次恢复尝试前的等待时间。
*   `repl_auto_recovery_reset_interval=300s`：重置恢复计数的间隔时间。

这些参数确保了当同步链路中断时，KFS 会尝试自动重连，而不是立即报错退出。

### 配置数据库主备切换监听机制

KFS 通过监听源端数据库的日志流来感知数据变化。当数据库发生主备切换时，源端 IP 或端口可能发生变化。

1. <strong>配置动态主节点识别</strong>：确保 `master` 字段指向的是虚拟 IP（VIP）或负载均衡地址，而非物理 IP。这样在主备切换时，VIP 漂移，KFS 仍能通过 VIP 连接到新的主库。
2. <strong>HA 集群节点配置</strong>：在 `repl_ha_local_cluster_server_lists` 中列出所有目标端节点，在 `repl_ha_master_cluster_server_lists` 中列出所有源端节点。

⚠️ <strong>警告</strong>：严禁将源端和目标端节点混入同一个 `local_cluster` 列表中。源端集群和目标端集群必须物理隔离配置。

### 配置断点续传参数

KFS 支持断点续传，依赖 `appliedLastSeqno` 记录。无需额外配置参数，只要同步链路恢复，KFS 会自动从上次提交的序列号位置继续同步。

💡 <strong>建议</strong>：定期监控 `appliedLastSeqno` 的增长情况，确保同步进度正常。若发现序列号停滞，需检查网络或数据库锁情况。

## 验证测试

配置完成后，必须通过模拟故障来验证自动切换和断点续传功能。

### 验证同步链路在数据库切换后的自动恢复

1. <strong>正常同步验证</strong>：确认当前同步状态为 `state: ONLINE`，且 `appliedLatency` 较低。
2. <strong>模拟主备切换</strong>：在数据库层执行主备切换操作。
3. <strong>观察 KFS 反应</strong>：
   *   KFS 会短暂检测到连接断开。
   *   根据 `repl_auto_recovery_*` 配置，KFS 会自动尝试重新连接新的主库（通过 VIP）。
   *   连接成功后，同步状态应自动恢复为 `state: ONLINE`。

<strong>预期结果</strong>：数据库切换后，KFS 无需人工重启，<strong>在数分钟内自动恢复同步</strong>，且数据无丢失。

### 验证断点续传功能有效性

1. <strong>记录当前序列号</strong>：在切换前，记录 `appliedLastSeqno` 的值。
2. <strong>执行切换</strong>：执行数据库主备切换。
3. <strong>检查恢复后序列号</strong>：同步恢复后，检查 `appliedLastSeqno` 是否从切换前的值继续增长，而非重置为 0。

<strong>预期结果</strong>：`appliedLastSeqno` 连续增长，证明断点续传生效。

### 网络故障模拟与恢复验证

使用 `iptables` 模拟网络中断，验证 KFS 的网络恢复机制。

```bash
# 在 KFS 节点上执行，模拟断网
iptables -A OUTPUT -d DB_HOST -j DROP
```

<strong>预期结果</strong>：KFS 日志中会出现连接错误，但服务保持运行。当执行 `iptables -F` 恢复网络后，KFS 应自动重连并恢复同步，状态变为 `state: ONLINE`。

## 常见问题

### Q：KFS 在数据库主备切换后，是否需要手动重启同步进程？
A：不需要。只要配置了 `repl_ha_cluster_mode=true` 和自动恢复参数，KFS 会自动检测主库变化并重连。

### Q：如何确认 KFS 已经成功识别到数据库主备角色的变化？
A：查看 KFS 日志文件 `fsrepsvc.log` 和 `replicator-user.log`。当检测到主库 IP 或连接变化时，日志中会有重连成功的记录，且 `fsrepctl services` 显示状态恢复为 `ONLINE`。

### Q：断点续传失败如何排查？
A：首先检查 `appliedLastSeqno` 是否停滞。其次检查源端数据库是否产生大量事务导致日志轮转过快，或检查网络是否稳定。若日志中出现 `seqno mismatch` 错误，需检查源端数据一致性。

### Q：主备切换期间数据不一致如何处理？
A：KFS 保证最终一致性。在切换瞬间，若发生脑裂或双主写入，可能导致数据冲突。建议在主备切换期间暂停 KFS 同步，待主备稳定后再启动，或使用 KFS 的冲突解决策略。

### Q：网络抖动导致同步中断的常见原因？
A：网络抖动导致 TCP 连接超时。KFS 的自动恢复机制会重试，但若抖动频繁，可能导致 `repl_auto_recovery_max_attempts` 耗尽。建议优化网络稳定性，并适当增加 `repl_auto_recovery_max_attempts`。

## 最佳实践

### 监控与告警配置建议

配置监控系统对 KFS 的 `state` 和 `appliedLatency` 进行实时监控。当状态变为 `OFFLINE` 或 `ERROR` 时，立即发送告警。

💡 <strong>建议</strong>：将 `appliedLatency` 的阈值设置为业务可接受的最大延迟，以便在自动恢复前发现潜在问题。

### 定期演练主备切换与同步恢复

定期（如每季度）进行主备切换演练，验证 KFS 的自动恢复能力。记录切换过程中的同步中断时间和数据恢复时间，优化配置参数。

通过上述配置和验证，<strong>KFS 能够在复杂的高可用环境中提供可靠的数据同步保障</strong>，确保业务连续性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
