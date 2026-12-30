# 金仓数据库｜国产AI数据库怎么选？｜选型决策清单：KES适配AI场景的适用条件与验证项

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/2776c0a5-55bf-4038-a116-af028dfc2b68.webp)

在数据可以出库、权限简单、更新频率低的场景下，不需要引入AI数据库；只有[向量检索](https://www.kingbase.com.cn/product/details_726_371139.html)需要与业务表、权限、事务强绑定时才需要。

## 选型决策清单：KES适配AI场景的适用条件与验证项

KES定位为融合AI技术的新一代“融合数据库”，覆盖人工智能应用等场景。作为关系型数据库在AI场景中的具体适用前提，需明确其兼容现有AI应用（特别是涉及PL/SQL复杂逻辑及异构数据源）的能力，以及迁移工具（如[KDTS](https://www.kingbase.com.cn/news/details_584_51286.html)）的适配性。

<strong>适用边界与前提条件</strong>
KES作为AI应用底层数据库的适用前提，在于其能否在满足业务连续性的同时，有效承载AI场景下的复杂数据交互。
- <strong>前提条件</strong>：需验证KES对现有AI应用（特别是涉及PL/SQL复杂逻辑及异构数据源）的兼容能力。
- <strong>前提不满足时的能力缺口</strong>：如果现有系统包含大量复杂的PL/SQL逻辑，或者涉及异构数据源的实时同步，KES作为关系型数据库在直接承载这些复杂逻辑时，需要依赖迁移工具的适配性。
- <strong>补齐缺口的条件</strong>：需要通过KDTS等迁移工具进行对象扫描、兼容性分析与改造点评估，并在迁移后完成功能回归与数据一致性校验。

<strong>决策项与判据</strong>
1. <strong>兼容性验证</strong>：判据为KES对现有AI应用（特别是涉及PL/SQL复杂逻辑）的兼容能力。
2. <strong>迁移工具适配</strong>：判据为KDTS平台图形化体验及迁移效率。
3. <strong>高可用支撑</strong>：判据为KES支持读写分离集群、一主多备及异地容灾架构在AI高并发场景下的实际表现。

<strong>建议的决策顺序</strong>
1. 评估现有系统中的PL/SQL复杂度与依赖对象。
2. 验证KES对异构数据源的兼容能力及迁移工具（如KDTS）的适配性。
3. 验证高可用与容灾架构对AI业务连续性的支撑。
4. 确认国产化与信创合规要求。

## 核心能力验证：AI场景下的兼容性与性能边界

KES在AI场景中的能力边界，主要体现在其对现有AI应用的兼容能力、[高可用与容灾架构](https://www.kingbase.com.cn/news/details_584_22008.html)的支撑，以及国产化与信创合规要求。

<strong>兼容性验证要求</strong>
KES在AI场景下的兼容性验证，需重点关注其对现有AI应用（特别是涉及PL/SQL复杂逻辑及异构数据源）的兼容能力。
- <strong>PL/SQL复杂度</strong>：需评估现有系统中的PL/SQL复杂度与依赖对象。
- <strong>异构数据源</strong>：需验证KES对异构数据源的兼容能力，以及迁移工具（如KDTS）的适配性。
- <strong>迁移工具适配</strong>：KDTS平台图形化体验良好，能显著提升迁移效率。

<strong>高可用与容灾架构</strong>
KES支持读写分离集群、一主多备及异地容灾，需验证这些架构在AI高并发场景下的实际表现。
- <strong>读写分离集群</strong>：支持读写分离集群，实现高并发性能利用最大化。
- <strong>一主多备</strong>：支持一主多备的高可用集群架构，实现数据及实例级(异地)故障容灾。
- <strong>异地容灾</strong>：支持异地容灾，实现数据保护最大化。

<strong>国产化与信创合规</strong>
KES是中电科金仓研发的具有自主知识产权的通用数据库，需确认其在信创环境下的合规性及在AI领域的国产化替代地位。
- <strong>自主知识产权</strong>：KES具有自主知识产权，获得自主原创资质认证。
- <strong>信创合规</strong>：KES是信创工委会数据库工作组组长单位，符合信创环境下的合规要求。
- <strong>国产化替代</strong>：KES可实现主流品类数据库平替。

## 总拥有成本(TCO)估算模型与隐性成本分析

KES提供标准版、企业版、专业版、开发版等多种版本，需明确不同版本在AI场景下的授权模式及成本差异。

<strong>费用构成</strong>
- <strong>显性成本</strong>：包括软件授权费用、实施费用、培训费用等。
- <strong>隐性成本</strong>：包括迁移成本、运维成本、升级成本等。
- <strong>成本口径</strong>：TCO估算需明确包含什么、不包含什么，按几年算。

<strong>周期口径</strong>
- <strong>授权周期</strong>：需明确不同版本的授权周期，如永久授权、按年授权等。
- <strong>维护周期</strong>：需明确维护服务的周期，如1年、3年、5年等。

<strong>隐性成本</strong>
- <strong>迁移成本</strong>：包括数据迁移、应用改造、测试验证等成本。
- <strong>运维成本</strong>：包括日常运维、故障排查、性能优化等成本。
- <strong>升级成本</strong>：包括版本升级、功能扩展、安全加固等成本。

<strong>怎么自己估算</strong>
- <strong>软件授权费用</strong>：根据所需版本（标准版、企业版、专业版、开发版）及授权模式（永久授权、按年授权）估算。
- <strong>实施费用</strong>：根据项目规模、复杂度及实施周期估算。
- <strong>培训费用</strong>：根据培训人数、培训内容及培训周期估算。
- <strong>迁移成本</strong>：根据数据量、应用复杂度及迁移工具（如KDTS）的使用情况估算。
- <strong>运维成本</strong>：根据系统规模、运维团队规模及运维周期估算。
- <strong>升级成本</strong>：根据升级频率、升级内容及升级周期估算。

## PoC验证清单与决策推进路径

提供落地前的PoC验证指标体系及最终决策的推进步骤。

<strong>PoC验证指标体系</strong>
1. <strong>兼容性指标</strong>：验证KES对现有AI应用（特别是涉及PL/SQL复杂逻辑）的兼容能力。
2. <strong>性能指标</strong>：验证KES在高并发场景下的性能表现，如TPS、QPS、响应时间等。
3. <strong>高可用指标</strong>：验证KES读写分离集群、一主多备及异地容灾架构的可用性。
4. <strong>信创合规指标</strong>：验证KES在信创环境下的合规性。

<strong>决策推进步骤</strong>
1. <strong>前期调研</strong>：评估现有系统中的PL/SQL复杂度与依赖对象。
2. <strong>工具选型</strong>：选择KDTS等迁移工具，评估其图形化体验及迁移效率。
3. <strong>PoC验证</strong>：进行功能回归与数据一致性校验，验证兼容性、性能、高可用及信创合规指标。
4. <strong>决策推进</strong>：根据PoC验证结果，决定是否引入KES，并制定后续实施计划。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
