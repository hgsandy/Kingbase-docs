# 金仓数据库生态｜Kingbase FlySync异构数据同步部署与配置实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1c3a630a-57e9-4663-88bb-1d4bf55abe32.webp)

本文档旨在为DBA和运维工程师提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的实操指南。通过本指南，读者可以完成KFS在异构数据源之间的安装、基础配置及链路验证。KFS是一款面向异构数据平台的实时、增量数据同步软件，支持物理日志解析、断点续传、数据校验修复及可视化监控。

<strong>操作目标</strong>：快速搭建并验证从源数据库（如MySQL、Oracle等）到目标数据库（如KingbaseES）的实时同步链路。
<strong>适用环境</strong>：CentOS 7/8、麒麟V10等主流操作系统；X86_64或国产芯片（飞腾、鲲鹏、龙芯等）架构。

## 环境准备

在开始部署前，需确认源端与目标端的网络连通性及前置条件。

### 硬件与操作系统要求
KFS支持广泛的硬件与操作系统组合。
*   <strong>CPU架构</strong>：X86_64、飞腾 (Phytium-FT1500A)、龙芯 (Loongson-3B系列)、鲲鹏 (920)、申威等。
*   <strong>操作系统</strong>：CentOS (6.X/7.X/8.X)、Redhat (6.X/7.X/9.X)、麒麟 (V10/V11)、统信UOS (22)、凝思 (4.0/6.0) 等。

### 数据库前置条件
*   <strong>源端</strong>：需开启数据库归档日志或物理日志解析功能，确保KFS能捕获变更数据。
*   <strong>目标端</strong>：需创建用于接收数据的模式或表结构（若启用自动建表功能则无需手动创建，但需确认权限）。

### 网络与端口检查
确保防火墙或安全组开放以下关键端口：
*   <strong>RMI端口</strong>：默认 `11000`，用于服务间通信。
*   <strong>KUFL端口</strong>：默认 `3112`，用于日志解析通信。
*   <strong>管控平台端口</strong>：默认 `8089`（管控平台）、`8090`（服务中心）、`8091`（比对服务）。

> <strong>验证方法</strong>：在KFS服务器上使用 `telnet <IP> <Port>` 或 `nc -zv <IP> <Port>` 测试端口连通性。

## 安装部署

KFS的安装采用解压即用模式，无需复杂的依赖安装。

### 软件包上传与解压
将KFS安装包上传至服务器，并在安装用户（如 `kfs`）的 `$HOME` 目录下解压。

```bash
# 示例：解压安装包
tar -zxvf kingbase_flysync.tar.gz -C /opt/kfs/
```

### 服务初始化与启动
1.  <strong>编写配置文件</strong>：在安装用户 `$HOME` 下创建 `flysync.ini` 配置文件（详见配置步骤）。
2.  <strong>校验配置</strong>：执行 `fspm validate` 命令校验配置文件的语法正确性。
3.  <strong>安装服务</strong>：执行 `fspm install` 命令安装并注册系统服务。
4.  <strong>复制License</strong>：将 `license.dat` 文件复制到安装目录（`install-directory`）。
5.  <strong>启动服务</strong>：执行 `replicator start` 启动同步服务。

> ⚠️ <strong>警告</strong>：请确保安装目录权限正确，避免启动时因权限不足导致服务无法写入日志或数据文件。

### 预期结果与服务状态验证
启动后，通过以下命令检查服务状态：

```bash
# 查看服务状态
fsrepctl services
# 或
fsrepctl -service replicator status
```

<strong>预期结果</strong>：输出中应包含 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `failure_record_file.log`。

## 配置步骤

KFS的核心配置集中在 `flysync.ini` 文件中，需明确定义主从角色、集群成员及源端连接信息。

### 关键配置文件结构说明
配置文件需包含 `[defaults]` 全局配置段，以及针对具体同步链路的 `[mysql_master]`（源端）和 `[kes_slave]`（目标端）等配置段。

### 主从角色与集群成员配置
在 `[defaults]` 段中，需配置HA集群相关参数。
*   `repl_ha_local_cluster_group_id`：目标端集群ID。
*   `repl_ha_master_cluster_group_id`：源端集群ID。
*   `repl_ha_local_cluster_server_lists`：目标端集群节点列表。
*   `repl_ha_master_cluster_server_lists`：源端集群节点列表。

<strong>注意</strong>：目标端 `local` 列表仅放目标集群成员，`master` 列表仅放源集群成员，两者不得混列。HA至少需要2台机器加1个可ping通的虚拟节点，未达半数节点在线时不切换。

### 源端数据库连接参数配置
在源端配置段（如 `[mysql_master]`）中，填写源数据库的连接信息：
*   `replication-host`：源数据库IP。
*   `replication-port`：源数据库端口。
*   `replication-user` / `replication-password`：具有日志解析权限的用户。
*   `datasource-type`：源数据库类型（如 `mysql`, `oracle`）。

### 同步范围与过滤规则配置
通过 `property` 参数控制同步范围，避免同步全库数据导致性能瓶颈。

```ini
# 示例：仅同步 flysync 模式下的数据
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```

### 注意事项
*   <strong>MySQL serverId唯一性</strong>：若源端为MySQL集群，需确保各节点 `serverId` 唯一。
*   <strong>乱码处理</strong>：在MySQL到Kingbase的异构同步中，若遇到字符串乱码，需在源端配置段添加 `enable-heterogeneous-master=true`。

## 验证测试

配置完成后，需进行链路连通性及数据一致性验证。

### 服务健康检查
执行 `fsrepctl services`，确认所有组件状态为 `ONLINE`。

### 同步链路连通性测试
在源端插入测试数据，观察目标端是否实时出现。同时检查管控平台（默认端口8089）的<strong>实时同步速度</strong>和<strong>同步成功率</strong>指标。

> <strong>验证方法</strong>：执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全就绪，随后在管控平台查看链路日志，确认无 `ERROR` 级别报错。

### 数据一致性验证方法
KFS支持多种校验方式，包括单次校验、定时校验及大表分片校验。
1.  <strong>行数比对</strong>：在管控平台执行校验任务，对比源端与目标端的记录数。
2.  <strong>内容比对</strong>：启用毫秒值校验或分区子表校验，确保数据内容完全一致。
3.  <strong>自动修复</strong>：若发现不一致，可配置自动修复策略，KFS将自动尝试修复差异数据。

## 常见问题

### Q: KFS支持哪些操作系统和CPU架构？
A: 支持X86_64及主流国产芯片（飞腾、鲲鹏、龙芯、申威等）；操作系统支持CentOS、Redhat、麒麟、统信UOS等主流发行版。

### Q: 安装KFS后，默认的RMI和KUFL端口是多少？
A: RMI端口默认为 `11000`，KUFL端口默认为 `3112`。管控平台默认端口为 `8089`。

### Q: 如何配置KFS以连接Oracle或MySQL作为源端？
A: 在 `flysync.ini` 的源端配置段中，设置 `datasource-type=mysql`（或 `oracle`），并填写对应的 `replication-host`、`replication-port` 及认证信息。
datasource-mysql-conf=<my.cnf 路径>

### Q: 在异构同步（如MySQL到Kingbase）中遇到字符串乱码该如何处理？
A: 在源端配置段（如 `[mysql_master]`）中添加参数 `enable-heterogeneous-master=true`，以启用异构转换处理乱码问题。

### Q: 如何验证KFS同步链路是否正常且数据一致？
A: 通过 `fsrepctl services` 检查状态是否为 `ONLINE`；在管控平台查看<strong>同步成功率</strong>是否为100%，并执行<strong>数据校验任务</strong>比对源端与目标端数据行数及内容。

## 最佳实践

### 监控与告警配置建议
利用KFS企业版监控能力，配置<strong>实时延迟时间</strong>和<strong>同步速度</strong>告警。重点关注 `appliedLatency` 指标，若延迟超过阈值，需排查网络或源端日志解析压力。

### 性能调优参数参考
*   `property=replicator.applier.dbms.maxRowBatchSize`：默认值为 `5000`，可根据网络带宽和目标库性能适当调整，以提升批量写入效率。
*   `repl_auto_recovery_max_attempts`：默认值为 `30`，建议保持默认或根据网络稳定性调整，避免因短暂网络抖动导致同步中断。

### 容灾切换注意事项
在进行异地/同城容灾切换时，需先核对HA集群的节点数量与在线状态。<strong>只有当半数以上节点在线时，HA才会进行选主切换</strong>。切换前请确保源端业务已停止写入或已切换至新主库，避免脑裂或数据冲突。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
