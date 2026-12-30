# 金仓数据库生态｜Kingbase FlySync Replicator 安装部署与配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ba1a2830-b83b-4a24-a1fd-a931b58cc56b.webp)

本文旨在指导 DBA 和运维工程师完成 <strong>电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）</strong> 中 Replicator 组件的安装、部署及基础配置。Replicator 是 KFS 实现异构数据实时同步的核心组件，<strong>必须与 Client 部署在同一台物理机或虚拟机，且使用相同的系统账户</strong>。本文覆盖环境准备、解压流程、`flysync.ini` 关键参数设置以及服务验证，确保部署过程规范、高效。

## 操作目标与适用环境

本指南适用于基于主流 Linux 发行版（如 CentOS 7/8, Ubuntu 20.04+）的异构数据同步环境。操作目标是完成 Replicator 组件的本地部署，配置日志代理与通信端口，并确保其与源端 KFS 版本一致，为后续的数据同步任务奠定基础。

<strong>适用前提</strong>：
- 目标服务器已安装 JDK 8 或 JDK 11（具体版本建议参考官方文档，确保 `JAVA_HOME` 环境变量配置正确）。
- 服务器间网络互通，且 `/etc/hosts` 已配置正确的主机名解析。
- 拥有目标服务器的 root 或具有 sudo 权限的管理员账户。

## 环境准备

在开始安装前，请完成以下前置检查，这是确保安装顺利的关键。

### 2.1 创建专用安装用户

出于安全考虑，不建议使用 root 用户直接运行 KFS 服务。请创建专用的 `flysync` 用户。

```bash
# 以 root 身份执行
useradd -m -s /bin/bash flysync
passwd flysync
# 将 flysync 用户加入 sudoers 或赋予必要权限
```

### 2.2 配置主机名解析

确保 `/etc/hosts` 文件中包含所有参与同步的节点 IP 与主机名映射。若使用 FQDN，请确保 DNS 解析正常。

```bash
# 示例：/etc/hosts 内容
DB_HOST source-db-host
DB_HOST target-db-host
DB_HOST flysync-node1
```

### 2.3 检查端口占用

Replicator 默认使用 RMI 端口进行通信，HA 模式涉及特定集群端口。请确保以下端口未被其他进程占用：
- <strong>1099</strong>：`proxyClientRmiPort` 默认值，用于 Client 与 Replicator 通信。
- <strong>8081</strong>：HA 集群示例端口（若启用 HA）。
- <strong>11000/11001</strong>：RMI/JMX 监控端口。

## 安装部署

### 3.1 上传与解压安装包

从官方渠道获取安装包，例如 `KingbaseFlySync-V001R006C003B20220107-replicator.tar.gz`。将文件上传至 `flysync` 用户的 `$HOME` 目录。

```bash
# 切换到 flysync 用户
su - flysync

# 上传文件后，执行解压
tar -zxvf KingbaseFlySync-V001R006C003B20220107-replicator.tar.gz
```

<strong>预期结果</strong>：解压后生成 `flysync` 或类似命名的安装目录，包含 `bin`, `conf`, `lib` 等子目录。

<strong>验证方法</strong>：
```bash
ls -l
# 应看到安装目录及内部结构，确保属主为 flysync
chown -R flysync:flysync ./flysync
```

### 3.2 部署约束确认

⚠️ <strong>警告</strong>：KFS Replicator <strong>必须</strong>与 Client 部署在同一台机器、同一系统账户下。禁止将 Replicator 独立部署在其他服务器，否则会导致通信失败或配置不一致。

确保解压后的目录权限正确：
```bash
chown -R flysync:flysync /opt/kfs/install
chmod -R 755 /opt/kfs/install
```

## 配置步骤

KFS 的核心配置通过 `flysync.ini` 文件完成。该文件位于安装目录的 `conf` 子目录下。

### 4.1 配置文件初始化

定位并编辑 `flysync.ini`：
```bash
cd /opt/kfs/install/conf
vi flysync.ini
```

### 4.2 关键参数配置

根据部署规范，重点配置日志代理目录和 RMI 端口。

```ini
[defaults]
# 安装目录，需与实际解压路径一致
install-directory=/opt/kfs/install
profile-script=~/.bash_profile

# RMI 端口，默认 11000，用于服务间通信
rmi-port=11000

# 日志代理目录，确保 flysync 用户有写权限
proxyLogDir=/opt/kfs/logs

# RMI 端口，Client 连接 Replicator 的端口，默认 1099
proxyClientRmiPort=1099

# 若启用 HA，需配置集群模式
repl_ha_cluster_mode=true
# 示例 HA 配置（请根据实际 IP 修改）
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
replication-password=<请替换为实际密码>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键参数说明</strong>：
- <strong>`proxyClientRmiPort`</strong>：默认值为 <strong>1099</strong>。若端口被占用，请修改为其他空闲端口。
- <strong>`repl_auto_recovery_*`</strong>：恢复参数默认值为 `repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`。手册中的其他数值（如 100/10s）仅为示例，请以实际配置为准。
- <strong>`nodeId` 格式</strong>：在 HA 模式下，格式为 `IP:Port::Sequence`，例如 `DB_HOST:8081::100`。请确保 IP 正确，端口（默认 8081）未被占用，且 Sequence 号唯一。

### 4.3 版本一致性检查

<strong>建议</strong>：Replicator 的安装包版本必须与源端 KFS 版本保持一致。建议使用 C4 版本，且版本号（如 V001R006C003B20220107）应与源端完全对应。版本不一致可能导致协议不兼容，引发同步失败。

## 验证测试

配置完成后，启动服务并验证状态。

### 5.1 服务启动

使用 `fspm` 工具进行安装和启动。

```bash
# 1. 校验配置
/opt/kfs/install/bin/fspm validate

# 2. 执行安装（更新 profile 脚本等）
/opt/kfs/install/bin/fspm install

# 3. 复制 license.dat 到安装目录
cp /path/to/license.dat /opt/kfs/install/

# 4. 启动 replicator 服务
/opt/kfs/install/bin/replicator start
```

### 5.2 状态验证

使用 `fsrepctl` 检查服务状态。

```bash
# 查看服务状态
/opt/kfs/install/bin/fsrepctl services

# 或检查特定服务
/opt/kfs/install/bin/fsrepctl -service replicator status
```

<strong>预期结果</strong>：
- 输出中应包含 `state: ONLINE`。
- 若显示 `OFFLINE` 或 `ERROR`，请检查日志。
- 配合 `appliedLastSeqno` 增长和 `appliedLatency` 确认同步正常。

<strong>验证方法</strong>：
执行 `fsrepctl wait -state ONLINE -limit 60`，等待最多 60 秒直至状态变为 ONLINE。

### 5.3 端口与日志验证

```bash
# 检查 1099 端口是否监听
netstat -tlnp | grep 1099
# 或
lsof -i :1099

# 查看启动日志
tail -f /opt/kfs/logs/fsrepsvc.log
```

<strong>注意</strong>：避免查看 `flysync.log`，正确的日志文件为 `fsrepsvc.log`、`failure_record_file.log` 和 `replicator-user.log`。

## 常见问题

### Q：KFS Replicator 可以部署在与 Client 不同的服务器上吗？
<strong>A：</strong> 不可以。根据部署规范，Replicator 必须与 Client 部署在同一台机器，且使用相同的系统账户，以确保通信效率和配置一致性。

### Q：安装 KFS Replicator 对 JDK 版本有什么具体要求？
<strong>A：</strong> 当前证据未明确指定具体 JDK 大版本，但通常企业级中间件依赖 JDK 8 或 JDK 11。请确保服务器已安装 JDK 并配置好 `JAVA_HOME` 环境变量，且版本与 KFS 官方推荐文档一致。

### Q：`flysync.ini` 中 `proxyClientRmiPort` 的默认值是多少？如果端口被占用怎么办？
<strong>A：</strong> 默认值为 <strong>1099</strong>。如果端口被占用，请在 `flysync.ini` 中修改为其他未被占用的端口，并确保防火墙允许该端口通信。

### Q：Replicator 的安装包版本需要与源端 KFS 保持一致吗？
<strong>A：</strong> 是的，必须保持一致。建议使用 C4 版本，且 Replicator 的版本号应与源端 KFS 版本（如 V001R006C003B20220107）完全对应，以避免协议不兼容问题。

### Q：在 HA 部署模式下，`nodeId` 参数的配置格式是什么？
<strong>A：</strong> 格式通常为 `IP:Port::Sequence`，例如 `DB_HOST:8081::100`。请确保 IP 地址正确，端口（默认 8081）未被占用，且 Sequence 号唯一。

## 最佳实践

💡 <strong>建议</strong>：生产环境中，建议修改默认的 RMI 端口（1099）和 HA 端口（8081），以增强系统安全性，避免默认端口被恶意扫描。

💡 <strong>建议</strong>：定期备份 `flysync.ini` 配置文件，并在修改前进行版本控制。同时，监控日志代理目录（`proxyLogDir`）的磁盘空间，防止日志堆积导致磁盘写满。

💡 <strong>建议</strong>：在启动服务前，务必执行 `fspm validate` 校验配置文件语法，避免因配置错误导致服务启动失败或运行异常。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
