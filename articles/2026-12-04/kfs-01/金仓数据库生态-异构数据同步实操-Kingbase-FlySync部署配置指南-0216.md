# 金仓数据库生态｜异构数据同步实操：Kingbase FlySync部署配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/bbf072f1-5271-4720-bf36-0999802981ab.webp)

本文旨在为已采购 <strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师提供一份标准化的部署与配置指南。KFS是一款基于物理日志解析技术的异构数据同步软件，支持多种主流关系型数据库、开源数据库、云数据库及消息队列之间的实时增量同步。本指南覆盖从环境准备、安装部署、核心配置到链路验证的全流程，确保用户能够独立跑通同步链路。

## 1. 操作目标与适用环境

本次操作的目标是在Linux环境下完成KFS的安装、基础参数配置及同步链路验证。

<strong>适用环境</strong>：
- <strong>操作系统</strong>：中标麒麟、银河麒麟、其他主流Linux发行版。
- <strong>硬件架构</strong>：支持X86系列及国产龙芯、飞腾、鲲鹏等CPU体系结构。
- <strong>适用角色</strong>：数据库管理员（DBA）、系统运维工程师。

<strong>核心能力概览</strong>：
KFS支持集中部署与分离部署两种模式。若采用redo方式进行数据同步，或目标端为特定兼容模式，需采取<strong>集中部署</strong>方式；其他场景支持分离部署。KFS具备[数据一致性比对](https://bbs.kingbase.com.cn/knowledge/kes/SQL和数据对象/DDL语句/CREATE/避免表发生重写与数据类型二进制兼容)和修复能力，支持断点续传，保障数据不丢失、状态可监控。

## 2. 环境准备与前置检查

在开始安装前，请确保源端和目标端满足以下基础条件。

### 2.1 系统资源检查
- <strong>磁盘空间</strong>：确保安装目录及数据目录有足够空间，以容纳初始搬迁数据及日志文件。
- <strong>网络连通性</strong>：确保源数据库、目标数据库与KFS服务节点之间网络互通。

### 2.2 端口白名单配置
KFS运行依赖特定端口，需在防火墙中开放以下端口：
- <strong>RMI端口</strong>：默认 `11000`，用于服务间通信。
- <strong>KUFL端口</strong>：默认 `3112`，用于日志解析通信。
- <strong>管控平台端口</strong>：默认 `8089`。
- <strong>服务中心端口</strong>：默认 `8090`。
- <strong>比对服务端口</strong>：默认 `8091`。

⚠️ <strong>警告</strong>：请确保这些端口未被其他进程占用，否则会导致服务启动失败或通信异常。

## 3. 安装部署步骤

KFS安装过程标准化，主要包含解压、配置校验、安装及启动四个阶段。

### 步骤1：解压安装包
将KFS安装包解压至指定目录。

```bash
# 示例：解压安装包
tar -zxvf kfs-install-package.tar.gz -C /opt/kfs/
```
<strong>预期结果</strong>：目录下生成KFS相关的可执行文件和配置模板。

### 步骤2：编写配置文件
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。该文件定义了源端（Master）和目标端（Slave）的角色及连接信息。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他默认配置...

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
# 指定同步范围：同步flysync库下所有表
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
replication-password=<占位符>
datasource-type=kingbase
```
<strong>预期结果</strong>：配置文件语法正确，包含源端和目标端的关键连接参数。

### 步骤3：校验与安装
使用 `fspm` 工具进行配置校验并执行安装。

```bash
# 进入安装目录
cd /opt/kfs/install

# 校验配置文件
./fspm validate

# 执行安装
./fspm install
```
<strong>预期结果</strong>：校验通过，安装程序完成组件部署，生成服务中心（manager）、管控平台（console）、比对服务（compare）及同步程序（replicator）。

### 步骤4：启动服务
复制 `license.dat` 到安装目录后，启动同步服务。

```bash
# 启动同步程序
./replicator start

# 检查服务状态
./fsrepctl services
```
<strong>预期结果</strong>：服务状态显示 `state: ONLINE`，表示服务已正常启动。

## 4. 关键配置详解

### 4.1 同步范围控制
通过 `property=replicator.filter.replicate.do` 参数精确控制同步对象。
- <strong>示例</strong>：`flysync.*` 表示同步 `flysync` 库下的所有表。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

### 4.2 高可用（HA）配置（可选）
若需部署高可用集群，需在 `flysync.ini` 和 `config.properties` 中配置HA参数。

<strong>flysync.ini 配置片段</strong>：
```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>config.properties 配置片段</strong>（位于HA包conf目录）：
```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```
<strong>预期结果</strong>：HA集群节点识别正确，虚拟节点（如端口为-1）仅参与仲裁。

⚠️ <strong>警告</strong>：HA集群至少需要2台机器加1个虚拟节点。若未达到半数节点在线，HA不会进行主节点切换，请确保集群规模满足要求。

## 5. 验证测试

### 5.1 组件状态验证
执行以下命令检查同步程序状态：
```bash
./fsrepctl -service replicator status
```
<strong>预期结果</strong>：输出中包含 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平。

### 5.2 数据一致性比对
通过管控平台或命令行启动比对服务，验证源端与目标端数据一致性。
<strong>预期结果</strong>：比对服务返回一致，无差异报告。

### 5.3 链路连通性验证
在管控平台（Console）中查看源端和目标端的连接测试状态。
<strong>预期结果</strong>：连接测试显示成功，无超时或认证失败错误。

## 6. 常见问题

### Q: 安装后组件启动失败？
A: 首先检查端口占用情况，特别是RMI端口（11000）和KUFL端口（3112）。其次检查日志文件权限，确保安装用户有读写权限。

### Q: 同步数据丢失或不同步？
A: 检查 `replicator.filter.replicate.do` 配置是否正确。确认源端数据库日志模式已开启（如Oracle的redo/logminer或MySQL的binlog），且KFS具备解析权限。

### Q: 集中部署与分离部署如何选择？
A: 若使用redo方式同步或目标端为特定兼容模式，必须采用集中部署。其他场景可根据网络延迟和资源隔离需求选择分离部署。

### Q: 如何查看同步性能指标？
A: 管控平台提供流转数据量统计和状态监控。具体吞吐量数值需结合业务场景评估，文档未提供固定阈值，但KFS设计为资源占用极少。

### Q: 断点续传如何生效？
A: KFS支持高容错和断点续传。当网络恢复后，服务会自动重连并继续同步，无需手动干预。

## 7. 最佳实践

💡 <strong>建议</strong>：
1. <strong>部署策略</strong>：对于Oracle源端，若业务允许，优先采用集中部署以降低延迟；若受限于安全策略，采用分离部署并优化网络带宽。
2. <strong>监控重点</strong>：重点关注KUFL端口通信状态及Replicator进程的CPU/内存占用，确保资源占用极少。
3. <strong>数据一致性</strong>：定期运行比对服务，特别是在数据迁移或同步链路中断恢复后，确保数据一致性。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
