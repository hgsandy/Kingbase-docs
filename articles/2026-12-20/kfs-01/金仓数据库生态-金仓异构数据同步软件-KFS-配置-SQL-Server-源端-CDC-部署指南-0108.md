# 金仓数据库生态｜金仓异构数据同步软件 KFS 配置 SQL Server 源端 CDC 部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0150768e-ecc9-44b3-9bf6-f086b42a3abc.webp)

本文旨在指导 DBA 和运维工程师，在 SQL Server 源端完成 CDC（Change Data Capture）功能的部署与配置。通过本文操作，您将掌握基于 SQL Server 日志的在线不停机数据同步链路搭建方法，确保异构数据实时同步或迁移的顺利进行。

## 1. 操作目标与适用环境

本指南的核心目标是完成 SQL Server 源端到 KFS 的 CDC 链路配置。适用环境包括：
- <strong>源数据库</strong>：SQL Server 数据库实例。
- <strong>同步软件</strong>：已安装并配置好的 KFS 环境。
- <strong>适用场景</strong>：异构数据实时同步、在线数据迁移。

<strong>预期结果</strong>：配置完成后，KFS 能够捕获 SQL Server 的增量变更数据，并同步至目标端，对线上业务无显著影响。

## 2. 环境准备

在开始部署前，请确保满足以下前置条件：

1. <strong>系统兼容性</strong>：确认操作系统与 KFS 版本兼容（具体兼容性建议向厂商确认）。
2. <strong>网络连通性</strong>：确保 KFS 源端服务主机与 SQL Server 数据库之间网络互通。
3. <strong>端口开放</strong>：确认防火墙已开放以下端口：
   - SQL Server 默认端口：<strong>1433</strong>
   - KFS RMI 远程访问端口：<strong>11000</strong>
   - KFS KUFL 服务端口：<strong>3112</strong>

<strong>预期结果</strong>：源端数据库运行正常，KFS 服务主机与数据库间通信无阻碍。

## 3. 安装部署：CDC 脚本部署

KFS 自带 SQL Server CDC 部署脚本，位于安装目录下的 `flysync-replicator/extractors/mssql-cdc` 路径中。

### 步骤 3.1：定位 CDC 脚本目录

进入 KFS 安装目录，找到以下关键文件：
- `setupCDC.sh`：用于部署 CDC 功能。
- `setupCDC.conf`：CDC 配置文件。
- `updateCDC.sh`：用于更新 CDC 配置。

<strong>预期结果</strong>：目录下存在上述三个脚本文件。

### 步骤 3.2：执行 CDC 部署脚本

在 SQL Server 源端执行部署脚本：

```bash
# 进入 CDC 脚本目录
cd flysync-replicator/extractors/mssql-cdc

# 执行部署脚本
./setupCDC.sh
```

⚠️ <strong>警告</strong>：此操作将在 SQL Server 中创建 CDC 相关表和作业。尽管设计为在线不停机同步，但建议在维护窗口或低峰期执行，以评估潜在业务影响。

<strong>预期结果</strong>：SQL Server 中生成 CDC 捕获实例及相关系统表。

## 4. 配置步骤

### 步骤 4.1：配置 CDC 参数 (`setupCDC.conf`)

编辑 `setupCDC.conf` 文件，配置 SQL Server 连接信息：

```ini
# 示例配置
db_host=localhost,1433
file_group_size=16GB
```

- <strong>`db_host`</strong>：SQL Server 所在机器地址和端口，默认值为 `localhost,1433`。
- <strong>`file_group_size`</strong>：创建文件组最大值，不指定时默认为 <strong>16GB</strong>。

<strong>验证方法</strong>：检查配置文件语法是否正确，无乱码或格式错误。

### 步骤 4.2：配置 KFS 源端服务参数 (`flysync.ini`)

在 `flysync.ini` 中配置源端数据库连接及 KFS 服务参数。以下为基础配置示例：

```ini
[mysql_master]
# 注意：此处 role 为 master，表示源端
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1433
replication-user=sync_user
replication-password=<占位符>
datasource-type=mssql
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>关键参数说明</strong>：
- <strong>`datasource-type`</strong>：固定设置为 <strong>`mssql`</strong>。
- <strong>`replication-host` / `replication-port`</strong>：对应源端数据库地址和端口。
- <strong>`kufl-port`</strong>：KFS 服务的 KUFL 端口号，默认 <strong>3112</strong>。
- <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts` 默认 <strong>30</strong>，`repl_auto_recovery_delay_interval` 默认 <strong>60s</strong>，`repl_auto_recovery_reset_interval` 默认 <strong>300s</strong>（注：手册中的 100/10s/300s 为示例值，请以实际默认值为准）。

⚠️ <strong>警告</strong>：密码等敏感信息需确保配置文件权限仅对管理员开放（如 `chmod 600 flysync.ini`）。

<strong>验证方法</strong>：启动 KFS 服务前，使用 `fspm validate` 命令校验配置：

```bash
fspm validate
```

<strong>预期结果</strong>：命令执行后无报错，提示配置校验通过。

## 5. 验证测试

### 步骤 5.1：增量数据补偿检查

在启动源端 KFS 服务至 <strong>ONLINE</strong> 状态前，需进行增量数据补偿：

1. 检查 CDC 模式下 `模式名+_+表名+_CT` 表。
2. 删除特定 `eventId` 值的数据，确保同步起点一致。

<strong>预期结果</strong>：避免数据重复或丢失，确保增量同步从正确位置开始。

### 步骤 5.2：服务启动与链路验证

1. 启动 KFS 源端服务：

```bash
replicator start
```

2. 检查服务状态：

```bash
fsrepctl services
```

<strong>预期结果</strong>：服务状态显示为 <strong>`state: ONLINE`</strong>。

3. 检查日志与端口：
   - 查看日志文件 `fsrepsvc.log`，确认 RMI（11000）和 KUFL（3112）端口监听正常。
   - 观察 SQL Server CDC 表是否有新数据写入。
   - 验证目标端是否实时收到变更数据。

## 6. 常见问题

### Q：CDC 脚本执行失败？
A：检查 SQL Server 权限及 `setupCDC.conf` 中的连接信息是否正确。

### Q：KFS 服务无法启动？
A：检查端口冲突（11000/3112）及 `flysync.ini` 参数格式是否正确。

### Q：同步数据缺失？
A：检查是否执行了增量数据补偿（清理特定 `eventId`），并确认 CDC 捕获作业是否运行。

### Q：SQL Server 版本不支持？
A：具体支持的 SQL Server 版本列表需参考最新版 KFS 官方兼容性矩阵。

### Q：基于 SQL Server 的 CDC 同步会对线上业务产生显著影响吗？
A：基于数据库增量日志同步，设计上是针对线上业务无影响的在线同步方案。

## 7. 最佳实践

💡 <strong>建议</strong>：
- <strong>安全配置</strong>：严格限制 `flysync.ini` 和 `setupCDC.conf` 的文件权限，防止敏感信息泄露。
- <strong>监控维护</strong>：定期监控 SQL Server CDC 表大小及 `file_group_size` 设置，避免磁盘写满。
- <strong>版本管理</strong>：在升级 KFS 或 SQL Server 前，务必进行全量备份和兼容性测试。

<strong>预期结果</strong>：通过规范配置与监控，确保同步链路的稳定运行。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
