# 金仓数据库生态｜异构数据同步实操：Kingbase FlySync部署与配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/eb4d9931-f44d-4c2e-8c3e-c5ab2b2c2b12.webp)

本文档旨在为 DBA 和运维工程师提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的实操部署指南。KFS 是一款基于物理日志解析技术的异构数据同步产品，支持实时/增量同步、断点续传、数据一致性比对修复及可视化管控。通过本指南，读者将掌握从环境准备、命令行部署到关键配置及链路验证的完整流程，确保异构数据平台间的数据流转稳定、状态可监控。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作的目标是在 Linux 环境下完成 KFS 的安装与基础配置，建立源端（如 MySQL）到目标端（如 KingbaseES）的同步链路，并验证数据同步的连通性与状态。

### 1.2 系统要求与前置检查
- <strong>操作系统</strong>：Linux（CentOS 7+ 或 Ubuntu 18.04+）。
- <strong>网络</strong>：源数据库、目标数据库与 KFS 部署节点之间网络互通，<strong>防火墙需放行 RMI 端口（默认 11000/11001）及 KUFL 端口（默认 3112）</strong>。
- <strong>权限</strong>：使用非 root 用户（如 `kfs`）进行安装，确保对安装目录有读写权限。
- <strong>依赖</strong>：确保 Java 环境已安装（通常 KFS 内置 JRE，若使用外部 JRE 需确保版本兼容）。

## 2. KFS 安装部署

### 2.1 组件说明与部署架构
KFS 主要由以下组件构成：
- <strong>服务中心（Manager）</strong>：负责集群管理和元数据管理。
- <strong>管控平台（Console）</strong>：提供可视化管控界面，默认端口为 8089。
- <strong>比对服务（Compare）</strong>：负责数据一致性比对，默认端口为 8091。
- <strong>同步程序（Replicator）</strong>：执行实际的数据抽取、转换和加载任务。

部署架构支持<strong>集中部署</strong>（KFS 与数据库同机）和<strong>分离部署</strong>（KFS 与数据库异机）。本指南以<strong>分离部署</strong>为例，源端 MySQL 与 KFS 分离，目标端 KingbaseES 与 KFS 分离。

### 2.2 命令行手动部署步骤

<strong>步骤 1：解压安装包</strong>
将安装包上传至服务器，解压到指定目录。
```bash
# 假设安装包为 kfs.tar.gz
tar -zxvf kfs.tar.gz -C /opt/kfs/
```
<strong>预期结果</strong>：`/opt/kfs/` 目录下生成 `install` 等子目录。

<strong>步骤 2：编写配置文件</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。这是 KFS 的核心配置，定义了源端、目标端及 HA 集群信息。

⚠️ <strong>警告</strong>：配置文件中的密码字段 `<占位符>` 需替换为实际密码。配置错误可能导致同步失败或数据泄露。

```ini
# /home/kfs/flysync.ini 示例
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群配置示例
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
# 同步范围配置：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 断点续传参数示例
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

<strong>步骤 3：校验配置</strong>
执行 `fspm validate` 命令校验配置文件语法。
```bash
cd /opt/kfs/install
./fspm validate
```
<strong>验证方法</strong>：执行后应看到 `Validation passed` 或类似成功提示，无错误输出。

<strong>步骤 4：安装 KFS</strong>
```bash
./fspm install
```
<strong>预期结果</strong>：安装脚本将自动更新 shell 环境变量，并在 `/opt/kfs/install` 下生成服务脚本。

<strong>步骤 5：复制 License 并启动</strong>
将 `license.dat` 复制到安装目录，然后启动同步程序。
```bash
cp license.dat /opt/kfs/install/
cd /opt/kfs/install
./replicator start
```

<strong>步骤 6：检查服务状态</strong>
```bash
./fsrepctl services
```
<strong>验证方法</strong>：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需检查日志 `fsrepsvc.log`。

## 3. 关键配置步骤

### 3.1 基础连接配置
在 `flysync.ini` 中，`[mysql_master]` 和 `[kes_slave]` 段分别定义源端和目标端的连接信息。
- <strong>replication-host/port/user/password</strong>：指定目标数据库的连接地址。
- <strong>datasource-type</strong>：指定数据库类型，如 `mysql` 或 `kingbase`。
- <strong>kufl-port</strong>：KUFL 协议端口，源端与目标端需不同，避免冲突。

### 3.2 同步范围与过滤规则配置
KFS 通过 `property=replicator.filter.replicate.do` 参数控制同步范围。
- <strong>示例</strong>：`property=replicator.filter.replicate.do=flysync.*` 表示同步 `flysync` 库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。若需同步特定表，需在此参数中精确指定，如 `flysync.table_a`。

### 3.3 高可用与断点续传配置
- <strong>HA 配置</strong>：`repl_ha_local_cluster_*` 配置目标端集群，`repl_ha_master_cluster_*` 配置源端集群。
- <strong>虚拟节点</strong>：HA 至少需 2 台机器 + 1 个虚拟节点。虚拟节点 `nodeId` 端口写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
- <strong>断点续传参数</strong>：
  - `repl_auto_recovery_max_attempts=30`：最大重试次数。
  - `repl_auto_recovery_delay_interval=60s`：重试间隔（示例值）。
  - `repl_auto_recovery_reset_interval=300s`：重置间隔（示例值）。

💡 <strong>建议</strong>：在生产环境中，务必根据实际网络状况调整 `repl_auto_recovery_delay_interval` 和 `repl_auto_recovery_max_attempts`，避免因网络抖动导致不必要的重试风暴。

## 4. 验证测试

### 4.1 组件状态验证
执行 `fsrepctl services`，确认所有服务状态为 `ONLINE`。
```bash
./fsrepctl -service replicator status
```
<strong>预期结果</strong>：输出中包含 `state: ONLINE`。

### 4.2 同步链路连通性验证
在源端 MySQL 执行 DML 操作（INSERT/UPDATE/DELETE）。
```sql
INSERT INTO flysync.test_table (id, name) VALUES (1, 'test');
```
<strong>验证方法</strong>：
1. 观察目标端 KingbaseES 是否立即出现该数据。
2. 查看管控平台（Console，默认端口 8089），确认同步任务状态为运行中。
3. 检查日志 `replicator-user.log`，确认无报错，且 `appliedLastSeqno` 持续增长。

### 4.3 数据一致性验证
使用比对服务（Compare，默认端口 8091）进行数据一致性检查。
- 在管控平台中启动比对任务。
- <strong>预期结果</strong>：比对结果显示“一致”或“已修复”。KFS 支持数据一致性比对修复，确保异构数据平台间数据不丢失。

## 5. 常见问题与排查

### Q: 连接源端/目标端失败？
<strong>A:</strong> 检查防火墙是否放行 RMI 端口（11000/11001）和 KUFL 端口（3112）。确认 `flysync.ini` 中的 `replication-host` 和 `replication-port` 正确，且数据库用户 `sync_user` 有足够权限。

### Q: 同步延迟过高或中断？
<strong>A:</strong> 检查网络带宽。KFS 支持“亚秒”级同步，但具体延迟受网络状况影响。若中断，检查 `failure_record_file.log`，KFS 支持断点续传，重启 `replicator` 后应自动从断点继续。

### Q: 配置文件修改后未生效？
<strong>A:</strong> 修改 `flysync.ini` 后，需重启 `replicator` 服务：`./replicator stop` 然后 `./replicator start`。

## 6. 最佳实践建议

💡 <strong>建议</strong>：
1. <strong>启用比对修复</strong>：在生产环境中，定期运行数据一致性比对任务，利用 KFS 的比对修复能力保障数据准确性。
2. <strong>优化源端配置</strong>：针对大数据量同步，建议优化源端数据库的日志配置（如 Oracle 的 Logminer 配置），并确保网络带宽充足。
3. <strong>备份配置</strong>：定期备份 `flysync.ini` 及 KFS 元数据，以便在故障时快速恢复。
4. <strong>监控告警</strong>：结合管控平台设置告警规则，对 `state: ERROR` 或同步延迟超过阈值时进行通知。

通过遵循以上步骤，您可以成功部署并配置 KFS，实现稳定高效的异构数据同步。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
