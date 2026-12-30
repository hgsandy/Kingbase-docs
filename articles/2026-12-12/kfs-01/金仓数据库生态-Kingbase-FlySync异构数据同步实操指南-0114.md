# 金仓数据库生态｜Kingbase FlySync异构数据同步实操指南

本文档面向已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师。操作目标是帮助您在Linux环境下，通过标准命令行完成KFS的安装、配置及链路验证，实现从[异构数据源](https://www.kingbase.com.cn/product/details_552_584.html)（如Oracle、MySQL等）到金仓数据库或目标库的实时同步。

<strong>适用环境</strong>：Linux操作系统（CentOS/RedHat/Ubuntu等主流发行版），具备Java运行环境，源端与目标端网络互通。

## 1. 环境准备与前置检查

在开始安装前，请确保网络策略已放行KFS组件所需的端口。KFS通过RMI进行服务间通信，通过KUFL（加密跟踪文件）传输增量日志。

<strong>预期结果</strong>：所有依赖端口未被占用，源端数据库归档或跟踪功能已开启。

### 1.1 端口规划与防火墙配置

KFS各组件默认端口如下，请在防火墙中放行：

- <strong>RMI/JMX端口</strong>：11000/11001（服务间通信）
- <strong>KUFL端口</strong>：3112（增量日志传输）
- <strong>管控平台</strong>：8089
- <strong>服务中心</strong>：8090
- <strong>比对服务</strong>：8091

⚠️ <strong>警告</strong>：官方依据中未定义该端口。若生产环境需修改默认端口，请确保所有节点配置一致，并在防火墙中开放新端口。

### 1.2 源端数据库前置检查

不同源端需开启特定的日志解析功能，这是KFS实现增量同步的基础：

- <strong>Oracle</strong>：需开启归档模式（Archive Log）及补充日志（Supplemental Log）。
- <strong>MySQL</strong>：需开启Binlog，并设置`binlog_format=ROW`及`binlog_row_image=FULL`。
- <strong>KingbaseES/PostgreSQL</strong>：需开启WAL日志，并设置`wal_level=logical`或`replication`。

<strong>验证方法</strong>：登录源数据库，执行对应命令检查日志状态。例如MySQL执行`SHOW VARIABLES LIKE 'log_bin';`，若返回`ON`则表示Binlog已开启。

## 2. 安装部署流程

KFS采用解压即用模式，通过`fspm`工具进行服务管理。

### 2.1 解压与目录初始化

将安装包上传至服务器，并在安装用户（如`kfsadmin`）的`$HOME`目录下解压。

```bash
# 假设安装包名为 KFS_Linux.tar.gz
tar -zxvf KFS_Linux.tar.gz
cd KFS_Linux
```

<strong>预期结果</strong>：当前目录下出现`bin`、`conf`、`lib`等标准目录结构。

### 2.2 生成并编辑配置文件

KFS的核心配置位于`flysync.ini`。首次安装前，需生成基础配置并编辑。

```bash
# 生成默认配置模板
./fspm generate-config
```

编辑`flysync.ini`，添加或修改以下关键参数（以MySQL源到KingbaseES目标为例）：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他默认参数保持默认即可

[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<您的密码>
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
# 过滤规则示例：仅同步flysync库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate

[kes_slave]
role=slave
master=DB_HOST
master-kufl-port=3112
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<您的密码>
datasource-type=kingbase
```

⚠️ <strong>警告</strong>：`replication-password`字段严禁明文暴露给非授权人员。`datasource-type`必须与源/目标实际数据库类型严格一致，否则会导致解析失败。

### 2.3 安装与启动

使用`fspm`工具完成安装并启动服务。

```bash
# 校验配置文件的语法正确性
./fspm validate

# 执行安装（将配置写入系统）
./fspm install

# 启动同步服务
./replicator start
```

<strong>预期结果</strong>：控制台输出`Service started successfully`。

### 2.4 启动状态验证

通过`fsrepctl`命令检查服务状态。

```bash
./fsrepctl services
```

<strong>预期结果</strong>：输出列表中，各服务的`state`字段应显示为`ONLINE`。若显示`OFFLINE`或`ERROR`，请检查日志文件`fsrepsvc.log`。

## 3. 同步任务配置与验证

KFS支持全量搬迁与增量同步。全量搬迁通常通过快照机制保证一致性，增量同步则基于日志解析。

### 3.1 全量搬迁验证

全量搬迁启动后，KFS会读取源端数据快照并传输至目标端。

<strong>验证方法</strong>：
1. 在源端插入测试数据。
2. 启动全量同步任务。
3. 观察目标端数据是否完整导入。
4. 检查目标端数据量与源端是否一致。

### 3.2 增量同步验证

全量完成后，KFS自动进入增量同步模式。

<strong>操作步骤</strong>：
1. 在源端执行`INSERT`或`UPDATE`操作。
2. 观察目标端数据更新延迟。

<strong>验证方法</strong>：
执行`fsrepctl status`，关注`appliedLatency`字段。企业版环境下，<strong>最小延迟可达50ms</strong>。若延迟过高，请检查网络带宽及源端CPU负载。

<strong>预期结果</strong>：源端操作后，目标端在数秒内（或50ms内，视企业版配置）看到数据变更。

### 3.3 高可用与断点续传验证

KFS支持断点续传，确保在数据库重启、主备切换或软件故障后，同步任务可从断点继续，保证事务级一致性。

<strong>操作步骤</strong>：
1. 在同步运行期间，模拟源端数据库重启或KFS服务停止。
2. 重新启动服务或数据库。
3. 在源端继续写入数据。

<strong>验证方法</strong>：
检查同步任务是否自动恢复至`ONLINE`状态，并确认重启期间丢失的数据是否通过断点续传机制补传。

<strong>预期结果</strong>：服务重启后，`state`自动恢复为`ONLINE`，且无数据丢失或重复。

## 4. 常见问题排查

### Q: 同步进程启动失败，日志报错常见原因是什么？
A: 常见原因包括：1. `flysync.ini`中端口被占用；2. 源/目标数据库连接信息错误（IP、端口、账号密码）；3. 源端日志（Binlog/WAL/Archive）未开启或格式不支持。请优先检查`fsrepsvc.log`中的`Connection refused`或`Log format mismatch`错误。

### Q: 增量同步延迟过高如何排查？
A: 首先检查网络带宽是否瓶颈。其次，检查源端CPU占用率，KFS同步进程对源系统CPU占用率应控制在<strong>5%以内</strong>，若过高，可能是源端查询压力大或同步线程配置不当。最后，检查目标端写入性能。

### Q: 数据同步中断，断点续传机制失效怎么办？
A: 断点续传依赖日志文件的连续性。若源端手动删除了未同步的日志文件，续传将失败。请确保源端日志保留策略合理，不要手动清理正在被KFS读取的日志文件。

### Q: 异构字段类型转换错误如何处理？
A: 检查`flysync.ini`中的映射配置。若源端字段类型与目标端不兼容（如Oracle的`NUMBER`到MySQL的`INT`），需在同步规则中配置类型转换函数，或调整目标端表结构以兼容源端类型。

## 5. 最佳实践

💡 <strong>建议</strong>：
1. <strong>源端日志保留</strong>：配置源端日志自动清理策略时，务必排除KFS正在读取的日志文件，避免断点续传失败。
2. <strong>性能调优</strong>：对于高并发场景，建议监控KFS进程的CPU和内存使用。若单数据源日增归档量较大（如接近5TB），请评估企业版性能上限，并考虑增加同步线程数或优化网络。
3. <strong>监控告警</strong>：配置对`state: OFFLINE`或`appliedLatency`超过阈值的告警，以便及时发现同步中断或延迟异常。

通过上述步骤，您可以完成KFS的基础部署与验证。对于更复杂的拓扑（如级联同步、多对一同步），请参考官方高级拓扑配置指南进行扩展配置。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
