# 金仓数据库生态｜Kingbase FlySync Replicator 安装配置与启动指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a70cf15d-b842-49cb-abb6-8b4f4738e5ea.webp)

本文档旨在指导运维工程师完成电科金仓异构数据同步软件 [Kingbase FlySync（简称 KFS）](https://www.kingbase.com.cn/product/details_552_584.html)中 Replicator 组件的安装、配置与启动。Replicator 是 KFS 的核心同步引擎，负责解析源端日志并执行数据变更。<strong>Replicator 必须与 Client 部署在同一台物理机或虚拟机上，且使用相同的系统账户运行</strong>，二者不可分离部署。本指南基于标准命令行形态，涵盖依赖检查、配置文件编写、服务启动及状态验证，确保用户能够“跟着做就能跑通”。

## 1. 操作目标与环境准备

### 1.1 操作目标
本操作的目标是完成 KFS Replicator 组件的本地部署，建立源端与目标端的连接通道。Replicator 作为数据同步的执行端，需要解析源数据库的日志（如 Redo/Archive Log），并通过内部协议将变更传输至目标端。

### 1.2 环境要求与依赖项
在开始安装前，请确保运行环境满足以下硬性要求：
- <strong>操作系统账户</strong>：Replicator 与 Client 必须运行在同一个系统账户下（如 `kfs` 或 `root`，建议使用专用低权限账户）。
- <strong>Java 环境</strong>：必须安装 <strong>JDK 1.8</strong>。版本过低可能导致类加载失败。
- <strong>脚本解释器</strong>：必须安装 <strong>Ruby</strong> 环境，用于执行部分辅助脚本。
- <strong>版本一致性</strong>：<strong>Replicator 的版本必须与源端 KFS 软件的版本严格一致</strong>。版本不匹配会导致协议解析错误，服务无法启动。

## 2. 安装部署步骤

### 2.1 解压安装包
将 KFS Replicator 的安装包（通常为 `.tar.gz` 或 `.zip` 格式）上传至目标服务器。

```bash
# 假设安装包为 flysync-replicator.tar.gz，解压至当前目录
tar -zxvf flysync-replicator.tar.gz
```

<strong>预期结果</strong>：当前目录下生成 `flysync-replicator` 文件夹，包含 `bin`、`lib`、`conf` 等子目录。

### 2.2 配置 JDBC 驱动
KFS 连接多种主流数据库及数据源需要特定的 JDBC 驱动。<strong>严禁使用其他来源的 JDBC 驱动</strong>，必须使用安装包内自带的驱动以确保兼容性。

```bash
# 假设安装包内 lib 目录为 /path/to/installer/lib
# 目标 Replicator 目录为 ./flysync-replicator
# 拷贝数据库 JDBC 驱动到 Replicator 的 lib 目录
cp /path/to/installer/lib/kingbase8-8.6.0.jar ./flysync-replicator/lib/
```

⚠️ <strong>警告</strong>：如果 `lib` 目录下缺少正确的 JDBC jar 包，启动时将抛出 `ClassNotFoundException` 或数据库连接失败异常。

### 2.3 上传 License 文件
将合法的 License 文件（通常为 `license.dat`）复制到 Replicator 的安装目录根路径下。

```bash
cp /path/to/license.dat ./flysync-replicator/license.dat
```

## 3. 关键配置详解

KFS 的核心配置集中在 `flysync.ini` 文件中。根据角色不同，源端（Master）与目标端（Slave）的配置重点有所区别。

### 3.1 源端配置 (flysync.ini)
源端 Replicator 负责解析源数据库日志，需配置日志代理参数及源端连接信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 相关配置，具体 IP 请根据实际环境修改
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
# 日志代理参数：指定日志读取路径及 RMI 端口
proxyLogDir=/path/to/source/log/dir
proxyClientRmiPort=1099
# 源端数据库连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 过滤规则：仅同步 flysync 开头的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 恢复参数示例值
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>配置要点</strong>：
- `role=master`：标识该节点为源端。
- `proxyClientRmiPort`：代理客户端 RMI 端口，默认值为 <strong>1099</strong>。
- `proxyLogDir`：必须指向源数据库实际的日志文件存储目录。

### 3.2 目标端配置 (flysync.ini)
目标端 Replicator 负责接收数据并写入目标库，需配置目标库连接参数。

```ini
[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
# 目标端数据库连接信息
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=kingbase
kingbase-dbname=TARGET_DB
# 可选：大小写转换过滤
# svc-remote-filters=casetransform
```

<strong>配置要点</strong>：
- `role=slave`：标识该节点为目标端。
- `replication-host/port/user/password`：必须与目标数据库的实际连接信息一致。
- `datasource-type`：根据目标数据库类型填写，如 `kingbase`、`mysql` 等。

## 4. 启动与验证

### 4.1 启动 Replicator 服务
配置完成后，进入 Replicator 的 `bin` 目录执行启动命令。

```bash
cd ./flysync-replicator/bin
# 启动服务，具体命令可能因版本略有差异，通常为 start.sh 或 replicator start
./start.sh
```

<strong>预期结果</strong>：终端输出启动日志，显示服务正在初始化，无报错信息。

### 4.2 状态验证与连通性检查
启动后，需通过命令行工具验证服务状态及连通性。

<strong>验证方法 1：检查服务状态</strong>
使用 `fsrepctl` 工具查看服务状态，<strong>关键指标是 `state: ONLINE`</strong>。

```bash
./fsrepctl services
# 或检查特定服务
./fsrepctl -service replicator status
```

<strong>预期输出</strong>：
```text
service_name: replicator
state: ONLINE
appliedLastSeqno: 12345
appliedLatency: 0ms
```
若状态为 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log`。

<strong>验证方法 2：连通性检查</strong>
确认 Replicator 能连通源端和目标端数据库。
- 检查源端日志目录是否可读。
- 检查目标端数据库账号密码是否正确，网络端口是否通。

## 5. 常见问题与最佳实践

### 5.1 高频故障排查
<strong>Q: KFS Replicator 可以部署在与 Client 不同的服务器上吗？</strong>
A: 不可以。官方要求 Replicator 必须与 Client 部署在同一台机器上，并使用相同的系统账户运行，以确保日志代理和通信的正常运作。

<strong>Q: 安装 Replicator 时，JDBC 驱动应该从哪里获取？</strong>
A: 必须使用 KFS 安装包中自带的 JDBC jar 包（如 `kingbase8-xxx.jar`），并将其拷贝至 `flysync-replicator/lib/` 目录下。严禁使用其他版本或来源的 JDBC 驱动，以免引发兼容性问题。

<strong>Q: Replicator 的版本需要和源端数据库版本一致吗？</strong>
A: 是的。Replicator 的版本必须与源端 KFS 软件的版本严格一致（例如 C4 版本的 Replicator 需配合 C4 版本的源端使用），否则可能导致同步协议不兼容或启动失败。

<strong>Q: 在 `flysync.ini` 中，源端和目标端的关键区别配置有哪些？</strong>
A: 源端主要配置 `role=master`、日志代理参数（`proxyLogDir`, `proxyClientRmiPort`）及源库连接信息；目标端主要配置 `replication-host`、`replication-port`、数据库账号密码及数据源类型（`datasource-type` 等）。

<strong>Q: 启动 Replicator 后，如何确认它已经正常工作？</strong>
A: 通过检查服务状态命令，确认状态显示为 `online`。同时查看日志文件，确保没有连接错误，并能看到与源端/目标端建立连接的日志记录。

### 5.2 运维最佳实践
💡 <strong>建议</strong>：在生产环境中，建议定期监控 `appliedLatency` 指标。如果延迟持续升高，需检查源端日志生成速度或目标端数据库写入性能。同时，<strong>务必确保 `flysync.ini` 中的密码使用占位符或加密存储</strong>，避免明文泄露。

💡 <strong>建议</strong>：若遇到 RMI 端口（默认 1099）被占用的情况，请在 `flysync.ini` 中修改 `proxyClientRmiPort` 为其他空闲端口，并确保防火墙放行该端口。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
