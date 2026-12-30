# 金仓数据库生态｜Linux部署金仓异构数据同步软件Kingbase FlySync实现异构数据实时同步实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e2333d71-8027-44d2-829c-b349a645fed1.webp)

本文旨在指导运维工程师在Linux环境中完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的安装、配置及异构同步链路搭建。KFS基于物理日志解析技术，支持多种主流关系型数据库及数据源之间的实时增量同步。通过本文操作，您将掌握从环境准备到链路验证的完整流程，确保数据在异构平台间<strong>最小延迟50ms</strong>高效流转，并具备断点续传与高容错能力。

## 1. 环境准备

在Linux系统上部署KFS前，需确认操作系统兼容性。KFS安装包通常包含Linux平台的一体化组件，支持CentOS、RedHat等主流发行版。

<strong>前置检查清单：</strong>
1. <strong>源端数据库配置</strong>：若源端为Oracle，必须开启归档模式（ArchiveLog），启用FORCE LOGGING，并配置补充日志（Supplemental Logging）以支持Logminer解析。若源端为MySQL，需开启Binlog并设置`binlog_format=ROW`。
2. <strong>网络连通性</strong>：确保KFS服务器与源/目标数据库服务器之间的端口互通。
3. <strong>权限检查</strong>：KFS运行用户需具备读取源端日志文件及写入目标端数据的权限。
4. <strong>资源评估</strong>：KFS企业版支持多线程并行解析，同步进程对源系统的CPU占用率通常控制在5%以内。建议根据数据量级评估服务器资源，<strong>增量同步极限性能为单个数据源日增归档量≤5TB</strong>。

## 2. 安装部署

KFS支持分离部署和集中部署。对于Oracle离线日志解析场景，若客户不允许KFS与数据库部署在同一台机器上，需采取分离部署模式。

<strong>步骤1：解压安装包</strong>
将安装包上传至Linux服务器，使用root或指定安装用户执行解压。

```bash
# 假设安装包为 kfs-linux-x64.tar.gz
tar -zxvf kfs-linux-x64.tar.gz
```
<strong>预期结果</strong>：生成`kfs_home`目录，包含`bin`、`conf`、`lib`等子目录。

<strong>步骤2：初始化内部元数据</strong>
进入安装目录，执行初始化脚本创建内部存储结构。

```bash
cd kfs_home
./initdb.sh
```
<strong>预期结果</strong>：内部嵌入式数据库初始化成功，日志无报错。

<strong>步骤3：启动核心服务</strong>
执行启动脚本启动KFS服务。

```bash
./start.sh
```
<strong>预期结果</strong>：进程列表中出现kfs-server相关进程，日志显示服务启动成功。

## 3. 配置步骤

KFS的配置核心在于`flysync.ini`文件，需定义源端（Master）与目标端（Slave）的连接信息及同步规则。

<strong>步骤1：配置源端连接器</strong>
在`flysync.ini`中配置源端数据库连接。以Oracle为例，需指定Logminer解析路径。

```ini
[mysql_master]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
enable-heterogeneous-master=true
```
<strong>预期结果</strong>：源端连接配置完成，KUFL端口（默认3112）已分配。

<strong>步骤2：配置目标端连接器</strong>
配置目标端数据库（如多种主流数据库或MySQL）。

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
<strong>预期结果</strong>：目标端连接配置完成，KUFL端口（默认3113）已分配。

<strong>步骤3：配置同步任务与过滤</strong>
通过`property`参数配置同步范围。KFS支持丰富的数据转换与过滤，如DDL过滤、列过滤及大事务分片。

```ini
# 示例：同步特定模式下的表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# 示例：开启大事务分片同步
property=replicator.extractor.bigTransaction.split=true
```
<strong>预期结果</strong>：同步任务规则加载成功，支持<strong>无主键表的虚拟主键机制</strong>及隐藏列同步。

## 4. 验证测试

部署完成后，需通过多维度验证确保同步链路正常。

<strong>验证1：服务状态检查</strong>
使用`fsrepctl`命令检查服务状态。

```bash
fsrepctl services
```
<strong>预期结果</strong>：服务状态显示为`state: ONLINE`。若显示`ERROR`，需查看`fsrepsvc.log`排查。

<strong>验证2：连通性与延迟测试</strong>
在管控平台或命令行执行连通性测试。

```bash
fsrepctl wait -state ONLINE -limit 30
```
<strong>预期结果</strong>：命令在30秒内返回成功，表明链路通畅。KFS支持<strong>最小数据同步延迟为50ms</strong>，可在管控平台查看实时延迟指标。

<strong>验证3：数据一致性验证</strong>
在源端插入测试数据，观察目标端数据到达情况。

```sql
-- 源端执行
INSERT INTO test_table VALUES (1, 'test_data');
```
<strong>预期结果</strong>：目标端在秒级延迟内出现相同数据。KFS支持<strong>数据一致性比对和修复</strong>，可在管控平台查看同步成功率。

<strong>验证4：断点续传测试</strong>
中断同步进程，重启后检查是否从断点继续。

```bash
# 模拟中断
kill -9 <kfs_pid>
# 重启服务
./start.sh
```
<strong>预期结果</strong>：重启后服务自动从断点恢复同步，而非全量重跑，证明<strong>断点续传功能正常</strong>。

## 5. 常见问题

### Q：源端Oracle无法解析日志，提示Logminer错误？
A：请检查Oracle是否开启归档模式及FORCE LOGGING，并确认补充日志已启用。若使用离线解析，需确保KFS服务器有权限读取Oracle归档日志目录。

### Q：异构环境下主键缺失或类型不匹配导致同步失败？
A：KFS支持<strong>无主键表的虚拟主键机制</strong>，可自动识别唯一索引或生成虚拟主键。若类型不匹配，需在配置中进行数据类型映射转换。

### Q：同步延迟过高，超过阈值？
A：检查网络带宽及源端数据库负载。KFS支持<strong>同步数据传输压缩及KUFL中间文件存储/传输压缩</strong>，建议开启压缩功能以降低延迟。同时，确保源端CPU占用率未超过5%的性能基线。

### Q：如何查看实时的同步延迟和吞吐量？
A：通过KFS提供的<strong>统一可视化管控平台</strong>查看。平台支持查看实时同步速度（条数/分钟）、最大延迟时间、同步成功率及今日/昨日累计同步量等指标。

### Q：KFS进程启动失败，端口被占用？
A：检查默认端口（如RMI端口11000、KUFL端口3112/3113）是否被其他进程占用。修改`flysync.ini`中的端口配置并重启服务。

## 6. 最佳实践

💡 <strong>建议采用分离部署模式</strong>：将KFS与源端数据库分离部署，可有效减轻源端数据库的CPU及IO压力，确保业务系统稳定运行。

💡 <strong>启用大事务分片同步</strong>：对于包含大量数据的更新或删除操作，建议启用KFS的大事务分片同步特性，避免长事务导致的事务日志堆积及同步延迟。

💡 <strong>定期监控KUFL文件存储</strong>：KUFL是KFS内部加密跟踪文件，建议定期监控其存储大小，配置磁盘告警，避免磁盘占满导致同步中断。

💡 <strong>利用资源配额管理</strong>：KFS支持资源配额管理，建议为不同同步任务分配合理的CPU和内存配额，防止单一任务占用过多资源影响其他任务。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
