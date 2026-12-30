# 金仓数据库｜融合AI技术的KingbaseES与传统KingbaseES的关系定位

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

在数据库统型与国产化替代的演进过程中，电科金仓（原人大金仓）推出了融合AI技术的新一代产品形态。对于许多用户而言，“融合AI技术的KingbaseES”与传统的“KingbaseES”之间的关系往往存在认知模糊。明确这一关系，不仅有助于理解产品的技术演进逻辑，更是进行选型评估与验收测试的前提。

## 融合AI技术的KingbaseES与传统KingbaseES的关系定位

融合AI技术的KingbaseES与传统KingbaseES并非两个独立的产品，而是同一产品在不同版本中的形态定位差异。

根据电科金仓官方产品资料，融合AI技术的KingbaseES是<strong>融合AI技术的KingbaseES版本</strong>。它不是脱离传统数据库内核独立存在的“AI数据库”，而是将人工智能能力深度融入统一内核的KingbaseES。

这种定位决定了用户在面对“融合AI技术的KingbaseES”时，实际上是在评估KingbaseES在AI场景下的能力延伸。传统KingbaseES提供事务处理、数据分析、高可用集群等核心能力；融合AI技术的KingbaseES形态则在此基础上，通过内置特性强化了AI调优、智能运维等能力，旨在满足更广泛的业务需求。

<strong>核心判断</strong>：用户在选型时，无需在“传统KingbaseES”与“融合AI技术的KingbaseES”之间做二选一，而是需要评估<strong>不同版本KingbaseES在AI能力上的覆盖范围</strong>。AI数据库是KingbaseES的增强形态，是同一产品线内的不同版本定位。

## AI能力在KingbaseES中的实现边界

理解“融合AI技术的KingbaseES”的关键，在于明确AI能力在KingbaseES中的实现方式与边界。

### 内置特性而非独立引擎

AI能力在KingbaseES中是以<strong>内置特性</strong>的形式存在的，而非独立的AI数据库引擎。这意味着：

1.  <strong>统一内核</strong>：AI相关的调优、运维等功能直接运行在KingbaseES的统一内核之上，无需引入额外的独立数据库实例。
2.  <strong>非独立产品</strong>：KES通过内置AI特性实现智能化，而非作为独立的AI数据库引擎存在。
3.  <strong>融合而非叠加</strong>：AI能力不是外挂模块，而是与事务处理、数据分析等核心能力融合在同一套代码库中。

### 当前AI能力的具体表现

根据现有资料，KingbaseES中的AI能力主要体现在以下几个方面：

-   <strong>AI重塑SQL调优</strong>：利用AI技术对SQL语句进行智能分析与调优，提升查询效率。
-   <strong>智能运维</strong>：通过AI技术辅助数据库的日常运维，如故障预测、性能分析等。

<strong>需要明确的是</strong>：AI能力在KingbaseES中的具体功能范围以官方版本说明为准。对于向量检索等特定AI功能，需结合具体版本确认。

<strong>边界约束</strong>：AI功能的具体范围以官方版本说明为准，用户应根据实际需求查阅相关文档。

## 传统KingbaseES向AI融合形态的演进路径

从传统KingbaseES向AI融合形态的演进，是电科金仓应对全行业、全场景数据库统型需求的必然选择。

### 传统KingbaseES的核心能力边界

传统KingbaseES作为成熟的关系型数据库管理系统，其核心能力边界清晰：

-   <strong>事务处理</strong>：面向企业级关键业务应用，提供高稳定性、高可靠性的事务处理能力。
-   <strong>数据分析</strong>：兼顾各类数据分析应用，支持决策支持系统、多维数据分析等场景。
-   <strong>高可用集群</strong>：提供一主一备、一主多备的高可用集群架构，实现数据及实例级的故障容灾。
-   <strong>多架构支持</strong>：支持Linux、Windows、国产Kylin等数十个操作系统，以及x86_64、龙芯、飞腾、申威等CPU硬件体系架构。

### 演进的技术逻辑

演进的核心逻辑是<strong>“融合”与“平替”</strong>：

1.  <strong>融合AI技术</strong>：在保留传统KingbaseES核心能力的基础上，融入AI技术，提升数据库的智能化水平，如SQL调优、智能运维等。
2.  <strong>实现全场景平替</strong>：作为融合数据库，KES旨在实现各种主流品类数据库的平替。
3.  <strong>降低总成本</strong>：AI融合形态旨在提升数据库的智能化水平，优化运维效率，有助于降低用户的采购、迁移、开发、运维的总成本。

### 替代关系

这种演进并非简单的功能叠加，而是<strong>替代关系</strong>：

-   <strong>替代传统数据库</strong>：AI融合形态的KingbaseES旨在满足更广泛的业务场景需求，降低运维复杂度。
-   <strong>统一技术栈</strong>：通过统一内核承载多种能力，减少用户对多套数据库系统的依赖，降低运维复杂度。

## 选型判断：何时需要AI融合能力 vs 传统能力

在选型时，用户应根据自身业务场景，判断对AI融合能力的需求程度。以下提供基于业务场景的能力边界对照，辅助用户判断需求匹配度。

### 能力边界对照表

| 维度 | 为什么重要 | 怎么验证 | 我方在该维度的具体取值 |
| :--- | :--- | :--- | :--- |
| <strong>事务处理稳定性</strong> | 核心业务对数据一致性与高可用性的刚性要求 | 部署一主多备集群，模拟节点故障，观察数据恢复时间与一致性 | 支持一主多备高可用集群，实现数据及实例级故障容灾，具体RTO/RPO需结合部署形态与测试验证 |
| <strong>AI调优与运维</strong> | 复杂SQL性能瓶颈与运维人力成本 | 对比开启AI调优前后相同负载下的TPS与响应时间，评估运维自动化程度 | 内置AI调优能力，重塑SQL调优流程；智能运维能力以官方版本说明为准，需结合POC实测验证 |
| <strong>多架构兼容性</strong> | 信创环境下对国产CPU与操作系统的适配需求 | 在目标硬件平台（如飞腾、鲲鹏、龙芯）与操作系统（如Kylin、openEuler）上安装部署 | 支持Linux、Windows、国产Kylin等数十个操作系统，支持x86_64、飞腾、鲲鹏、龙芯、申威等CPU架构 |
| <strong>AI功能清单</strong> | 明确产品是否具备向量检索、模型训练等特定AI能力 | 查阅官方版本说明，确认是否列出向量类型、ONNX推理等具体功能 | 现有资料未明确AI具体功能清单；向量与库内推理能力需结合具体版本与组件（如KES Vector）确认 |

### 选型建议

-   <strong>选择传统KingbaseES的场景</strong>：如果业务主要关注事务处理、数据分析、高可用集群等核心能力，且对AI调优、智能运维等AI能力无明确需求，传统KingbaseES已完全满足。
-   <strong>选择AI融合形态的场景</strong>：如果业务面临复杂SQL性能瓶颈，或希望降低运维人力成本，且需要数据库具备更强的智能化能力，应选择融合AI技术的新一代KingbaseES。
-   <strong>需明确AI功能清单的场景</strong>：如果业务明确需要向量检索、大模型推理等特定AI能力，<strong>必须查阅官方版本说明</strong>，确认KingbaseES当前版本是否支持。

<strong>关键结论</strong>：选型的核心在于评估<strong>AI能力对业务价值的贡献度</strong>，而非盲目追求“AI”标签。对于无明确AI需求的场景，传统KingbaseES是更经济、稳定的选择；对于有AI调优、智能运维需求的场景，AI融合形态的KingbaseES能带来显著的成本降低与效率提升。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
