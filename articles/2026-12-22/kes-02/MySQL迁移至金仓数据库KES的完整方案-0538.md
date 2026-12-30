# MySQL迁移至金仓数据库KES的完整方案

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/081280ad-d3ef-4cad-bd64-ca77ddb1b30e.webp)


你是否经历过这样的场景：深夜两点，盯着屏幕上滚动的迁移日志，手指悬在键盘上不敢离开，生怕哪条SQL报错就得从头再来。那种感觉，就像搬家搬到一半发现箱子全散了架，东西撒了一地，还得一件件重新打包。

在数据库国产化迁移的过程中，许多DBA同行都曾有过类似的“渡劫”经历。过去，我们常使用 `mysqldump` 导出再导入的老办法，10个G的数据折腾一个周末是常态，中间还容易因为字符集或数据类型问题翻车。但今天，情况已经不同了。

对于需要把业务从 MySQL 迁移到 <strong>KingbaseES</strong> 的用户来说，选对工具比什么都重要。本文将以电科金仓（原人大金仓）的 <strong>KingbaseES</strong> 数据库为目标，结合 <strong>KDTS</strong> 工具，为你拆解一套从源端到目标端的完整迁移方案。

> ⚠️ <strong>特别提醒</strong>：如果是从 MySQL 迁移至 KingbaseES，目标数据库的兼容模式<strong>必须设置为 MySQL</strong>，否则会因语法不兼容导致迁移失败。

## 迁移前的关键准备：环境与兼容性确认

在正式动手之前，我们需要明确“我们要搬什么”以及“搬到哪里”。数据库迁移不仅仅是数据的搬运，更是数据结构和业务逻辑的平移。

### 1. 目标库兼容性模式设置

金仓数据库（KingbaseES）之所以能支持 MySQL 的平滑迁移，核心在于其强大的兼容能力。KingbaseES 遵循 SQL 标准，<strong>支持 MySQL 兼容模式</strong>，同时针对 MySQL 场景提供了专门的兼容机制。

在开始迁移前，你必须确保目标端的 KingbaseES 实例已经创建为 MySQL 兼容模式。这就像是为新房子提前装修好符合旧家具尺寸的插座。如果模式设置错误，后续的表结构导入和 SQL 执行都会报错。

### 2. 源端与目标端连接配置

迁移工具需要同时连接源数据库（MySQL）和目标数据库（KingbaseES）。

- <strong>源端</strong>：确保 MySQL 服务正常运行，且拥有足够的读取权限（如 `RELOAD`, `LOCK TABLES`, `SELECT` 等）。
- <strong>目标端</strong>：确保 KingbaseES 服务正常，且已创建好用于存放业务数据的目标 Schema（模式）。

> <strong>注意</strong>：务必关闭「包含系统模式」选项，避免迁移系统表引发冲突。这是新手最容易忽略的细节，一旦勾选，可能会把 MySQL 的系统元数据也搬过来，导致目标库混乱。

## 核心工具介绍：KDTS 是如何工作的？

如果说 `mysqldump` 是手动打包搬家，那么 <strong>KDTS</strong> 就是一个“智能搬家公司”。你只管告诉它从哪儿搬到哪儿，它自己搞定打包、运输、拆箱、摆好，完事儿还给你一份验收报告。

KDTS 不仅仅是一个数据搬运工，它还具备以下关键能力：

- <strong>对象迁移</strong>：支持表、视图、函数、存储过程、触发器、用户自定义类型、注释等全量对象的迁移。
- <strong>数据迁移</strong>：支持全量数据的高效抽取与加载。
- <strong>错误处理</strong>：具备“出错继续迁移”策略，单表出错不影响其他对象迁移，提高整体任务的成功率。
- <strong>大表优化</strong>：支持大表自动拆分迁移，提升效率。

## 实操步骤：从配置到执行

下面我们将通过一个具体的案例，展示如何使用 KDTS 完成从 MySQL 到 KingbaseES 的迁移。整个过程可以分为四个主要阶段。

### 第一步：创建数据源

在 KDTS 界面中，首先需要添加数据源。

1.  <strong>添加 MySQL 数据源</strong>：填写 MySQL 的地址、端口、用户名和密码。测试连接成功后，系统会扫描出 MySQL 中所有的 Schema（模式）和表结构。
2.  <strong>添加 KingbaseES 数据源</strong>：同样填写 KingbaseES 的连接信息。确保目标库已经创建好对应的 Schema。

### 第二步：创建迁移任务

数据源配置完成后，进入「迁移任务管理」→「新建任务」。

-   <strong>任务名称</strong>：建议命名为 `MySQL_to_KES_迁移任务`，便于后续识别。
-   <strong>源数据源</strong>：选择上一步创建的 `MySQL_业务库`。
-   <strong>目标数据源</strong>：选择上一步创建的 `KES_目标库`。

### 第三步：选择迁移对象

这一步决定了“搬哪些东西”。KDTS 支持两种模式：

1.  <strong>全库迁移</strong>：勾选所有 Schema 下的所有对象。适合测试环境或全量替换场景。
2.  <strong>选择性迁移</strong>：手动勾选需要迁移的表或对象。适合生产环境中只迁移部分业务表的场景。

> <strong>关键配置</strong>：在源模式选择中，选择 MySQL 中待迁移的数据库名（如 `digitalone_dev`），目标模式填写同名。目标属主默认 `system` 即可。

### 第四步：配置迁移参数

这是影响迁移效率和稳定性的关键环节。根据官方最佳实践，推荐以下参数设置：

| 参数项 | 推荐值 | 说明 |
| :--- | :--- | :--- |
| <strong>表默认处理方式</strong> | <strong>清空表数据</strong> | 确保目标表每次迁移前清理旧数据，避免冲突 |
| <strong>删除已存在对象</strong> | <strong>勾选</strong> | 迁移前自动删除目标端同名对象，保持干净 |
| <strong>出错处理策略</strong> | <strong>出错继续迁移</strong> | 单表出错不影响其他对象迁移，提高成功率 |
| <strong>大表拆分阈值</strong> | <strong>默认</strong> | 超过阈值的大表自动拆分迁移，避免内存溢出 |
| <strong>并行线程数</strong> | <strong>根据硬件调整</strong> | 提升大表迁移效率，建议根据服务器 CPU 核心数设置 |

这些参数的设计逻辑非常人性化：`清空表数据` 保证了迁移的幂等性（即多次迁移结果一致），`出错继续` 则体现了工业级工具的健壮性。

## 执行监控与常见问题排查

点击“开始迁移”后，KDTS 会实时显示进度条和日志。你可以通过日志监控迁移状态，及时发现并解决问题。

### 常见问题与解决方案

在实际迁移过程中，你可能会遇到以下几类问题：

1.  <strong>工具启动报错</strong>：
    -   <strong>现象</strong>：KDTS 无法启动或连接失败。
    -   <strong>原因</strong>：通常是缺少 JDK 或 `JAVA_HOME` 环境变量未配置。
    -   <strong>解决</strong>：检查服务器 Java 环境，确保 JDK 版本与 KDTS 要求一致。

2.  <strong>目标模式不存在</strong>：
    -   <strong>现象</strong>：迁移时报错“Schema not found”。
    -   <strong>原因</strong>：未提前在 KingbaseES 中创建目标数据库或 Schema。
    -   <strong>解决</strong>：在迁移前，手动在 KingbaseES 中创建好对应的 Schema。

3.  <strong>数据类型兼容错误</strong>：
    -   <strong>现象</strong>：迁移过程中出现数据类型转换失败。
    -   <strong>原因</strong>：MySQL 与 KingbaseES 数据类型存在细微差异（如 `TINYINT` 到 `SMALLINT` 的映射，或特殊字符集）。
    -   <strong>解决</strong>：在迁移前进行兼容性评估，或使用 KDTS 提供的类型映射配置进行手动调整。

4.  <strong>存储过程/函数迁移失败</strong>：
    -   <strong>现象</strong>：表和数据迁移成功，但存储过程报错。
    -   <strong>原因</strong>：SQL 语法差异。MySQL 的存储过程语法与 KingbaseES（兼容 PostgreSQL）不完全一致。
    -   <strong>解决</strong>：对于复杂的存储过程，建议迁移后人工检查语法，并进行必要的改写。KDTS 主要处理对象结构的搬迁，复杂逻辑可能需要人工介入。

5.  <strong>迁移日志定位问题</strong>：
    -   <strong>建议</strong>：迁移失败时，务必查看具体错误日志。KDTS 会记录详细的错误堆栈，根据错误码（如 `PLS-00103` 类似的结构化错误）可以快速定位是语法问题还是权限问题。

## 迁移后的验证与收尾

迁移完成并不代表工作结束，验证是确保业务平滑切换的关键。

1.  <strong>数据一致性校验</strong>：
    -   对比源端 MySQL 和目标端 KingbaseES 的表行数。
    -   对关键字段（如金额、ID）进行抽样比对，确保数据无丢失、无错误。

2.  <strong>应用连接切换</strong>：
    -   将应用程序的数据库连接串指向新的 KingbaseES 地址。
    -   由于 KingbaseES 兼容 MySQL 模式，大部分现有 SQL 无需修改即可运行。

3.  <strong>性能调优</strong>：
    -   迁移完成后，观察 KingbaseES 的执行计划。
    -   根据实际业务负载，调整 KingbaseES 的 `kingbase.conf` 参数，如 `shared_buffers`、`work_mem` 等，以发挥最佳性能。

## 结语

从 MySQL 迁移至金仓数据库 KingbaseES，并非一场充满未知的“渡劫”，而是一次有章可循的技术升级。通过合理使用 <strong>KDTS</strong> 工具，配置好兼容性模式，并遵循标准的迁移流程，你可以将原本需要数天的工作缩短至小时级，同时大幅降低人为错误的风险。

记住，<strong>选对工具，配置得当，验证到位</strong>，是迁移成功的三大支柱。随着金仓数据库在信创领域的广泛应用，掌握这套迁移方案，将为你的业务系统提供更安全、更可控的数据底座。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
