# 金仓数据库生态｜Kingbase FlySync异构数据同步：部署实操指南

![文章示意图](https://ewidget.top/media/ce02fe526d80d9b74b8a1e36.png)

本文档旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师提供从0到1的实操指南。KFS 是一款面向异构数据平台的实时/增量数据同步软件，支持多种同步拓扑、断点续传、数据一致性校验及可视化管控。

<strong>操作目标</strong>：完成KFS服务的安装、源/目标端连接配置、同步任务创建及高可用验证。
<strong>适用环境</strong>：Linux操作系统，已安装JDK环境，具备源端（如多种主流关系型数据库）与目标端（如金仓数据库）的数据库连接权限。

## 1. 环境准备

### 1.1 系统与环境要求
KFS 基于Java开发，请确保运行环境满足以下基础要求：
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7/8, Ubuntu 18.04+）。
- <strong>Java环境</strong>：安装JDK 8或更高版本，确保 `JAVA_HOME` 环境变量配置正确。
- <strong>磁盘空间</strong>：建议预留至少 10GB 空间用于安装及日志存储，KUFL中间文件存储路径需根据同步数据量规划。

### 1.2 网络与端口规划
部署前需规划并开放以下端口，确保防火墙策略允许通信：
- <strong>RMI端口</strong>：默认 <strong>11000</strong>（用于服务间通信，可自定义）。
- <strong>KUFL端口</strong>：默认 <strong>3112</strong>（用于日志解析与传输，可自定义）。
- <strong>管控平台端口</strong>：默认 <strong>8089</strong>（Web管理界面）。
- <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
- <strong>比对服务端口</strong>：默认 <strong>8091</strong>。
- <strong>数据库端口</strong>：确保KFS服务器能访问源端和目标端的数据库监听端口。

⚠️ <strong>警告</strong>：请勿将 8088 配置为默认端口，官方无此默认值设定。若使用高可用（HA）模式，需额外规划 HA 相关端口（如示例中的 8081）。

### 1.3 前置检查清单
- [ ] 确认源端和目标端数据库版本在支持范围内（具体兼容性建议联系厂商确认）。
- [ ] 创建专用的同步用户，并授予相应的读取/写入权限。
- [ ] 检查源端数据库归档日志模式是否开启（针对Oracle等需解析日志的源库）。
- [ ] 确保服务器时区一致，避免时间戳解析错误。

## 2. 安装部署

### 2.1 下载与解压安装包
从官方渠道获取KFS安装包（通常为 `.tar.gz` 或 `.zip` 格式）。
```bash
# 示例：解压安装包至指定目录
tar -zxvf KingbaseFlySync-<version>.tar.gz -C /opt/kfs/
```

### 2.2 初始化安装目录结构
进入解压后的安装目录，初始化配置文件。
```bash
cd /opt/kfs/install
# 复制默认配置模板
cp flysync.ini.template flysync.ini
```

### 2.3 启动 KFS 服务
KFS 采用 Master/Slave 架构。需根据角色分配IP地址、服务名及角色。
1. 编辑 `flysync.ini`，配置 `[defaults]` 及对应源端/目标端的服务段。
2. 执行安装命令：
```bash
# 执行安装，更新环境变量
./fspm install
```
3. 复制 `license.dat` 至安装目录。
4. 启动服务：
```bash
# 启动 replicator 服务
replicator start
```

### 2.4 验证点：服务进程检查与端口监听确认
启动后，需验证服务是否正常运行。
```bash
# 检查服务状态
fsrepctl services
# 或
fsrepctl -service <服务名> status
```
<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。同时使用 `netstat -tlnp | grep <端口号>` 确认 RMI (11000) 和 KUFL (3112) 端口处于 LISTEN 状态。

## 3. 配置步骤

### 3.1 配置源端数据库连接
在 `flysync.ini` 中配置源端（Master）连接信息。
```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<密码>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 指定JDBC驱动路径（若需）
jdbc-driver-path=/path/to/mysql-connector.jar
```
<strong>关键参数</strong>：
- `datasource-type`：指定源库类型（如 mysql, oracle, kingbase）。
- `replication-host/port/user/password`：源库连接信息。

### 3.2 配置目标端数据库连接
配置目标端（Slave）连接信息。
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
replication-password=<密码>
datasource-type=kingbase
```

### 3.3 创建同步任务与参数调优
KFS 支持一对一、一对多、多对一及级联拓扑。
- <strong>拓扑选择</strong>：在管控平台或通过配置 `members` 列表定义拓扑结构。
- <strong>关键参数调优</strong>：
  - <strong>并行度</strong>：启用多线程并行解析/入库以提升性能。
  - <strong>事务处理</strong>：启用“小事务合并入库”和“大事务分片”，避免大事务导致同步延迟或中断。
  - <strong>压缩传输</strong>：启用 KUFL 中间文件存储/传输压缩，节省带宽。

⚠️ <strong>警告</strong>：配置 DDL 同步时，务必设置过滤规则（如 `replicate` 过滤器），避免生产环境不必要的结构变更导致同步异常。

### 3.4 验证点：配置语法校验与连通性测试
在启动同步前，务必进行配置校验。
```bash
# 校验 flysync.ini 配置合法性
fspm validate
```
<strong>预期结果</strong>：命令执行无报错，输出显示配置校验通过。

## 4. 验证测试

### 4.1 启动同步任务与观察控制台
启动同步任务后，通过管控平台观察实时状态。
- 登录管控平台（默认端口 8089）。
- 查看“实时同步速度”、“同步成功率”及“延迟TOP10”。

### 4.2 数据一致性初步校验
- <strong>行数比对</strong>：对比源端和目标端关键表的行数。
- <strong>抽样检查</strong>：随机抽取部分数据，比对关键字段内容。

### 4.3 高可用与断点续传测试
模拟主节点宕机或网络中断，验证恢复能力。
1. 模拟主节点故障。
2. 观察从节点是否自动接管（若配置了HA）。
3. 恢复主节点后，确认同步是否从断点处继续，而非全量重传。
<strong>关键指标</strong>：<strong>同步延迟应保持在50ms级</strong>，<strong>源系统CPU占用率应在5%以内</strong>。

### 4.4 性能基线确认
- <strong>延迟监控</strong>：确认 `appliedLatency` 指标稳定。
- <strong>吞吐量观察</strong>：确认 `appliedLastSeqno` 持续增长。
- <strong>资源占用</strong>：监控源端 CPU 使用率，确保不超过 5%。

## 5. 常见问题

### Q: KFS 安装后，如何确认服务已正常启动且端口监听正确？
A: 检查进程是否存在；使用 `netstat` 或 `lsof` 确认 RMI 端口（默认11000）和 KUFL 端口（默认3112）处于 LISTEN 状态。同时执行 `fsrepctl services` 查看 `state: ONLINE`。

### Q: 配置源端数据库时，JDBC 驱动包应该放在哪里？如何指定？
A: 通常需将对应数据库的 JDBC jar 包放入 KFS 的 lib 目录或指定路径，并在 `flysync.ini` 配置文件中通过 `jdbc-driver-path` 或类似参数指定全限定类名及 jar 包路径。

### Q: 同步过程中出现“大事务”导致超时或中断，该如何配置？
A: 在同步任务配置中启用“大事务分片”或“长事务处理”选项；调整事务合并入库参数，或增加超时时间配置。建议启用小事务合并入库以优化性能。

### Q: 如何验证源库和目标库的数据是否完全一致？
A: 使用 KFS 内置的“数据一致性校验”功能，配置校验规则（全表/抽样/分区），执行校验任务并查看修复报告；也可通过源/目标库 SQL 查询行数及关键字段哈希值进行人工比对。

### Q: 如果主节点宕机，从节点能否自动接管？断点续传是如何工作的？
A: KFS 支持高可用与自动恢复。主备切换后，同步软件故障恢复后支持断点续传，即从上次检查点（Checkpoint）继续同步，无需全量重传。需确保 KUFL 中间文件存储路径一致或已同步。

## 6. 最佳实践

### 6.1 生产环境网络与防火墙优化建议
- 确保 KFS 服务器与源/目标库之间的网络低延迟、高带宽。
- 防火墙仅开放必要端口（RMI, KUFL, 管控端口），禁止不必要的访问。

### 6.2 高并发场景下的并行解析与资源配额配置
- 启用多线程并行解析/入库，提升吞吐量。
- 配置资源配额（Resource Quota），防止同步进程占用过多源端资源（如CPU、IO）。

### 6.3 数据一致性校验任务的自动化策略
- 配置定时校验任务（如每日凌晨低峰期执行）。
- 启用自动修复校验失败任务，或设置出错跳过策略，减少人工干预。

### 6.4 日志分析与故障排查指南
- 关注日志文件：`fsrepsvc.log`、`failure_record_file.log`、`replicator-user.log`。
- 若同步中断，检查 `failure_record_file.log` 获取具体错误原因。
- 避免使用 `flysync.log`，该文件非标准日志文件。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
