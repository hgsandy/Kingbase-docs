# 金仓数据库生态｜Kingbase FlySync双活容灾部署与同步实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1470b996-fa2e-4e14-9a79-0c9afcffe7da.webp)

本文旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，在两个数据中心之间构建双向同步链路，实现双活容灾架构。通过分离部署模式，KFS 能够对源端系统实现最小侵入，无需改造现有应用业务即可满足异构备份容灾及数据实时共享场景。操作目标是在同城或异地（支持跨地域>1000KM广域网）环境下，配置双向实时同步，并利用自动化一致性校验与修复功能，确保数据强一致性。

## 1. 操作目标

本指南的核心目标是利用 KFS 实现 <strong>双中心横向>1000KM广域网的实时容灾备份</strong>，达成双写双活、数据实时一致的效果。KFS 适用于同城/异地容灾、同构/异构容灾、单活/双活/多活容灾等多种场景。通过分离部署架构，KFS 独立于数据库运行，不承载业务数据存储与查询，从而避免对源端生产系统造成侵入性影响。

## 2. 环境准备

在开始部署前，需确认网络连通性及数据库前置条件。

1.  <strong>网络连通性验证</strong>：确保两个数据中心之间的广域网链路稳定，特别是针对>1000KM跨地域场景，需评估带宽延迟对同步时延的影响。KFS 支持亚秒级同步延时，但实际表现受网络质量制约。
2.  <strong>数据库源端/目标端配置</strong>：
    *   源端数据库需开启归档日志，并创建具有同步权限的用户（如 `sync_user`）。
    *   目标端数据库需确保存储空间充足，并创建对应的同步用户。
    *   支持的源端数据源包括多种主流关系型数据库、开源数据库及云数据库，具体版本兼容性建议向厂商确认。
3.  <strong>系统依赖检查</strong>：确保安装主机满足 KFS 运行所需的操作系统依赖库（如 glibc、libaio 等）。

## 3. 安装部署（分离部署模式）

KFS 采用分离部署模式，将数据捕获（Extract）与数据应用（Replicat）分离，实现最小侵入。

1.  <strong>解压安装包</strong>：
    将 KFS 安装包上传至目标服务器，使用安装用户解压。
    ```bash
    tar -zxvf KingbaseFlySync.tar.gz
    ```

2.  <strong>配置 flysync.ini</strong>：
    在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。对于双活容灾场景，需在两端分别配置对应的源和目标角色。
    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    # 开启HA集群模式
    repl_ha_cluster_mode=true
    # 配置HA集群信息，确保源端和目的端集群列表不混用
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
    replication-password=<占位符>
    datasource-type=mysql
    datasource-mysql-conf=/etc/my.cnf
    enable-heterogeneous-master=true
    # 配置同步过滤规则
    property=replicator.filter.replicate.do=flysync.*
svc-extractor-filters=replicate
    property=replicator.extractor.dbms.serverId=1001
    # 自动恢复参数示例值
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
    ⚠️ <strong>警告</strong>：`repl_ha_local_cluster_server_lists` 与 `repl_ha_master_cluster_server_lists` 分别对应目标端集群和源端集群成员，<strong>不得混列</strong>。HA 至少需要 2 台机器加 1 个虚拟节点，虚拟节点端口写 `-1`（如 `DB_HOST:-1::0`），仅参与仲裁。

3.  <strong>校验与安装</strong>：
    执行 `fspm validate` 校验配置文件合法性，不带任何参数。
    ```bash
    fspm validate
    ```
    校验通过后，执行安装命令。
    ```bash
    fspm install
    ```

4.  <strong>启动服务</strong>：
    复制 `license.dat` 到安装目录，并启动 replicator 服务。
    ```bash
    cp license.dat /opt/kfs/install/
    replicator start
    ```

5.  <strong>验证服务状态</strong>：
    使用 `fsrepctl` 命令检查服务状态，预期结果应为 `state: ONLINE`。
    ```bash
    fsrepctl services
    # 或
    fsrepctl -service replicator status
    ```
    执行后应看到输出中包含 `state: ONLINE`，表示服务正常运行。

## 4. 配置双向同步链路

KFS 支持双向同步，通过在两个数据库系统中分别搭建 KFS，使其互相作为对方的目标服务器，实现双活容灾。

1.  <strong>配置源端捕获规则</strong>：
    在 `flysync.ini` 的 `[mysql_master]` 段中，通过 `property=replicator.filter.replicate.do` 控制同步对象范围。例如 `flysync.*` 表示同步 flysync 库下的所有表。
    同时，启用异构 DDL 实时同步支持，确保结构变更能同步到目标端。

2.  <strong>配置目标端应用规则</strong>：
    在另一端的 `flysync.ini` 中，配置对应的 `role=slave` 或 `role=master`（取决于双向同步的另一半链路）。
    确保 `replication-host` 和 `replication-port` 指向正确的源端数据库。

3.  <strong>管控平台部署</strong>：
    使用 KFS 管控平台进行图形化部署，支持 1对1、1对多、多对1、双轨并行链路场景。
    在管控平台中建立双向同步链路，确保源端和目标端的 Extract 和 Replicat 进程均被正确识别。

## 5. 验证测试

1.  <strong>链路状态检查</strong>：
    登录管控平台，查看同步链路状态。确保所有节点状态为绿色或 `ONLINE`。
    使用命令行工具 `fsrepctl wait -state ONLINE -limit 60` 等待并确认服务上线。

2.  <strong>数据一致性验证</strong>：
    *   <strong>双向写入测试</strong>：在 A 库插入一条数据，观察 B 库是否实时出现；反之亦然。
    *   <strong>异构 DDL 测试</strong>：在 A 库执行 `CREATE TABLE` 或 `ALTER TABLE` 操作，检查 B 库是否同步执行。KFS 支持异构 DDL 实时同步，但复杂存储过程需先在测试环境验证。

3.  <strong>自动化一致性校验</strong>：
    KFS 具备无人值守的自动化数据一致性校验与修复功能。
    在管控平台中启用校验任务，观察校验日志。预期结果应显示校验通过，或自动修复发现的不一致数据。
    <strong>关键信息</strong>：KFS 提供自动化数据一致性校验与修复，满足客户对数据强一致性要求。

## 6. 常见问题

### Q：双向同步中，如果两端同时修改同一条记录，如何解决冲突？
A：KFS 支持配置冲突检测与解决策略。在双活场景下，建议业务层做好主键冲突预防，或在 KFS 中配置特定的冲突处理规则（如最后写入胜出、忽略或触发告警）。

### Q：异构数据库（如 Oracle 到 KingbaseES）进行双向同步，DDL 同步是否支持？
A：支持。KFS 支持异构 DDL 实时同步，但需注意特定数据类型或复杂存储过程的兼容性，建议先在测试环境验证复杂 DDL 场景。

### Q：跨地域（>1000KM）同步时，如何保证数据强一致性且不严重拖慢业务？
A：KFS 支持亚秒级同步延时。建议启用并行数据同步机制，并合理配置网络带宽与缓冲区。同时，利用 KFS 的自动化数据一致性校验功能，定期或实时校验数据差异，确保最终一致性。

## 7. 最佳实践

💡 <strong>建议</strong>：在双活容灾架构中，优先同步小表和高频访问表，以减少网络传输压力。

💡 <strong>建议</strong>：配置监控告警，重点关注 `appliedLatency`（同步延迟）和 `appliedLastSeqno`（已应用序列号）。当延迟超过阈值时，及时排查网络或源端性能瓶颈。

💡 <strong>建议</strong>：定期进行容灾切换演练。利用 KFS 的“双轨并行”能力，在构建好双向同步链路后，业务切换可以通过修改应用连接指向实现。配合 KFS 的数据同步能力，可实现业务无感或分钟级切换，具体取决于 RTO 要求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
