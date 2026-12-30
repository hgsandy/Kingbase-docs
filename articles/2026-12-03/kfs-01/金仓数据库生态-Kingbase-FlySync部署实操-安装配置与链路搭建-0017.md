# 金仓数据库生态｜Kingbase FlySync部署实操：安装配置与链路搭建

本文档旨在为DBA和运维工程师提供电科金仓异构数据同步软件Kingbase FlySync（简称KFS）从环境准备、安装部署到链路验证的完整操作指南。KFS是面向异构数据平台间实现实时、增量数据同步的产品，支持异地容灾、数据集中共享及云迁移等场景。通过本文档，您将掌握如何快速搭建同步链路，配置源端与目标端参数，并验证数据同步的一致性与高可用特性。

## 1. 操作目标

### 1.1 适用场景与目标
KFS的核心目标是解决异构数据库之间的数据同步难题。它基于增量日志解析技术，**具备事务级一致性、节点故障自动恢复、断点续传及数据校验能力**。适用于需要保持源端与目标端数据实时一致的各类业务场景，如读写分离、数据仓库汇聚及灾难恢复。

### 1.2 前置条件说明
在开始部署前，请确保已采购KFS软件包，并拥有源端和目标端数据库的相应权限（如读取归档日志、创建同步用户等）。**KFS支持多种主流数据库及数据源**，包括关系型数据库、开源数据库、云数据库及消息队列等，具体兼容性建议参考官方技术资料。

## 2. 环境准备

### 2.1 系统与环境要求
KFS服务端通常部署在Linux x86_64架构的服务器上。请确保操作系统内核版本符合官方支持列表，并预留足够的磁盘空间用于安装程序、日志文件及临时数据缓存。

### 2.2 依赖项与前置检查清单
- **Java环境**：部分组件可能依赖JRE，请检查`java -version`。
- **数据库连接**：确保KFS服务器能通过网络访问源端和目标端的数据库端口。
- **用户权限**：建议使用非root用户（如`kfs_admin`）进行安装和运行，以避免权限冲突。

### 2.3 端口规划与网络检查
防火墙需放行以下关键端口，确保组件间通信正常：
- **RMI端口**：默认11000（实例配置中可自定义，如11003）。
- **KUFL端口**：默认3112（用于增量数据内部传输，用户可自行定义，如4754）。

⚠️ **注意**：请确保所选端口未被其他服务占用，并已在防火墙策略中放行。

## 3. 安装部署

### 3.1 服务端（Master/Slave）安装
KFS的安装流程标准化，主要包含解压、配置验证及初始化服务。

1. **解压安装包**
   将安装包上传至服务器，并解压至指定目录。
   ```bash
   tar -zxvf kfs-installer.tar.gz -C /opt/kfs/
   ```
   **预期结果**：`/opt/kfs/`目录下生成安装文件结构。

2. **编写配置文件**
   在安装用户 `$HOME` 目录下创建 `flysync.ini`。该文件是KFS的核心配置，需包含`[defaults]`及各个服务段（如`[mysql_master]`, `[kes_slave]`）。
   **预期结果**：`flysync.ini`文件创建成功，内容符合语法规范。

3. **校验配置**
   执行`fspm validate`命令，不带任何参数，仅校验`flysync.ini`的语法和逻辑。
   ```bash
   fspm validate
   ```
   **预期结果**：若配置无误，命令返回成功提示；若有误，请根据报错修正配置。

4. **执行安装**
   运行安装命令，将配置写入系统环境。
   ```bash
   fspm install
   ```
   **预期结果**：安装脚本更新`profile-script`（如~/.bash_profile），环境变量生效。

5. **部署License**
   将获取的`license.dat`文件复制到安装目录。
   ```bash
   cp license.dat /opt/kfs/install/
   ```

6. **启动服务**
   启动Replicator服务。
   ```bash
   replicator start
   ```

### 3.2 客户端组件安装
KFS的客户端组件通常随服务端一起部署，或通过`fspm install`自动配置。无需单独下载客户端二进制文件，只需确保`flysync.ini`中定义的服务角色（Master/Slave）正确。

### 3.3 安装后验证
启动服务后，使用`fsrepctl`命令检查服务状态。
```bash
fsrepctl services
```
**预期结果**：应看到关键服务的`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查日志。

## 4. 配置步骤

### 4.1 核心配置文件解析
`flysync.ini`是KFS配置的核心。每个服务段必须包含角色定义、源端信息、复制目标及数据库连接参数。

### 4.2 源端（Extract）配置示例
源端负责采集增量日志。以下配置展示了如何定义一个MySQL源端。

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
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s
```

**预期结果**：源端成功连接数据库，并开始采集增量日志。

### 4.3 目标端（Replicator）配置示例
目标端负责将数据应用至目标库。以下配置展示了如何定义一个KingbaseES目标端。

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
replication-password=<占位符>
datasource-type=kingbase
```

**预期结果**：目标端成功连接KingbaseES，并准备接收数据。

### 4.4 关键参数说明
- **同步范围控制**：`property=replicator.filter.replicate.do=flysync.*` 用于指定同步的Schema或表。
- **恢复参数**：`repl_auto_recovery_max_attempts`默认值为30，`repl_auto_recovery_delay_interval`默认60s，`repl_auto_recovery_reset_interval`默认300s。这些是**示例**值，可根据实际网络状况调整。
- **资源控制**：KFS同步进程对源系统CPU占用率应控制在5%以内，支持资源配额，避免影响业务性能。

## 5. 验证测试

### 5.1 进程与端口验证
检查服务状态和端口监听情况。
```bash
fsrepctl -service <服务名> status
```
**预期结果**：输出中包含`state: ONLINE`。同时使用`netstat -tlnp`确认RMI端口（默认11000）和KUFL端口（默认3112）处于监听状态。

### 5.2 同步链路连通性测试
在源端插入测试数据，观察目标端是否同步。
```sql
-- 源端执行
INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_sync');
```
**预期结果**：在目标端查询`flysync.test_table`，应能立即或极短时间内看到新插入的数据。

### 5.3 数据一致性校验
KFS具备数据校验功能。可通过管控平台查看差异报告，或使用内置校验工具检查源端与目标端的数据一致性。
**预期结果**：校验工具返回一致，或差异为零。

## 6. 常见问题

### 6.1 端口冲突或无法启动
**Q: 启动时提示端口被占用怎么办？**
A: 检查`flysync.ini`中配置的RMI端口（默认11000）和KUFL端口（默认3112）是否与其他服务冲突。修改配置中的端口号，并确保防火墙放行新端口。

### 6.2 数据库连接失败
**Q: 配置了正确的IP和端口，但仍无法连接数据库？**
A: 检查`replication-user`和`replication-password`是否正确。确保该用户在源端和目标端均有足够的权限（如读取日志、写入数据）。同时检查网络连通性。

### 6.3 同步中断与断点续传
**Q: 如果同步过程中源端数据库重启，KFS能恢复同步吗？**
A: 可以。KFS具备高可用特性，支持数据库重启或主备集群切换后的断点续传。同步软件故障后也能自动恢复，并从断点处继续同步，保证数据一致性。

### 6.4 权限不足或报错
**Q: 日志中出现权限拒绝错误？**
A: 检查运行KFS服务的系统用户是否有权限访问安装目录和日志文件。同时检查数据库用户权限，确保`sync_user`拥有必要的DDL/DML权限。

## 7. 最佳实践

### 7.1 性能优化建议
- **并行处理**：建议启用多处理器、多线程并行解析/入库，以提升吞吐量。
- **事务合并**：启用小事务合并入库功能，减少目标端的写入开销。
- **压缩传输**：启用数据传输压缩（含KUFL中间文件），以减少网络负载，尤其适用于跨地域同步场景。

### 7.2 高可用与监控建议
- **可视化监控**：利用KFS提供的可视化监控看板，实时查看同步延迟、吞吐量及队列状态。**最小数据同步延迟可达50ms**，极限同步性能单个数据源日增归档量≤5TB。
- **HA集群配置**：在HA模式下，确保至少2台机器加1个虚拟节点。虚拟节点只参与仲裁，不承载同步。未达到半数节点在线时，HA不会选主，请提前规划节点数量。

💡 **建议**：在生产环境中，务必定期备份`flysync.ini`和`license.dat`，并配置日志轮转策略，避免日志文件占满磁盘。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
