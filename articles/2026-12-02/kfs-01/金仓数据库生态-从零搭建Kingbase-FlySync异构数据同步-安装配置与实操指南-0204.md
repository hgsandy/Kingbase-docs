# 金仓数据库生态｜从零搭建Kingbase FlySync异构数据同步：安装配置与实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/31d2bf58-ad52-48c2-bc4c-cb147bdb2953.webp)

本文档旨在指导运维工程师与DBA从零开始部署 **电科金仓异构数据同步软件Kingbase FlySync（简称KFS）**。KFS是一款基于物理日志解析技术的异构数据同步软件，支持异构数据源间的数据任意方向实时移动流转，保证数据不丢失、状态可监控、流转数据量可统计。通过本文，您将掌握KFS在国产化环境（麒麟/龙芯/鲲鹏等）下的安装、配置、验证及故障排查全流程，实现数据在异地容灾、数据集中共享、云迁移等场景下的平滑同步。

## 1. 操作目标

### 1.1 适用场景与目标受众
本指南适用于已采购KFS的DBA和运维工程师。主要解决在Linux（含中标麒麟、银河麒麟）及多种CPU架构（X86、龙芯、飞腾、鲲鹏）环境下，如何快速搭建KFS同步链路的问题。

### 1.2 预期达成的同步链路状态
完成部署后，预期达成以下状态：
- **服务在线**：管控平台、服务中心、同步程序均处于 `ONLINE` 状态。
- **拓扑连通**：源端与目标端逻辑链路建立成功，无连接报错。
- **数据流转**：源端产生的DML数据能实时同步至目标端，且支持断点续传与一致性比对。

## 2. 环境准备

### 2.1 操作系统与硬件兼容性检查
KFS具备广泛的硬件与操作系统兼容性，支持多种主流数据库及数据源（包括关系型数据库、开源数据库、云数据库、消息队列等）作为同步源或目标。
- **操作系统**：中标麒麟、银河麒麟、其他Linux发行版。
- **硬件架构**：X86、龙芯、飞腾、鲲鹏等CPU架构。

### 2.2 前置依赖与网络要求
- **网络连通性**：确保KFS服务器与源/目标数据库服务器之间网络互通，特别是同步端口（默认KUFL端口3112）及RMI端口（默认11000）的防火墙策略已放行。
- **时区一致**：建议源端、目标端及KFS服务器时区保持一致，避免时间戳解析错误。

### 2.3 安装前检查清单
- [ ] 确认安装用户具备sudo权限或root权限。
- [ ] 确认磁盘空间充足，用于存放日志及临时数据。
- [ ] 确认源/目标数据库已开启归档日志或Binlog，并创建专用同步账号（具备SELECT及归档读取权限）。

## 3. 安装部署

### 3.1 部署模式选择
KFS支持两种部署方式：
- **集中部署**：KFS组件与数据库部署在同一台机器上。适用于测试环境或资源受限场景。
- **分离部署**：KFS组件与数据库分离部署。适用于生产环境，避免同步进程占用数据库服务器资源。

### 3.2 解压安装包与组件识别
手动部署包通常包含以下四个核心组件的tar.gz文件：
- `manager.tar.gz`：服务中心，负责元数据管理与服务调度。
- `console.tar.gz`：管控平台，提供可视化监控看板、拓扑查看及同步状态监控。
- `compare.tar.gz`：比对服务，用于数据一致性校验与修复。
- `replicator.tar.gz`：同步程序，核心引擎，负责日志解析与数据投递。

### 3.3 服务中心 (Manager) 部署步骤
1. 解压安装包至指定目录：
```bash
tar -zxvf KingbaseFlySync-xxx-manager.tar.gz -C /opt/kfs/install
```
2. 在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
3. 执行校验命令，确保配置语法正确：
```bash
cd /opt/kfs/install
fspm validate
```
**预期结果**：命令执行无报错，输出校验通过信息。

### 3.4 管控平台 (Console) 部署步骤
1. 解压管控平台包：
```bash
tar -zxvf KingbaseFlySync-xxx-console.tar.gz -C /opt/kfs/install
```
2. 复制 `license.dat` 到安装目录：
```bash
cp license.dat /opt/kfs/install/
```

### 3.5 同步程序 (Replicator) 部署步骤
1. 解压同步程序包：
```bash
tar -zxvf KingbaseFlySync-xxx-replicator.tar.gz -C /opt/kfs/install
```
2. 安装并启动服务：
```bash
fspm install
replicator start
```

### 3.6 验证：服务进程状态检查
执行以下命令检查服务状态：
```bash
fsrepctl services
```
**预期结果**：
- 看到 `state: ONLINE` 表示服务正常。
- 若状态为 `OFFLINE` 或 `ERROR`，需查看 `fsrepsvc.log` 或 `replicator-user.log` 排查原因。
- 也可使用 `fsrepctl -service <服务名> status` 查看特定服务状态。

## 4. 配置步骤

### 4.1 全局参数配置基础
在 `flysync.ini` 的 `[defaults]` 段中配置基础信息：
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
**注意**：`repl_ha_local_cluster_*` 配置目标端集群，`repl_ha_master_cluster_*` 配置源端集群，两者不得混列。

### 4.2 指定同步范围：从全量解析到精确匹配
KFS默认解析所有表对象的DML语句。若需指定同步范围，需配置 `property=replicator.filter.replicate.do`。
例如，仅同步 `flysync` 库下的所有表：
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
```
**预期结果**：同步链路仅捕获并传输 `flysync` 库下的数据变更。

### 4.3 高级参数配置（企业版功能）
企业版支持对节点设置高级参数，包括刷新列表、查询、上线/下线、重置、在线变更同步范围、断点启动、变更修改服务、配置源/目标端高级参数、重试上线、跳过错误、忽略故障等。

### 4.4 验证：配置生效性检查
修改配置后，需重启同步服务使配置生效：
```bash
replicator restart
```
执行 `fsrepctl services` 确认服务重新上线。

## 5. 验证测试

### 5.1 可视化管控平台登录与拓扑查看
登录管控平台（默认端口需根据实际配置，通常涉及8089等端口），查看监控看板。
**预期结果**：
- 拓扑图中源端与目标端节点显示为绿色在线状态。
- 同步状态显示为 `ONLINE`。

### 5.2 同步链路连通性测试
在源端执行简单的DML操作（如INSERT/UPDATE），观察目标端数据是否实时同步。
**预期结果**：目标端数据与源端保持一致，延迟极低。

### 5.3 数据一致性比对与修复机制验证
KFS支持断点续传与数据一致性比对。若发生网络中断，恢复后应自动从断点继续同步。
**验证方法**：
1. 停止同步服务。
2. 在源端插入测试数据。
3. 启动同步服务，观察是否自动恢复并同步新数据。
4. 使用比对服务检查两端数据一致性，若有差异，使用修复功能进行修复。

## 6. 常见问题

### Q：服务启动失败常见原因？
A：检查 `flysync.ini` 配置是否正确，特别是 `install-directory` 路径及端口是否被占用。查看 `fsrepsvc.log` 获取详细报错信息。

### Q：同步链路中断后的断点续传？
A：KFS支持断点续传。链路恢复后，同步程序会自动从上次提交的序列号（Seqno）继续同步，无需全量重新同步。

### Q：如何查看实时同步速率与进度？
A：登录管控平台，在监控看板中查看“同步状态及速率进度信息”。或通过 `fsrepctl services` 查看 `appliedLastSeqno` 的增长情况。

### Q：配置错误导致的同步跳过或报错处理？
A：企业版支持“跳过错误”和“忽略故障”功能。在管控平台或命令行中配置跳过特定错误，但需谨慎使用，可能导致数据不一致。

### Q：异构源/目标端连接超时排查？
A：检查网络防火墙是否放行KUFL端口（默认3112）及RMI端口（默认11000）。确认源/目标数据库的监听地址配置正确，允许KFS服务器IP连接。

## 7. 最佳实践

### 7.1 生产环境部署架构建议
建议采用 **分离部署** 模式，将KFS组件部署在独立服务器上，避免同步进程占用数据库CPU和IO资源。对于高可用场景，建议配置HA集群，至少2台机器加1个虚拟节点，确保 **节点故障重启可自动恢复同步**。

### 7.2 同步范围优化与性能考量
默认解析所有DML性能开销较大。建议通过 `property=replicator.filter.replicate.do` 精确指定需要同步的库或表，减少无效日志解析，提升同步效率。

### 7.3 监控看板的关键指标关注点
重点关注管控平台上的 **同步状态（State）**、**延迟（Latency）** 及 **已应用序列号（Applied Last Seqno）**。若 `state` 变为 `ERROR`，需立即查看日志并介入处理，防止数据积压或丢失。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
