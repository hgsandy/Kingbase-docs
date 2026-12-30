# 金仓数据库生态｜Kingbase FlySync 异构数据同步软件实现 MongoDB 数据同步的部署与配置

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导运维工程师在 Kingbase FlySync（简称 KFS）环境中完成从 MongoDB 到目标库（如 KingbaseES 或 MySQL）的数据同步链路搭建。根据知识库证据，KFS 在 V5 和 V6 版本中已明确支持 MongoDB 作为数据源，但当前状态标注为 <strong>POC（概念验证）</strong>。这意味着虽然功能框架已存在，但针对 MongoDB 的具体同步机制（如 DDL 支持、增量/全量策略、性能基准）在公开文档中证据不足。因此，本文提供的操作指南侧重于<strong>通用框架搭建、连接性验证及基础配置逻辑</strong>，用户在实际生产部署前需进行充分的 POC 测试以确认具体业务场景下的兼容性与性能表现。严禁将 POC 状态误读为完全成熟的生产级默认配置。

## 1. 操作目标与适用环境

本指南的操作目标是帮助 DBA 和运维工程师快速完成 KFS 对 MongoDB 数据源的链路搭建与基础验证。通过标准化的安装与配置步骤，确保数据同步通道的连通性与稳定性。

<strong>适用环境：</strong>
*   <strong>KFS 版本</strong>：V5 或 V6 版本。
*   <strong>源数据库</strong>：MongoDB 4.x / 5.x / 6.x（具体兼容性需结合官方最新兼容矩阵确认）。
*   <strong>目标数据库</strong>：KingbaseES (KES) 或其他主流关系型数据库。
*   <strong>网络环境</strong>：KFS 服务器需能同时访问 MongoDB 集群节点及目标数据库实例，且防火墙已开放相应端口。

## 2. 环境准备

在开始安装 KFS 之前，必须确保源端 MongoDB 和目标端数据库满足前置条件，这是实现 CDC（变更数据捕获）的基础。

1.  <strong>MongoDB 端检查</strong>：
    *   <strong>开启 Oplog</strong>：MongoDB 实现增量同步必须依赖 Oplog。请确保 MongoDB 副本集已正常部署，且 Oplog 保留时间（`oplogSizeMB`）设置足够长，以避免在 KFS 同步延迟时 Oplog 被覆盖。
    *   <strong>权限配置</strong>：创建一个具有读取权限的同步用户，并赋予其 `read` 角色及必要的系统权限，以便 KFS 读取元数据和日志。
    *   <strong>网络连通性</strong>：确保 KFS 服务器可以 ping 通 MongoDB 的所有副本集成员节点。

2.  <strong>KFS 服务器检查</strong>：
    *   <strong>系统依赖</strong>：安装 JDK 1.8 或更高版本（具体版本要求参考技术资料）。
    *   <strong>目录权限</strong>：确保安装目录（如 `/opt/kfs`）对运行 KFS 的服务用户（如 `kfs` 或 `root`）具有读写执行权限。
    *   <strong>资源预留</strong>：根据预计同步数据量，预留足够的磁盘空间用于 KFS 本地缓存及日志存储。

## 3. 安装部署

KFS 的安装过程遵循标准命令行形态，与数据源类型无关。以下是基于通用标准的安装流程。

<strong>步骤 1：解压安装包</strong>
将 KFS 安装包解压到指定目录。

```bash
# 假设安装包为 kfs-install.tar.gz
tar -zxvf kfs-install.tar.gz -C /opt/kfs/
```

<strong>步骤 2：编写配置文件</strong>
在安装用户 $HOME 目录下创建 `flysync.ini` 配置文件。此文件定义了 KFS 的基础运行参数及数据源连接信息。

> <strong>注意</strong>：在 POC 阶段，建议先配置一个通用的测试数据源进行连通性验证，确认无误后再配置生产环境。

<strong>步骤 3：校验配置</strong>
使用 `fspm validate` 命令检查配置文件的语法正确性。

```bash
cd <安装包解压目录>/tools
./fspm validate
```

<strong>预期结果</strong>：执行后应看到 `Validation passed` 或类似的成功提示。若出现错误，请根据报错信息修正 `flysync.ini`。

<strong>步骤 4：安装服务</strong>
执行安装命令，将 KFS 注册为系统服务。

```bash
./fspm install
```

<strong>步骤 5：复制 License</strong>
将购买的 `license.dat` 文件复制到 KFS 的安装目录中。

```bash
cp license.dat /opt/kfs/install/
```

<strong>步骤 6：启动服务</strong>
启动 KFS 同步服务。

```bash
./replicator start
```

<strong>预期结果</strong>：服务启动后，使用状态检查命令确认服务状态。

```bash
./fsrepctl services
```

<strong>验证方法</strong>：在输出列表中，找到对应的服务名，确认其 `state` 字段显示为 <strong>ONLINE</strong>。若显示 `OFFLINE` 或 `ERROR`，请检查 `/opt/kfs/logs/fsrepsvc.log` 日志文件排查原因。

## 4. 配置步骤

配置是 KFS 同步的核心。由于 MongoDB 同步处于 POC 阶段，具体参数可能随版本迭代调整，以下提供<strong>配置逻辑框架</strong>。实际部署时，请务必参考 KFS 官方针对 MongoDB 适配的最新配置模板。

<strong>步骤 1：配置源端（Source）- MongoDB</strong>
在 `flysync.ini` 中定义 MongoDB 源端信息。

```ini
[mongodb_source]
role=source
# 指向 MongoDB 副本集地址
members=DB_HOST:27017,DB_HOST:27017,DB_HOST:27017
# 连接认证信息
replication-user=sync_user
replication-password=<your_password>
# 指定认证数据库，通常为 admin
replication-db=admin
# 数据源类型标识
datasource-type=mongodb
# 同步模式：通常需明确指定全量或增量，具体参数名需参考最新文档
# 示例逻辑：enable-heterogeneous-source=true
```

<strong>关键注意事项</strong>：
*   <strong>连接串格式</strong>：MongoDB 通常使用副本集连接串，需确保包含所有仲裁节点。
*   <strong>Oplog 依赖</strong>：KFS 通过读取 MongoDB Oplog 实现增量同步，请确保 `replication-user` 有权限读取 `local.oplog.rs` 集合。
*   <strong>参数变动风险</strong>：由于处于 POC 阶段，`datasource-type` 的具体取值或附加参数（如 `mongodb.sync.mode`）可能在 V6 后续版本中发生变化，<strong>严禁直接套用旧版参数而不进行验证</strong>。

<strong>步骤 2：配置目标端（Target）</strong>
定义数据同步的目标数据库。

```ini
[kes_target]
role=target
# 目标数据库地址
members=DB_HOST:54321
replication-user=kfs_sync_user
replication-password=<your_password>
datasource-type=kingbase
```

<strong>步骤 3：配置同步映射与过滤</strong>
定义需要同步的数据库、集合（Collection）以及数据转换规则。

```ini
# 示例：同步特定数据库下的特定集合
property=replicator.filter.replicate.do=mongo_db.collection_name
svc-extractor-filters=replicate
# 其他过滤规则...
```

## 5. 验证测试

配置完成后，必须进行严格的验证，确保链路连通且数据可同步。

<strong>步骤 1：链路连通性验证</strong>
启动服务后，检查服务状态。

```bash
./fsrepctl status
```

<strong>预期结果</strong>：服务状态应为 <strong>ONLINE</strong>。若为 `ERROR`，请检查日志中的连接超时或认证失败信息。

<strong>步骤 2：数据一致性简易验证</strong>
1.  在 MongoDB 中插入一条测试数据。
2.  观察 KFS 日志，确认是否捕获到该变更。
3.  在目标数据库（如 KES）中查询对应表，确认数据已同步。

<strong>步骤 3：延迟监控</strong>
在 POC 阶段，重点关注同步延迟。

```bash
# 查看同步进度和延迟信息
./fsrepctl info
```

<strong>验证方法</strong>：确认 `appliedLatency` 字段数值较小且稳定增长。若延迟持续增加，可能意味着目标端写入瓶颈或源端 Oplog 读取阻塞。

## 6. 常见问题

<strong>Q: KFS 目前对 MongoDB 的支持程度如何？可以直接上生产吗？</strong>
A: KFS V5/V6 支持 MongoDB 同步，但官方标注为 <strong>POC（概念验证）</strong> 阶段。建议先在非核心业务或测试环境进行充分验证，确认性能、DDL 支持及边界场景后再评估生产可行性。

<strong>Q: 同步 MongoDB 数据时，是否需要开启特定功能？</strong>
A: 是的。MongoDB 实现 CDC 必须开启 <strong>Oplog</strong> 并确保 Oplog 保留时间足够长，以捕获历史数据和增量变更。同时，KFS 源端配置需正确指向 MongoDB 的副本集地址。

<strong>Q: KFS 同步 MongoDB 支持哪些同步类型？</strong>
A: 通常支持 <strong>全量同步</strong> 和 <strong>增量同步</strong>。由于具体机制细节证据不足，建议在 POC 阶段分别测试全量初始加载和增量追平过程，确认数据一致性。

<strong>Q: 配置文件中 MongoDB 的认证参数如何填写？</strong>
A: 需在 Source 配置中指定 MongoDB 的连接串（Connection String）、用户名、密码及认证数据库（通常为 `admin`）。具体参数名需参考 KFS 官方针对 MongoDB 适配的最新版配置模板，因 POC 阶段参数可能变动。

<strong>Q: 如果同步延迟高或中断，如何排查？</strong>
A: 首先检查 MongoDB 端 Oplog 是否过期或被清理；其次检查 KFS 目标端（如 KES）的写入性能；最后查看 KFS 同步日志（Sync Log）中是否有报错信息（如认证失败、连接超时、Schema 不匹配等）。

## 7. 最佳实践

<strong>💡 建议：POC 阶段的数据量控制</strong>
在 POC 测试期间，建议仅同步少量测试数据或特定集合，避免全量同步大规模数据导致网络拥塞或磁盘空间不足。这有助于快速定位配置错误和性能瓶颈。

<strong>💡 建议：监控与日志保留策略</strong>
*   <strong>日志保留</strong>：KFS 的日志文件（如 `fsrepsvc.log`）会记录详细的同步过程。建议配置日志轮转策略，避免日志文件过大占用磁盘空间。
*   <strong>性能监控</strong>：建立监控看板，关注 KFS 服务的 CPU/内存使用率、网络吞吐量以及目标数据库的写入 QPS。在 POC 阶段，记录不同数据量下的同步延迟基线，为生产环境扩容提供依据。

<strong>💡 建议：版本兼容性确认</strong>
由于 MongoDB 版本迭代快，KFS 对特定 MongoDB 小版本的兼容性可能存在差异。在升级 MongoDB 或 KFS 之前，务必查阅最新的兼容性矩阵，并在测试环境中进行回归测试。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
