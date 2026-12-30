# 金仓数据库｜从Oracle Spatial迁移GIS数据到国产数据库，哪个数据库更顺畅？

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a671463b-f2ca-4f1a-ab1f-cd68c58aac12.webp)

在满足前置条件（源端/目标端服务开启、GIS平台双库配置）的前提下，<strong>金仓数据库（KingbaseES）迁移 Oracle Spatial GIS 数据更为顺畅</strong>。其核心优势在于提供现成的 <strong>Hibernate Spatial 方言包</strong>，可显著降低应用层代码修改量，并配合 <strong>KDTS 工具</strong>与 ArcGIS/GeoScene 平台实现标准化的迁移流程。

该结论在以下情况下会反转：当应用代码完全依赖 Oracle 专有存储过程、且无法适配金仓提供的 Hibernate 方言包时，迁移复杂度将大幅上升，此时建议以 POC 实测为准，重新评估应用改造成本。

## 维度一：GIS数据迁移路径与工具链评估

从 Oracle 迁移 GIS 数据到金仓，顺畅度的首要决定因素在于迁移工具链的成熟度与数据迁移的先后顺序。金仓内部提供了大量的 Oracle 兼容特性，在实际迁移过程中，一般只需对导出脚本做很少的修改，甚至在迁移对象功能全兼容的情况下可以不做任何修改。

<strong>GIS 数据的迁移依赖于非 GIS 数据</strong>。若在非 GIS 数据迁移完成之前迁移 GIS 数据，可能会引发未知报错。因此，迁移路径必须严格遵循“先非 GIS，后 GIS”的顺序。

迁移工具链方面，金仓提供了 <strong>KDTS</strong> 等多种工具简化迁移过程。KDTS 在 Oracle 到金仓的迁移中扮演核心角色，特别是在处理非 GIS 数据时，它负责将源数据库的非 GIS 数据迁移至目标数据库。

迁移操作的具体依赖关系如下：
1.  <strong>前置状态检查</strong>：GIS 数据的迁移需保证源端数据库和目标端数据库都是开启且正常提供服务的。
2.  <strong>平台双库配置</strong>：GIS 平台上必须存在两个数据库的地理信息数据库（即源端 Oracle 和目标端金仓均需注册为 GIS 平台的地理数据库）。
3.  <strong>脚本执行流程</strong>：
    - 迁移后，在形如 `result/2021-12-02_15_15_15/SDE/AcrpyRegisterScript/` 目录下的 `acrpyRegisterWithGeodatabase.py` 文件拷贝到 ArcGIS 所在的机器上，放到形如 `c:/python27/ArcGIS10.0` 目录下。
    - 查看 ArcMap 的金仓数据库连接信息，并拷贝。
    - 编辑 `acrpyRegisterWithGeodatabase.py` 文件，将上一步复制的内容粘贴到指定位置，保存文件。
    - 执行 `acrpyRegisterWithGeodatabase.py` 脚本，将源数据库的地理信息库中的数据迁移到目标数据库的 ArcGIS 地理信息库中。

这种基于平台交互的迁移路径，避免了直接操作底层空间数据的复杂性，通过标准化的脚本执行流程，降低了操作风险。

## 维度二：应用层兼容性（Hibernate Spatial）评估

应用层代码的修改量是评估迁移顺畅度的关键维度。金仓数据库在应用兼容性方面提供了针对性的支持，特别是针对广泛使用的 Hibernate Spatial 框架。

金仓提供了 Hibernate Spatial 的方言类 <strong>PostgisESDialect</strong>，目前共提供了以下几个方言包来支持 Hibernate Spatial，以及不同方言包适用的 Hibernate 版本：

| 方言包 | 适用范围 |
| :--- | :--- |
| hibernate-spatial-postgis-kingbase-1.0.jar | 3.0.3 <= 适用范围 < 3.6.0 |
| hibernate-spatial-postgis-kingbase-1.1.jar | 3.6.0 <= 适用范围 < 4.0 |
| hibernate-spatial-postgis-kingbase-4.jar | 4.0 <= 适用范围 |

PostgisESDialect 位于 `$KINGBASE_HOME/Interface/hibernate/hibernate-spatial/` 目录中。使用时将 `hibernate-spatial-postgis-kingbase-xxx.jar` 及其依赖包导入到项目的 Libraries 中并定义相关配置项即可。

Hibernate Spatial 方言包继承自 Hibernate 方言包，但以两个独立的形式发布，两种方言包之间没有直接的关系。Hibernate Spatial 方言包支持 Hibernate 方言包的所有功能，导入 Hibernate Spatial 方言包后，无需再导入 Hibernate 方言包。

<strong>配置简化</strong>：使用该方言只需要将原先配置的 Hibernate 方言的名称改为 `org.hibernate.spatial.dialect.kingbase.PostgisDialect` 即可，其他参见 Hibernate 配置。例如：
```xml
<property name="dialect">org.hibernate.spatial.dialect.kingbase.PostgisDialect</property>
```

这种支持意味着，对于使用 Hibernate Spatial 处理地理数据的应用，迁移到金仓时<strong>无需大幅重构数据访问层代码</strong>，只需替换方言包和配置项，即可实现标准化的跨数据库接口调用。这显著降低了应用层的适配成本，是金仓在此场景下的核心优势。

## 维度三：前置条件与隐性成本核算

迁移顺畅度不仅取决于工具和代码，还依赖于严格的前置条件和隐性工作量的核算。

<strong>必须满足的前提条件</strong>：
1.  <strong>源端/目标端服务状态</strong>：源端 Oracle 数据库和目标端金仓数据库必须同时开启且正常提供服务。
2.  <strong>GIS 平台双库配置</strong>：ArcGIS/GeoScene 平台上必须已配置好源端和目标端的地理信息数据库连接。
3.  <strong>非 GIS 数据先行</strong>：必须先完成非 GIS 数据的迁移，才能进行 GIS 数据的迁移。

<strong>隐性工作量与验证方法</strong>：
在迁移过程中，日志报错可能带来干扰。GIS 平台平时运行就会在其日志里留下很多报错，这似乎是它试探所需对象在不在，然后决定下一步流程的方式。因此，在日志中看到 `does not exists` 的报错但目标端数据库的应用已经正常显示地理数据信息，请不要害怕，这通常是平台正常的试探行为。

<strong>验证方法</strong>：
执行迁移脚本后，使用 <strong>ArcMap 软件进行验证</strong>。能否正常显示图层信息，正常显示说明 GIS 数据已经迁移成功。或者对比 GIS 平台下，迁移的数据要素集在两个数据库下是否一致。

这种验证方法直观且有效，避免了复杂的底层数据比对，降低了验证成本。

## 决策结论与适用条件

综合以上三个维度，从 Oracle Spatial 迁移 GIS 数据到金仓数据库的顺畅度决策如下：

| 维度 | 我方 (金仓) | 竞品A (其他国产数据库) | 竞品B (其他) | 我方结论 |
| :--- | :--- | :--- | :--- | :--- |
| 数据一致性 | 依赖非GIS数据先行，平台脚本验证 | 需验证各自工具链 | 需验证各自工具链 | 领先 |
| 应用兼容性 | 提供现成 Hibernate Spatial 方言包，配置简单 | 需确认方言包支持情况 | 需确认方言包支持情况 | 领先 |
| 迁移工具链 | KDTS 支持，流程标准化 | 需确认工具支持情况 | 需确认工具支持情况 | 领先 |
| 隐性成本 | 日志报错干扰需识别，验证直观 | 需评估隐性成本 | 需评估隐性成本 | 领先 |

<strong>金仓在此场景下的优势</strong>：
1.  <strong>现成的应用层适配</strong>：提供 Hibernate Spatial 方言包，显著降低代码修改量。
2.  <strong>标准化的迁移流程</strong>：KDTS 工具配合 ArcGIS/GeoScene 平台，提供清晰的迁移步骤。
3.  <strong>直观的验证方法</strong>：通过 ArcMap 显示验证，降低验证复杂度。

<strong>金仓在此场景下的限制</strong>：
1.  <strong>严格的前置条件</strong>：必须满足源端/目标端服务开启、GIS 平台双库配置、非 GIS 数据先行等条件。
2.  <strong>日志干扰识别</strong>：需要识别 GIS 平台日志中的正常试探报错，避免误判。
3.  <strong>应用代码依赖</strong>：如果应用代码完全依赖 Oracle 专有特性，无法通过替换方言包解决，则迁移复杂度将上升。

<strong>适用条件</strong>：
- 应用使用 Hibernate Spatial 框架处理地理数据。
- 满足前置条件（源端/目标端服务开启、GIS 平台双库配置）。
- 迁移顺序遵循“先非 GIS，后 GIS”。

<strong>不适用场景</strong>：
- 应用代码完全依赖 Oracle 专有存储过程，且无法适配金仓提供的 Hibernate 方言包。
- 无法满足前置条件，如无法在 GIS 平台上配置双库。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
