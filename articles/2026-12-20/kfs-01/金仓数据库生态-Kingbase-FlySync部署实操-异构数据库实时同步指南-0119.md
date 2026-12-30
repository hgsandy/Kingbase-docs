# 金仓数据库生态｜Kingbase FlySync部署实操：异构数据库实时同步指南

本文旨在为DBA和运维工程师提供一套可落地的 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 部署与配置指南。KFS是一款独立于数据库运行的数据同步软件，基于物理日志解析技术，支持异构数据源间的实时增量同步、断点续传及数据一致性校验。通过本文，您将掌握从环境准备、服务安装、链路配置到验证测试的全流程操作，确保数据在源端与目标端之间高效、安全流转。

## 1. 操作目标

### 1.1 适用场景与环境

KFS主要面向同城/异地容灾、数据库平滑升级替换、数据集中共享与分发、数据分析平台建设、应用上云迁移及数据库负载均衡等场景。其核心目标是实现异构数据平台间的数据实时同步，对标业界主流OGG等工具，具备更低的资源占用和更高的兼容性。

<strong>适用环境</strong>：
- <strong>操作系统</strong>：支持Linux和Windows平台。
- <strong>硬件架构</strong>：支持X86及国产龙芯、飞腾、鲲鹏等CPU架构。
- <strong>部署模式</strong>：支持集中部署（KFS与数据库同机）和分离部署（KFS与数据库异机）。

> 💡 <strong>建议</strong>：在生产环境中，建议采用分离部署模式，将KFS服务与源/目标数据库物理隔离，以避免同步进程对源库业务性能产生干扰。

## 2. 环境准备

### 2.1 系统架构与依赖要求

KFS主要由服务中心、管控平台、比对服务和同步程序四大组件构成。在部署前，需确保目标服务器满足基本的系统资源要求。建议预装稳定的JDK环境以支持Java组件运行。

<strong>组件功能简述</strong>：
- <strong>服务中心</strong>：负责集群管理、任务调度及元数据存储。
- <strong>管控平台</strong>：提供统一的可视化Web界面，用于监控同步状态、配置任务。
- <strong>比对服务</strong>：负责数据一致性校验与修复。
- <strong>同步程序</strong>：核心引擎，负责物理日志解析与数据抽取/投递。

### 2.2 前置检查清单

在开始安装前，请执行以下检查：
1. <strong>网络连通性</strong>：确保KFS服务器与源/目标数据库服务器之间网络互通，特别是同步端口（如KUFL端口、RMI端口）及数据库业务端口。
2. <strong>权限配置</strong>：确保安装用户拥有对安装目录的读写权限。
3. <strong>数据库账号</strong>：在源端和目标端创建专用的同步账号，授予必要的读取权限（如源端需具备读取Redo/Archive日志权限，目标端需具备DDL/DML执行权限）。
4. <strong>磁盘空间</strong>：预留足够的磁盘空间用于存放同步日志、临时文件及断点续传状态文件。

## 3. 安装部署

### 3.1 服务端组件安装

KFS的安装过程相对标准化，主要涉及解压安装包、初始化配置及安装服务。请遵循以下步骤进行操作：

1. <strong>解压安装包</strong>：
   将KFS安装包上传至服务器，并在安装用户（如`kfs`）的 `$HOME` 目录下解压。
   ```bash
   # 示例：解压到当前目录
   tar -zxvf KingbaseFlySync.tar.gz
   ```

2. <strong>编写配置文件</strong>：
   在安装目录下创建或编辑 `flysync.ini` 配置文件。该文件是KFS的核心配置，需定义安装路径、端口、HA集群信息及源/目标库连接信息。
   ```ini
   [defaults]
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   # 其他HA及基础配置...
   ```
   ⚠️ <strong>警告</strong>：请勿随意修改 `install-directory`，否则可能导致服务启动失败或路径错误。

3. <strong>验证配置</strong>：
   使用 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。此命令不带额外参数，仅校验当前目录下的配置文件。
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：若配置无误，应返回“Validation successful”或类似成功提示；若有误，请根据报错信息修正配置。

4. <strong>执行安装</strong>：
   运行 `fspm install` 命令，将配置写入系统环境并初始化服务脚本。
   ```bash
   fspm install
   ```

5. <strong>部署License</strong>：
   将授权文件 `license.dat` 复制到安装目录下的指定位置（通常为 `install-directory` 或 `conf` 目录）。
   ```bash
   cp license.dat /opt/kfs/install/
   ```

### 3.2 服务启动与状态检查

安装完成后，启动同步服务并检查状态。

1. <strong>启动服务</strong>：
   使用 `replicator start` 命令启动同步服务。
   ```bash
   replicator start
   ```

2. <strong>检查状态</strong>：
   使用 `fsrepctl` 工具查看服务状态。
   ```bash
   fsrepctl services
   # 或查看特定服务状态
   fsrepctl -service <服务名> status
   ```
   <strong>预期结果</strong>：
   - 服务状态应显示为 `state: ONLINE`。
   - 若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `failure_record_file.log` 获取详细错误信息。

> 💡 <strong>建议</strong>：在生产环境中，建议配置 `fsrepctl wait -state ONLINE -limit <秒>` 命令，在自动化脚本中等待服务完全就绪后再执行后续任务，避免启动竞态条件。

## 4. 配置步骤

### 4.1 元数据与连接配置

KFS支持丰富的异构数据源，包括多种主流关系型数据库、开源数据库、云数据库及消息队列。配置的核心在于 `flysync.ini` 中的源端与目标端定义。

<strong>源端配置示例（MySQL）</strong>：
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
```

<strong>目标端配置示例（KingbaseES）</strong>：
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

<strong>关键参数说明</strong>：
- `datasource-type`：指定数据源类型。
- `replication-host/port/user/password`：数据库连接信息。
- `kufl-port`：KFS内部通信端口，需确保防火墙放行。

### 4.2 同步任务与拓扑配置

KFS支持一对一、一对多、多对一、级联等多种同步拓扑结构。通过 `property` 参数控制同步范围和过滤规则。

1. <strong>定义同步对象</strong>：
   使用 `property=replicator.filter.replicate.do` 指定需要同步的表或库。
   ```ini
   property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
   ```
   > 💡 <strong>建议</strong>：在生产环境中，建议明确指定需要同步的对象，避免使用 `*` 全量同步，以减少网络开销和目标库压力。

2. <strong>配置HA集群（可选）</strong>：
   若需高可用，需在 `[defaults]` 中配置HA相关参数，并在 `config.properties` 中定义集群节点。
   ```ini
   [defaults]
   repl_ha_cluster_mode=true
   repl_ha_local_cluster_group_id=kfsha_target
   repl_ha_local_cluster_server_lists=DB_HOST:8081::100
   repl_ha_master_cluster_group_id=kfsha_source
   repl_ha_master_cluster_server_lists=DB_HOST:8081::100
   ```
   ⚠️ <strong>警告</strong>：HA配置中，源端和目标端的集群列表不得混列。目标端 `local_cluster` 仅包含目标集群成员，`master_cluster` 仅包含源集群成员。

3. <strong>配置一致性校验与修复</strong>：
   KFS支持数据一致性比对和修复。可在配置中开启自动校验功能，确保数据在传输过程中的完整性。

## 5. 验证测试

### 5.1 服务健康检查

部署完成后，首先验证服务本身的健康状态。

1. <strong>检查进程状态</strong>：
   ```bash
   fsrepctl services
   ```
   <strong>预期结果</strong>：所有核心服务状态为 `state: ONLINE`。

2. <strong>检查端口监听</strong>：
   使用 `netstat` 或 `ss` 命令检查关键端口是否监听。
   ```bash
   ss -tlnp | grep -E '11000|3112|8089|8090|8091'
   ```
   <strong>预期结果</strong>：
   - 11000/11001：RMI/JMX端口
   - 3112：KUFL端口
   - 8089：管控平台端口
   - 8090：服务中心端口
   - 8091：比对服务端口

### 5.2 同步链路连通性验证

1. <strong>启动同步任务</strong>：
   通过管控平台Web界面或命令行启动同步任务。

2. <strong>监控同步状态</strong>：
   观察 `fsrepsvc.log` 日志，确认是否有数据抽取和投递记录。
   ```bash
   tail -f fsrepsvc.log
   ```
   <strong>预期结果</strong>：
   - 看到 `appliedLastSeqno` 持续增长。
   - `appliedLatency`（延迟）保持在较低水平（企业版支持最小延迟50ms）。
   - 无大量报错信息。

3. <strong>数据一致性校验</strong>：
   使用比对服务对源端和目标端数据进行抽样或全量比对。
   ```bash
   # 通过管控平台触发比对任务
   ```
   <strong>预期结果</strong>：比对结果显示数据一致，或差异数据可被自动修复。

> 💡 <strong>建议</strong>：在首次全量同步后，建议进行一次全量数据比对，确认数据完整性后再开启增量同步。

## 6. 常见问题

### 6.1 服务无法启动排查

<strong>Q: 启动KFS服务时报错“Configuration file invalid”？</strong>
<strong>A:</strong> 请检查 `flysync.ini` 语法是否正确，特别是 `[defaults]` 段是否缺失。运行 `fspm validate` 可快速定位配置错误。

<strong>Q: 服务启动后状态为OFFLINE？</strong>
<strong>A:</strong> 检查 `fsrepsvc.log` 和 `failure_record_file.log`。常见原因包括：License文件缺失或过期、数据库连接失败、端口被占用。

### 6.2 同步延迟或断点续传问题

<strong>Q: 同步过程中出现网络中断，KFS是否支持断点续传？</strong>
<strong>A:</strong> 是的，KFS支持断点续传。网络恢复后，同步进程会自动从断点处继续传输，无需重新全量同步。

<strong>Q: 同步延迟较高，如何排查？</strong>
<strong>A:</strong> 检查以下几点：
1. 源端数据库CPU占用率是否过高（KFS对源系统CPU占用率通常控制在5%以内）。
2. 网络带宽是否充足。
3. 目标端写入性能是否成为瓶颈。
4. 检查 `appliedLatency` 指标，若延迟持续增长，需检查目标端锁等待情况。

## 7. 最佳实践

### 7.1 性能与稳定性优化建议

1. <strong>资源预留</strong>：
   KFS单个数据源日增归档量极限可达5TB，同步进程对源系统CPU占用率在5%以内。在生产环境中，建议为KFS分配独立的CPU和内存资源，避免与业务数据库争抢资源。

2. <strong>拓扑选择</strong>：
   根据业务需求选择合适的同步拓扑。对于高可用场景，建议采用主备模式；对于数据分发场景，可采用一对多模式。

3. <strong>监控告警</strong>：
   利用管控平台的监控功能，对同步延迟、吞吐量、错误率等关键指标设置告警阈值。建议监控 `appliedLatency` 和 `appliedLastSeqno` 变化。

4. <strong>定期校验</strong>：
   虽然KFS支持实时一致性保障，但建议定期（如每周）执行一次全量数据比对，确保数据长期一致性。

5. <strong>HA配置</strong>：
   若部署HA集群，确保集群节点数量满足半数以上在线才能选主。虚拟节点仅参与仲裁，不承载同步任务。

> 💡 <strong>建议</strong>：在生产环境中，建议启用KFS的事务级数据完整性保障功能，确保数据在同步过程中不丢失、不重复。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
