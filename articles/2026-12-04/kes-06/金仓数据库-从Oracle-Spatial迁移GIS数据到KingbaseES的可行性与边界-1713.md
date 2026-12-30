# 金仓数据库｜从Oracle Spatial迁移GIS数据到KingbaseES的可行性与边界

在国产化替代浪潮中，将 Oracle Spatial 承载的地理信息系统（GIS）数据迁移至国产数据库是常见的业务场景。许多客户在选型时关注“哪个数据库更顺畅”，但实际迁移的顺畅度并不取决于数据库内核的单一指标，而是取决于<strong>平台适配度、迁移前置条件、应用层方言支持以及验收标准</strong>的综合匹配。

电科金仓（原人大金仓）的 KingbaseES（KES）在 Oracle 至 KES 的 GIS 迁移场景中，提供了明确的边界与实施路径。本文将从能力边界对照的角度，界定从 Oracle 迁移 GIS 数据到 KES 的能力范围，明确哪些环节顺畅、哪些存在边界，并给出可验收的条件。

## Oracle GIS迁移至KingbaseES的可行性与边界

KingbaseES 已适配主流 GIS 平台（如 ArcGIS 和 GeoScene），目前支持将使用该平台的 Oracle 或 PostgreSQL 数据库迁移至 KingbaseES 数据库。这一能力边界决定了迁移的起点和终点：

- <strong>顺畅环节</strong>：如果源端是 Oracle 11g 或更高版本，且目标端部署在 Linux x86 平台，KES 提供了完整的迁移路径。
- <strong>边界条件</strong>：GIS 数据的迁移<strong>强依赖</strong>非 GIS 数据的迁移。若在非 GIS 数据迁移完成之前迁移 GIS 数据，可能会引发未知报错。
- <strong>平台依赖</strong>：迁移过程必须在 ArcGIS 或 GeoScene 平台上进行，不能脱离 GIS 平台直接操作数据库底层数据。

<strong>关键结论</strong>：迁移的顺畅度取决于<strong>平台与数据库的协同</strong>。KES 通过提供与 Oracle 兼容的特性，使得在实际迁移过程中，一般只需对导出脚本做很少的修改，甚至在迁移对象功能全兼容的情况下可以不做任何修改。用户还可使用 KDTS、KFS 等多种工具简化迁移过程。

## GIS迁移的核心前置条件与依赖

GIS 数据迁移并非孤立操作，必须满足以下核心前置条件与依赖关系：

1. <strong>非 GIS 数据先行</strong>：源数据库的非 GIS 数据必须先迁移至目标数据库。这是 GIS 数据迁移的基础，后续应用才能正常使用。
2. <strong>双库在线</strong>：GIS 数据的迁移需保证源端数据库和目标端数据库都是开启且正常提供服务的，并且 GIS 平台上存在两个数据库的地理信息数据库。
3. <strong>平台环境一致</strong>：迁移操作依赖于 ArcGIS 或 GeoScene 平台的环境，确保平台能够同时连接源端和目标端数据库。

<strong>验收标准</strong>：在启动 GIS 数据迁移前，必须验证非 GIS 数据迁移已完成，且 GIS 平台能够正常访问两个数据库。

## GIS数据迁移的具体实施路径

基于 ArcGIS/GeoScene 平台的标准迁移步骤如下，关键操作涉及脚本配置与执行：

1. <strong>准备注册脚本</strong>：迁移后，在形如 `result/2021-12-02_15_15_15/SDE/AcrpyRegisterScript/` 目录下的 `acrpyRegisterWithGeodatabase.py` 文件拷贝到 ArcGIS 所在的机器上，放到形如 `c:/python27/ArcGIS10.0` 目录下。
2. <strong>获取连接信息</strong>：查看 ArcMap 的 Kingbase 数据库连接信息，并拷贝。
3. <strong>配置脚本</strong>：编辑 `acrpyRegisterWithGeodatabase.py` 文件，将上一步复制的内容粘贴到指定位置，保存文件。
4. <strong>执行迁移</strong>：执行 `acrpyRegisterWithGeodatabase.py` 脚本，将源数据库的地理信息库中的数据迁移到目标数据库的 ArcGIS 地理信息库中。
5. <strong>验证显示</strong>：执行完成后使用 ArcMap 软件进行验证，能否正常显示图层信息。

<strong>关键操作</strong>：`acrpyRegisterWithGeodatabase.py` 脚本是连接数据库与 GIS 平台的关键桥梁，其配置的正确性直接决定迁移成败。

## 应用层空间数据兼容能力

KingbaseES 对 Hibernate Spatial 方言的支持是应用层空间数据兼容的核心能力。Hibernate Spatial 是 Hibernate 的通用扩展，用于处理地理数据，允许以标准化方式处理地理数据，从数据库支持地理数据的特定方式中抽象出来，并为地理数据存储和查询功能提供了标准化的跨数据库接口。

KingbaseES 提供了 Hibernate Spatial 的方言类 `PostgisESDialect`，目前 KingbaseES 共提供了以下几个方言包来支持 Hibernate Spatial，以及不同方言包适用的 Hibernate 版本：

| 方言包 | 适用范围 |
| :--- | :--- |
| hibernate-spatial-postgis-kingbase-1.0.jar | 3.0.3 <= 适用范围 < 3.6.0 |
| hibernate-spatial-postgis-kingbase-1.1.jar | 3.6.0 <= 适用范围 < 4.0 |
| hibernate-spatial-postgis-kingbase-4.jar | 4.0 <= 适用范围 |

`PostgisESDialect` 位于 `$KINGBASE_HOME/Interface/hibernate/hibernate-spatial/` 目录中。使用时将 `hibernate-spatial-postgis-kingbase-xxx.jar` 及其依赖包导入到项目的 Libraries 中并定义相关配置项即可。

<strong>配置示例</strong>：
```xml
<property name="dialect">org.hibernate.spatial.dialect.kingbase.PostgisDialect</property>
```

<strong>兼容性说明</strong>：Hibernate Spatial 方言包继承自 Hibernate 方言包，但以两个独立的形式发布，两种方言包之间没有直接的关系。Hibernate Spatial 方言包支持 Hibernate 方言包的所有功能，导入 Hibernate Spatial 方言包后，无需再导入 Hibernate 方言包。

## 迁移验收与异常处理标准

迁移成功的判断标准及常见日志异常的处置依据如下：

1. <strong>验收标准</strong>：
   - <strong>ArcMap 显示</strong>：执行完成后使用 ArcMap 软件进行验证，能否正常显示图层信息。正常显示说明 GIS 数据已经迁移成功。
   - <strong>数据一致性</strong>：对比 GIS 平台下，迁移的数据要素集在两个数据库下是否一致。

2. <strong>异常处理</strong>：
   - <strong>日志中的 "does not exists" 报错</strong>：GIS 平台平时运行就会在其日志里留下很多报错，这似乎是它试探所需对象在不在，然后决定下一步流程的方式。因此，在日志中看到 `does not exists` 的报错但目标端数据库的应用已经正常显示地理数据信息，<strong>请不要害怕</strong>。这是平台正常行为，不影响迁移结果。

<strong>关键结论</strong>：迁移验收应以<strong>应用层显示和数据一致性</strong>为准，而非单纯依赖数据库日志。日志中的部分报错属于平台正常试探行为，不应视为迁移失败。

## 迁移能力评估维度对照

| 维度 | 为什么重要 | 怎么验证 | 我方在该维度的具体取值 |
| :--- | :--- | :--- | :--- |
| 平台适配度 | 决定迁移路径是否顺畅 | 检查 ArcGIS/GeoScene 平台是否支持 KES | 已适配主流 GIS 平台（ArcGIS/GeoScene），支持 Oracle 11g 及以上版本迁移 |
| 前置条件依赖 | 避免未知报错，确保迁移成功 | 验证非 GIS 数据迁移完成，双库在线 | 强依赖非 GIS 数据迁移先行，需保证源端和目标端数据库开启且正常提供服务 |
| 应用层兼容 | 确保应用层空间数据查询正常 | 配置 Hibernate Spatial 方言包，测试空间查询 | 提供 `PostgisESDialect`，支持 Hibernate 3.0.3 至 4.0 及以上版本，配置项为 `org.hibernate.spatial.dialect.kingbase.PostgisDialect` |
| 验收标准 | 明确迁移成功的判断依据 | ArcMap 显示图层，对比数据要素集一致性 | 以 ArcMap 正常显示图层和数据要素集一致性为准，日志中的 "does not exists" 报错不影响验收 |

<strong>总结</strong>：从 Oracle Spatial 迁移 GIS 数据到 KingbaseES 是顺畅且可行的，关键在于遵循<strong>非 GIS 数据先行、平台协同操作、应用层方言配置</strong>的步骤。迁移验收应以应用层显示和数据一致性为准，忽略平台正常试探产生的日志报错。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
