# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置实操

本文旨在为已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师提供一份“跟着做就能跑通”的部署指南。KFS是一款基于物理日志解析技术的异构数据同步软件，独立于数据库运行、不承载业务数据存储与查询，主要解决不同数据平台间任意方向的实时移动流转问题，保证数据不丢失、状态可监控。通过本文，您将掌握从环境准备、安装部署、HA高可用配置到链路验证的全流程操作。

## 1. 操作目标与环境准备

### 1.1 本文操作目标
本次实操的目标是完成KFS在Linux环境下的基础安装与HA高可用集群配置，建立源端（如MySQL）到目标端（如KingbaseES）的实时同步链路，并验证数据一致性。

### 1.2 支持的环境与数据源
KFS具备广泛的兼容性，支持多种操作系统和硬件架构。在操作系统层面，支持中标麒麟、银河麒麟、Linux等主流发行版；在硬件架构层面，兼容X86、龙芯、飞腾、鲲鹏等多种芯片平台。

<strong>源端/目标端支持列表</strong>：
KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列。具体包括Oracle、MySQL、MariaDB、SQL Server、KingbaseES、国产数据库DB、GreatSQL、DB2、Kafka、KADB、Greenplum、PostgreSQL等。

## 2. 安装部署

### 2.1 前置检查清单
- 确保目标服务器已安装JDK（建议JDK 8+）。
- 确认防火墙已开放RMI端口（默认11000）、KUFL端口（默认3112）及HA相关端口。
- 确保安装目录所在磁盘有足够的空间（建议预留10GB以上用于日志和数据）。

### 2.2 安装步骤与环境变量配置
1. <strong>解压安装包</strong>
   将KFS安装包上传至服务器，并解压到指定目录。
   ```bash
   tar -zxvf KFS_Linux_x86_64.tar.gz -C /opt/kfs/
   ```
   <strong>预期结果</strong>：`/opt/kfs/` 目录下出现 `bin`、`conf`、`lib` 等子目录。

2. <strong>配置环境变量</strong>
   在安装用户（如 `kfs`）的 `~/.bash_profile` 中添加KFS_HOME。
   ```bash
   export PATH=<install-directory>/bin:$PATH
   ```
   <strong>预期结果</strong>：执行 `echo <install-directory>` 应输出 `/opt/kfs`。

3. <strong>初始化配置</strong>
   进入安装目录，生成默认配置文件 `flysync.ini`。
   ```bash
   cd <install-directory>
   ./fspm init
   ```
   <strong>预期结果</strong>：生成 `conf/flysync.ini` 文件。

### 2.3 关键端口与目录规划
- <strong>安装目录</strong>：`/opt/kfs/install`（需在 `flysync.ini` 中指定）。
- <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于日志解析。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

⚠️ <strong>警告</strong>：请勿使用已占用的端口，否则会导致服务启动失败。

## 3. 配置步骤

### 3.1 基础同步链路配置（源端/目标端）
编辑 `conf/flysync.ini`，配置源端（Master）和目标端（Slave）。

<strong>源端配置示例（MySQL Master）</strong>：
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
```

<strong>目标端配置示例（KingbaseES Slave）</strong>：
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
- `enable-heterogeneous-master=true`：解决MySQL异构同步时的字符串乱码问题。
- `serverId`：MySQL源端必须设置唯一的 `serverId`，避免冲突。

### 3.2 同步范围与过滤配置
默认情况下，KFS会解析所有表对象的DML语句。若需指定同步范围，使用 `property=replicator.filter.replicate.do` 参数。
- 示例：`property=replicator.filter.replicate.do=flysync.*` 表示仅同步 `flysync` 库下的所有表。
- 若需过滤特定表，可使用正则表达式或逗号分隔的表名列表。

### 3.3 高可用（HA）集群配置
KFS支持HA高可用部署，通过优先级机制实现自动主备切换。

1. <strong>配置 `flysync.ini` 中的HA参数</strong>
   ```ini
   [defaults]
   repl_ha_cluster_mode=true
   repl_ha_local_cluster_group_id=kfsha_target
   repl_ha_local_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
   repl_ha_local_cluster_node_id=DB_HOST:8081::100
   repl_ha_master_cluster_group_id=kfsha_source
   repl_ha_master_cluster_server_lists=DB_HOST:8081::100
   ```
   - `node_id` 格式：`IP:PORT::PRIORITY`，优先级数字越大，越优先当选主。
   - `server_lists`：列出集群所有成员，<strong>源端和目标端列表不得混列</strong>。

2. <strong>配置 `config.properties`（HA包conf目录）</strong>
   ```properties
   dataPath=../data
   groupId=kfsha_target
   nodeId=DB_HOST:8081::100
   nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
   ```
   ⚠️ <strong>警告</strong>：`nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的HA参数保持一致，且 `nodeLists` 需包含集群所有节点。

3. <strong>部署License</strong>
   将 `license.dat` 复制到 `<install-directory>/install` 目录下。

4. <strong>安装并启动服务</strong>
   ```bash
   ./fspm validate
   ./fspm install
   ./replicator start
   ```

## 4. 验证测试

### 4.1 服务状态检查
执行以下命令检查服务状态，应看到 `state: ONLINE`。
```bash
./fsrepctl services
```
<strong>预期结果</strong>：
```text
SERVICE_NAME    STATE
replicator      ONLINE
```
或使用 `-service` 参数指定服务名：
```bash
./fsrepctl -service replicator status
```

### 4.2 数据同步链路验证
1. <strong>监控同步延迟</strong>
   执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全就绪。
2. <strong>检查日志</strong>
   查看 `<install-directory>/logs/replicator-user.log`，确认无ERROR级别日志。
3. <strong>数据比对</strong>
   在源端插入测试数据，观察目标端是否在秒级内同步成功。

💡 <strong>建议</strong>：在生产环境部署前，务必进行断点续传测试，确保网络抖动后同步能自动恢复。

## 5. 常见问题与排查

### Q：KFS 支持的操作系统和硬件架构有哪些？
A：支持中标麒麟、银河麒麟、Linux等操作系统；兼容X86、龙芯、飞腾、鲲鹏等硬件架构。

### Q：部署 KFS 时，RMI 和 KUFL 端口的默认值是多少？
A：RMI端口默认 <strong>11000</strong>，KUFL端口默认 <strong>3112</strong>。管控平台、服务中心、比对服务默认端口分别为8089、8090、8091。

### Q：如何配置 KFS 以仅同步特定数据库或表的数据？
A：在 `flysync.ini` 的对应服务段中添加参数 `property=replicator.filter.replicate.do=库名.表名`，支持通配符和正则表达式。

### Q：KFS 的 HA 高可用模式是如何实现自动主备切换的？
A：通过配置 `repl_ha_local_cluster_server_lists` 和 `nodeId` 中的优先级（Priority）。当主节点宕机且剩余节点达到半数以上时，系统自动选举优先级最高的节点为新主。

### Q：在 MySQL 源端同步时，如何避免字符串乱码并确保节点唯一性？
A：设置 `enable-heterogeneous-master=true` 解决乱码；为每个MySQL节点配置唯一的 `serverId`（如1001, 1002）。

## 6. 最佳实践

### 6.1 性能调优建议
- <strong>并行度调整</strong>：根据CPU核心数调整 `replicator.extractor.parallel` 参数，避免单点瓶颈。
- <strong>批量提交</strong>：适当增大 `replicator.commit.batch` 参数，减少数据库交互次数。

### 6.2 安全与合规建议
- <strong>权限最小化</strong>：同步账号 `sync_user` 仅授予 `SELECT`、`REPLICATION CLIENT` 等必要权限，禁止授予 `DROP`、`DELETE` 等高危权限。
- <strong>密码加密</strong>：生产环境中，建议使用密钥管理服务存储 `replication-password`，避免明文配置。

💡 <strong>建议</strong>：定期清理 `<install-directory>/logs` 下的旧日志文件，防止磁盘占满导致服务异常。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
