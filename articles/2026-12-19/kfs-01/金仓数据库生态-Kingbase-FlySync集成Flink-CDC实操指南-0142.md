# 金仓数据库生态｜Kingbase FlySync集成Flink CDC实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e9f9aa70-59f9-4cb6-a840-330a5038809d.webp)

本文旨在指导已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，如何将KingbaseES（KES）数据库无缝接入客户已有的Flink CDC或Debezium数据同步平台。通过配置Flink SQL中的`kingbase-cdc`连接器，利用底层Debezium技术解析KES增量日志，实现实时数据捕获与同步。

## 1. 操作目标与环境准备

### 1.1 操作目标
明确本文操作目标是实现KES数据库通过KFS提供的支持，集成到基于Flink CDC和Debezium的现有数据同步平台中。KFS作为独立的异构数据同步软件，<strong>不承载业务数据存储与查询</strong>，而是确保KES的日志格式与Debezium兼容，使用户无需修改底层解析逻辑即可实现数据同步。

### 1.2 适用环境
*   <strong>数据库版本</strong>：KingbaseES V9。
*   <strong>同步平台</strong>：Apache Flink (1.14+)，集成 Debezium Connector。
*   <strong>操作系统</strong>：Linux (CentOS 7/8, Ubuntu 20.04/22.04)。
*   <strong>前置条件</strong>：KES数据库已开启逻辑复制，且KFS组件已安装并配置完毕。

## 2. 集成架构说明

### 2.1 技术关系澄清
在集成架构中，需明确各组件角色：
*   <strong>KFS的角色</strong>：KFS提供标准化的接口或配置支持，确保KES的日志格式与Debezium兼容。它不直接“替代”Debezium，而是作为底层数据源的支持者或同步通道的提供者。
*   <strong>Debezium的作用</strong>：Flink CDC的`kingbase-cdc`连接器底层使用Debezium技术解析KES的增量日志（类似PostgreSQL的`wal2json`或`pg_output`插件）。
*   <strong>集成模式</strong>：KES -> (KFS支持/配置) -> Flink CDC (Debezium内核) -> Flink Job。

<strong>关键结论</strong>：KFS支持将新增的KES数据库接入到客户已有的Flink CDC、Debezium数据同步平台中，且Flink CDC连接器底层使用Debezium技术解析增量日志。

## 3. 安装部署与前置配置

### 3.1 KES 数据库前置检查
在配置Flink CDC之前，必须确保KES数据库处于正确状态。

1.  <strong>启用逻辑复制</strong>：确保`kingbase.conf`中`wal_level = logical`。
2.  <strong>用户权限</strong>：创建具有`REPLICATION`和`LOGIN`权限的用户，用于Debezium连接。
3.  <strong>验证命令</strong>：
    ```sql
    SELECT pg_is_in_recovery(); -- 应为 false
    SHOW wal_level; -- 应为 logical
    ```
4.  <strong>预期结果</strong>：数据库处于主库状态，WAL级别为logical。

### 3.2 KFS 组件部署（如适用）
若KFS作为底层支持组件，需确保其服务状态正常。

*   <strong>命令示例</strong>：
    ```bash
    # 假设使用 systemd 管理 KFS 服务
    systemctl status kfs-server
    ```
*   <strong>预期结果</strong>：服务状态为`active (running)`。

## 4. 配置步骤：Flink CDC 集成 Debezium

### 4.1 Flink SQL 配置示例
在Flink SQL Client中创建同步表，使用`kingbase-cdc`连接器。

*   <strong>关键参数说明</strong>：
    *   `connector`: `kingbase-cdc`
    *   `debezium.snapshot.mode`: `initial` (首次全量+增量) 或 `never` (仅增量)
    *   `debezium.include.schema.changes`: `true` (如需捕获DDL)

*   <strong>配置命令</strong>：
    ```sql
    CREATE TABLE kingbase_source_table (
        id INT,
        name STRING,
        ts TIMESTAMP,
        PRIMARY KEY (id) NOT ENFORCED
    ) WITH (
        'connector' = 'kingbase-cdc',
        'hostname' = 'your-kes-host',
        'port' = '54321',
        'username' = 'your_user',
        'password' = 'REDACTED',
        'database-name' = 'your_database',
        'schema-name' = 'public',
        'table-name' = 'your_table',
        'debezium.snapshot.mode' = 'initial',
        'debezium.include.schema.changes' = 'true'
    );
    ```

### 4.2 参数适配性警告
*   <strong>版本注意</strong>：不同版本的Flink CDC对`debezium.*`参数的支持可能略有差异，请参考对应Flink CDC版本的官方文档。
*   <strong>危险操作</strong>：修改`database-name`或`schema-name`可能导致同步数据错乱，请仔细核对。

## 5. 验证测试

### 5.1 链路连通性验证
在KES中插入测试数据，观察Flink消费情况。

*   <strong>命令</strong>：
    ```sql
    -- KES 端插入
    INSERT INTO your_table (id, name, ts) VALUES (1, 'test', CURRENT_TIMESTAMP);

    -- Flink 端查询
    SELECT * FROM kingbase_source_table;
    ```
*   <strong>预期结果</strong>：Flink查询结果中应立即出现插入的数据。

### 5.2 增量日志验证
修改数据，验证CDC是否捕获变更。

*   <strong>命令</strong>：
    ```sql
    -- KES 端更新
    UPDATE your_table SET name = 'updated_test' WHERE id = 1;

    -- Flink 端查询
    SELECT * FROM kingbase_source_table;
    ```
*   <strong>预期结果</strong>：Flink中`id=1`的记录`name`字段变为`updated_test`。

## 6. 常见问题 (FAQ)

### Q：Flink CDC 连接 KES 失败，报错 "Connection refused"?
A：检查KES监听地址（`kingbase.conf`中的`listen_addresses`）是否包含Flink所在IP，以及防火墙是否开放端口。

### Q：首次全量同步失败，报错 "snapshot.mode" 相关错误?
A：确认`debezium.snapshot.mode`参数拼写正确，并检查KES表是否有主键。Debezium要求有主键或唯一索引。

### Q：如何捕获 KES 的 DDL 变更?
A：设置`debezium.include.schema.changes = true`，并确保Flink作业支持DDL变更处理。

### Q：KFS 与 Flink CDC 集成时，是否需要安装额外的 Debezium 插件?
A：通常Flink CDC的`kingbase-cdc`连接器已内置Debezium核心库，只需确保KES端启用了逻辑复制插件（如`wal2json`），无需在Flink侧额外安装。

### Q：同步延迟高，如何优化?
A：检查KES服务器性能，调整`debezium`的轮询间隔参数，并确保网络带宽充足。

## 7. 最佳实践

*   <strong>主键约束</strong>：确保KES表有主键，这是Debezium高效捕获增量数据的关键。
*   <strong>监控告警</strong>：集成Flink监控工具，监控CDC连接状态和数据延迟。
*   <strong>版本一致性</strong>：保持Flink CDC连接器版本与KFS推荐版本一致，避免兼容性问题。

💡 <strong>建议</strong>：在生产环境中，建议定期备份KES的WAL日志，并监控Flink CDC的checkpoint进度，以确保数据同步的可靠性和一致性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
