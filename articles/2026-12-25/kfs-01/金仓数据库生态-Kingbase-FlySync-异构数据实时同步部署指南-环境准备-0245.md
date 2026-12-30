# 金仓数据库生态｜Kingbase FlySync 异构数据实时同步部署指南：环境准备

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d82e4fce-e456-4a4c-94f6-5f9d3ad0267c.webp)

本文旨在指导 DBA 和运维工程师在 Linux 环境下完成电科金仓异构数据同步软件 Kingbase FlySync（简称 KFS）的安装、基础配置及高可用（HA）部署验证。KFS 面向异地容灾和数据集中共享场景，采用物理日志解析技术，实现异构数据平台间的实时、增量数据同步，保证数据不丢失、状态可监控、流转量可统计。

## 环境准备

在开始部署前，请确认运行环境符合以下要求。KFS 支持中标麒麟、银河麒麟及其他主流 Linux 发行版，兼容 X86、龙芯、飞腾、鲲鹏等 CPU 硬件体系结构。

<strong>前置检查清单：</strong>

1.  <strong>Java 环境</strong>：确认系统已安装匹配版本的 Java 运行环境。
2.  <strong>网络端口</strong>：确保防火墙已放行必要端口。
    *   RMI 端口：默认 <strong>11000</strong>
    *   管控平台端口：默认 <strong>8089</strong>
    *   服务中心端口：默认 <strong>8090</strong>
    *   比对服务端口：默认 <strong>8091</strong>
    *   KUFL 端口：默认 <strong>3112</strong>
    *   ⚠️ <strong>注意</strong>：HA 配置示例中常出现 8081 端口，此为示例值，非官方默认管控端口，实际部署请以实际配置为准。
3.  <strong>源端配置</strong>：确保源数据库已开启必要的日志模式（如 Oracle 归档日志、MySQL Binlog），这是物理日志解析技术的基础。

## 安装部署

请按照以下步骤在目标服务器上进行安装。所有操作建议在非 root 用户下执行，并将文件解压至 `$HOME` 目录下。

### 步骤 1：解压安装包

将安装包上传至服务器，并解压至安装目录。

```bash
# 示例：解压安装包
tar -zxvf kingbaseflysync_install_package.tar.gz
```

<strong>预期结果</strong>：生成 `kingbaseflysync` 目录，包含 `manager`（服务中心）、`console`（管控平台）、`replicator`（同步程序）等子目录。

<strong>验证方法</strong>：执行 `ls -l` 确认目录结构完整，包含上述核心组件文件夹。

### 步骤 2：初始化配置

进入安装目录，创建 `flysync.ini` 配置文件。该文件位于 `$HOME` 下，由 `fspm` 工具管理。

<strong>预期结果</strong>：生成 `flysync.ini` 文件，包含 `[defaults]` 及后续服务段配置。

### 步骤 3：校验与安装

使用 `fspm` 工具进行配置校验和安装。

```bash
# 执行校验，不带参数
fspm validate

# 执行安装
fspm install
```

<strong>预期结果</strong>：校验通过后，系统生成 profile 脚本并更新环境变量。

<strong>验证方法</strong>：检查 `$HOME/.bash_profile` 中是否包含 KFS 相关路径配置。

### 步骤 4：启动服务

复制有效的 `license.dat` 到安装目录，然后启动同步程序。

```bash
# 复制许可证
cp license.dat /opt/kfs/install/

# 启动 replicator
replicator start
```

<strong>预期结果</strong>：同步程序启动，日志中显示服务初始化完成。

<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中包含 `state: ONLINE`。

## 配置步骤

KFS 的核心配置涉及 `flysync.ini` 和 HA 专用的 `config.properties`。请根据拓扑结构准确填写。

### 关键配置文件：flysync.ini

该文件定义了源端和目标端的连接信息及同步规则。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA 集群模式开关
repl_ha_cluster_mode=true
# 目标端集群配置
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
# 源端集群配置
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
datasource-mysql-conf=<my.cnf 路径>
enable-heterogeneous-master=true
# 同步范围控制：仅同步 flysync 库下的对象
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值）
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

<strong>关键点说明</strong>：

*   <strong>同步范围</strong>：`property=replicator.filter.replicate.do` 控制同步对象范围，如 `flysync.*` 表示同步指定库下所有表的 DML。
*   <strong>恢复参数</strong>：`repl_auto_recovery_max_attempts` 等参数默认值为 30、60s、300s，手册中的其他数值仅为示例，请按实际环境调整。

### 高可用（HA）配置：config.properties

HA 部署需在 Manager 或 Replicator 的 `conf` 目录下创建 `config.properties`。

```properties
dataPath=../data
groupId=kfsha_target
nodeId=DB_HOST:8081::100
nodeLists=DB_HOST:8081::100,DB_HOST:8081::90
```

<strong>HA 配置硬约束</strong>：

1.  <strong>节点格式</strong>：`nodeId` 格式为 `IP:PORT::PRIORITY`，优先级数字越大越优先。
2.  <strong>虚拟节点</strong>：HA 至少需 2 台物理机器加 1 个虚拟节点。虚拟节点 `nodeId` 端口写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁，不承载同步。
3.  <strong>一致性</strong>：`config.properties` 中的 `nodeLists` 必须与 `flysync.ini` 中的 `repl_ha_local_cluster_server_lists`（目标端）和 `repl_ha_master_cluster_server_lists`（源端）成员集合完全一致，不得混列。
4.  <strong>选主规则</strong>：未达到半数节点在线时，HA 不会进行主节点切换。

## 验证测试

部署完成后，请按以下步骤验证同步链路是否正常。

### 1. 组件健康检查

通过管控平台（Console）查看各节点状态。

<strong>验证方法</strong>：

*   浏览器访问管控平台（默认端口 8089，若自定义则访问对应端口）。
*   确认各组件状态显示为 `ONLINE`。
*   检查日志文件 `fsrepsvc.log`、`failure_record_file.log` 无 `ERROR` 级别报错。

### 2. 同步链路验证

在源端数据库执行简单的 DML 操作，观察目标端数据变化。

<strong>操作步骤</strong>：

1.  源端执行：`INSERT INTO test_table VALUES (1);`
2.  目标端查询：`SELECT * FROM test_table;`

<strong>预期结果</strong>：目标端应能实时查到插入的数据。

<strong>监控指标</strong>：在 Console 平台查看“流转量”统计，确认同步流量不为零，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在较低水平。

### 3. HA 故障切换验证（可选）

模拟主节点宕机，观察备用节点是否自动接管。

⚠️ <strong>警告</strong>：此操作会导致短暂的服务中断，请在维护窗口执行。

<strong>验证方法</strong>：

*   停止主节点进程。
*   观察备用节点日志，确认其状态切换为 `ONLINE` 并接管服务。
*   确认 `state: ONLINE` 在备用节点上生效。

## 常见问题

### Q: 启动 Manager 失败，提示端口占用？
A: 检查 `8089`（管控平台）、`8090`（服务中心）及 `RMI 11000` 端口是否被其他进程占用。使用 `netstat -tlnp | grep <端口号>` 排查。

### Q: Console 页面无法访问？
A: 检查防火墙是否放行管控平台端口（默认 8089），确认 `console` 进程是否启动成功（查看 `console.log` 是否有异常堆栈）。

### Q: 同步链路建立成功，但目标端无数据？
A: 检查 `replicator.filter.replicate.do` 配置是否正确；确认源端数据库日志模式是否开启（如 Oracle 归档日志）；检查源端表是否有主键/唯一键（部分场景要求）。

### Q: HA 模式下，备用节点未自动切换？
A: 检查 `config.properties` 中 `nodeId` 的优先级配置是否正确；检查网络连接是否稳定，确保心跳包正常发送；确认在线节点数是否达到半数以上。

### Q: 安装后进程频繁重启？
A: 检查内存配置是否充足；查看日志中是否有 `OutOfMemoryError` 或数据库连接超时错误。

## 最佳实践

💡 <strong>建议</strong>：

1.  <strong>性能调优</strong>：根据硬件资源（CPU/内存）调整 `replicator` 的线程池大小。对于大表同步，建议先进行全量同步，再开启增量同步，避免初期压力过大。
2.  <strong>监控与告警</strong>：启用 KFS 内置的监控接口，定期采集同步延迟、吞吐量指标。配置关键错误日志告警（如连接断开、解析失败）。
3.  <strong>安全加固</strong>：修改默认端口号，避免暴露在公网。启用 Console 平台的用户认证和权限管理，限制操作权限。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
