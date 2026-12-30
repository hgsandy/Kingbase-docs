# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南：环境准备

本文档旨在指导运维工程师在<strong>光闸（网络隔离）</strong>环境下，部署并配置电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS），实现异构数据库间的实时增量同步。通过标准化流程，解决物理隔离场景下的链路连通、端口规划及数据一致性验证问题，确保同步链路低延迟、高可用。

## 1. 操作目标

### 1.1 适用场景
KFS 专为异构数据平台设计，适用于<strong>同城/异地容灾</strong>、数据库平滑升级替换、数据集中共享与分发、数据分析平台建设以及应用上云迁移等场景。在光闸隔离环境中，KFS 通过解析源端物理日志实现 CDC（变更数据捕获），在不侵入源库业务逻辑的前提下，将数据实时同步至目标端。

### 1.2 目标读者
本文档面向已采购 KFS 的 DBA 和运维工程师，要求读者具备 Linux 基础操作能力、数据库基本管理知识及网络策略配置经验。

## 2. 环境准备

### 2.1 系统与环境要求
KFS 部署资源占用极少，同步进程对源系统的 CPU 占用率通常控制在 <strong>5%以内</strong>。建议部署环境为 Linux 操作系统，确保有足够的磁盘空间用于存放日志文件（如 `fsrepsvc.log`、`failure_record_file.log`）及数据缓存。

### 2.2 前置检查清单
- 确认源端与目标端数据库版本在 KFS 支持范围内。
- 确认源端数据库已开启必要的日志模式（如 MySQL 开启 binlog，Oracle 开启归档模式）。
- 准备具有同步权限的数据库账号，确保账号对源端表具有 SELECT 权限，对目标端表具有 INSERT/UPDATE/DELETE 权限。

### 2.3 网络与端口规划（光闸专项）
在光闸隔离环境下，网络策略配置是部署成功的关键。KFS 主要依赖以下端口进行通信，需确保光闸策略允许源端与目标端 KFS 节点间的双向通信：
- <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于控制指令交互与管理通信。
- <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于数据流传输。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>，用于可视化监控。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>，用于服务管理。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>，用于数据一致性校验。

⚠️ <strong>警告</strong>：严禁随意修改默认端口而不更新配置。若需自定义端口，必须同步修改 `flysync.ini` 中的 `rmi-port` 和 `kufl-port`，并确保光闸策略同步放行新端口。

## 3. 安装部署

### 3.1 解压与目录规划
1. 将 KFS 安装包上传至目标服务器。
2. 解压 replicator 压缩文件至指定目录（例如 `/opt/kfs`）。
3. 规划安装目录，确保该目录对运行用户（如 `kfs` 用户）具有读写权限。

### 3.2 依赖组件准备
1. <strong>JDBC 驱动</strong>：将源端和目标端数据库对应的 JDBC 驱动包拷贝至 KFS 安装目录的 `lib` 文件夹下。
2. <strong>License 文件</strong>：获取 `license.dat` 文件，并将其复制到 KFS 安装目录下。

### 3.3 启动同步服务
1. 在 `$HOME` 目录下创建 `flysync.ini` 配置文件（参考第4章）。
2. 执行校验命令，确保配置无误：
   ```bash
   fspm validate
   ```
3. 执行安装命令，生成环境脚本：
   ```bash
   fspm install
   ```
4. 启动同步服务：
   ```bash
   replicator start
   ```

## 4. 配置步骤

### 4.1 核心配置文件解析
KFS 的核心配置位于 `flysync.ini`。配置分为 `[defaults]` 全局配置和各个数据源段的配置。

### 4.2 源端与目标端参数配置
以下是一个典型的 MySQL 源端至 KingbaseES 目标端的配置示例：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 集群配置示例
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

### 4.3 异构数据源特殊适配
- <strong>MySQL ServerId</strong>：在 `[mysql_master]` 段中，`property=replicator.extractor.dbms.serverId=1001` 必须设置为全局唯一的 ID，避免与 MySQL 其他复制源冲突。
- <strong>异构字符集</strong>：若源端为 MySQL，目标端为 KingbaseES，务必设置 `enable-heterogeneous-master=true`，以解决异构数据库间的字符集转换导致的乱码问题。
- <strong>同步范围控制</strong>：通过 `property=replicator.filter.replicate.do=flysync.*` 指定同步的 Schema 和表，避免同步全库数据。

## 5. 验证测试

### 5.1 服务状态验证
执行以下命令检查服务状态，确保状态为 `ONLINE`：
```bash
fsrepctl services
# 或检查特定服务
fsrepctl -service replicator status
```
预期输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志。

### 5.2 同步链路连通性测试
1. 在源端数据库执行少量 DML 操作（INSERT/UPDATE/DELETE）。
2. 观察目标端数据库，确认数据是否在 <strong>50ms</strong> 级延迟内同步完成。
3. 登录 KFS 可视化管控平台（默认端口 8089），查看“实时同步速度”和“同步延迟”指标。

### 5.3 数据一致性验证
使用 KFS 内置的比对服务（默认端口 8091）对源端和目标端数据进行一致性校验，确保数据无丢失、无异常。

## 6. 常见问题

### 6.1 连接超时与端口不通
<strong>Q: KFS 在光闸环境下，必须开放哪些端口？</strong>
A: 核心需开放 RMI 端口（默认 11000）用于控制指令交互，以及 KUFL 端口（默认 3112）用于数据流传输。具体端口需在配置文件中确认，并确保光闸策略允许源端与目标端 KFS 节点间的双向通信。

### 6.2 MySQL serverId 冲突
<strong>Q: 源端是 MySQL 时，启动报错提示 serverId 冲突，如何解决？</strong>
A: 在 KFS 源端配置文件中，必须为每个 KFS 实例配置唯一的 `serverId`。如果多个 KFS 实例连接同一 MySQL，需确保它们的 `serverId` 互不相同，且与 MySQL 其他复制源不冲突。

### 6.3 字符串乱码问题
<strong>Q: 异构同步时，目标端中文数据出现乱码怎么办？</strong>
A: 在源端配置中显式设置 `enable-heterogeneous-master=true`，这有助于 KFS 正确处理异构数据库间的字符集转换，避免字符串解析乱码。

### 6.4 License 失效或过期
<strong>Q: 部署完成后，服务无法启动或提示 License 错误？</strong>
A: 检查 `license.dat` 文件是否位于 KFS 安装目录下，且文件格式正确。若过期，请联系厂商获取最新 License。

### 6.5 同步延迟过高
<strong>Q: 同步延迟超过预期，如何排查？</strong>
A: 首先检查光闸带宽是否饱和；其次检查源端数据库负载，确保 CPU 占用率在 5% 以内；最后查看 KFS 监控看板中的 `appliedLatency`，若延迟持续增长，检查目标端写入性能。

## 7. 最佳实践

### 7.1 光闸环境下的网络优化
在光闸环境中，建议启用 KFS 的<strong>断点续传</strong>和<strong>故障自动恢复</strong>功能。当网络中断恢复后，KFS 可从断点处继续同步，无需全量重传，极大节省带宽和时间。

### 7.2 监控与告警配置
利用 KFS 企业版的可视化监控看板，重点关注以下指标：
- <strong>实时同步速度</strong>：监控条数/分钟和数据量变化趋势。
- <strong>同步延迟</strong>：查看 TOP10 延迟表，识别慢同步对象。
- <strong>故障信息</strong>：关注总故障数和处理率，及时处理异常。

💡 <strong>建议</strong>：定期下载同步链路日志和故障记录，进行离线分析，以便提前发现潜在的性能瓶颈或配置错误。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
