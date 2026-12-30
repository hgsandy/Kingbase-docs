# 金仓数据库生态｜Kingbase FlySync异构数据同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/6f44ba65-72ce-4ea5-adf6-df7ad5c3f8d4.webp)

本文档面向已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的DBA与运维工程师，旨在提供一套标准化的部署与验证流程，帮助快速构建稳定的异构数据同步链路。KFS支持多种主流数据库及数据源，提供一对一、一对多、级联等拓扑结构，并内置数据一致性校验功能，广泛适用于异地容灾、数据集中共享与分发、数据分析平台建设及云迁移等业务场景。

## 1. 操作目标与适用环境

本指南的核心目标是解决“如何快速部署并跑通异构数据同步链路”的问题。读者无需阅读冗长的理论介绍，而是需要具体的安装步骤、配置参数、验证命令以及常见故障排查方法。

<strong>适用环境</strong>：
- <strong>操作系统</strong>：Linux操作系统（如CentOS、RedHat、Ubuntu等），建议最小化安装以减少干扰。
- <strong>依赖项</strong>：Java环境（JDK 1.8+），网络连通性（确保源库、目标库、KFS Server/Agent间网络互通）。
- <strong>前置检查清单</strong>：
  - 确认源端数据库已开启归档日志（Oracle）或Binlog（MySQL）。
  - 确认目标库表结构已就绪，且同步用户具备相应权限。
  - <strong>防火墙端口开放</strong>：默认RMI端口11000，KFL端口3112。

## 2. 安装部署

### 步骤1：下载与解压
获取KFS安装包后，在目标服务器执行解压命令。
```bash
tar -xzf kingbaseflysync.tar.gz
```
*预期结果*：生成`kingbaseflysync`目录结构，包含bin、conf、lib等子目录。

### 步骤2：初始化环境
配置环境变量，确保系统能识别KFS命令。
```bash
export PATH=<install-directory>/bin:$PATH
```
*预期结果*：执行`echo <install-directory>`返回正确路径，`fspm`命令可用。

### 步骤3：启动服务
启动KFS Server和Agent服务。
```bash
fspm install
replicator start
```
*预期结果*：服务日志显示“Started successfully”，端口监听正常。
*验证方法*：使用`netstat -tlnp | grep 11000`检查RMI端口，使用`netstat -tlnp | grep 3112`检查KFL端口。

⚠️ <strong>警告</strong>：若端口被占用，请修改`flysync.ini`中的端口配置或停止冲突进程，严禁强行覆盖系统关键端口。

## 3. 配置步骤

### 关键配置1：数据源连接配置
配置源端（如Oracle/MySQL）和目标端（如KingbaseES）的连接信息。需根据具体数据库版本调整驱动参数。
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
datasource-mysql-conf=<my.cnf 路径>
```

### 关键配置2：同步链路定义
定义Extract（抽取）和Replicat（应用）进程。

### 关键配置3：过滤与定制同步
配置只同步特定Schema、Table或Field，实现按需定制同步。
```ini
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
⚠️ <strong>警告</strong>：误删配置可能导致同步中断，建议先备份配置文件。

## 4. 验证测试

### 服务健康检查
通过Web控制台或命令行工具检查Server状态。
*预期结果*：状态显示为“Running”或“Active”。

### 同步链路连通性测试
启动Extract进程，观察Trail文件生成。
*验证方法*：检查源库日志是否有捕获记录，目标库是否有数据插入。

### 数据一致性校验
使用KFS内置校验模块进行全量/增量比对。
*预期结果*：校验报告无差异或差异在容忍范围内。

## 5. 常见问题

### Q: KFS支持哪些具体的Oracle和MySQL版本？
A: 源端支持Oracle (10g/11g/12c/19c) 和 MySQL (5.5.48/5.7/8.0)。具体兼容性需参考最新兼容性矩阵。

### Q: KFS默认的服务端口是多少？如何修改？
A: KFS实例RMI端口默认为11000，KFS服务KFL端口默认为3112。修改需在配置文件中调整对应端口号。

### Q: 如何配置只同步数据库中的某几张表？
A: 在同步链路配置中，使用过滤规则指定Schema和Table名称，实现按需定制同步。

### Q: KFS是否支持Oracle到KingbaseES的同步？
A: 是的，KFS企业版支持Oracle作为源端，KingbaseES作为目标端的异构同步。

### Q: 如何验证同步后的数据是否一致？
A: 使用KFS内置的数据一致性校验模块，支持同构、异构数据库的数据比对，并可生成差异报告。

## 6. 最佳实践

### 资源隔离
建议KFS服务与数据库实例部署在不同服务器，避免资源争抢。

### 监控告警
配置对Extract/Replicat进程状态的监控告警。

### 定期校验
定期运行数据一致性校验，确保数据准确性。

### 版本匹配
严格遵循兼容性矩阵，避免使用未测试的数据库小版本。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
