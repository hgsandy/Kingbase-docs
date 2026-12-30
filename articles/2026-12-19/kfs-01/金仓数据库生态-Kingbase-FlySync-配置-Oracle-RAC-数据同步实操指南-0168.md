# 金仓数据库生态｜Kingbase FlySync 配置 Oracle RAC 数据同步实操指南

本文旨在指导运维工程师在 Oracle RAC（包括 RAC OneNode）环境下，完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的安装、配置及验证。通过本指南，您将掌握如何正确配置 LogMiner 解析方式、设置必要的系统参数与用户权限，以及处理 HA 部署中的端口规划问题，确保异构数据同步链路的稳定运行。

## 环境准备与版本适配

在开始部署前，需确认源端 Oracle 数据库的版本及架构类型。KFS 企业版广泛支持 Oracle 10g、11g、12c 及 19c 版本，并兼容 RAC、DataGuard、Active DataGuard 等多种高可用架构。

<strong>关键版本要求</strong>：若您的环境使用 <strong>Oracle RAC OneNode</strong> 架构，必须确保 KFS 版本为 <strong>V1R6C4</strong> 或更高版本。低版本可能无法正确解析 RAC OneNode 的特定日志结构，导致同步中断。

请执行以下前置检查：
1. 确认 Oracle 实例版本符合上述范围。
2. 确认集群架构为标准 RAC 还是 RAC OneNode。
3. 检查 KFS 服务器到 Oracle RAC 各节点的网络连通性，确保所有 VIP（虚拟 IP）和 SCAN IP 均可访问。
4. 确认 KFS 安装包版本符合 RAC OneNode 的最低版本要求。

## 安装部署流程

KFS 的安装基于命令行工具 `fspm`。请确保以具备 sudo 权限的用户执行以下操作。

### 步骤 1：基础安装与校验

1. 解压 KFS 安装包至目标目录。
2. 在安装用户 `$HOME` 目录下创建或编辑 `flysync.ini` 配置文件。
3. 执行完整性校验：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：命令执行无报错，提示配置文件语法正确。

4. 执行安装：
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：KFS 服务组件安装至 `install-directory` 指定的路径。

5. 复制 `license.dat` 文件至安装目录。
6. 启动同步服务：
   ```bash
   replicator start
   ```
7. 验证服务状态：
   ```bash
   fsrepctl services
   ```
   <strong>预期结果</strong>：看到 `state: ONLINE`，表示服务已正常启动。

### 步骤 2：HA 高可用部署配置（可选）

若需部署高可用集群，需配置 `config.properties` 及 `flysync.ini` 中的 HA 参数。

⚠️ <strong>警告</strong>：HA 配置涉及集群节点通信，错误配置可能导致脑裂或同步中断。

在 `config.properties` 中配置节点信息：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

在 `flysync.ini` 中配置 HA 集群列表：
```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>注意</strong>：示例中的 `8081` 仅为 HA 通信端口示例值，非全局默认端口。请确保该端口未被其他服务占用。管控平台默认端口为 8089，服务中心为 8090，比对服务为 8091。

<strong>预期结果</strong>：HA 集群节点间心跳检测通过，主节点选举正常。

## 源端 Oracle 配置

KFS 通过 LogMiner 技术解析 Oracle 归档日志和在线重做日志。为确保解析正确，需在 Oracle 端进行以下配置。

### 步骤 1：创建同步用户并授权

创建专用同步用户（如 `FLYSYNC`），并赋予 LogMiner 相关权限。

```sql
CREATE USER flysync IDENTIFIED BY <password>;
GRANT CONNECT, RESOURCE TO flysync;
GRANT SELECT ANY TABLE TO flysync;
GRANT SELECT ANY TRANSACTION TO flysync;
-- 根据具体版本要求，可能还需授予 DBMS_LOGMNR 等包权限
```

<strong>预期结果</strong>：用户创建成功，且具备读取数据字典和日志的权限。

### 步骤 2：设置系统参数

KFS 对日期格式有特定要求，需确保 Oracle 会话的 `NLS_DATE_FORMAT` 兼容 KFS 解析逻辑。

```sql
ALTER SYSTEM SET NLS_DATE_FORMAT = 'YYYY-MM-DD HH24:MI:SS' SCOPE=BOTH;
-- 或在会话级别设置
ALTER SESSION SET NLS_DATE_FORMAT = 'YYYY-MM-DD HH24:MI:SS';
```

⚠️ <strong>警告</strong>：修改 `NLS_DATE_FORMAT` 可能影响依赖该格式的业务应用。建议在 KFS 连接的专用会话中设置，或通过 KFS 配置项指定解析格式，避免全局修改。

<strong>预期结果</strong>：Oracle 会话能够正确识别 KFS 所需的日期格式，避免解析乱码或错误。

## KFS 数据源与同步配置

在 KFS 端配置数据源，指向 Oracle RAC 的 VIP 或 SCAN IP，并选择 LogMiner 解析方式。

### 步骤 1：配置数据源

在 `flysync.ini` 或管理控制台添加 Oracle 数据源。

```ini
[oracle_rac_source]
role=master
master=DB_HOST  # RAC 节点1 IP
members=DB_HOST,DB_HOST
kufl-port=3112
replication-host=DB_HOST  # 使用 SCAN IP 或 VIP
replication-port=1521
replication-user=flysync
replication-password=<password>
datasource-type=oracle
enable-heterogeneous-master=true
```

<strong>关键点</strong>：
- `replication-host` 应指向 RAC 的 SCAN IP 或 VIP，以实现故障自动切换。
- `kufl-port` 默认值为 <strong>3112</strong>，可自定义。
- `rmi-port` 默认值为 <strong>11000</strong>，用于内部通信。

### 步骤 2：配置同步过滤

指定需要同步的数据库对象。

```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

<strong>预期结果</strong>：KFS 能够识别并捕获指定 schema 下的数据变更。

## 验证测试

配置完成后，需进行多维度验证，确保同步链路在 RAC 环境下稳定运行。

### 1. 连接性验证

通过 KFS 控制台或命令行测试数据源连接。

```bash
fsrepctl test-connection -source oracle_rac_source
```
<strong>预期结果</strong>：返回连接成功，无认证或网络错误。

### 2. 同步链路验证

1. 在源端 Oracle 执行 DML 操作（INSERT/UPDATE/DELETE）。
   ```sql
   INSERT INTO flysync.test_table VALUES (1, 'test');
   COMMIT;
   ```
2. 观察 KFS 日志 `fsrepsvc.log` 或 `replicator-user.log`。
   <strong>预期结果</strong>：日志中出现捕获日志记录，`appliedLastSeqno` 持续增长。
3. 检查目标端数据。
   <strong>预期结果</strong>：目标端数据与源端一致，同步延迟在可接受范围内。

### 3. RAC 故障切换验证（高阶）

1. 模拟 RAC 节点故障（停止其中一个节点的 Oracle 实例）。
2. 观察 KFS 日志。
   <strong>预期结果</strong>：KFS 应能自动重连至存活的 RAC 节点，同步不中断或快速恢复。这依赖于 Oracle 的高可用机制及 KFS 的连接重试机制。

## 常见问题

### Q: KFS 连接 Oracle RAC 报错 ORA-12505?
A: 检查连接字符串是否正确指向 SCAN IP 或 VIP。确保 Oracle 监听器配置了正确的服务名，且 KFS 服务器能解析该地址。

### Q: 同步数据出现乱码或日期格式错误?
A: 检查 Oracle 端 `NLS_DATE_FORMAT` 设置。确保 KFS 解析时使用的日期格式与 Oracle 会话设置一致。建议在 KFS 配置中明确指定日期格式参数。

### Q: RAC OneNode 环境下 KFS 无法捕获数据?
A: 首先确认 KFS 版本是否 <strong>>= V1R6C4</strong>。其次，检查 `FLYSYNC` 用户是否具备完整的 LogMiner 权限。RAC OneNode 的日志结构可能与传统 RAC 略有不同，低版本可能无法正确解析。

### Q: HA 部署后节点状态显示异常?
A: 检查端口冲突。确认 `IP:PORT::PRIORITY` 格式无误，且示例端口 8081 未被其他服务（如管控平台 8089）占用。检查 `nodeLists` 中列出的节点是否全部在线且可达。

### Q: 同步延迟过高?
A: 检查 Oracle Redo Log 生成频率。增加 LogMiner 并发线程数可能有助于提升吞吐量。同时，检查网络带宽及磁盘 I/O 是否成为瓶颈。

## 最佳实践

- <strong>权限最小化</strong>：仅授予 `FLYSYNC` 用户必要的 LogMiner 权限，避免使用 DBA 角色，以降低安全风险。
- <strong>端口规划</strong>：在安装前规划好 RMI (11000)、Kufl (3112) 及 HA 相关端口。避免与 Oracle 监听器 (1521) 或其他中间件冲突。
- <strong>版本匹配</strong>：对于 RAC OneNode 场景，务必使用 V1R6C4 及以上版本。对于标准 RAC，也建议保持版本更新以获取最佳兼容性。
- <strong>日志监控</strong>：定期监控 `fsrepsvc.log` 和 `failure_record_file.log`，及时发现捕获异常或同步错误。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
