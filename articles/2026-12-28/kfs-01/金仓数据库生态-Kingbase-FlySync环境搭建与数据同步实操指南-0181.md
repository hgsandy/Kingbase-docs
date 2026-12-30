# 金仓数据库生态｜Kingbase FlySync环境搭建与数据同步实操指南

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师，从零开始完成 KFS 服务的安装、基础配置及单链路同步验证。适用场景包括 Kingbase 至 Kingbase、Kingbase 至多种主流数据库及数据源的实时同步或初始搬迁。

## 1. 操作目标与环境准备

在开始部署前，请确保满足以下环境要求。KFS 基于 Kingbase xlogical 日志进行增量解析，因此源端数据库必须开启相应的日志支持。

### 1.1 环境兼容性检查

- <strong>操作系统</strong>：推荐 CentOS 7+ 或 Kylin V10 及以上版本。
- <strong>依赖项</strong>：需安装 JDK 8 或 JDK 11。请确认 `java -version` 输出正常。
- <strong>前置检查清单</strong>：
    - [ ] 源端数据库已开启归档模式及补充日志（Supplemental Logging）。
    - [ ] 防火墙已放行 RMI 端口（默认 11000）和 KUFL 端口（默认 3112）。
    - [ ] 目标端数据库用户拥有相应的 DML/DDL 权限。

> <strong>💡 建议</strong>：具体内核参数（如 `fs.file-max`）建议参考通用 Linux 优化指南，不同版本可能存在差异。

## 2. 安装部署

### 2.1 解压与目录结构

将安装包解压至指定目录，通常建议安装在 `/opt/` 下。

```bash
# 解压安装包
tar -zxvf kfs-<version>.tar.gz -C /opt/
```

<strong>预期结果</strong>：生成 `kingbaseflysync` 目录，包含 `bin`, `conf`, `lib` 等子目录。

<strong>验证方法</strong>：
```bash
ls -l /opt/kingbaseflysync/bin/
```
确认存在 `fspm`, `fsrepctl` 等可执行文件。

### 2.2 初始化配置

复制配置文件模板，<strong>切勿直接修改模板文件</strong>。

```bash
# 进入安装目录
cd /opt/kingbaseflysync

# 复制配置模板
cp conf/kingbase.properties.template conf/kingbase.properties
```

## 3. 关键配置步骤

KFS 的配置核心在于 `flysync.ini` 文件。请根据以下模板配置源端（Master）和目标端（Slave）。

### 3.1 源端配置 (Source Side)

编辑 `conf/flysync.ini`，配置源端数据库连接及监听端口。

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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键参数说明</strong>：
- `rmi-port=11000`：RMI 通信端口，默认 11000。
- `kufl-port=3112`：KUFL 日志捕获端口，默认 3112。
- `property=replicator.filter.replicate.do=flysync.*`：指定同步范围，此处示例为 `flysync` 库下的所有表。

### 3.2 目标端配置 (Target Side)

目标端配置需指定 Master 地址及同步目标数据库连接。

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

<strong>注意</strong>：
- 若目标端为异构数据库，需将 `datasource-type` 改为对应类型，并配置相应的 JDBC 驱动。
- <strong>异构驱动放置</strong>：需下载对应异构数据库（如多种主流数据库及数据源）的 JDBC 驱动 jar 包放入 `lib` 目录，并在配置中指定驱动类名。具体支持的异构数据库版本列表需查阅官方技术资料。

### 3.3 HA 配置注意事项

若启用高可用（HA），需在 `conf/config.properties` 中配置集群信息。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>⚠️ 警告</strong>：
- `nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_*` 保持一致。
- HA 至少需要 2 台机器 + 1 个虚拟节点。虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
- 未达到半数节点在线时 HA 不会选主，切换前请核对节点状态。

## 4. 启动与验证测试

### 4.1 安装与启动服务

使用 `fspm` 工具进行安装和启动。

```bash
# 1. 校验配置
fspm validate

# 2. 安装服务
fspm install

# 3. 复制 License
# 将 license.dat 复制到 install-directory 下

# 4. 启动服务
replicator start
```

<strong>验证方法</strong>：
```bash
# 检查服务状态
fsrepctl services
# 或
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志。

### 4.2 同步链路验证

<strong>步骤 1：初始搬迁验证</strong>
1. 在源端插入测试数据。
2. 观察目标端数据是否同步。
3. 检查同步延迟。

<strong>步骤 2：实时同步验证</strong>
1. 修改源端数据。
2. 观察管控平台或日志中的实时同步速度及成功率。

<strong>性能指标参考</strong>：
- 企业版最小数据同步延迟应接近 <strong>50ms</strong>。
- 同步进程对源系统 CPU 占用率应保持在 <strong>5% 以内</strong>。
- 极限同步性能为单个数据源日增归档量≤5TB（企业版）。

## 5. 常见问题 (FAQ)

### Q：启动时报错 RMI 端口 11000 被占用？
A：检查是否有其他服务占用该端口。修改 `flysync.ini` 中的 `rmi-port` 为其他空闲端口（如 11001），并重启服务。

### Q：同步链路建立后，数据不实时同步？
A：1. 检查源端补充日志是否开启；2. 检查 `replicator.filter.replicate.do` 配置是否正确（注意 schema 匹配）；3. 检查源端与目标端网络连通性。

### Q：异构同步时报 JDBC 驱动类找不到？
A：确认 JDBC 驱动 jar 包已放入 `lib` 目录，且配置文件中的 `driver.class` 路径正确。具体支持的异构数据库版本列表需查阅官方技术资料。

### Q：如何查看同步的详细日志？
A：查看 `logs/fsrepsvc.log` 或 `logs/replicator-user.log`。若需调试，可调整日志级别为 DEBUG。避免使用 `flysync.log`，这是旧版或非标准日志名。

### Q：断点续传是否生效？
A：KFS 支持断点续传。重启服务后应自动从断点继续。若未生效，检查归档日志是否被清理（需确保归档保留策略与同步周期匹配）。

## 6. 最佳实践

- <strong>网络优化</strong>：建议在源端和目标端之间建立专线或低延迟网络，以发挥低延迟优势。
- <strong>监控集成</strong>：利用可视化管控平台监控“最大延迟时间”和“同步成功率”。管控平台默认端口为 8089，服务中心为 8090，比对服务为 8091。
- <strong>资源隔离</strong>：KFS 进程建议独立部署，避免与数据库主进程争抢 CPU/IO 资源，确保源端 CPU 占用 <5% 的要求。
- <strong>版本一致性</strong>：源端和目标端的 KFS 版本建议保持一致，以避免协议兼容性问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
