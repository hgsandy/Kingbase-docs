# 金仓数据库生态｜Kingbase FlySync异构数据源实时同步部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ae2a8f60-6215-46be-9152-0a53ab31e8ec.webp)

电科金仓异构数据同步软件Kingbase FlySync（简称KFS）是一款独立于数据库运行的实时数据同步软件，不承载业务数据存储与查询。本文旨在指导已采购 KFS 的 DBA 和运维工程师，在异构数据源之间完成实时同步的部署、配置与验证。操作目标涵盖同城/异地灾备、数据库平滑迁移、数据集中共享与分发等场景。

## 1. 操作目标与适用环境

本指南适用于具备基础 Linux 运维能力、熟悉多种主流数据库及数据源（如关系型数据库、开源数据库、云数据库、消息队列等）的 DBA 及运维工程师。

<strong>核心目标</strong>：
- 完成 KFS 服务端的安装与基础环境初始化。
- 配置异构数据源的连接信息与同步拓扑。
- 验证同步链路的连通性、数据一致性及性能指标。

<strong>适用环境</strong>：
- 源端与目标端均为多种主流数据库及数据源。
- 网络环境需保证管控节点与数据节点之间的连通性。

## 2. 环境准备

在开始安装前，需确保源端数据库已开启增量日志解析功能，并创建具备 CDC 读取权限的专用同步账号。

### 2.1 系统要求与依赖项

KFS 服务端运行依赖于稳定的操作系统环境。建议部署在 x86_64 或 ARM64 架构的 Linux 服务器上。

- <strong>内存与 CPU</strong>：基础部署建议至少 2 核 CPU 与 4GB 内存，以保障服务进程稳定运行。
- <strong>磁盘空间</strong>：需预留足够的空间用于安装文件、日志记录及临时数据缓冲。

### 2.2 前置检查清单

1. <strong>网络连通性检查</strong>：
   确保 KFS 服务器与源端、目标端数据库服务器之间的端口互通。
   ```bash
   # 示例：检查数据库端口连通性
   telnet <db_host> <db_port>
   ```
   预期结果：连接成功，无超时或拒绝响应。

2. <strong>数据库账号权限预检</strong>：
   源端账号需具备读取增量日志的权限；目标端账号需具备 DML 写入及 DDL 结构变更权限。
   ```sql
   -- 示例：源端授权（具体权限视版本而定）
   GRANT SELECT ANY TABLE TO sync_user;
   GRANT FLASHBACK ANY TABLE TO sync_user;
   ```
   预期结果：账号登录成功，且具备指定权限。

3. <strong>源端日志状态确认</strong>：
   - 关系型数据库：确认处于归档模式。
   - 开源数据库：确认二进制日志格式为行模式。

## 3. 安装部署

KFS 的安装过程标准化，通过命令行工具进行组件管理与安装。

### 3.1 组件安装

1. <strong>解压安装包</strong>：
   将安装包解压至指定目录。
   ```bash
   tar -zxvf KFS_Install_Package.tar.gz -C /opt/kfs/
   ```

2. <strong>编写配置文件</strong>：
   在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件，配置基础服务信息。
   ```ini
   [defaults]
   install-directory=/opt/kfs/install
   profile-script=~/.bash_profile
   rmi-port=11000
   ```

3. <strong>校验与安装</strong>：
   使用校验命令校验配置，随后执行安装。
   ```bash
   # 校验配置
   fspm validate

   # 执行安装
   fspm install
   ```
   预期结果：安装过程无报错，服务目录结构生成完整。

4. <strong>复制 License</strong>：
   将有效的 `license.dat` 文件复制到安装目录。
   ```bash
   cp license.dat /opt/kfs/install/
   ```

5. <strong>启动服务</strong>：
   启动同步服务并检查状态。
   ```bash
   replicator start
   fsrepctl services
   ```
   预期结果：服务状态显示为 `state: ONLINE`。

### 3.2 管控平台初始化

安装完成后，通过 Web 控制台访问管控平台。默认管控平台端口为 8089，服务中心端口为 8090，比对服务端口为 8091。

- <strong>操作</strong>：使用默认管理员账号登录 Web 控制台。
- <strong>验证方法</strong>：成功进入控制台首页，且无证书或连接报错。

⚠️ <strong>警告</strong>：首次登录建议立即修改默认管理员密码，以确保平台安全。

## 4. 配置步骤

配置的核心在于定义源端与目标端的连接信息，并设置同步策略。

### 4.1 数据源连接配置

在 `flysync.ini` 中配置源端和目标端的详细连接参数。

<strong>源端配置示例（以 MySQL 为例）</strong>：
```ini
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
```

<strong>目标端配置示例（以 KingbaseES 为例）</strong>：
```ini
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

### 4.2 同步任务配置

<strong>关键配置：细粒度同步控制</strong>
通过参数 `property=replicator.filter.replicate.do` 指定需要同步的表对象，实现 DML 级别的细粒度过滤。默认解析所有表对象，若需指定特定表，可配置正则表达式或具体表名。
```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
<strong>关键配置：断点续传与恢复</strong>
配置自动恢复参数，确保在数据库重启或软件故障后能自动恢复同步。
```ini
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```
*注：上述参数为默认值，可根据实际场景调整。*

### 4.3 启动同步进程

配置完成后，重启服务以加载新配置。
```bash
replicator restart
```
<strong>验证方法</strong>：
执行状态检查命令，观察进程状态是否为 `state: ONLINE`，并检查日志文件无报错。

## 5. 验证测试

部署完成后，需通过多维度验证确保同步链路稳定。

### 5.1 链路连通性验证

检查日志解析是否正常。
```bash
tail -f /opt/kfs/install/logs/fsrepsvc.log
```
预期结果：日志中无 `ERROR` 级别报错，且能看到持续的日志解析记录。

### 5.2 数据一致性验证

1. <strong>源端操作</strong>：在源端数据库执行 DML 操作（INSERT/UPDATE/DELETE）。
2. <strong>目标端观察</strong>：在目标端数据库查询对应数据，确认数据已实时同步。
3. <strong>一致性比对</strong>：使用 KFS 内置的比对服务（默认端口 8091）进行端到端数据一致性校验。
   ```bash
   # 示例：通过比对服务检查一致性
   # 具体命令需参考比对服务文档
   ```
   预期结果：<strong>端到端事务级数据完整性得到保证</strong>，比对结果无差异。

### 5.3 性能基线确认

监控同步延迟。KFS 具备高性能同步能力，<strong>最小数据同步延迟为 50ms</strong>。
- <strong>验证方法</strong>：在源端执行高频小事务，观察目标端应用延迟。
- <strong>性能指标</strong>：单个数据源日增归档量支持可达 <strong>5TB</strong>，满足大规模增量数据同步需求。

## 6. 常见问题

### Q: 源端日志解析失败怎么办？
A: 检查源端增量日志是否开启，同步账号权限是否充足，以及配置文件中的连接参数是否正确。查看日志文件获取具体错误码。

### Q: 网络中断后同步如何恢复？
A: KFS 支持高容错与断点续传。网络恢复后，服务会自动检测断点并继续同步，<strong>确保数据不丢失</strong>。无需手动重置同步位点。

### Q: 目标端表结构不一致如何处理？
A: 若源端发生 DDL 变更，需确保目标端兼容该 DDL。KFS 支持异构数据源间的 DDL 同步，但建议在测试环境验证 DDL 兼容性后再在生产环境执行。

### Q: 高可用切换过程中数据是否丢失？
A: KFS 支持主备集群切换后的断点续传。在 HA 切换过程中，若配置正确，同步进程会自动重连并续传，<strong>保证数据一致性</strong>。

### Q: 常见端口冲突排查指南？
A: 检查 8089（管控平台）、8090（服务中心）、8091（比对服务）及 RMI 端口（默认 11000）是否被占用。使用 `netstat -tlnp` 查看端口占用情况。

## 7. 最佳实践

### 7.1 生产环境 HA 部署建议

建议启用 KFS-HA 组件，配置源端和目标端的 KFS 集群。通过优先级自动选择主机，实现高可用部署。
- <strong>配置要点</strong>：确保配置文件中的节点列表包含所有集群节点。
- <strong>验证方法</strong>：模拟主节点宕机，观察备节点是否自动接管并显示 `state: ONLINE`。

### 7.2 大表同步的性能优化技巧

- <strong>并行处理</strong>：对于大表，可配置并行抽取和应用进程，提升同步吞吐量。
- <strong>过滤优化</strong>：通过 `property=replicator.filter.replicate.do` 精确指定同步范围，减少不必要的日志解析开销。

### 7.3 监控与告警配置建议

- <strong>日志监控</strong>：配置日志轮转策略，避免日志文件过大影响性能。
- <strong>状态监控</strong>：定期检查服务状态输出，关注应用延迟指标。
- <strong>告警阈值</strong>：建议将同步延迟超过 1 秒或状态变为 `OFFLINE` 时触发告警。

💡 <strong>建议</strong>：在生产环境中，务必定期备份配置文件和许可证文件，以便在故障时快速恢复配置。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
