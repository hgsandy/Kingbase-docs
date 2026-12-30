# 金仓数据库生态｜Kingbase FlySync部署与HA升级实操指南

本文旨在为已采购电科金仓[异构数据同步软件](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)Kingbase FlySync（简称KFS）的DBA和运维工程师提供一套标准化的部署与高可用（HA）升级操作指南。通过本指南，读者可以掌握从解压安装、依赖配置到HA集群参数调整及状态验证的完整链路。

<strong>操作目标</strong>：完成KFS服务的安装部署，配置HA[高可用集群](https://docs.kingbase.com.cn/cn/KES-V9R1C10/availability/haoverview/haoverview-05)参数，并通过状态检查确保同步服务在线。
<strong>适用环境</strong>：Linux操作系统，已安装JDK 8或以上版本，具备root或具备sudo权限的安装用户。

## 1. 操作目标

### 1.1 适用场景与环境要求
KFS作为独立于数据库运行的数据同步软件，其部署环境需满足基本的系统资源要求。在标准命令行形态下，建议部署节点具备至少 <strong>2核CPU与4GB内存</strong> 的基础配置，以支撑同步服务的稳定运行。对于HA集群场景，需确保各节点间网络互通，且时钟同步误差在允许范围内。

### 1.2 升级前准备与备份策略
在进行任何版本升级或HA配置变更前，<strong>必须对现有配置文件进行备份</strong>。建议将当前的 `flysync.ini` 及 `config.properties` 文件复制至独立备份目录。虽然KFS支持增量同步与断点续传，但配置文件的错误修改可能导致集群脑裂或服务无法启动。

⚠️ <strong>警告</strong>：备份操作需谨慎，确保备份文件可读且未被误删。若升级失败，需通过恢复备份文件并重启服务进行回滚。

## 2. 环境准备与前置检查

### 2.1 系统依赖与JDK环境确认
KFS依赖Java运行环境。请在安装前执行 `java -version` 确认JDK版本符合要求。若环境为全新安装，需确保 `tar`、`unzip` 等基础解压工具可用。

### 2.2 关键组件检查（JDBC驱动、License文件）
KFS连接源端或目标端多种主流数据库及数据源需要相应的JDBC驱动。请检查 `flysync-replicator/lib` 目录下是否包含对应的驱动jar包（如 `kingbase8-8.6.0.jar` 或 MySQL/Oracle 驱动）。此外，<strong>License文件（license.dat）是服务启动的必要条件</strong>，请确保文件路径正确且未被损坏。

## 3. 部署与升级实操步骤

### 3.1 解压同步服务文件
获取KFS安装包（通常为 `.tar.gz` 或 `.zip` 格式）。建议使用与源端一致的C4版本或官方推荐版本进行解压。
```bash
# 示例：解压安装包至指定目录
tar -zxvf kingbase_flysync_v002r002b20240526.tar.gz -C /opt/kfs/
```
预期结果：`/opt/kfs/` 目录下生成 `flysync-replicator` 等子目录。

### 3.2 配置环境变量与依赖拷贝
进入安装目录，将JDBC驱动拷贝至 `flysync-replicator/lib` 目录。同时，需配置 `flysync.ini` 文件。在 `[defaults]` 段中，需指定 `install-directory`、`profile-script` 以及RMI端口（默认11000）。

```bash
# 拷贝驱动示例
cp /path/to/kingbase8-8.6.0.jar /opt/kfs/flysync-replicator/lib/
```

### 3.3 启动同步服务
配置完成后，执行 `fspm validate` 校验配置文件的语法正确性（该命令整行执行，不带额外参数）。校验通过后，执行 `fspm install` 安装服务。最后，将 `license.dat` 复制到安装目录，并启动服务。

```bash
# 校验配置
fspm validate

# 安装服务
fspm install

# 启动服务
replicator start
```
预期结果：服务进程启动，无报错输出。

## 4. HA高可用配置详解

### 4.1 关键配置文件 `config.properties` 修改
HA部署的核心在于 `config.properties` 文件的正确配置。该文件位于HA包的 `conf` 目录下。需重点配置以下四个键：
- `dataPath`：数据路径，通常为 `../data`。
- `groupId`：集群组ID，如 `kfsha_target`。
- `nodeId`：当前节点ID，格式为 `IP:Port::NodeNum`，如 `DB_HOST:8081::100`。
- `nodeLists`：集群所有节点列表，逗号分隔。

⚠️ <strong>警告</strong>：`nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_*` 参数保持逻辑一致，但键名不同。源端集群与目标端集群的节点列表不得混列。

### 4.2 执行配置更新命令
修改 `config.properties` 后，需执行更新命令使配置生效。
```bash
# 执行更新命令
./fspm update
```
预期结果：命令执行后无报错，配置被加载至运行环境。

### 4.3 端口规划与冲突规避
KFS涉及多个端口，需提前规划避免冲突：
- <strong>管控平台</strong>：默认HTTP端口 <strong>8089</strong>。
- <strong>服务中心</strong>：默认端口 <strong>8090</strong>。
- <strong>比对服务</strong>：默认端口 <strong>8091</strong>。
- <strong>RMI/JMX</strong>：默认端口 <strong>11000/11001</strong>。
- <strong>KUFL</strong>：默认端口 <strong>3112</strong>。

注意：HA配置示例中常出现 <strong>8081</strong> 端口，这通常是HA内部通信或仲裁的示例端口，<strong>非管控平台默认端口</strong>。若8081被占用，需调整 `config.properties` 中的端口并重启。

## 5. 验证测试与状态检查

### 5.1 服务状态验证命令
部署完成后，需验证服务是否在线。使用 `fsrepctl` 命令检查服务状态。
```bash
# 检查所有服务状态
fsrepctl services

# 或检查特定服务
fsrepctl -service replicator status
```
预期结果：输出中 `state` 字段显示为 <strong>ONLINE</strong>。若显示 `OFFLINE` 或 `ERROR`，则部署失败。

### 5.2 同步链路连通性测试
状态为 `ONLINE` 后，可通过查看日志确认同步链路是否连通。关键日志文件包括 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。观察 `appliedLastSeqno` 是否增长及 `appliedLatency` 是否正常。

## 6. 常见问题排查

### 6.1 服务启动失败或状态非online
<strong>Q：服务启动后状态显示为OFFLINE或ERROR，如何排查？</strong>
<strong>A：</strong> 首先检查 `fsrepsvc.log` 是否有报错。其次确认 `license.dat` 是否放置正确且未过期。最后检查 `flysync.ini` 中的 `replication-password` 等敏感信息是否配置正确。

### 6.2 HA节点通信超时或配置未生效
<strong>Q：HA集群中节点无法加入集群，或配置未生效？</strong>
<strong>A：</strong> 检查 `config.properties` 中的 `nodeLists` 是否包含所有节点，且格式正确。确认各节点间网络互通，且防火墙放行了相关端口（如8081、11000等）。执行 `./fspm update` 后需重启服务。

### 6.3 端口冲突问题处理
<strong>Q：如果HA配置中使用的8081端口被占用，应如何调整？</strong>
<strong>A：</strong> 修改 `config.properties` 和 `flysync.ini` 中涉及8081的端口配置，替换为可用端口。修改后执行 `./fspm update` 并重启服务。

## 7. 最佳实践建议

### 7.1 升级过程中的业务连续性保障
在升级KFS时，<strong>建议先在非生产环境进行完整演练</strong>。由于KFS支持增量同步与断点续传，升级期间若配置正确，业务数据不会丢失。但为避免配置错误导致的服务中断，务必在升级前备份配置文件，并规划好回滚时间点。

### 7.2 配置文件的版本管理建议
KFS的配置参数较多，且HA配置涉及多个节点。建议将 `flysync.ini` 和 `config.properties` 纳入版本控制系统（如Git）。每次修改配置前，提交变更说明。这有助于在升级失败或配置漂移时快速定位问题并恢复。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
