# 金仓数据库生态｜Kingbase FlySync部署实操：异构数据同步环境搭建指南

本文面向已采购[金仓异构数据同步软件 Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的DBA与运维工程师，提供从0到1的部署实操指南。KFS是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，与[KingbaseES互补](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)。通过本文，您将掌握KFS在异构数据同步环境中的安装链路、关键配置及验证方法，确保同步链路稳定打通。

## 操作目标

本指南旨在帮助运维团队快速完成KFS的标准化部署。KFS主要面向异地容灾、数据集中共享、云迁移等场景，支持实时同步（亚秒级）、增量同步、断点续传、数据校验及可视化监控。

<strong>核心目标</strong>：在满足系统依赖的前提下，正确配置RMI（11000）及KUFL（3112）端口，完成KFS安装与基础配置，并通过检查进程状态、端口监听及日志确认服务正常。

## 环境准备

在开始安装前，请确保目标服务器满足以下基础条件：

1.  <strong>操作系统</strong>：支持主流Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04等）。
2.  <strong>系统依赖</strong>：确保Java环境已正确安装并配置环境变量（KFS基于Java运行）。
3.  <strong>网络连通性</strong>：确保KFS服务器与源数据库、目标数据库之间的网络互通，特别是同步所需的端口（如源库的监听端口、KFS内部端口）已放行。
4.  <strong>磁盘空间</strong>：预留足够的磁盘空间用于安装目录、日志文件及临时数据缓冲。

## 安装部署

KFS的安装采用标准命令行形态，步骤清晰且可重复。请严格按照以下顺序执行：

1.  <strong>解压安装包</strong>
    将下载的安装包上传至服务器，并解压至指定目录。
    ```bash
    # 示例：解压至 /opt/kfs 目录
    tar -zxvf kfs-installer.tar.gz -C /opt/kfs
    ```

2.  <strong>创建配置文件</strong>
    在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件是KFS的核心配置，定义了安装路径、端口、HA集群信息以及源/目标端连接参数。
    ⚠️ <strong>警告</strong>：配置文件中的密码字段（如 `replication-password`）在生产环境中应使用占位符或加密存储，严禁明文硬编码在共享目录中。

3.  <strong>校验配置</strong>
    使用 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。
    ```bash
    # 进入解压后的安装目录执行
    cd /opt/kfs/install
    ./fspm validate
    ```
    <strong>预期结果</strong>：若无错误，命令将返回校验通过的信息；若有错误，请根据提示修正 `flysync.ini`。

4.  <strong>执行安装</strong>
    校验通过后，执行安装命令。该命令会读取 `flysync.ini` 并更新系统环境变量（如 `profile-script`）。
    ```bash
    ./fspm install
    ```

5.  <strong>部署License</strong>
    将购买的 `license.dat` 文件复制到安装目录的指定位置。
    ```bash
    cp license.dat /opt/kfs/install/
    ```

6.  <strong>启动服务</strong>
    启动KFS主服务进程。
    ```bash
    ./replicator start
    ```

## 配置步骤

KFS的配置主要集中在 `flysync.ini` 文件中。以下是关键配置项的说明与示例：

### 1. 基础与HA配置
在 `[defaults]` 段中，配置安装目录、RMI端口（默认11000）以及HA集群信息。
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
```
*   <strong>RMI端口</strong>：默认11000，用于内部服务通信。
*   <strong>HA集群</strong>：`repl_ha_local_cluster_*` 用于目标端集群配置，`repl_ha_master_cluster_*` 用于源端集群配置。两者不得混列。

### 2. 源端与目标端配置
配置具体的同步源（Master）和同步目标（Slave）。

<strong>源端示例（MySQL）：</strong>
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
```
*   <strong>KUFL端口</strong>：默认3112，用于捕获源库变更日志。
*   <strong>DDL自动注册</strong>：KFS支持MySQL源端DDL自动注册CDC，无需手动干预即可同步结构变更。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围由 `property=replicator.filter.replicate.do` 控制，请根据实际需求配置过滤规则。

## 验证测试

部署完成后，请按以下步骤验证同步链路是否打通及服务状态：

1.  <strong>检查进程状态</strong>
    使用 `fsrepctl` 命令检查服务状态。
    ```bash
    ./fsrepctl services
    ```
    <strong>预期结果</strong>：关键服务（如 Extractor, Replicator）的 `state` 应显示为 <strong>ONLINE</strong>。若显示 `OFFLINE` 或 `ERROR`，请检查日志。

2.  <strong>验证端口监听</strong>
    确认RMI（11000）和KUFL（3112）端口已监听。
    ```bash
    netstat -tlnp | grep -E '11000|3112'
    ```

3.  <strong>检查同步延迟与进度</strong>
    查看日志文件 `fsrepsvc.log` 或 `replicator-user.log`，关注 `appliedLastSeqno` 是否增长及 `appliedLatency` 是否在正常范围内。
    *   <strong>高可靠性验证</strong>：模拟源库重启或主备切换，观察KFS是否具备断点续传能力。KFS支持数据库重启/主备切换后的断点续传，以及同步软件故障自动恢复。

4.  <strong>等待同步就绪</strong>
    可使用官方支持的等待命令，确保服务完全上线。
    ```bash
    ./fsrepctl wait -state ONLINE -limit 300
    ```

## 常见问题

### Q：KFS部署时RMI和KUFL端口默认是多少？
A：RMI端口默认 <strong>11000</strong>，KUFL端口默认 <strong>3112</strong>。这些是KFS内部组件通信的关键端口，需在防火墙中放行。

### Q：如何确认KFS服务已正常启动？
A：执行 `./fsrepctl services`，若关键服务的 `state` 显示为 <strong>ONLINE</strong>，且日志中无报错，则服务启动正常。

### Q：KFS支持哪些数据库作为源端或目标端？
A：KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为异构数据源。具体兼容性建议联系厂商确认，以获取最新的兼容矩阵。

### Q：安装过程中遇到端口占用如何处理？
A：若端口被占用，请修改 `flysync.ini` 中对应的端口号（如 `rmi-port` 或 `kufl-port`），并重启服务。确保新端口未被其他进程占用。

### Q：KFS的高可用特性如何验证？
A：通过模拟节点故障（如Kill进程或断网），观察KFS是否能在未达半数节点在线时不切换，并在节点恢复后自动恢复同步。KFS支持节点故障重启自动恢复，确保数据一致性。

## 最佳实践

1.  <strong>性能监控</strong>：企业版支持最小数据同步延迟50ms。建议定期监控同步延迟，确保在亚秒级范围内。
2.  <strong>资源控制</strong>：KFS同步进程对源系统CPU占用率通常控制在5%以内。若发现CPU占用过高，可调整同步并发数或过滤规则。
3.  <strong>故障恢复参数</strong>：默认恢复参数为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。这些是示例值，可根据实际网络状况调整，以平衡恢复速度与资源消耗。
4.  <strong>数据校验</strong>：定期启用KFS的数据校验功能，确保源端与目标端数据一致性，特别是在网络波动后。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
