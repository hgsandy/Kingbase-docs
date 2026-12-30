# 金仓数据库生态｜Kingbase FlySync实时数据同步部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/5754a3fa-b186-424f-890b-aa7bb2d147fe.webp)

本文旨在为已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师提供一份“跟着做就能跑通”的部署指南。KFS 是一款基于物理日志解析技术的高性能异构数据同步软件，支持端到端事务级数据一致性、断点续传及可视化监控，适用于同城/异地灾备、平滑迁移等场景。本文将详细阐述从环境准备、组件安装、关键配置到验证测试的全流程操作，确保用户能够独立搭建并验证同步链路。

## 1. 操作目标与环境准备

### 1.1 本文目标与适用场景
本指南的核心目标是帮助用户在Linux环境下完成KFS的基础部署与链路验证。KFS 支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的实时增量数据同步，具备高容错能力。通过本文的操作，用户将掌握如何配置管控平台、服务中心及同步程序，并验证数据从源端到目标端的实时流转。

### 1.2 系统环境要求与前置检查清单
在开始安装前，请确保目标服务器满足以下基础条件：
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04等）。
- <strong>网络环境</strong>：确保管控平台、服务中心、同步程序与源/目标数据库之间的网络互通，特别是RMI端口、KUFL端口及数据库端口的防火墙策略已开放。
- <strong>资源规划</strong>：根据同步数据量规划CPU和内存资源。KFS 企业版支持单个数据源日增归档量≤5TB的极限同步性能，<strong>最小数据同步延迟可达50ms</strong>。
- <strong>依赖检查</strong>：确保安装用户（通常为`kfs`或`root`）具有相应的目录读写权限。

## 2. KFS 安装部署实操

### 2.1 组件下载与环境解压
KFS 包含管控平台、服务中心、比对服务及同步程序（Agent）等核心组件。建议采用分离部署模式，将管控平台与同步程序部署在不同机器上，特别是在Oracle离线日志解析场景下，<strong>客户不允许KFS和数据库部署在同一台机器上</strong>，需严格遵循分离部署原则。

```bash
# 1. 创建安装目录
mkdir -p /opt/kfs/install

# 2. 解压安装包
# 假设安装包名为 flysync-x.x.x.tar.gz
tar -zxvf flysync-x.x.x.tar.gz -C /opt/kfs/install/
```

### 2.2 安装管控平台与服务中心
管控平台默认HTTP端口为8089，服务中心默认端口为8090，比对服务默认端口为8091。这些端口需确保未被占用。

```bash
# 进入安装目录
cd /opt/kfs/install

# 执行安装脚本（以管控平台为例，具体脚本名依安装包而定）
# 注意：需根据实际部署拓扑选择对应的安装组件
./install.sh --component platform --port 8089
./install.sh --component service --port 8090
./install.sh --component compare --port 8091
```

### 2.3 部署同步程序（Agent）
同步程序负责实际的日志解析与数据投递。在Oracle场景中，KFS 支持使用Logminer工具获取增量数据，需确保Logminer组件可用。

```bash
# 安装同步程序
./install.sh --component replicator --install-dir /opt/kfs/install
```

⚠️ <strong>警告</strong>：安装过程中请勿中断进程，确保日志文件（如`fsrepsvc.log`、`failure_record_file.log`）有写入权限。

## 3. 关键配置步骤

### 3.1 基础网络与端口配置（RMI/KUFL）
KFS 的通信依赖RMI端口和KUFL端口。<strong>RMI端口默认为11000</strong>，用于组件间通信；<strong>KUFL端口默认值为3112</strong>，用于日志解析通道。若端口冲突，需在配置文件中修改。

### 3.2 数据源连接配置（源端与目标端）
KFS 的核心配置文件为`flysync.ini`。该文件需定义源端（Master）和目标端（Slave）的连接参数。以下是标准配置模板，请根据实际IP和端口修改。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 高可用集群配置示例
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

💡 <strong>建议</strong>：对于MySQL源端，务必配置唯一的`serverId`；对于Oracle源端，若采用离线日志解析，需确保Logminer工具路径正确且KFS与数据库不在同一机器。

### 3.3 同步任务与拓扑配置
在`flysync.ini`中，通过`role=master`和`role=slave`定义同步方向。KFS 支持一对一、一对多等多种拓扑结构。若需启用高可用（HA），需配置`config.properties`，其中`nodeId`和`nodeLists`需与HA集群成员严格对应。

```properties
# config.properties 示例（仅HA包conf目录）
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：HA集群至少需要2台机器加1个虚拟节点。虚拟节点的端口应写为`-1`（如`DB_HOST:-1::0`），仅参与仲裁，不承载同步。若未达到半数节点在线，HA不会进行主备切换。

## 4. 验证测试与监控

### 4.1 安装成功验证
配置完成后，需启动同步程序并验证状态。

```bash
# 1. 校验配置
cd /opt/kfs/install
fspm validate

# 2. 启动同步程序
replicator start

# 3. 检查服务状态
fsrepctl services
# 或
fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：执行`fsrepctl services`后，应看到对应服务的`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`日志。

### 4.2 同步链路连通性测试
通过管控平台Web界面（默认端口8089）登录，检查系统运行天数及组件状态。KFS 提供图形化监控，支持查看实时同步速度、同步成功率及数据量变化趋势。

### 4.3 数据一致性比对验证
KFS 支持数据一致性比对和修复。在同步运行一段时间后，可通过比对服务检查源端与目标端的数据差异。

```bash
# 执行一致性比对任务（具体命令依管控平台API或CLI而定）
fsrepctl compare --source <源端ID> --target <目标端ID>
```

<strong>验证方法</strong>：检查比对结果，若无差异或差异已修复，则同步链路正常。KFS 支持断点续传，即使数据库重启或主备切换，也能从中断点继续同步，<strong>连接失败时支持自动重试5次</strong>。

## 5. 常见问题与最佳实践

### 5.1 高频故障排查（FAQ）

### Q：KFS 支持哪些具体的数据库版本？是否有兼容性矩阵？
A：KFS 支持多种主流数据库及数据源。建议参考官方技术资料获取针对特定数据库的认证版本列表。

### Q：安装 KFS 时，RMI 和 KUFL 端口冲突了怎么办？
A：RMI 端口默认 11000，KUFL 端口默认 3112。若冲突，需在`flysync.ini`中修改为未被占用的端口，并确保源端和目标端的 KUFL 端口配置一致或正确映射。

### Q：如何验证 KFS 安装是否成功且服务已启动？
A：通过访问管控平台 Web 界面，检查系统运行天数、组件状态是否正常；查看日志文件（`fsrepsvc.log`）确认无报错启动信息，并通过`fsrepctl services`确认`state: ONLINE`。

### Q：同步链路中断后，KFS 能自动恢复吗？
A：是的。KFS 支持断点续传，在数据库重启、主备切换或软件故障后，可自动重连并从中断点继续同步。连接失败时支持自动重试 5 次。

### Q：对于无主键的表，KFS 如何处理同步？
A：企业版 KFS 支持无主键表虚拟主键功能，可确保此类表的同步一致性。此外，还支持大事务分片、长事务及隐藏列同步等高级特性。

### 5.2 项目经验最佳实践

💡 <strong>建议</strong>：在生产环境中，建议开启SSL加密连接校验以增强安全性，特别是Oracle数据源。同时，合理配置`repl_auto_recovery_max_attempts`（默认30次）和重试间隔，以应对网络抖动。对于异构同步，务必使用`property=replicator.filter.replicate.do`精确控制同步对象范围，避免全表同步带来的性能压力。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
