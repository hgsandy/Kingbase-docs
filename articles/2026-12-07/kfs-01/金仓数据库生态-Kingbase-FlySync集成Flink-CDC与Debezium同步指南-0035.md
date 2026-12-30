# 金仓数据库生态｜Kingbase FlySync集成Flink CDC与Debezium同步指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/43979672-4784-453b-af95-d5e126358ef0.webp)

本文档旨在指导运维工程师与DBA在 <strong>电科金仓[异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 环境中，通过 Flink CDC 连接器集成 Debezium 引擎，实现异构数据源到金仓数据库的高效实时同步。

<strong>适用环境</strong>：
- 目标数据库：KingbaseES（KES）
- 同步引擎：Flink CDC + Debezium
- 适用场景：需要将 KES 接入现有 Debezium 平台，或从传统同步工具迁移至 KFS 的场景。

## 1. 操作目标

### 1.1 适用场景
本指南适用于以下两种典型场景：
1.  <strong>新建同步链路</strong>：利用 KFS 提供的 Flink CDC 连接器，配置 Debezium 参数，实现从多种主流关系型数据库、开源数据库、云数据库及消息队列到 KES 的实时同步。
2.  <strong>存量平台平替</strong>：客户已拥有基于 Debezium 或 Flink CDC 的数据同步平台，希望将 KES 数据库无缝接入该现有平台，替代传统的商业方案或开源工具。

### 1.2 核心价值：复用现有 Debezium 生态
<strong>KFS 支持将 KES 数据库接入客户已有的 Flink CDC 或 Debezium 数据同步平台中</strong>，这意味着运维团队无需完全重构现有的同步架构。通过标准化的 `debezium.*` 参数配置，KFS 能够兼容现有的 Debezium 生态，降低迁移成本与技术风险。

## 2. 环境准备

### 2.1 系统与环境要求
确保运行 Flink 集群的服务器满足基础资源要求。虽然 KFS 本身是同步工具，但其依赖的 Flink 集群需具备稳定的网络环境，以连接源端数据库与目标端 KES。

### 2.2 依赖组件检查：Flink 与 Debezium Connector
在开始配置前，需确认 Flink 环境中已包含正确的 Debezium 连接器 JAR 包。
<strong>预期结果</strong>：Flink 的 `lib` 目录下存在 `flink-connector-debezium-2.3.0.jar` 或兼容版本。

### 2.3 前置检查清单
- [ ] 确认源端数据库已开启 WAL/Redo Log 归档。
- [ ] 确认目标端 KES 数据库已创建对应的同步账号。
- [ ] 确认 Flink 集群版本与 Debezium Connector 版本兼容（通常建议匹配官方推荐版本）。

## 3. 安装部署与依赖配置

### 3.1 获取官方 Debezium Connector JAR 包
根据官方文档指引，KFS 集成 Debezium 的标准依赖包版本为 <strong>2.3.0</strong>。
<strong>预期结果</strong>：获得文件名为 `flink-connector-debezium-2.3.0.jar` 的依赖文件。

### 3.2 部署 JAR 包至 Flink 环境
将 JAR 包部署到 Flink 集群的 `lib` 目录下，确保所有 TaskManager 节点均可访问该文件。

```bash
# 示例：将 JAR 包复制到 Flink 的 lib 目录
cp flink-connector-debezium-2.3.0.jar $FLINK_HOME/lib/
```

### 3.3 验证连接器可用性
重启 Flink 集群或提交一个测试 Job，观察日志中是否加载了 Debezium 相关类。
<strong>验证方法</strong>：执行 `flink list` 或查看 JobManager 日志，确认无 `ClassNotFoundException` 报错。

## 4. 配置步骤：Flink SQL 集成 Debezium

### 4.1 创建 Kingbase CDC 同步表
在 Flink SQL Client 中，使用 `kingbase-cdc` 连接器创建源表。该连接器专门用于捕获 KES 的变更数据。

```sql
CREATE TABLE source_table (
    id INT,
    name STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'connector' = 'kingbase-cdc',
    'hostname' = 'DB_HOST',
    'port' = '54321',
    'username' = 'sync_user',
    'password' = '<占位符>',
    'database-name' = 'test_db',
    'schema-name' = 'public',
    'table-name' = 'test_table'
);
```

### 4.2 关键 Debezium 参数配置详解
在创建目标表或配置 Connector 时，需遵循 `debezium.xxx` 格式配置关键参数。

#### 4.2.1 快照模式配置 (`debezium.snapshot.mode`)
该参数控制初始数据同步策略。
- `initial`：先进行全量快照，再捕获增量。
- `never`：仅捕获增量。
<strong>预期结果</strong>：根据业务需求选择合适的快照模式，避免重复同步或遗漏数据。

#### 4.2.2 偏移量存储配置 (`debezium.offset.storage.file.filename`)
为确保断点续传能力，需配置偏移量存储路径。
```sql
-- 在 WITH 子句中追加 Debezium 参数
'debezium.snapshot.mode' = 'initial',
'debezium.offset.storage.file.filename' = '/path/to/offsets.dat'
```
<strong>验证方法</strong>：同步启动后，检查指定路径下是否生成了偏移量文件，且内容格式符合 Debezium 规范。

### 4.3 完整 SQL 配置示例
以下示例展示了从源表到 KES 目标表的完整同步语句，包含必要的 Debezium 参数。

```sql
CREATE TABLE sink_table (
    id INT,
    name STRING,
    PRIMARY KEY (id) NOT ENFORCED
) WITH (
    'connector' = 'kingbase',
    'url' = 'jdbc:kingbase8://DB_HOST:54321/test_db',
    'username' = 'sync_user',
    'password' = '<占位符>',
    'table-name' = 'test_table'
);

INSERT INTO sink_table SELECT id, name FROM source_table;
```

## 5. 验证测试

### 5.1 验证 Flink Job 启动状态
提交 SQL 后，检查 Job 状态。
<strong>预期结果</strong>：Job 状态显示为 `RUNNING`，且无异常抛出。

### 5.2 验证数据同步链路（CDC 捕获）
在源端插入测试数据，观察目标端 KES 是否实时出现。
<strong>验证方法</strong>：执行 `INSERT INTO source_table VALUES (1, 'test');`，随后查询 `sink_table`，应能立即看到新增记录。

### 5.3 验证 Debezium 偏移量持久化
检查偏移量文件是否随数据同步而更新。
<strong>预期结果</strong>：`debezium.offset.storage.file.filename` 指向的文件大小随同步进度增加，且内容包含最新的 SequenceNo。

## 6. 常见问题

### Q: KFS 是否支持直接使用我现有的 Debezium 平台来同步 KES 数据库？
A: 支持。KFS 产品定位为异构数据同步软件，支持将 KES 数据库接入客户已有的 FlinkCDC 或 Debezium 数据同步平台中，实现对国外主流方案的平替。

### Q: 在 Flink SQL 中配置 Debezium 时，需要指定哪些关键参数？
A: 必须遵循 `debezium.xxx` 格式。关键参数包括 `debezium.snapshot.mode`（用于控制全量快照策略，如 `initial` 或 `never`）以及 `debezium.offset.storage.file.filename`（用于指定偏移量存储的文件名，确保断点续传能力）。

### Q: 我应该下载哪个版本的 Flink Debezium Connector JAR 包？
A: 根据官方文档，标准发行版中包含的版本为 `flink-connector-debezium-2.3.0.jar`。请确保该 JAR 包放置在 Flink 集群的 `lib` 目录下。

### Q: 配置 `debezium.snapshot.mode` 为 `initial` 时，如果同步失败可能是什么原因？
A: 常见原因包括：1. 源表缺少主键或唯一索引，导致 CDC 无法准确捕获变更；2. 权限不足，无法读取 WAL/Redo Log；3. 参数格式错误，未严格遵循 `debezium.xxx` 的键值对格式。建议检查源表结构及 Flink Job 日志。

### Q: KFS 管控平台的默认端口是多少？如果与 Flink Web UI 端口冲突怎么办？
A: KFS 管控平台默认 HTTP 端口通常为 8089（具体视版本而定），而 Flink 默认 Web UI 端口为 8081。在 HA 部署或特定场景下，若遇到端口占用，请检查 `flink-conf.yaml` 中的 `rest.port` 配置，或修改 KFS 管控服务的端口配置，确保两者不冲突。

## 7. 最佳实践

### 7.1 生产环境快照策略建议
<strong>建议在生产环境中谨慎使用 `initial` 快照模式</strong>。对于大表同步，建议先使用 `initial` 完成全量同步，随后切换为 `never` 或 `incremental` 模式，以减少对源端数据库的压力。

### 7.2 偏移量存储的高可用考虑
偏移量文件是断点续传的关键。建议将 `debezium.offset.storage.file.filename` 指向具有高可用性的存储路径（如 NFS 或分布式文件系统），避免单点故障导致同步进度丢失。

### 7.3 性能调优注意事项
- <strong>批量提交</strong>：调整 Flink 的 `execution.buffer-timeout` 参数，平衡延迟与吞吐量。
- <strong>资源隔离</strong>：为 KFS 同步任务分配独立的 TaskManager 资源，避免与业务查询争抢资源。
- <strong>监控告警</strong>：监控 `appliedLatency` 指标，一旦延迟超过阈值，立即触发告警。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
