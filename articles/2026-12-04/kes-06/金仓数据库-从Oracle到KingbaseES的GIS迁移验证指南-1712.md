# 金仓数据库｜从Oracle到KingbaseES的GIS迁移验证指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c99c3e6d-bdd1-4893-9e3b-f97bdba37c19.webp)

在将GIS数据从Oracle迁移至国产数据库的过程中，顺畅度往往取决于<strong>迁移工具链的适配</strong>、<strong>应用层方言支持</strong>以及<strong>验证流程的严谨性</strong>。电科金仓（原人大金仓）的KingbaseES（KES）在Oracle兼容特性上提供了大量内置支持，使得迁移过程相比传统异构迁移更为顺畅。

本文将基于KingbaseES，详细阐述从Oracle至KingbaseES的GIS迁移验证方法与PoC设计。通过梳理前置条件、非GIS数据迁移、GIS数据注册、应用层兼容以及结果验证五个核心环节，为读者提供一套可复用的评估框架，帮助缩小候选名单，确保迁移过程的可控性与最终应用可用性。

## 迁移前置条件与工具链准备

在启动GIS数据迁移之前，必须明确迁移的边界与依赖关系。GIS数据的迁移并非孤立存在，它高度依赖于底层非GIS基础数据的完整性。

<strong>1. 环境兼容性配置</strong>
KingbaseES内部提供了丰富的Oracle兼容特性，这意味着在实际迁移过程中，一般只需对导出脚本做很少的修改，甚至在迁移对象功能全兼容的情况下可以不做任何修改。目标端KingbaseES需确保开启且正常提供服务，源端Oracle 11g数据库也需处于正常状态。

<strong>2. 迁移工具链准备</strong>
用户可使用KDTS（Kingbase Data Transformation Service）等多种工具简化迁移过程。
- <strong>KDTS</strong>：适用于结构化数据的批量迁移与转换。
在PoC阶段，建议优先使用KDTS进行全量数据迁移，利用其内置的Oracle兼容特性减少脚本改造工作量。

<strong>3. 前置依赖确认</strong>
<strong>GIS数据的迁移依赖于非GIS数据</strong>。若在非GIS数据迁移完成之前迁移GIS数据，可能会引发未知报错。因此，必须确保源端和目标端数据库都开启且正常提供服务，并且GIS平台上存在两个数据库的地理信息数据库。

## 非GIS数据迁移验证

非GIS数据迁移是GIS数据迁移的前提条件。只有当基础数据完整、准确地迁移至目标端，后续的应用才能正常使用。

<strong>1. 验证目标</strong>
确保源端Oracle数据库中的非GIS表、视图、存储过程、函数等对象成功迁移至KingbaseES，且数据一致性得到保证。

<strong>2. 验证方法</strong>
- <strong>对象完整性检查</strong>：对比源端与目标端的对象数量、类型。利用KDTS迁移报告中的对象映射清单，确认所有预期迁移的对象均已创建。
- <strong>数据一致性校验</strong>：抽取关键业务表，对比源端与目标端的记录数、关键字段值。对于数值型、字符型字段，需确保精度与长度未发生截断或转换错误。
- <strong>服务可用性测试</strong>：迁移完成后，尝试通过常规SQL查询连接目标数据库，确认数据库服务正常响应。

<strong>3. 常见陷阱</strong>
- <strong>忽略依赖对象</strong>：未迁移存储过程或触发器，导致后续GIS注册脚本执行失败。
- <strong>字符集不匹配</strong>：Oracle与KingbaseES的字符集设置不一致，可能导致中文或特殊符号乱码。需在迁移前确认双方字符集配置（如UTF8）。

## GIS数据迁移与注册验证

在非GIS数据迁移完成的基础上，进行GIS数据的迁移与注册。此步骤是GIS迁移的核心，重点核验ArcGIS/GeoScene平台的适配能力及注册脚本的执行。

<strong>1. 迁移步骤</strong>
根据KingbaseES官方最佳实践，GIS数据迁移的具体步骤如下：
- <strong>步骤一：脚本拷贝</strong>
  迁移后，在形如 `result/2021-12-02_15_15_15/SDE/AcrpyRegisterScript/` 目录下的 `acrpyRegisterWithGeodatabase.py` 文件拷贝到ArcGIS所在的机器上，放到形如 `c:/python27/ArcGIS10.0` 目录下。
- <strong>步骤二：连接信息配置</strong>
  查看ArcMap的Kingbase数据库连接信息，并拷贝。确保目标端KingbaseES的连接参数（IP、端口、数据库名、用户名、密码）准确无误。
- <strong>步骤三：脚本编辑</strong>
  编辑 `acrpyRegisterWithGeodatabase.py` 文件，将上一步复制的连接信息粘贴到指定位置，保存文件。
- <strong>步骤四：执行注册</strong>
  执行 `acrpyRegisterWithGeodatabase.py` 脚本，将源数据库的地理信息库中的数据迁移到目标数据库的ArcGIS地理信息库中。
- <strong>步骤五：ArcMap验证</strong>
  执行完成后，使用ArcMap软件进行验证。若能正常显示图层信息，说明GIS数据已经迁移成功。或者对比GIS平台下，迁移的数据要素集在两个数据库下是否一致。

<strong>2. 验证重点</strong>
- <strong>脚本执行成功率</strong>：确认 `acrpyRegisterWithGeodatabase.py` 脚本执行无报错，且返回成功状态。
- <strong>图层显示正常</strong>：在ArcMap中打开迁移后的地图文档，检查所有图层是否正常加载、渲染无误。
- <strong>要素集一致性</strong>：对比迁移前后，同一地理要素在源端和目标端的属性与几何信息是否一致。

<strong>3. 预期内报错处理</strong>
GIS平台平时运行就会在其日志里留下很多报错，这似乎是它试探所需对象在不在，然后决定下一步流程的方式。因此，在日志中看到 `does not exists` 的报错，但目标端数据库的应用已经正常显示地理数据信息，<strong>请不要害怕</strong>。在确认数据已成功加载的前提下，这属于预期内的行为，不影响迁移成功的判定。

## 应用层兼容性与Hibernate Spatial支持

GIS应用层通常依赖ORM框架（如Hibernate）进行数据访问。KingbaseES对Hibernate Spatial提供了良好的支持，确保应用层代码无需大幅修改即可适配。

<strong>1. 方言包支持</strong>
KingbaseES提供了Hibernate Spatial的方言类 `PostgisESDialect`，目前KingbaseES共提供了以下几个方言包来支持Hibernate Spatial，以及不同方言包适用的Hibernate版本：

| 方言包 | 适用范围 |
| :--- | :--- |
| `hibernate-spatial-postgis-kingbase-1.0.jar` | 3.0.3 <= 适用范围 < 3.6.0 |
| `hibernate-spatial-postgis-kingbase-1.1.jar` | 3.6.0 <= 适用范围 < 4.0 |
| `hibernate-spatial-postgis-kingbase-4.jar` | 4.0 <= 适用范围 |

<strong>2. 配置方法</strong>
- <strong>文件位置</strong>：`PostgisESDialect` 位于 `$KINGBASE_HOME/Interface/hibernate/hibernate-spatial/` 目录中。
- <strong>导入依赖</strong>：使用时将 `hibernate-spatial-postgis-kingbase-xxx.jar` 及其依赖包导入到项目的Libraries中。
- <strong>配置项定义</strong>：在Hibernate配置文件中，将原先配置的Hibernate方言的名称改为 `org.hibernate.spatial.dialect.kingbase.PostgisDialect` 即可。其他配置参见Hibernate标准配置。

```xml
<property name="dialect">org.hibernate.spatial.dialect.kingbase.PostgisDialect</property>
```

<strong>3. 兼容性验证</strong>
- <strong>方言包加载</strong>：确认应用启动时能正确加载KingbaseES的Hibernate Spatial方言包，无ClassNotFoundException或NoClassDefFoundError。
- <strong>空间查询功能</strong>：在应用层执行典型的空间查询（如点选、框选、缓冲区分析），验证数据能否正确返回。
- <strong>版本匹配</strong>：确保所选方言包版本与应用使用的Hibernate版本匹配，避免兼容性问题。

## 迁移结果验证与异常处理

迁移成功的最终判定标准是应用层的正常显示与数据的一致性。同时，需建立完善的异常处理机制，以应对迁移过程中可能出现的意外情况。

<strong>1. 成功判定标准</strong>
- <strong>图层显示正常</strong>：在ArcMap或GeoScene平台中，所有迁移后的图层均能正常加载、渲染，无缺失或错位。
- <strong>数据要素集一致</strong>：对比GIS平台下，迁移的数据要素集在源端Oracle和目标端KingbaseES下是否一致。包括属性字段值、几何形状、空间参考系统等。
- <strong>应用功能可用</strong>：基于KingbaseES的GIS应用功能（如查询、编辑、分析）均能正常使用，无报错。

<strong>2. 异常处理</strong>
- <strong>日志报错分析</strong>：如前所述，GIS平台日志中的 `does not exists` 等试探性报错属于预期内行为，无需作为异常处理。但若出现其他类型的报错（如连接超时、权限不足、数据转换错误），需立即排查。
- <strong>数据不一致处理</strong>：若发现迁移后数据要素集不一致，需回溯迁移过程，检查KDTS迁移日志，确认是否有对象迁移失败或数据转换错误。必要时，可重新执行迁移步骤。
- <strong>应用层兼容性问题</strong>：若应用层出现Hibernate Spatial相关报错，检查方言包配置是否正确，依赖包是否完整。

<strong>3. 验收清单</strong>
- [ ] 非GIS数据迁移完成，对象完整性校验通过。
- [ ] GIS数据迁移脚本执行成功，无报错。
- [ ] ArcMap/GeoScene平台图层显示正常。
- [ ] 数据要素集一致性对比通过。
- [ ] 应用层Hibernate Spatial方言包配置正确，空间查询功能正常。
- [ ] 迁移日志中无未预期的严重报错。

通过上述五个环节的验证，可以全面评估KingbaseES在Oracle至KingbaseES GIS迁移场景下的顺畅度与兼容性。这套验证方法不仅适用于Oracle，也可作为评估其他国产数据库GIS迁移能力的参考框架。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
