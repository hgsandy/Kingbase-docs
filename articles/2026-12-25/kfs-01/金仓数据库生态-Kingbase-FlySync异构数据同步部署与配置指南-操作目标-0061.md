# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置指南：操作目标

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e1397a1a-166b-461d-bb13-f1862fe97976.webp)

本文档旨在为DBA和运维工程师提供<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的落地操作指南。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专门用于解决异构数据源间的实时同步、迁移及容灾需求。

<strong>操作目标</strong>：通过标准化的安装、配置与验证步骤，实现从异构源库（如Oracle、MySQL）到目标库（如KingbaseES）的稳定数据同步链路搭建。
<strong>适用环境</strong>：Linux操作系统，已安装JDK环境，源端与目标端网络互通。

## 1. 操作目标

### 1.1 适用场景与目标
KFS基于物理日志解析技术（CDC），支持亚秒级实时同步。其核心目标包括：
- <strong>实时数据同步</strong>：实现源端到目标端的低延迟数据复制。
- <strong>高容错与断点续传</strong>：在网络抖动或服务重启后自动恢复同步，确保数据不丢失。
- <strong>数据一致性保障</strong>：提供数据校验与修复机制，确保两端数据一致。

### 1.2 前置条件检查清单
在开始部署前，请确认以下环境就绪：
1. <strong>操作系统</strong>：Linux发行版（如CentOS 7/8, Ubuntu 18.04+）。
2. <strong>网络连通性</strong>：源端、目标端及KFS部署节点之间网络互通，防火墙已放行必要端口。
3. <strong>数据库权限</strong>：源端已开启归档日志（Oracle）或Binlog（MySQL），并创建了具有同步权限的用户。
4. <strong>资源规划</strong>：确认服务器资源满足KFS运行需求。

## 2. 环境准备

### 2.1 系统与环境要求
KFS支持广泛的异构数据源，包括多种主流关系型数据库、开源数据库及云数据库等。
- <strong>源端支持</strong>：支持Oracle、MySQL、MariaDB、SQL Server等多种主流数据库及数据源。
- <strong>目标端支持</strong>：支持KingbaseES及其他兼容CDC的数据库。
- <strong>JDK版本</strong>：建议安装JDK 8或更高版本，并配置`JAVA_HOME`环境变量。

### 2.2 数据库源端准备
不同源端需开启特定日志模式以支持CDC：
- <strong>Oracle</strong>：启用Archive Log模式，确保`FORCE LOGGING`开启。
- <strong>MySQL</strong>：启用Binlog，设置`binlog_format=ROW`，`binlog_row_image=FULL`。
- <strong>KingbaseES</strong>：启用WAL日志，确保`wal_level=logical`或`replica`。

⚠️ <strong>警告</strong>：修改数据库配置前，请务必备份配置文件。重启数据库服务可能导致业务中断，请在维护窗口期操作。

## 3. 安装部署

### 3.1 组件安装概览
KFS主要组件包括：
- <strong>服务中心（Manager）</strong>：管理服务集群状态。
- <strong>管控平台（Console）</strong>：提供可视化监控与任务管理。
- <strong>比对服务（Compare）</strong>：负责数据一致性校验。
- <strong>同步程序（Replicator）</strong>：执行实际的数据抽取与加载。

### 3.2 服务中心（Manager）部署与初始化
1. <strong>解压安装包</strong>：
   ```bash
   tar -zxvf KFS_Linux_x64.tar.gz -C /opt/kfs/
   ```
2. <strong>创建配置文件</strong>：在安装用户`$HOME`目录下创建`flysync.ini`。
3. <strong>验证配置</strong>：
   ```bash
   cd <安装包解压目录>/tools
   ./fspm validate
   ```
   <strong>预期结果</strong>：命令输出`Validation passed`，表示配置文件语法正确。
4. <strong>安装服务</strong>：
   ```bash
   ./fspm install
   ```
   <strong>预期结果</strong>：提示安装成功，并生成相应的系统服务脚本。

### 3.3 管控平台（Console）部署与启动
1. <strong>复制License</strong>：
   ```bash
   cp license.dat /opt/kfs/install/
   ```
2. <strong>启动同步程序</strong>：
   ```bash
   ./replicator start
   ```
3. <strong>检查服务状态</strong>：
   ```bash
   ./fsrepctl services
   ```
   <strong>预期结果</strong>：所有服务状态显示为`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查日志`fsrepsvc.log`。

## 4. 配置步骤

### 4.1 核心参数配置（端口与角色）
编辑`flysync.ini`文件，配置源端与目标端信息。

<strong>源端配置示例（MySQL Master）</strong>：
```ini
[defaults]
install-directory=/opt/kfs/install
rmi-port=11000
repl_ha_cluster_mode=true

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<password>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

<strong>目标端配置示例（KingbaseES Slave）</strong>：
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
replication-password=<password>
datasource-type=kingbase
```

<strong>关键端口说明</strong>：
- <strong>RMI端口</strong>：默认`11000`，用于服务间通信。
- <strong>KUFL端口</strong>：默认`3112`，用于日志解析传输。
- <strong>管控平台端口</strong>：默认`8089`，用于Web访问。
- <strong>服务中心端口</strong>：默认`8090`。
- <strong>比对服务端口</strong>：默认`8091`。

### 4.2 同步任务创建与参数调优
1. <strong>登录管控平台</strong>：浏览器访问`http://<KFS_IP>:8089`。
2. <strong>创建同步任务</strong>：在“数据同步”页面，选择源端和目标端配置，创建同步任务。
3. <strong>指定同步范围</strong>：通过`property=replicator.filter.replicate.do`参数控制同步的库表对象，例如`flysync.*`表示同步flysync库下的所有表。

### 4.3 异构特殊处理（乱码与冲突解决）
- <strong>解决MySQL字符串乱码</strong>：在源端配置中设置`enable-heterogeneous-master=true`，确保异构环境下字符集解析正确。
- <strong>解决MySQL节点ID冲突</strong>：在多主或集群环境下，必须为每个节点配置唯一的`property=replicator.extractor.dbms.serverId`，避免ID冲突导致同步失败。

⚠️ <strong>警告</strong>：修改`flysync.ini`后，必须重启Replicator服务才能生效。重启前请确保无正在进行的批量数据加载任务，以免数据不一致。

## 5. 验证测试

### 5.1 基础链路连通性验证
1. <strong>检查服务状态</strong>：
   ```bash
   ./fsrepctl -service replicator status
   ```
   <strong>预期结果</strong>：输出中包含`state: ONLINE`。
2. <strong>查看同步延迟</strong>：
   在管控平台监控看板中，观察`appliedLatency`指标。
   <strong>预期结果</strong>：延迟值应保持在较低水平（亚秒级），且`appliedLastSeqno`持续增长。

### 5.2 数据同步一致性比对
1. <strong>插入测试数据</strong>：在源端插入少量测试记录。
2. <strong>验证目标端</strong>：在目标端查询对应记录，确认数据已实时同步。
3. <strong>执行一致性比对</strong>：
   在管控平台“数据校验”模块，选择同步任务，执行全量或增量比对。
   <strong>预期结果</strong>：比对结果显示“一致”，若有差异，系统会自动标记并支持修复。

## 6. 常见问题

### 6.1 端口冲突与连接失败
<strong>Q: 安装KFS后，默认的端口有哪些？如何避免冲突？</strong>
A: 关键默认端口包括：RMI端口 <strong>11000</strong>，KUFL端口 <strong>3112</strong>。管控平台相关服务默认端口通常为：管控平台 <strong>8089</strong>，服务中心 <strong>8090</strong>，比对服务 <strong>8091</strong>。安装前需确保这些端口未被占用，并在`flysync.ini`中修改为可用端口。

### 6.2 数据解析异常处理
<strong>Q: 在MySQL到KingbaseES的同步中，遇到字符串乱码或节点ID冲突怎么办？</strong>
A: 针对MySQL乱码，需在配置中设置 `enable-heterogeneous-master=true`。针对MySQL多节点冲突，需配置 `property=replicator.extractor.dbms.serverId` 为唯一ID。

### 6.3 同步延迟与断点续传
<strong>Q: 同步中断后如何恢复？</strong>
A: KFS支持断点续传。服务重启后，Replicator会自动从上次提交的序列号继续同步，无需重新全量同步。可通过`fsrepctl wait -state ONLINE -limit 300`等待服务上线。

## 7. 最佳实践

### 7.1 高可用拓扑建议
KFS支持1对1、1对N、N对1、双向、级联等多种拓扑结构。
- <strong>HA集群配置</strong>：建议至少部署2台物理节点加1个虚拟节点。
- <strong>配置一致性</strong>：确保`flysync.ini`中的`repl_ha_local_cluster_server_lists`与`config.properties`中的`nodeLists`成员集合完全一致。
- <strong>仲裁节点</strong>：虚拟节点端口设为`-1`，仅参与选主，不承载同步流量。

### 7.2 监控与运维建议
- <strong>日志监控</strong>：定期检查`fsrepsvc.log`、`failure_record_file.log`和`replicator-user.log`，及时发现异常。
- <strong>资源监控</strong>：监控CPU、内存及网络带宽，确保资源充足。
- <strong>定期校验</strong>：建议定期执行全量数据比对，确保数据一致性。

💡 <strong>建议</strong>：在生产环境中，务必开启数据校验功能，并配置告警阈值，以便在数据不一致时第一时间介入处理。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
