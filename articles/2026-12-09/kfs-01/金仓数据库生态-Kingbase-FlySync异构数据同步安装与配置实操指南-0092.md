# 金仓数据库生态｜Kingbase FlySync异构数据同步安装与配置实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7ef55ee6-7320-4541-8521-a34084bd644e.webp)

本文旨在为DBA和运维工程师提供一份<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的实操指南。通过标准化的安装步骤与配置模板，帮助读者快速完成异构数据源的实时同步链路搭建。本文重点覆盖从环境检查、服务安装、核心配置到故障排查的全流程，确保在最小延迟和高吞吐场景下，同步链路能够稳定运行。

## 1. 操作目标与适用环境

### 1.1 本文目标
本指南的目标是帮助读者在Linux环境下，独立部署并配置KFS，实现<strong>源端与目标端数据库之间的实时、增量数据同步</strong>。我们将重点解决以下核心问题：
- 完成KFS服务的安装与基础环境验证。
- 配置源端/目标端连接参数及同步规则。
- 验证同步链路连通性，并通过管控平台监控同步延迟与成功率。

### 1.2 适用场景与版本
KFS主要面向<strong>异构数据源间的实时同步</strong>场景，包括同城/异地容灾、平滑升级、数据共享分发及应用上云。它基于物理日志解析技术（如Kingbase xlogical日志、SQLServer CDC等），支持任意方向按需流转。

<strong>适用版本说明</strong>：
- <strong>数据库环境</strong>：默认以KingbaseES V9为目标端环境，源端支持多种主流关系型数据库。
- <strong>KFS版本</strong>：本文配置逻辑适用于KFS企业版，该版本具备高性能同步能力，<strong>最小延迟可达50ms</strong>，单数据源日增归档量极限支持≤5TB。

## 2. 环境准备与前置检查

在开始安装前，必须确保底层环境与网络策略满足KFS的运行要求。

### 2.1 系统依赖与硬件要求
KFS独立于数据库运行，不承载业务数据存储。
- <strong>操作系统</strong>：Linux发行版（如CentOS 7+、Ubuntu 18.04+）。
- <strong>JDK环境</strong>：需安装JDK 8或更高版本，确保`java`命令在系统PATH中可用。
- <strong>资源配额</strong>：企业版支持多处理器、多线程并行解析。建议为KFS实例分配足够的CPU与内存，<strong>源系统CPU占用率应控制在5%以内</strong>，以避免影响业务数据库性能。

### 2.2 网络与端口检查清单
KFS依赖特定的端口进行内部通信与外部管控，请在防火墙中放行以下端口：

| 端口号 | 用途 | 备注 |
| :--- | :--- | :--- |
| <strong>11000</strong> | RMI端口 | KFS实例默认RMI端口，用于服务间通信 |
| <strong>3112</strong> | KUFL端口 | KFS服务默认KUFL端口，用于日志捕获传输 |
| <strong>8089</strong> | 管控平台 | 可视化管控默认HTTP端口 |
| <strong>8090</strong> | 服务中心 | 默认端口 |
| <strong>8091</strong> | 比对服务 | 默认端口 |

⚠️ <strong>警告</strong>：请确保上述端口未被其他进程占用。若需自定义KUFL端口，需在配置文件中同步修改，并确保源端与目标端配置一致。

## 3. KFS 安装部署实操

### 3.1 解压与目录规划
1.  <strong>解压安装包</strong>：
    将KFS安装包上传至服务器，并在安装用户（如`kfs`）的 `$HOME` 目录下解压。
    ```bash
    tar -zxvf kfs-install-package.tar.gz -C /opt/kfs/
    ```
2.  <strong>编写配置文件</strong>：
    在安装用户 `$HOME` 目录下创建 `flysync.ini` 文件。这是KFS的核心配置文件，定义了服务角色、数据源连接及HA集群信息。

    <strong>预期结果</strong>：`/home/kfs/flysync.ini` 文件创建成功，且包含 `[defaults]`、源端服务段（如`[mysql_master]`）和目标端服务段（如`[kes_slave]`）。

### 3.2 服务启动与状态验证
1.  <strong>校验配置</strong>：
    执行校验命令，确保`flysync.ini`语法正确。
    ```bash
    fspm validate
    ```
    <strong>预期结果</strong>：无报错输出，提示配置校验通过。

2.  <strong>安装服务</strong>：
    ```bash
    fspm install
    ```
    <strong>预期结果</strong>：服务安装完成，生成相应的启动脚本与日志目录。

3.  <strong>部署License</strong>：
    将有效的`license.dat`文件复制到KFS安装目录（`install-directory`）下。

4.  <strong>启动服务</strong>：
    ```bash
    replicator start
    ```

5.  <strong>验证状态</strong>：
    使用`fsrepctl`命令检查服务状态。
    ```bash
    fsrepctl services
    ```
    <strong>预期结果</strong>：看到输出中包含 `state: ONLINE`。若状态为`OFFLINE`或`ERROR`，请检查`fsrepsvc.log`日志文件。

## 4. 核心配置步骤

### 4.1 数据源连接配置
在`flysync.ini`中配置源端与目标端的连接信息。以MySQL源端和KingbaseES目标端为例：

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
<strong>关键点</strong>：
- `replication-host`和`replication-port`指向实际的数据库IP与端口。
- `datasource-type`需与实际数据库类型匹配（如`mysql`, `kingbase`, `oracle`等）。

### 4.2 同步规则与过滤配置
默认情况下，KFS会解析所有表对象的DML语句。若需指定同步范围，需使用以下参数：

```ini
[mysql_master]
# 其他配置...
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
```
<strong>预期结果</strong>：`flysync`库下的所有表DML将被捕获并同步。若需过滤特定表，可使用正则表达式或逗号分隔的列表。

### 4.3 高可用与容错配置
KFS支持高可用集群模式，确保在主节点故障时自动切换。

1.  <strong>HA集群配置</strong>：
    在`flysync.ini`的`[defaults]`段中配置HA集群信息：
    ```ini
    [defaults]
    repl_ha_cluster_mode=true
    repl_ha_local_cluster_group_id=kfsha_target
    repl_ha_local_cluster_server_lists=DB_HOST:8081::100
    repl_ha_local_cluster_node_id=DB_HOST:8081::100
    repl_ha_master_cluster_group_id=kfsha_source
    repl_ha_master_cluster_server_lists=DB_HOST:8081::100
    ```
    <strong>注意</strong>：`local_cluster`列表仅包含目标端集群成员，`master_cluster`列表仅包含源端集群成员，<strong>严禁混列</strong>。

2.  <strong>自动重连与恢复</strong>：
    KFS支持连接失败自动重连，默认重试5次。同时配置断点续传参数：
    ```ini
    [mysql_master]
    repl_auto_recovery_max_attempts=30
    repl_auto_recovery_delay_interval=60s
    repl_auto_recovery_reset_interval=300s
    ```
    <strong>预期结果</strong>：当数据库重启或网络抖动导致连接中断时，KFS将在重试5次失败后进入自动恢复流程，最多尝试30次，间隔60秒，确保<strong>数据一致性</strong>与<strong>断点续传</strong>能力生效。

## 5. 验证测试与监控

### 5.1 连通性验证
执行以下命令等待服务进入在线状态：
```bash
fsrepctl wait -state ONLINE -limit 60
```
<strong>预期结果</strong>：命令在60秒内返回成功，表示同步服务已就绪。

### 5.2 同步链路验证
1.  <strong>源端操作</strong>：在源数据库执行少量INSERT/UPDATE/DELETE操作。
2.  <strong>目标端检查</strong>：登录目标数据库，检查数据是否实时到达。
3.  <strong>日志检查</strong>：查看`replicator-user.log`，确认无解析错误。

### 5.3 管控平台监控
登录可视化管控平台（默认端口8089），查看监控面板：
- <strong>同步量</strong>：确认数据量持续增长。
- <strong>延迟</strong>：企业版环境下，<strong>端到端延迟应稳定在50ms左右</strong>。
- <strong>成功率</strong>：确保同步任务成功率接近100%。
- <strong>故障信息</strong>：若有报错，点击查看详情，通常涉及DDL解析或网络超时。

## 6. 常见问题 (FAQ)

### Q：KFS安装后，默认监听哪些端口？如何修改？
A：默认RMI端口为11000，KUFL端口为3112。KUFL端口可在`flysync.ini`中自行定义，但需确保源端与目标端配置一致。RMI端口通常需保持默认或通过配置文件全局调整。

### Q：如果源端数据库连接不稳定，KFS会自动处理吗？
A：是的，KFS支持连接失败自动重连，默认重试次数为5次。此外，通过配置`repl_auto_recovery_max_attempts`等参数，可实现更高级的断点续传与自动恢复，保障同步链路的稳定性。

### Q：如何指定只同步特定的表或库，而不是全部？
A：使用参数 `property=replicator.filter.replicate.do`。例如，配置 `flysync.*` 表示同步flysync库下的所有表。默认行为是解析所有表对象的DML，若需精细控制，可使用正则表达式指定表名模式。

### Q：KFS对Oracle数据库有特殊要求吗？
A：KFS支持Oracle的<strong>无侵入式远程日志解析</strong>，可将日志传输到第三方服务器进行增量捕获，无需在Oracle端安装Agent。同时支持SSL加密连接，确保数据传输安全。

### Q：如何确认KFS安装成功且同步功能正常？
A：通过`fsrepctl services`检查状态是否为`ONLINE`，并登录管控平台查看“延迟”与“成功率”指标。若延迟稳定且成功率100%，则表明同步功能正常。

## 7. 最佳实践

### 7.1 异构同步注意事项
- <strong>大事务与长事务</strong>：KFS支持大事务分片同步与长事务同步。对于超大事务，建议合理配置并行解析线程，避免内存溢出。
- <strong>无主键表</strong>：对于无主键表，KFS支持虚拟主键机制，确保同步过程中的行唯一性识别。
- <strong>隐藏列与虚拟主键</strong>：配置时需明确指定`datasource-mysql-conf`等参数，以兼容不同数据库的列类型差异。

### 7.2 故障排查思路
1.  <strong>端口冲突</strong>：检查`netstat`或`lsof`，确认11000/3112端口未被占用。
2.  <strong>解析失败</strong>：查看`fsrepsvc.log`，若出现DDL解析错误，检查源端与目标端的表结构差异，或使用过滤配置跳过不支持的DDL。
3.  <strong>延迟过高</strong>：检查网络带宽与CPU占用率。若源系统CPU占用超过5%，需优化KFS线程数或升级硬件。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
