# MySQL迁移至金仓数据库：选型成本与概念边界

![文章示意图](https://ewidget.top/media/d6722f104a7e4bad8a6fccd3.png)

你是否遇到过这样的困境：系统运行多年，MySQL 数据库成了业务的核心，但面对信创合规要求或复杂的分布式架构需求，想换数据库却担心“迁移成本”高得离谱？

很多技术管理者在评估迁移时，往往被“重写代码”、“数据丢失”或“停机太久”这些模糊的恐惧劝退。实际上，从 MySQL [迁移至金仓](https://www.kingbase.com.cn/solution/details_522_30276.html)，并非推倒重来，而是一场基于技术边界精确计算的工程。

本文将拆解迁移的真实成本结构，厘清概念边界，帮你判断何时该启动，何时该止步。

## 概念边界：兼容度与改造量

迁移的第一步，是明确“兼容”到底意味着什么。很多人误以为“兼容 MySQL”等于“完全一样”，这是最大的概念误区。

<strong>概念边界：80% 的 SQL 可直接运行</strong>

如果你是从 MySQL 迁过来的，<strong>80% 的 SQL 可以直接跑</strong> 。这意味着，你现有的业务逻辑、简单的 CRUD 操作，在金仓数据库中几乎无需修改。金仓提供了 MySQL 兼容模式，使得这种平滑过渡成为可能 。

<strong>但剩下的 20% 是什么？</strong>

剩下的 20% 主要是系统视图和部分函数差异 。例如，MySQL 中的 `TEXT` / `MEDIUMTEXT` / `LONGTEXT` 类型，在金仓中统一映射为 `CLOB`（底层是 TEXT，支持到 1GB） 。

这不仅仅是改个字段名的问题，还涉及到底层存储机制的变化。

| 数据类型 | MySQL 源端 | 金仓目标端 | 迁移策略 |
| :--- | :--- | :--- | :--- |
| 大文本 | `TEXT` / `MEDIUMTEXT` | `CLOB` | 建表语句类型替换，约束不变  |
| 大二进制 | `BLOB` | `BLOB` | JDBC 接口完全一致，无需适配  |
| 系统视图 | `information_schema` | `sys_` 前缀 | 需迁移工具自动转换  |

<strong>你需要做的：</strong>

不要试图手动修改每一行 SQL。金仓提供了迁移工具（在安装包的 `ClientTools` 下）来做转换 。你的工作重点是识别那 20% 的“非标准”用法，而不是担心那 80% 的“标准”用法。

## 选型成本：工具链与人力投入

选型成本不仅仅是软件 License，更包括迁移工具链的选择和人力投入。

<strong>工具链：KDTS 与 KFS 的组合拳</strong>

对于大多数项目，<strong>[KDTS](https://bbs.kingbase.com.cn/knowledge/kes/数据迁移/迁移工具KDTS的使用/使用KDTS迁移Mysql到Kingbase实战操作及问题处理记录)</strong>（Kingbase Data Transformation Service）是首选的迁移执行工具。它支持智能翻译，自动处理数据类型映射和语法转换，不用你一行行改 SQL 。

KDTS 的核心能力包括：
- <strong>并行迁移</strong>：基于多线程异步处理，效率远高于单线程工具 。
- <strong>完善容错</strong>：支持断点续传、出错继续/终止等策略 。
- <strong>双形态支持</strong>：提供 Web 界面和命令行两种操作方式 。

如果涉及在线迁移或数据实时同步，<strong>KFS</strong>（Kingbase FlySync）作为异构数据同步软件，可以追平数据 。注意，KFS 负责同步，不负责迁移评估或对象转换，职责边界清晰 。

<strong>人力投入：评估先行</strong>

在开始迁移前，必须使用 <strong>KDMS</strong>（Kingbase Data Migration System）进行迁移评估 。KDMS 只做评估，不搬迁数据 。

评估内容包括：
- 迁移数据规模（对象数量、PL/SQL 规模） 。
- 迁移中 KingbaseES 不支持功能的种类和数量 。
- 迁移的约束种类和数量 。

通过 KDMS，你可以提前知道“坑”在哪里，从而准确估算人力成本。

## 实施路径：从评估到上线

明确了工具和成本，下一步是执行路径。

<strong>步骤一：迁移评估</strong>

使用 KDMS 对源库进行扫描，生成兼容性分析报告 。报告将指出哪些对象需要改造，哪些可以直接迁移。

<strong>步骤二：对象与数据迁移</strong>

使用 KDTS 进行迁移 。
- <strong>数据库与用户迁移</strong>：先在金仓创建同名数据库和用户，字符集需与 MySQL 一致 。
- <strong>[数据迁移](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/best_practice/mysql_best_practice)</strong>：根据评估结果，选择在线或离线迁移策略 。
- <strong>应用程序迁移</strong>：检查 MySQL API 或嵌入式 SQL 的兼容性 。

<strong>步骤三：验证与回退</strong>

迁移完成后，必须进行业务验证。如果发现问题，KDTS 支持失败对象二次迁移 。

<strong>关键提醒：</strong>

迁移应用程序前，需检查数据库对象迁移是否完成 。否则，应用程序可能访问到未迁移的对象，导致运行错误。

## 概念边界与反例对照表

为了更清晰地理解迁移的适用范围，我们列出常见误区与正确做法。

| 误区/反例 | 正确做法/概念边界 | 依据 |
| :--- | :--- | :--- |
| “迁移工具能自动处理所有 SQL” | 80% SQL 可直接跑，20% 需工具转换或手动调整  |  |
| “KFS 可以评估兼容性” | KFS 仅负责数据同步，评估需用 KDMS  |  |
| “迁移后 BLOB 字段需重写代码” | JDBC Blob 接口完全一致，无需适配  |  |
| “迁移必须停机” | 可先使用 KDTS 迁移历史数据，再用 KFS 追平  |  |
| “所有数据类型 1:1 映射” | TEXT/MEDIUMTEXT 映射为 CLOB，需修改建表语句  |  |

<strong>总结：</strong>

迁移不是简单的“搬箱子”，而是一次“翻译+重构”的过程。理解概念边界，选择合适工具，才能控制成本。

## 结语

从 MySQL 迁移至金仓，核心在于<strong>评估先行、工具辅助、边界清晰</strong>。不要恐惧那 20% 的差异，也不要高估那 80% 的兼容。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
