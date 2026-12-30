# 金仓数据库生态｜Kingbase FlySync Oracle源端部署实操指南

本文档旨在指导已采购 <strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong> 的DBA和运维工程师，在Oracle源端环境下完成KFS的部署与配置。通过本指南，您将掌握从环境检查、软件安装、参数配置到链路验证的全流程操作。

<strong>操作目标</strong>：在Oracle 11g/12c/19c环境下，部署KFS源端代理，启用Redo日志解析，确保数据变更能被实时捕获并同步至目标端。
<strong>适用环境</strong>：Linux操作系统，Oracle数据库版本11.2.0.4.0、12c或19c，支持单机、RAC、DataGuard及Active DataGuard架构。

## 1. 环境准备与前置检查

在部署KFS之前，必须确保Oracle数据库处于正确的运行状态，这是CDC（变更数据捕获）正常工作的基础。

### 1.1 开启归档模式与补充日志

KFS通过解析Oracle Redo日志获取数据变更，因此源库必须处于归档模式。同时，为保证捕获完整性，需开启补充日志。

1.  <strong>检查归档状态</strong>：
    登录Oracle数据库，执行以下SQL：
    ```sql
    SELECT LOG_MODE FROM V$DATABASE;
    ```
    预期结果：`LOG_MODE` 应为 `ARCHIVELOG`。若为 `NOARCHIVELOG`，需按Oracle官方文档开启归档。

2.  <strong>开启补充日志</strong>：
    执行以下命令开启数据库级补充日志：
    ```sql
    ALTER DATABASE ADD SUPPLEMENTAL LOG DATA;
    ```
    <strong>预期结果</strong>：无报错返回，表示补充日志已开启。

### 1.2 权限与依赖检查

KFS运行用户需要具备访问Oracle数据库的权限。

*   <strong>数据库权限</strong>：KFS连接用户需具备 `CONNECT` 和 `RESOURCE` 权限，以及访问Redo日志文件的操作系统权限。
*   <strong>客户端依赖</strong>：确保运行KFS的服务器已安装Oracle Instant Client或完整客户端，并正确配置 `LD_LIBRARY_PATH` 环境变量，确保KFS进程能加载Oracle动态库。

<strong>⚠️ 警告</strong>：请勿在生产环境直接修改未测试的配置。建议先在测试环境验证权限和依赖项。

## 2. KFS软件安装

本步骤基于标准命令行形态进行安装。假设安装包为 `KFS_Vxxx.tar.gz`。

### 2.1 解压与初始化

1.  <strong>解压安装包</strong>：
    在安装用户 `$HOME` 目录下解压：
    ```bash
    tar -zxvf KFS_Vxxx.tar.gz
    ```
    <strong>预期结果</strong>：生成 `kingbaseflysync` 目录。

2.  <strong>编写配置文件</strong>：
    进入解压目录，创建 `flysync.ini` 配置文件。根据知识库资料，KFS V001R006C003B20220107 及以上版本支持Oracle源端。配置文件需包含源端Oracle的连接信息及HA配置（若适用）。

    ```ini
    [defaults]
    install-directory=/opt/kfs/install
    profile-script=~/.bash_profile
    rmi-port=11000
    # HA配置示例，若为非HA部署可忽略或按实际调整
    repl_ha_cluster_mode=true
    repl_ha_local_cluster_group_id=kfsha_target
    # ... 其他HA参数

    [oracle_source]
    role=master
    master=DB_HOST
    members=DB_HOST
    kufl-port=3112
    replication-host=DB_HOST
    replication-port=1521
    replication-user=sync_user
    replication-password=<占位符>
    datasource-type=oracle
    # 关键配置：指定解析方式为redo
    parsing_method=redo
    ```

    <strong>注意</strong>：若Oracle使用ASM存储，KFS通常通过SQL层解析Redo日志，因此重点在于确保数据库层面的可达性，而非直接配置ASM磁盘路径。具体ASM兼容性建议向厂商确认。

### 2.2 安装与License部署

1.  <strong>校验配置</strong>：
    执行 `fspm validate` 命令校验 `flysync.ini` 语法。
    ```bash
    ./fspm validate
    ```
    <strong>预期结果</strong>：无错误提示，返回校验通过信息。

2.  <strong>执行安装</strong>：
    ```bash
    ./fspm install
    ```
    <strong>预期结果</strong>：安装完成，生成必要的脚本和环境变量配置。

3.  <strong>部署License</strong>：
    将 `license.dat` 复制到安装目录。
    ```bash
    cp license.dat /opt/kfs/install/
    ```

## 3. 源端配置详解

针对Oracle源端，需重点配置Redo解析参数和同步范围。

### 3.1 配置Redo解析

在 `flysync.ini` 的 `[oracle_source]` 段中，确保 `parsing_method=redo`。KFS支持Oracle 11g/12c/19c的Redo解析。

*   <strong>RAC环境注意</strong>：若源端为RAC，需确保KFS能访问所有节点的Redo日志。通常通过VIP或SCAN IP连接主库，或配置多源端代理。
*   <strong>同步范围控制</strong>：通过 `property=replicator.filter.replicate.do` 指定同步的Schema或表。例如：
    ```ini
    property=replicator.filter.replicate.do=SCHEMA1.*
svc-extractor-filters=replicate
    ```

### 3.2 网络与安全配置

*   <strong>端口开放</strong>：确保防火墙开放Oracle监听端口（默认1521）及KFS内部通信端口（如RMI端口11000，KUFL端口3112）。
*   <strong>验证连通性</strong>：
    ```bash
    telnet <oracle_host> 1521
    telnet <kfs_host> 11000
    ```

<strong>💡 建议</strong>：在生产环境中，建议使用最小权限原则配置Oracle用户，仅授予KFS所需的只读和日志访问权限，以增强安全性。

## 4. 启动与验证

### 4.1 启动服务

使用 `replicator start` 命令启动同步服务。
```bash
replicator start
```

### 4.2 状态验证

启动后，需验证服务状态及数据捕获情况。

1.  <strong>检查服务状态</strong>：
    执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`。
    <strong>预期结果</strong>：服务状态显示为 `state: ONLINE`。若显示 `OFFLINE` 或 `ERROR`，请检查日志 `fsrepsvc.log`。

2.  <strong>验证数据捕获</strong>：
    在Oracle源端执行简单的DML操作（INSERT/UPDATE/DELETE）。
    ```sql
    INSERT INTO test_table (id, name) VALUES (1, 'test');
    COMMIT;
    ```
    <strong>验证方法</strong>：
    *   查看KFS监控控制台，确认“捕获延迟”和“已处理事务数”有变化。
    *   检查日志 `replicator-user.log`，确认捕获到对应的SCN变更和SQL语句。
    *   若配置了目标端（如KingbaseES），可查询目标端表确认数据已同步。

## 5. 常见问题排查

### Q: KFS源端支持哪些Oracle版本和集群架构？
A: KFS支持Oracle 11g/12c/19c版本，包括单机、RAC、DataGuard、Active DataGuard等集群/容灾架构。具体兼容性建议联系厂商确认。

### Q: 在Oracle ASM存储环境下，KFS如何访问Redo日志进行解析？
A: KFS通过Redo日志解析方式工作。在ASM环境下，KFS通常通过SQL层解析Redo日志，因此重点在于确保数据库层面的可达性。具体ASM路径映射或权限配置需结合版本确认，建议参考Oracle CDC通用原理及厂商文档。

### Q: 部署KFS源端前，Oracle数据库必须开启哪些日志模式？
A: 必须开启 <strong>Archive Log Mode</strong>（归档模式）和 <strong>Supplemental Logging</strong>（补充日志）。未开启补充日志可能导致UPDATE/DELETE操作捕获不全，缺少关键列信息。

### Q: 如何验证KFS源端是否成功捕获了Oracle的数据变更？
A: 执行DML操作后，检查KFS服务状态是否为 `state: ONLINE`，并通过监控界面查看SCN是否持续递增，或查看日志 `replicator-user.log` 中是否有对应的捕获记录。

### Q: 如果Oracle RAC环境中某个节点宕机，KFS同步会受影响吗？如何解决？
A: 若未配置高可用，单点故障可能导致同步中断。建议部署KFS源端代理集群，或使用VIP连接主库，确保所有节点Redo日志可见。具体高可用配置需结合版本确认。

## 6. 最佳实践

### 6.1 性能优化
*   <strong>线程配置</strong>：合理配置KFS捕获线程数，避免过度占用Oracle CPU资源。
*   <strong>日志清理</strong>：定期清理KFS本地缓存的Redo日志，防止磁盘空间占满。

### 6.2 高可用建议
*   <strong>集群部署</strong>：建议部署KFS源端代理集群，实现故障自动切换，提升同步链路的可用性。
*   <strong>监控告警</strong>：监控Oracle Redo日志生成速率，确保KFS消费速度匹配，避免延迟累积。

### 6.3 安全加固
*   <strong>权限最小化</strong>：最小化KFS运行用户的数据库权限。
*   <strong>密码管理</strong>：定期更换Oracle数据库密码，并同步更新KFS配置中的加密信息（如有）。

<strong>💡 建议</strong>：在进行任何配置变更前，务必在测试环境进行验证，并备份原有配置文件。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
