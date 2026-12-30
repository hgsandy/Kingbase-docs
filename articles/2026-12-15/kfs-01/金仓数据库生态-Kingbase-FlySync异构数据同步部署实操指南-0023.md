# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1c7c558b-0a30-4272-a680-4469362b4421.webp)

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，在Linux环境下完成KFS的安装、基础配置及单向同步链路的搭建与验证。KFS是一款基于增量日志解析技术的异构数据同步软件，支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的实时同步、灾备及迁移。通过本文，您将掌握从环境准备、HA高可用配置到链路验证的全流程操作，确保数据同步链路的稳定与高效。

## 1. 操作目标与环境准备

### 1.1 操作目标
完成KFS软件在Linux环境下的安装与基础配置，建立源端（如Oracle、MySQL等）至目标端（如KingbaseES、MySQL等）的单向同步链路，并验证数据一致性。

### 1.2 环境准备清单
在开始安装前，请确保满足以下前置条件：
- <strong>操作系统</strong>：Linux发行版（如CentOS、RedHat、Ubuntu等），需确认KFS官方支持列表。
- <strong>依赖项</strong>：JDK 1.8及以上版本，必要的数据库JDBC驱动包。
- <strong>源端数据库</strong>：
    - Oracle：已开启归档日志（Archive Log）。
    - MySQL/MariaDB：已开启Binlog，且格式为ROW。
    - KingbaseES：已开启WAL日志。
- <strong>目标端数据库</strong>：已创建同步专用用户，并授予相应的读写权限。
- <strong>网络与端口</strong>：
    - <strong>RMI端口</strong>：默认 `11000`，用于KFS内部服务通信。
    - <strong>KUFL端口</strong>：默认 `3112`，用于数据流传输。
    - <strong>管控平台端口</strong>：默认 `8089`，用于Web管理界面。
    - <strong>HA集群端口</strong>：若启用高可用，需配置节点间通信端口（如示例中的 `8081`）。

⚠️ <strong>警告</strong>：请确保防火墙已放行上述端口，避免同步服务因网络阻断而启动失败。

## 2. 安装部署步骤

### 2.1 解压与初始化
将KFS安装包解压至指定目录（例如 `/opt/kfs/install`）。

```bash
# 假设安装包位于 /tmp，解压至 /opt/kfs/install
tar -zxvf KingbaseFlySync_VXXRXX.tar.gz -C /opt/kfs/install
```

<strong>预期结果</strong>：目录结构完整，包含 `bin`、`conf`、`lib` 等子目录。

<strong>验证方法</strong>：
执行 `ls /opt/kfs/install/bin`，确认存在 `replicator`、`fspm` 等可执行文件。

### 2.2 配置环境变量
KFS的配置写在 `flysync.ini` 的 `[defaults]` 段中，由 `fspm install` 更新 profile-script。无需手动 export `KFS_HOME` 等环境变量。

<strong>预期结果</strong>：安装用户 `$HOME` 下生成 `flysync.ini` 配置文件。

## 3. 关键配置步骤

### 3.1 配置 flysync.ini
在每个节点的安装目录下创建或编辑 `flysync.ini`。以下以<strong>源端（Master）</strong>和<strong>目标端（Slave）</strong>的HA配置为例。

<strong>源端配置示例（Master）</strong>：
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_source
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100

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
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>目标端配置示例（Slave）</strong>：
```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100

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

<strong>💡 建议</strong>：`repl_auto_recovery_max_attempts`、`repl_auto_recovery_delay_interval`、`repl_auto_recovery_reset_interval` 的默认值分别为 `30`、`60s`、`300s`。手册中出现的其他数值（如100/10s）仅为示例，生产环境建议保持默认或根据业务容忍度调整。

### 3.2 配置 HA 集群参数
HA集群的 `config.properties` 文件位于 HA 包 `conf` 目录下，仅包含四个关键键：

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

⚠️ <strong>警告</strong>：
1. `nodeId` 和 `nodeLists` 仅出现在 `config.properties` 中。
2. `flysync.ini` 中的 HA 键为 `repl_ha_local_cluster_*`（目标端集群）与 `repl_ha_master_cluster_*`（源端集群），<strong>两边不得互换</strong>，也不得将源端和目标端机器混入同一个 `local` 列表。
3. HA至少需要2台物理机器加1个可ping通的虚拟节点。虚拟节点 `nodeId` 的端口应写 `-1`（如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。
4. 未达到半数节点在线时，HA不会选主。

## 4. 启动与验证测试

### 4.1 校验与安装
在执行安装前，先校验配置文件的语法正确性。

```bash
# 进入安装目录
cd /opt/kfs/install

# 校验 flysync.ini
./fspm validate

# 执行安装（更新profile脚本等）
./fspm install
```

<strong>预期结果</strong>：`fspm validate` 输出校验通过信息，无语法错误提示。

### 4.2 复制 License 并启动
将 `license.dat` 复制到安装目录，并启动Replicator服务。

```bash
# 复制License文件
cp /path/to/license.dat /opt/kfs/install/

# 启动Replicator服务
./replicator start
```

<strong>预期结果</strong>：服务启动成功，后台进程运行。

### 4.3 验证同步状态
使用 `fsrepctl` 命令检查服务状态。

```bash
# 检查所有服务状态
./fsrepctl services

# 或检查特定服务状态
./fsrepctl -service replicator status
```

<strong>验证方法</strong>：
1. 查看输出中的 `state` 字段，应显示为 <strong>`state: ONLINE`</strong>。
2. 若需等待服务完全就绪，可使用：`./fsrepctl wait -state ONLINE -limit 60`。
3. 在源端执行 `INSERT/UPDATE/DELETE` 操作，观察目标端数据是否实时同步。
4. 检查日志文件（`fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`），确认无 `ERROR` 级别报错，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在毫秒级。

## 5. 常见问题与排查 (FAQ)

### Q：启动时报“Port already in use”错误？
<strong>A</strong>：检查 `11000` (RMI)、`3112` (KUFL) 或 `8089` (管控平台) 端口是否被占用。使用 `netstat -tlnp | grep <port>` 查看，并修改 `flysync.ini` 中的端口号或停止占用进程。

### Q：同步延迟高或失败？
<strong>A</strong>：检查源端归档/Binlog生成速度；检查网络带宽；检查目标端数据库负载；查看日志中的具体错误码（如权限不足、表结构不一致）。

### Q：HA模式无法切换？
<strong>A</strong>：检查HA节点间配置的端口（如 `8081`）是否互通；检查 `priority` 配置是否正确；确保所有节点时间同步；确认在线节点数是否达到半数以上。

### Q：目标端出现数据重复？
<strong>A</strong>：检查是否未配置断点续传或重启后位点未正确恢复；检查是否存在多线程同步配置不当。KFS支持断点续传，重启后应自动从上次位点继续。

### Q：如何查看KFS的同步延迟和性能状态？
<strong>A</strong>：通过 `fsrepctl status` 查看 `appliedLatency`（应用延迟）；通过监控日志中的 `appliedLastSeqno` 增长速率评估吞吐量。具体兼容性建议向厂商确认。

## 6. 最佳实践

- <strong>权限最小化</strong>：同步用户仅授予必要的读取和写入权限，避免使用 `sysdba` 或 `root`。
- <strong>配置备份</strong>：每次修改 `flysync.ini` 或 `config.properties` 前，务必备份原文件。
- <strong>平滑迁移</strong>：在正式割接前，建议先进行双轨并行测试，比对源端和目标端数据一致性（KFS支持一致性比对功能）。
- <strong>监控告警</strong>：建议集成监控工具，对KFS进程的存活状态、同步延迟（Lag）、队列积压情况进行告警。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
