# 金仓数据库生态｜Kingbase FlySync异构数据同步部署实操指南：操作目标与适用环境

本文档旨在指导已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，完成从环境准备、安装部署到链路验证的标准操作流程。KFS是一款面向异构数据平台间实时、增量数据同步的产品，支持多种数据源，具备高可靠、断点续传、数据校验及丰富的数据转换过滤能力。

## 操作目标与适用环境

本指南适用于<strong>Kingbase FlySync</strong>的初始部署与基础配置。操作目标包括：
1. 完成KFS软件包的解压、依赖配置及License授权。
2. 正确编写`flysync.ini`配置文件，建立源端与目标端的连接。
3. 启动同步服务并验证链路状态，确保数据能亚秒级同步。

<strong>适用环境</strong>：
- <strong>操作系统</strong>：Linux（如CentOS 7+、Ubuntu 18.04+）。
- <strong>前置依赖</strong>：JDK 8或11环境；源端数据库需开启归档日志及补充日志（Supplemental Logging）。
- <strong>网络要求</strong>：KFS服务器需能访问源端和目标端数据库的端口，以及KFS内部组件端口（如11000、3112等）。

## 环境准备

在开始安装前，请确保满足以下前置条件：

1. <strong>确认源端数据库版本</strong>：KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列。常见支持版本包括Oracle (11g/12c/19c)、MySQL (5.7/8.0)、KingbaseES (V7/V8/V9)等。具体兼容性建议联系厂商确认。
2. <strong>检查数据库权限</strong>：确保同步用户具有读取归档日志或增量日志的权限，以及目标库的写入权限。
3. <strong>准备安装包与License</strong>：获取KFS安装包（通常为`replicator`压缩文件）及有效的`license.dat`文件。

## 安装部署

请严格按照以下步骤执行，每一步均有明确的预期结果。

### 步骤1：解压安装包

在安装用户 `$HOME` 目录下，解压KFS安装包至指定目录。

```bash
# 示例：解压至 /opt/kfs/install
tar -zxvf replicator-c4.tar.gz -C /opt/kfs/install
```

<strong>预期结果</strong>：
目录 `/opt/kfs/install` 下生成 `bin`、`conf`、`lib` 等子目录，包含核心执行文件和配置文件。

### 步骤2：安装JDBC驱动

将源端和目标端数据库对应的JDBC驱动JAR包拷贝至KFS安装目录的 `lib` 文件夹中。

```bash
# 示例：拷贝KingbaseES和MySQL的驱动
cp kingbase8-xxx.jar /opt/kfs/install/lib/
cp mysql-connector-java-xxx.jar /opt/kfs/install/lib/
```

<strong>预期结果</strong>：
`lib` 目录下存在对应的数据库驱动文件，确保KFS能加载相应数据库的JDBC驱动。

### 步骤3：上传License

将获取的License文件放置于KFS安装目录下，并确保权限正确。

⚠️ <strong>警告</strong>：License文件包含授权信息，建议将权限设置为 `600`，防止未授权访问导致授权失效。

```bash
cp license.dat /opt/kfs/install/
chmod 600 /opt/kfs/install/license.dat
```

<strong>预期结果</strong>：
License文件存在于安装目录，且权限为 `-rw-------`。

## 配置步骤

KFS的核心配置通过 `flysync.ini` 文件完成。该文件位于安装目录的 `conf` 子目录下。

### 关键配置参数

编辑 `flysync.ini`，确保以下参数配置正确：

```ini
[defaults]
# 安装目录
install-directory=/opt/kfs/install
# RMI端口，默认11000
rmi-port=11000

[mysql_master]
# 角色：master表示源端
role=master
# 源端数据库IP
master=DB_HOST
# 数据源类型
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 数据库版本
version=8.0
# 连接信息
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<your_password>
# KUFL端口，默认3112
kufl-port=3112

[kes_slave]
# 角色：slave表示目标端
role=slave
# 源端IP（用于HA集群识别）
master=DB_HOST
# 目标端数据库连接信息
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<your_password>
datasource-type=kingbase
```

<strong>配置说明</strong>：
- <strong>`install-directory`</strong>：必须与解压路径一致。
- <strong>`role`</strong>：区分源端（`master`）和目标端（`slave`）。
- <strong>`datasource-type`</strong>：指定数据库类型，如 `mysql`、`kingbase`、`oracle` 等。
- <strong>`replication-*`</strong>：填写数据库的实际连接信息。
- <strong>端口</strong>：`rmi-port` 默认为11000，`kufl-port` 默认为3112。若使用自定义端口，请确保防火墙已放行。

💡 <strong>建议</strong>：对于异构同步，建议在 `flysync.ini` 中配置 `enable-heterogeneous-master=true` 以启用异构模式，并配置 `property=replicator.filter.replicate.do` 来指定同步的表范围，避免全表同步带来的性能压力。

## 启动与验证

### 步骤1：校验配置

在安装用户下，执行 `fspm validate` 命令校验 `flysync.ini` 配置的正确性。

```bash
cd /opt/kfs/install/bin
./fspm validate
```

<strong>预期结果</strong>：
命令输出显示校验通过，无语法错误或连接失败提示。

### 步骤2：安装服务

执行安装命令，将KFS注册为系统服务。

```bash
./fspm install
```

<strong>预期结果</strong>：
服务注册成功，生成相应的profile脚本。

### 步骤3：启动服务

复制License后，启动Replicator服务。

```bash
./replicator start
```

### 步骤4：验证状态

使用 `fsrepctl` 命令检查服务状态。

```bash
./fsrepctl services
```

<strong>预期结果</strong>：
输出中应看到服务状态为 `state: ONLINE`。若状态为 `ERROR` 或 `OFFLINE`，请检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`。

💡 <strong>建议</strong>：在生产环境中，建议使用 `fsrepctl wait -state ONLINE -limit 60` 命令等待服务完全启动，确保后续操作时服务已就绪。

## 常见问题

### Q: 服务启动失败，提示License错误？
A: 检查License文件路径是否正确，权限是否为600，且未过期。确认License文件是否包含当前服务器的主机信息或节点限制。

### Q: 同步延迟高或中断？
A: 检查网络带宽及源端数据库归档日志生成速度。查看日志是否有“断点续传”触发记录。若源端日志积压，KFS会自动调整解析速率，建议监控 `appliedLatency` 指标。

### Q: 无法连接数据库？
A: 检查 `flysync.ini` 中的IP、端口、用户名密码是否正确。确认防火墙是否放行数据库端口及KFS的11000/3112端口。

### Q: 异构表结构不一致导致同步失败？
A: 检查是否配置了正确的映射规则。确认目标表是否存在及字段类型兼容。KFS支持列映射和类型转换，需在配置中明确指定。

### Q: 如何确认同步进程是否正常工作？
A: 通过查看 `replicator-user.log` 中进程状态及最近处理的事务ID。同时监控目标端数据是否实时增加，确保 `appliedLastSeqno` 持续增长。

## 最佳实践

1. <strong>性能优化</strong>：对于大表同步，建议启用多线程并行解析。KFS支持小事务合并入库，可减少IO开销，提升吞吐量。
2. <strong>高可用配置</strong>：在生产环境中，建议配置Master-Slave架构。KFS支持断点续传，在节点故障恢复后，可从断点继续同步，确保数据一致性。
3. <strong>数据校验</strong>：定期执行端到端数据校验任务。KFS支持大表分片校验和自定义校验策略，可自动发现并修复潜在的数据差异，确保数据准确性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
