# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置实操指南

本文档旨在为运维工程师提供<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>在异构环境下的标准化部署与配置指南。KFS 是一款独立于数据库运行的实时数据同步工具，支持基于物理日志解析的异构数据实时/增量同步。通过本指南，读者将掌握从环境准备、安装部署到链路验证的完整操作流程，确保同步链路快速跑通。

## 1. 操作目标

### 1.1 适用场景与环境
KFS 适用于多源异构数据平台间的实时数据同步场景。其核心能力包括：
- <strong>实时/增量同步</strong>：支持基于数据库物理日志解析的技术，实现数据按需流转，保证数据不丢失。
- <strong>高容错与断点续传</strong>：在数据库重启、主备切换或软件故障后，支持自动恢复与断点续传。
- <strong>数据一致性保障</strong>：提供可视化管控平台，支持历史/今日/昨日同步数据量监控、延迟 TOP10 查看及数据一致性比对修复。

### 1.2 核心能力简述
KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。企业版支持最小数据同步延迟 50ms，单个数据源极限同步性能可达日增归档量 ≤5TB。

## 2. 环境准备

### 2.1 系统要求与依赖项
在开始部署前，请确保目标服务器满足以下基础要求：
- <strong>操作系统</strong>：主流 Linux 发行版（如 CentOS 7+、Ubuntu 18.04+）。
- <strong>网络连通性</strong>：确保 KFS 服务器与源/目标数据库服务器之间网络互通，防火墙已放行相关端口。

### 2.2 前置检查清单
1. 确认源端数据库已开启必要的日志解析功能（如 SQL Server 需启用 CDC，Oracle 需配置归档日志）。
2. 确认目标端数据库已创建同步用户，并授予相应权限。
3. 检查服务器磁盘空间，确保 `/opt/kfs` 目录所在分区有足够空间存放安装文件及同步数据。

### 2.3 兼容性说明
KFS 支持多种主流数据库及数据源，包括 Kingbase、SQL Server、MySQL、Oracle 等异构数据源。具体兼容性建议参考官方技术资料，建议在测试环境中先行验证源/目标数据库版本的兼容性。

## 3. 安装部署

### 3.1 解压与目录规划
1. 将 KFS 安装包上传至服务器指定目录。
2. 解压安装包，建议安装路径为 `/opt/kfs/install`。
3. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

### 3.2 服务启动命令
使用 `fspm` 工具进行安装和服务启动。请确保已正确配置 `flysync.ini` 及 `license.dat`。

```bash
# 1. 校验配置文件
fspm validate

# 2. 执行安装
fspm install

# 3. 复制 License 文件
cp license.dat /opt/kfs/install/

# 4. 启动 Replicator 服务
replicator start
```

⚠️ <strong>警告</strong>：`fspm install` 会更新 `profile-script` 中的环境变量，请确保当前 Shell 会话已加载最新配置。

### 3.3 预期结果与验证
执行上述命令后，应看到服务启动成功的提示。

<strong>验证方法</strong>：
执行以下命令检查服务状态：
```bash
fsrepctl services
```
<strong>预期结果</strong>：
输出中应包含 `state: ONLINE`，表示服务已正常运行。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件排查原因。

## 4. 配置步骤

### 4.1 关键配置文件解析
KFS 的核心配置位于 `flysync.ini`。关键参数包括：
- <strong>端口配置</strong>：RMI 端口默认 `11000`，KUFL 端口默认 `3112`。
- <strong>HA 集群配置</strong>：若启用高可用，需配置 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*` 相关参数。

### 4.2 源端与目标端参数配置
以下为一个典型的 MySQL 源端到 Kingbase 目标端的配置示例：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 相关配置示例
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

⚠️ <strong>警告</strong>：`repl_auto_recovery_*` 参数中的 `30`、`60s`、`300s` 为示例值，实际生产中请根据业务容忍度调整。

### 4.3 同步范围指定（Replicator Filter）
通过 `property=replicator.filter.replicate.do` 参数指定需要同步的对象范围。例如，`flysync.*` 表示同步 `flysync` 模式下的所有对象。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 5. 验证测试

### 5.1 服务状态确认
使用 `fsrepctl` 命令确认服务状态。
```bash
fsrepctl -service replicator status
```
<strong>预期结果</strong>：
输出中 `state` 字段应为 `ONLINE`。

### 5.2 同步链路连通性测试
1. 在源端数据库执行简单的 DML 操作（如插入一条测试数据）。
2. 观察目标端数据库是否同步生成该数据。
3. 通过可视化管控平台查看同步速度、延迟及成功率。

<strong>预期结果</strong>：
- 目标端数据与源端一致。
- 管控平台显示同步成功率 100%，延迟在预期范围内（企业版最小延迟 50ms）。

### 5.3 数据一致性校验
KFS 支持数据一致性比对和修复。
- <strong>校验范围</strong>：支持分区子表校验、大表分片校验。
- <strong>修复机制</strong>：支持自动修复校验失败任务，可查看校验结果筛选及详情。

<strong>验证方法</strong>：
在管控平台执行一致性校验任务，观察任务状态是否变为“成功”或“已修复”。

## 6. 常见问题

### 6.1 端口冲突处理
<strong>Q: 默认端口（如 RMI 11000, KUFL 3112）被占用怎么办？</strong>
A: 修改 `flysync.ini` 中对应的 `rmi-port` 或 `kufl-port` 参数，并确保防火墙已放行新端口。管控平台 HTTP 端口及服务中心端口若需修改，请参考具体版本文档。

### 6.2 同步延迟监控
<strong>Q: 如何监控同步延迟？</strong>
A: 通过可视化管控平台查看“最大延迟时间”、“实时同步速度”及“延迟 TOP10”指标。企业版支持最小数据同步延迟 50ms。

### 6.3 数据一致性修复
<strong>Q: 发现数据不一致如何处理？</strong>
A: KFS 支持数据一致性比对和修复。可在管控平台发起校验任务，系统会自动识别差异并尝试自动修复。建议定期执行全量或增量校验，确保数据质量。

## 7. 最佳实践

💡 <strong>建议</strong>：
1. <strong>高可用配置</strong>：在生产环境中，建议配置 HA 集群，确保至少 2 台机器加 1 个虚拟节点，以实现故障自动切换。
2. <strong>定期校验</strong>：建议定期执行数据一致性比对，利用自动修复功能保障数据质量，特别是在网络波动或主备切换后。
3. <strong>监控预警</strong>：充分利用可视化管控平台的监控指标，设置延迟和成功率的告警阈值，提前发现潜在问题。

💡 <strong>建议</strong>：
1. <strong>性能优化</strong>：关注同步延迟和成功率趋势，避免大事务同步导致延迟激增。
2. <strong>安全配置</strong>：配置文件中的密码建议使用占位符或加密方式存储，避免明文泄露。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
