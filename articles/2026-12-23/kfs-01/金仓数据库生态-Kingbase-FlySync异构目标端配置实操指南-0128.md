# 金仓数据库生态｜Kingbase FlySync异构目标端配置实操指南

本文旨在指导已采购<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>的DBA和运维工程师，将多种异构数据库配置为数据同步的目标端（Receiver）。KFS 独立于数据库运行，不承载业务数据存储与查询，专门用于解决异构数据源之间的实时同步、断点续传及校验修复问题。

本文适用于将 <strong>KingbaseES、Oracle（单机/ADG/DG/RAC/RAC One Node）、PostgreSQL、MySQL、MariaDB</strong> 等作为数据接收方的场景。操作前请确保目标端数据库网络可达，且已具备相应的写入权限。

## 1. 环境准备与前置检查

在修改 KFS 配置之前，必须完成目标端环境的就绪检查。这不仅是配置生效的前提，也是避免后续连接失败的关键步骤。

1.  <strong>网络连通性测试</strong>：确保 KFS 服务器与目标数据库服务器之间的端口（如 Oracle 1521、MySQL 3306、KingbaseES 54321 等）防火墙已放行。
2.  <strong>数据库用户权限</strong>：目标端数据库用户必须拥有 `CREATE`、`INSERT`、`UPDATE`、`DELETE` 权限。若计划开启 DDL 同步，还需确认用户具备 `ALTER`、`DROP` 等对象管理权限。
3.  <strong>驱动与依赖</strong>：确认目标端数据库的 JDBC/ODBC 驱动已正确安装，并放置于 KFS 指定的 lib 目录下。

> <strong>💡 建议</strong>：在正式配置前，使用 `telnet <target_ip> <port>` 或 `nc -zv <target_ip> <port>` 验证网络通畅性，可节省大量后续排查时间。

## 2. 安装部署基础流程

KFS 的安装部署遵循标准命令行形态。请确保以非 root 用户（如 `kfsadmin`）执行以下操作，并将安装目录权限正确分配。

<strong>步骤 1：解压安装包</strong>

将安装包解压至指定目录，例如 `/opt/kfs`。

```bash
tar -zxvf KingbaseFlySync-*.tar.gz -C /opt/kfs/
```

<strong>预期结果</strong>：`/opt/kfs` 目录下生成 `bin`、`conf`、`lib` 等子目录。

<strong>验证方法</strong>：执行 `ls -l <安装包解压目录>/tools`，确认存在 `fspm` 和 `replicator` 等可执行文件。

<strong>步骤 2：初始化配置文件</strong>

在安装用户 `$HOME` 目录下创建 `flysync.ini` 配置文件。KFS 不依赖环境变量 `KFS_HOME`，所有路径配置均写入 `flysync.ini` 的 `[defaults]` 段。

<strong>预期结果</strong>：`~/.bash_profile` 中自动加载 KFS 环境变量，`flysync.ini` 已生成。

<strong>验证方法</strong>：执行 `fspm validate`（整行不带参数），若无报错，说明配置文件语法基本正确。

⚠️ <strong>警告</strong>：严禁直接修改 `<安装包解压目录>/tools` 下的启动脚本。所有配置变更应通过 `fspm install` 更新 profile-script 后生效。

## 3. 异构目标端配置详解

KFS 支持多种异构数据库作为目标端。配置的核心在于 `flysync.ini` 中针对目标数据库类型的特定参数设置。不同架构（如 RAC、ADG）对 IP 和集群参数的要求截然不同。

### 3.1 通用配置结构

在 `flysync.ini` 中，每个同步链路通常定义为一个服务段。目标端配置需明确指定 `datasource-type` 及连接信息。

```ini
[target_service_name]
role=slave
master=<source_master_ip>
members=<target_member_ip>
kufl-port=<kufl_port>
replication-host=<target_db_host>
replication-port=<target_db_port>
replication-user=<sync_user>
replication-password=<password>
datasource-type=<db_type>
```

### 3.2 Oracle 异构目标端特殊配置

Oracle 架构复杂，KFS 对不同类型的 Oracle 目标端有严格的 IP 和参数要求。

#### Oracle RAC 目标端
*   <strong>关键要求</strong>：需在 `flysync.ini` 中配置集群相关参数。
*   <strong>配置要点</strong>：确保 `members` 包含所有 RAC 节点 IP，且网络互通。
*   <strong>验证</strong>：启动后检查 `fsrepctl services` 状态是否为 `ONLINE`。

#### Oracle ADG/DG 目标端
*   <strong>关键要求</strong>：连接 IP <strong>必须</strong>为 ADG/DG 主机 IP。
*   <strong>配置要点</strong>：`replication-host` 指向 DG 实例所在物理机或逻辑 IP，而非主库 IP。
*   <strong>注意</strong>：若配置错误指向主库，可能导致同步冲突或数据不一致。

#### Oracle RAC One Node 目标端
*   <strong>关键要求</strong>：连接 IP <strong>必须</strong>为 Scan IP。
*   <strong>配置要点</strong>：无需配置复杂的集群节点列表（`racNodes` 等），仅需指向 Scan IP 即可。
*   <strong>优势</strong>：简化了集群拓扑配置，适合单节点部署的 RAC 环境。

### 3.3 KingbaseES / PostgreSQL / MySQL / MariaDB

对于标准单机数据库，配置相对简单，主要关注 `datasource-type` 和标准连接串。

*   <strong>KingbaseES</strong>：`datasource-type=kingbase`，端口通常为 54321。
*   <strong>PostgreSQL</strong>：`datasource-type=postgresql`，端口通常为 5432。
*   <strong>MySQL</strong>：`datasource-type=mysql`，端口通常为 3306。
datasource-mysql-conf=<my.cnf 路径>
*   <strong>MariaDB</strong>：`datasource-type=mariadb`，端口通常为 3306。

> <strong>💡 建议</strong>：若目标端为 KingbaseES V7 单机，需确认版本兼容性，具体版本兼容性建议向厂商确认。

## 4. DDL 同步特殊配置

异构数据库间的 DDL（数据定义语言）同步并非完全自动化。由于不同数据库的语法差异巨大，KFS 提供了过滤器机制，但需人工介入处理异常。

<strong>配置步骤</strong>：
在目标端服务段中，启用 `ddlSupport` 过滤器。

```ini
svc-extractor-filters=replicate
property=replicator.filter.replicate.do=flysync.*
```

⚠️ <strong>警告</strong>：开启 DDL 同步后，<strong>必须</strong>人工介入处理异常。若目标端执行 DDL 失败（如语法不兼容），KFS 不会自动回滚或跳过，可能导致同步链路中断。

<strong>验证方法</strong>：
在源端执行 `CREATE TABLE` 或 `ALTER TABLE`，观察 KFS 日志 `fsrepsvc.log` 或 `replicator-user.log`。若出现 DDL 错误，需手动修正目标端 SQL 后重试。

## 5. 验证测试与故障排查

配置完成后，需通过以下步骤验证链路是否正常。

### 5.1 启动与状态检查

```bash
# 启动 KFS 服务
replicator start

# 检查服务状态
fsrepctl services
```

<strong>预期结果</strong>：
*   服务状态显示 `state: ONLINE`。
*   `appliedLastSeqno` 持续增长。
*   `appliedLatency` 保持在合理范围（如毫秒级）。

<strong>验证方法</strong>：
执行 `fsrepctl -service <service_name> status`，确认状态为 `ONLINE`。若显示 `OFFLINE` 或 `ERROR`，需查看日志。

### 5.2 数据同步验证

1.  在源端插入测试数据。
2.  在目标端查询对应表，确认数据实时出现。
3.  检查 KFS 日志，确认无 `Connection Refused` 或 `ORA-xxxx` 错误。

## 6. 常见问题 (FAQ)

### Q：KFS 支持哪些异构数据库作为目标端？
A：KFS 支持多种主流关系型数据库、开源数据库及云数据库作为目标端，包括 KingbaseES、Oracle（单机/ADG/DG/RAC/RAC One Node）、PostgreSQL、MySQL、MariaDB 等。

### Q：Oracle RAC 和 RAC One Node 在 KFS 配置上有何区别？
A：Oracle RAC 需在 `flysync.ini` 中配置集群相关参数（如节点列表），确保所有节点网络互通；而 RAC One Node 仅需指定 Scan IP，无需配置集群参数，配置更简化。

### Q：配置 Oracle ADG/DG 作为目标端时，IP 地址应如何填写？
A：连接 IP <strong>必须</strong>为 ADG/DG 主机 IP。严禁填写主库 IP，否则可能导致同步冲突。

### Q：异构数据库间的 DDL 同步是否自动完成？需要什么配置？
A：不完全自动。需配置 `ddlSupport` 过滤器。由于语法差异，<strong>必须人工介入</strong>处理异常，否则可能导致同步中断。

### Q：如何验证 KFS 与异构目标端的连接是否正常？
A：执行 `fsrepctl services` 查看状态是否为 `ONLINE`，并检查 `appliedLastSeqno` 是否增长。同时查看 `fsrepsvc.log` 确认无连接错误。

## 7. 最佳实践

1.  <strong>IP 配置准确性</strong>：严格区分 RAC、RAC One Node、ADG/DG 的连接 IP 要求。错误 IP 是导致连接不稳定的首要原因。
2.  <strong>DDL 监控与人工介入</strong>：开启 DDL 同步时，务必设置告警。一旦捕获 DDL 异常，立即人工介入修正目标端 SQL，避免链路长时间中断。
3.  <strong>性能调优</strong>：根据目标端数据库性能，调整 KFS 的批量提交大小（Batch Size）。过大的批量提交可能对目标端造成压力，过小则影响同步效率。具体参数建议结合版本/组件确认。

> <strong>💡 建议</strong>：在生产环境变更前，先在测试环境模拟目标端架构（如 RAC 或 ADG），验证 IP 和集群参数的正确性，再迁移至生产环境。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
