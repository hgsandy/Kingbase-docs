# 金仓数据库｜验证AI数据库“数据不出库”：KES V9 PoC设计与验收方法

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

在AI应用落地中，“数据不出库”不仅是合规要求，更是性能瓶颈的解法。传统架构往往需要将数据从数据库导出至外部向量库或AI引擎，导致数据新鲜度下降、网络传输延迟增加以及一致性维护困难。

<strong>验证“数据不出库”的核心在于确认：向量计算与数据查询是否在同一进程/实例内完成，无需将数据导出至外部向量库或AI引擎。</strong>

本文提供一套可复用的PoC验证框架，帮助技术团队通过架构、网络、功能、一致性四个维度的实测，客观评估[金仓数据库（KingbaseES）](https://www.kingbase.com.cn/product/details_726_371139.html)在AI场景下的数据驻留能力。

## 验证目标与核心假设

在开始技术验证前，必须明确“数据不出库”在AI场景下的具体定义。

<strong>核心假设：</strong>
1.  <strong>进程内处理</strong>：向量嵌入（Embedding）生成、向量索引构建、向量相似度检索（如KNN、余弦相似度计算）均在数据库内核进程中完成。
2.  <strong>无外部依赖</strong>：AI推理或向量检索无需调用外部独立的向量数据库或外部AI引擎接口。
3.  <strong>单实例驻留</strong>：业务交易数据与向量数据共存于同一数据库实例，共享事务日志。

<strong>验证边界：</strong>
*   <strong>包含</strong>：数据在数据库内部从关系表到向量索引的流转；SQL语句直接触发向量检索。
*   <strong>排除</strong>：AI应用编排工具与数据库之间的网络通信（这是应用层调用，不属于“数据导出”）；向量数据在数据库内部不同节点间的同步（这是高可用/分布式机制，不属于“出库”）。

## 架构与部署拓扑验证

验证KES V9是否具备原生向量引擎，且该引擎与关系型内核集成在同一数据库实例中。

<strong>验证步骤：</strong>

1.  <strong>检查进程结构</strong>：
    在数据库服务器上，通过`ps`或`top`命令查看数据库进程。确认是否存在单一的`kingbase`或`ksd`主进程，以及是否包含向量处理相关的子进程或线程，而非独立的向量数据库进程。
    ```bash
    ps -ef | grep kingbase
    ```
    <strong>预期结果</strong>：看到主进程及其工作进程（如`worker`、`autovacuum`等），<strong>不应</strong>看到独立的向量数据库进程。

2.  <strong>检查向量类型支持</strong>：
    连接数据库，执行SQL创建包含向量类型的表。
    ```sql
    CREATE TABLE test_vectors (
        id INT PRIMARY KEY,
        content TEXT,
        embedding VECTOR(768)  -- 假设使用768维向量
);
    ```
    <strong>预期结果</strong>：SQL执行成功，无报错。这证明数据库内核原生支持向量数据类型，而非通过外部插件挂载。

3.  <strong>检查向量索引构建</strong>：
    在表上创建向量索引。
    ```sql
    CREATE INDEX idx_embedding ON test_vectors USING hnsw (embedding vector_cosine_ops);
    ```
    <strong>预期结果</strong>：索引创建成功，且索引文件存储在数据库的数据目录（`$PGDATA/base/...`）下，而非外部文件系统或独立存储中。

<strong>关键证据：</strong>
*   数据库进程列表截图，显示无独立向量进程。
*   向量索引文件在`$PGDATA`目录下的存储路径截图。

## 数据流向与网络边界验证

通过抓包或网络监控，验证在向量检索与多模查询过程中，数据是否仅在数据库内部流转。

<strong>验证步骤：</strong>

1.  <strong>网络抓包监控</strong>：
    在数据库服务器网卡上启动`tcpdump`或`Wireshark`，监控数据库端口（默认5432或自定义端口）的流量。
    ```bash
    tcpdump -i any port 5432 -w db_traffic.pcap
    ```

2.  <strong>执行向量检索查询</strong>：
    从应用端或客户端执行一条向量相似度查询。
    ```sql
    SELECT id, content, embedding <-> '[0.1, 0.2, ...]' AS distance
    FROM test_vectors
    ORDER BY distance
    LIMIT 10;
    ```

3.  <strong>分析流量特征</strong>：
    *   <strong>入站流量</strong>：仅包含客户端发送的SQL语句（文本形式）。
    *   <strong>出站流量</strong>：仅包含查询结果（SQL结果集）。
    *   <strong>关键观察</strong>：在查询执行期间，<strong>不应</strong>出现向外部IP发送大规模二进制向量数据或原始文本数据的流量。向量数据的计算和检索应在数据库内部完成，仅返回最终结果（如ID、距离值、少量文本）。

4.  <strong>验证多模查询</strong>：
    执行跨关系、向量、JSON的单条SQL查询。
    ```sql
    SELECT v.id, v.content, j.metadata
    FROM test_vectors v
    JOIN json_table j ON v.id = j.id
    WHERE v.embedding <-> '[0.1, ...]' < 0.5;
    ```
    <strong>预期结果</strong>：网络流量中仅出现一条SQL请求和一条结果响应，无中间数据导出到外部服务的流量。

<strong>关键证据：</strong>
*   `tcpdump`或`Wireshark`抓包分析报告，高亮显示查询期间无外部IP的大数据量传输。
*   网络流量监控截图，显示查询期间仅数据库端口有正常SQL交互流量。

## 功能与API调用链路验证

验证通过SQL或API发起向量相似度搜索时，是否直接由KES内部处理。

<strong>验证步骤：</strong>

1.  <strong>SQL直接调用向量函数</strong>：
    不使用任何中间件，直接通过SQL调用向量距离函数。
    ```sql
    SELECT * FROM test_vectors
    ORDER BY embedding <-> (SELECT embedding FROM test_vectors WHERE id = 1)
    LIMIT 5;
    ```
    <strong>预期结果</strong>：查询成功返回结果。证明向量距离计算在内核中完成。

2.  <strong>检查执行计划</strong>：
    使用`EXPLAIN ANALYZE`查看查询执行计划。
    ```sql
    EXPLAIN ANALYZE SELECT * FROM test_vectors
    ORDER BY embedding <-> '[0.1, ...]' LIMIT 10;
    ```
    <strong>预期结果</strong>：执行计划中应显示使用向量索引（如`hnsw`、`ivfflat`）进行扫描，<strong>不应</strong>出现`Foreign Scan`或`Extension`指向外部服务的节点。

3.  <strong>验证AI应用编排交互</strong>：
    如果使用AI应用编排工具，检查其与数据库的交互方式。
    *   <strong>正确方式</strong>：应用通过标准数据库驱动（如`psycopg2`、`jdbc`）发送SQL语句，数据库返回结果。
    *   <strong>错误方式</strong>：应用先通过HTTP/gRPC调用外部向量库API获取向量，再拼接SQL。

<strong>关键证据：</strong>
*   `EXPLAIN ANALYZE`执行计划截图，显示使用内部向量索引。
*   应用日志或网络抓包，显示应用仅发送SQL语句，未调用外部向量API。

## 一致性保障与新鲜度验证

验证向量索引更新与事务日志的同步机制，确保AI查询的数据与业务交易数据的一致性。

<strong>验证步骤：</strong>

1.  <strong>事务一致性测试</strong>：
    1.  开启事务。
    2.  插入一条新记录，包含文本和向量。
    3.  在同一事务中，立即执行向量查询，查询该新记录。
    4.  提交事务。
    5.  再次查询，确认结果一致。
    ```sql
    BEGIN;
    INSERT INTO test_vectors (id, content, embedding) VALUES (100, 'test', '[0.1, ...]');
    SELECT id FROM test_vectors WHERE embedding <-> '[0.1, ...]' < 0.1;
    COMMIT;
    ```
    <strong>预期结果</strong>：在事务提交前，查询应能立即看到新插入的数据（取决于隔离级别，通常READ COMMITTED或SERIALIZABLE下应可见）。证明向量索引与事务日志同步，无ETL延迟。

2.  <strong>更新一致性测试</strong>：
    1.  更新一条记录的文本和向量。
    2.  立即执行向量查询，确认旧向量不再匹配，新向量匹配。
    ```sql
    UPDATE test_vectors SET embedding = '[0.9, ...]' WHERE id = 100;
    SELECT id FROM test_vectors WHERE embedding <-> '[0.9, ...]' < 0.1;
    ```
    <strong>预期结果</strong>：更新后立即生效，无延迟。证明向量索引随事务日志实时同步。

3.  <strong>验证共享事务日志</strong>：
    检查数据库配置，确认向量存储与运营数据库共享同一事务日志（WAL）。
    ```sql
    SHOW wal_level;
    SHOW archive_mode;
    ```
    <strong>预期结果</strong>：`wal_level`为`logical`或`replica`，`archive_mode`为`on`（如果启用归档）。这证明所有数据变更（包括向量）都记录在同一事务日志中。

<strong>关键证据：</strong>
*   事务一致性测试的SQL执行结果截图，显示更新后立即生效。
*   数据库配置参数截图，显示共享事务日志机制。

## PoC通过标准与验收清单

以下是“数据不出库”验证的客观证据清单，所有项目必须通过方可认定KES V9满足“数据不出库”要求。

| 验证维度 | 通过标准 | 证据形式 | 权重 |
| :--- | :--- | :--- | :--- |
| <strong>架构集成</strong> | 向量引擎与关系内核在同一进程，无独立向量进程 | 进程列表截图、索引文件路径截图 | 高 |
| <strong>网络边界</strong> | 查询期间无向外部IP发送向量数据或原始数据 | 抓包分析报告、流量监控截图 | 高 |
| <strong>功能调用</strong> | SQL直接调用向量函数，执行计划使用内部索引 | `EXPLAIN ANALYZE`截图、应用日志 | 高 |
| <strong>一致性</strong> | 向量索引更新与事务日志同步，无ETL延迟 | 事务测试SQL结果截图、配置参数截图 | 高 |
| <strong>多模查询</strong> | 单条SQL跨关系、向量、JSON查询成功 | 查询结果截图、执行计划截图 | 中 |

<strong>注意事项：</strong>

1.  <strong>网络监控需覆盖完整查询周期</strong>：从SQL发出到结果返回，确保无中间数据导出。
2.  <strong>事务隔离级别需明确</strong>：不同隔离级别下可见性可能不同，需在PoC中明确测试的隔离级别。
3.  <strong>AI应用编排工具需区分</strong>：应用层调用数据库与数据库内部处理需严格区分，PoC重点验证数据库端行为。
4.  <strong>版本一致性</strong>：确保测试环境为KES V9，且向量组件版本与数据库版本匹配。

通过上述PoC验证，技术团队可以客观评估金仓数据库在AI场景下的“数据不出库”能力，为选型提供可靠依据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
