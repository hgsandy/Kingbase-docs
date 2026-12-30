# 金仓数据库生态｜Kingbase FlySync部署实操：从安装到配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档旨在为已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的 DBA 和运维工程师提供一份<strong>可落地的部署与配置指南</strong>。KFS 是一款面向[异构数据源间实时、增量数据同步](https://www.kingbase.com.cn/product/details_552_584.html)的软件，核心基于物理日志解析技术，支持实时/增量同步、断点续传及数据一致性校验。本文档针对已采购用户，旨在解决“怎么装、怎么配”的问题，重点在于正确配置 RMI (默认11000) 和 KUFL (默认3112) 端口，以及准确填写源/目标库的连接信息。安装验证的核心指标包括服务进程存活、管控平台可达性及基础同步链路的连通性。

## 1. 操作目标

### 1.1 本文档适用范围与环境要求

本文档适用于已采购 KFS 的用户，在标准 Linux 环境下进行安装与基础配置。KFS 面向同城/异地容灾、数据库平滑升级替换、数据集中共享与分发等场景。操作前请确保操作系统内核版本符合官方支持列表，并预留足够的磁盘空间用于日志存储与数据缓冲。

### 1.2 预期达成效果

完成本文档操作后，您将成功部署 KFS 服务，建立源端与目标端的同步链路，并通过管控平台实时监控同步状态。<strong>核心目标是实现异构数据源间的实时、增量数据同步，具备断点续传、数据一致性比对修复、可视化管控及高容错能力。</strong>

## 2. 环境准备

### 2.1 系统前置检查清单

在开始安装前，请执行以下基础检查：
1.  <strong>操作系统</strong>：确认 Linux 发行版及内核版本在支持范围内。
2.  <strong>磁盘空间</strong>：确保安装目录及数据目录所在分区有足够空间，建议预留至少 20GB 以上用于日志和临时文件。
3.  <strong>Java 环境</strong>：确认系统已安装兼容版本的 JDK，并配置好 `JAVA_HOME` 环境变量。

### 2.2 依赖项与网络端口规划

KFS 运行依赖特定的网络端口，请在防火墙中提前放行以下端口：

*   <strong>RMI 端口</strong>：默认 <strong>11000</strong>，用于服务间通信。
*   <strong>KUFL 端口</strong>：默认 <strong>3112</strong>，用于日志解析通信。
*   <strong>管控平台端口</strong>：默认 <strong>8089</strong>（HTTP）。
*   <strong>服务中心端口</strong>：默认 <strong>8090</strong>。
*   <strong>比对服务端口</strong>：默认 <strong>8091</strong>。

⚠️ <strong>警告</strong>：请勿将 8088 误认为是默认端口，官方依据中 8088 无默认配置说明。若端口冲突，需在配置文件中修改，并确保所有节点配置一致。

### 2.3 数据库源端/目标端准备要求

*   <strong>源端</strong>：需开启数据库的归档日志模式，并创建具有读取归档日志权限的专用同步用户。
*   <strong>目标端</strong>：需创建与源端结构一致的目标表，或配置 KFS 自动建表功能（若支持）。
*   <strong>网络</strong>：确保源端与目标端之间网络互通，且能访问上述规划的 RMI 和 KUFL 端口。

## 3. 安装部署

### 3.1 解压与安装目录初始化

1.  将安装包上传至服务器指定目录。
2.  执行解压命令，将文件解压至目标安装目录（例如 `/opt/kfs/install`）。

```bash
# 示例命令，具体以实际安装包名称为准
tar -zxvf KFS_Install_Package.tar.gz -C /opt/kfs/install
```

<strong>预期结果</strong>：安装目录下生成 `bin`, `conf`, `lib`, `data` 等标准子目录。

### 3.2 环境变量配置

KFS 不依赖传统的 `KFS_HOME` 等环境变量，而是通过 `flysync.ini` 配置文件管理。请在安装用户（如 `kfs`）的 `~/.bash_profile` 中配置相关路径，以便使用命令行工具。

```bash
# 在 ~/.bash_profile 中添加
export PATH=/opt/kfs/install/bin:$PATH
```

执行 `source ~/.bash_profile` 使配置生效。

### 3.3 服务启动与状态检查

1.  使用 `fspm validate` 校验配置文件 `flysync.ini` 的语法正确性。
2.  使用 `fspm install` 完成服务注册与初始化。
3.  将 `license.dat` 复制到安装目录。
4.  启动服务并检查状态。

```bash
# 1. 校验配置
fspm validate

# 2. 安装服务
fspm install

# 3. 启动服务
replicator start

# 4. 检查服务状态
fsrepctl services
# 或
fsrepctl -service <服务名> status
```

<strong>验证方法</strong>：执行 `fsrepctl services` 后，应看到服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查 `fsrepsvc.log` 日志文件排查原因。

## 4. 配置步骤

### 4.1 管控平台基础配置

KFS 提供统一的可视化管控平台。默认情况下，管控平台通过 HTTP 8089 端口访问。若需修改默认端口，请编辑 `flysync.ini` 中的相关配置项，并重启服务生效。

### 4.2 数据源连接配置

在 `flysync.ini` 中配置源端和目标端的数据库连接信息。这是同步链路建立的基础。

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
# 其他必要参数...
```

<strong>关键参数说明</strong>：
*   `replication-host/port/user/password`：源数据库的连接信息。
*   `datasource-type`：数据源类型（如 mysql, kingbase 等）。
*   `enable-heterogeneous-master=true`：启用异构主库支持。

### 4.3 同步任务拓扑配置

KFS 支持一对一、一对多、多对一、级联等多种同步拓扑结构。在 `flysync.ini` 中通过定义不同的服务段（如 `[kes_slave]`）来配置目标端。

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

### 4.4 关键参数调优建议

*   <strong>断点续传</strong>：KFS 默认支持断点续传。配置参数 `repl_auto_recovery_max_attempts=30`（示例值，默认可能不同，请以实际为准）控制最大重试次数。
*   <strong>自动重连</strong>：配置 `repl_auto_recovery_delay_interval=60s` 和 `repl_auto_recovery_reset_interval=300s` 控制重连间隔。
*   <strong>重试机制</strong>：连接数据源失败时，默认自动重试 <strong>5次</strong>。

⚠️ <strong>警告</strong>：修改配置前务必备份 `flysync.ini`。修改后需重启服务才能生效。

## 5. 验证测试

### 5.1 服务连通性验证

1.  使用 `netstat` 或 `ss` 命令检查 11000, 3112, 8089 等端口是否处于 `LISTEN` 状态。
2.  使用 `fsrepctl wait -state ONLINE -limit 60` 等待服务完全就绪。

### 5.2 基础同步链路验证

1.  在管控平台创建同步任务，选择少量数据进行测试。
2.  在源端插入测试数据。
3.  观察目标端数据是否实时同步。

<strong>验证方法</strong>：查看管控平台的“实时同步速度”和“同步成功率”。若同步成功，目标端应出现新增数据，且管控平台显示 `appliedLastSeqno` 增长。

### 5.3 管控平台监控指标确认

登录管控平台，确认以下指标正常显示：
*   历史/今日/昨日累计同步数据量
*   实时同步速度（条数/分钟）
*   同步成功率
*   实时同步延迟时间（应保持在较低水平，如 <strong>50ms</strong> 以内）

## 6. 常见问题

### Q：KFS 安装过程中，RMI 和 KUFL 端口默认是多少？如果冲突如何修改？
<strong>A</strong>：RMI 端口默认 <strong>11000</strong>，KUFL 端口默认 <strong>3112</strong>。若冲突，请在 `flysync.ini` 中修改对应的 `rmi-port` 和 `kufl-port` 配置项，并重启服务。

### Q：配置数据源连接时，必须填写哪些关键信息？
<strong>A</strong>：必须填写 `replication-host`（IP）、`replication-port`（端口）、`replication-user`（用户）、`replication-password`（密码）以及 `datasource-type`（数据库类型）。

### Q：如果数据库发生主备切换，KFS 能否自动恢复同步？机制是什么？
<strong>A</strong>：能。KFS 支持断点续传和主备集群切换后的自动恢复。配置了 `repl_auto_recovery_*` 参数后，当检测到连接失败或主备切换时，KFS 会自动尝试重连并恢复同步，无需人工干预。

### Q：如何验证 KFS 的同步链路是否真正通畅？
<strong>A</strong>：除了观察目标端数据外，应使用管控平台的“数据一致性比对”功能。KFS 支持数据校验任务，可手动或定时执行校验，若发现不一致，支持自动修复。

### Q：KFS 在同步大表或长事务时，有哪些优化建议？
<strong>A</strong>：建议启用“大事务分片同步”和“多线程并行解析/入库”。对于无主键表，可配置“虚拟主键”。同时，开启“小事务合并入库”以减少目标端写入压力。

## 7. 最佳实践

### 7.1 高可用部署建议

KFS 支持高可用集群部署。建议至少部署 <strong>2 台机器 + 1 个虚拟节点</strong> 的 HA 架构。虚拟节点仅参与仲裁，不承载同步任务。确保 `repl_ha_local_cluster_server_lists` 和 `repl_ha_master_cluster_server_lists` 配置正确，以实现故障自动切换。

### 7.2 大表同步与事务处理注意事项

*   <strong>大表分片</strong>：对于超大表，务必开启分片同步，避免单线程处理导致延迟。
*   <strong>长事务</strong>：KFS 支持长事务同步，但需注意源端长事务可能影响同步延迟，建议监控长事务数量。
*   <strong>DDL 过滤</strong>：在生产环境，建议配置 DDL 过滤规则，避免非必要的结构变更同步到目标端。

### 7.3 日常运维监控重点

日常运维中，请重点关注管控平台的以下指标：
1.  <strong>最大延迟时间</strong>：确保延迟在可接受范围内（如 <strong>50ms</strong>）。
2.  <strong>同步成功率</strong>：若成功率下降，需立即排查网络或数据库连接问题。
3.  <strong>CPU 占用率</strong>：同步进程对源系统的 CPU 占用率应控制在 <strong>5%</strong> 以内，若过高需调整并行线程数。

💡 <strong>建议</strong>：定期执行数据一致性校验任务，并开启同步记录审计，以便在发生数据不一致时快速定位问题根源。

> 注：上方 HA 节点列表未列出虚拟节点。实际部署须按官方要求追加 `<虚拟节点IP>:-1::0`，并保证各节点列表成员一致、在线数过半。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
