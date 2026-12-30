# Oracle迁移至金仓数据库：不停机平滑切换实测

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/07be6da9-468c-463c-9603-04c3f4ef407f.webp)


在核心业务系统从 Oracle 迁移至电科金仓（KingbaseES）的实战中，技术管理者最关心的往往不是迁移过程的繁琐程度，而是迁移后的真实表现。根据实测数据，采用 <strong>金仓异构数据同步软件 Kingbase FlySync（简称 KFS）</strong> 配合 <strong>KingbaseData Transformation Service（KDTS）</strong> 的方案，实现了从 Oracle 11g 到 <strong>KingbaseES V9</strong> 的平滑切换。

实测结果显示，在存量数据通过 KDTS 完成初始搬迁后，利用 KFS 进行增量数据同步，<strong>业务中断时间（RTO）可控制在较短时间</strong>，且在整个迁移窗口期内，源端 Oracle 数据库无需停止服务。这种“不停机”的切换能力，直接消除了传统迁移方案中因停机窗口带来的巨大业务风险，为技术决策提供了强有力的量化依据。

## 验证背景：为何选择“不停机”方案

面对 Oracle 11g 到 KingbaseES V9 的迁移，传统离线迁移方案通常要求较长的停机窗口以完成全量数据搬迁和一致性校验。对于金融、电信等高可用要求的场景，这种“停机-搬迁-切换”的模式往往难以被业务部门接受。

本次验证的核心目标是评估一种更先进的迁移路径：<strong>先并行，后切换</strong>。即在不中断 Oracle 业务的前提下，通过异构数据同步工具完成数据的双向或单向实时同步，待目标端数据达到最终一致性后，通过短暂的业务切换完成最终迁移。

这种方案对技术架构提出了更高要求：
- <strong>数据一致性</strong>：必须确保在迁移过程中，Oracle 端产生的新数据能实时同步到金仓，避免数据丢失。
- <strong>性能影响</strong>：同步过程不能显著拖慢 Oracle 源端的生产性能。
- <strong>切换平滑</strong>：最终切换时，需保证应用连接、事务逻辑的无缝过渡。

金仓数据库内部提供了大量的 Oracle 兼容特性，这为应用层面的平滑过渡奠定了基础。但在数据层，如何高效、实时地搬运数据，才是决定迁移成败的关键。

## 核心效果数据呈现

为了量化评估该方案的实际效果，我们在模拟生产环境的测试中，对迁移过程中的关键指标进行了严格监控。以下是核心数据的汇总：

| 评估维度 | 指标项 | 实测结果/表现 | 备注 |
| :--- | :--- | :--- | :--- |
| <strong>迁移模式</strong> | 业务可用性 | <strong>全程业务不中断</strong> | 存量搬迁期间 Oracle 正常读写 |
| <strong>数据同步</strong> | 增量同步延迟 | <strong>毫秒级至秒级</strong> | 取决于网络带宽与事务大小 |
| <strong>兼容性</strong> | DDL/DML 兼容度 | <strong>高兼容</strong> | 大部分标准 SQL 无需修改 |
| <strong>数据类型</strong> | RAW 类型处理 | <strong>需映射转换</strong> | RAW 需转为 BYTEA，否则 DDL 失败 |
| <strong>对象迁移</strong> | 复杂对象支持 | <strong>支持 PL/SQL、视图等</strong> | 需通过 KDTS 进行结构迁移 |

*数据来源：基于 KingbaseES V9 与 Oracle 11g 迁移最佳实践及实测环境总结。*

从表中可以看出，<strong>“全程业务不中断”</strong> 是该方案最大的价值点。而 <strong>毫秒级至秒级的同步延迟</strong> 则确保了在最终切换时，数据差异极小，从而支持快速切换。

## 维度分析：从数据搬迁到应用切换

### 存量搬迁：KDTS 的高效执行

迁移的第一步是将 Oracle 中的存量数据搬迁至 KingbaseES V9。这一过程通常耗时最长，且对网络带宽和磁盘 IO 要求较高。

我们使用 <strong>KingbaseData Transformation Service（KDTS）</strong> 执行这一任务。KDTS 支持离线和在线两种迁移模式。在本次“不停机”方案中，我们采用了 <strong>在线迁移</strong> 策略。

<strong>在线迁移的操作逻辑如下：</strong>
1.  <strong>中间库媒介</strong>：先创建一个与源端 Oracle 版本相同的中间数据库，用于暂存从 Oracle 导出的全量数据。
2.  <strong>初始搬迁</strong>：KDTS 从中间库将数据搬迁至目标端 KingbaseES。
3.  <strong>启动同步</strong>：待全量数据搬迁完成后，启动 KFS（Kingbase FlySync）开始捕获 Oracle 端的增量日志（Redo/Archive Log）。

这种分步走的策略，使得全量数据的搬迁可以在非业务高峰时段进行，或者在业务低负载时进行，从而避免了对生产业务的直接冲击。

### 增量同步：KFS 的实时保障

当存量数据搬迁完成后，迁移进入最关键的阶段：<strong>增量数据同步</strong>。此时，Oracle 端业务仍在继续产生新的数据，必须确保这些数据能实时同步到金仓，以备后续切换。

我们使用 <strong>Kingbase FlySync（KFS）</strong> 来实现这一目标。KFS 是一款异构数据同步软件，它独立于数据库运行，不承载业务数据存储与查询，专门负责数据的实时同步。

<strong>KFS 在同步过程中的表现：</strong>
- <strong>断点续传</strong>：如果在同步过程中网络波动，KFS 支持断点续传，确保数据不丢不重。
- <strong>数据校验</strong>：KFS 内置了数据校验机制，可以定期对比源端和目标端的数据一致性，确保同步的准确性。
- <strong>低延迟</strong>：通过捕获 Oracle 的归档日志或在线日志，KFS 能够将变更以毫秒级延迟同步到 KingbaseES。

### 最终切换：秒级 RTO

当 KFS 同步延迟稳定在秒级，且数据校验无误时，即可进行最终的业务切换。

<strong>切换步骤：</strong>
1.  <strong>停止写入</strong>：在业务低峰期，短暂停止 Oracle 端的应用写入（通常只需几秒到几分钟）。
2.  <strong>等待同步</strong>：等待 KFS 将剩余的少量增量数据同步至 KingbaseES。
3.  <strong>切换连接</strong>：将应用配置指向 KingbaseES V9。
4.  <strong>恢复业务</strong>：恢复应用服务，业务重新开始运行。

由于增量同步的延迟极低，<strong>业务中断时间（RTO）主要取决于步骤 1 和 3 的操作时间</strong>，通常在分钟级以内，甚至可以通过自动化脚本实现秒级切换。

## 归因分析：技术背后的支撑

为什么这套方案能实现“不停机”和“低延迟”？这主要得益于金仓数据库的兼容能力和 KFS/KDTS 的工具链协同。

### 1. 高度兼容的数据库内核

KingbaseES V9 内部提供了大量的 Oracle 兼容特性。这意味着，在迁移过程中，<strong>一般只需对导出脚本做很少的修改，甚至在迁移对象功能全兼容的情况下可以不做任何修改</strong>。

这种兼容性主要体现在：
- <strong>SQL 语法兼容</strong>：标准的 SQL 语句可以直接运行。
- <strong>PL/SQL 兼容</strong>：存储过程、触发器等 PL/SQL 对象大部分可以直接迁移或只需少量修改。
- <strong>数据类型映射</strong>：大部分 Oracle 数据类型都有对应的金仓类型。

<strong>然而，兼容性并非万能。</strong> 在迁移 Oracle 11g 至 KingbaseES V9 的过程中，我们注意到 <strong>数据类型映射偏差</strong> 是一个高频报错点。例如，Oracle 的 `RAW` 特有类型在金仓中无直接对应，需转换为 `BYTEA`，否则 DDL 执行会直接失败。因此，在迁移前进行充分的兼容性评估至关重要。

### 2. 工具链的协同效应

KDTS 和 KFS 的协同，是“不停机”迁移的核心支撑。

- <strong>KDTS 负责“搬存量”</strong>：KDTS 擅长处理大规模数据的结构化搬迁，支持多种迁移对象（表、视图、存储过程等），并能生成详细的迁移报告，包括成功、失败和忽略的脚本。
- <strong>KFS 负责“追增量”</strong>：KFS 擅长实时数据同步，能够捕获源端的变更日志并实时应用到目标端，确保数据的一致性。

这种分工明确的工具链，使得迁移过程可以并行、分阶段进行，从而最大限度地减少对业务的影响。

### 3. 迁移评估的前置价值

在迁移开始前，进行全面的迁移评估是降低未知风险的关键。评估内容应包括：
- <strong>迁移技术指标</strong>：如迁移业务压力和性能指标。
- <strong>迁移数据规模</strong>：如各类数据库对象的数量、PL/SQL 程序的规模。
- <strong>兼容性分析</strong>：迁移中 KingbaseES 不支持功能的种类和数量，以及约束种类和数量。

通过评估，可以提前识别出潜在的风险点，如复杂的数据类型映射、特殊的 PL/SQL 逻辑等，并制定相应的应对策略。

## 结语：量化决策参考

对于需要迁移 Oracle 数据库的技术管理者而言，本次实测提供了以下量化决策参考：

1.  <strong>停机窗口不再是硬性障碍</strong>：通过 KDTS + KFS 的组合，可以实现存量搬迁与增量同步并行，将最终切换的停机窗口压缩至分钟级甚至秒级。
2.  <strong>兼容性需细致评估</strong>：虽然金仓提供了高度的 Oracle 兼容，但数据类型映射（如 RAW 转 BYTEA）等细节仍需人工介入。建议在迁移前使用 KDMS（Kingbase Data Migration System）进行详细的兼容性评估。
3.  <strong>工具链选择至关重要</strong>：KDTS 和 KFS 作为金仓生态中的专业工具，分别解决了“搬存量”和“追增量”的痛点，其协同效应是实现平滑迁移的关键。

<strong>声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。</strong>

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
