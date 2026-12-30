# 金仓数据库生态｜Kingbase FlySync异构数据同步实操指南

本文档旨在为DBA和运维工程师提供一套<strong>可落地的[金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）部署与配置指南</strong>。通过本文，读者将掌握从环境准备、安装部署、参数配置到故障排查的完整链路，确保在异构环境（如Oracle/MySQL至KingbaseES）中快速搭建高可靠的数据同步链路。

## 1. 操作目标

### 1.1 适用场景
本文档适用于需要将异构数据源（如Oracle、MySQL、SQL Server等）的数据实时或增量同步至金仓数据库（KingbaseES）的场景。KFS作为独立于数据库运行的数据同步软件，不承载业务数据存储与查询，专注于提供<strong>亚秒级延迟</strong>的数据同步能力。

### 1.2 预期成果
完成本文档操作后，您将实现以下目标：
- 成功部署KFS服务，并通过端口连通性验证。
- 配置基于对象级或字段级的<strong>按需定制同步</strong>，实现数据过滤与转换。
- 验证同步链路的实时性与数据一致性，确保事务级完整性。

## 2. 环境准备

### 2.1 系统与环境要求
确保源端与目标端网络互通，且防火墙已开放KFS所需的通信端口。KFS支持多种主流数据库及数据源（包括关系型数据库、开源数据库、云数据库、消息队列等）作为源或目标端。

### 2.2 前置检查清单
在开始安装前，请确认以下事项：
- <strong>Java环境</strong>：确保安装用户已安装兼容版本的JDK。
- <strong>权限检查</strong>：安装目录需具备读写权限，建议以非root用户（如`kfs_user`）执行安装。
- <strong>端口规划</strong>：确认以下端口未被占用：
  - RMI端口（默认 <strong>11000</strong>）
  - Kufl端口（默认 <strong>3112</strong>）
  - 管控平台端口（默认 <strong>8089</strong>）
  - 服务中心端口（默认 <strong>8090</strong>）
  - 比对服务端口（默认 <strong>8091</strong>）

## 3. 安装部署

### 3.1 安装目录与基础配置
1. 解压KFS安装包至指定目录。
2. 在安装用户的 `$HOME` 目录下创建 `flysync.ini` 配置文件。

<strong>预期结果</strong>：`flysync.ini` 文件生成，包含基础安装路径与端口配置。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
kufl-port=3112
```

### 3.2 关键端口配置说明
- <strong>RMI端口 (11000)</strong>：用于服务间远程调用通信。
- <strong>Kufl端口 (3112)</strong>：用于源端日志解析与数据捕获。
- ⚠️ <strong>警告</strong>：若端口冲突，请勿直接修改为其他默认值（如8088），需根据实际环境自定义端口，并确保防火墙规则同步更新。

### 3.3 安装验证
1. 执行配置校验：
   ```bash
   fspm validate
   ```
2. 执行安装：
   ```bash
   fspm install
   ```
3. 复制 `license.dat` 至安装目录。
4. 启动服务：
   ```bash
   replicator start
   ```

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，应看到 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志。

## 4. 配置步骤

### 4.1 角色与主从配置
在 `flysync.ini` 中定义源端（Master）与目标端（Slave）的角色。

```ini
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
datasource-mysql-conf=<my.cnf 路径>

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

<strong>预期结果</strong>：系统识别源端为MySQL，目标端为KingbaseES，并建立主从关系。

### 4.2 数据源连接配置
确保 `replication-user` 拥有足够的权限以读取源端日志并写入目标端。对于KingbaseES目标端，需确保 `kingbase.conf` 中配置了适当的连接参数。

### 4.3 同步范围与过滤规则
默认情况下，KFS可能同步所有表。为实现<strong>按需定制同步</strong>，需配置过滤规则。

```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
- `flysync.*` 表示同步 `flysync` 库下的所有表。
- 支持正则表达式，可精确到特定表或字段。

<strong>验证方法</strong>：在源端创建测试表并插入数据，观察目标端是否仅同步指定表的数据。

### 4.4 高级特性配置（可选）
企业版支持更多高级特性，如：
- <strong>大事务分片</strong>：优化大事务同步性能。
- <strong>无主键表虚拟主键</strong>：解决无主键表的同步难题。
- <strong>DDL过滤</strong>：忽略特定DDL操作。

## 5. 验证测试

### 5.1 服务状态检查
确保所有同步进程状态为 `ONLINE`。

### 5.2 同步链路连通性测试
1. 在源端执行DML操作（INSERT/UPDATE/DELETE）。
2. 观察目标端数据变化。
3. 检查同步延迟，KFS最小延迟可达 <strong>50ms</strong>。

<strong>验证方法</strong>：使用 `fsrepctl status` 查看 `appliedLatency` 字段，确认延迟在预期范围内。

### 5.3 数据一致性校验
KFS支持数据校验功能。建议在生产环境启用定期校验，确保源端与目标端数据一致。

## 6. 常见问题

### Q: KFS支持哪些数据库之间的异构同步？
A: KFS支持广泛的异构同步，包括多种主流数据库及数据源。具体版本支持请参考官方技术资料。

### Q: 安装KFS时，默认的RMI和Kufl端口是多少？如果冲突怎么办？
A: 默认RMI端口为11000，Kufl端口为3112。如果冲突，需在 `flysync.ini` 中修改 `rmi-port` 和 `kufl-port` 参数，并重启服务。

### Q: 如何只同步特定的表或字段，而不是全表同步？
A: 使用 `replicator.filter.replicate.do` 参数指定同步范围，例如 `flysync.table_name`。同时支持正则表达式过滤和对象/字段级定制。

### Q: KFS的同步延迟是多少？如何优化性能？
A: 最小同步延迟为50ms。性能优化建议包括：启用多核/多线程并行解析/入库、使用小事务合并入库、启用传输压缩、合理设置资源配额，并监控CPU占用率（应<5%）。

### Q: 如果同步过程中网络中断，数据会丢失吗？
A: KFS支持断点续传和自动恢复功能。在网络中断恢复后，同步进程会自动从断点处继续，确保数据一致性，不会丢失已捕获的事务数据。

## 7. 最佳实践

### 7.1 性能优化建议
- <strong>并行化配置</strong>：利用多核/多线程并行解析/入库，提升吞吐量。
- <strong>资源配额</strong>：设置合理的资源配额，避免同步进程占用过多CPU（建议<5%）。
- <strong>传输压缩</strong>：启用传输压缩，减少网络带宽占用。

### 7.2 高可用架构建议
- <strong>双向同步</strong>：配置双向同步，实现双活容灾。
- <strong>断点续传</strong>：确保启用断点续传，以应对网络波动。
- <strong>自动恢复</strong>：配置自动恢复参数（如 `repl_auto_recovery_max_attempts=30`），提高系统韧性。

💡 <strong>建议</strong>：在生产环境中，建议定期执行数据校验，并结合监控工具（如可视化监控平台）实时观察同步状态，以便及时发现并处理潜在问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
