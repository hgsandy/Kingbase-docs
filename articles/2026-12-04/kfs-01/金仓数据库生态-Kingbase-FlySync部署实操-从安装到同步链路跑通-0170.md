# 金仓数据库生态｜Kingbase FlySync部署实操：从安装到同步链路跑通

本文旨在为运维工程师提供一份可落地的部署指南，帮助读者快速完成电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的安装、配置及验证。通过本指南，您将掌握从解压安装到建立异构数据同步链路的全过程，确保同步链路通畅且性能符合预期。

## 1. 操作目标

本操作适用于已采购KFS的DBA和运维工程师。KFS是一款面向同城/异地容灾、数据共享分发及云迁移场景的[异构数据同步产品](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，支持实时/增量同步，保证事务一致性。

<strong>预期成果</strong>：完成KFS服务的安装部署，配置源端与目标端连接，并在可视化监控看板上确认同步链路状态为“ONLINE”，同步延迟与数据量符合预期指标。

## 2. 环境准备

在开始部署前，需确保运行环境满足基础依赖，并规划好网络端口。

### 2.1 系统依赖与前置检查

KFS部署建议采用Linux环境。需确保安装用户（如`kfs`）拥有足够的磁盘空间用于解压安装包及存储日志数据。建议预留至少20GB以上可用空间，以应对日志滚动及中间文件存储。

### 2.2 网络与端口规划

KFS依赖RMI注册表与KUFL（Kingbase Unified File Layer）进行服务发现与数据交换。需确保防火墙放行以下默认端口：
- <strong>RMI端口</strong>：默认 `11000`。用于服务注册与发现。
- <strong>KUFL端口</strong>：默认 `3112`。用于日志解析与传输。

若生产环境端口被占用，需在配置文件中修改对应端口，并确保源端与目标端网络互通。

### 2.3 异构数据源准备

KFS支持丰富的异构数据源。需提前在源端数据库创建专用的同步账号（如`sync_user`），并授予其读取日志或CDC数据的权限。目标端需确保数据库实例运行正常，且目标库空间充足。

## 3. 安装部署

### 3.1 解压与目录初始化

以安装用户身份登录，解压KFS安装包。

```bash
# 假设安装包为 replicator.tar.gz
tar -zxvf replicator.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：`/opt/kfs/` 目录下生成 `bin`、`conf`、`lib` 等标准目录结构。

### 3.2 JDBC 驱动配置

将源端数据库（如多种主流数据库及数据源）的JDBC驱动JAR包拷贝至KFS的`lib`目录下。

```bash
cp /path/to/mysql-connector-java.jar /opt/kfs/lib/
```

<strong>预期结果</strong>：`lib` 目录下包含对应数据库的驱动文件，确保KFS能加载驱动建立连接。

### 3.3 License 上传与服务启动

将获取的`license.dat`文件复制到安装目录。随后执行安装脚本初始化配置。

```bash
cd <安装包解压目录>/tools
./fspm install
```

<strong>预期结果</strong>：安装脚本执行成功，提示服务安装完成，并在`~/.bash_profile`中写入环境变量。

### 3.4 验证方法：检查进程状态

启动KFS服务并检查状态。

```bash
./fspm start
./fsrepctl services
```

<strong>预期结果</strong>：输出中应看到关键服务（如`replicator`）的 `state: ONLINE`。若显示`OFFLINE`或`ERROR`，需检查日志`fsrepsvc.log`。

## 4. 配置步骤

### 4.1 关键配置文件详解

核心配置文件为`flysync.ini`。需根据实际网络拓扑修改源端与目标端信息。

```ini
[defaults]
install-directory=/opt/kfs/install
rmi-port=11000
kufl-port=3112

[mysql_master]
role=master
master=DB_HOST
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
```

<strong>预期结果</strong>：配置文件语法正确，无拼写错误。

### 4.2 同步范围与过滤规则

通过`property`参数精确控制同步范围，避免全表同步带来的性能开销。

```ini
# 示例：同步 flysync 库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>预期结果</strong>：KFS仅解析指定库表结构的DML语句，减少无效日志解析。

### 4.3 高级特性配置

针对生产环境，建议启用数据压缩与断点续传。

```ini
# 启用KUFL中间文件存储压缩，节省带宽
property=replicator.extractor.compress=true

# 配置自动恢复参数（示例值，实际需根据网络调整）
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

<strong>预期结果</strong>：同步过程中日志传输体积减小，网络中断后能自动重连并续传。

### 4.4 验证方法：配置文件语法检查

在启动服务前，使用校验命令检查配置。

```bash
./fspm validate
```

<strong>预期结果</strong>：输出`Validation passed`，无任何报错信息。

## 5. 验证测试

### 5.1 可视化监控看板状态确认

登录KFS管控平台（默认端口8089），进入监控看板。

<strong>预期结果</strong>：拓扑图中源端与目标端连线为绿色，同步状态显示为 <strong>`state: ONLINE`</strong>，无红色故障标识。

### 5.2 同步链路连通性测试

在源端执行少量DML操作（INSERT/UPDATE/DELETE）。

```sql
INSERT INTO flysync.test_table (id, name) VALUES (1, 'test');
```

<strong>预期结果</strong>：在目标端数据库中能立即或极短时间内查询到该条记录。

### 5.3 数据一致性校验与延迟监控

在监控看板上查看“实时同步速度”与“最大延迟时间”。

<strong>预期结果</strong>：对于企业版，<strong>最小同步延迟可控制在50ms以内</strong>。若延迟过高，需检查源端CPU占用率（应控制在5%以内）及网络带宽。

### 5.4 验证方法：对比源端与目标端数据量

对比源库与目标库的表记录数或最新时间戳。

```sql
-- 源端与目标端分别执行
SELECT COUNT(*) FROM flysync.test_table;
SELECT MAX(update_time) FROM flysync.test_table;
```

<strong>预期结果</strong>：两端数据量一致，目标端最新时间戳与源端差距在秒级以内，证明链路通畅且数据完整。

## 6. 常见问题

### Q: KFS 支持哪些具体的异构数据库作为源端和目标端？
A: KFS 支持丰富的异构数据源，具体列表需参考官方最新兼容性矩阵。通常包括多种主流数据库及数据源，具体以实际部署时的驱动支持为准。

### Q: 部署 KFS 时，默认的 RMI 和 KUFL 端口是多少？如果被占用该如何处理？
A: 默认 RMI 端口为 11000，KUFL 端口为 3112。若被占用，需在配置文件中修改对应端口号，并确保防火墙放行新端口。

### Q: 如何配置只同步特定库或特定表的数据？
A: 通过修改配置文件中的 `property=replicator.filter.replicate.do` 参数来实现。例如，配置为 `flysync.*` 可同步 flysync 库下的所有表 DML，也可指定具体表名进行过滤。

### Q: 如果同步过程中源端或目标端网络中断，KFS 能自动恢复吗？
A: 可以。KFS 支持连接失败自动重连（默认重试 5 次），并支持断点续传和节点故障重启自动恢复，确保数据不丢失。

### Q: KFS 企业版在性能方面有哪些关键指标？对源数据库性能有影响吗？
A: 企业版最小同步延迟为 50ms，极限性能为单个数据源日增归档量 ≤5TB。通过资源配额管理，KFS 同步进程对源系统的 CPU 占用率可控制在 5% 以内，影响极低。

## 7. 最佳实践

### 7.1 资源配额与 CPU 占用控制

在生产环境中，建议开启资源配额限制。KFS 支持将同步进程对源系统的 CPU 占用率控制在 <strong>5% 以内</strong>，避免同步任务抢占业务资源，影响核心业务稳定性。

### 7.2 大事务与长事务处理建议

针对大事务或长事务场景，KFS 支持大事务分片同步与长事务同步。建议配置合理的 `repl_auto_recovery_max_attempts`，确保在事务处理过程中若发生短暂中断，能自动重试而非直接报错。

### 7.3 监控告警策略设置

充分利用可视化监控看板，配置关键指标告警。重点关注 <strong>`appliedLatency`（应用延迟）</strong> 与 <strong>`appliedLastSeqno`（最后应用序列号）</strong>。当延迟超过阈值（如1分钟）或序列号停滞时，应立即触发告警，以便运维人员快速介入排查。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
