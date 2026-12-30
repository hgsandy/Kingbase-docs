# 金仓数据库生态｜Kingbase FlySync异构数据同步部署指南：从环境准备到链路配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/4daf60c1-a743-4186-8cc5-fa36de3586cb.webp)

## 1. 操作目标

### 1.1 本文适用场景
本文档面向已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。适用场景包括：
- <strong>异构数据同步</strong>：将Oracle、MySQL、SQL Server等多种主流关系型数据库及数据源的数据，实时或增量同步至金仓数据库（KingbaseES）或其他异构目标端。
- <strong>同城/异地容灾</strong>：利用KFS的高容错与断点续传能力，构建数据备份与灾难恢复链路。
- <strong>数据集中共享</strong>：在云迁移或数据仓库建设中，实现多源数据的集中汇聚与共享。

### 1.2 预期达成效果
完成本指南后，您将能够：
- 独立完成KFS的安装部署与基础环境检查。
- 正确配置`flysync.ini`文件，建立从异构源端到金仓数据库的同步链路。
- 通过可视化平台或命令行验证同步状态，确保数据一致性。
- 掌握常见故障的快速排查方法，保障同步链路稳定运行。

## 2. 环境准备

### 2.1 系统与环境要求
在开始安装前，请确保服务器满足以下基础要求：
- <strong>操作系统</strong>：支持主流Linux发行版（如CentOS、Ubuntu、Kylin等），需确保内核版本稳定。
- <strong>网络环境</strong>：源端数据库、目标端数据库与KFS服务器之间需保持低延迟、高带宽的网络连通性。
- <strong>防火墙与端口</strong>：需开放KFS服务所需的通信端口（如RMI端口、KUFL端口及管控平台端口），具体端口配置需根据实际部署规划在白名单中放行。

### 2.2 前置检查清单
执行以下检查以确保环境就绪：
1. <strong>Java环境</strong>：确认服务器已安装JDK，版本需符合KFS安装包要求（通常建议JDK 8或更高版本）。
2. <strong>数据库权限</strong>：
   - <strong>源端</strong>：需创建专用的同步用户（如`sync_user`），赋予其读取日志或CDC所需的权限。
   - <strong>目标端</strong>：需创建同步用户，赋予其写入数据的权限。
3. <strong>时区同步</strong>：确保所有服务器（源、目标、KFS节点）时区一致，避免数据时间戳错位。

### 2.3 数据库源端配置准备
以MySQL为例，源端需开启二进制日志（Binlog）并设置正确的Server ID；以Oracle为例，需确保归档日志模式已开启，并配置好监听器。具体配置细节建议参考各数据库厂商的官方文档。

## 3. 安装部署

### 3.1 解压与目录规划
1. 将KFS安装包上传至目标服务器。
2. 在指定安装用户（如`kfs`）的主目录下解压安装包。
3. 规划安装目录，例如`/opt/kfs/install`。

### 3.2 安装验证
解压后，进入安装目录，执行以下命令进行配置校验：

```bash
# 进入安装目录
cd /opt/kfs/install

# 执行校验命令（整行不带参数）
fspm validate
```

<strong>预期结果</strong>：若`flysync.ini`配置正确，命令应返回校验通过信息；若配置有误，请根据报错信息修正配置文件。

### 3.3 服务启动检查
1. 复制`license.dat`文件至安装目录。
2. 执行安装命令：
   ```bash
   fspm install
   ```
3. 启动同步服务：
   ```bash
   replicator start
   ```
4. 检查服务状态：
   ```bash
   fsrepctl services
   ```
   <strong>预期结果</strong>：服务状态应显示为`state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查日志文件`fsrepsvc.log`。

## 4. 配置步骤

### 4.1 核心配置文件解析 (`flysync.ini`)
KFS的核心配置位于`flysync.ini`文件中。该文件定义了源端（Master）和目标端（Slave）的角色、连接信息及同步范围。

### 4.2 源端连接器配置示例
以下配置以MySQL作为源端为例，配置`mysql_master`段：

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
# 指定同步范围，例如只同步flysync库下的所有表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

### 4.3 目标端连接器配置示例
以下配置以KingbaseES作为目标端为例，配置`kes_slave`段：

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
- `role=master`表示源端，`role=slave`表示目标端。
- `replication-host`和`replication-port`需指向实际数据库服务的IP和端口。
- `property=replicator.filter.replicate.do`用于控制同步对象范围，支持通配符。

### 4.4 同步链路（Job）配置
配置完成后，需通过可视化管控平台或命令行创建同步任务（Job）。在平台上选择已配置的源端和目标端连接器，指定同步模式（全量+增量），并启动任务。

## 5. 验证测试

### 5.1 服务状态验证
执行以下命令确认服务运行状态：

```bash
fsrepctl -service <服务名> status
```

<strong>预期结果</strong>：输出中应包含`state: ONLINE`，且`appliedLastSeqno`数值持续增长，`appliedLatency`保持在较低水平。

### 5.2 同步链路连通性测试
在可视化管控平台中，查看同步任务的“链路状态”或“连接信息”，确认源端和目标端的连接均为“正常”。

### 5.3 数据一致性校验
1. 在源端插入测试数据。
2. 等待同步延迟消除（通常为数秒内）。
3. 在目标端查询对应数据，确认数据内容与源端一致。
4. 使用KFS内置的数据一致性比对工具进行全量校验，确保无差异。

## 6. 常见问题

### 6.1 连接源端失败排查
<strong>Q: 配置完成后，服务启动失败或显示OFFLINE，如何排查？</strong>
<strong>A:</strong> 首先检查`flysync.ini`中的IP、端口、用户名和密码是否正确；其次检查源端数据库是否允许KFS服务器IP连接；最后查看`fsrepsvc.log`日志，寻找具体的错误码（如连接超时、认证失败等）。

### 6.2 同步延迟高或中断
<strong>Q: 同步过程中出现延迟增高或中断，如何处理？</strong>
<strong>A:</strong> 检查网络带宽是否瓶颈；检查源端数据库负载是否过高；确认是否触发了大事务导致同步阻塞。KFS支持断点续传，网络恢复后通常会自动重连并续传。

### 6.3 配置文件语法错误
<strong>Q: 修改`flysync.ini`后，`fspm validate`报错。</strong>
<strong>A:</strong> 检查配置文件格式，确保键值对之间使用`=`连接，段名使用`[]`包裹，且无多余空格或特殊字符。特别注意`property`参数的值是否符合通配符规则。

## 7. 最佳实践

### 7.1 高可用部署建议
<strong>💡 建议</strong>：在生产环境中，建议部署KFS的高可用（HA）集群。通过配置`repl_ha_cluster_mode=true`及相关的HA参数，实现节点故障自动切换。确保至少有两台物理服务器和一个虚拟仲裁节点，以保障服务连续性。

### 7.2 性能优化小贴士
<strong>💡 建议</strong>：
- <strong>合理设置同步范围</strong>：通过`property=replicator.filter.replicate.do`精确指定需要同步的表或Schema，避免同步无关数据，减少网络与存储开销。
- <strong>监控关键指标</strong>：重点关注`appliedLatency`（同步延迟）和`appliedLastSeqno`（已应用序列号）。若延迟持续增高，需及时排查源端数据库性能或网络状况。
- <strong>定期维护</strong>：定期检查同步任务状态，清理无用的同步任务，保持系统整洁。

---

<strong>FAQ</strong>

### Q：KFS支持将Oracle 11g的数据实时同步到KingbaseES V8R3吗？
A：支持。KFS支持多种异构数据源之间的实时同步，包括Oracle到KingbaseES的组合。具体兼容性建议联系厂商确认。

### Q：配置`flysync.ini`时，如何指定只同步特定表或特定Schema的数据？
A：在对应服务段（如`[mysql_master]`）中添加`property=replicator.filter.replicate.do`参数，例如`property=replicator.filter.replicate.do=flysync.table1,flysync.table2`，即可指定同步范围。

### Q：部署完成后，如何确认同步链路中的“源端”和“目标端”服务已正常启动？
A：执行`fsrepctl services`命令，查看各服务的`state`字段是否为`ONLINE`。同时可通过可视化管控平台查看服务状态。

### Q：如果同步过程中发生网络中断，KFS是否支持断点续传？如何配置？
A：支持。KFS基于事务保证数据完整性，支持断点续传。无需额外配置，网络恢复后，KFS会自动从断点处继续同步。

### Q：如何查看当前同步任务的延迟时间和已同步数据量？
A：通过可视化管控平台的监控界面查看`appliedLatency`（延迟时间）和`appliedLastSeqno`（已同步序列号/数据量指标）。也可通过命令行`fsrepctl status`查看简要状态。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
