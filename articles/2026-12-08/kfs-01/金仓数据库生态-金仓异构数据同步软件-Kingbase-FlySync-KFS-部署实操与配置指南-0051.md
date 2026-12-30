# 金仓数据库生态｜金仓异构数据同步软件 Kingbase FlySync（KFS）：部署实操与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ef335897-9f85-47e6-897b-642921ea9eb7.webp)

本文档旨在为已采购电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的 DBA 和运维工程师提供一份可落地的操作指南。KFS 是一款基于物理日志解析技术的异构数据同步软件，支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的实时增量同步。通过本指南，您将掌握 KFS 在 Linux 环境下的安装链路、拓扑配置、链路验证及常见故障排查方法，确保数据同步链路快速、稳定地投入生产使用。

## 1. 操作目标

### 1.1 适用场景与环境
本指南适用于需要在异构数据平台间实现数据实时流转的场景，包括但不限于异地容灾、数据集中共享与分发、数据分析平台建设、云迁移以及数据库平滑升级替换。操作环境通常为企业级 Linux 操作系统，要求具备 root 或具备 sudo 权限的普通用户账号，以及稳定的网络连接以访问源端和目标端数据库。

### 1.2 预期成果
完成本指南操作后，您将成功部署 KFS 服务端与同步代理，配置好源端与目标端的连接信息，并建立一条亚秒级延迟的实时同步链路。最终实现数据在异构数据库间的自动捕获、转换与投递，并具备通过可视化平台监控同步状态的能力。

## 2. 环境准备

### 2.1 系统要求与前置检查
在部署前，请确保目标服务器满足基本的系统资源要求。KFS 组件包含图形化安装程序、服务中心（Manager）、管控平台（Console）、比对服务（Compare）以及同步程序（Replicator）。建议服务器至少具备 2 核 CPU 和 4GB 内存，磁盘空间需预留至少 10GB 用于安装文件、日志及运行时数据。

### 2.2 依赖项与端口规划
KFS 的正常运行依赖于特定的端口资源，请在部署前确认以下端口未被占用，并在防火墙中开放相应策略：
*   <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于组件间的远程调用。
*   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于日志解析通信。源端与目标端的 KUFL 端口需保持一致或按实际规划映射。
*   <strong>管控平台端口</strong>：默认 <strong>8089</strong>，用于 Web 界面访问。
*   <strong>服务中心端口</strong>：默认 <strong>8090</strong>，用于管理服务。
*   <strong>比对服务端口</strong>：默认 <strong>8091</strong>，用于数据一致性校验。

⚠️ <strong>警告</strong>：请勿将上述默认端口修改为已占用的端口，否则会导致服务启动失败或通信中断。若端口冲突，请在安装配置阶段修改为其他可用端口，并确保所有相关组件配置同步更新。

## 3. 安装部署

### 3.1 服务端组件安装
KFS 的安装采用命令行方式，核心步骤包括解压、验证、安装及 License 配置。请登录到目标服务器，执行以下操作：

```bash
# 1. 解压安装包
tar -zxvf KFS_Install_Package.tar.gz

# 2. 在安装用户 $HOME 下创建 flysync.ini 配置文件
# 注意：此处需根据实际 IP 和端口修改配置，参考官方技术资料中的模板
vi ~/flysync.ini

# 3. 验证配置文件格式
fspm validate

# 4. 执行安装
fspm install
```

<strong>预期结果</strong>：执行 `fspm install` 后，系统应提示安装成功，并在安装目录下生成相应的服务脚本和配置目录。

### 3.2 同步代理安装与 License 配置
安装完成后，需将有效的 `license.dat` 文件复制到安装目录的指定位置，并启动同步服务。

```bash
# 1. 复制 License 文件到安装目录
cp license.dat /opt/kfs/install/

# 2. 启动同步服务
replicator start
```

### 3.3 验证安装结果
安装完成后，需验证核心服务是否正常运行。

```bash
# 查看服务状态
fsrepctl services
```

<strong>预期结果</strong>：输出中应包含各服务组件，且状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 排查原因。

## 4. 配置步骤

### 4.1 源端/目标端数据库连接配置
KFS 通过 `flysync.ini` 文件管理源端和目标端的连接信息。以下是一个典型的 MySQL 源端到 KingbaseES 目标端的配置示例：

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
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

<strong>关键点</strong>：
*   <strong>角色定义</strong>：`role=master` 表示源端，`role=slave` 表示目标端。
*   <strong>异构同步参数</strong>：`enable-heterogeneous-master=true` 用于解决异构数据库间的字符集乱码问题，<strong>建议在生产环境中开启</strong>。
*   <strong>同步范围</strong>：`property=replicator.filter.replicate.do` 用于指定同步的库表范围，例如 `flysync.*` 表示同步 flysync 库下的所有表。

### 4.2 同步任务拓扑配置
KFS 支持一对一、一对多、多对一、级联及双向等多种拓扑结构。在配置 `flysync.ini` 时，通过 `members` 和 `master` 字段定义集群成员。

*   <strong>一对一同步</strong>：源端 `members` 包含源 IP，目标端 `members` 包含目标 IP，`master` 指向源端 IP。
*   <strong>高可用集群</strong>：若部署 HA 集群，需配置 `repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*` 参数。目标端集群成员应列入 `local_cluster`，源端集群成员应列入 `master_cluster`，两者不得混列。

### 4.3 关键参数调优与注意事项
*   <strong>MySQL ServerId</strong>：源端为 MySQL 时，必须配置全局唯一的 `serverId`（如示例中的 `1001`），否则会导致同步冲突。
*   <strong>自动恢复参数</strong>：`repl_auto_recovery_max_attempts` 默认值为 30，`repl_auto_recovery_delay_interval` 默认 60s，`repl_auto_recovery_reset_interval` 默认 300s。这些参数定义了同步中断后的重试策略，可根据网络稳定性调整。

## 5. 验证测试

### 5.1 服务状态验证
安装配置完成后，首先确认服务状态。

```bash
# 检查服务状态，应显示 ONLINE
fsrepctl -service replicator status
```

<strong>预期结果</strong>：服务状态应显示为 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平。

### 5.2 同步链路连通性测试
通过源端插入测试数据，观察目标端是否实时同步。

1.  在源端 MySQL 执行：`INSERT INTO test_table (id, name) VALUES (1, 'test_sync');`
2.  在目标端 KingbaseES 执行：`SELECT * FROM test_table;`

<strong>预期结果</strong>：在亚秒级内，目标端应能查询到该条记录。若延迟超过预期，请检查网络带宽及源端日志解析效率。

### 5.3 数据一致性验证
KFS 内置比对服务，可用于验证数据一致性。

```bash
# 启动比对服务并执行校验
fsrepctl compare --source-db <源端配置> --target-db <目标端配置> --tables <表名>
```

<strong>预期结果</strong>：比对服务应返回一致的结果。若存在差异，KFS 会自动记录差异数据并尝试修复，确保<strong>事务级一致性</strong>。

## 6. 常见问题

### Q: KFS 部署时，默认的 RMI 和 KUFL 端口是多少？如果被占用怎么办？
A: RMI 默认 11000，KUFL 默认 3112。如果被占用，需在安装配置阶段修改为其他可用端口，并确保源端和目标端的 KUFL 端口配置一致或按文档要求映射。

### Q: 从 MySQL 同步到 KingbaseES 时，出现中文乱码如何处理？
A: 在 KFS 的配置中，开启异构同步特殊参数 `enable-heterogeneous-master=true`，并确保源端和目标端字符集设置兼容。

### Q: 配置 MySQL 源端时，提示 serverId 错误，如何解决？
A: MySQL 源端必须配置全局唯一的 `serverId`。请在 MySQL 配置文件中设置 `server-id`，并确保在 KFS 配置中指向正确的 MySQL 实例。

### Q: 如何验证 KFS 是否真的在实时同步数据？
A: 在源端执行一条 INSERT 或 UPDATE 语句，在目标端立即查询该记录。如果能在亚秒级内看到数据变化，且通过 Console 监控看到延迟指标，即证明同步正常。

### Q: KFS 支持哪些拓扑结构？适合做双活容灾吗？
A: KFS 支持一对一、一对多、多对一、级联、双向等多种拓扑。其支持“双中心双活实时容灾”场景，适合高可用架构。

## 7. 最佳实践

### 7.1 高可用拓扑建议
在生产环境中，建议采用<strong>多中心多活</strong>或<strong>主备实时容灾</strong>拓扑。通过配置 HA 集群，确保当单点故障时，同步链路能自动切换，保障业务连续性。注意 HA 集群至少需要 2 台机器加 1 个虚拟节点，且需确保半数以上节点在线才能选主。

### 7.2 性能监控与调优
利用 KFS 的可视化管控平台（Console）实时监控同步延迟、吞吐量及队列堆积情况。建议定期执行数据校验任务，利用比对服务发现并修复潜在的数据不一致问题。对于大数据量同步场景，可调整 `repl_auto_recovery` 相关参数以优化恢复速度，但需避免过于频繁的重试导致源端日志压力过大。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
