# 金仓数据库生态｜Kingbase FlySync Linux环境实时同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/9916b93d-0218-4dfb-b5ce-482eb0e3152c.webp)

电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)是一款面向异构数据源实时同步、异构数据源之间大规模增量数据任意方向流转的数据同步工具。本文旨在指导DBA和运维工程师在Linux环境下，通过命令行完成KFS的安装、核心配置、启动及链路验证，确保实现稳定可靠的数据实时同步。

## 1. 操作目标与适用环境

本文档的操作目标是帮助技术人员在Linux操作系统上快速部署KFS，并建立源端至目标端的实时数据同步链路。适用环境包括异构数据库之间的实时数据同步、增量数据迁移、同城/异地灾备等场景。

<strong>适用环境要求</strong>：
- <strong>操作系统</strong>：Linux平台。
- <strong>网络环境</strong>：源端数据库、目标端数据库与KFS服务节点之间网络互通。
- <strong>前置条件</strong>：源端数据库需开启归档日志（Oracle需支持无侵入式远程日志解析或Logminer）；目标端需创建好待同步的Schema或Database。

## 2. 安装部署

### 步骤1：解压安装包
在Linux环境下，使用官方提供的tar包进行解压。

```bash
tar -zxvf KingbaseFlySync-V00XR00XC00XBYYYYMMDD-Linux-XXXX.tar.gz
```
<strong>预期结果</strong>：解压出包含`flysync-replicator`等组件的目录。

### 步骤2：环境初始化与驱动拷贝
进入解压后的`flysync-replicator`目录，检查`extensions/jdbc/`下的驱动文件，并将其拷贝至lib目录，确保同步进程能连接目标端数据库。

```bash
cp extensions/jdbc/kingbase8-8.6.0.jar flysync-replicator/lib/
```
<strong>预期结果</strong>：驱动文件存在于lib目录下。

### 步骤3：启动KFS同步服务
执行启动脚本启动KFS同步服务。

<strong>预期结果</strong>：进程启动，无报错信息。

## 3. 核心配置指南

KFS的核心配置通常涉及`flysync.ini`或类似的核心配置文件，需指定源/目标数据库连接、同步范围及端口。

### 关键参数配置

- <strong>端口配置</strong>：
  - `kufl-port`: 指定KFS服务的kufl端口号（默认3112）。
  - `rmi-port`: KFS实例的rmi端口号（默认11000）。

- <strong>同步范围指定</strong>：
  - `property=replicator.filter.replicate.do`: 指定同步的表对象，如`flysync.*`表示同步flysync库下所有表的DML。

- <strong>数据源连接配置</strong>：
  - `datasource-version`: 配置目标端数据库版本号。
  - `kingbase-dbname`: 配置在目标端数据库中要同步的数据库名称。

- <strong>异构特殊处理</strong>：
  - `enable-heterogeneous-master=true`: 避免MySQL解析字符串出现乱码。
  - `property=replicator.extractor.dbms.serverId`: 源端MySQL需配置唯一的serverId，避免冲突。

- <strong>数据转换</strong>：
  - `svc-remote-filters=casetransform`: 配置模式名、表名的大小写转换及映射规则。

## 4. 验证测试

### 验证1：服务状态检查
检查KFS同步服务启动状态。

<strong>预期结果</strong>：状态显示`online`，表示服务启动成功。

### 验证2：同步链路连通性
启动同步任务，观察日志或监控界面。

<strong>预期结果</strong>：无连接失败报错，支持连接失败自动重连（重试5次）。

### 验证3：数据实时性验证
在源端插入测试数据，观察目标端数据到达时间。

<strong>预期结果</strong>：目标端在最小延迟内（或网络允许范围内）看到数据，支持断点续传，重启后能从断点继续同步。

## 5. 常见问题

### Q: 启动服务后状态非online？
A: 检查端口（3112/11000）是否被占用，检查配置中数据库连接信息是否正确，检查JDBC驱动是否已拷贝至lib目录。

### Q: MySQL同步出现乱码？
A: 在配置中启用`enable-heterogeneous-master=true`以避免解析乱码。

### Q: 目标端数据库版本不匹配？
A: 确认`datasource-version`参数配置正确，匹配目标端数据库的实际版本号。

### Q: Oracle同步性能瓶颈？
A: 检查是否配置了多线程并行解析和入库，确认资源配额设置合理（CPU占用率<5%），并确认是否使用了Logminer工具进行离线日志解析。

### Q: 同步过程中数据冲突如何处理？
A: 配置KFS支持在数据冲突时忽略冲突记录，或根据业务需求配置数据一致性比对和修复策略。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
