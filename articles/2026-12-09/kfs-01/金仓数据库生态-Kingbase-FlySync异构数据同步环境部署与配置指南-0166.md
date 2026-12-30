# 金仓数据库生态｜Kingbase FlySync异构数据同步环境部署与配置指南

本文档旨在为已采购电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）的DBA和运维工程师提供标准化的部署与配置实操指南。KFS是一款面向异构数据平台间实时、增量数据同步的产品，基于物理日志解析技术，支持丰富的异构数据源、多种同步拓扑结构及断点续传。通过本文档，读者将掌握从环境准备、组件安装、链路配置到最终验证的全流程操作，确保在同城/异地容灾、数据库平滑升级替换、数据集中共享与分发等场景中实现数据不丢失、状态可监控及流转数据量可统计。

## 1. 操作目标

### 1.1 本文档适用范围
本指南适用于在Linux（中标麒麟、银河麒麟及其他主流Linux发行版）及Windows操作系统上部署KFS的场景。系统需兼容X86、龙芯、飞腾、鲲鹏等多种CPU硬件体系结构。文档重点覆盖KFS核心组件（Manager、Console、Compare、Replicator）的安装、基础配置及验证方法。

### 1.2 典型应用场景
KFS主要应用于以下业务场景：
- <strong>容灾备份</strong>：实现同城或异地数据实时复制，保障业务连续性。
- <strong>平滑迁移</strong>：支持应用上云迁移、数据库负载均衡及异构数据库间的平滑替换。
- <strong>数据分发</strong>：用于数据分析平台建设，将生产数据实时同步至数仓或数据湖。
- <strong>高可用架构</strong>：配合源端或目标端的主备集群，实现故障自动切换与断点续传。

## 2. 环境准备

### 2.1 系统与环境要求
部署前请确认目标服务器满足以下基础要求：
- <strong>操作系统</strong>：支持中标麒麟、银河麒麟、Red Hat Enterprise Linux、CentOS、Ubuntu等主流Linux发行版，以及Windows Server 2012及以上版本。
- <strong>硬件架构</strong>：兼容Intel/AMD x86_64、LoongArch（龙芯）、ARM64（飞腾/鲲鹏）等架构。
- <strong>用户权限</strong>：建议使用非root用户（如`kfs`或`sync`）进行安装部署，并赋予sudo权限以处理服务启动。

### 2.2 前置依赖检查清单
在执行安装前，请确保系统已安装以下依赖：
1. <strong>Java环境</strong>：KFS管控平台依赖JRE 8或JRE 11，请确保`java -version`命令可用。
2. <strong>网络连通性</strong>：确保KFS各组件间、KFS与源/目标数据库间的网络互通。
3. <strong>时区一致</strong>：建议所有节点时区设置为`Asia/Shanghai`，避免日志时间戳混乱。

### 2.3 网络与端口规划
KFS各组件默认端口如下，请在防火墙中开放相应端口：
- <strong>管控平台（Console）</strong>：默认HTTP端口 <strong>8089</strong>。
- <strong>服务中心（Manager）</strong>：默认端口 <strong>8090</strong>。
- <strong>比对服务（Compare）</strong>：默认端口 <strong>8091</strong>。
- <strong>RMI/JMX通信</strong>：默认端口 <strong>11000/11001</strong>。
- <strong>KUFL中间文件传输</strong>：默认端口 <strong>3112</strong>（源端）/ <strong>3113</strong>（目标端）。

⚠️ <strong>警告</strong>：请勿将8088、8080或8081配置为默认端口，实际部署请以实际规划为准。

## 3. 安装部署

### 3.1 图形化安装（推荐）
对于大多数场景，推荐使用一体化安装包进行图形化安装。
1. 下载Linux/Windows一体化安装包。
2. 执行安装程序，按照向导提示选择安装路径（默认`/opt/kfs/install`）。
3. 安装过程中，系统会自动解压并初始化基础目录结构。

### 3.2 手动部署组件
若需分离部署或自定义组件，可手动部署以下核心组件：
- <strong>服务中心（Manager）</strong>：负责资源管理与任务调度。
- <strong>管控平台（Console）</strong>：提供Web可视化界面。
- <strong>比对服务（Compare）</strong>：用于数据一致性校验。
- <strong>同步程序（Replicator）</strong>：核心数据同步引擎。

### 3.3 服务启动与状态检查
安装完成后，需通过命令行工具验证服务状态。
1. 进入安装目录，执行`fspm install`完成服务注册。
2. 复制`license.dat`至安装目录。
3. 启动同步服务：`replicator start`。
4. 检查服务状态：
```bash
fsrepctl services
```
预期结果：应看到各服务状态显示为 `state: ONLINE`。若显示`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`日志。

💡 <strong>建议</strong>：在生产环境中，建议配置`fsrepctl wait -state ONLINE -limit 60`命令，在脚本中自动等待服务就绪，避免因启动顺序导致的任务失败。

## 4. 配置步骤

### 4.1 注册数据源
在管控平台Console中，首先需注册源端和目标端数据库连接信息。
1. 登录管控平台（默认端口8089）。
2. 进入“数据源管理”，点击“新建”。
3. 填写数据库类型（如MySQL、KingbaseES等）、IP、端口、用户名及密码。
4. 点击“测试连接”，确保连通性正常。

### 4.2 创建同步链路
1. 进入“同步链路管理”，点击“新建链路”。
2. 选择已注册的源端和目标端数据源。
3. 配置同步模式（实时同步/全量搬迁/增量同步）。
4. 指定同步对象：默认解析所有表对象DML，也可通过参数指定特定库下的表。

### 4.3 关键参数配置说明
KFS的核心配置位于安装目录下的`flysync.ini`文件中。以下为目标端（Slave）与源端（Master）的关键配置示例：

<strong>源端配置片段（MySQL Master）：</strong>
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
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
```

<strong>目标端配置片段（KingbaseES Slave）：</strong>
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

⚠️ <strong>警告</strong>：`replication-password`中的`<占位符>`需替换为实际密码。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。

## 5. 验证测试

### 5.1 链路连通性验证
配置完成后，需在管控平台查看链路状态。
1. 刷新同步链路页面，观察状态指示灯。
2. 执行`fsrepctl status`查看详细状态。
预期结果：链路状态应显示为`state: ONLINE`，且`appliedLastSeqno`数值持续增长，`appliedLatency`保持在较低水平。

### 5.2 数据一致性比对
为确保数据准确，需执行一致性比对。
1. 在管控平台选择目标链路，点击“启动比对”。
2. 比对服务将对比源端与目标端的数据哈希值。
预期结果：比对完成后，若结果显示“一致”，则说明数据同步无误；若有差异，需根据比对报告进行修复。

### 5.3 性能基线观察
KFS企业版支持高性能同步，典型指标如下：
- <strong>最小数据同步延迟</strong>：50ms（取决于网络与源库负载）。
- <strong>源系统CPU占用率</strong>：同步进程对源系统的CPU占用率应控制在 <strong>5%以内</strong>。
- <strong>极限同步性能</strong>：单个数据源日增归档量支持≤5TB（需结合硬件配置确认）。

💡 <strong>建议</strong>：在业务低峰期进行首次全量搬迁测试，记录吞吐量基线。生产环境增量同步性能受网络带宽、源库归档生成速度及目标库写入能力共同影响，<strong>文档给出的全量搬迁口径</strong>为常见全量搬迁参考值，但具体性能需结合现场硬件条件评估。

## 6. 常见问题

### Q：服务启动失败，提示端口冲突怎么办？
A：检查`netstat -tlnp`确认8089、8090、8091及RMI端口是否被占用。若有冲突，修改`flysync.ini`或`config.properties`中的端口配置，并重启服务。

### Q：同步延迟高，如何排查？
A：首先检查源库归档日志生成速度是否滞后；其次检查网络带宽是否打满；最后检查目标库写入负载。若`appliedLatency`持续升高，可尝试调整`repl_auto_recovery_delay_interval`参数。

### Q：异构类型不兼容如何处理？
A：KFS支持丰富的异构数据源，但部分特殊数据类型或DDL操作可能需额外配置。请确保源端和目标端驱动版本兼容，并在`flysync.ini`中正确配置`datasource-type`。

### Q：断点续传触发机制是什么？
A：当数据库重启、主备集群切换或同步软件故障后重启时，KFS会自动基于日志序列号（Seqno）进行断点续传。恢复参数默认值为：`repl_auto_recovery_max_attempts=30`、`repl_auto_recovery_delay_interval=60s`、`repl_auto_recovery_reset_interval=300s`（示例值可调整）。

### Q：资源配额超限如何解决？
A：在`flysync.ini`中配置`resource-quota`相关参数，限制同步进程对CPU、内存及IO的使用比例。若业务高峰期出现配额限制，可适当放宽配额或错峰执行全量搬迁。

## 7. 最佳实践

### 7.1 集中部署 vs 分离部署选择
- <strong>集中部署</strong>：KFS与数据库部署在同一机器，适用于测试环境或资源受限场景，管理简单但存在资源竞争风险。
- <strong>分离部署</strong>：KFS独立部署，适用于生产环境，可独立扩缩容，避免同步进程影响业务数据库性能。

### 7.2 高可用与容灾配置建议
KFS支持高可用（HA）架构，需至少2台机器加1个虚拟节点。
1. 配置`config.properties`中的`nodeId`和`nodeLists`，确保集群成员一致。
2. 在`flysync.ini`中配置`repl_ha_local_cluster_*`和`repl_ha_master_cluster_*`。
3. 虚拟节点端口写为-1（如`DB_HOST:-1::0`），仅参与仲裁，不承载同步。
4. <strong>未达到半数节点在线时HA不会选主</strong>，部署前务必核对节点数量与在线状态。

### 7.3 性能优化建议
- <strong>开启压缩</strong>：启用KUFL中间文件存储/数据传输压缩，减少网络IO。
- <strong>多线程并行</strong>：KFS默认支持多线程并行解析与入库，确保源库归档生成速度跟得上。
- <strong>小事务合并</strong>：启用小事务合并入库功能，降低目标库写入压力。
- <strong>资源配额</strong>：合理设置资源配额，防止同步进程抢占业务资源，确保源系统CPU占用率低于5%。

具体兼容性建议联系厂商确认，性能指标需结合版本与硬件条件评估。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
