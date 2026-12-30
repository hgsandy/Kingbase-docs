# 金仓数据库生态｜Kingbase FlySync基于PostgreSQL源端的单机配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在指导DBA和运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>针对PostgreSQL单机源端的接入配置。通过本文，您可以掌握如何建立KFS与PostgreSQL源端的稳定连接，配置关键的连接参数，以及利用过滤规则精确控制同步范围。

**适用环境**：
- 操作系统：Linux（CentOS/RedHat/Ubuntu等）或 Windows Server。
- 源端数据库：PostgreSQL单机实例。
- 目标端：多种主流数据库及数据源（本文重点聚焦源端配置）。

## 1. 环境准备与前置检查

在开始配置之前，必须确保网络连通性和数据库权限满足要求。**网络连通性是同步链路建立的基础**，请确保KFS服务器能够访问PostgreSQL源端的IP地址及端口。

### 1.1 网络与连通性测试
使用 `telnet` 或 `nc` 命令测试KFS服务器到PostgreSQL源端的连通性：
```bash
# 测试源端IP和端口（默认5432）
telnet <PostgreSQL_IP> 5432
```
若连接成功，屏幕显示空白或连接建立提示；若失败，请检查防火墙策略或PostgreSQL的 `sys_hba.conf` 配置。

### 1.2 创建同步专用用户
为了安全起见，建议创建一个专用的同步用户，并赋予其必要的读取权限。
⚠️ **警告**：请勿使用 `postgres` 超级管理员账号进行同步，以避免误操作风险。

在PostgreSQL中执行以下SQL创建用户（具体权限需求可能因PG版本和CDC实现方式略有不同，通常需具备 `REPLICATION` 权限及目标Schema的 `SELECT` 权限）：
```sql
-- 创建同步用户
CREATE USER sync_user WITH PASSWORD 'REDACTED';

-- 授予目标Schema的读取权限（示例：public schema）
GRANT CONNECT ON DATABASE your_database TO sync_user;
GRANT USAGE ON SCHEMA public TO sync_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO sync_user;

-- 若PG版本支持逻辑复制，可能需要额外权限
-- GRANT REPLICATION TO sync_user;
```

## 2. KFS安装与基础配置

KFS的安装与配置遵循标准流程。安装完成后，核心配置文件为 `flysync.ini`。

### 2.1 安装KFS服务
使用解压后的安装包进行安装。假设安装目录为 `/opt/kfs/install`。
```bash
# 进入安装目录
cd /opt/kfs/install

# 执行安装命令
./fspm install
```
**预期结果**：KFS服务进程启动，RMI端口（默认11000）开始监听。

### 2.2 配置 flysync.ini
编辑 `flysync.ini` 文件，添加或修改源端（PostgreSQL）的配置段。根据官方文档规范，KFS的配置键名有严格规范，请勿使用非官方参数。

```ini
[defaults]
# 基础安装路径
install-directory=/opt/kfs/install
# RMI端口，默认11000
rmi-port=11000

# PostgreSQL源端配置段
[pg_source]
# 角色定义为master（源端）
role=master
# 源端数据库IP
replication-host=DB_HOST
# 源端数据库端口，默认5432
replication-port=5432
# 同步用户
replication-user=sync_user
# 同步用户密码
replication-password=REDACTED
# 数据源类型，标识为PostgreSQL
datasource-type=postgresql
# 启用异构主库支持（针对PostgreSQL作为异构源）
enable-heterogeneous-master=true
```

**关键参数说明**：
- `role=master`：标识该服务实例为数据同步的源端。
- `datasource-type=postgresql`：明确指定源端数据库类型，KFS将加载相应的解析插件。
- `replication-host/port/user/password`：这些参数直接决定了KFS如何连接PostgreSQL。

## 3. 同步范围与过滤配置

KFS允许通过参数精确控制需要同步的表对象，避免全量同步带来的网络和处理压力。

### 3.1 配置同步范围
使用 `property=replicator.filter.replicate.do` 参数来指定同步范围。默认情况下，若未配置此参数，KFS可能解析所有表对象DML。

**示例**：仅同步 `public` 模式下的 `user_info` 和 `order_info` 表。
```ini
[pg_source]
# ... 其他配置 ...
# 指定同步的表对象，支持通配符或具体表名
property=replicator.filter.replicate.do=public.user_info,public.order_info
svc-extractor-filters=replicate
```

**预期结果**：KFS仅捕获并传输指定表的变更数据。

### 3.2 验证过滤规则
在配置完成后，可以通过在源端插入非指定表的数据来验证过滤是否生效。
1. 在PostgreSQL的 `other_table` 中插入数据。
2. 检查目标端数据库。
3. **验证方法**：确认目标端未出现 `other_table` 的新增数据，而 `user_info` 的变更已同步。

## 4. 高可用（HA）集群源端配置注意事项

如果KFS源端部署为HA集群模式，除了基础连接参数外，还需配置集群通信参数。

### 4.1 HA集群参数配置
在 `flysync.ini` 的 `[defaults]` 或特定服务段中，需配置HA相关的集群列表。
⚠️ **警告**：HA配置中的端口和节点ID格式必须严格遵循规范，否则会导致集群脑裂或无法选主。

```ini
[defaults]
# HA集群模式开启
repl_ha_cluster_mode=true
# 源端集群ID
repl_ha_master_cluster_group_id=kfsha_source
# 源端集群服务器列表，格式为 IP:端口::优先级
# 注意：8081为HA示例端口，实际需确保该端口在防火墙中开放
repl_ha_master_cluster_server_lists=DB_HOST:8081::100,DB_HOST:8081::90
```

**关键点**：
- `repl_ha_master_cluster_server_lists` 列出所有源端集群节点。
- 端口 `8081` 是HA集群内部通信的示例端口，区别于管控平台默认端口 `8089` 和服务中心默认端口 `8090`。
- 节点ID格式为 `IP:Port::Priority`，其中优先级数值越大，选主优先级越高。

## 5. 验证与测试

配置完成后，需启动KFS服务并进行全面验证。

### 5.1 启动服务
```bash
# 启动KFS复制服务
replicator start
```

### 5.2 检查服务状态
使用 `fsrepctl` 命令检查服务状态。
```bash
# 查看服务状态
fsrepctl services
```
**预期结果**：
- 源端服务状态应显示为 `state: ONLINE`。
- 若状态为 `ERROR`，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log` 中的错误信息。

### 5.3 端到端同步验证
1. 在PostgreSQL源端插入一条测试记录。
2. 观察KFS日志，确认捕获到该变更。
3. 在目标端查询该记录。
4. **验证方法**：确认目标端数据与源端一致，且 `appliedLastSeqno` 持续增长，`appliedLatency` 在可接受范围内。

## 6. 常见问题 (FAQ)

### Q：连接被拒绝（Connection Refused）怎么办？
A：首先检查PostgreSQL的 `sys_hba.conf` 是否允许KFS服务器的IP访问。其次，确认防火墙是否放行了PostgreSQL的端口（默认5432）以及KFS的RMI端口（11000）。

### Q：同步用户权限不足报错？
A：确保同步用户具备目标Schema的 `SELECT` 权限。如果PostgreSQL版本较高且使用逻辑复制槽，可能还需要 `REPLICATION` 权限。具体权限需求请参考PostgreSQL官方文档及KFS技术资料。

### Q：HA集群节点无法通信？
A：检查HA集群配置中的端口（如示例中的8081）是否在防火墙中开放。确保 `repl_ha_master_cluster_server_lists` 中的所有节点IP和端口可达，且节点ID格式正确。

### Q：如何确认KFS支持当前的PostgreSQL版本？
A：KFS的版本序列与数据库产品独立。具体兼容性建议向厂商确认或查阅对应版本的官方兼容性矩阵。

## 7. 最佳实践

💡 **建议**：
1. **最小权限原则**：同步用户仅授予必要的读取权限，避免使用超级管理员账号。
2. **密码安全**：在 `flysync.ini` 中，建议使用环境变量或加密方式存储密码，避免明文泄露。
3. **监控告警**：对KFS源端服务的 `state: ONLINE/OFFLINE` 状态及同步延迟进行监控，及时发现链路中断。
4. **日志管理**：定期轮转 `fsrepsvc.log` 和 `failure_record_file.log`，避免磁盘占满。

通过上述步骤，您可以完成KFS对PostgreSQL单机源端的配置与验证。对于更复杂的异构同步场景，建议结合具体业务需求调整过滤规则和性能参数。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
