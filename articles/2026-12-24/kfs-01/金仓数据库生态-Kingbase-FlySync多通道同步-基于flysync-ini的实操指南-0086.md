# 金仓数据库生态｜Kingbase FlySync多通道同步：基于flysync.ini的实操指南

本文旨在指导已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，如何在单实例中通过 `flysync.ini` 配置文件定义并启动多个独立的同步服务实例（即多通道）。KFS 是独立于数据库运行的数据同步软件，不承载业务数据存储与查询。通过本指南，您将掌握如何配置多源到多目标的复杂拓扑，确保每个同步通道拥有独立的源/目标连接参数，并实现配置隔离与状态验证。

<strong>操作目标</strong>：在 KFS 环境中配置至少两个独立的同步通道（例如：MySQL 到 KingbaseES，Oracle 到 MySQL），并验证数据同步状态。
<strong>适用环境</strong>：已安装 KFS 的 Linux 环境（CentOS 7/8 或 Ubuntu 20.04+），具备 `flysync.ini` 编辑权限及源/目标数据库网络连通性。

## 1. 环境准备与前置检查

在配置多通道之前，必须确保基础环境满足同步要求。[KFS 的多通道能力依赖于底层服务实例的独立运行](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/数据同步产品KFS/金仓KFS部署实战：从环境准备到迁移上线的关键步骤与问题解答)，因此网络与权限是首要检查项。

1.  <strong>网络连通性</strong>：确保 KFS 服务器与所有源端、目标端数据库服务器网络互通。防火墙需开放 KFS 内部通信端口（如 RMI 端口 11000/11001、KUFL 端口 3112 等）以及源/目标数据库的业务端口。
2.  <strong>数据库权限</strong>：
    *   <strong>源端</strong>：需具备读取日志/归档的权限（如 MySQL 的 `REPLICATION SLAVE`，KingbaseES 的 `REPLICATION` 权限，或 Oracle 的 `ARCHIVELOG` 模式及相应账号权限）。
    *   <strong>目标端</strong>：需具备写入数据的权限（`INSERT/UPDATE/DELETE`）。
3.  <strong>配置备份</strong>：⚠️ <strong>危险操作</strong>：在修改配置前，务必备份现有的 `flysync.ini` 文件。配置错误可能导致服务启动失败或数据同步异常。
    ```bash
    cp /opt/kfs/install/flysync.ini /opt/kfs/install/flysync.ini.bak.$(date +%Y%m%d)
    ```

## 2. 多通道配置实操

KFS 通过 `flysync.ini` 文件中的不同配置块来区分多个同步通道。每个通道块拥有独立的 `service_name`（配置块名称）、`role`（角色）以及源/目标连接信息。

### 步骤 1：定义多通道配置块

在 `flysync.ini` 中，为每个同步任务创建一个独立的配置段。配置段名称即为服务实例名，必须唯一。以下示例展示了两个独立通道的配置结构：

```ini
[defaults]
install-directory=/opt/kfs/install
profile-script=~/.bash_profile
rmi-port=11000
# 其他默认参数...

# 通道1：MySQL 源 -> KingbaseES 目标
[mysql_to_kes_channel]
role=master
master=DB_HOST
members=DB_HOST
kufl-port=3112
replication-host=DB_HOST
replication-port=54321
replication-user=sync_user
replication-password=<占位符>
datasource-type=mysql
datasource-mysql-conf=/etc/my.cnf
enable-heterogeneous-master=true
# 过滤规则：仅同步 flysync 库下的特定表
property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
property=replicator.extractor.dbms.serverId=1001
repl_auto_recovery_max_attempts=30
repl_auto_recovery_delay_interval=60s
repl_auto_recovery_reset_interval=300s

# 通道2：Oracle 源 -> MySQL 目标
[ora_to_mysql_channel]
role=slave
master=DB_HOST
members=DB_HOST
kufl-port=3113
replication-host=DB_HOST
replication-port=3306
replication-user=sync_user
replication-password=<占位符>
datasource-type=oracle
# Oracle 源端特定配置...
```

<strong>关键点</strong>：
*   <strong>端口隔离</strong>：每个通道的 `kufl-port` 必须唯一，避免端口冲突。
*   <strong>角色定义</strong>：`role` 定义了该实例在同步拓扑中的角色（如 `master` 或 `slave`），需根据实际拓扑结构配置。
*   <strong>过滤隔离</strong>：通过 `property=replicator.filter.replicate.do` 指定不同通道同步的对象范围，<strong>避免不同通道同步同一张表导致冲突</strong>。

### 步骤 2：验证配置语法

在启动服务前，使用 `fspm validate` 命令校验 `flysync.ini` 的语法正确性。该命令仅校验配置文件格式，不依赖安装包或目录参数。

```bash
cd /opt/kfs/install
./fspm validate
```

<strong>预期结果</strong>：命令执行后无报错输出，或提示 `Validation passed`。若存在语法错误，请根据错误提示修正 `flysync.ini`。

## 3. 服务启动与状态验证

配置完成后，需通过 KFS 提供的服务管理工具启动各通道并验证状态。

### 步骤 1：启动同步服务

使用 `fspm install` 更新环境配置后，启动对应的服务实例。KFS 支持通过 `replicator start` 启动默认服务，或通过 `fsrepctl` 管理特定服务。

```bash
# 更新 profile 脚本
source ~/.bash_profile

# 启动同步服务
replicator start
```

<strong>预期结果</strong>：服务启动成功，无异常日志报错。

### 步骤 2：检查通道状态

使用 `fsrepctl` 命令检查各通道的运行状态。KFS 的同步状态仅使用 `state: ONLINE`、`OFFLINE` 或 `ERROR`，<strong>不得使用</strong> `running`、`active` 或 `UP` 等非标准状态描述。

```bash
# 查看服务状态
fsrepctl services
```

<strong>预期结果</strong>：
*   各通道的 `state` 应为 `ONLINE`。
*   观察 `appliedLastSeqno` 是否持续增长，`appliedLatency` 保持在合理范围。
*   若状态为 `ERROR`，请检查对应通道的日志文件（如 `fsrepsvc.log`、`replicator-user.log`）。

### 步骤 3：数据一致性验证

1.  在源端数据库插入测试数据。
2.  在目标端数据库查询对应数据。
3.  检查各通道的独立日志文件，确认无同步错误记录。

<strong>验证点</strong>：数据应准确同步至目标端，且延迟时间在可接受范围内。<strong>关键信息</strong>：多通道配置下，每个通道消耗独立资源，建议监控服务器负载，合理控制通道数量以避免单点过载。

## 4. 常见问题解答

### Q：配置多通道后，服务启动失败，提示端口冲突？
<strong>A</strong>：检查 `flysync.ini` 中各通道的 `kufl-port` 是否唯一。同时确认 KFS 内部 RMI 端口（默认 11000）未被占用。若使用 HA 模式，还需检查 `config.properties` 中的 `nodeLists` 端口是否与业务端口冲突。

### Q：如何确认某个特定通道是否正常工作？
<strong>A</strong>：通过 `fsrepctl services` 查看该通道对应的 `state` 是否为 `ONLINE`。同时，检查该通道配置的日志文件（如 `replicator-user.log`），查看是否有 `OK` 或最新的同步序列号记录。

### Q：多通道配置对性能有何影响？
<strong>A</strong>：每个通道独立运行，消耗独立的 CPU 和内存资源。<strong>关键信息</strong>：在资源受限环境（如 1C2G）中，增量同步能力约为 文档给出的吞吐口径/天；全量搬迁能力约为 文档给出的全量搬迁口径。请勿线性外推性能，建议根据通道数量和同步频率预估资源需求。

### Q：不同通道同步同一张表会发生什么？
<strong>A</strong>：可能导致数据冲突、重复插入或主键冲突。需通过配置 `property=replicator.filter.replicate.do` 确保不同通道同步的对象范围互不重叠，或利用 KFS 的冲突解决策略（如最后写入胜出）处理。

### Q：如何动态添加新通道而不重启服务？
<strong>A</strong>：KFS 通常需要在修改 `flysync.ini` 后重启服务以加载新配置。部分版本支持热加载，但为确保配置一致性，<strong>建议</strong>在维护窗口期重启服务，或在测试环境充分验证后再应用于生产环境。

## 5. 最佳实践

*   <strong>隔离配置</strong>：每个通道配置块保持独立，使用清晰的注释说明同步方向和目标，便于后续维护。
*   <strong>监控告警</strong>：为每个关键通道配置独立的监控指标（如延迟、吞吐量），并设置告警规则，确保问题可快速定位。
*   <strong>测试先行</strong>：在生产环境启用多通道前，务必在测试环境充分验证数据一致性和性能影响，特别是涉及异构数据库（如 Oracle 到 KingbaseES）时。
*   <strong>资源规划</strong>：根据通道数量和同步频率预估资源需求，避免单点过载。对于高并发场景，建议评估是否需要扩容或采用 HA 部署以提升可用性。

<strong>💡 建议</strong>：在配置多通道时，务必确保源端和目标端的数据库账号权限最小化原则，仅授予同步所需的最低权限，以保障数据安全。具体版本兼容性建议向厂商确认。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
