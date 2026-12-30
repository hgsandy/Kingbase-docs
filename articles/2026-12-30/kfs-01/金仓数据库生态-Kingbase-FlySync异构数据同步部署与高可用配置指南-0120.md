# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与高可用配置指南

![文章示意图](https://ewidget.top/media/01c27d0b4f3a10f4cb3b96c5.png)

本文档旨在指导具备 DBA 或运维背景的工程师，完成电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html) Kingbase FlySync（简称 KFS）的安装部署、基础配置及高可用（HA）链路验证。KFS 是一款面向异构数据平台间实时、增量数据同步的产品，核心能力基于增量日志解析技术，实现亚秒级实时同步，支持事务级数据完整性与一致性，适用于异地容灾、数据集中共享与分发、数据分析平台建设、云迁移及数据库平滑升级等场景。

## 操作目标与适用环境

本指南的操作目标是确保 KFS 在指定网络环境下正确安装，并完成源端与目标端的连接配置，最终验证高可用切换与断点续传功能。

<strong>适用环境说明</strong>：
- <strong>操作系统</strong>：主流 Linux 发行版（如 CentOS 7/8, RedHat 8, Ubuntu 20.04 等）。
- <strong>数据库类型</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为源端或目标端。
- <strong>网络要求</strong>：源端与目标端之间需保证网络连通，且防火墙需放行 KFS 服务端口。

## 环境准备

在开始安装前，必须完成系统前置检查与端口规划，确保基础环境满足 KFS 运行要求。

### 系统要求与前置检查

1.  <strong>磁盘空间</strong>：确保安装目录所在分区有足够空间存放软件包、日志文件及同步数据。
2.  <strong>用户权限</strong>：建议使用非 root 用户（如 `kfs`）进行安装与运行，避免权限过大带来的安全风险。
3.  <strong>依赖检查</strong>：确保系统已安装必要的运行时库（如 glibc, libstdc++ 等）。

### 网络端口规划

KFS 依赖多个内部服务端口进行通信，需在防火墙中放行以下端口：

-   <strong>RMI 端口</strong>：默认 <strong>11000</strong>（用于服务注册与发现）。
-   <strong>[KUFL](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答) 端口</strong>：默认 <strong>3112</strong>（用于日志捕获与分发）。
-   <strong>管控平台端口</strong>：默认 <strong>8089</strong>（Web 管理界面）。
-   <strong>服务中心端口</strong>：默认 <strong>8090</strong>（内部服务调用）。
-   <strong>比对服务端口</strong>：默认 <strong>8091</strong>（数据一致性校验）。

⚠️ <strong>警告</strong>：请确保上述端口未被其他服务占用。若端口冲突，需在 `flysync.ini` 中自定义端口，并同步更新防火墙策略。

### 数据库前置条件

-   <strong>源端数据库</strong>：需开启归档模式（Archive Log），并创建具有 CDC（变更数据捕获）权限的同步用户。
-   <strong>目标端数据库</strong>：需确保目标库存在，且同步用户对目标表具有 INSERT/UPDATE/DELETE 权限。

## 安装部署

KFS 采用解压即用模式，部署流程标准化，便于快速上线。

### 解压与目录初始化

将安装包上传至服务器，并在安装用户 `$HOME` 目录下解压。

```bash
# 示例命令，具体包名请根据实际版本调整
tar -zxvf KingbaseFlySync-V9R6.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：`/opt/kfs/` 目录下生成完整的软件目录结构，包括 `bin`, `conf`, `lib` 等子目录。

### 环境变量配置

KFS 的配置主要写在 `flysync.ini` 中，由安装脚本自动更新 shell 环境变量，无需手动 export `KFS_HOME` 等变量。

```bash
# 进入安装目录
cd /opt/kfs

# 初始化 profile 脚本（通常由 fspm install 自动处理，此处为手动示例）
# 确保 .bash_profile 中包含了 KFS 的 bin 路径
export PATH=$PATH:<安装包解压目录>/tools
```

### 服务启动与状态检查

1.  <strong>校验配置</strong>：在启动前，使用 `fspm validate` 校验 `flysync.ini` 的语法正确性。

    ```bash
    fspm validate
    ```

    <strong>预期结果</strong>：若无错误，输出 `Validation passed` 或类似成功提示。

2.  <strong>安装服务</strong>：执行安装命令注册服务。

    ```bash
    fspm install
    ```

3.  <strong>复制 License</strong>：将合法的 `license.dat` 文件复制到安装目录。

    ```bash
    cp /path/to/license.dat /opt/kfs/install/
    ```

4.  <strong>启动服务</strong>：启动 replicator 服务。

    ```bash
    replicator start
    ```

5.  <strong>状态验证</strong>：使用 `fsrepctl` 检查服务状态。

    ```bash
    fsrepctl services
    # 或检查特定服务
    fsrepctl -service replicator status
    ```

    <strong>预期结果</strong>：输出中 `state` 字段应为 <strong>ONLINE</strong>。若为 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log` 和 `replicator-user.log`。

## 配置步骤

KFS 的核心配置集中在 `flysync.ini` 文件中，需明确定义源端、目标端及高可用参数。

### 关键配置文件解析

在 `$HOME/flysync.ini` 中配置 `[defaults]` 及具体数据源段。以下是一个典型的异构同步配置示例（MySQL 源至 KingbaseES 目标）：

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

<strong>关键参数说明</strong>：
-   `repl_auto_recovery_max_attempts`：示例值为 30，表示最大自动恢复尝试次数。
-   `repl_auto_recovery_delay_interval`：示例值为 60s，表示恢复间隔。
-   `repl_auto_recovery_reset_interval`：示例值为 300s，表示重置间隔。

### 同步拓扑与范围配置

KFS 支持一对一、一对多、多对一及级联等多种拓扑结构。通过 `property=replicator.filter.replicate.do` 控制同步对象范围（如表级或库级）。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 高可用（HA）参数设置

HA 配置需在 `flysync.ini` 和 HA 包 `conf/config.properties` 中同步设置。

1.  <strong>config.properties 配置</strong>（位于 HA 包 conf 目录）：

    ```properties
    dataPath=../data
    groupId=kfsha_target
    nodeId=DB_HOST:8081::100
    nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
    ```

    ⚠️ <strong>警告</strong>：`nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_*` 列表保持一致。HA 至少需要 2 台物理机器加 1 个虚拟节点（端口写 -1，如 `DB_HOST:-1::0`），虚拟节点仅参与仲裁，不承载同步。

2.  <strong>一致性检查</strong>：
    -   目标端 `local` 列表仅包含目标集群成员。
    -   源端 `master` 列表仅包含源集群成员。
    -   若未达到半数节点在线，HA 不会进行主备切换。

## 验证测试

配置完成后，需通过以下步骤验证部署的正确性与高可用能力。

### 安装成功验证

执行 `fsrepctl services`，确认所有服务状态为 <strong>ONLINE</strong>。检查端口监听：

```bash
netstat -nltp | grep -E "11000|3112|8089|8090|8091"
```

<strong>预期结果</strong>：上述端口应处于 `LISTEN` 状态。

### 同步链路连通性测试

1.  在源端插入测试数据。
2.  观察目标端数据是否在规定延迟内出现。KFS 最小同步延迟可达 <strong>50ms</strong>。
3.  检查监控界面或日志，确认无“连接拒绝”或“认证失败”错误。

### 高可用切换与断点续传验证

1.  <strong>断点续传</strong>：模拟源端节点故障或网络中断，重启服务后，KFS 应自动从断点处继续同步，无需重新初始化。
2.  <strong>主备切换</strong>：在主库宕机后，备库应自动提升为主库，KFS 应自动连接新主库并恢复同步。
3.  <strong>一致性校验</strong>：KFS 支持同步结果自动校验与修复。在同步稳定后，检查校验日志，确保无数据不一致记录。

## 常见问题

### Q: KFS 安装后，如何确认 RMI 和 KUFL 端口是否已正常监听？
A: 使用 `netstat -nltp | grep -E "11000|3112"` 检查端口状态，并查看 KFS 服务日志确认无端口绑定错误。

### Q: 如果源数据库发生主备切换，KFS 能否自动恢复同步？
A: 是的，KFS 支持断点续传特性。在主备切换或节点故障重启后，KFS 能够自动从断点处继续同步，无需重新初始化。

### Q: 如何验证 KFS 的同步链路是否真正连通且数据一致？
A: 在源端插入测试数据，检查目标端是否在规定延迟（最小 50ms）内出现；同时检查 KFS 监控界面或日志中的“同步结果自动校验”状态，确保无校验失败记录。

### Q: 同步过程中源数据库 CPU 占用率过高怎么办？
A: 根据官方指标，同步进程对源系统 CPU 占用率应在 <strong>5%</strong> 以内。若超标，请检查是否配置了全量同步而非增量，或是否未配置 DDL 过滤导致大量结构变更被捕获，建议调整同步范围或优化过滤规则。

### Q: 配置文件中指定的源/目标库 IP 和端口错误会导致什么后果？
A: 会导致服务启动失败或 CDC 捕获进程无法连接数据库，日志中通常会报错“连接拒绝”或“认证失败”。请在启动前通过 `telnet` 或 `ping` 验证网络连通性。

## 最佳实践

### 监控与审计配置建议

-   <strong>开启审计</strong>：利用 KFS 企业版特性开启同步审计，记录所有同步操作，便于故障追溯。
-   <strong>实时监控</strong>：关注 `appliedLastSeqno` 的增长与 `appliedLatency`，确保同步延迟在可控范围内。

### 大事务与长事务处理策略

-   <strong>大事务分片</strong>：对于超大事务，建议启用大事务分片功能，避免单个事务占用过多资源导致同步延迟。
-   <strong>长事务监控</strong>：长事务可能导致日志积压，建议配置长事务告警，并及时优化业务代码。

### 性能调优基础建议

-   <strong>资源隔离</strong>：KFS 部署在与数据库服务器分离的独立环境中，避免资源争抢。
-   <strong>极限性能参考</strong>：单数据源日增归档量极限可达 <strong>≤5TB</strong>，但实际性能受网络带宽、磁盘 IO 及源库负载影响，建议进行小规模压测后逐步扩容。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
