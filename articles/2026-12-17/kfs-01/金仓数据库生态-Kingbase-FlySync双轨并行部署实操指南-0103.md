# 金仓数据库生态｜Kingbase FlySync双轨并行部署实操指南

本文档面向已采购电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)企业版的DBA和运维工程师。操作目标是利用KFS构建“双轨并行”解决方案，在<strong>不修改原有应用代码</strong>的前提下，实现从旧数据库到新建数据库（如[KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/install/01-install-intr)）的平滑过渡与容灾切换。

适用环境：
- <strong>源端</strong>：承载现有业务的原数据库系统（主库）。
- <strong>目标端</strong>：新建的国产数据库系统（备库），用于承接未来业务。
- <strong>网络</strong>：源端与目标端网络互通，延迟稳定。

## 1. 操作目标

### 1.1 方案概述
KFS企业版原生支持“双轨并行”解决方案。该方案的核心价值在于实现业务平滑迁移过渡、具备容灾能力以及数据实时一致。

在双轨并行模式下，原有系统作为主库继续承载业务，新建系统作为备库随时应对业务切换。KFS在底层构建数据实时同步链路，保证数据时刻一致。该方案无需对用户原有应用和生产库进行任何调整变更即可实现应用的平滑迁移过渡。

### 1.2 适用环境与前提
- <strong>适用场景</strong>：国产软硬件平台替换、数据库迁移、异地容灾。
- <strong>前提条件</strong>：
    - 源端与目标端均为多种主流数据库及数据源。
    - 已采购KFS企业版许可证。
    - 源端数据库已开启必要的日志归档或捕获模式（具体依赖源库类型）。

## 2. 环境准备

### 2.1 系统与环境要求
- <strong>操作系统</strong>：源端和目标端服务器操作系统需兼容KFS运行环境。
- <strong>网络</strong>：源端与目标端之间网络延迟低、带宽充足，确保实时同步性能。
- <strong>资源</strong>：确保源端和目标端服务器有足够的CPU、内存和磁盘I/O资源，以支撑KFS进程运行及同步负载。

### 2.2 前置检查清单
1. 确认源端和目标端数据库版本在官方兼容性矩阵内。
2. 确认源端数据库已创建同步专用账号，并授予相应权限。
3. 确认目标端数据库已创建同步专用账号，并具备写入权限。
4. 检查源端和目标端服务器的防火墙策略，确保KFS所需端口（如RMI端口、KUFL端口等）已开放。
5. 确认源端数据库日志模式已配置为KFS所需模式（如归档日志开启）。

## 3. 安装部署

### 3.1 KFS 组件安装（源端与目标端）
KFS作为独立于数据库运行的数据同步软件，需在源端和目标端分别部署。

<strong>步骤 1：解压安装包</strong>
将KFS安装包上传至源端和目标端服务器的指定目录，并解压。

<strong>步骤 2：初始化配置</strong>
在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。

<strong>步骤 3：验证配置</strong>
执行 `fspm validate` 命令校验 `flysync.ini` 配置的正确性。

<strong>步骤 4：安装服务</strong>
执行 `fspm install` 命令安装KFS服务。

<strong>步骤 5：部署许可证</strong>
复制 `license.dat` 到KFS安装目录。

<strong>步骤 6：启动服务</strong>
执行 `replicator start` 启动同步服务。

### 3.2 服务初始化与验证
<strong>预期结果</strong>：KFS服务启动成功，状态显示为在线。

<strong>验证方法</strong>：
执行命令 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
检查输出中 `state` 字段是否为 `ONLINE`。

## 4. 配置步骤

### 4.1 源端 Extract 进程配置（捕获变更）
在源端 `flysync.ini` 中配置Extract进程，用于捕获源数据库的变更数据。

<strong>关键配置项</strong>：
- `datasource-type`：指定源数据库类型。
- `replication-host/port/user/password`：指定源数据库连接信息。
- `enable-heterogeneous-master`：设置为 `true` 以支持异构主库。

<strong>示例配置片段</strong>：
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
enable-heterogeneous-master=true
```

### 4.2 目标端 Replicat 进程配置（应用变更）
在目标端 `flysync.ini` 中配置Replicat进程，用于将捕获的变更应用到目标数据库。

<strong>关键配置项</strong>：
- `role`：设置为 `slave`。
- `master`：指向源端KFS节点。
- `replication-host/port/user/password`：指定目标数据库连接信息。

<strong>示例配置片段</strong>：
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

### 4.3 启动同步链路
完成配置后，重启源端和目标端的KFS服务以加载新配置。

<strong>预期结果</strong>：源端Extract进程开始捕获变更，目标端Replicat进程开始应用变更。

<strong>验证方法</strong>：
1. 执行 `fsrepctl services` 检查两端服务状态均为 `ONLINE`。
2. 在源端执行少量DML操作，观察目标端是否实时出现相同变更。

## 5. 验证测试

### 5.1 安装成功验证
确认KFS服务在源端和目标端均正常运行，无报错日志。

### 5.2 双轨并行一致性验证
<strong>步骤 1：数据比对</strong>
在源端和目标端分别执行相同的查询语句，对比结果是否一致。

<strong>步骤 2：延迟监控</strong>
通过KFS监控工具或命令行工具查看同步延迟指标。

<strong>预期结果</strong>：
- 源端和目标端数据完全一致。
- 同步延迟在可接受范围内（具体延迟取决于网络环境和负载，需在实际部署中监控）。

<strong>验证方法</strong>：
执行 `fsrepctl status` 或查看监控面板，确认 `appliedLastSeqno` 持续增长，`appliedLatency` 处于正常水平。

## 6. 常见问题

### 6.1 数据延迟过高如何处理？
<strong>Q: 数据延迟过高如何处理？</strong>
A: 检查源端和目标端的网络带宽、磁盘I/O性能以及数据库负载。优化源端SQL执行计划，减少大事务提交频率。确保KFS进程资源充足。

### 6.2 切换失败怎么办？
<strong>Q: 切换失败怎么办？</strong>
A: 双轨并行方案具备容灾能力。如果新建系统（备库）发生故障，业务可无缝继续使用原系统（主库）。若需迁移至新系统，需执行预定义的切换流程，并检查KFS同步链路状态，修复故障后重新同步。

### 6.3 该方案是否支持所有数据库组合？
<strong>Q: 该方案是否支持所有数据库组合？</strong>
A: KFS支持异构数据同步，具体支持的源端和目标端组合请参考官方技术资料。

## 7. 最佳实践

### 7.1 监控与告警建议
<strong>💡 建议</strong>：建立完善的监控告警机制。
- 监控KFS进程的 `state` 状态，确保始终为 `ONLINE`。
- 监控同步延迟 `appliedLatency`，设置阈值告警。
- 监控源端和目标端数据库的资源使用情况（CPU、内存、磁盘I/O）。

### 7.2 切换演练建议
<strong>💡 建议</strong>：定期进行切换演练。
- 在测试环境中模拟新建系统接管业务，验证切换流程的可行性和时间。
- 演练内容包括：停止源端业务写入、等待KFS同步完成、验证数据一致性、切换业务连接至新系统、回滚演练。
- 通过演练发现潜在问题，优化切换脚本和应急预案。

---

<strong>注意</strong>：
- 双轨并行方案需确保源端与目标端均为KFS支持的异构数据库组合。
- 具体延迟取决于网络环境和负载，需在实际部署中监控。
- 切换操作需谨慎，建议在非业务高峰期进行，并提前备份数据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
