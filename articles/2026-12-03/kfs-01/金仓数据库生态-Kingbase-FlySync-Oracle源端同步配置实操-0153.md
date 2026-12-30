# 金仓数据库生态｜Kingbase FlySync Oracle源端同步配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/aa6afab0-f3c9-4a2e-9035-20dfd51cd4e7.webp)

本文档旨在指导运维工程师和DBA完成<strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)</strong>对接Oracle源端的部署与基础配置。适用场景涵盖Oracle 11g/12c/19c的单实例、RAC集群或DataGuard主备环境下的实时数据同步。通过本文，您将掌握源端Redo日志解析配置、同步范围过滤策略以及链路验证方法，确保数据从Oracle源端高效、准确地同步至目标端。

## 1. 操作目标

本次操作的核心目标是建立一条稳定、低延迟的数据同步链路。KFS企业版全面支持Oracle 11g/12c/19c作为数据源，并兼容RAC、DataGuard等复杂集群架构。在典型部署中（如V001R006C003B20220107版本环境），我们推荐在Oracle源端采用**Redo日志解析**方式。相较于Extract方式，Redo解析能更直接地捕获底层存储引擎的变化，减少了对源端应用层的侵入性，是实现高效CDC（变更数据捕获）的关键。

## 2. 环境准备

在开始安装KFS之前，必须确保Oracle源端满足特定的数据库配置要求。

### 2.1 系统与环境检查
确认源端服务器操作系统版本符合KFS安装要求。检查Oracle数据库版本，确保其为11g、12c或19c。若使用RAC环境，需确认各节点间的时间同步准确，且网络互通。

### 2.2 Oracle源端前置配置
Oracle数据库必须处于归档模式（Archive Mode）。此外，为了支持基于Redo的解析，建议开启补充日志（Supplemental Logging）。虽然KFS能自动处理部分日志解析，但开启补充日志能确保捕获更完整的数据变更信息，避免主键缺失导致的同步异常。

**预期结果**：Oracle数据库处于归档模式，且KFS安装包已解压至目标服务器。

## 3. 安装部署

KFS的安装采用命令行工具 `fspm` 进行标准化部署。请遵循以下标准链路进行安装。

### 3.1 解压与初始化
将安装包解压后，在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

```bash
# 解压安装包（示例）
tar -xzf kfsv001r006c003b20220107.tar.gz

# 进入安装目录
cd /opt/kfs/install
```

### 3.2 配置源端解析参数
在 `flysync.ini` 中配置源端信息。根据官方部署案例，**源端Oracle需明确指定采用Redo方式解析**。

⚠️ **警告**：配置文件中必须包含正确的源端连接信息，且需确保同步用户 `sync_user` 拥有足够的权限读取Redo日志。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA配置项...

[oracle_source]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
# 关键配置：指定使用redo解析
enable-heterogeneous-master=true
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

**预期结果**：`flysync.ini` 文件生成，包含源端Oracle的连接信息及Redo解析标识。

### 3.3 执行安装与启动
使用 `fspm` 工具进行校验、安装并启动服务。

```bash
# 校验配置
fspm validate

# 安装KFS
fspm install

# 复制License文件
cp license.dat /opt/kfs/install/

# 启动Replicator服务
replicator start
```

**验证方法**：执行 `fsrepctl services` 或 `fsrepctl -service replicator status`，检查输出中 `state` 是否为 `ONLINE`。若显示 `ERROR`，请检查 `/opt/kfs/install/logs/fsrepsvc.log` 日志。

## 4. 配置步骤

安装完成后，需精细配置同步范围和端口，以避免资源浪费和端口冲突。

### 4.1 同步范围过滤配置
KFS默认解析所有表对象的DML语句。在生产环境中，这可能导致巨大的网络带宽和CPU开销。必须通过参数指定同步范围。

使用参数 `property=replicator.filter.replicate.do` 进行控制。例如，配置 `flysync.*` 表示仅同步 `flysync` 数据库下的所有表。

```ini
# 在 flysync.ini 的 [oracle_source] 段落下
property=replicator.filter.replicate.do=flysync.*
```

**预期结果**：KFS仅捕获并同步指定库下的表变更，其他无关表的数据变化将被忽略。

### 4.2 端口配置规范
KFS各组件使用特定端口进行通信。请务必使用官方标准端口，避免与测试环境中的非标端口混淆。

- **管控平台默认端口**：**8089**
- **服务中心默认端口**：**8090**
- **比对服务默认端口**：**8091**

⚠️ **警告**：8081并非KFS的标准默认端口，错误配置可能导致服务无法被管控平台正确识别。

**验证方法**：在源端服务器执行 `netstat -tlnp | grep -E '8089|8090|8091'`，确认端口已被KFS服务监听且未被其他进程占用。

## 5. 验证测试

配置完成后，需通过模拟数据变更来验证链路的通畅性。

### 5.1 链路连通性测试
确保KFS源端Agent能正常连接到Oracle数据库。

```bash
# 检查源端捕获服务状态
fsrepctl -service extractor status
```

**预期结果**：服务状态显示为 `ONLINE`，且日志中无连接拒绝错误。

### 5.2 模拟DML操作与验证
在Oracle源端执行简单的DML操作（如INSERT或UPDATE），然后检查KFS的捕获日志和目标端数据。

```sql
-- 在Oracle源端执行
INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_sync');
COMMIT;
```

**验证方法**：
1. 检查 `replicator-user.log`，确认捕获到了该事务的Redo日志。
2. 检查目标端KingbaseES数据库，确认 `flysync.test_table` 中已插入对应数据。
3. 执行 `fsrepctl wait -state ONLINE -limit 60`，等待并确认同步状态稳定。

## 6. 常见问题

### Q：Oracle源端解析模式配置错误怎么办？
A：检查 `flysync.ini` 中的 `datasource-type` 是否为 `oracle`，并确保 `enable-heterogeneous-master` 设置为 `true`。若日志提示解析失败，请确认Oracle归档日志路径及权限是否正确。

### Q：如何限制同步特定的表对象？
A：修改 `property=replicator.filter.replicate.do` 参数。例如，仅同步 `flysync.user_info` 表，可配置为 `flysync.user_info`。若需同步多个表，可使用逗号分隔或通配符（如 `flysync.*_log`）。

### Q：KFS服务端口冲突如何解决？
A：若8089/8090/8091端口被占用，请在 `flysync.ini` 的 `[defaults]` 段落下修改 `rmi-port` 及对应服务的端口配置，并重启KFS服务。确保防火墙放行新端口。

### Q：Oracle RAC环境下配置有何特殊注意项？
A：KFS支持RAC架构。在配置时，需确保所有RAC节点的VIP或SCAN IP均可访问。源端配置中的 `master` 和 `members` 需包含所有相关节点IP。具体部署限制需参考项目专属文档，确保日志访问权限在各节点间一致。

### Q：如何确认KFS支持当前的Oracle版本？
A：KFS企业版支持Oracle 10g/11g/12c/19c。若您的版本在此范围内，通常可直接使用。若为更高或更低版本，建议联系厂商确认兼容性矩阵。

## 7. 最佳实践

💡 **建议**：在生产环境中，务必开启Oracle的补充日志（Supplemental Logging），这能显著减少因主键缺失导致的同步失败风险，提升数据一致性保障。

💡 **建议**：同步范围配置应尽可能细化。避免使用 `*.*` 这种全库同步策略，除非确实需要同步所有对象。精细化的过滤能大幅降低源端Redo日志解析压力和网络传输开销。

💡 **建议**：定期监控Redo日志的解析延迟。通过 `fsrepctl` 命令查看 `appliedLatency` 指标，若延迟持续升高，需检查源端数据库负载或网络带宽瓶颈。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
