# 金仓数据库生态｜Kingbase FlySync异构数据同步软件目标端配置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/fbb53dc4-bff4-4f85-86cc-2650ae4766c4.webp)

本文档面向数据库管理员（DBA）及运维工程师，提供金仓异构数据同步软件 Kingbase FlySync（简称 KFS）在多种异构目标端的配置实操指南。操作目标是完成异构目标端的连接配置与链路验证，确保数据同步链路稳定建立。本文档基于 KFS 系列版本，涵盖 Oracle RAC/ADG/DG、MySQL、PostgreSQL、KingbaseES 等多种主流数据库及数据源的目标端配置规范。

## 操作目标与适用环境

KFS 支持多种异构数据库作为目标端，但<strong>连接策略严格依赖目标端架构</strong>。不同架构（如 Oracle RAC/ADG vs 单机）的连接 IP 要求及配置差异显著。本文档旨在提供一份标准化的配置清单，避免因连接地址错误或参数缺失导致同步链路建立失败。

适用环境包括：
- <strong>Oracle 系列</strong>：单机、ADG、DG、RAC、RAC One Node。
- <strong>开源及国产数据库</strong>：MySQL、PostgreSQL、KingbaseES、MariaDB。
- <strong>其他异构库</strong>：KFS 支持多种主流数据库及数据源作为目标端，具体支持列表请参考官方技术资料。

## 环境准备与前置检查

在配置 KFS 目标端之前，必须完成网络连通性检查与目标端数据库准备。

### 1. 网络连通性检查
确保 KFS 服务器能解析并 Ping 通目标端 IP。注意区分不同架构的 IP 类型：
- <strong>单机/ADG/DG</strong>：使用目标库主机 IP。
- <strong>Oracle RAC</strong>：使用 <strong>SCAN IP</strong>。
- <strong>Oracle RAC One Node</strong>：使用 <strong>SCAN IP</strong>。

### 2. 目标端数据库准备
在目标端数据库创建同步用户，并赋予最小权限（SELECT, INSERT, UPDATE, DELETE 等）。权限不足会导致同步任务启动失败或数据不一致。

### 3. 版本兼容性确认
确认目标端数据库版本在 KFS 支持列表中。建议用户查阅官方兼容性矩阵以确认具体版本支持情况。

## 安装部署与基础配置

KFS 的目标端配置主要通过修改 `flysync.ini` 文件实现。以下步骤基于标准命令行形态，适用于 V9 系列。

### 1. 解压与初始化
在安装用户 `$HOME` 目录下解压安装包，并编写 `flysync.ini` 配置文件。

### 2. 配置目标端连接信息
在 `flysync.ini` 中定义目标库连接串。不同架构的配置要点如下：

#### 通用单机架构配置
适用于 MySQL、PG、KingbaseES、MariaDB、Oracle 单机。
- <strong>配置要点</strong>：直接填写目标库 IP 和端口。
- <strong>配置示例</strong>：
```ini
[target_db]
role=slave
master=<源端IP>
members=<目标端IP>
kufl-port=3113
replication-host=<目标库主机IP>
replication-port=<目标库端口>
replication-user=sync_user
replication-password=<占位符>
datasource-type=<数据库类型>
```

#### Oracle RAC 架构配置
- <strong>⚠️ 警告</strong>：配置错误可能导致 RAC 节点连接失败。
- <strong>配置要点</strong>：
    1. 连接 IP 必须为 <strong>SCAN IP</strong>。
    2. 需在 `flysync.ini` 中配置集群相关参数。
- <strong>配置示例</strong>：
```ini
[oracle_rac_target]
role=slave
master=<源端IP>
members=<SCAN IP>
kufl-port=3113
replication-host=<SCAN IP>
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
# 集群相关参数需根据官方文档补充，此处仅为框架示例
# cluster-name=<集群名称>
# tns-entries=<TNS配置>
```

#### Oracle ADG/DG 架构配置
- <strong>配置要点</strong>：连接 IP 必须为 <strong>ADG/DG 主机 IP</strong>。这与 RAC 不同，ADG 通常作为 Standby 角色，连接其主备切换后的活跃主机 IP。
- <strong>配置示例</strong>：
```ini
[oracle_adg_target]
role=slave
master=<源端IP>
members=<ADG主机IP>
kufl-port=3113
replication-host=<ADG主机IP>
replication-port=1521
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
```

### 3. 验证配置语法
执行 `fspm validate` 命令校验 `flysync.ini`，不带安装包或目录参数。
```bash
fspm validate
```
<strong>预期结果</strong>：无报错信息，提示配置校验通过。

## 关键配置步骤：DDL 同步与过滤

### 1. DDL 同步特殊配置
KFS 默认<strong>不支持</strong>异构数据库间的 DDL 同步。若需同步，需配置 `ddlSupport` 过滤器，并需人工介入处理语法兼容性问题及异常跳过。
- <strong>⚠️ 警告</strong>：异构 DDL 语法差异大，自动同步可能导致目标端报错。
- <strong>配置要点</strong>：启用 `ddlSupport` 过滤器。
- <strong>配置示例</strong>：
```ini
# 在flysync.ini中添加
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
# ddlSupport参数需根据官方文档补充具体语法，此处提示需人工介入
```
<strong>具体语法示例需查阅对应版本官方文档</strong>，证据中未提供完整配置语法。

### 2. DML 过滤
支持通过参数 `property=replicator.filter.replicate.do` 指定同步范围（如 `flysync.*`）。

## 验证测试

配置完成后，必须进行链路连通性验证与进程状态检查。

### 1. 安装与启动
执行 `fspm install` 安装配置，复制 `license.dat` 到安装目录，然后启动 Replicator 服务。
```bash
fspm install
# 复制license.dat到install-directory
replicator start
```

### 2. 进程状态检查
使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看状态。
```bash
fsrepctl services
```
<strong>预期结果</strong>：目标端 Replicator 进程状态显示为 `state: ONLINE`。不得用 `running/active/UP` 等表述。

### 3. 数据同步验证
在源端插入测试数据，观察目标端是否实时同步。监控 `appliedLastSeqno` 增长与 `appliedLatency`。

## 常见问题 (FAQ)

### Q：Oracle RAC 目标端连接时，应该使用节点 VIP、SCAN IP 还是主机 IP？
A：必须使用 <strong>SCAN IP</strong>。若使用节点 IP，当节点故障切换时可能导致同步中断。

### Q：配置 Oracle ADG 目标端时，IP 地址有什么特殊要求？
A：连接 IP 必须为 <strong>ADG 主机 IP</strong>。这与 RAC 不同，ADG 通常作为 Standby 角色，连接其主备切换后的活跃主机 IP。

### Q：KFS 支持同步异构数据库的 DDL（如创建表、修改字段）吗？
A：默认<strong>不支持</strong>自动同步异构 DDL。需在配置中启用 `ddlSupport` 过滤器，但必须人工介入处理源端与目标端（如 Oracle 到 MySQL）的语法兼容性问题，并手动跳过异常语句。

### Q：我只想同步某个库下的部分表，怎么配置？
A：使用参数 `property=replicator.filter.replicate.do`，例如设置为 `flysync.*` 或指定具体表名 `flysync.table_a`。

### Q：目标端是 Oracle RAC，除了 IP 配置外，还需要改其他文件吗？
A：是的。除了连接 IP 设为 SCAN IP 外，还需在 KFS 的 `flysync.ini` 文件中配置集群相关参数。<strong>具体参数名需查阅对应版本官方文档</strong>，证据中未提供具体参数名。

## 最佳实践

💡 <strong>建议</strong>：
1. <strong>使用专用同步账号</strong>，遵循最小权限原则，避免使用高权限账号导致安全风险。
2. <strong>对于异构 DDL</strong>，建议先在小表上测试兼容性，再全量同步，并人工审查 SQL 语法。
3. <strong>定期监控 Replicator 进程延迟</strong>，设置告警阈值，确保同步链路稳定。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
