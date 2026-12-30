# 金仓数据库｜AI数据一致性验证假设：KES并发控制与事务隔离验证设计

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f7ef8880-c869-4831-984e-6e84b21cd75f.webp)

在构建AI应用（如大模型RAG检索、智能客服、业务预测）时，AI系统往往需要读取业务数据库中的实时数据。如果AI读取到的是过期数据、脏数据或逻辑不一致的数据，会导致“幻觉”增加、推荐偏差甚至业务决策失误。

因此，验证金仓数据库（KingbaseES，简称KES）在并发场景下的数据一致性，是确保AI应用可用性的核心前提。本文旨在设计一套可复用的PoC（概念验证）测试方案，验证KES在并发读写、业务规则约束以及离线快照导出场景下，能否为AI应用提供精确、可靠的数据视图。

## AI数据一致性验证假设

AI应用对数据的核心诉求是“时效性”与“精确性”。在并发事务中，数据库必须保证AI读取的数据是业务提交后的最新状态，而非中间状态或冲突状态。

KES作为遵循ACID理论的关系型数据库，其核心能力在于通过事务机制（Transaction）和隔离级别（Isolation Level）来管理并发访问。在验证假设中，我们主要关注以下两点：

1.  <strong>事务原子性与持久性</strong>：业务数据一旦提交（Commit），必须立即对后续事务可见，且不可回滚。
2.  <strong>隔离级别下的视图一致性</strong>：AI应用通常以“读已提交”（Read Committed）或“可重复读”（Repeatable Read）级别运行。需验证在此级别下，AI读取的数据是否排除了未提交事务的干扰（无脏读），并尽可能反映最新提交的数据。

<strong>验证目标</strong>：确认KES实例作为用户与数据库交互的通道，能够确保AI应用通过标准SQL接口访问的数据是受控且一致的。

## 一致性视图验证设计

为了验证KES在并发场景下保持数据一致性的能力，我们需要设计一个模拟真实业务并发读写的测试场景。

### 测试场景设计

假设存在两个并发会话：
*   <strong>Session A（模拟业务写入）</strong>：执行一笔资金转账或库存扣减操作。
*   <strong>Session B（模拟AI读取）</strong>：执行查询操作，获取当前账户余额或库存数量，用于AI实时风控或推荐。

### 验证步骤

1.  <strong>初始化</strong>：Session A 开启事务，修改某行数据（例如将余额从 1000 改为 500），但<strong>不提交</strong>。
2.  <strong>并发读取</strong>：Session B 在同一时间点执行查询。
    *   <strong>预期结果</strong>：Session B 应读取到旧值（1000），因为 Session A 的事务尚未提交。这验证了<strong>无脏读</strong>（No Dirty Read）。
3.  <strong>提交与再次读取</strong>：Session A 执行 `COMMIT`。Session B 再次执行相同查询。
    *   <strong>预期结果</strong>：Session B 应读取到新值（500）。这验证了<strong>读已提交</strong>（Read Committed）的一致性视图。

### 关键验证点

*   <strong>隔离级别配置</strong>：KES 默认隔离级别通常为 Read Committed。在PoC中，需显式测试 `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ` 是否会导致读取到旧快照（即不可重复读现象），并评估这是否符合AI应用的容忍度。
*   <strong>锁机制观察</strong>：在Session A未提交时，Session B 的查询不应被阻塞（对于Read Committed级别），这体现了KES在读写并发下的性能与一致性平衡。

<strong>通过标准</strong>：Session B 在 Session A 提交前读取旧值，提交后读取新值，且全程无报错、无数据损坏。

## 数据完整性与业务规则核验

AI模型（尤其是用于风控、合规、精准营销的模型）对数据的逻辑正确性极为敏感。如果基础数据违反了业务规则（如负数库存、重复主键），AI的推理结果将失去意义。

KES 提供了完善的完整性约束机制，包括主键（Primary Key）、外键（Foreign Key）、唯一约束（Unique）、检查约束（Check）和非空约束（Not Null）。

### 验证设计

1.  <strong>业务规则映射</strong>：将业务规则转化为SQL约束。
    *   例如：“账户余额不能为负” -> `CHECK (balance >= 0)`
    *   例如：“订单状态只能是已支付或已发货” -> `CHECK (status IN ('PAID', 'SHIPPED'))`
2.  <strong>违规数据插入测试</strong>：
    *   尝试插入违反上述约束的数据。
    *   <strong>预期结果</strong>：KES 应拒绝插入并返回明确的错误码（如 `CHECK constraint violation`），而不是静默接受或产生逻辑错误。
3.  <strong>级联更新测试</strong>：
    *   修改主表数据，验证外键约束下的级联更新（Cascade Update）或拒绝更新（Restrict）行为是否符合预期。

### 为什么重要

如果数据库允许脏数据进入，AI训练集或实时推理输入就会包含噪声。通过数据库层面的强约束，可以将数据清洗的逻辑下沉到存储层，减轻AI应用层的负担，并保证数据源的“纯净度”。

<strong>通过标准</strong>：所有预设的业务规则约束均能正确拦截违规数据，错误提示清晰可查。

## 数据导出与一致性快照测试

AI应用除了在线推理，还涉及离线分析、批量训练和模型微调。这些场景通常需要将数据库数据导出为文件（如CSV、Parquet）供AI平台读取。

默认情况下，`sys_dump` 导出的数据是<strong>表级一致性</strong>，即对每张表发出 `COPY` 命令时，读取的是该时刻已提交的数据。由于不同表导出时间不同，导出的多表数据在逻辑上可能<strong>不是同一个时间点</strong>的状态（例如，订单表是10:00的状态，而订单明细表是10:05的状态，导致关联查询出错）。

对于AI离线分析，这种逻辑不一致会导致统计偏差。因此，需要验证KES如何通过快照机制保证多表数据在逻辑上的一致性时间点。

### 验证步骤：使用 `sys_export_snapshot`

1.  <strong>Session A（导出会话）</strong>：
    *   开启事务。
    *   执行 `SELECT sys_export_snapshot();`，获取当前事务ID（Snapshot ID），例如 `00000806-1`。
    *   <strong>保持事务开启</strong>，不要提交。
2.  <strong>Session B（模拟业务写入）</strong>：
    *   在Session A保持事务期间，Session B 执行数据修改并提交（`COMMIT`）。
    *   这模拟了在导出过程中，业务数据仍在持续变化。
3.  <strong>Session A（执行导出）</strong>：
    *   使用获取的快照ID执行导出：
        ```sql
        \copy (SELECT * FROM orders) TO 'orders_snapshot.csv' WITH CSV HEADER
        \copy (SELECT * FROM order_details) TO 'details_snapshot.csv' WITH CSV HEADER
        ```
        或者使用命令行工具：
        ```bash
        sys_dump --snapshot=00000806-1 -f backup.sql dbname
        ```
4.  <strong>结束Session A事务</strong>。

### 预期结果

Session A 导出的数据，反映的是执行 `sys_export_snapshot()` 那一刻，所有已提交的数据状态。即使Session B在导出过程中提交了新数据，导出的文件中也不会包含Session B的新提交数据。这保证了多表数据在逻辑时间点上的一致性。

<strong>通过标准</strong>：导出的多表数据在应用层关联查询时，无主键缺失、无外键断裂，统计结果与快照时间点业务报表一致。

## 通过标准与验收建议

为了确保AI应用的数据基础可靠，PoC测试需达到以下具体通过标准：

### 1. 事务一致性验证
*   <strong>标准</strong>：在并发读写测试中，AI模拟读取会话（Session B）在写入会话（Session A）未提交时，100%读取到旧数据；提交后，100%读取到新数据。
*   <strong>验收方法</strong>：编写自动化脚本，模拟1000次并发读写，统计数据一致性命中率。

### 2. 完整性约束检查
*   <strong>标准</strong>：所有预设的业务规则约束（Check, Unique, FK等）均能正确拦截违规数据，拦截率100%。
*   <strong>验收方法</strong>：构造覆盖所有约束类型的违规数据用例，验证数据库返回错误码及错误信息。

### 3. 快照导出一致性校验
*   <strong>标准</strong>：使用 `sys_export_snapshot` 导出的多表数据，在应用层进行关联分析时，数据逻辑一致，无因时间戳差异导致的统计偏差。
*   <strong>验收方法</strong>：
    1.  在导出期间，向多个关联表插入新数据并提交。
    2.  导出后，将导出数据与数据库当前最新数据进行对比。
    3.  验证导出数据中是否<strong>不包含</strong>导出期间提交的新数据（如果业务要求快照一致性）。
    4.  验证导出数据内部各表的主外键关联是否完整。

### 4. 实例通道角色验证
*   <strong>标准</strong>：确认AI应用通过KES实例访问数据时，连接池管理、权限校验及会话隔离机制正常，无越权访问或数据泄露风险。
*   <strong>验收方法</strong>：使用不同权限用户模拟AI应用连接，验证只读权限用户无法执行写入操作，且不同用户的数据视图隔离正确。

### 建议

*   <strong>隔离级别选择</strong>：对于强一致性要求的AI场景（如实时风控），建议KES应用使用 `Read Committed` 或 `Repeatable Read`，并在应用层做好重试机制以应对可能的序列化冲突。
*   <strong>快照导出时机</strong>：对于大规模数据导出，建议在业务低峰期执行，并使用 `sys_export_snapshot` 确保逻辑一致性。
*   <strong>约束前置</strong>：尽可能将业务规则转化为数据库约束，利用KES的存储层能力保障数据质量，而非完全依赖应用层校验。

通过上述验证，可以确信金仓数据库（KES）能够为AI应用提供稳定、一致、合规的数据底座，从而支撑上层AI模型的高精度推理与分析。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
