# 金仓数据库生态｜Kingbase FlySync安装部署实操：从解压到启动

本文旨在为运维工程师提供<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的标准安装与部署指南。操作目标是在Linux环境下，完成从安装包解压、核心配置文件 `flysync.ini` 修改、License 与 JDBC 驱动放置，到服务启动及状态验证的全流程。适用环境为已规划好同步源端和目标端数据库（如多种主流关系型数据库及数据源）的异构数据同步场景。预期结果是 KFS 同步服务进程运行正常，状态显示为 `online`，具备数据捕获与同步能力。

## 1. 环境准备与前置检查

在开始安装前，必须确保目标服务器满足基础运行条件。<strong>严禁使用 root 用户直接运行 KFS 服务</strong>，应创建专用低权限用户（如 `flysync`）以避免权限冲突和安全风险。

1.  <strong>用户与目录规划</strong>：
    创建专用运行用户，并规划安装目录（如 `/opt/kingbase/flysync`）。确保该用户对安装目录拥有完整的读写执行权限。
2.  <strong>依赖项检查</strong>：
    确认操作系统版本及 JDK 版本是否满足 KFS 运行要求。具体 JDK 版本需查阅官方兼容列表，不同版本可能存在差异。
3.  <strong>网络连通性</strong>：
    确保 KFS 服务器与源端数据库、目标端数据库之间的网络连通，且相关端口（如数据库端口、RMI 端口、KUFL 端口等）可达。

## 2. 安装包解压与依赖放置

将 KFS 数据同步软件安装程序上传至指定用户（如 `flysync`）目录下，并执行解压命令。

### 2.1 解压安装包

使用 `tar` 命令将安装包解压至用户主目录或指定安装路径。

```bash
# 示例：解压至 /home/flysync/ 目录
tar -zxvf KingbaseFlySync-V002R002C004B20230216-replicator.tar.gz -C /home/flysync/
```

<strong>预期结果</strong>：目录中出现 `flysync` 或 `flysync-replicator` 等相关子目录及文件。

<strong>验证方法</strong>：执行 `ls -l /home/flysync/` 确认文件结构完整，包含 `bin`、`conf`、`lib` 等标准目录。

### 2.2 放置 JDBC 驱动

若同步目标为 Kingbase 数据库，需将对应的 JDBC 驱动文件拷贝至安装目录下的 `lib` 文件夹。

```bash
# 示例：拷贝 Kingbase JDBC 驱动
cp kingbase8-8.6.0.jar /home/flysync/flysync-replicator/lib/
```

⚠️ <strong>警告</strong>：驱动版本需与目标数据库版本严格匹配，否则可能导致连接失败。若涉及其他数据库（如 Oracle、MySQL 等），请放置对应的 JDBC 驱动。

## 3. 核心配置修改

KFS 的核心配置集中在 `flysync.ini` 文件中。需根据源端和目标端的实际拓扑结构，修改公共参数及基础配置参数。

### 3.1 修改 flysync.ini

编辑安装目录下的 `flysync.ini` 配置文件。关键参数包括 `install-directory`（安装路径）、`rmi-port`（RMI 端口，默认 11000）、`role`（角色）、`master`（源端 IP）、`replication-host`（数据库 IP）等。

以下是一个典型的配置模板示例，包含源端（master）和目标端（slave）的配置段：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# HA 集群配置示例，需根据实际 IP 修改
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
- `rmi-port`：RMI 通信端口，默认 11000。若被占用，可自定义（如 11003），需确保防火墙开放。
- `role`：指定节点角色，`master` 为源端，`slave` 为目标端。
- `master` / `replication-host`：填写源端数据库 IP 地址。
- `repl_auto_recovery_*`：恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册中的其他数值（如 100/10s/300s）仅为示例值，需根据实际情况标注“示例”或调整。

### 3.2 上传 License

将购买的 License 文件（通常为 `.lic` 或 `.key` 文件）拷贝至同步服务安装目录根路径或指定 `license` 子目录。

<strong>验证方法</strong>：确认文件权限正确，且文件名与配置中引用的一致。

## 4. 服务启动与验证

配置完成后，需执行安装校验并启动服务。

### 4.1 校验与安装

使用 `fspm` 工具校验配置文件并执行安装。

```bash
# 进入安装目录
cd /home/flysync/

# 校验 flysync.ini 配置（整行不带参数）
fspm validate

# 执行安装（更新 profile-script 等）
fspm install
```

<strong>预期结果</strong>：校验通过无报错，安装脚本执行成功。

### 4.2 启动服务

复制 License 文件到安装目录后，启动同步服务。

```bash
# 启动 replicator 服务
replicator start
```

<strong>预期结果</strong>：控制台输出启动日志，无报错信息。

### 4.3 状态验证

启动后，检查服务运行状态。

```bash
# 查看服务状态
fsrepctl services
# 或查看特定服务状态
fsrepctl -service replicator status
```

<strong>验证方法</strong>：
- 确认 `state` 字段显示为 `ONLINE`。
- 检查 `appliedLastSeqno` 是否增长，`appliedLatency` 是否在合理范围。
- <strong>注意</strong>：若状态非 `ONLINE`，需检查端口占用、License 有效性及数据库连接配置。日志文件包括 `fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`，不得查找不存在的 `flysync.log`。

## 5. 常见问题排查

### Q: 启动后状态不是 ONLINE，提示 License 错误？
<strong>A</strong>: 检查 License 文件是否已正确拷贝至安装目录，且文件未损坏。确认 License 是否过期或节点绑定信息是否匹配。

### Q: 启动失败，提示端口冲突？
<strong>A</strong>: 检查 `flysync.ini` 中配置的 `rmi-port`（默认 11000）或其他自定义端口是否被其他进程占用。可通过 `netstat -tlnp | grep <port>` 排查。

### Q: 连接源端数据库失败？
<strong>A</strong>: 检查 `flysync.ini` 中的 `master` IP 和端口是否正确，确保源端数据库允许该服务器 IP 连接，且 JDBC 驱动版本兼容。

### Q: 缺少 JDBC 驱动报错？
<strong>A</strong>: 确认目标数据库类型，并将对应的 JDBC jar 包放入 `<install_dir>/flysync-replicator/lib/` 目录下。

### Q: 权限不足导致启动失败？
<strong>A</strong>: 确保使用专用用户（如 `flysync`）运行，且该用户对安装目录拥有读写执行权限，避免使用 root 直接启动（除非配置了安全策略）。

## 6. 最佳实践

- <strong>安全运行</strong>：严禁使用 root 用户直接运行 KFS 服务，应创建专用低权限用户。
- <strong>端口管理</strong>：自定义非默认端口（如 RMI 端口）时，需同步修改防火墙规则及负载均衡配置。
- <strong>日志监控</strong>：定期轮转和归档 KFS 日志文件（`fsrepsvc.log` 等），避免磁盘空间占满导致服务停止。
- <strong>版本兼容</strong>：升级 KFS 或数据库驱动前，务必在测试环境验证兼容性，特别是 JDBC 驱动版本。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
