# 金仓数据库生态｜Kingbase FlySync异构数据集成：部署与实时同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文档面向已采购<strong>电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)</strong>的DBA和运维工程师，旨在提供一份从0到1的实操指南。操作目标是在Linux环境下快速完成KFS的安装、配置，实现异构数据（如Oracle、MySQL到KingbaseES等）的实时同步，并验证同步链路的健康度。适用环境为支持多种主流数据库及数据源的[异构数据集成场景](https://www.kingbase.com.cn/solution/details_556_751.html)，需确保源端与目标端网络互通，且具备相应的数据库账号权限。

## 1. 操作目标与环境准备

### 1.1 本文档适用范围

KFS是一款基于物理日志解析技术的异构数据同步软件，支持同城/异地容灾、数据集中共享及应用上云等场景。其核心能力包括亚秒级实时同步、增量数据流转、断点续传及事务级一致性保证。本文档涵盖KFS的标准安装链路、HA（高可用）部署配置、同步任务过滤配置、链路验证及数据一致性校验修复流程。

<strong>注意</strong>：KFS是数据同步工具，与KingbaseES（KES）数据库是不同产品，严禁混淆。KFS不承载业务数据存储与查询，仅作为数据集成平台运行。

### 1.2 系统与环境前置检查清单

在开始安装前，请确认以下环境准备就绪：
1.  <strong>操作系统</strong>：主流Linux发行版（如CentOS、Ubuntu等），需具备root或sudo权限。
2.  <strong>Java环境</strong>：KFS运行依赖Java Runtime Environment (JRE)，建议版本JDK 1.8或以上。
3.  <strong>网络端口</strong>：确保防火墙开放以下默认端口，或根据实际规划开放自定义端口：
    *   <strong>RMI端口</strong>：默认 <strong>11000</strong>
    *   <strong>KUFL端口</strong>：默认 <strong>3112</strong>
    *   <strong>管控平台端口</strong>：默认 <strong>8089</strong>
    *   <strong>服务中心端口</strong>：默认 <strong>8090</strong>
    *   <strong>比对服务端口</strong>：默认 <strong>8091</strong>
    *   ⚠️ <strong>警告</strong>：HA部署示例中常出现端口 <strong>8081</strong>，此为示例端口而非默认值。
4.  <strong>数据库账号</strong>：源端和目标端需具备具备读取日志权限的同步账号（如`sync_user`），以及具备DDL/DML执行权限的管理账号。

## 2. 安装部署实操

### 2.1 下载与解压安装

1.  <strong>解压安装包</strong>：将KFS安装包上传至目标服务器，并在安装用户（如`kfs`）的 `$HOME` 目录下解压。
2.  <strong>初始化配置</strong>：在安装用户目录下创建 `flysync.ini` 配置文件。该文件是KFS的核心配置，所有服务参数均在此定义。

```ini
# 示例：flysync.ini 基础结构
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# HA相关配置见下文
```

3.  <strong>验证配置</strong>：执行 `fspm validate` 命令校验 `flysync.ini` 语法。
    *   <strong>预期结果</strong>：命令返回 `Validation passed` 或类似成功提示，无报错信息。

4.  <strong>执行安装</strong>：运行 `fspm install` 命令。该命令会读取 `flysync.ini` 并生成必要的启动脚本和环境变量配置。
    *   <strong>预期结果</strong>：安装目录 `/opt/kfs/install` 下生成相应的服务脚本和日志目录。

5.  <strong>部署License</strong>：将获取的 `license.dat` 文件复制到 `install-directory` 目录下。
    *   <strong>预期结果</strong>：文件存在于安装目录中，后续服务启动时将被加载。

### 2.2 服务启动与状态检查

1.  <strong>启动服务</strong>：执行 `replicator start` 启动KFS核心同步服务。
2.  <strong>检查状态</strong>：使用 `fsrepctl services` 或 `fsrepctl -service <服务名> status` 查看服务状态。
    *   <strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`。

⚠️ <strong>警告</strong>：不要使用 `start.sh` 或手动设置 `KFS_HOME`、`RMI_PORT` 等环境变量，这些配置应写在 `flysync.ini` 的 `[defaults]` 中，由 `fspm install` 自动更新 profile 脚本。

## 3. 关键配置步骤

### 3.1 基础服务配置（端口与HA）

KFS支持高可用（HA）部署，至少需要2台机器加1个虚拟节点。HA配置分为源端集群（Master）和目标端集群（Local），两者配置项不同，不得混用。

<strong>源端（Master）配置示例</strong>：
```ini
[defaults]
repl_ha_cluster_mode=true
repl_ha_master_cluster_group_id=kfsha_source
repl_ha_master_cluster_server_lists=DB_HOST:8081::100
```

<strong>目标端（Local）配置示例</strong>：
```ini
[defaults]
repl_ha_local_cluster_group_id=kfsha_target
repl_ha_local_cluster_server_lists=DB_HOST:8081::100
repl_ha_local_cluster_node_id=DB_HOST:8081::100
```

⚠️ <strong>警告</strong>：`repl_ha_local_cluster_server_lists` 仅包含目标集群成员，`repl_ha_master_cluster_server_lists` 仅包含源集群成员。HA配置中的端口（如8081）为示例值，实际部署需确保节点间网络互通。虚拟节点端口可设为 `-1`（如 `DB_HOST:-1::0`）仅参与仲裁。

### 3.2 同步任务与范围过滤配置

在 `flysync.ini` 中定义具体的同步任务（如 `mysql_master` 和 `kes_slave`）。关键参数包括数据源类型、连接信息及同步过滤规则。

```ini
[mysql_master]
role=master
master=DB_HOST
datasource-type=mysql
datasource-mysql-conf=<my.cnf 路径>
replication-user=sync_user
replication-password=<占位符>
enable-heterogeneous-master=true
# 关键：指定同步范围
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001

[kes_slave]
role=slave
master=DB_HOST
datasource-type=kingbase
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
```

<strong>关键配置说明</strong>：
*   `property=replicator.filter.replicate.do`：用于控制同步对象范围。例如 `flysync.*` 表示同步 `flysync` 模式下的所有对象。dbselector.db 只用于指定解析哪个逻辑库；同步范围由 property=replicator.filter.replicate.do 控制。
*   恢复参数默认值：`repl_auto_recovery_max_attempts=30`，`repl_auto_recovery_delay_interval=60s`，`repl_auto_recovery_reset_interval=300s`。这些是默认值，非示例值。

## 4. 验证测试与一致性校验

### 4.1 链路连通性验证

配置完成后，需验证同步链路是否连通及数据流转是否正常。

1.  <strong>等待同步启动</strong>：执行 `fsrepctl wait -state ONLINE -limit 60` 等待服务进入在线状态。
    *   <strong>预期结果</strong>：命令在60秒内返回成功，服务状态变为 `state: ONLINE`。
2.  <strong>检查同步状态</strong>：使用 `fsrepctl status` 查看 `appliedLastSeqno` 是否持续增长，以及 `appliedLatency` 是否在合理范围内。
    *   <strong>预期结果</strong>：`appliedLastSeqno` 数值不断增大，表示数据正在实时同步；延迟保持在亚秒级或秒级以内。

### 4.2 数据一致性校验与差异修复

KFS提供内置的一致性校验功能，支持图形化界面、命令行、抽样、全量及MD5模式。

1.  <strong>执行校验</strong>：通过KFS管控平台或命令行启动校验任务。
    *   <strong>模式选择</strong>：对于大数据量，建议先使用<strong>抽样</strong>或<strong>MD5</strong>模式进行快速比对；对于关键业务，使用<strong>全量</strong>模式。
2.  <strong>查看校验报告</strong>：校验完成后，查看差异数据列表。
3.  <strong>修复差异</strong>：
    *   <strong>自动修复</strong>：若启用自动修复功能，KFS可根据校验结果自动修正目标端数据。
    *   <strong>手动修复</strong>：根据校验报告，手动在目标端执行SQL修正。

⚠️ <strong>警告</strong>：自动修复操作会修改目标端数据，执行前务必确认目标端数据允许被覆盖，并建议在低峰期进行。

## 5. 常见问题与最佳实践

### 5.1 高频故障排查（FAQ）

### Q：KFS支持哪些异构数据源组合？我的Oracle 11g到KingbaseES V8的同步是否支持？
A：KFS支持广泛的异构组合。源端支持Oracle 10g-19c，目标端支持KingbaseES V7-V9。因此Oracle 11g到KingbaseES V8的同步是完全支持的。具体兼容性建议联系厂商确认。

### Q：安装KFS后，默认监听端口是多少？HA部署时需要注意什么？
A：默认RMI端口为11000，KUFL端口为3112。HA部署配置中示例端口为8081，此为示例值，非默认值。需确保HA节点间网络互通，且未达到半数节点在线时HA不会选主。

### Q：如何配置只同步特定表或特定Schema的数据？
A：通过配置 `property=replicator.filter.replicate.do` 属性来实现。例如，设置值为 `flysync.*` 或具体表名，以精确控制同步范围，减少无效数据传输。

### Q：同步过程中发现源端和目标端数据不一致，如何修复？
A：KFS提供一致性校验功能，支持图形化、命令行、抽样、全量及MD5模式。校验发现差异后，可启用自动修复功能或根据校验报告手动修正目标端数据，确保最终一致性。

### Q：KFS的同步延迟是多少？性能如何保障？
A：KFS基于物理日志解析技术，可实现<strong>亚秒级</strong>的实时同步。支持断点续传和事务级一致性保证。对于高吞吐场景，建议根据实际数据量调整缓存参数，并监控CPU/内存资源占用情况。

### 5.2 项目落地最佳实践建议

💡 <strong>建议</strong>：在生产环境部署前，务必在测试环境进行<strong>全链路压测</strong>，特别是针对大事务和长事务场景，验证断点续传和恢复参数（如 `repl_auto_recovery_max_attempts`）的有效性。

💡 <strong>建议</strong>：HA部署时，确保虚拟节点仅参与仲裁，不承载同步流量。配置 `nodeId` 和 `nodeLists` 时，源端和目标端集群成员必须严格区分，不得混列，以避免脑裂或同步异常。

💡 <strong>建议</strong>：定期执行数据一致性校验，尤其是全量校验，以发现潜在的数据漂移问题。校验频率可根据业务重要性设定，关键业务建议每日或每周执行一次全量校验。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
