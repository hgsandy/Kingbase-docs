# 金仓数据库生态｜Kingbase FlySync异构数据源实时同步部署实操指南

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，提供从环境准备到链路验证的完整部署指南。KFS是独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专为同城/异地灾备、平滑迁移及数据共享场景设计。通过基于物理日志解析技术（如MySQL redolog、Oracle Logminer），KFS可实现异构数据源间任意方向的实时、增量数据同步，并具备断点续传、数据一致性保障及可视化监控能力。

## 1. 操作目标

本指南旨在帮助运维人员快速完成KFS的部署与配置，实现源端数据库到目标端数据库的端到端实时同步。操作目标包括：
- 完成KFS在Linux或Windows平台上的安装与基础配置。
- 正确配置源端与目标端的连接信息及同步任务参数。
- 验证同步链路连通性，确认实时同步延迟在预期范围内（企业版最小延迟可达50ms）。

## 2. 环境准备

在开始部署前，请确保满足以下环境与前置条件。

### 2.1 系统要求与依赖
KFS支持Linux和Windows平台。请确保操作系统版本符合安装包要求，并预留足够的磁盘空间用于安装目录、日志文件及KUFL（加密跟踪文件）传输缓冲。

### 2.2 前置检查清单
1. <strong>网络端口</strong>：确保以下端口未被占用：
   - RMI/JMX端口：默认11000/11001
   - KUFL端口：默认3112
   - 管控平台端口：默认8089
   - 服务中心端口：默认8090
   - 比对服务端口：默认8091
   ⚠️ <strong>警告</strong>：请勿将8088端口误设为默认管控端口，官方依据中未将其列为默认值。
2. <strong>源端数据库配置</strong>：
   - <strong>MySQL</strong>：需开启binlog，并配置`server-id`。
   - <strong>Oracle</strong>：需开启归档模式，并配置Logminer解析权限。
   - 确保同步用户具备读取日志及查询基表的权限。
3. <strong>目标端数据库</strong>：确保目标库（如金仓数据库）已创建，且网络可达。

## 3. 安装部署

KFS支持分离部署和集中部署两种模式。分离部署适用于大多数常规异构同步场景，组件分布灵活；集中部署适用于Redo解析方式或ESV7兼容模式等特定场景。

### 3.1 安装步骤

1. <strong>解压安装包</strong>
   将安装包解压至指定目录。
   ```bash
   tar -zxvf flysync-install.tar.gz -C /opt/kfs/
   ```

2. <strong>编写配置文件</strong>
   在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。
   ⚠️ <strong>警告</strong>：配置文件路径错误会导致服务无法启动。

   ```ini
   [defaults]
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   # 其他默认配置...
   ```

3. <strong>校验配置</strong>
   使用 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。
   ```bash
   cd <安装包解压目录>/tools
   ./fspm validate
   ```
   <strong>预期结果</strong>：输出 `Validation passed` 或类似成功提示。

4. <strong>执行安装</strong>
   ```bash
   ./fspm install
   ```
   <strong>预期结果</strong>：安装程序将生成所需的目录结构及环境变量脚本。

5. <strong>部署License</strong>
   将 `license.dat` 文件复制到安装目录。
   ```bash
   cp license.dat /opt/kfs/install/
   ```

6. <strong>启动服务</strong>
   ```bash
   ./replicator start
   ```

7. <strong>验证服务状态</strong>
   使用 `fsrepctl` 检查服务状态。
   ```bash
   ./fsrepctl services
   ```
   <strong>预期结果</strong>：关键服务（如Extractor、Replicator）的 `state` 应显示为 `ONLINE`。

## 4. 配置步骤

配置的核心在于 `flysync.ini` 中的源端与目标端定义，以及同步过滤规则。

### 4.1 源端配置示例（MySQL Master）

在 `flysync.ini` 中定义源端为Master角色，配置日志解析参数。

```ini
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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 同步范围过滤：仅同步flysync库下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

### 4.2 目标端配置示例（金仓数据库 Slave）

定义目标端为Slave角色，指向源端集群。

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

### 4.3 高可用（HA）配置

若需部署HA集群，需在 `config.properties` 中配置节点信息，并确保 `flysync.ini` 中的HA参数一致。

```properties
# config.properties (位于HA包conf目录)
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：HA配置中，`nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_*` 参数保持逻辑一致，且源端与目标端集群节点不得混列。未达到半数节点在线时，HA不会进行选主切换。

## 5. 验证测试

部署完成后，需通过以下步骤验证同步链路的有效性。

### 5.1 组件健康检查
再次执行 `fsrepctl services`，确认所有组件状态为 `ONLINE`。
```bash
./fsrepctl -service replicator status
```
<strong>预期结果</strong>：输出中包含 `state: ONLINE`。

### 5.2 同步链路连通性
使用 `fsrepctl wait` 命令等待同步状态稳定。
```bash
./fsrepctl wait -state ONLINE -limit 60
```
<strong>预期结果</strong>：在60秒内返回成功，表明链路已打通。

### 5.3 实时同步效果验证
登录KFS管控平台（默认端口8089），查看监控指标：
- <strong>实时同步速度</strong>：确认数据吞吐正常。
- <strong>延迟时间</strong>：企业版环境下，延迟应尽可能接近 <strong>50ms</strong> 下限。
- <strong>同步成功率</strong>：应保持在100%。

同时，检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`，确认无报错信息。

## 6. 常见问题

### Q: KFS支持哪些具体的异构数据源组合？
A: KFS支持基于物理日志解析的异构同步，如MySQL到Oracle、Oracle到MySQL等。具体支持的数据库版本需参考官方兼容性矩阵，建议查阅最新官方文档获取详细版本列表。

### Q: 部署KFS时，分离部署和集中部署有什么区别？
A: 分离部署适用于大多数常规异构同步场景，组件分布更灵活；集中部署适用于Redo解析方式或ESV7兼容模式等特定场景。请根据源端数据库类型和解析方式选择。

### Q: 如果源端数据库发生主备切换，同步会中断吗？
A: KFS支持断点续传和故障自动恢复。在主备切换后，KFS会自动识别新的源端地址并继续从断点处同步，无需人工干预数据一致性，但需确认网络连接正常。

### Q: 同步过程中出现数据冲突或类型不匹配怎么办？
A: KFS支持配置冲突处理策略，如“忽略冲突”或“覆盖”。对于类型不匹配，需在配置阶段指定映射规则或进行预处理。具体配置需在同步任务参数中调整。

### Q: 监控指标不更新如何处理？
A: 检查管控平台与服务中心的网络连通性，确认 `license.dat` 是否有效，并查看 `fsrepsvc.log` 是否有连接超时或认证失败的报错。

## 7. 最佳实践

💡 <strong>建议</strong>：在生产环境中，建议采用分离部署模式，将管控平台、服务中心与同步节点部署在独立服务器上，以实现资源隔离，避免同步任务的高IO操作影响管理平台的稳定性。

💡 <strong>建议</strong>：对于关键业务场景，务必开启数据一致性比对服务。KFS支持在同步完成后进行数据校验，若发现不一致，可自动或手动触发修复，确保灾备数据的准确性。

💡 <strong>建议</strong>：定期监控KUFL文件的传输状态。若发现延迟激增，检查网络带宽及源端数据库的日志生成速度，必要时调整 `replicator.filter.replicate.do` 以缩小同步范围，提升实时性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
