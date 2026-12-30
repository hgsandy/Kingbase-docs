# 金仓数据库生态｜Kingbase FlySync高可用部署与同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/512e9647-371c-44c9-8fca-b38f5cd57c19.webp)

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，旨在提供一份<strong>“跟着做就能跑通”</strong>的[高可用（HA）部署指南](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/haoverview/haoverview-05)。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专为[异构数据源间的实时增量同步](https://www.kingbase.com.cn/product/details_552_584.html)、容灾场景及平滑迁移设计。通过本指南，您将掌握HA集群的组件构成、端口规划、关键配置参数及链路验证方法，快速建立稳定的异构数据同步环境。

## 1. 操作目标

本操作的核心目标是构建一个具备高可用能力的KFS同步集群。KFS支持基于集群节点的高可用部署，通过配置`IP:PORT::PRIORITY`格式实现主备切换与负载均衡。部署成功的关键在于正确安装HA模块、配置统一的管控平台端口及节点通信端口，并通过过滤规则验证同步链路。

<strong>适用环境</strong>：
- 源端：多种主流关系型数据库、开源数据库、云数据库及消息队列。
- 目标端：多种主流关系型数据库、开源数据库、云数据库及消息队列。
- 操作系统：Linux环境（以通用Linux发行版为例）。
- 网络：节点间需互通，管控平台与服务中心端口需对运维终端开放。

## 2. 环境准备

### 2.1 系统与环境要求

在开始部署前，请确保目标服务器满足以下基础条件。虽然具体性能指标因场景而异，但建议预留足够的CPU和内存资源以应对增量日志解析压力。

- <strong>磁盘空间</strong>：安装目录及数据路径需预留至少10GB空间，日志路径建议单独挂载大空间磁盘。
- <strong>网络连通性</strong>：确保源数据库、目标数据库及KFS各节点间网络互通。
- <strong>用户权限</strong>：使用具有sudo权限的非root用户（如`kfsuser`）进行安装，避免权限冲突。

### 2.2 前置检查清单

- [ ] 确认源端和目标端数据库版本在支持列表中。
- [ ] 确认防火墙已开放管控平台（默认8089）、服务中心（默认8090）及比对服务（默认8091）端口。
- [ ] 准备License文件（license.dat）。
- [ ] 规划好HA集群节点IP及优先级。

## 3. 安装部署（HA模式）

### 3.1 软件包解压与目录规划

1. 将KFS安装包上传至目标服务器。
2. 解压安装包。假设安装包为`KingbaseFlySync-V002R002Bxxxx-ha.tar.gz`。

```bash
# 切换到安装用户
su - kfsuser

# 解压安装包
tar -zxvf KingbaseFlySync-V002R002Bxxxx-ha.tar.gz
cd KingbaseFlySync
```

3. 在安装用户 `$HOME` 目录下创建并编辑 `flysync.ini` 配置文件。

⚠️ <strong>警告</strong>：配置文件路径错误将导致服务无法启动。请确保 `flysync.ini` 位于 `$HOME` 目录下，且格式正确。

### 3.2 服务组件启动

1. 使用 `fspm` 工具校验配置。

```bash
# 校验配置，不带任何参数
fspm validate
```

预期结果：校验通过，无报错信息。

2. 执行安装。

```bash
# 执行安装，更新profile-script
fspm install
```

3. 复制License文件到安装目录。

```bash
# 假设安装目录为 /opt/kfs/install
cp license.dat /opt/kfs/install/
```

4. 启动Replicator服务。

```bash
replicator start
```

5. 验证服务状态。

```bash
# 查看服务状态
fsrepctl services
```

预期结果：看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log`。

## 4. 配置步骤

### 4.1 高可用集群配置（HA）

KFS HA部署至少需要2台机器加1个可ping通的虚拟节点。虚拟节点只参与仲裁，不承载同步。

编辑 `$HOME/flysync.ini`，配置HA相关参数。注意区分源端集群（master）和目标端集群（local）。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

在HA包的 `conf` 目录下创建 `config.properties`，仅包含以下四个键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>关键点</strong>：
- `nodeId` / `nodeLists` / `groupId` / `dataPath` 只出现在 `config.properties`。
- `flysync.ini` 的HA键是 `repl_ha_local_cluster_*` 与 `repl_ha_master_cluster_*`，两边不得互换。
- 端口8081为示例端口，实际部署中可根据需要自定义，但需确保集群内一致。

### 4.2 同步源与目标定义

在 `flysync.ini` 中定义源端（Master）和目标端（Slave）的具体连接信息。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
- 恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`，手册中的其他数值仅为示例。

## 5. 验证测试

### 5.1 HA状态验证

启动服务后，需确认HA集群状态正常。

```bash
# 等待服务进入ONLINE状态，最多等待60秒
fsrepctl wait -state ONLINE -limit 60
```

执行后应看到服务状态为 `state: ONLINE`。若未在规定时间内上线，请检查 `failure_record_file.log` 中的错误信息。

### 5.2 数据同步链路验证

1. 在源端数据库插入测试数据。
2. 在目标端数据库查询对应表。

预期结果：目标端能实时看到源端的插入数据。同时，通过 `fsrepctl services` 观察 `appliedLastSeqno` 增长，`appliedLatency` 保持在较低水平，表明同步链路正常。

## 6. 常见问题

### Q：KFS HA部署中，节点通信端口8081是否可自定义？
A：可以。8081为示例端口，实际部署中可根据网络规划自定义，但需确保集群内所有节点配置一致，且防火墙已开放相应端口。

### Q：如何确认KFS已成功识别源端和目的端数据库？
A：启动Replicator服务后，检查日志文件 `fsrepsvc.log`。若看到连接成功及日志解析开始的日志，说明识别成功。也可通过 `fsrepctl services` 查看状态是否为 `ONLINE`。

### Q：同步任务中`property=replicator.filter.replicate.do`的具体语法格式是什么？
A：格式为 `property=replicator.filter.replicate.do=<数据库名>.<表名>`。例如 `flysync.*` 表示同步 `flysync` 库下的所有表。若需同步多库，可配置多个 `property` 行。
svc-extractor-filters=replicate

### Q：当主节点宕机时，KFS HA如何自动切换？需要人工干预吗？
A：KFS HA基于多数派机制。当未达到半数节点在线时，不会进行选主切换。若主节点宕机且剩余节点满足多数派，系统将自动选举新主，无需人工干预。虚拟节点仅参与仲裁，不承载同步，不影响切换。

### Q：KFS管控平台默认端口是多少？修改后如何生效？
A：管控平台默认端口为8089，服务中心默认端口为8090，比对服务默认端口为8091。修改端口需在 `flysync.ini` 或相关配置文件中调整，并重启服务生效。

## 7. 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议启用数据一致性比对和修复功能。KFS提供统一可视化管控平台，可实时监控同步延迟和数据一致性。对于关键业务，建议配置[断点续传](https://www.kingbase.com.cn/news/details_584_21972.html)，以防止网络抖动导致的全量重传，提升同步效率。

💡 <strong>建议</strong>：合理规划同步范围，避免同步全量表。通过 `property=replicator.filter.replicate.do` 精确控制需要同步的库和表，减少源端日志解析压力和目标端写入负载。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
