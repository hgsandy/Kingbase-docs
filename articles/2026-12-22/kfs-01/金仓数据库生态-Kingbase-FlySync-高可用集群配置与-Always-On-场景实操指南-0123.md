# 金仓数据库生态｜Kingbase FlySync 高可用集群配置与 Always On 场景实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2897d368-d9a7-4389-a100-c04d2a990e52.webp)

本文旨在指导 DBA 和运维工程师在异构数据源（如 SQL Server Always On）场景下，完成 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 高可用（HA）集群的部署、配置与验证。通过本文，您将掌握如何通过配置文件启用集群模式、配置节点优先级，以及验证故障自动切换与断点续传能力，确保业务连续性。

<strong>适用环境</strong>：
- 操作系统：Linux（推荐 CentOS 7+ 或 Ubuntu 18.04+）
- 软件版本：KFS 标准版或企业版（具体版本以实际安装包为准）
- 前置条件：已安装 JDK 1.8 或更高版本，节点间网络互通，防火墙已开放必要端口。

## 1. 操作目标与适用场景

本指南的核心目标是构建一个具备<strong>故障自动切换</strong>和<strong>数据不丢失</strong>能力的 KFS 同步集群。

<strong>适用场景</strong>：
- 源端为高可用架构（如 SQL Server Always On、MySQL MHA 或多种主流关系型数据库集群），源端主备切换频繁。
- 目标端需要 KFS 集群自动感知源端变化，无需人工干预即可恢复同步。
- 对数据一致性要求极高，要求同步软件具备<strong>断点续传</strong>能力，避免全量重传。

<strong>核心能力</strong>：
KFS 支持 HA 部署，通过配置文件启用集群模式。在源端发生主备切换时，KFS 能够自动解析新的主节点，并基于断点继续同步，确保解析不丢数。

## 2. 环境准备与前置检查

在开始安装前，请确保满足以下环境与网络要求。

### 2.1 节点规划建议

KFS HA 集群至少需要 <strong>2 个物理节点</strong> 加上 <strong>1 个虚拟仲裁节点</strong>（可选，但推荐用于避免脑裂）。

- <strong>物理节点</strong>：承载同步服务，参与主节点选举。
- <strong>虚拟节点</strong>：仅参与仲裁，不承载同步任务。其 `nodeId` 端口应设置为 `-1`（格式如 `IP:-1::0`）。

<strong>注意</strong>：未达到半数节点在线时，HA 集群不会进行主节点切换。因此，<strong>最小推荐部署为 2 个物理节点</strong>。

### 2.2 网络与端口检查

请确保以下端口在集群节点间及管控节点间畅通：

- <strong>RMI/JMX 端口</strong>：默认 `11000`/`11001`（用于服务间通信）。
- <strong>KUFL 端口</strong>：默认 `3112`/`3113`（用于源端日志解析）。
- <strong>管控平台端口</strong>：默认 `8089`。
- <strong>服务中心端口</strong>：默认 `8090`。
- <strong>比对服务端口</strong>：默认 `8091`。

⚠️ <strong>警告</strong>：
部分文档或示例中可能使用 `8081` 作为 HA 通信端口，<strong>这仅为示例值，并非官方默认端口</strong>。实际部署中，请根据 `config.properties` 中的配置确认端口，避免与管控平台默认端口 `8089` 冲突。若使用自定义端口，请确保防火墙已开放。

## 3. 安装部署步骤

### 3.1 解压与初始化

1. 将 KFS 安装包上传至目标服务器。
2. 解压安装包：
   ```bash
   tar -zxvf KFS-<version>.tar.gz -C /opt/
   ```
3. 进入安装目录，创建配置文件 `flysync.ini`：
   ```bash
   cd /opt/kfs/install
   vi flysync.ini
   ```

### 3.2 配置 flysync.ini

在 `flysync.ini` 中，需配置 `[defaults]` 段以启用 HA 模式。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 启用 HA 集群模式
repl_ha_cluster_mode=true
# 目标端集群配置（示例）
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90,DB_HOST:-1::0
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置（示例）
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>关键参数说明</strong>：
- `repl_ha_cluster_mode=true`：必须设置为 `true` 以启用 HA。
- `repl_ha_local_cluster_server_lists`：列出<strong>目标端</strong>集群的所有成员。
- `repl_ha_master_cluster_server_lists`：列出<strong>源端</strong>集群的所有成员。
- <strong>禁止混列</strong>：源端和目的端的节点列表必须分开配置，不得将源端节点放入目标端列表中。

### 3.3 安装与启动

1. 校验配置：
   ```bash
   ./fspm validate
   ```
   <strong>预期结果</strong>：输出 `Validation passed` 或类似成功信息，无错误报告。

2. 安装服务：
   ```bash
   ./fspm install
   ```

3. 复制 License 文件：
   将 `license.dat` 复制到安装目录：
   ```bash
   cp license.dat /opt/kfs/install/
   ```

4. 启动同步服务：
   ```bash
   ./replicator start
   ```

## 4. 核心配置详解：config.properties

HA 集群的节点标识与组信息主要在 HA 包的 `conf/config.properties` 文件中配置。

### 4.1 启用 HA 与节点标识

```properties
dataPath=../data
groupId=kfsha_target
# 当前节点标识：IP:PORT::PRIORITY
# 端口 8081 为示例端口，实际请根据规划配置
nodeId=DB_HOST:8081::100
# 集群所有节点列表，必须与 flysync.ini 中的列表一致
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90,DB_HOST:-1::0
```

<strong>配置要点</strong>：
- <strong>groupId</strong>：集群唯一标识，同一集群内所有节点必须一致。
- <strong>nodeId</strong>：格式为 `IP:PORT::PRIORITY`。<strong>数字越大，优先级越高</strong>。
- <strong>nodeLists</strong>：必须包含集群中所有节点（包括虚拟节点）。<strong>注意</strong>：虚拟节点的端口应写为 `-1`，优先级为 `0`（如 `DB_HOST:-1::0`），它只参与选举仲裁，不承载同步任务。

⚠️ <strong>警告</strong>：
`flysync.ini` 中的 HA 键（`repl_ha_local_cluster_*` 和 `repl_ha_master_cluster_*`）与 `config.properties` 中的 `nodeLists` 必须保持<strong>成员集合完全一致</strong>。若一处配置 2 个节点，另一处配置 3 个，将导致集群状态异常。

### 4.2 源端适配：SQL Server Always On

当源端为 SQL Server Always On 时，KFS 需配置为异构主库模式。在 `flysync.ini` 的源端配置段中：

```ini
[sqlserver_master]
role=master
master=DB_HOST
members=DB_HOST
# 启用异构主库支持
enable-heterogeneous-master=true
# 指定解析的逻辑库
property=replicator.filter.replicate.do=YourDatabase.*
svc-extractor-filters=replicate
```

<strong>关键点</strong>：
- `enable-heterogeneous-master=true`：必须开启，以支持 Always On 组内的主备切换解析。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。同步范围由 `replicator.filter.replicate.do` 控制。

## 5. 验证测试

### 5.1 集群状态验证

启动服务后，检查集群状态是否在线。

```bash
./fsrepctl services
```

<strong>预期结果</strong>：
- 看到 `state: ONLINE`。
- 若状态为 `ERROR` 或 `OFFLINE`，请检查日志 `fsrepsvc.log` 和 `failure_record_file.log`。
- <strong>禁止使用</strong> `running`、`active` 或 `UP` 等非标准状态描述，KFS 仅使用 `ONLINE/OFFLINE/ERROR`。

### 5.2 故障切换模拟

1. 模拟源端主节点故障（如停止源端 SQL Server 主实例）。
2. 观察 KFS 日志，应看到自动重连至新的主节点。
3. 检查同步状态：
   ```bash
   ./fsrepctl status
   ```
   <strong>预期结果</strong>：
   - 状态恢复为 `state: ONLINE`。
   - `appliedLastSeqno` 持续增长，表明同步未中断。
   - `appliedLatency` 短暂升高后恢复正常。

### 5.3 断点续传验证

1. 在同步过程中，停止 KFS 服务。
2. 模拟源端产生新数据。
3. 重新启动 KFS 服务。
4. 检查日志 `replicator-user.log`。
   <strong>预期结果</strong>：
   - 日志中应包含从上次断点位置继续同步的记录，而非从头开始全量同步。
   - 数据一致性校验通过。

## 6. 常见问题 (FAQ)

### Q：KFS HA 集群最少需要几个节点？是否支持单节点 HA？
A：KFS HA 集群至少需要 <strong>2 个物理节点</strong> 以形成有效的选举机制。单节点无法实现高可用切换，因为无法达到半数节点在线的条件。建议部署 2 个物理节点 + 1 个虚拟仲裁节点。

### Q：nodeId 中的优先级数字越大代表优先级越高吗？
A：是的，<strong>数字越大，优先级越高</strong>。在选举中，优先级高的节点更有可能成为主节点。建议根据服务器性能规划优先级，性能强的节点设置更高优先级。

### Q：源端 SQL Server Always On 发生主备切换时，KFS 需要手动干预吗？
A：不需要。只要正确配置了 `enable-heterogeneous-master=true` 和正确的 `members` 列表，KFS 会自动解析新的主节点并恢复同步。

### Q：配置文件中使用的示例端口 8081 是否适用于所有版本？
A：`8081` 仅为示例端口，<strong>并非官方默认端口</strong>。KFS 管控平台默认端口为 `8089`，服务中心为 `8090`，比对服务为 `8091`。实际部署中，请根据 `config.properties` 和 `flysync.ini` 中的配置确认端口，并避免冲突。

### Q：如果 KFS 节点故障恢复后，如何确认数据是从断点继续同步的？
A：检查 `replicator-user.log` 日志，查找从断点位置（Sequence Number）继续同步的记录。同时监控 `appliedLastSeqno` 是否连续增长，而非重置为 0。

## 7. 最佳实践

💡 <strong>建议</strong>：
- <strong>优先级规划</strong>：将性能最强、网络最稳定的节点设置为最高优先级，确保其优先成为主节点。
- <strong>虚拟节点使用</strong>：强烈建议添加一个虚拟仲裁节点（端口 `-1`），以避免在 2 节点集群中因网络分区导致的脑裂问题。
- <strong>端口管理</strong>：严格区分示例端口与默认端口，避免在防火墙策略中混淆。
- <strong>日志监控</strong>：定期监控 `fsrepsvc.log` 和 `failure_record_file.log`，及时发现同步异常。

通过以上配置与验证，您可以构建一个稳定、高可用的 KFS 数据同步集群，有效应对源端 Always On 切换带来的挑战，确保业务数据的一致性与连续性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
