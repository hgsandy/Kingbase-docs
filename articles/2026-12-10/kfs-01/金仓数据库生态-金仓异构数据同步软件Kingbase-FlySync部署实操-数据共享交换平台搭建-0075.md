# 金仓数据库生态｜金仓异构数据同步软件Kingbase FlySync部署实操：数据共享交换平台搭建

本文档旨在为运维工程师提供一套完整的 <strong>电科[金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 部署指南。通过本指南，您可以快速搭建异构数据共享交换平台，实现多种主流关系型数据库及数据源与金仓数据库之间的实时数据同步。

操作目标包括：完成 KFS 组件的安装与基础配置，建立稳定的数据同步链路，并掌握同步状态监控与故障排查方法。适用环境为 Linux 操作系统（如麒麟、中标麒麟等），支持 X86、龙芯、飞腾、鲲鹏等多种 CPU 架构。

## 1. 操作目标

### 1.1 适用场景与目标
KFS 是一款面向异构数据平台间实现实时、增量数据同步的产品。其核心目标是解决 <strong>数据集中共享与分发</strong>、<strong>异地容灾</strong>、<strong>数据库平滑升级替换</strong> 以及 <strong>数据分析平台建设</strong> 中的数据流转问题。

通过基于物理日志解析技术，KFS 能够实现任意方向的数据按需流转，保证数据不丢失、状态可监控、流转量可统计、一致性可保障。它支持实时同步（亚秒级）、增量同步、断点续传及数据校验与修复，是构建高可用数据共享交换平台的理想选择。

### 1.2 前置条件概览
在开始部署前，请确保满足以下前置条件：
- <strong>操作系统</strong>：支持中标麒麟、银河麒麟及其他主流 Linux 发行版。
- <strong>硬件架构</strong>：兼容 X86、龙芯、飞腾、鲲鹏等 CPU 体系结构。
- <strong>网络环境</strong>：源端与目标端数据库服务器之间网络互通，且需开放 KFS 组件所需的通信端口（具体端口规划见下文）。
- <strong>数据库权限</strong>：源端和目标端数据库需创建专用的同步用户，并赋予相应的读取权限。

## 2. 环境准备

### 2.1 系统硬件要求
KFS 的运行性能受限于硬件配置。根据官方测试口径，在 1C2G 环境下，增量同步能力约为 文档给出的吞吐口径B/天；全量搬迁性能对外口径为 200GB/小时。建议根据实际数据量级规划服务器资源，<strong>高性能场景下建议配置多核 CPU 及充足内存以保障同步吞吐量</strong>。

### 2.2 操作系统兼容性
KFS 对国产操作系统有良好支持。请确保操作系统已安装必要的依赖库。若使用麒麟系统，请确认系统版本在 KFS 支持的列表范围内。

### 2.3 网络与端口规划
KFS 包含多个组件，需确保防火墙或安全组策略放行以下端口：
- <strong>管控平台（Console）</strong>：默认 HTTP 端口 8089。
- <strong>服务中心（Manager）</strong>：默认端口 8090。
- <strong>比对服务（Compare）</strong>：默认端口 8091。
- <strong>RMI/JMX 通信</strong>：默认端口 11000/11001。
- <strong>KUFL 端口</strong>：默认端口 3112（用于日志解析通信）。

⚠️ <strong>警告</strong>：请确保所有节点配置一致。

### 2.4 数据库源端配置检查清单
- <strong>Oracle</strong>：需开启归档日志模式，并配置 supplemental log。
- <strong>MySQL</strong>：需开启 binlog，并设置 `binlog_format=ROW`。
- <strong>金仓数据库</strong>：需开启 WAL 日志，并配置 `wal_level=logical` 或相应兼容模式。

## 3. 安装部署

### 3.1 下载与解压安装程序
从官方渠道获取 KFS 安装包，并在目标服务器上解压。

```bash
# 解压安装包至指定目录
tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
```

### 3.2 图形化安装向导操作
KFS 提供图形化安装程序，适用于 Linux 和 Windows 环境。

1. 进入解压后的安装目录。
2. 执行安装脚本启动图形化向导。
3. 按照向导提示选择安装组件（管控平台、服务中心、同步程序等）。
4. 指定安装目录（默认为 `/opt/kfs/install`）。

### 3.3 组件初始化与启动
安装完成后，需通过命令行工具 `fspm` 进行验证和启动。

1. <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini`。
2. <strong>校验配置</strong>：执行 `fspm validate` 命令检查配置合法性。
3. <strong>安装服务</strong>：执行 `fspm install` 完成服务注册。
4. <strong>部署 License</strong>：复制 `license.dat` 到安装目录。
5. <strong>启动同步程序</strong>：执行 `replicator start` 启动同步引擎。

### 3.4 安装结果验证
执行以下命令检查服务状态，确保所有组件正常运行。

```bash
# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：看到各服务 `state: ONLINE`。若状态为 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log`。

## 4. 配置步骤

### 4.1 服务中心（Manager）配置
服务中心是 KFS 的管理核心，负责任务调度和状态监控。在 `flysync.ini` 的 `[defaults]` 段中配置基础信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他基础配置...
```

### 4.2 管控平台（Console）接入配置
管控平台提供 Web 界面，用于可视化监控同步任务。确保 `flysync.ini` 中管控平台端口与防火墙放行端口一致。

### 4.3 同步拓扑与源端/目标端定义
在 `flysync.ini` 中定义源端（Master）和目标端（Slave）的连接信息。

<strong>源端配置示例（MySQL Master）：</strong>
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
# 过滤规则配置
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>目标端配置示例（金仓数据库 Slave）：</strong>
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

### 4.4 版本适配性注意事项
KFS 版本序列与数据库产品相互独立。配置时请确保 `datasource-type` 与实际数据库类型一致。若涉及高可用（HA）部署，需在 `flysync.ini` 中配置 HA 集群参数，并在 HA 包 `conf` 目录下的 `config.properties` 中配置 `groupId`、`nodeId` 和 `nodeLists`。

⚠️ <strong>警告</strong>：HA 配置中，`repl_ha_local_cluster_server_lists` 必须包含目标集群全部成员，`repl_ha_master_cluster_server_lists` 必须包含源集群全部成员，两者不得混列。

## 5. 验证测试

### 5.1 服务状态健康检查
启动同步任务后，使用 `fsrepctl` 命令查看服务状态。

```bash
# 等待服务上线
fsrepctl wait -state ONLINE -limit 300
```

<strong>预期结果</strong>：命令返回服务状态为 `state: ONLINE`。

### 5.2 实时同步链路连通性测试
在源端数据库执行少量数据插入操作，观察目标端是否实时同步。

```sql
-- 源端执行插入
INSERT INTO test_table (id, name) VALUES (1, 'test_sync');
```

<strong>验证方法</strong>：在目标端查询 `test_table`，应看到新插入的数据。同时检查 `appliedLastSeqno` 是否增长，`appliedLatency` 是否保持在较低水平。

### 5.3 数据一致性校验方法
KFS 提供比对服务用于数据一致性校验。可通过管控平台触发全量或增量比对任务，确保源端与目标端数据完全一致。

## 6. 常见问题

### 6.1 同步延迟高或中断排查
若同步延迟高，请检查网络带宽及源端日志生成速度。若中断，检查 `failure_record_file.log` 中的错误码。KFS 支持断点续传，重启服务后应自动从断点继续同步。

### 6.2 源端日志解析失败处理
若出现日志解析失败，请确认源端数据库日志格式（如 MySQL 的 binlog format）是否符合要求，并检查同步用户权限。

### 6.3 端口冲突解决方案
若默认端口（如 8089、8090、3112 等）被占用，请在 `flysync.ini` 中修改对应端口，并确保防火墙策略同步更新。

### 6.4 版本不兼容报错处理
若启动时报版本不兼容错误，请检查 `flysync.ini` 中的 `datasource-type` 是否与目标数据库类型匹配，并确认 KFS 版本是否支持当前数据库版本。

## 7. 最佳实践

### 7.1 高可用部署建议
对于关键业务场景，建议采用 <strong>高可用（HA）拓扑</strong>。HA 至少需要 2 台机器加 1 个虚拟节点，虚拟节点只参与仲裁，不承载同步。确保未达到半数节点在线时不切换，避免脑裂。

### 7.2 性能调优参数参考
- <strong>恢复参数</strong>：默认 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。可根据网络稳定性调整，<strong>示例值仅供参考</strong>。
- <strong>过滤规则</strong>：使用 `property=replicator.filter.replicate.do` 精确控制同步对象，避免同步无用数据，提升性能。

### 7.3 监控与告警配置
建议通过管控平台配置告警规则，当服务状态变为 `ERROR` 或 `OFFLINE` 时，及时通知运维人员。定期执行数据比对任务，确保数据一致性。

💡 <strong>建议</strong>：在生产环境中，务必定期备份 `flysync.ini` 和 `config.properties` 配置文件，以便在故障时快速恢复同步链路。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
