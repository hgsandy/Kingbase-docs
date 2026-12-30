# 金仓数据库生态｜Kingbase FlySync异构数据同步运维管理实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/68f0344d-c10b-484c-8d22-e6f7d6c13445.webp)

本文档旨在为已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师提供一份“跟着做就能跑通”的实操指南。KFS是一款专业的异构数据同步工具，与[KingbaseES数据库产品](https://www.kingbase.com.cn/product/details_552_584.html)相互独立，专注于实现异构数据源之间的实时同步、容灾及平滑迁移。本文覆盖从基础安装、HA高可用配置到日常运维监控的全链路操作，帮助读者解决异构环境下的同步连通性、高可用切换及故障排查痛点。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次实操的核心目标是完成KFS在异构环境（如多种主流数据库及数据源之间）的部署，并建立高可用（HA）同步链路。通过配置，实现<strong>端到端事务级数据完整性</strong>保障，确保同步服务具备断点续传、错误跳过及自动恢复能力。

### 1.2 环境准备与前置检查
在开始安装前，请确保目标服务器满足以下基础条件：
*   <strong>操作系统</strong>：支持主流Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04等）。
*   <strong>网络连通性</strong>：源端数据库、目标端数据库及KFS服务器之间需保持网络互通，确保数据库端口（如MySQL 3306, KingbaseES 54321等）及KFS内部通信端口（RMI 11000, KUFL 3112等）白名单开放。
*   <strong>数据库账号</strong>：源端需具备读取日志权限的同步用户（如`sync_user`），目标端需具备写入权限的用户。
*   <strong>版本确认</strong>：不同版本的KFS在配置细节上可能存在差异，<strong>具体版本兼容性建议向厂商确认</strong>。本文配置基于通用企业版逻辑编写，若使用特定版本，请以该版本官方手册为准。

## 2. 安装部署实操

KFS的安装采用命令行形态，核心逻辑为解压、配置、校验、安装及启动。

### 2.1 基础安装与环境变量配置
1.  <strong>解压安装包</strong>：将KFS安装包解压至指定目录。
2.  <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3.  <strong>执行校验与安装</strong>：使用 `fspm` 工具进行完整性校验并安装服务。

```bash
# 1. 解压（假设安装包在 /opt）
tar -zxvf KingbaseFlySync-*.tar.gz -C /opt/kfs/

# 2. 编写 flysync.ini（关键配置见第3节）
vim ~/.flysync.ini

# 3. 校验配置
fspm validate

# 4. 安装服务
fspm install

# 5. 复制 License 文件到安装目录
cp license.dat /opt/kfs/install/
```

> <strong>预期结果</strong>：执行 `fspm install` 后，系统应提示服务安装成功，并在安装目录下生成相应的服务脚本和数据目录。

### 2.2 关键端口与角色初始化
KFS依赖多个端口进行内部通信和管理，需确保防火墙已放行：
*   <strong>RMI端口</strong>：默认 `11000`，用于服务间远程调用。
*   <strong>KUFL端口</strong>：默认 `3112`，用于增量日志传输。
*   <strong>管控平台</strong>：默认HTTP端口 `8089`，非 `8081` 或 `8088`。
*   <strong>服务中心</strong>：默认 `8090`。
*   <strong>比对服务</strong>：默认 `8091`。

⚠️ <strong>警告</strong>：`8081` 仅在部分HA示例配置中出现，实际部署请以 `8089` 为管控平台默认值，或根据实际自定义配置调整。

## 3. 核心配置步骤

`flysync.ini` 是KFS的核心配置文件，需按角色（源端Master/目标端Slave）分别配置。

### 3.1 数据源连接配置
以下配置展示了源端（MySQL Master）和目标端（KingbaseES Slave）的基础连接参数。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 注意：HA相关参数见3.2节，此处先保留基础项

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
# 异构同步关键：避免MySQL字符串乱码
enable-heterogeneous-master=true
# 同步范围过滤：默认解析所有表DML，可指定具体表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# MySQL ServerID唯一性
property=replicator.extractor.dbms.serverId=1001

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

<strong>关键参数说明</strong>：
*   `role`：源端设为 `master`，目标端设为 `slave`。
*   `enable-heterogeneous-master=true`：<strong>异构同步关键配置</strong>，用于解决源端与目标端字符集或数据类型差异导致的乱码问题。
*   `property=replicator.filter.replicate.do`：控制同步范围。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 3.2 HA高可用集群配置（企业版特性）
若需部署高可用集群，需在 `flysync.ini` 的 `[defaults]` 段及目标端的 `config.properties` 中配置HA参数。

<strong>1. flysync.ini 中的HA配置</strong>：
```ini
[defaults]
# 开启HA集群模式
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>2. 目标端 conf 目录下的 `config.properties`</strong>：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>HA配置硬约束</strong>：
*   <strong>节点ID格式</strong>：`IP:PORT::PRIORITY`。数字越大优先级越高。
*   <strong>虚拟节点</strong>：HA至少需2台机器+1个虚拟节点。虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
*   <strong>列表一致性</strong>：`repl_ha_local_cluster_server_lists`（目标端）与 `config.properties` 的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致。
*   <strong>自动恢复参数</strong>：
    *   `repl_auto_recovery_max_attempts`：默认30次（示例中可能有100，请以实际默认值30为准，100为示例值）。
    *   `repl_auto_recovery_delay_interval`：默认60秒（示例中10s为示例值）。
    *   `repl_auto_recovery_reset_interval`：默认300秒。

## 4. 运维管理与验证测试

### 4.1 服务启停与状态监控
安装完成后，启动同步服务并检查状态。

```bash
# 1. 启动服务
replicator start

# 2. 查看服务状态
fsrepctl services
# 或查看特定服务状态
fsrepctl -service <服务名> status
```

> <strong>验证方法</strong>：执行状态查询后，应看到服务的 `state` 字段显示为 <strong>`ONLINE`</strong>。若显示 `OFFLINE` 或 `ERROR`，需检查日志 `fsrepsvc.log` 或 `replicator-user.log`。

### 4.2 同步链路验证与异常处理实操
KFS提供丰富的运维管理功能，支持在不停止服务的情况下进行故障恢复。

1.  <strong>刷新服务列表</strong>：在管控平台或命令行中刷新，获取最新服务状态。
2.  <strong>查询服务</strong>：支持按状态（异常/正常/连接中）、角色、IP、服务名进行筛选查询。
3.  <strong>上线/下线操作</strong>：对状态为“异常”或“正常-正在连接源端”的服务，可执行上线或下线操作。
4.  <strong>断点续传与错误跳过</strong>：
    *   <strong>断点启动</strong>：选中异常服务，选择“断点启动”，系统将从上次提交的序列号继续同步，避免数据丢失。
    *   <strong>跳过错误</strong>：若遇到特定错误（如主键冲突），可选择“跳过错误继续同步”或“忽略故障”，随后执行“重试上线”。
5.  <strong>在线变更同步范围</strong>：无需重启服务，直接修改 `property=replicator.filter.replicate.do` 参数即可动态调整同步表范围。

⚠️ <strong>警告</strong>：在执行“重置服务”或“忽略故障”前，请务必确认数据一致性风险。重置服务会清空当前同步位点，可能导致数据重复或丢失。

## 5. 常见问题与最佳实践

### 5.1 高频故障排查（FAQ）

### Q：KFS的HA高可用集群中，节点优先级是如何定义的？如果主节点宕机，备节点如何自动接管？
<strong>A：</strong> 节点ID格式为 `IP:PORT::PRIORITY`，数字越大优先级越高。开启 `repl_ha_cluster_mode = true` 后，系统会根据优先级自动选主机。配置了 `repl_auto_recovery_max_attempts`（默认30次）等参数，主节点宕机后，高优先级备节点会自动尝试恢复连接并接管服务。

### Q：在Oracle到MySQL的异构同步中，遇到字符串乱码或特殊字符问题该如何配置？
<strong>A：</strong> 在源端配置中，需设置 `enable-heterogeneous-master=true` 以避免MySQL字符串乱码。同时需确认源端和目标端的字符集设置一致，并在 `datasource-mysql-conf` 中指定正确的MySQL配置文件路径。

### Q：同步过程中出现错误中断，如何在不丢失数据的情况下恢复同步？
<strong>A：</strong> KFS支持<strong>断点启动</strong>和<strong>跳过错误继续同步</strong>。在运维管理界面中，选中异常服务，选择“断点启动”可从上次提交点继续；若需跳过特定错误，可选择“跳过错误继续同步”或“忽略故障”，随后执行“重试上线”。

### Q：KFS管控平台的默认HTTP端口是多少？如果配置了8081端口，是否会导致连接失败？
<strong>A：</strong> KFS管控平台默认HTTP端口为 <strong>8089</strong>，服务中心为8090，比对服务为8091。证据中提及的8081端口可能为特定HA部署示例或自定义配置，<strong>非全局默认值</strong>。如果实际配置与默认端口不一致，需在浏览器或客户端配置中指定正确端口，否则会导致连接失败。

### Q：如何动态调整同步的表范围，而不需要重启同步服务？
<strong>A：</strong> KFS支持<strong>在线变更同步范围</strong>。在运维管理界面中，选中目标服务，选择“在线变更同步范围”，通过 `property=replicator.filter.replicate.do` 参数指定需要同步的表对象（默认解析所有表DML），修改后无需重启服务即可生效。

### 5.2 运维最佳实践建议

💡 <strong>建议</strong>：
1.  <strong>定期清理日志</strong>：KFS日志文件（`fsrepsvc.log`, `failure_record_file.log`, `replicator-user.log`）会随同步量增长，建议配置日志轮转策略，避免磁盘占满。
2.  <strong>HA节点数量核对</strong>：在进行HA切换操作前，<strong>必须先核对节点数量与在线状态</strong>。未达到半数节点在线时，HA不会选主，强行切换可能导致脑裂。
3.  <strong>异构字符集检查</strong>：在多种主流数据库及数据源迁移至KingbaseES或MySQL时，务必在源端配置中启用 `enable-heterogeneous-master=true`，并提前测试特殊字符（如Emoji、生僻字）的同步效果。
4.  <strong>端口白名单管理</strong>：除默认端口外，若自定义了KUFL端口或RMI端口，请确保在源端、目标端及KFS服务器之间均开放相应端口，避免防火墙拦截导致同步中断。

通过遵循上述步骤，您可以快速搭建并维护稳定的KFS异构同步链路，确保业务数据的实时一致性与高可用性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
