# 金仓数据库生态｜Kingbase FlySync搭建数据共享交换平台：异构同步实操指南

![文章示意图](https://ewidget.top/media/0c1c12003d7659b4f1d67d49.png)

本文旨在指导DBA和运维工程师完成<strong>电科金仓[异构数据同步软件](https://www.kingbase.com.cn/product/details_552_584.html)Kingbase FlySync（简称KFS）</strong>的部署与基础配置，构建一个稳定的异构数据同步链路，用于支持数据共享交换平台的数据实时同步需求。通过解析数据库物理日志，KFS能够实现异构数据平台间的实时、增量数据同步，保证数据不丢失、状态可监控、流转数据量可统计、同步结果可校验。

## 1. 环境准备与前置检查

在开始部署前，必须确保操作系统、网络环境及数据库权限满足KFS的运行要求。KFS支持集中部署（KFS与数据库同机）和分离部署（KFS与数据库异机），兼容中标麒麟、银河麒麟、其他Linux操作系统，以及X86、龙芯、飞腾、鲲鹏等CPU架构。

### 1.1 系统依赖与网络检查
- <strong>资源要求</strong>：确认服务器CPU、内存满足KFS组件（服务中心、管控平台、同步程序）运行需求。
- <strong>网络环境</strong>：确保源数据库、目标数据库与KFS服务器之间的网络互通。需开放以下默认端口：
    - <strong>管控平台</strong>：8089
    - <strong>服务中心</strong>：8090
    - <strong>比对服务</strong>：8091
    - <strong>RMI/JMX端口</strong>：11000/11001
    - <strong>KUFL端口</strong>：3112/3113
    - <strong>HA示例端口</strong>：8081（若启用HA功能，需确保该端口可用，具体以实际配置为准）
- <strong>数据库权限</strong>：
    - <strong>源端</strong>：需开启归档模式，授予CDC捕获用户相应权限（如Oracle的`CONNECT`, `RESOURCE`, `SELECT ANY TRANSACTION`等；MySQL的`REPLICATION SLAVE`, `REPLICATION CLIENT`等）。
    - <strong>目标端</strong>：需授予数据导入用户`INSERT`, `UPDATE`, `DELETE`, `CREATE TABLE`等权限。

> ⚠️ <strong>警告</strong>：修改数据库参数（如`archive_mode`, `binlog_format`）可能导致数据库重启或影响业务，请在维护窗口期操作并备份配置文件。

### 1.2 前置检查清单
- [ ] 数据库已开启归档/Binlog日志。
- [ ] 防火墙规则已配置允许KFS与服务端通信。
- [ ] 操作系统时区设置一致，建议统一使用UTC或本地时区并确认NTP同步正常。
- [ ] 已下载对应版本的KFS安装包（Linux/Windows）。

## 2. 安装部署步骤

KFS的安装基于命令行工具`fspm`进行，包含解压、校验、安装、License配置及服务启动五个标准步骤。以下以Linux环境为例，展示标准化部署流程。

### 2.1 解压安装包
将KFS安装包上传至服务器指定目录（如`/opt/kfs`），执行解压命令。
```bash
tar -zxvf kfs_linux_x64.tar.gz -C /opt/kfs
```
<strong>预期结果</strong>：目录中包含`server`（服务中心）、`console`（管控平台）、`agent`（同步程序）等子目录。

### 2.2 配置基础参数
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件需包含 `[defaults]` 段及源端、目标端的具体配置段。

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
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
property=replicator.extractor.dbms.serverId=1001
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
<strong>预期结果</strong>：配置文件语法正确，无拼写错误。

### 2.3 校验与安装
执行 `fspm validate` 校验配置文件，随后执行 `fspm install` 完成安装。
```bash
# 进入安装目录
cd /opt/kfs/install

# 校验配置
fspm validate

# 执行安装
fspm install
```
<strong>预期结果</strong>：校验通过无报错，安装脚本执行完毕，生成相应的服务脚本。

### 2.4 配置License与启动
将 `license.dat` 文件复制到安装目录，并启动同步服务。
```bash
# 复制License
cp license.dat /opt/kfs/install/

# 启动同步服务
replicator start
```
<strong>预期结果</strong>：服务启动成功，无报错信息。

### 2.5 验证服务状态
使用 `fsrepctl` 命令检查服务状态。
```bash
fsrepctl services
# 或检查特定服务
fsrepctl -service replicator status
```
<strong>预期结果</strong>：输出中包含 `state: ONLINE`，表示服务已上线。

> ⚠️ <strong>警告</strong>：`fspm validate` 仅校验 `flysync.ini` 语法，不带安装包或目录参数；`fsrepctl wait -state ONLINE -limit <秒>` 是官方支持的等待命令，可用于自动化脚本中等待服务就绪。

## 3. 关键配置步骤

配置的核心在于定义数据源、同步链路及容错参数。KFS支持一对一、一对多、多对一、级联等多种同步拓扑结构。

### 3.1 配置数据源与链路
在管控平台中，通过“数据源管理”添加源端和目标端数据库连接信息。关键参数包括主机IP、端口、用户名、密码及数据库类型。创建“同步任务”时，需指定捕获模式为“CDC”或“增量日志解析”，并配置表级、列级的映射关系，处理异构[数据类型](https://bbs.kingbase.com.cn/knowledge/kes/SQL和数据对象/DDL语句/CREATE/避免表发生重写与数据类型二进制兼容)转换（如Oracle NUMBER到MySQL DECIMAL）。

### 3.2 配置HA集群（可选）
若需高可用部署，需在目标端和源端分别配置HA集群。
- <strong>目标端 `config.properties`</strong>：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
- <strong>源端 `config.properties`</strong>：
```properties
dataPath=../data
groupId=kfsha_source
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
<strong>注意</strong>：HA至少需要2台机器加1个可ping通的虚拟节点。虚拟节点 `nodeId` 的端口写 `-1`（形如 `DB_HOST:-1::0`），只参与仲裁，不承载同步。未达到半数节点在线时HA不会选主。

### 3.3 配置性能与容错参数
在任务高级设置中调整以下参数：
- `repl_auto_recovery_max_attempts`：自动恢复最大尝试次数，默认 <strong>30</strong> 次（示例值）。
- `repl_auto_recovery_delay_interval`：自动恢复延迟间隔，默认 <strong>60s</strong>（示例值）。
- `repl_auto_recovery_reset_interval`：自动恢复重置间隔，默认 <strong>300s</strong>（示例值）。
- `batch_size`：批量插入大小，需根据数据量级测试调整，过大可能导致目标端事务日志膨胀。

## 4. 验证测试

### 4.1 连通性验证
在管控平台点击“测试连接”按钮。
<strong>预期结果</strong>：显示“连接成功”，无报错。

### 4.2 链路状态验证
启动同步任务，观察“监控中心”的链路状态。
<strong>预期结果</strong>：状态从“初始化”变为“运行中”，同步状态显示为 `state: ONLINE`，并伴随 `appliedLastSeqno` 增长与 `appliedLatency` 监控指标。

### 4.3 数据一致性校验
1. 在源端插入/更新少量测试数据。
2. 等待几秒至几分钟（取决于配置）。
3. 在目标端查询对应数据。
<strong>预期结果</strong>：目标端数据与源端完全一致。可使用KFS内置的“数据比对服务”对全量数据进行一致性校验。

## 5. 常见问题 (FAQ)

### Q：Agent显示离线，如何排查？
A：检查服务器防火墙是否开放Agent通信端口；检查 `fsrepsvc.log` 或 `replicator-user.log` 日志是否有网络拒绝或认证失败记录；确认Agent服务进程是否存在。

### Q：同步延迟高，如何优化？
A：检查网络带宽；调整 `batch_size` 和提交间隔；确认源端数据库日志生成速度是否跟得上；检查目标端磁盘IO是否成为瓶颈。

### Q：异构类型转换报错（如Oracle CLOB到MySQL TEXT）？
A：确认目标端字段类型兼容；在映射规则中检查是否有特殊字符过滤配置；查看任务日志中的具体转换错误码。

### Q：断点续传失败，数据重复？
A：确保源端日志未过期（调整 `retention` 参数）；检查KFS checkpoint文件是否损坏；尝试重置同步位点（需谨慎，可能需重跑全量）。

### Q：管控平台无法登录？
A：检查 `console` 服务是否启动；确认浏览器访问地址和端口正确（默认8089）；检查是否被防火墙拦截。

## 6. 最佳实践

- <strong>监控告警</strong>：配置管控平台的告警规则，对“链路中断”、“延迟超过阈值”、“同步错误率”进行邮件或短信通知。
- <strong>日志轮转</strong>：定期清理或归档KFS日志文件（如 `fsrepsvc.log`, `failure_record_file.log`），避免磁盘占满，建议在配置中设置日志保留天数。
- <strong>版本一致性</strong>：确保所有节点（Source, Target, Center, Console, Agent）的KFS版本保持一致，避免兼容性问题。
- <strong>权限最小化</strong>：为KFS分配的数据库用户仅授予必要的CDC和DML权限，遵循安全最小权限原则。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
