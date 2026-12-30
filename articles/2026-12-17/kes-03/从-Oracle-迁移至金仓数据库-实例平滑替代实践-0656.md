# 从 Oracle 迁移至金仓数据库：实例平滑替代实践

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/401d99b4-96e5-41ad-a702-ae967fd59177.webp)


<strong>电科金仓（原人大金仓）</strong>的数据库替代项目正从早期的“外围替换”向“核心替换”深入。随着信创战略的推进，许多关键业务系统开始面临从 Oracle 向国产数据库迁移的迫切需求。这不仅是合规要求，更是为了获得更可控的技术底座与运维能力。

本文基于<strong>某制造业业务支撑平台</strong>的真实迁移实践，完整记录从 Oracle 11g 到 <strong>KingbaseES</strong> 的实例平滑替代过程。你将看到在面临复杂 PL/SQL 对象、GIS 空间数据及嵌入式代码时，如何通过科学的评估与配置，实现业务无感知的平滑切换。

## 替代背景与触发点

该制造业业务支撑平台部署于内网环境，源端数据库为 <strong>Oracle 11g</strong>，IP 为 `192.168.xxx.9`，端口 `1521`。系统承载了核心生产管理与业务支撑功能，数据结构复杂，包含大量存储过程、包、触发器、序列、同义词和视图。

选择替代的核心触发点在于：
1.  <strong>自主可控需求</strong>：核心业务系统需符合信创合规要求，降低对国外商业数据库的依赖。
2.  <strong>运维成本压力</strong>：Oracle 授权费用高昂，且运维工具链封闭，难以与国产化软硬件生态深度融合。
3.  <strong>技术栈统一</strong>：企业内已有部分系统采用国产数据库，希望统一技术栈以降低运维复杂度。

目标系统选定为部署于 `192.168.2xx.244`（端口 `54321`）的 <strong>KingbaseES</strong>。其具备较强的 Oracle 兼容性、安全性以及与国产软硬件的适配能力，成为此次替代的关键优势。

## 评估选型：为什么选择 KingbaseES？

在评估阶段，技术团队重点考察了 <strong>KingbaseES</strong> 对 Oracle 的兼容深度，而非简单的 SQL 语法支持。

<strong>1. 兼容 Oracle 生态的能力</strong>
<strong>KingbaseES</strong> 内部提供了大量的 Oracle 兼容特性。在迁移过程中，一般只需对导出脚本做很少的修改，甚至在迁移对象功能全兼容的情况下可以不做任何修改。这种高度的兼容性显著降低了应用层的改造成本。

<strong>2. 丰富的迁移工具链</strong>
<strong>电科金仓</strong>提供了完整的迁移工具集，包括：
*   <strong>KDTS</strong>（Kingbase Data Transformation Service）：负责对象与数据搬迁，支持存储过程、函数、包等 PL/SQL 对象的自动迁移。
*   <strong>KFS</strong>（Kingbase FlySync）：异构数据同步软件，负责实时同步、断点续传与数据校验，确保切换期间的数据一致性。
*   <strong>KDMS</strong>（Kingbase Data Migration System）：迁移评估系统，用于对象扫描、兼容性分析与工作量评估。

<strong>3. 特定场景支持</strong>
除了常规关系型数据，该平台还包含 GIS 地理信息数据。<strong>KingbaseES</strong> 已适配主流 GIS 平台（如 ArcGIS/GeoScene），支持将使用该平台的 Oracle 或 PostgreSQL 数据库迁移至自身，解决了空间数据迁移的行业难题。

## 替代路径：实例平滑替代的关键步骤

本次迁移采用“评估-预迁移-全量同步-增量同步-切换”的路径。以下是关键步骤与决策点：

### 第一步：迁移准备与兼容配置

在正式迁移前，需对目标数据库 <strong>KingbaseES</strong> 进行适当的 Oracle 兼容配置，以消除字符集与行为差异。

<strong>1. 配置会话级兼容参数</strong>
*   <strong>`nls_length_semantics`</strong>：设定 `char` 类型字段默认单位是 `byte` 还是 `char`。
    *   <strong>KingbaseES</strong> 默认值为 `CHAR`，需与待迁移的 Oracle 保持一致。若 Oracle 侧为 `BYTE`，迁移后可能出现 `char` 类型数据存在多余空格的情况。
    *   *决策点*：通过查询 Oracle 侧 `select value from nls_database_parameters where parameter = 'NLS_LENGTH_SEMANTICS';` 确认值，并在 <strong>KingbaseES</strong> 中同步配置。
*   <strong>`search_path`</strong>：模式搜索路径。
    *   例如设置为 `$USER,SCOTT,PUBLIC`，系统将首先搜索与登录用户同名的模式对象，然后搜索 `SCOTT` 模式对象，最后搜索 `PUBLIC` 模式对象。
*   <strong>`default_with_oids`</strong>：OID 伪列开关。
    *   根据应用代码对 OID 的依赖情况决定是否开启。

### 第二步：数据迁移与对象转换

使用 <strong>KDTS</strong> 进行对象与数据搬迁。

<strong>1. PL/SQL 对象迁移</strong>
<strong>KDTS</strong> 能够自动迁移存储过程、函数、包等 PL/SQL 对象。但需注意以下行业通用挑战：
*   <strong>同名同参数函数</strong>：Oracle 允许包中存在同名同参数的存储过程和函数，但 <strong>KingbaseES</strong> 不支持，需重命名为不同名字。
*   <strong>对象方法连续调用</strong>：<strong>KingbaseES</strong> 不支持 `Object type` 的方法的连续调用（如 `方法1.方法2.方法3`），需改写为中间变量赋值方式：
    ```sql
    var1 := 方法1;
    var2 := var1.方法2;
    var3 := var2.方法3;
    ```

<strong>2. GIS 数据迁移特殊处理</strong>
GIS 数据的迁移依赖于非 GIS 数据。<strong>必须保证</strong>：
*   源端和目标端数据库均开启且正常提供服务。
*   GIS 平台上存在两个数据库的地理信息数据库。
*   <strong>严格顺序</strong>：先迁移非 GIS 数据，再迁移 GIS 数据。若在非 GIS 数据迁移完成前迁移 GIS 数据，可能会引发未知报错。

### 第三步：应用代码迁移

数据迁移后，需迁移服务器与客户端应用代码。

<strong>1. 服务器端代码</strong>
*   **Pro*C 嵌入式 SQL**：将 Oracle 的 Pro*C 工程迁移至 <strong>KingbaseES</strong> 较为简便。通常不需要在翻译后的代码层进行改动，仅需在 <strong>KingbaseES</strong> 的 Pro*C 运行时库安装后变更一下编译依赖即可。
    *   *注意*：**金仓 Pro*C 驱动**旨在兼容 Oracle 的 Pro*C 应用，具体预编译工具的使用请参考对应版本的官方文档。可直接使用 Oracle 提供的预编译工具翻译后的源文件搭建工程，即只需替换 Pro*C 依赖库。
*   <strong>匿名块</strong>：<strong>KDTS</strong> 已处理标准 PL/SQL 对象，只需关注应用代码中用到的匿名块的代码迁移。

<strong>2. 客户端代码</strong>
*   <strong>API 兼容</strong>：<strong>KingbaseES</strong> 与 Oracle 在应用编程接口（如 JDBC、ODBC）方面兼容程度较高，应用程序迁移通常比较容易。
*   <strong>ODBC 配置</strong>：对于使用 ODBC 的应用程序，需创建 <strong>KingbaseES ODBC</strong> 数据源，并修改应用程序中连接数据库的用户名、密码等。
    *   在 Windows 系统下，对于 OLEDB、ADO 和 NDP，则不需创建数据源。

### 第四步：切换与验证

使用 <strong>KFS</strong> 进行增量数据同步，确保源端与目标端数据一致。切换期间，通过 <strong>KFS</strong> 的断点续传与校验修复功能，保障数据不丢失、不重复。切换后，立即进行系统测试，及时修改发现的问题。

## 风险与应对

### 风险 1：字符集与存储差异导致的数据异常
*   <strong>现象</strong>：迁移后 `char` 类型字段出现多余空格。
*   <strong>应对</strong>：严格执行第一步中的 `nls_length_semantics` 参数对齐。在预迁移阶段，对 `char` 类型字段进行专项数据清洗与验证。

### 风险 2：PL/SQL 兼容性问题导致应用报错
*   <strong>现象</strong>：编译报错或运行时错误，主要源于同名重载函数与方法链调用。
*   <strong>应对</strong>：
    1.  利用 <strong>KDMS</strong> 进行兼容性扫描，提前识别所有重载函数与方法链调用点。
    2.  在代码重构阶段，统一将方法链调用改写为中间变量赋值模式。
    3.  对重载函数进行重命名，确保签名唯一。

### 风险 3：GIS 数据迁移顺序错误
*   <strong>现象</strong>：GIS 数据迁移失败或空间索引损坏。
*   <strong>应对</strong>：建立严格的迁移流水线，通过脚本控制依赖关系。确保非 GIS 数据迁移完成并验证无误后，才触发 GIS 数据迁移任务。

## 替代效果

迁移完成后，系统运行稳定，核心业务指标验证如下：

1.  <strong>兼容性达标</strong>：通过 <strong>KingbaseES</strong> 的 Oracle 兼容模式，<strong>大部分</strong> PL/SQL 对象无需修改代码即可运行。剩余部分通过简单的代码重构完成适配。
2.  <strong>数据一致性</strong>：借助 <strong>KFS</strong> 的实时同步与校验机制，切换期间数据零丢失，数据校验通过。
3.  <strong>性能表现</strong>：在同等硬件配置下，<strong>KingbaseES</strong> 在 OLTP 场景下的性能表现满足业务需求。
4.  <strong>运维效率</strong>：统一使用 <strong>KES OPS</strong> 与 <strong>KES Studio</strong> 进行开发与运维，降低了多套工具链的管理成本。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
