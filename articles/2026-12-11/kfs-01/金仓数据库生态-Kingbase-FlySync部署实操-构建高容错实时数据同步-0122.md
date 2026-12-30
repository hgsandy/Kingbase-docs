# 金仓数据库生态｜Kingbase FlySync部署实操：构建高容错实时数据同步

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2cf352a7-f489-4139-a737-35ac08c7fec2.webp)

本文旨在指导DBA和运维工程师完成<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的标准化部署与配置。通过本文，您将掌握如何在异构数据源与目标数据库之间建立高容错、低延迟的实时数据同步链路。KFS基于物理日志解析技术，支持异构平台间的实时增量同步，具备断点续传、故障自动恢复及数据一致性比对修复能力。

## 1. 操作目标与环境准备

### 1.1 操作目标
本次操作的目标是部署KFS实例，配置源端与目标端的同步链路，并验证同步链路的实时性与数据一致性。适用场景包括多种主流关系型数据库向金仓数据库（KingbaseES）或其他异构数据库的实时增量同步。

### 1.2 环境准备
在开始安装前，请确保满足以下环境要求：
*   <strong>系统要求</strong>：支持主流Linux发行版（如CentOS 7/8, Ubuntu 18.04/20.04等）。
*   <strong>依赖项</strong>：安装JDK（建议JDK 8或以上版本），并确保源端数据库客户端驱动可用。
*   <strong>前置检查清单</strong>：
    *   <strong>源端日志</strong>：确认源数据库已开启归档日志或Redo日志，这是KFS进行物理日志解析的基础。
    *   <strong>网络连通性</strong>：测试管控平台、服务中心、源数据库及目标数据库之间的端口连通性。
    *   <strong>磁盘规划</strong>：KFS企业版支持单数据源日增归档量极限≤5TB，请根据实际日增量预留足够的磁盘空间用于KUFL中间文件存储。

## 2. 安装部署

### 2.1 组件规划与端口分配
KFS支持分离部署和集中部署两种模式。
*   <strong>分离部署</strong>：推荐生产环境使用，将管控平台、服务中心与同步服务分离，提升系统稳定性与扩展性。
*   <strong>集中部署</strong>：仅在特定场景（如使用redo方式同步或ESV7兼容模式）下考虑，需注意资源争抢风险。

<strong>关键端口规划</strong>：
*   <strong>RMI端口</strong>：默认 `11000`，用于服务间通信。
*   <strong>KUFL端口</strong>：默认 `3112`，用于中间文件传输。
*   <strong>管控平台端口</strong>：默认 `8089`。
*   <strong>服务中心端口</strong>：默认 `8090`。
*   <strong>比对服务端口</strong>：默认 `8091`。
*   ⚠️ <strong>警告</strong>：请确保防火墙已开放上述端口，避免端口冲突导致服务启动失败。

### 2.2 安装步骤

<strong>步骤1：解压安装包</strong>
将安装包上传至服务器，并在安装用户 `$HOME` 目录下解压。
```bash
# 假设安装包为 kfs.tar.gz
tar -zxvf kfs.tar.gz
```
<strong>预期结果</strong>：生成 `install` 目录及必要的配置文件模板。

<strong>步骤2：配置 flysync.ini</strong>
在安装用户 `$HOME` 下创建或编辑 `flysync.ini` 文件。该文件是KFS的核心配置，需包含 `[defaults]`、源端服务段（如 `[mysql_master]`）和目标端服务段（如 `[kes_slave]`）。

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA集群配置示例（若需高可用）
repl_ha_cluster_mode=true
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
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
replication-password=<您的密码>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 过滤规则示例
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
# 自动恢复参数（示例值，实际请根据业务调整）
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
replication-password=<您的密码>
datasource-type=kingbase
```
<strong>预期结果</strong>：配置文件语法正确，路径与权限无误。

<strong>步骤3：校验与安装</strong>
使用 `fspm` 工具进行配置校验并安装服务。
```bash
# 校验配置
fspm validate

# 安装服务
fspm install
```
<strong>预期结果</strong>：校验通过无报错，服务安装成功，`profile-script` 被更新。

<strong>步骤4：复制License并启动</strong>
将 `license.dat` 复制到 `install-directory` 下，并启动复制器。
```bash
# 复制License
cp license.dat /opt/kfs/install/

# 启动复制器
replicator start
```
<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认所有服务 `state` 显示为 `ONLINE`。

## 3. 配置步骤

### 3.1 同步链路配置
*   <strong>源端配置</strong>：对于Oracle源端，若需离线日志解析，KFS支持与数据库不同机器部署，并集成Logminer工具获取Redo日志。
*   <strong>目标端配置</strong>：确保目标库同步用户具备足够的权限（如读写、执行存储过程等）。
*   <strong>KUFL传输</strong>：KFS使用内部统一格式的加密跟踪文件（KUFL）进行端到端传输，支持压缩以节省带宽。

### 3.2 关键参数调优
*   <strong>数据转换与过滤</strong>：在 `flysync.ini` 中配置 `property=replicator.filter.replicate.do` 来控制同步对象范围。支持模式名、表名、列名映射，以及DDL过滤、大小写转换、大事务分片等高级功能。
*   <strong>高容错配置</strong>：
    *   <strong>断点续传</strong>：KFS默认支持断点续传，中断后重启可自动从断点继续。
    *   <strong>故障恢复</strong>：配置 `repl_auto_recovery_max_attempts`（默认30次）、`repl_auto_recovery_delay_interval`（默认60s）等参数，实现故障自动恢复。

💡 <strong>建议</strong>：在生产环境中，建议将 `repl_auto_recovery_max_attempts` 设置为大于30的值，以应对网络波动等临时故障，减少人工干预。

## 4. 验证测试

### 4.1 基础连通性验证
在管控平台（默认端口8089）登录，检查是否成功识别源端与目标端实例。查看KUFL文件生成日志，确认传输链路通畅。

### 4.2 同步功能验证
*   <strong>实时性测试</strong>：在源端插入测试数据，观察管控平台上的“实时延迟”指标。KFS企业版支持最小数据同步延迟50ms，请监控此指标以验证性能。
*   <strong>数据一致性比对</strong>：使用KFS内置的比对服务（默认端口8091）对源端和目标端数据进行比对。模拟同步中断场景，验证断点续传与数据修复能力。

### 4.3 性能与稳定性验证
*   <strong>吞吐量测试</strong>：模拟高并发写入，监控同步速度。KFS支持单数据源日增归档量极限≤5TB，请根据实际硬件配置评估性能表现。
*   <strong>监控指标检查</strong>：重点关注管控平台上的“同步成功率”、“最大延迟时间”及“实时延迟TOP10”。<strong>同步成功率应保持在99.9%以上</strong>，若出现延迟突增，需检查网络带宽或目标库写入性能。

## 5. 常见问题

### Q：同步延迟突然增大怎么办？
A：首先检查网络带宽是否饱和，KUFL传输压缩是否开启；其次查看监控中的“实时延迟TOP10”，定位是否存在大事务或长事务；最后检查目标库的写入性能是否成为瓶颈。

### Q：Oracle源端如何配置离线日志解析？
A：确保KFS服务与Oracle数据库部署在不同机器上，避免资源争抢。在配置中启用Logminer工具，并指向正确的Redo日志路径，确保解析权限正确。

### Q：异构表结构不一致如何映射？
A：利用KFS提供的模式名/表名/列名映射功能，在 `flysync.ini` 中定义转换规则。对于不支持的DDL语法，配置过滤规则予以忽略，确保同步链路不因结构差异中断。

### Q：同步中断后如何恢复？
A：KFS默认启用断点续传。服务重启后，同步进程会自动从最后成功提交的序列号（Seqno）处继续同步，无需重新全量同步，确保数据不丢失。

### Q：管控平台无法访问？
A：请检查防火墙是否开放了管控平台默认端口8089，以及RMI端口11000和KUFL端口3112。同时确认服务进程状态，通过 `fsrepctl services` 查看各组件是否处于 `ONLINE` 状态。

## 6. 最佳实践

*   <strong>部署建议</strong>：生产环境强烈建议采用<strong>分离部署</strong>模式，将管控、服务与同步进程分离，避免资源竞争，提升系统整体稳定性。
*   <strong>监控告警</strong>：配置监控告警规则，当同步成功率低于99.9%或延迟超过业务阈值时，通过邮件或短信通知运维人员，实现快速响应。
*   <strong>数据压缩</strong>：开启KUFL传输压缩功能，特别是在跨广域网或带宽受限的场景下，可显著降低网络带宽占用。
*   <strong>定期比对</strong>：建议每周执行一次全量数据一致性比对，确保长期运行下的数据准确性，及时发现并修复潜在的数据不一致问题。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
