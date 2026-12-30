# 金仓数据库生态｜Kingbase FlySync数据分发场景下的部署与配置实操指南

![文章示意图](https://ewidget.top/media/86af944d0eafb61d49ace95f.png)

本文档旨在指导已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，在“数据分发”场景下完成基础部署与配置。KFS支持异构数据源之间大规模增量数据的任意方向流转和实时同步，帮助用户打破数据孤岛，实现数据集中共享与分发。本文聚焦于可落地的部署操作、关键配置及链路验证，确保数据分发功能可用。

## 1. 环境准备与兼容性确认

在开始部署前，必须确认源端与目标端的数据库环境满足KFS的运行要求。KFS支持多种主流关系型数据库、开源数据库、云数据库及消息队列作为数据源，但具体版本兼容性建议向厂商确认。

### 1.1 系统与环境要求
- <strong>操作系统</strong>：主流Linux发行版（如CentOS 7+、Ubuntu 18.04+）。
- <strong>网络连通性</strong>：KFS服务器与所有源/目标数据库节点之间需保持低延迟、高带宽的网络连接。
- <strong>日志模式</strong>：源端数据库必须开启归档日志或CDC（Change Data Capture）所需的日志模式，以支持实时数据捕获。

### 1.2 账号权限准备
需为KFS创建专用的同步账号，该账号需具备：
- <strong>源端</strong>：读取归档日志或Binlog的权限。
- <strong>目标端</strong>：写入数据的权限（INSERT/UPDATE/DELETE）。

> 💡 建议：在测试环境先行验证账号权限，避免在生产环境因权限不足导致同步中断。

## 2. 安装部署流程

KFS的安装部署需遵循标准命令行形态，确保组件正确初始化。

### 步骤 1：解压安装包
在安装用户 $HOME 目录下解压KFS安装包。

```bash
tar -zxvf kfs_<version>.tar.gz
```

<strong>预期结果</strong>：解压出包含 `bin`、`conf`、`lib` 等目录的标准KFS安装目录。
<strong>验证方法</strong>：检查目录结构完整性，执行 `./kfsctl version` 查看版本号。

### 步骤 2：配置初始化文件
在安装用户 $HOME 下创建 `flysync.ini` 配置文件，写入基础参数。

<strong>预期结果</strong>：配置文件生成，包含安装路径、RMI端口等基础信息。
<strong>验证方法</strong>：使用文本编辑器检查文件内容无误。

### 步骤 3：校验与安装
执行 `fspm validate` 校验配置文件，随后执行 `fspm install` 完成安装。

```bash
fspm validate
fspm install
```

<strong>预期结果</strong>：校验通过，安装脚本执行完毕，无报错。
<strong>验证方法</strong>：检查安装日志，确认无ERROR级别记录。

### 步骤 4：启动服务
复制 `license.dat` 到安装目录，并启动Replicator服务。

```bash
replicator start
```

<strong>预期结果</strong>：服务启动成功。
<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

⚠️ <strong>警告</strong>：严禁使用 `start.sh` 或 `<安装包解压目录>/tools` 等未官方支持的启动方式；不要手动 `export` 不存在的 `KFS_HOME` 或 `RMI_PORT` 环境变量，配置应写在 `flysync.ini` 的 `[defaults]` 中。

## 3. 数据分发配置详解

数据分发通常涉及“一对多”或“多对多”的拓扑结构。需通过 `flysync.ini` 配置源端抽取与目标端投递规则。

### 3.1 源端配置示例
以下配置以MySQL为源端（Master），配置数据抽取规则。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000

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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

### 3.2 目标端配置示例
以下配置以KingbaseES为从库（Slave），配置数据分发目标。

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

<strong>关键参数说明</strong>：
- `datasource-type`：指定源/目标数据库类型。
- `replicator.filter.replicate.do`：控制同步范围，此处示例为 `flysync.*`。
- `kufl-port`：KUFL通信端口，需确保防火墙放行。

> 💡 建议：修改同步规则前，务必备份原配置文件，以便故障时快速回滚。

## 4. 验证与监控

部署完成后，需通过链路状态、数据一致性及监控面板进行综合验证。

### 4.1 链路连通性验证
在可视化管控平台启动同步任务。

<strong>预期结果</strong>：任务状态由“停止”变为“运行中”，拓扑图显示链路正常。
<strong>验证方法</strong>：执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务上线，并检查日志。

### 4.2 数据一致性验证
在源端执行测试数据变更操作。

<strong>预期结果</strong>：目标端在秒级时间内观察到相同的数据变更（INSERT/UPDATE/DELETE）。
<strong>验证方法</strong>：对比源端与目标端最新记录数量或特定字段值，确保无遗漏、无重复。

### 4.3 监控验证
查看可视化管控平台的“监控统计”面板。

<strong>预期结果</strong>：显示实时吞吐量、延迟时间等指标，证明数据正在流转。
<strong>验证方法</strong>：确认 `appliedLastSeqno` 持续增长，`appliedLatency` 处于合理范围。

## 5. 常见问题（FAQ）

### Q：同步链路状态显示“断开”或“连接失败”？
A：检查网络防火墙是否放行端口（如RMI端口11000、KUFL端口3112等），确认源/目标数据库账号密码及权限配置是否正确，查看Agent日志中的具体报错信息。

### Q：目标端数据未更新或更新延迟极高？
A：检查源端数据库日志是否完整（如Oracle归档是否满，MySQL Binlog是否删除），确认KFS Agent资源是否不足导致处理积压。

### Q：异构数据源类型转换报错？
A：检查 `replicat` 配置中的类型映射规则，确保源端大字段（CLOB/BLOB）或特殊字符在目标端有对应的兼容类型。

### Q：如何查看数据分发的详细日志？
A：定位到KFS安装目录下的 `log` 文件夹，查看 `fsrepsvc.log`、`failure_record_file.log` 或 `replicator-user.log`，重点关注ERROR和WARN日志。

### Q：可视化管控平台无法登录？
A：确认管控平台服务（默认端口8089）是否正常运行，浏览器缓存是否清除，检查服务器内存是否充足。

## 6. 最佳实践

- <strong>配置备份</strong>：每次重大配置修改前，务必对 `conf` 目录进行备份，便于故障回滚。
- <strong>资源隔离</strong>：建议将KFS部署在与源/目标数据库物理隔离的服务器上，避免资源争抢影响生产业务。
- <strong>监控告警</strong>：充分利用可视化管控平台的监控功能，设置关键指标（如延迟超过阈值、链路中断）的告警通知。
- <strong>小步验证</strong>：在生产环境全量分发前，先在测试环境进行小规模数据分发验证，确认链路稳定后再扩展。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
