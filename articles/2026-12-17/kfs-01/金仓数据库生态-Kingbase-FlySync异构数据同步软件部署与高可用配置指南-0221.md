# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署与高可用配置指南

本文档面向已采购 <strong>[电科金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师。KFS是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专为异构数据平台间的实时、增量数据同步设计。

<strong>操作目标</strong>：通过本指南，您将掌握KFS在Linux及国产操作系统上的标准安装流程、HA高可用集群配置方法，以及同步链路的验证手段。
<strong>适用环境</strong>：中标麒麟、银河麒麟、Linux操作系统；X86、龙芯、飞腾、鲲鹏等硬件架构。
<strong>预期成果</strong>：完成KFS服务部署，配置源端（如Oracle/MySQL）至目标端（如KingbaseES）的实时同步，并确认服务状态为 `state: ONLINE`。

## 1. 环境准备

在开始安装前，请确认目标服务器满足以下基础要求。KFS具备无缝互操作能力，但需确保网络连通性及基础软件依赖。

### 1.1 系统与环境要求
*   <strong>操作系统</strong>：支持中标麒麟、银河麒麟、主流Linux发行版。
*   <strong>硬件架构</strong>：兼容X86、龙芯、飞腾、鲲鹏等架构。
*   <strong>磁盘空间</strong>：建议预留至少 <strong>10GB</strong> 可用空间用于安装目录、日志文件及临时数据缓冲。
*   <strong>网络端口</strong>：确保防火墙放行以下默认端口，或根据实际规划开放自定义端口：
    *   RMI端口：默认 `11000`
    *   KUFL端口：默认 `3112`
    *   管控平台端口：默认 `8089`
    *   服务中心端口：默认 `8090`
    *   比对服务端口：默认 `8091`

### 1.2 前置检查清单
1.  检查操作系统版本及内核参数（如文件句柄数 `ulimit -n`）是否满足Java应用运行需求。
2.  确认源端数据库已开启归档日志或Binlog，并创建具备同步权限的用户（如 `sync_user`）。
3.  确认目标端数据库已创建对应的Schema或库，并具备写入权限。
4.  检查服务器时间是否同步，避免日志时间戳混乱影响同步顺序。

## 2. 安装部署

KFS的安装基于命令行工具 `fspm`（FlySync Package Manager）进行标准化部署。请始终使用非root用户（如 `kfs` 用户）执行以下操作。

### 2.1 软件包解压与目录结构
将安装包上传至服务器，并解压至指定目录。

```bash
# 1. 创建安装目录并解压
mkdir -p /opt/kfs/install
tar -zxvf KingbaseFlySync-x.x.x.tar.gz -C /opt/kfs/install

# 2. 进入安装目录
cd /opt/kfs/install
```

<strong>预期结果</strong>：目录下生成 `bin`（执行脚本）、`lib`（依赖库）、`conf`（配置文件）、`data`（运行时数据）等标准子目录。

### 2.2 服务初始化与启动
KFS通过 `flysync.ini` 文件管理全局配置，而非环境变量。

1.  <strong>编写配置文件</strong>：在安装用户 `$HOME` 目录下创建 `flysync.ini`。
    *   ⚠️ <strong>警告</strong>：严禁使用 `export KFS_HOME` 或 `export RMI_PORT` 等环境变量方式配置，KFS配置必须写入 `flysync.ini` 的 `[defaults]` 段。
2.  <strong>校验配置</strong>：使用 `fspm validate` 检查配置语法。

```bash
# 执行校验，不带任何参数
fspm validate
```

<strong>预期结果</strong>：若无错误，输出 `Validation successful` 或类似成功提示；若有错，根据提示修正 `flysync.ini`。

3.  <strong>安装服务</strong>：执行安装命令，生成系统服务脚本。

```bash
# 执行安装
fspm install
```

4.  <strong>部署License</strong>：将获取的 `license.dat` 文件复制到安装目录。

```bash
cp license.dat /opt/kfs/install/
```

5.  <strong>启动服务</strong>：

```bash
# 启动Replicator服务
replicator start
```

<strong>预期结果</strong>：服务启动成功，后台进程运行正常。

## 3. 配置步骤

核心配置涉及 `flysync.ini`（源端/全局）和 `config.properties`（HA集群节点）。

### 3.1 核心配置文件 `flysync.ini` 详解
以从 MySQL 源端同步到 KingbaseES 目标端为例，配置 `flysync.ini`。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群模式开关
repl_ha_cluster_mode=true
# 目标端HA集群ID
repl_ha_local_cluster_group_id=kfsha_target
# 目标端集群节点列表 (IP:Port::Priority)
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端HA集群ID
repl_ha_master_cluster_group_id=kfsha_source
# 源端集群节点列表
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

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
# 同步范围过滤：仅同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 恢复参数示例值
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

<strong>关键点说明</strong>：
*   `repl_ha_local_cluster_*` 针对目标端集群配置。
*   `repl_ha_master_cluster_*` 针对源端集群配置。
*   `property=replicator.filter.replicate.do` 控制同步对象范围，默认解析所有表DML，生产环境建议精确指定。

### 3.2 高可用（HA）集群配置
HA部署需配置 `config.properties`，该文件位于HA包的 `conf` 目录下。

```properties
dataPath=../data
groupId=kfsha_target
# 格式：IP:PORT::PRIORITY
nodeId=DB_HOST:8081::100
# 集群所有节点列表，必须与 flysync.ini 中的成员一致
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>HA硬约束</strong>：
1.  <strong>节点数量</strong>：HA至少需要 <strong>2台</strong> 物理机器 + <strong>1个</strong> 虚拟节点（仲裁节点）。
2.  <strong>虚拟节点</strong>：不参与选主，不承载同步，`nodeId` 端口写 `-1`（如 `DB_HOST:-1::0`）。
3.  <strong>一致性</strong>：`config.properties` 中的 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists` 完全一致，不得混列源端和目标端节点。
4.  <strong>优先级</strong>：`nodeId` 中 `::` 后的数字越大，优先级越高。默认HA通信端口为 <strong>8081</strong>（示例值，需确认实际规划）。

### 3.3 同步范围与过滤规则配置
若需限制同步范围，修改 `flysync.ini` 中 `[mysql_master]` 段的 `property` 参数。
*   同步指定库：`property=replicator.filter.replicate.do=target_db.*`
*   同步指定表：`property=replicator.filter.replicate.do=target_db.table1,target_db.table2`

## 4. 验证测试

部署完成后，必须执行以下步骤验证服务状态及链路连通性。

### 4.1 服务状态验证
使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看所有服务状态
fsrepctl services

# 或检查特定服务状态
fsrepctl -service replicator status
```

<strong>预期结果</strong>：
*   输出中应包含 `state: ONLINE`。
*   若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log` 或 `replicator-user.log`。
*   可使用 `fsrepctl wait -state ONLINE -limit 60` 等待服务就绪。

### 4.2 同步链路连通性测试
1.  <strong>源端测试</strong>：在源库插入测试数据。
    ```sql
    INSERT INTO flysync.test_table VALUES (1, 'test_data');
    ```
2.  <strong>目标端验证</strong>：在目标库查询，确认数据实时到达。
    ```sql
    SELECT * FROM test_table;
    ```
3.  <strong>监控指标</strong>：通过管控平台或日志观察 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围。

## 5. 常见问题

### Q: KFS 支持在哪些操作系统和硬件平台上运行？
<strong>A:</strong> 支持中标麒麟、银河麒麟、Linux 等操作系统；支持 X86、龙芯、飞腾、鲲鹏等硬件架构。

### Q: 安装 KFS 后，默认的 RMI 端口和 KUFL 端口是多少？如果被占用怎么办？
<strong>A:</strong> 默认 RMI 端口为 `11000`，KUFL 端口为 `3112`。若被占用，需在 `flysync.ini` 的 `[defaults]` 段修改 `rmi-port`，或在对应数据源段修改 `kufl-port`，并重启服务。

### Q: 如何配置 KFS 的高可用（HA）模式？优先级是如何定义的？
<strong>A:</strong> 在 `config.properties` 中配置 `nodeId`，格式为 `IP:PORT::PRIORITY`。默认 HA 通信端口为 `8081`。优先级数字越大，节点越优先被选举为主节点。需确保集群节点数过半在线才能完成选主。

### Q: 我只需要同步特定数据库下的部分表，如何配置？
<strong>A:</strong> 修改 `flysync.ini` 中对应源端段的 `property=replicator.filter.replicate.do` 参数。例如，配置为 `target_db.table1,target_db.table2` 来指定同步范围，避免全表解析带来的性能开销。

### Q: KFS 支持哪些源端和目标端数据库？
<strong>A:</strong> 源端支持多种主流关系型数据库、开源数据库、云数据库及消息队列（如 Oracle, MySQL, SQL Server, KingbaseES, 国产数据库, DB2, Kafka, PostgreSQL 等）；目标端支持上述数据库及 RDS 云数据库、SQL 文件等。具体兼容性建议联系厂商确认。

## 6. 最佳实践

### 6.1 生产环境配置建议
*   <strong>方案选择</strong>：根据业务连续性要求，选择“单向主备实时容灾”或“双中心双活”方案。对于核心业务，建议启用HA集群。
*   <strong>资源评估</strong>：KFS的性能取决于源端日志解析能力与网络带宽。1C2G环境下增量同步能力约为文档给出的吞吐口径/天，全量搬迁对外口径为文档给出的全量搬迁口径。请根据实际数据量规划资源。
*   <strong>监控告警</strong>：利用KFS内置的状态监控能力，重点关注 `state` 状态及 `appliedLatency`。建议配置告警，当同步延迟超过阈值时及时介入。
*   <strong>日志管理</strong>：定期清理 `fsrepsvc.log`、`failure_record_file.log` 等日志文件，避免磁盘占满。

💡 <strong>建议</strong>：在配置HA集群时，务必确保 `config.properties` 与 `flysync.ini` 中的节点列表完全一致，且包含至少一个不参与选主的虚拟节点，以保障集群在单点故障时的稳定性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
