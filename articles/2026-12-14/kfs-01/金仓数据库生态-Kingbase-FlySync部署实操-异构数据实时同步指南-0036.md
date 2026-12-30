# 金仓数据库生态｜Kingbase FlySync部署实操：异构数据实时同步指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/ab711e86-5aa5-4aa8-a4a6-ff5a59ca4f1a.webp)

本文旨在指导具备 Linux 基础操作能力的 DBA 或运维工程师，完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>在异构环境下的基础部署与实时同步链路搭建。KFS 是一款面向异构数据平台间实现实时、增量数据同步的软件，基于 CDC（Change Data Capture）技术，支持多种拓扑结构、数据校验修复及按需定制同步，适用于同城/异地容灾、数据集中共享及云迁移等场景。

## 1. 环境准备

在开始部署前，必须确保源端数据库已开启必要的日志记录机制，这是 KFS 进行 CDC 捕获的前提。

- <strong>操作系统</strong>：建议使用 CentOS 7/8、RedHat 7/8 或麒麟、统信等国产操作系统。
- <strong>依赖组件</strong>：确认环境已安装 KFS 安装包内嵌或要求的 Java Runtime Environment (JRE/JDK)。
- <strong>网络连通性</strong>：源端、目标端与管控平台之间需网络互通，且防火墙需放行 KFS 相关端口。

<strong>前置检查清单：</strong>
1. 确认源端数据库（如多种主流关系型数据库）已开启归档日志或 Binlog。
2. 确认目标端数据库已创建同步所需用户及表空间。
3. <strong>⚠️ 警告</strong>：确保源端和目标端服务器时间同步（NTP），避免事务时间戳混乱导致同步异常。

## 2. 安装部署

KFS 的安装流程标准化，主要包含管控平台、源端 Agent 和目标端 Agent 的部署。

### 2.1 管控平台与服务中心部署

1. 解压 KFS 安装包至指定目录。
2. 执行初始化脚本，启动管控平台与服务中心。
3. <strong>预期结果</strong>：服务进程启动，监听默认端口。

<strong>端口配置说明：</strong>
- 管控平台默认 HTTP 端口：<strong>8089</strong>
- 服务中心默认端口：<strong>8090</strong>
- 比对服务默认端口：<strong>8091</strong>

<strong>验证方法：</strong>
执行 `curl -I http://<IP>:8089`，若返回 HTTP 200 OK，则说明管控平台启动成功。同时可检查日志文件 `fsrepsvc.log` 确认无报错。

### 2.2 源端（Master）部署

1. 在源端服务器安装 KFS Agent。
2. 配置源端数据库连接信息及同步角色。
3. <strong>关键参数</strong>：
   - 源端默认 RMI 端口：<strong>11000</strong>
   - 源端默认 KUFL 端口：<strong>3112</strong>

<strong>验证方法：</strong>
在管控平台界面查看源端节点状态，应显示为“在线”，且能成功读取源端元数据。

### 2.3 目标端（Slave）部署

1. 在目标端服务器安装 KFS Agent。
2. 配置目标端数据库连接信息及同步角色。
3. <strong>关键参数</strong>：
   - 目标端默认 KUFL 端口：<strong>3112</strong>

<strong>验证方法：</strong>
在管控平台界面查看目标端节点状态，应显示为“在线”。

## 3. 配置步骤

配置阶段需编写 `flysync.ini` 配置文件，明确源端与目标端的角色及连接信息。

### 3.1 配置文件模板

以下配置示例展示了源端（Master）与目标端（Slave）的基础结构。请根据实际环境修改 IP、端口及密码。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 相关配置，若无需高可用可保留默认或注释
repl_ha_cluster_mode=true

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
# 其他数据源类型配置...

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

### 3.2 关键配置详解

- <strong>角色配置</strong>：源端必须设置为 `role=master`，目标端设置为 `role=slave`。
- <strong>过滤规则</strong>：通过 `property=replicator.filter.replicate.do` 配置正则表达式，实现按需同步特定表或模式。
- <strong>一致性策略</strong>：KFS 以事务为单位保证一致性，支持断点续传。若启用 HA，需配置 `config.properties` 中的 `groupId` 和 `nodeLists`。

<strong>⚠️ 警告</strong>：HA 配置中，`nodeId` 和 `nodeLists` 必须与 `flysync.ini` 中的 HA 集群列表保持一致，且源端和目标端集群成员不得混列。

## 4. 验证测试

部署完成后，需通过以下步骤验证同步链路是否生效。

### 4.1 启动与状态检查

1. 执行 `fspm install` 安装配置。
2. 启动 replicator 服务：`replicator start`。
3. <strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

### 4.2 实时同步链路验证

1. 在源端执行插入、更新或删除测试数据。
2. <strong>验证方法</strong>：
   - 检查管控平台同步延迟指标，应显示毫秒级延迟。
   - 在目标端查询同一记录，确认数据已实时变更。
   - 查看日志文件 `replicator-user.log`，确认捕获进程和应用进程状态正常。

<strong>关键指标：</strong>
- 同步状态应为 `state: ONLINE`。
- 配合 `appliedLastSeqno` 增长与 `appliedLatency` 指标确认同步进度。

## 5. 常见问题

### Q: 源端无法读取日志
<strong>A:</strong> 通常因归档未开启或权限不足导致。请检查源端数据库归档日志或 Binlog 配置，并赋予 KFS 同步用户读取权限。

### Q: 端口冲突导致启动失败
<strong>A:</strong> 若 11000、3112、8089 等端口被占用，需修改 `flysync.ini` 或对应配置文件中的端口号，并重启服务。

### Q: 同步延迟过高
<strong>A:</strong> 可能因网络带宽不足或事务过大引起。建议优化网络，调整捕获批处理大小，并检查目标端索引维护情况。

### Q: 节点状态显示离线
<strong>A:</strong> 检查防火墙规则（特别是 3112 端口是否放行），并查看 Agent 日志排查进程崩溃原因。

## 6. 最佳实践

- <strong>高可用配置</strong>：建议配置多节点容灾，利用 KFS 断点续传特性确保数据零丢失。HA 集群至少需要 2 台机器加 1 个虚拟节点，未达半数节点在线时不会切换主节点。
- <strong>监控集成</strong>：结合可视化监控看板，设置同步延迟和错误率告警阈值，及时发现同步异常。
- <strong>定期维护</strong>：定期清理源端归档日志，避免源端存储爆满导致同步中断。

<strong>💡 建议</strong>：在生产环境中，务必定期备份 `flysync.ini` 和 `config.properties` 配置文件，以便在故障时快速恢复同步链路。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
