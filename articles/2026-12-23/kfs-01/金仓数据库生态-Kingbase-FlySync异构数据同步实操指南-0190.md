# 金仓数据库生态｜Kingbase FlySync异构数据同步实操指南

本文旨在为已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师提供一套可落地的部署与验证指南。KFS是基于物理日志解析技术的异构数据同步软件，独立于数据库运行，不承载业务数据存储与查询。本文重点解决“如何部署”、“如何配置”以及“如何验证”同步链路，确保在异构数据源（如Oracle、MySQL迁移至KingbaseES）间实现实时、增量数据同步。

## 1. 操作目标与适用环境

本指南的操作目标是指导运维人员完成KFS在异构环境下的基础部署、配置及连通性验证。通过标准化的命令行操作，建立从源数据库到目标数据库的稳定同步链路。

<strong>适用环境</strong>：
- <strong>操作系统</strong>：支持主流Linux发行版（如CentOS、RHEL、Ubuntu等）。
- <strong>数据库源端</strong>：支持多种主流关系型数据库及数据源。
- <strong>数据库目标端</strong>：支持KingbaseES及其他兼容数据库。
- <strong>网络要求</strong>：管理节点与源/目标数据库节点间需保证低延迟、高带宽的网络连通性。

<strong>关键能力</strong>：KFS支持实时同步（亚秒级延迟）、事务级一致性保证、断点续传及数据校验。

## 2. 环境准备与前置检查

在正式安装前，必须完成环境检查，这是避免后续端口冲突和权限报错的关键步骤。

### 2.1 系统资源与网络检查
确保服务器满足KFS运行所需的CPU、内存及磁盘空间。重点检查防火墙规则，确保以下默认端口未被占用或正确放行：
- <strong>RMI/JMX端口</strong>：默认 `11000` / `11001`
- <strong>KUFL端口</strong>：默认 `3112`
- <strong>管控平台端口</strong>：默认 `8089`
- <strong>服务中心端口</strong>：默认 `8090`
- <strong>比对服务端口</strong>：默认 `8091`

⚠️ <strong>警告</strong>：若使用自定义端口，请确保在所有配置文件中保持一致，并同步更新防火墙策略。

### 2.2 源端数据库配置
源端数据库需开启归档模式，并授予同步账号最小必要权限。
- <strong>Oracle源端</strong>：需开启Force Logging，并授予`SELECT ANY TABLE`、`FLASHBACK ANY TABLE`等权限。
- <strong>MySQL源端</strong>：需开启Binlog，并授予`REPLICATION SLAVE`、`REPLICATION CLIENT`等权限。

<strong>预期结果</strong>：源端数据库日志可正常读取，同步账号具备只读及日志解析权限。

## 3. 安装部署步骤

KFS的安装基于命令行工具`fspm`，请严格遵循以下步骤操作。

### 步骤1：解压安装包
将KFS安装包上传至服务器，并在安装用户`$HOME`目录下解压。

```bash
# 示例：解压安装包
tar -zxvf kfs-installer.tar.gz
cd kfs-install-dir
```

<strong>预期结果</strong>：目录下生成`bin`、`conf`、`lib`等核心文件夹。

### 步骤2：编写配置文件
在安装用户`$HOME`下创建`flysync.ini`配置文件。这是KFS的核心配置，需包含`[defaults]`及具体的源/目标端服务段。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他HA及基础配置...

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
# 同步范围控制
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

<strong>预期结果</strong>：`flysync.ini`语法正确，无拼写错误。

### 步骤3：校验与安装
执行`fspm`工具进行配置校验，随后执行安装。

```bash
# 校验配置
fspm validate

# 执行安装
fspm install
```

⚠️ <strong>警告</strong>：`fspm validate`仅校验`flysync.ini`语法，不带安装包参数。校验失败时，请根据报错信息修正配置后重试。

<strong>预期结果</strong>：校验通过无报错，安装脚本更新`~/.bash_profile`环境变量。

### 步骤4：启动服务
复制`license.dat`到安装目录，并启动Replicator服务。

```bash
# 启动服务
replicator start

# 验证服务状态
fsrepctl services
```

<strong>验证方法</strong>：执行`fsrepctl services`后，应看到对应服务的`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查日志`fsrepsvc.log`。

## 4. 配置同步任务

配置的核心在于定义源端与目标端的连接信息及同步范围。

### 4.1 配置源端与目标端
在`flysync.ini`中，`[mysql_master]`段定义源端，`[kes_slave]`段定义目标端。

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

<strong>关键点</strong>：
- `replication-host`和`replication-port`需指向目标KingbaseES的实际地址。
- `datasource-type`需严格匹配目标数据库类型（如`kingbase`、`mysql`等）。

### 4.2 同步范围控制
通过`property=replicator.filter.replicate.do`参数指定同步的对象范围。例如`flysync.*`表示同步`flysync`模式下的所有对象。

<strong>预期结果</strong>：配置生效后，KFS能识别源端指定模式下的表结构及数据变更。

## 5. 验证测试

部署完成后，必须通过以下步骤验证同步链路的可用性。

### 5.1 连通性与状态验证
检查Replicator服务状态及日志。

```bash
# 等待服务上线
fsrepctl wait -state ONLINE -limit 60
```

<strong>验证方法</strong>：服务状态应为`ONLINE`，且日志中无`ERROR`级别报错。

### 5.2 数据同步验证
1. <strong>源端插入测试数据</strong>：在源数据库指定模式下创建测试表并插入数据。
2. <strong>观察捕获日志</strong>：检查`replicator-user.log`，确认捕获到对应的DDL/DML操作。
3. <strong>目标端核对</strong>：在目标KingbaseES中查询测试表。

<strong>预期结果</strong>：目标端数据与源端完全一致，且延迟在亚秒级范围内。

### 5.3 一致性校验
使用KFS内置的校验功能或手动比对关键业务表的数据行数及校验和。

<strong>验证方法</strong>：执行`fsrepctl check`（若支持）或手动比对，确保`appliedLastSeqno`持续增长且`appliedLatency`稳定。

## 6. 常见问题

### Q: 服务启动失败，提示端口被占用？
<strong>A:</strong> 检查`flysync.ini`中配置的`rmi-port`、`kufl-port`等是否被其他进程占用。修改为空闲端口并重启服务。

### Q: 同步任务报错，提示权限不足？
<strong>A:</strong> 检查源端同步账号是否具备读取日志及查询表的权限。Oracle需`FLASHBACK ANY TABLE`，MySQL需`REPLICATION SLAVE`。

### Q: 同步延迟突然增加？
<strong>A:</strong> 检查源端数据库负载及网络状况。若源端事务过大，可调整KFS的批量处理参数或优化源端SQL。

### Q: 目标端数据出现乱码？
<strong>A:</strong> 检查源端与目标端的字符集配置。确保KFS配置中字符集转换规则正确，或统一两端字符集。

## 7. 最佳实践

💡 <strong>建议</strong>：在生产环境大规模同步前，先在测试环境验证异构转换逻辑及性能表现，避免直接在生产环境试错。

- <strong>拓扑规划</strong>：根据业务需求选择一对一、一对多或级联拓扑。避免复杂双向同步带来的冲突风险，除非业务强依赖双向同步且已充分测试。
- <strong>监控告警</strong>：启用KFS可视化监控功能，配置同步延迟、队列长度等关键指标的告警阈值，确保故障早发现。
- <strong>定期备份</strong>：定期备份`flysync.ini`及KFS元数据，确保故障时可快速恢复配置。
- <strong>版本管理</strong>：KFS版本序列与数据库产品相互独立。升级KFS前，请确认与当前源/目标数据库版本的兼容性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
