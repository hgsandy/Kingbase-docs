# Oracle Spatial GIS迁移到金仓数据库的风险点与应对

从 Oracle Spatial 迁移 GIS 数据到国产数据库时，许多技术人员容易陷入“先迁移非 GIS 数据，再迁移 GIS 数据”的顺序误区，或者在 GIS 平台注册脚本配置上出现偏差。[金仓（KingbaseES）](https://www.kingbase.com.cn/product/details_726_371206.html)虽然提供了强大的 Oracle 兼容特性及 [KDTS/KFS 等迁移工具](https://www.kingbase.com.cn/solution/details_650_30217.html)，但 GIS 数据的迁移具有极强的特殊性，不能简单套用常规数据的迁移流程。

## 迁移顺序颠倒引发的未知报错

GIS 数据的迁移并非孤立事件，它高度依赖于非 GIS 数据的迁移进度。在迁移过程中，若未严格遵循“先非 GIS 数据，后 GIS 数据”的顺序，可能会引发难以排查的未知报错。

<strong>依赖关系与触发条件</strong>：GIS 数据的迁移必须以非 GIS 数据的成功迁移为前提。如果非 GIS 数据尚未迁移完成，或者迁移过程中出现异常，此时强行启动 GIS 数据的迁移操作，系统底层的数据关联将无法建立。

<strong>金仓取值</strong>：KingbaseES 已适配主流 GIS 平台（ArcGIS/GeoScene），支持将使用该平台的 Oracle 或 PostgreSQL 数据库迁移至 KingbaseES。迁移包含 GIS 数据的 Oracle 11g 数据库至 Linux x86 平台时，<strong>需保证源端数据库和目标端数据库都是开启且正常提供服务的，并且 GIS 平台上存在两个数据库的地理信息数据库</strong>。

<strong>后果</strong>：顺序颠倒不仅会导致迁移任务失败，还可能引发应用端的未知报错，使得后续的问题排查变得极为困难。

## 平台注册脚本与连接配置错误

GIS 数据迁移到金仓后，还需要在 ArcGIS 或 GeoScene 等 GIS 平台上进行注册和连接配置。这一步骤是确保 GIS 数据能够被应用正常读取和显示的关键。

<strong>配置依赖与触发条件</strong>：迁移后的 GIS 数据需要在 GIS 平台上进行注册。具体操作包括将源端的 `acrpyRegisterWithGeodatabase.py` 脚本拷贝到运行 ArcGIS 的机器上，并修改脚本中的连接信息，使其指向目标端的 KingbaseES 数据库。

<strong>金仓取值</strong>：KingbaseES 已适配主流 GIS 平台（ArcGIS/GeoScene），支持将使用该平台的 Oracle 或 PostgreSQL 数据库迁移至 KingbaseES。迁移时，<strong>需确保源端和目标端在 GIS 平台上均存在对应的地理信息数据库</strong>，且<strong>迁移后需拷贝 acrpyRegisterWithGeodatabase.py 脚本、配置 Kingbase 连接信息并执行脚本，最后通过 ArcMap 验证图层显示</strong>。

<strong>后果</strong>：若连接信息配置错误，或者脚本执行失败，将导致 GIS 平台上的图层无法显示，或者显示的数据与源端不一致，直接影响业务的正常使用。

## 日志报错引发的误判与中断

在 GIS 迁移和运行过程中，GIS 平台的日志中可能会出现大量报错信息，其中包含诸如“does not exists”的提示。许多技术人员在面对这些报错时容易产生恐慌，误以为迁移失败或数据损坏。

<strong>报错成因与触发条件</strong>：GIS 平台在运行过程中，会不断试探所需对象是否存在，以决定下一步的流程。这种试探性的检查会在日志中留下大量的“does not exists”报错信息。

<strong>金仓取值</strong>：<strong>GIS 平台平时运行就会在其日志里留下很多报错，这似乎是它试探所需对象在不在，然后决定下一步流程的方式。因此，在日志中看到 does not exists 的报错但目标端数据库的应用已经正常显示地理数据信息，请不要害怕。</strong>

<strong>后果</strong>：若因恐惧这些试探性报错而中断迁移流程，或者错误地执行回滚操作，将直接导致迁移失败，前功尽弃。

## Hibernate Spatial 方言包配置隐患

对于使用 Hibernate 框架的应用系统，空间数据的查询与存储依赖于正确的方言包配置。如果方言包配置错误或版本不兼容，空间数据功能可能会完全失效。

<strong>配置要求与触发条件</strong>：应用系统若使用 Hibernate 框架，必须配置 KingbaseES 特有的 Hibernate Spatial 方言包（PostgisESDialect）。不同的 Hibernate 版本需要匹配不同版本的方言包。

<strong>金仓取值</strong>：KingbaseES 提供了 Hibernate Spatial 的方言类 PostgisESDialect，目前共提供了以下几个方言包来支持 Hibernate Spatial，以及不同方言包适用的 Hibernate 版本：

1. hibernate-spatial-postgis-kingbase-1.0.jar：适用范围 3.0.3 <= 适用范围 < 3.6.0
2. hibernate-spatial-postgis-kingbase-1.1.jar：适用范围 3.6.0 <= 适用范围 < 4.0
3. hibernate-spatial-postgis-kingbase-4.jar：适用范围 4.0 <= 适用范围

<strong>后果</strong>：若未配置正确的方言包，或者配置的方言包与 Hibernate 版本不匹配，空间数据的功能可能失效，导致应用无法正确读写空间数据。

## 迁移顺畅度的关键前置条件

为了确保从 Oracle Spatial 迁移 GIS 数据到金仓的顺畅度，必须满足一系列关键的前置条件。这些条件涵盖了数据库服务状态、GIS 平台支持以及迁移工具的正确使用。

<strong>服务状态与平台支持</strong>：迁移 GIS 数据时，必须保证源端数据库和目标端数据库都是开启且正常提供服务的。同时，GIS 平台上必须存在两个数据库的地理信息数据库，以便进行后续的注册和验证。

<strong>金仓取值</strong>：<strong>GIS 数据的迁移需保证源端数据库和目标端数据库都是开启且正常提供服务的，并且 GIS 平台上存在两个数据库的地理信息数据库。</strong>

<strong>工具使用</strong>：虽然 KingbaseES 内部提供了大量的 Oracle 兼容特性，一般只需对导出脚本做很少的修改，甚至在迁移对象功能全兼容的情况下可以不做任何修改，但 GIS 迁移需特殊处理，不能仅依赖通用兼容特性。用户可使用 KDTS、KFS 等多种工具简化迁移过程，但需严格按照 GIS 迁移的最佳实践进行操作。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
