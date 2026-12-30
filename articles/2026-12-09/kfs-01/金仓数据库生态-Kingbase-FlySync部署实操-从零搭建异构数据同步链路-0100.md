# 金仓数据库生态｜Kingbase FlySync部署实操：从零搭建异构数据同步链路

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c7d11dda-dcf8-4735-9911-b96030ea91ac.webp)

本文旨在指导运维工程师与DBA完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的从零部署。通过解析Kingbase xlogical日志，KFS可实现异构数据源（如多种主流关系型数据库、开源数据库及云数据库）到目标端的实时增量同步。本指南涵盖环境准备、安装链路、关键配置及验证方法，确保同步链路<strong>稳定、可观测、高容错</strong>。

## 1. 操作目标与环境准备

### 1.1 操作目标
搭建KFS异构数据同步链路，实现源端到目标端的实时增量同步。重点在于配置同步范围、验证断点续传能力及监控链路健康度。

### 1.2 适用环境
- <strong>源端</strong>：支持多种主流关系型数据库、开源数据库及云数据库。
- <strong>目标端</strong>：KingbaseES（KES）或其他兼容数据库。
- <strong>操作系统</strong>：Linux（CentOS/RedHat等），需确保安装用户具备sudo权限。

### 1.3 前置检查清单
在开始安装前，请确认以下事项：
1. <strong>端口检查</strong>：确保服务器未被占用以下端口：
   - <strong>RMI端口</strong>：默认 `11000`
   - <strong>KUFL端口</strong>：默认 `3112`
   - 管控平台及服务中心端口（具体见部署章节）
2. <strong>权限检查</strong>：KFS服务账号需对安装目录及日志目录拥有读写权限。
3. <strong>网络连通性</strong>：源端与目标端之间网络互通，且目标端数据库端口对KFS服务器开放。

## 2. 安装部署

### 2.1 安装包获取与解压
1. 将KFS安装包上传至服务器。
2. 解压安装包至指定目录（例如 `/opt/kfs`）。

```bash
# 示例：解压至 /opt/kfs
tar -zxvf KFS-*.tar.gz -C /opt/kfs/
```
<strong>预期结果</strong>：`/opt/kfs` 目录下出现 `bin`、`conf`、`lib` 等标准目录结构。

### 2.2 初始化服务配置
KFS的核心配置通过 `flysync.ini` 文件管理。需在安装用户 `$HOME` 目录下创建该文件。

<strong>⚠️ 警告</strong>：若端口与现有服务冲突，请务必在 `flysync.ini` 中修改 `rmi-port` 或 `kufl-port`，否则服务将无法启动。

创建 `flysync.ini` 并配置基础参数：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
repl_ha_cluster_mode=true
# 其他HA相关参数需根据实际集群拓扑配置
```

<strong>验证方法</strong>：
执行 `fspm validate` 命令校验配置文件语法。
```bash
# 进入安装目录执行校验
cd <安装包解压目录>/tools
./fspm validate
```
<strong>预期结果</strong>：无报错信息，提示配置校验通过。

### 2.3 安装与启动
1. 执行安装命令，生成环境变量脚本。
2. 复制 `license.dat` 至安装目录。
3. 启动同步服务。

```bash
# 执行安装
./fspm install

# 复制License
cp license.dat /opt/kfs/install/

# 启动Replicator服务
./replicator start
```

<strong>验证方法</strong>：
使用 `fsrepctl services` 查看服务状态。
```bash
./fsrepctl services
```
<strong>预期结果</strong>：看到 `state: ONLINE`，表示服务已正常启动并监听端口。

## 3. 配置步骤

### 3.1 同步范围配置
默认情况下，KFS可能解析所有表对象的DML。为避免性能浪费，<strong>建议显式指定同步范围</strong>。

修改 `flysync.ini` 中的 `property` 参数：

```ini
[mysql_master]
# 示例：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
若需同步特定表，可配置为 `flysync.table_name`。

<strong>验证方法</strong>：
检查配置文件语法无误，无特殊字符导致的解析错误。

### 3.2 连接与容错配置
KFS支持连接失败自动重连，默认重试次数为5次。此外，支持多线程并行解析和小事务合并入库，以提升吞吐并降低延迟。

```ini
[mysql_master]
# 配置源端连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<your_password>

# 自动恢复参数（示例值，可根据实际调整）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>验证方法</strong>：
模拟网络短暂中断，观察日志 `replicator-user.log` 中是否有重连记录，确认服务未崩溃。

### 3.3 异构源特殊配置（可选）
若源端为Oracle，KFS支持无侵入式远程日志解析。需配置远程日志路径，并可选配置SSL加密连接校验。

```ini
[oracle_source]
role=master
master=DB_HOST
# 配置远程日志解析路径
log-path=/path/to/oracle/archive
# 启用SSL校验（若源端启用SSL）
enable-ssl=true
```

<strong>验证方法</strong>：
测试源端连接连通性，确保KFS能读取到源端日志。

## 4. 验证测试

### 4.1 服务健康检查
访问KFS管控平台（默认端口需根据实际配置确认），查看服务状态。
<strong>预期结果</strong>：确认服务状态为“运行中”，无报错日志。

### 4.2 同步链路连通性测试
1. 在源端执行少量DML操作（INSERT/UPDATE/DELETE）。
2. 在目标端查询对应数据是否实时出现。
3. 查看监控面板中的“实时同步速度”和“同步成功率”。

<strong>预期结果</strong>：目标端数据秒级更新，监控面板显示<strong>同步成功率100%</strong>，延迟在毫秒级。

### 4.3 断点续传与容错验证
1. 停止KFS服务。
2. 在源端插入新数据。
3. 重启KFS服务。

<strong>预期结果</strong>：观察重启后KFS是否自动从断点继续同步，<strong>未丢失数据</strong>，且 `appliedLastSeqno` 持续增长。

## 5. 常见问题 (FAQ)

### Q：KFS 默认监听哪些端口？如果端口被占用如何修改？
A：默认 RMI 端口为 11000，KUFL 端口为 3112。需在 `flysync.ini` 的 `[defaults]` 段中修改 `rmi-port` 或 `kufl-port`，并重启服务。

### Q：如何配置 KFS 只同步特定数据库下的特定表？
A：修改配置文件中的 `property=replicator.filter.replicate.do`，例如设置为 `flysync.table_name` 或 `flysync.*` 来指定范围。

### Q：KFS 是否支持 Oracle 作为源端？如何配置？
A：支持。KFS 支持 Oracle 无侵入式远程日志解析。需配置远程日志路径，并可选配置 SSL 加密连接校验。

### Q：同步过程中服务重启或网络中断，数据会丢失吗？
A：不会。KFS 支持断点续传功能，在服务故障自动恢复或数据库主备切换后，可从断点继续同步，确保数据不丢失。

### Q：如何监控同步链路的健康状态？
A：通过可视化管控平台查看：实时同步速度（条数/分钟）、同步成功率、历史/今日累计数据量、最大延迟时间及 TOP10 延迟表。

## 6. 最佳实践

### 6.1 性能调优
利用多线程并行解析和小事务合并特性提升吞吐。对于高并发场景，建议调整 `repl_auto_recovery_max_attempts` 等参数以平衡恢复速度与稳定性。

### 6.2 监控审计
定期查看历史同步数据量趋势和延迟 TOP10 表，识别瓶颈。KFS提供详细的审计日志，包括 `fsrepsvc.log` 和 `failure_record_file.log`，建议配置日志轮转策略。

### 6.3 一致性保障
定期执行一致性比对，利用自动修复功能处理异常。对于分区表或大表，建议启用分区子表校验和大表分片校验，确保<strong>数据一致性</strong>。

💡 <strong>建议</strong>：在生产环境中，务必启用<strong>断点续传</strong>和<strong>自动重连</strong>功能，并定期备份 `flysync.ini` 及 License 文件，以防配置丢失。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
