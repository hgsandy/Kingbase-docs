# 金仓数据库生态｜Kingbase FlySync数据同步软件安装部署实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/5b7f76b3-9d24-4807-819e-68390b678787.webp)

本文旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师提供一份从安装包解压、配置修改到服务启动验证的完整实操指南。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，其安装过程主要依赖命令行操作与配置文件调整。

<strong>操作目标</strong>：完成KFS软件在Linux环境下的解压、基础配置、License激活及服务启动，确保同步服务状态正常。
<strong>适用环境</strong>：Linux操作系统（如CentOS、RedHat等），需具备root或具备sudo权限的安装用户（如 `flysync`）。

## 1. 环境准备

在安装KFS之前，需确保服务器满足基本运行条件。虽然KFS不依赖特定的数据库内核，但需确保网络连通性及资源充足。

### 1.1 系统与依赖要求
KFS基于Java开发，需确保服务器已安装JDK。建议JDK版本为8或11，具体版本兼容性建议向厂商确认。同时，需确保安装目录所在磁盘有足够的空间用于存放日志和临时数据。

### 1.2 前置检查清单
- <strong>用户权限</strong>：建议使用专用用户（如 `flysync`）进行安装，避免使用root直接运行，以符合最小权限原则。
- <strong>端口占用</strong>：检查默认端口是否被占用。KFS管控平台默认HTTP端口为 <strong>8089</strong>，服务中心默认端口为 <strong>8090</strong>，比对服务默认端口为 <strong>8091</strong>。此外，RMI端口默认 <strong>11000</strong>，KUFL端口默认 <strong>3112</strong>。
- <strong>网络连通</strong>：确保源端与目标端数据库之间的网络互通，特别是同步端口（如MySQL的3306、Kingbase的54321等）可访问。

## 2. 安装部署

KFS采用解压即用的部署模式，无需运行复杂的安装脚本。

### 2.1 安装包准备与解压
1. 下载KFS安装包，例如 `KingbaseFlySync-V002R002C004B20230216-replicator.tar.gz`。
2. 将安装包上传至安装用户（如 `flysync`）的主目录。
3. 执行解压命令，将文件解压到当前用户目录下。

```bash
# 示例：解压安装包到当前用户家目录
tar -zxf KingbaseFlySync-V002R002C004B20230216-replicator.tar.gz -C ~flysync
```

<strong>预期结果</strong>：解压后，在 `~flysync` 目录下生成KFS的安装目录（如 `flysync` 或 `KFS`）。

### 2.2 License上传与激活
KFS需要有效的License文件才能启动服务。
1. 获取有效的 `license.dat` 文件。
2. 将 `license.dat` 复制到KFS的安装目录下。

⚠️ <strong>警告</strong>：若未放置有效的License文件，服务启动后将无法正常工作或立即停止。

### 2.3 启动同步服务
KFS的服务启动由 `fspm` 工具管理，而非直接运行 `start.sh`。

1. 进入安装目录。
2. 执行安装初始化命令，该命令会更新环境变量配置。

```bash
# 进入安装目录
cd ~/flysync

# 执行安装初始化（更新profile-script）
./fspm install
```

<strong>预期结果</strong>：命令执行成功，无报错信息，系统提示安装完成。

## 3. 配置步骤

KFS的核心配置集中在 `flysync.ini` 文件中。该文件位于安装目录的 `conf` 子目录下。

### 3.1 核心配置文件 `flysync.ini` 详解
使用文本编辑器打开 `conf/flysync.ini`，需配置 `[defaults]` 公共段及具体的源/目标端服务段。

<strong>关键配置项说明</strong>：
- <strong>`install-directory`</strong>：KFS的安装路径，需与实际路径一致。
- <strong>`rmi-port`</strong>：RMI通信端口，默认 <strong>11000</strong>。
- <strong>`role`</strong>：服务角色，如 `master`（源端）或 `slave`（目标端）。
- <strong>`master`</strong>：主节点IP地址。
- <strong>`replication-host`</strong>：源数据库或目标数据库的IP地址。
- <strong>`replication-port`</strong>：数据库端口，如MySQL默认3306，Kingbase默认54321。
- <strong>`kufl-port`</strong>：KUFL通信端口，默认 <strong>3112</strong>。

### 3.2 关键参数配置示例
以下是一个典型的异构同步配置片段，包含源端MySQL和目标端Kingbase的配置。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群配置（若启用HA需配置，否则可留空或按实际）
repl_ha_cluster_mode=false

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<your_password>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true

[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<your_password>
datasource-type=kingbase
```

<strong>💡 建议</strong>：配置 `replication-password` 时，建议使用占位符或环境变量，避免明文硬编码在配置文件中，以提高安全性。

### 3.3 版本适配性提示
KFS的版本序列与数据库产品相互独立。配置时，请确保 `datasource-type` 与实际的源/目标数据库类型一致。对于异构同步，需确保目标端数据库已创建对应的同步用户，并赋予相应权限。

## 4. 验证测试

配置完成后，需启动服务并验证状态。

### 4.1 服务启动
使用 `fspm` 工具启动同步服务。

```bash
# 启动同步服务
./fspm start
```

### 4.2 服务状态检查
启动后，使用 `fsrepctl` 命令检查服务状态。

```bash
# 查看服务状态
./fsrepctl services
```

<strong>预期结果</strong>：
- 输出列表中，对应服务的 `state` 字段应显示为 <strong>`ONLINE`</strong>。
- 若显示 `OFFLINE` 或 `ERROR`，则启动失败。

<strong>💡 建议</strong>：可以使用 `fsrepctl wait -state ONLINE -limit 60` 命令等待服务启动完成，超时则返回错误。

### 4.3 基础连通性测试
- 检查 `state: ONLINE` 后，观察日志文件 `fsrepsvc.log` 和 `replicator-user.log`，确认无连接报错。
- 确认 `appliedLastSeqno` 字段是否在增长，表明数据正在同步。

## 5. 常见问题

### Q: 服务启动失败，如何排查？
A: 首先检查 `fsrepsvc.log` 和 `failure_record_file.log` 日志文件。常见原因包括：License无效、端口被占用、数据库连接信息错误（IP/端口/账号密码）。确保 `flysync.ini` 中的 `replication-host` 和 `replication-port` 正确无误。

### Q: `state` 显示 `ERROR` 怎么办？
A: 查看 `replicator-user.log` 中的详细错误堆栈。常见错误包括：源库日志未开启（如MySQL的binlog）、目标库表结构不一致、或同步用户权限不足。根据日志提示修正配置或数据库设置后，重启服务。

### Q: 如何修改默认端口？
A: 在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port`，在具体的服务段（如 `[mysql_master]`）中修改 `kufl-port` 或 `replication-port`。修改后需重启服务生效。注意防火墙需放行新端口。

### Q: License文件放错位置会导致什么？
A: 若 `license.dat` 未放置在安装目录下，服务启动时会因无法验证授权而失败，状态可能为 `OFFLINE` 或在日志中提示License错误。请确保文件名为 `license.dat` 且位于安装根目录。

### Q: 异构同步中，源库和目标的驱动如何配置？
A: KFS通常内置了主流数据库的驱动。若使用非主流数据库，需在 `flysync.ini` 中指定驱动路径或通过类加载机制配置。具体兼容性建议联系厂商确认。

## 6. 最佳实践

### 6.1 配置文件备份规范
在修改 `flysync.ini` 前，务必备份原文件。建议采用版本控制工具（如Git）管理配置文件，以便在配置错误时快速回滚。

### 6.2 安全加固建议
- <strong>最小权限</strong>：KFS运行用户不应具有root权限，仅授予安装目录及日志目录的读写权限。
- <strong>密码管理</strong>：避免在配置文件中明文存储数据库密码，可使用加密配置或外部密钥管理服务。
- <strong>端口隔离</strong>：确保KFS的管控端口（8089/8090/8091）和同步端口（11000/3112等）仅对授权网段开放。

<strong>💡 建议</strong>：定期监控 `fsrepsvc.log` 中的错误日志，建立告警机制，以便在同步中断或延迟过高时及时发现并处理。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
