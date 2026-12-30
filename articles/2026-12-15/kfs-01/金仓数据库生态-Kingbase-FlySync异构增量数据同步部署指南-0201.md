# 金仓数据库生态｜Kingbase FlySync异构增量数据同步部署指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导DBA和运维工程师在生产环境中完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的部署，实现从多种主流关系型数据库、开源数据库及云数据库到金仓数据库（KingbaseES）的[异构增量数据同步](https://www.kingbase.com.cn/product/details_552_584.html)。KFS通过解析源端数据库物理日志识别增量变化，并利用内部统一格式的加密跟踪文件（KUFL）进行端到端传输，确保<strong>[事务级数据一致性保护](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)</strong>。适用场景包括存量数据搬迁后的增量持续同步、实时数据集成及容灾备份。

## 环境准备

在部署KFS之前，必须确保源端和目标端数据库满足特定条件。源端数据库需开启归档日志（Archive Log）模式，确保日志可被KFS Extract进程读取。目标端数据库需创建同步用户，并赋予相应的读写权限。网络层面，源端、目标端与KFS服务器之间需保持低延迟通信。

<strong>关键前置检查清单：</strong>
- [ ] 确认源端数据库版本在KFS支持的异构数据源列表中（涵盖多种主流关系型数据库、开源数据库、云数据库及消息队列）。
- [ ] 确认磁盘空间充足，用于存放KUFL文件及日志，避免同步中断。
- [ ] 关闭防火墙或开放必要端口，确保管控平台（默认8089）、服务中心（默认8090）及KUFL传输端口（默认3112/3113等）连通。

## 安装部署

KFS的安装采用标准命令行形态，无需复杂的环境变量导出，所有配置均通过`flysync.ini`文件管理。

<strong>步骤1：解压安装包</strong>
将安装包解压至目标服务器。
```bash
# 解压安装包
tar -zxvf kfs_install_package.tar.gz
```
<strong>预期结果：</strong> 生成包含`bin`、`lib`、`conf`等目录的KFS安装目录。

<strong>步骤2：编写配置文件</strong>
在安装用户`$HOME`目录下创建`flysync.ini`。该文件需定义默认参数及源/目标端连接信息。

```ini
# flysync.ini 示例配置
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 启用HA集群模式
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
# 指定同步范围，仅同步flysync.*库下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 故障恢复参数（示例值，实际请根据业务容忍度调整）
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
<strong>预期结果：</strong> 配置文件语法正确，包含所有必需的服务段键值。

<strong>步骤3：验证与安装</strong>
执行验证命令检查配置完整性，随后安装服务。
```bash
# 验证配置
fspm validate

# 安装KFS服务
fspm install
```
<strong>预期结果：</strong> 验证通过后，服务被注册到系统。

<strong>步骤4：复制License并启动</strong>
将`license.dat`复制到安装目录，并启动Replicator服务。
```bash
# 复制License
cp license.dat /opt/kfs/install/

# 启动服务
replicator start
```
<strong>验证方法：</strong> 执行`fsrepctl services`或`fsrepctl -service <服务名> status`，确认输出中包含`state: ONLINE`。若状态为`OFFLINE`或`ERROR`，请检查日志文件`fsrepsvc.log`。

## 配置关键细节

KFS支持异构DML同步及指定同步范围，通过参数控制同步粒度，避免全表解析带来的性能开销。

<strong>指定同步范围</strong>
默认情况下，KFS会解析所有表对象的DML语句。若只需同步特定表，需在`flysync.ini`的对应服务段中添加过滤参数：
```ini
property=replicator.filter.replicate.do=flysync.target_table
```
此配置确保<strong>仅同步指定表对象</strong>，提升同步效率并降低源端负载。

<strong>HA集群配置</strong>
若部署高可用集群，需确保源端和目标端集群配置正确。目标端`repl_ha_local_cluster_server_lists`应包含目标集群成员，源端`repl_ha_master_cluster_server_lists`应包含源集群成员，两者不得混列。HA至少需要2台机器加1个可ping通的虚拟节点，虚拟节点端口写-1（如`DB_HOST:-1::0`），仅参与仲裁。

## 验证测试

部署完成后，需进行链路验证，确保增量同步功能正常。

<strong>步骤1：启动服务并检查状态</strong>
确保所有服务状态为`ONLINE`。
```bash
fsrepctl services
```
<strong>预期结果：</strong> 所有服务显示`state: ONLINE`，无`ERROR`状态。

<strong>步骤2：数据同步验证</strong>
在源端数据库插入测试数据，观察目标端是否实时出现。
```sql
-- 源端插入测试数据
INSERT INTO flysync.test_table (id, name) VALUES (1, 'test_data');
```
<strong>预期结果：</strong> 目标端数据库在数秒内可查询到该条记录，证明<strong>增量数据同步</strong>链路打通。

<strong>步骤3：断点续传验证</strong>
模拟进程中断（如`kill -9`进程），重启服务后检查同步状态。
```bash
replicator start
fsrepctl status
```
<strong>预期结果：</strong> 服务重启后，KFS会自动从断点处继续同步，而非重新全量同步，证明<strong>断点续传及故障自动恢复</strong>功能正常。

<strong>步骤4：KUFL文件检查</strong>
检查传输目录是否生成KUFL文件，确认文件加密传输正常。日志文件`replicator-user.log`中应记录同步序列号（appliedLastSeqno）的增长。

## 常见问题

### Q：Extract进程启动失败，提示无法读取源端日志？
A：检查源端数据库是否处于归档模式，且归档日志未被提前删除或覆盖。确保源端数据库版本在KFS支持列表中。

### Q：同步延迟较高，如何优化？
A：检查网络带宽，调整KUFL文件传输批次大小。对于高并发场景，建议增加Extract和Replicat进程数，并合理配置内存池大小。

### Q：异构字段类型转换失败？
A：检查`flysync.ini`中的映射规则，确保源端和目标端数据类型兼容。KFS支持异构DML同步，但复杂类型转换可能需要额外配置。

### Q：如何过滤不需要同步的大表？
A：在`flysync.ini`的对应服务段中配置`property=replicator.filter.replicate.do`，指定需要同步的表对象，未指定的表将被自动过滤。

### Q：进程崩溃后数据丢失？
A：KFS支持断点续传，重启进程后会自动恢复。若需手动恢复，检查日志文件`fsrepsvc.log`中的同步序列号，确保从断点处继续。

## 最佳实践

💡 <strong>建议定期清理过期文件</strong>：定期清理过期的KUFL文件和日志文件，避免磁盘空间耗尽影响同步。

💡 <strong>建议集成监控系统</strong>：对KFS进程状态、队列长度、同步延迟进行实时监控，设置阈值告警。重点关注`state: ONLINE`状态及`appliedLatency`指标。

💡 <strong>建议安全加固</strong>：KUFL文件为加密格式，确保传输通道安全。管控平台默认端口8089、服务中心默认端口8090应限制访问IP，防止未授权访问。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
