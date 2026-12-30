# 金仓数据库生态｜Kingbase FlySync异构数据同步部署配置实操

本文面向已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，提供从环境准备到链路验证的标准化部署指南。KFS 是一款独立于数据库运行的数据同步软件，不承载业务数据存储与查询，通过解析物理日志实现[异构数据源间的实时增量同步](https://www.kingbase.com.cn/product/details_552_584.html)。本文以 Linux 环境为例，演示如何安装 KFS 并配置源端到目标端的同步链路。

## 1. 操作目标与环境准备

### 1.1 适用场景
本指南适用于建立 <strong>Oracle、MySQL、KingbaseES</strong> 等多种主流数据库及数据源之间的实时数据同步链路。KFS 支持亚秒级 CDC 同步、断点续传及数据校验，适用于异地容灾、数据集中共享、云迁移等场景。

### 1.2 前置检查清单
在开始部署前，请确认以下环境就绪：
- <strong>操作系统</strong>：Linux（如 CentOS 7/8 或麒麟 OS），确保 glibc 等基础依赖库完整。
- <strong>网络连通性</strong>：KFS 服务器需与源库、目标库保持 TCP/IP 连通。
- <strong>端口开放</strong>：
  - <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于加密跟踪文件传输。
  - <strong>管控平台端口</strong>：默认 <strong>8089</strong>。
  - <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
  - <strong>比对服务端口</strong>：默认 <strong>8091</strong>。
  - <strong>RMI 端口</strong>：默认 <strong>11000</strong>。
  - ⚠️ <strong>注意</strong>：请勿将 8088 视为默认端口，具体端口配置需以实际部署规划为准。
- <strong>数据库准备</strong>：
  - 源库需开启归档或日志模式（如 Oracle 归档、MySQL binlog）。
  - 目标库需创建专用的同步用户，并具备读写权限。

## 2. 安装部署实操

### 2.1 解压与目录结构
将安装包上传至服务器指定目录，并解压。

```bash
# 假设安装包名为 kingbase_flysync.tar.gz
tar -zxvf kingbase_flysync.tar.gz
```

<strong>预期结果</strong>：生成 `kingbase_flysync` 主目录，包含 `bin`（可执行文件）、`conf`（配置文件）、`lib`（JDBC 驱动存放处）。

<strong>验证方法</strong>：执行 `ls -l` 确认关键目录存在。

### 2.2 部署 JDBC 驱动
将源库和目标库所需的 JDBC 驱动 jar 包拷贝至 `lib` 目录。

⚠️ <strong>警告</strong>：确保驱动版本与数据库版本严格匹配，避免类加载冲突导致同步失败。

### 2.3 初始化配置与安装
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。根据官方文档规范，<strong>禁止</strong>臆造 `start.sh` 或手动 `export` 环境变量，所有配置应写入 `flysync.ini` 并通过 `fspm` 工具管理。

1. 编写 `flysync.ini`（参考下方配置模板）。
2. 执行校验命令：
   ```bash
   fspm validate
   ```
   <strong>预期结果</strong>：无报错输出，提示配置合法。
3. 执行安装命令：
   ```bash
   fspm install
   ```
   <strong>预期结果</strong>：安装程序更新用户 profile 脚本，生成安装目录结构。

### 2.4 启动服务
复制 `license.dat` 到安装目录，并启动服务。

```bash
# 复制 License
cp license.dat /opt/kfs/install/

# 启动 replicator 服务
replicator start
```

<strong>验证方法</strong>：
执行 `fsrepctl services` 或 `fsrepctl -service replicator status`，确认输出中包含 <strong>`state: ONLINE`</strong>。

## 3. 关键配置步骤

### 3.1 配置文件模板
核心配置文件为 `flysync.ini`。以下是源端（MySQL）到目标端（KingbaseES）的异构同步配置示例：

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
# 同步范围过滤：仅同步 flysync 模式下的所有对象
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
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

### 3.2 关键参数解释
- <strong>同步范围控制</strong>：通过 `property=replicator.filter.replicate.do` 指定同步对象。例如 `flysync.*` 表示同步该模式下的所有表。
- <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts` 等参数用于控制故障后的自动重试策略。
  - ⚠️ <strong>注意</strong>：手册中的 `100/10s/300s` 仅为示例值，实际部署请根据业务容忍度调整，默认值通常为 `30/60s/300s`。
- <strong>HA 配置</strong>：若启用高可用，需配置 `repl_ha_*` 相关参数。
  - <strong>HA 拓扑约束</strong>：源端集群列表与目标端集群列表不得混列。`repl_ha_local_cluster_server_lists` 指向目标端集群，`repl_ha_master_cluster_server_lists` 指向源端集群。
  - <strong>虚拟节点</strong>：HA 至少需要 2 台物理机器加 1 个虚拟节点。虚拟节点的端口应写为 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。

### 3.3 配置 License
将有效的 `license.dat` 文件放置于安装目录。若 License 过期或路径错误，服务将无法启动或同步进程会报错。

## 4. 验证测试

### 4.1 服务状态验证
执行以下命令检查服务状态：
```bash
fsrepctl -service replicator status
```
<strong>预期结果</strong>：输出中 `state` 字段显示为 <strong>`ONLINE`</strong>。若显示 `ERROR` 或 `OFFLINE`，请检查日志。

### 4.2 日志文件检查
KFS 的主要日志文件包括：
- `fsrepsvc.log`：服务核心日志。
- `failure_record_file.log`：失败记录。
- `replicator-user.log`：用户同步日志。

⚠️ <strong>注意</strong>：避免查看不存在的 `flysync.log`。

<strong>验证方法</strong>：
```bash
tail -f /opt/kfs/install/log/replicator-user.log
```
观察是否有 `Commit` 或 `Sync` 成功记录，且无 `Error` 级别报错。

### 4.3 数据同步验证
1. 在源端（MySQL）插入测试数据。
2. 在目标端（KingbaseES）查询该数据。
3. <strong>预期结果</strong>：数据已存在，且延迟在亚秒级（企业版特性）。

<strong>性能参考</strong>：
- <strong>增量同步</strong>：在典型环境下，日增量同步能力约为 <strong>文档给出的吞吐口径B</strong>。
- <strong>全量搬迁</strong>：对外口径为 <strong>200GB/小时</strong>。
- ⚠️ <strong>注意</strong>：性能指标受硬件配置和网络环境影响，上述数据为典型值，不构成线性外推承诺。

## 5. 常见问题与解决

### Q: 连接数据库失败，日志报 Connection refused？
<strong>A:</strong> 检查源库/目标库的 IP、端口是否正确，防火墙是否放行，以及数据库用户权限是否足够。

### Q: 同步延迟高，如何排查？
<strong>A:</strong> 检查网络带宽、源库日志生成速度。KFS 企业版支持资源控制，确保同步进程对源系统 CPU 占用率在 <strong>5%</strong> 以内，避免影响业务。

### Q: 服务重启后，数据是否重复同步？
<strong>A:</strong> KFS 支持 <strong>断点续传</strong>。重启后，服务会自动从上次提交的位点继续同步，不会重复同步已提交的数据。

### Q: 过滤规则不生效，指定表未同步？
<strong>A:</strong> 检查 `property=replicator.filter.replicate.do` 配置语法，确认 Schema/Table 名大小写是否匹配。

### Q: License 加载失败？
<strong>A:</strong> 检查 `license.dat` 文件路径、权限及有效期。确保文件位于安装目录且可读。

## 6. 最佳实践

💡 <strong>建议</strong>：在生产环境中，务必配置 <strong>资源配额</strong>，限制同步进程对源库 CPU 和 I/O 的占用，避免同步任务影响核心业务性能。

💡 <strong>建议</strong>：对于大事务场景，建议使用 <strong>大事务分片</strong> 功能，或调整事务窗口参数，避免长事务阻塞同步链路。

💡 <strong>建议</strong>：部署监控脚本，定期检查 `appliedLastSeqno` 增长情况与 `appliedLatency`，确保同步链路健康。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
