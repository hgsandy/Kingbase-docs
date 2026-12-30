# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南｜1. 操作目标与适用环境

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ad42cf7a-484e-441d-b3ce-f34ebd1605e1.webp)

本文旨在为运维工程师提供电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的标准部署与配置指南。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过物理日志解析技术实现异构数据平台间的实时、增量数据同步，保证数据不丢失、状态可监控、一致性可保障。本文基于标准命令行形态，涵盖环境准备、安装部署、核心配置、链路验证及常见问题排查，帮助读者快速搭建稳定的同步链路。

## 1. 操作目标与适用环境

### 1.1 适用场景
KFS适用于同城/异地容灾、平滑升级、数据共享分发等场景。通过基于物理日志解析的断点续传机制，KFS支持数据库重启、主备集群切换及同步软件故障后的自动恢复，确保业务连续性。

### 1.2 核心能力简述
- <strong>实时同步与容错</strong>：支持基于物理日志的实时增量同步，具备高容错能力，故障恢复后自动断点续传。
- <strong>异构支持</strong>：支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的双向或单向同步。
- <strong>高级特性</strong>：支持大事务分片、长事务、隐藏列、虚拟主键及无主键表同步；支持数据转换过滤（模式/表/列名映射、大小写转换、DDL过滤等）。

## 2. 环境准备

在开始部署前，需确保系统满足基础资源要求，并规划好网络端口。

### 2.1 系统硬件与软件要求
- <strong>操作系统</strong>：支持主流Linux发行版（如CentOS、Ubuntu、Kylin等）。
- <strong>JDK环境</strong>：建议安装JDK 8或更高版本，确保Java运行环境可用。
- <strong>磁盘空间</strong>：根据同步数据量规划日志目录和数据目录空间，建议预留至少20%的缓冲空间。

### 2.2 网络端口规划
KFS依赖多个端口进行通信，需在防火墙中开放以下端口：
- <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于服务间远程调用。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于日志解析与同步通信。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>，用于Web管理界面访问。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>，用于服务注册与发现。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>，用于数据一致性校验。

⚠️ <strong>警告</strong>：请确保上述端口未被其他服务占用，且源端与目标端数据库端口（如MySQL 3306、KingbaseES 54321等）已对KFS部署节点开放。

### 2.3 前置检查清单
- <strong>数据库用户权限</strong>：同步账号需具备读取源端日志/归档日志的权限，以及目标端的读写权限。
- <strong>日志模式</strong>：源端数据库需开启归档日志或Binlog日志，确保KFS能解析变更数据。
- <strong>网络连通性</strong>：KFS节点间、KFS与源/目标数据库间网络互通。

## 3. 安装部署

### 3.1 安装包获取与解压
将KFS安装包上传至部署服务器，并在安装用户（如 `kfs`）的 `$HOME` 目录下解压。

```bash
# 示例：解压安装包（具体文件名以实际版本为准）
tar -zxvf kingbase-flysync-*.tar.gz -C /opt/kfs/
```

### 3.2 配置文件生成与校验
在安装目录下生成 `flysync.ini` 配置文件。该文件是KFS的核心配置，包含默认参数及源/目标端连接信息。

1. 编辑 `flysync.ini`，配置 `[defaults]` 段及源/目标端段（如 `[mysql_master]`、`[kes_slave]`）。
2. 使用 `fspm validate` 命令校验配置文件的语法正确性。

```bash
# 进入安装目录
cd /opt/kfs/install

# 校验配置文件
./fspm validate
```

✅ <strong>预期结果</strong>：校验通过，无语法错误提示。

### 3.3 服务安装与启动
1. 执行 `fspm install` 完成服务安装，该命令会自动更新环境变量（如 `~/.bash_profile`）。
2. 将 `license.dat` 复制到安装目录的 `license` 文件夹下。
3. 启动Replicator服务。

```bash
# 启动服务
./replicator start
```

✅ <strong>预期结果</strong>：服务启动成功，无报错信息。

## 4. 配置步骤

### 4.1 核心配置文件解析
`flysync.ini` 是KFS的主要配置文件，需配置以下关键段：
- <strong>[defaults]</strong>：定义安装目录、RMI端口、HA集群模式等全局参数。
- <strong>[源端段]</strong>：定义源数据库类型、连接信息、日志解析端口（KUFL）及同步过滤器。
- <strong>[目标端段]</strong>：定义目标数据库类型、连接信息及同步接收配置。

### 4.2 源端与目标端连接配置
以MySQL源端至KingbaseES目标端为例，关键配置如下：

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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 唯一性标识，避免主键冲突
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

💡 <strong>建议</strong>：MySQL源端必须配置唯一的 `serverId`，否则可能导致主从复制冲突或同步异常。

### 4.3 同步规则与数据映射
通过 `property` 参数控制同步范围与转换规则：
- <strong>同步范围</strong>：`property=replicator.filter.replicate.do=flysync.*` 指定同步的库表前缀。
svc-extractor-filters=replicate
- <strong>DDL过滤</strong>：可配置忽略特定DDL操作，避免目标端结构不一致。
- <strong>数据转换</strong>：支持列名映射、大小写转换等，确保异构环境下的数据兼容性。

### 4.4 版本适配性说明
KFS支持多种异构数据源，具体兼容性建议联系厂商确认。不同版本的KFS可能在特性支持上有所差异，请以官方文档为准。

## 5. 验证测试

### 5.1 服务连通性验证
使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看所有服务状态
fsrepctl services

# 或检查特定服务状态
fsrepctl -service replicator status
```

✅ <strong>预期结果</strong>：输出中应包含 `state: ONLINE`，表示服务正常运行。若显示 `OFFLINE` 或 `ERROR`，需检查日志。

### 5.2 同步链路激活与状态监控
1. 启动同步任务后，观察同步状态是否从 `INIT` 变为 `RUNNING` 并最终稳定在 `ONLINE`。
2. 登录管控平台（默认端口 <strong>8089</strong>），查看实时同步量、延迟、成功率等指标。

### 5.3 数据一致性校验
KFS提供比对服务（默认端口 <strong>8091</strong>），可配置定期数据校验任务，确保源端与目标端数据一致性。

## 6. 常见问题

### Q：KFS部署时，RMI端口和KUFL端口冲突怎么办？
A：在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port` 和 `kufl-port` 为未使用的端口，并重启服务。确保防火墙同步开放新端口。

### Q：源端MySQL数据库未配置serverId会导致什么后果，如何配置？
A：可能导致主从复制冲突或同步异常。需在 `flysync.ini` 的源端段添加 `property=replicator.extractor.dbms.serverId=<唯一整数>`。

### Q：如何确认KFS服务是否已正常启动并监听端口？
A：执行 `fsrepctl services`，查看 `state` 是否为 `ONLINE`。同时可使用 `netstat -tlnp | grep <端口号>` 确认端口监听状态。

### Q：同步过程中出现“断点续传”是什么意思，如何触发？
A：断点续传指同步软件故障恢复后，从上次中断的位置继续同步，不丢失数据。KFS在配置了 `repl_auto_recovery` 参数后，服务重启会自动触发断点续传。

### Q：管控平台默认端口是多少，如何访问监控界面？
A：管控平台默认端口为 <strong>8089</strong>。通过浏览器访问 `http://<KFS管理节点IP>:8089` 即可登录。

## 7. 最佳实践

### 7.1 高可用架构建议
- <strong>HA集群配置</strong>：建议配置至少2台机器加1个虚拟节点的HA集群，确保单点故障不影响同步服务。
- <strong>虚拟节点</strong>：虚拟节点仅参与仲裁，不承载同步任务，提升选主效率。

### 7.2 性能优化参数调优
- <strong>延迟优化</strong>：企业版支持最小数据同步延迟 <strong>50ms</strong>，可通过优化网络带宽和源端日志写入性能进一步降低延迟。
- <strong>吞吐量优化</strong>：单个数据源日增归档量极限可达 <strong>5TB</strong>，建议根据实际硬件资源调整并发线程数。

### 7.3 监控与告警配置建议
- <strong>实时监控</strong>：利用管控平台监控 `appliedLatency`（应用延迟）和 `appliedLastSeqno`（最后应用序列号），及时发现同步停滞。
- <strong>告警配置</strong>：对 `state: ERROR`、延迟超过阈值（如10秒）、成功率低于99%等情况配置告警，确保故障快速响应。

💡 <strong>建议</strong>：定期检查 `fsrepsvc.log` 和 `failure_record_file.log`，排查潜在的性能瓶颈和数据异常。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
