# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置实操指南｜1. 操作目标

本文旨在指导运维工程师完成电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的标准化部署与配置。KFS 是一款基于物理日志解析技术的异构数据同步工具，支持多种主流关系型数据库及开源数据库之间的实时/增量同步。通过本文，读者将掌握从环境准备、安装部署、链路配置到验证测试的完整操作流程，确保实现数据不丢失、状态可监控、流转量可统计的同步目标。

## 1. 操作目标

### 1.1 本文目标
本指南的核心目标是帮助 DBA 和运维工程师快速搭建稳定的 CDC（Change Data Capture）同步链路。通过标准化的步骤，实现源端与目标端之间的数据实时同步，并配置高可用与容错机制。

### 1.2 适用场景与版本说明
KFS 适用于同城/异地容灾、数据集中共享等场景。本文基于标准命令行形态编写，适用于大多数生产环境。KFS 的版本序列与数据库产品相互独立，具体兼容性建议参考官方技术资料。

## 2. 环境准备

### 2.1 系统与环境要求
在部署前，需确保服务器资源满足性能基线要求。KFS 对源系统的性能影响极低，同步进程对源系统 CPU 占用率通常控制在 5% 以内。极限同步性能方面，单个数据源日增归档量可支持至 5TB。

### 2.2 前置检查清单
1.  <strong>网络连通性</strong>：确保 KFS 服务器与源/目标数据库服务器之间网络互通。
2.  <strong>端口白名单</strong>：需开放以下关键端口：
    *   <strong>Kufl 端口</strong>：默认 3112，用于内部通信。
    *   <strong>RMI 端口</strong>：默认 11000，用于服务注册与发现。
    *   ⚠️ <strong>注意</strong>：管控平台、服务中心及比对服务的具体端口配置请参照对应版本的 `conf` 目录下的配置文件，避免与现有服务冲突。
3.  <strong>用户权限</strong>：创建专用的安装用户（如 `kfs`），确保其对安装目录有读写权限。

## 3. 安装部署

### 3.1 解压与目录规划
将安装包解压至指定目录。建议在安装用户 `$HOME` 下规划安装目录，例如 `/opt/kfs/install`。

```bash
# 解压安装包（示例）
tar -zxvf kfs_install_package.tar.gz -C /opt/kfs/
```

### 3.2 执行安装脚本
在安装用户目录下创建 `flysync.ini` 配置文件，并执行 `fspm` 工具进行校验和安装。

1.  编写 `flysync.ini`（参考第 4 节配置模板）。
2.  执行校验：
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：无报错输出，提示校验通过。
3.  执行安装：
    ```bash
    fspm install
    ```
    <strong>预期结果</strong>：安装完成，提示成功。

### 3.3 启动服务与状态验证
复制 `license.dat` 到安装目录，然后启动服务。

```bash
# 启动服务
replicator start

# 验证服务状态
fsrepctl services
```
<strong>预期结果</strong>：看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log` 和 `failure_record_file.log`。

## 4. 配置步骤

### 4.1 初始化与全局参数配置
编辑 `$HOME/flysync.ini`，配置全局参数。关键配置包括安装目录、RMI 端口及 HA 集群模式。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 开启高可用集群模式
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

### 4.2 配置同步作业（源/目标端连接）
在 `flysync.ini` 中分别定义源端（Master）和目标端（Slave）的连接信息。

<strong>源端配置示例（MySQL）：</strong>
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
# 自动恢复参数（示例值，实际请根据需求调整）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>目标端配置示例（KingbaseES）：</strong>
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

💡 <strong>提示</strong>：`repl_auto_recovery_max_attempts` 默认值为 30，`repl_auto_recovery_delay_interval` 为 60s，`repl_auto_recovery_reset_interval` 为 300s。这些是恢复参数的默认值，请根据实际网络稳定性调整。

### 4.3 启动同步链路
配置完成后，重启服务以加载新配置。

```bash
replicator restart
```

## 5. 验证测试

### 5.1 连通性验证
执行以下命令检查服务状态。

```bash
fsrepctl services
```
<strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。

### 5.2 数据同步功能验证
在源端执行少量 DML 操作（如插入一条数据），观察目标端数据是否在延迟阈值内同步。

<strong>验证方法</strong>：
1.  查看同步状态：
    ```bash
    fsrepctl wait -state ONLINE -limit 60
    ```
2.  检查日志：查看 `replicator-user.log` 中是否有 `SUCCESS` 标记。
3.  观察指标：<strong>最小数据同步延迟应低于 50ms</strong>。

### 5.3 监控平台查看
登录管控平台，查看以下关键指标：
*   <strong>同步数据量</strong>：历史/今日/昨日/日环比。
*   <strong>延迟时间</strong>：实时延迟及 TOP10 延迟。
*   <strong>同步速度</strong>：当前吞吐量。
*   <strong>成功率</strong>：同步任务的成功率。

## 6. 常见问题

### 6.1 服务启动失败
<strong>Q: KFS 安装后，如何确认服务已正常启动且端口监听正确？</strong>
<strong>A:</strong> 使用 `ps -ef | grep kfs` 检查进程，使用 `netstat -tlnp | grep -E '3112|11000'` 检查 Kufl (3112) 和 RMI (11000) 端口是否处于 LISTEN 状态。具体管控平台端口请参照对应版本的 `conf` 目录下的配置文件。

### 6.2 同步链路连接超时
<strong>Q: 在异构同步中，如果源数据库发生主备切换，KFS 能否自动恢复同步？</strong>
<strong>A:</strong> 可以。KFS 支持高容错能力，具备断点续传功能。当检测到数据库连接断开并自动重连（默认重试 5 次）成功后，可从断点处继续同步，无需重新初始化全量数据。

### 6.3 数据同步中断与恢复
<strong>Q: 如何验证 KFS 的同步链路是否真的在工作，而不仅仅是连接成功？</strong>
<strong>A:</strong> 在管控平台查看“实时延迟”和“同步速度”指标。如果延迟在毫秒/秒级且速度大于 0，说明链路正常。也可在源端执行少量 DML 操作，观察目标端数据是否在延迟阈值（通常 <50ms）内同步。

### 6.4 性能瓶颈排查
<strong>Q: KFS 对源数据库的性能影响有多大？</strong>
<strong>A:</strong> 根据官方指标，同步进程对源系统 CPU 占用率通常控制在 5% 以内。极限性能下，单个数据源日增归档量可支持 ≤5TB。建议在业务低峰期进行大规模全量搬迁或配置变更。

## 7. 最佳实践

### 7.1 高可用部署建议
*   <strong>HA 拓扑</strong>：HA 至少需要 2 台机器 + 1 个虚拟节点。虚拟节点（端口写 -1）只参与仲裁，不承载同步。
*   <strong>节点一致性</strong>：`repl_ha_local_cluster_server_lists` 与 `config.properties` 中的 `nodeLists` 必须列出同一集群的全部节点，成员集合完全一致。
*   <strong>选主条件</strong>：未达到半数节点在线时，HA 不会选主。切换前务必核对节点数量与在线状态。

### 7.2 数据一致性保障策略
*   <strong>一致性校验</strong>：启用数据一致性比对和修复功能。
*   <strong>校验范围</strong>：支持分区子表校验、大表分片校验。
*   <strong>修复策略</strong>：配置自定义清除策略及自动修复，确保源端与目标端数据最终一致。

💡 <strong>提示</strong>：在生产环境中，务必开启数据一致性校验功能，特别是对于大表分片和分区子表，建议定期执行全量比对，以发现并修复潜在的数据不一致问题。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
