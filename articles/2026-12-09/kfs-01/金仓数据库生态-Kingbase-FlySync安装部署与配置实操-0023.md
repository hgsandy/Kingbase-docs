# 金仓数据库生态｜Kingbase FlySync安装部署与配置实操

本文档旨在为已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA和运维工程师提供一份<strong>“跟着做就能跑通”</strong>的安装部署指南。KFS是一款独立运行的数据同步工具，与KingbaseES数据库产品相互独立，通过本指南，读者将掌握从环境准备、解压安装、核心配置到服务验证的完整链路，确保同步环境快速搭建并稳定运行。

## 1. 操作目标与环境准备

### 1.1 适用场景与版本说明
本指南适用于标准命令行形态下的KFS安装部署。KFS的版本序列与数据库产品相互独立，<strong>安装前请务必确认解压的replicator压缩文件版本与源端KFS版本保持一致</strong>，以避免潜在的兼容性问题。若涉及高可用（HA）部署，需额外准备至少2台物理/虚拟节点及1个虚拟仲裁节点，具体HA集群组建流程需结合版本确认，本文聚焦于基础安装链路。

### 1.2 系统前置检查清单
在开始安装前，请确保服务器满足以下基础条件：
*   <strong>操作系统</strong>：支持主流Linux发行版（如CentOS、RedHat、Ubuntu等），具体兼容性建议向厂商确认。
*   <strong>JDK环境</strong>：KFS基于Java运行，需确保系统已安装JDK并配置好`JAVA_HOME`环境变量。
*   <strong>磁盘空间</strong>：确保目标安装目录所在分区有足够空间存放安装包及运行数据。
*   <strong>网络端口</strong>：确保防火墙或安全组放行KFS所需的通信端口，包括RMI端口（默认11000）、KUFL端口（默认3112）以及管控平台端口（默认8089）。

## 2. 安装部署实操

### 2.1 上传与解压安装包
请使用具有相应权限的用户（建议创建专用用户如`flysync`，避免使用root）登录服务器。将安装包上传至该用户的家目录。

```bash
# 假设安装包名为 KingbaseFlySync-V002R002C004B20230216-replicator.tar.gz
# 解压至当前用户家目录
tar -zxf KingbaseFlySync-V002R002C004B20230216-replicator.tar.gz -C ~
```

<strong>预期结果</strong>：执行后，当前目录下应出现解压后的KFS安装目录及文件。

### 2.2 目录结构说明
解压后，主要关注以下目录：
*   <strong>安装目录</strong>：默认位于`/opt/kfs/install`（需在配置中指定）。
*   <strong>配置文件</strong>：`flysync.ini`，位于安装目录下，是KFS的核心配置入口。
*   <strong>日志目录</strong>：默认位于安装目录下的`log`文件夹，包含`fsrepsvc.log`、`failure_record_file.log`等关键日志。

## 3. 关键配置步骤

### 3.1 配置 `flysync.ini` 核心参数
在安装目录下创建或编辑`flysync.ini`文件。该文件包含公共配置、源端（Master）配置及目标端（Slave）配置。<strong>每个服务段落的键值对必须完整，不得遗漏</strong>。

以下是一个典型的异构同步配置模板（MySQL源 -> Kingbase目标）：

```ini
[defaults]
# 安装目录路径
install-directory=/opt/kfs/install
# 环境变量脚本路径
profile-script=~/.bash_profile
# RMI端口，用于服务间通信
rmi-port=11000
# 开启HA集群模式
repl_ha_cluster_mode=true
# 目标端集群ID及成员列表
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群ID及成员列表
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100

[mysql_master]
# 角色定义
role=master
# 主节点IP
master=DB_HOST
# 集群成员IP列表
members=DB_HOST
# KUFL端口
kufl-port=3112
# 源端数据库连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
# 异构同步开关
enable-heterogeneous-master=true
# 同步过滤规则
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 服务器ID，需唯一
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值，非默认强制值）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

[kes_slave]
# 角色定义
role=slave
# 指向源端主节点
master=DB_HOST
master-kufl-port=3112
# 目标端成员列表
members=DB_HOST
# KUFL端口
kufl-port=3113
# 目标端数据库连接信息
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
```

<strong>⚠️ 警告</strong>：
1.  <strong>端口冲突</strong>：确保`rmi-port`、`kufl-port`及数据库端口未被占用。管控平台默认端口8089、服务中心8090、比对服务8091需确保网络可达。
2.  <strong>HA配置一致性</strong>：若启用HA，`repl_ha_local_cluster_server_lists`（目标端）与`repl_ha_master_cluster_server_lists`（源端）必须分别列出各自集群的全部节点，且`config.properties`中的`nodeLists`必须与之完全一致，不得混列。
3.  <strong>虚拟节点</strong>：HA环境中，若存在不参与选主的虚拟节点，其`nodeId`端口应写为`-1`（如`DB_HOST:-1::0`）。

### 3.2 源端数据库参数调整
KFS通过读取源端数据库日志实现同步，因此<strong>源端数据库必须开启相应的CDC（变更数据捕获）日志功能</strong>。
*   <strong>MySQL</strong>：需确保`binlog_format`为`ROW`，且`binlog_row_image`为`FULL`。具体参数需根据MySQL版本调整。
*   <strong>KingbaseES</strong>：需开启WAL日志，并配置`wal_level`为`logical`或`replica`。
*   <strong>其他数据库</strong>：如DB2等，可能需要将安装包下对应目录（如`extractors/db2-cdc`）的SQL文件拷贝至数据库管理员用户目录下执行，以开启必要的日志记录参数。

<strong>预期结果</strong>：源端数据库重启或重载配置后，能够正常生成日志文件，且同步用户具备读取日志的权限。

### 3.3 License 文件放置
⚠️ <strong>危险操作</strong>：License文件是KFS运行的授权凭证，放置错误会导致服务无法启动。
将获取的`license.dat`文件复制到`install-directory`目录下。

```bash
cp license.dat /opt/kfs/install/
```

## 4. 服务启动与验证

### 4.1 启动同步服务
安装完成后，需执行`fspm`工具进行校验和安装，最后启动服务。

```bash
# 1. 校验配置文件
fspm validate

# 2. 执行安装（更新环境变量等）
fspm install

# 3. 启动同步服务
replicator start
```

<strong>预期结果</strong>：`replicator start`命令执行后无报错输出，或显示服务正在启动。

### 4.2 状态检查与功能验证
启动后，需通过命令行工具检查服务状态。

```bash
# 检查所有服务状态
fsrepctl services

# 或检查特定服务状态
fsrepctl -service replicator status
```

<strong>验证方法</strong>：
1.  <strong>状态检查</strong>：在输出结果中，找到`state`字段。若显示为`state: ONLINE`，则表示服务启动成功且链路正常。若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`日志文件排查原因。
2.  <strong>数据同步验证</strong>：在源端插入测试数据，观察目标端是否实时出现。同时监控`appliedLastSeqno`是否增长，`appliedLatency`是否处于合理范围。

## 5. 常见问题（FAQ）

### Q：解压 KFS 安装包时，推荐的用户权限和目录结构是怎样的？
A：建议创建专用用户（如 `flysync`）进行安装，避免使用 root 用户以减少权限风险。解压命令为 `tar –zxf [安装包名] –C ~flysync`，确保解压后的文件属于该用户所有，防止后续启动时因权限不足导致失败。

### Q：`flysync.ini` 中 `role`、`master` 和 `members` 分别代表什么？如何填写？
A：`role` 定义节点角色（如 `master` 或 `slave`）；`master` 填写主节点（Master）的 IP 地址；`members` 填写集群中所有节点（包括 Master 和 Replica）的 IP 列表。需确保集群内所有节点的 `members` 配置完全一致，否则可能导致集群脑裂或同步异常。

### Q：启动 KFS 服务后，如何确认它已经正常工作？
A：启动服务后，执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。如果返回结果中 `state` 字段显示为 `online`，则表明服务启动成功且链路正常。若为 `ERROR`，请查看 `fsrepsvc.log` 日志。

### Q：不同数据库源（如 MySQL 和 Kingbase）在源端配置上有什么主要区别？
A：不同数据库源需要开启各自的 CDC 日志功能。例如，部分数据库源需要将安装包下对应目录（如 `extractors/db2-cdc`）的 SQL 文件拷贝至数据库管理员用户目录下执行，以开启必要的日志记录参数。具体参数需参考各数据源配置章节，<strong>源端数据库参数调整是同步成功的前提</strong>。

### Q：安装 KFS 对源端和目标端的版本有什么要求？
A：建议解压的 replicator 压缩文件版本与源端 KFS 版本保持一致，以避免兼容性问题。虽然文档未强制统一版本，但版本一致性是保障同步稳定性的最佳实践。若版本差异较大，建议联系厂商确认兼容性。

## 6. 最佳实践

💡 <strong>建议</strong>：
1.  <strong>版本一致性</strong>：始终确保源端和目标端使用的KFS replicator版本一致，避免因版本差异导致的解析错误或协议不兼容。
2.  <strong>安全策略</strong>：在生产环境中，建议修改默认端口（如8089、11000等），并配置防火墙仅允许特定IP访问，增强安全性。
3.  <strong>日志监控</strong>：定期巡检 `fsrepsvc.log` 和 `failure_record_file.log`，重点关注 `ERROR` 级别日志，及时发现并处理同步中断或数据不一致问题。
4.  <strong>HA节点检查</strong>：在HA模式下，切换前务必核对节点数量与在线状态，<strong>未达到半数节点在线时HA不会选主</strong>，避免盲目操作导致服务不可用。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
