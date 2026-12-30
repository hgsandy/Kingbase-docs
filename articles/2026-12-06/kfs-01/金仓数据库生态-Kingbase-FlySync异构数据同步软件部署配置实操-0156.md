# 金仓数据库生态｜Kingbase FlySync异构数据同步软件部署配置实操

本文档旨在为 DBA 和运维工程师提供一份可落地的部署指南。操作目标是完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的安装、基础配置及链路验证。适用环境为 Linux 操作系统，需具备 root 或 sudo 权限，且源端与目标端网络互通。

## 1. 操作目标

### 1.1 适用场景与目标
KFS 是一款面向异构数据平台的实时、增量数据同步产品，支持多种同步拓扑、断点续传、数据一致性校验及可视化管控。其设计目标包括：
- <strong>实时增量同步</strong>：基于物理日志解析，实现最小 <strong>50ms</strong> 的数据同步延迟。
- <strong>高可用与容错</strong>：支持断点续传，在数据库重启、主备切换或软件故障后自动恢复，连接失败时自动重试 <strong>5 次</strong>。
- <strong>数据一致性</strong>：提供手动、定时及周期性的数据一致性校验与自动修复功能。

### 1.2 前置条件确认
在开始部署前，请确认以下基础条件：
- 源端与目标端数据库版本符合兼容性要求。
- 网络端口通畅，特别是 RMI 端口（默认 11000）和 KUFL 端口（默认 3112）。
- 具备同步账号，拥有源端日志读取权限和目标端 DML/DDL 执行权限。

## 2. 环境准备

### 2.1 系统资源要求
根据性能指标，同步进程对源系统的 CPU 占用率应控制在 <strong>5% 以内</strong>。
- <strong>建议配置</strong>：参考日增归档量 ≤ 5TB 的极限性能，建议服务器至少配置 4C8G 以上资源。
- <strong>资源评估</strong>：具体 CPU 和内存需求需根据实际同步数据量评估。若数据量较大，建议预留更多内存以缓冲日志解析过程。

### 2.2 依赖项与前置检查清单
- <strong>JDK 环境</strong>：确认已安装 JDK 1.8 或更高版本，并配置 `JAVA_HOME`。
- <strong>数据库驱动</strong>：根据源端和目标端类型，准备对应的 JDBC 驱动包。
- <strong>权限检查</strong>：确保安装用户有权限访问 `/opt` 或自定义安装目录。

### 2.3 网络端口规划
需确保以下端口未被占用，并在防火墙中放行：
- <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
- <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于日志解析链路。
- <strong>管控平台端口</strong>：需确认具体版本的 HTTP 端口（常见为 8089 等，以实际安装为准）。

## 3. 安装部署

### 3.1 下载与解压
将安装包上传至服务器，并解压至目标目录。
```bash
# 示例：解压安装包到 /opt/kfs
tar -zxvf KFS_Vxxx.tar.gz -C /opt/kfs/
```
<strong>预期结果</strong>：`/opt/kfs` 目录下出现 `bin`、`conf`、`lib` 等子目录。

### 3.2 安装脚本执行
进入安装目录，执行初始化脚本。
```bash
cd <安装包解压目录>/tools
# 执行安装初始化，具体参数请参考官方安装脚本说明
./install.sh --install-dir /opt/kfs/install
```
⚠️ <strong>警告</strong>：请勿随意修改安装目录结构，否则可能导致服务启动失败。

### 3.3 环境变量配置
安装完成后，需配置环境变量以便全局调用。
```bash
# 编辑 ~/.bash_profile
export PATH=<install-directory>/bin:$PATH
source ~/.bash_profile
```
<strong>预期结果</strong>：执行 `echo <install-directory>` 能正确输出安装路径。

### 3.4 安装结果验证
检查基础服务是否启动。
```bash
# 检查 KFS 基础进程
ps -ef | grep kfs
```
<strong>预期结果</strong>：能看到 KFS 相关的 Java 进程运行。

## 4. 配置步骤

### 4.1 管控平台与服务配置
编辑 `flysync.ini` 或对应配置文件，确认 RMI 和 KUFL 端口。
```ini
[defaults]
rmi-port=11000
kufl-port=3112
```
<strong>预期结果</strong>：端口号与网络规划一致，无冲突。

### 4.2 数据源连接配置
配置源端和目标端的连接信息，包括 IP、端口、用户、密码及数据库类型。
```ini
[source_db]
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<your_password>

[target_db]
datasource-type=kingbase
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<your_password>
```
<strong>预期结果</strong>：配置文件中无语法错误，密码已加密或按规范处理。

### 4.3 同步拓扑与任务配置
KFS 支持一对一、一对多、多对一及级联拓扑。
- <strong>拓扑选择</strong>：在配置中指定 `role=master`（源）和 `role=slave`（目标）。
- <strong>DDL 支持</strong>：启用 DDL 同步功能，确保结构变更实时生效。
- <strong>断点续传</strong>：默认开启，确保故障恢复后从断点继续。

### 4.4 一致性校验配置
配置数据一致性校验任务，保障数据准确。
```ini
[validation]
enable-validation=true
validation-type=periodic
interval=3600s
```
<strong>预期结果</strong>：校验任务按计划执行，发现不一致时触发自动修复或告警。

## 5. 验证测试

### 5.1 服务连通性验证
检查管控平台是否可访问。
- <strong>操作</strong>：浏览器访问 `http://<ServerIP>:<HTTP_Port>`。
- <strong>预期结果</strong>：登录页面正常显示，系统运行天数正常计数。

### 5.2 同步链路启动与监控
启动同步服务并观察状态。
```bash
# 启动同步服务
fsrepctl start

# 查看服务状态
fsrepctl status
```
<strong>预期结果</strong>：服务状态显示为 `ONLINE` 或 `运行中`。

### 5.3 数据一致性初步验证
在源端插入测试数据，观察目标端同步情况。
- <strong>操作</strong>：源端执行 `INSERT`，等待 1-2 分钟。
- <strong>验证</strong>：在管控平台查看“实时同步速度”和“延迟时间 TOP10”。
- <strong>预期结果</strong>：目标端数据同步写入，延迟指标在毫秒级，同步成功率 100%。

## 6. 常见问题

### Q: KFS 部署需要哪些具体的 CPU 和内存配置？
A: 官方文档未明确列出最低硬件配置。建议参考同步进程 CPU 占用率<5% 的性能指标，根据预计同步数据量（如日增≤5TB）评估服务器资源。通常建议至少 4C8G 以上服务器，具体需根据源端数据库负载调整。

### Q: 安装 KFS 时，默认的 RMI 和 KUFL 端口是多少？
A: 默认 RMI 端口为 11000，KUFL 端口为 3112。如果在安装或启动时提示端口冲突，需在配置文件中修改这两个端口号，并确保防火墙放行新端口。

### Q: 如何验证 KFS 安装成功且服务已正常运行？
A: 安装完成后，通过管控平台访问页面检查系统运行天数。同时，通过命令行或监控界面查看同步进程状态是否为“运行中”，并观察“实时同步速度”是否有数据流入。

### Q: KFS 支持哪些具体的异构数据库作为源端或目标端？
A: KFS 支持丰富的异构数据源，包括多种主流关系型数据库及数据源。对于其他具体数据库的支持版本情况，建议查阅对应技术资料或联系技术支持确认。

### Q: 如果同步过程中数据库重启或主备切换，数据会丢失吗？
A: 不会。KFS 支持断点续传。在数据库重启、主备集群切换或同步软件故障后，支持自动恢复。连接数据源失败时会自动重连（重试 5 次），保证数据不丢失。

## 7. 最佳实践

### 7.1 资源隔离与性能优化建议
- <strong>资源隔离</strong>：建议将 KFS 部署在与源数据库不同的服务器上，避免争抢 CPU 和 IO 资源，确保源端 CPU 占用率低于 5%。
- <strong>网络优化</strong>：确保源端与 KFS、KFS 与目标端之间的网络带宽充足，低延迟网络有助于维持 <strong>50ms</strong> 级的同步延迟。

### 7.2 监控与告警配置建议
- <strong>关键指标</strong>：重点监控“实时同步速度”、“延迟时间”和“同步成功率”。
- <strong>告警阈值</strong>：建议设置延迟超过 1 秒或成功率低于 99% 时触发告警，以便及时介入。

### 7.3 故障恢复与断点续传注意事项
- <strong>断点续传</strong>：KFS 的断点续传功能依赖于日志序列号。在配置中确保 `repl_auto_recovery` 相关参数正确设置，以便在故障恢复后自动从断点继续同步，无需全量重传。
- <strong>定期校验</strong>：虽然支持实时同步，但建议定期执行全量一致性校验，以发现并修复潜在的数据不一致问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
