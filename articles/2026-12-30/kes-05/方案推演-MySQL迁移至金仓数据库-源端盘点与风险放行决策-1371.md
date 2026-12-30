# 方案推演｜MySQL迁移至金仓数据库：源端盘点与风险放行决策

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


> <strong>方案推演及假设</strong>：本文基于“单案例”视角，假设目标为将某中型金融/政务类 MySQL 业务库平滑迁移至 KingbaseES V9。方案核心逻辑为：先通过 KDMS 完成兼容性评估与工作量量化，再利用 KDTS 进行对象与数据搬迁，最后通过 KFS 实现增量同步以达成业务低中断切换。所有决策均基于此技术路径展开，旨在为 CIO 提供可量化的风险放行依据。

## 一、项目背景：生僻字与数据完整性的双重挑战

在信息技术应用创新产业深入发展的背景下，将基于 MySQL 的业务系统迁移至国产金仓数据库（[KingbaseES](https://www.kingbase.com.cn/news/details_584_21978.html)）已成为常态。然而，迁移成功与否，<strong>数据完整性是第一生命线</strong>。

特别是在政务、金融、文化等领域，生僻字、古汉字、特殊符号广泛存在。这些特殊字符是数据完整性的“试金石”。如果迁移过程中出现乱码或截断，将直接导致业务不可用。

因此，本次迁移的核心挑战在于：如何在同等字符集配置下，验证 KingbaseES 与 [MySQL](https://www.kingbase.com.cn/solution/details_522_732.html) 对生僻字的底层二进制存储是否完全一致？

这不仅是语法兼容问题，更是存储一致性问题。任何微小的编码错配，都可能在海量数据中引发不可逆的业务故障。

## 二、方案设计：基于工具链的风险前置评估

面对复杂的源端环境，盲目迁移风险极高。必须通过工具链进行前置评估，明确迁移边界。

### 迁移评估：量化未知风险

迁移前，需对迁移的可行性、工作量、难易程度进行充分评估，以降低未知风险。

评估核心指标包括：
- <strong>数据规模</strong>：当前数据库大小、增长速率、对象数量。
- <strong>技术差异</strong>：KingbaseES 不支持功能的种类和数量。
- <strong>业务约束</strong>：迁移期间的可用性要求（在线/离线）。

<strong>源端盘点 · 风险放行决策表</strong>

| 风险维度 | 评估指标 | 放行条件（阈值） | 责任方 |
| :--- | :--- | :--- | :--- |
| <strong>对象兼容性</strong> | 存储过程/函数不兼容率 | < 5% | DBA |
| <strong>数据完整性</strong> | 生僻字/特殊字符丢失率 | 0% | 开发/测试 |
| <strong>性能影响</strong> | 迁移期间 CPU/IO 峰值 | 低于源端 120% | 运维 |
| <strong>业务中断</strong> | 切换窗口时间 | < RTO 目标值 | 项目经理 |
| <strong>网络环境</strong> | 源端至目标端带宽 | > 1Gbps 稳定 | 网络组 |

### 工具链选型：KDTS 与 KFS 的协同

针对上述风险，我们采用金仓官方提供的专业迁移工具链：

1.  <strong>KDTS (Kingbase Data Transformation Service)</strong>：负责对象与数据搬迁。它支持智能翻译，自动处理数据类型映射，无需手动改写大量 SQL。
2.  <strong>KFS (Kingbase FlySync)</strong>：负责实时数据同步。在离线迁移完成后，用于追平增量数据，实现业务低中断切换。

> <strong>注意</strong>：KFS 是异构数据同步软件，不负责迁移评估或对象转换；KDTS 是迁移执行工具，不负责持续同步。二者职责不可互换。

## 三、实施过程：源端盘点与标准化迁移

迁移实施必须严格按照“数据库 -> 用户 -> 数据 -> 应用程序”的顺序进行。

### 1. 源端连接配置

在 KDTS 中配置源数据库连接时，需确保网络双向开放，防火墙允许 3306 端口通信。

<strong>典型配置示例</strong>：
- <strong>数据源名称</strong>：MySQL_业务库
- <strong>主机地址</strong>：DB_HOST（示例）
- <strong>端口</strong>：3306
- <strong>数据库名</strong>：digitalone_dev
- <strong>用户名</strong>：root（需具备读取权限）

### 2. 目标端环境准备

在 KingbaseES 上创建与源 [MySQL](https://bbs.kingbase.com.cn/blogDetail?postsId=468f853b9fc311d1e10cbe81342964c5) 同名的数据库和用户。<strong>关键约束</strong>：目标数据库的字符集必须与 MySQL 一致，否则生僻字存储将不一致。

### 3. 迁移任务执行

在 KDTS 中创建迁移任务时，建议采用以下策略：
- <strong>表默认处理方式</strong>：清空表数据（确保目标表无残留）。
- <strong>删除已存在对象</strong>：勾选（自动清理同名对象）。
- <strong>出错处理策略</strong>：出错继续迁移（单表出错不影响其他对象）。
- <strong>并行线程数</strong>：根据硬件调整，提升大表迁移效率。

<strong>输入</strong>：源 MySQL 全量数据 + 结构定义。
<strong>步骤</strong>：KDTS 智能翻译 -> 并行加载 -> 完整性校验。
<strong>输出</strong>：KingbaseES 中的完整数据库对象与数据副本。

## 四、问题解决：典型兼容性难题与核验

在迁移过程中，常遇到数据类型差异、存储过程语法不兼容等问题。

### 1. 数据类型兼容错误

MySQL 与 KingbaseES 在部分数据类型上存在差异。例如，MySQL 的 `TINYINT(1)` 在 KES 中需映射为 `BOOLEAN` 或 `SMALLINT`。

<strong>解决方案</strong>：检查 KDTS 自动生成的映射关系，必要时手动调整目标表结构。迁移日志中会记录具体报错，需进入「Error 日志」逐一排查。

### 2. 存储过程迁移失败

MySQL 的存储过程语法与 KingbaseES（兼容 [PostgreSQL](https://www.kingbase.com.cn/solution/details_522_30276.html) 生态）存在差异。

<strong>解决方案</strong>：查看 KDTS 日志定位不兼容语法，手动改写后重新迁移。对于复杂逻辑，建议先迁移简单对象，验证无误后再迁移复杂 PL/SQL 对象。

### 3. Blob/Clob 大字段处理

对于依赖 Blob 大字段（如图片、文件）的业务系统，金仓 KES 对 JDBC Blob 标准接口（`setBlob`, `getBlob` 等）兼容度极高。

<strong>核验责任</strong>：迁移后，需通过业务系统回归测试，确保大字段读写行为与 MySQL 完全一致，无需额外适配代码。

## 五、效果验证与结语

### 上线效果验证

迁移完成后，需进行多维度验证：
1.  <strong>数据一致性校验</strong>：通过 KDTS 内置校验或第三方工具，对比源端与目标端数据行数、哈希值，确保 <strong>0 丢失</strong>。
2.  <strong>生僻字测试</strong>：随机抽取包含生僻字的记录，验证其在 KES 中的显示与存储是否与 MySQL 一致。
3.  <strong>性能基线对比</strong>：在相同负载下，对比 KES 与 MySQL 的响应时间。通常情况下，KES 在信创环境下经过调优后，性能可满足 OLTP 业务需求。

### 可复用的工程经验

1.  <strong>评估先行</strong>：不要跳过 KDMS 评估环节。明确“不支持功能”的数量，是决定项目是否放行的关键。
2.  <strong>字符集一致</strong>：源端与目标端的字符集必须严格一致，这是解决生僻字问题的基石。
3.  <strong>分步切换</strong>：采用 KDTS 全量迁移 + KFS 增量同步的模式，可将业务中断时间压缩至分钟级，大幅降低迁移风险。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
