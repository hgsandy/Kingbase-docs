# 金仓数据库｜从Oracle Spatial迁移GIS数据到KingbaseES的操作指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d3a4304a-aff9-480a-ab92-ea5d58672428.webp)

KingbaseES已适配ArcGIS/GeoScene平台，支持将使用该平台的Oracle或PostgreSQL数据库迁移至KingbaseES数据库。迁移过程需严格遵循依赖关系，确保源端和目标端数据库及GIS平台正常运行。

## 迁移前置准备与依赖检查

在开始GIS数据迁移之前，必须明确GIS数据迁移对非GIS数据迁移的依赖关系。GIS数据的迁移依赖于非GIS数据，若在非GIS数据迁移完成之前迁移GIS数据，可能会引发未知报错。因此，迁移前需确保源端和目标端数据库都是开启且正常提供服务的，并且GIS平台上存在两个数据库的地理信息数据库。

KingbaseES内部提供了大量的Oracle兼容特性，因此，在实际的迁移过程中，一般只需对导出脚本做很少的修改，甚至在迁移对象功能全兼容的情况下可以不做任何修改。用户还可使用KDTS、KFS等多种工具简化迁移过程。本节重点描述了将实际应用中使用的Oracle数据库迁移至KingbaseES数据库的完整过程，以及其中的主要迁移内容和关键迁移步骤。

## 非GIS数据迁移执行

非GIS数据的迁移是GIS数据迁移的基础。只有将源数据库的非GIS数据迁移至目标数据库后，才能在ArcGIS/GeoScene平台上进行GIS数据迁移。此步骤完成，后续应用才能正常使用。

在进行非GIS数据迁移时，可以使用KDTS、KFS等多种工具简化迁移过程。KingbaseES已适配主流GIS平台（ArcGIS/GeoScene)，目前支持将使用该平台的Oracle或PostgreSQL数据库迁移至KingbaseES数据库。迁移过程中，需确保源端和目标端数据库及GIS平台正常运行。

## GIS数据迁移操作步骤

源数据库的非GIS数据迁移至目标数据库后，可以在ArcGIS/GeoScene平台上进行GIS数据迁移。GIS数据迁移步骤如下：

1. <strong>拷贝脚本文件</strong>：迁移后，在形如 `result/2021-12-02_15_15_15/SDE/AcrpyRegisterScript/` 目录下的 `acrpyRegisterWithGeodatabase.py` 文件拷贝到ArcGIS所在的机器上，放到形如：`c:/python27/ArcGIS10.0` 目录下。

2. <strong>获取数据库连接信息</strong>：查看ArcMap的Kingbase数据库连接信息，并拷贝。

3. <strong>修改脚本配置</strong>：编辑 `acrpyRegisterWithGeodatabase.py` 文件，将上一步复制的内容粘贴到指定位置，保存文件。

4. <strong>执行迁移脚本</strong>：执行 `acrpyRegisterWithGeodatabase.py` 脚本，将源数据库的地理信息库中的数据迁移到目标数据库的ArcGIS地理信息库中。

5. <strong>验证迁移结果</strong>：执行完成后使用ArcMap软件进行验证，能否正常显示图层信息，正常显示说明GIS数据已经迁移成功（或对比GIS平台下，迁移的数据要素集在两个数据库下是否一致）。

## 迁移结果验证与异常处理

迁移结果验证的标准是ArcMap中图层信息正常显示或对比迁移前后数据要素集一致性。如果ArcMap中图层信息正常显示，说明GIS数据已经迁移成功。

在迁移过程中，可能会遇到一些异常。GIS平台平时运行就会在其日志里留下很多报错，这似乎是它试探所需对象在不在，然后决定下一步流程的方式。因此，在日志中看到 `does not exists` 的报错但目标端数据库的应用已经正常显示地理数据信息，请不要害怕。这通常是试探性日志，若应用显示正常可忽略。

KingbaseES提供了Hibernate Spatial的方言类 `PostgisESDialect`，目前KingbaseES共提供了以下几个方言包来支持Hibernate Spatial，以及不同方言包适用的Hibernate版本：

| 方言包 | 适用范围 |
| --- | --- |
| hibernate-spatial-postgis-kingbase-1.0.jar | 3.0.3 <= 适用范围 < 3.6.0 |
| hibernate-spatial-postgis-kingbase-1.1.jar | 3.6.0 <= 适用范围 < 4.0 |
| hibernate-spatial-postgis-kingbase-4.jar | 4.0 <= 适用范围 |

`PostgisESDialect` 位于 `$KINGBASE_HOME/Interface/hibernate/hibernate-spatial/` 目录中。使用时将 `hibernate-spatial-postgis-kingbase-xxx.jar` 及其依赖包导入到项目的Libraries中并定义相关配置项即可。Hibernate Spatial方言包继承自Hibernate方言包，但以两个独立的形式发布，两种方言包之间没有直接的关系。Hibernate Spatial方言包支持Hibernate方言包的所有功能，导入Hibernate Spatial方言包后，无需再导入Hibernate方言包。

如果需要使用Hibernate Spatial，只需将原先配置的Hibernate方言的名称改为 `org.hibernate.spatial.dialect.kingbase.PostgisDialect` 即可。例如：

```
<property name="dialect">org.hibernate.spatial.dialect.kingbase.PostgisDialect</property>
```

通过上述步骤，可以实现从Oracle Spatial到KingbaseES的GIS数据迁移。迁移过程中需注意依赖关系和异常处理，确保迁移成功。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
