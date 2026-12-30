# 金仓数据库｜查询提示（Hints）与字段注释、提示词的区别

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d33680f9-137d-49b3-b298-9192b35678ac.webp)

在 KES 中，<strong>查询提示（Hints）</strong>用于指导优化器选择执行计划，而非普通注释。普通注释仅用于代码可读性或记录用途，不影响执行；字段注释是存储在数据字典中的元数据，用于应用层展示；提示词（Prompt）通常指客户端工具的交互提示，不属于数据库引擎解析的 SQL 语义范畴。

当业务面临复杂 SQL 执行计划偏离预期、且无法通过常规索引或统计信息调整时，需要启用查询提示（Hints）进行强制干预。

## 核心概念辨析：查询提示、字段注释与提示词

在 KES 中，这三者虽然都涉及“注释”或“提示”的字眼，但在数据库内部的作用机制、存储位置和生效范围完全不同。

<strong>查询提示（Hints）</strong>
在 KES 中，查询提示特指 SQL 语句中的 <strong>Hints（查询提示）</strong>。它是一种特殊的注释，用于将指令直接传递给 KingbaseES 数据库优化器。优化器在生成执行计划时，会读取这些 Hints 并据此选择特定的访问路径、连接方式或并行度。
*   <strong>作用范围</strong>：仅影响 SQL 的执行计划（Execution Plan）。
*   <strong>存储位置</strong>：嵌入在 SQL 语句文本中，随语句一起传输。
*   <strong>生效条件</strong>：必须紧接在 `SELECT`、`UPDATE`、`INSERT`、`MERGE` 或 `DELETE` 关键字之后。
*   <strong>关键区别</strong>：它是“可执行的指令”，而非“被忽略的文本”。

<strong>字段注释（Comments）</strong>
字段注释是与单个模式或非模式对象（如表、列）关联的元数据。它存储在数据字典中，与对象本身的定义绑定。
*   <strong>作用范围</strong>：用于记录业务含义、数据字典说明，供应用层展示、文档生成或开发人员查阅。
*   <strong>存储位置</strong>：数据字典（System Catalog）。
*   <strong>生效条件</strong>：通过查询系统视图获取，不影响 SQL 执行。
*   <strong>关键区别</strong>：它是“对象的属性”，而非“语句的指令”。

<strong>提示词（Prompt）</strong>
提示词通常指客户端工具（如 SQL*Plus、IDE 编辑器）在用户输入 SQL 时显示的交互提示，或用于辅助编写 SQL 的上下文建议。
*   <strong>作用范围</strong>：仅作用于客户端交互界面，提升编写体验。
*   <strong>存储位置</strong>：客户端配置或本地历史记录。
*   <strong>生效条件</strong>：由客户端软件解析，不发送给数据库引擎。
*   <strong>关键区别</strong>：它是“交互辅助”，不属于数据库引擎解析的 SQL 语义范畴。

<strong>普通注释（Comment）</strong>
SQL 语句中的普通注释（如 `--` 或 `/* */`）是 PL/SQL 编译器或服务器忽略的源程序文本。
*   <strong>作用范围</strong>：记录代码用途、禁用过时代码。
*   <strong>存储位置</strong>：随 SQL 语句一起传输，但服务器不计算、不存储。
*   <strong>关键区别</strong>：除 Hints 外，普通注释对执行无影响。

## 决策判据：何时使用查询提示（Hints）

启用查询提示（Hints）是一项高级优化手段，仅在常规优化失效时作为“兜底”策略使用。

<strong>启用条件</strong>
1.  <strong>参数开启</strong>：必须确保数据库实例参数 `enable_hint` 已开启。若该参数关闭，所有 Hints 将被忽略，视为普通注释。
2.  <strong>语法位置</strong>：Hints 必须紧接在 `SELECT`、`UPDATE`、`INSERT`、`MERGE` 或 `DELETE` 关键字之后。任何前置空格、换行或其他注释都可能破坏其语法结构，导致优化器无法识别。

<strong>适用场景</strong>
*   <strong>执行计划偏离</strong>：当统计信息不准确或数据分布特殊，导致优化器选择了低效的执行计划（如全表扫描代替索引扫描，或错误的连接顺序）。
*   <strong>强制特定算法</strong>：需要强制使用 Hash Join、Merge Join 或 Nested Loop 等特定连接算法。
*   <strong>并行度控制</strong>：需要强制指定并行查询的并行度，以平衡资源消耗与响应时间。

<strong>不适用场景</strong>
*   <strong>常规查询</strong>：优化器已生成高效执行计划的查询，无需干预。
*   <strong>简单 DML</strong>：数据量极小、执行计划固定的简单插入或更新。

<strong>决策建议</strong>
在启用 Hints 前，应先通过 `EXPLAIN` 分析执行计划，确认优化器行为是否符合预期。若不符合，优先尝试更新统计信息或调整索引，而非直接添加 Hints。

## 决策判据：何时使用字段注释

字段注释是元数据管理的重要组成部分，适用于需要长期维护数据字典和业务语义的场景。

<strong>存储与查询方式</strong>
*   <strong>存储</strong>：字段注释存储在数据字典中，与对象定义绑定。即使 SQL 语句被修改或重写，注释依然保留。
*   <strong>查询</strong>：通过查询系统视图获取。应用层可通过元数据接口读取注释，用于生成数据字典文档或在前端展示字段含义。

<strong>适用场景</strong>
*   <strong>业务语义映射</strong>：当字段名（如 `col_1`）无法直观表达业务含义时，通过注释说明其业务逻辑。
*   <strong>合规与审计</strong>：记录字段的变更原因、责任人或合规要求，便于审计追溯。
*   <strong>应用层展示</strong>：前端表单或报表需要显示字段的中文名称或说明时，直接从数据字典读取，避免硬编码。

<strong>不适用场景</strong>
*   <strong>执行控制</strong>：字段注释不影响 SQL 执行，不能用于控制查询性能或执行计划。
*   <strong>临时说明</strong>：仅用于当前开发调试的临时注释，应使用 SQL 语句中的普通注释，而非数据字典注释。

<strong>决策建议</strong>
在表结构设计阶段，应同步规划字段注释，确保元数据与业务语义一致。应用层应统一通过元数据接口读取注释，保持展示的一致性。

## 决策判据：何时使用提示词（Prompt）

提示词（Prompt）是客户端工具的功能，与数据库引擎无关，适用于提升 SQL 编写体验的场景。

<strong>作用机制</strong>
*   <strong>客户端解析</strong>：提示词由 SQL 客户端工具（如 SQL*Plus、DBeaver、Navicat 等）解析和显示，不发送给数据库服务器。
*   <strong>交互辅助</strong>：用于提示用户输入参数、提供语法建议或记录常用查询模板。

<strong>适用场景</strong>
*   <strong>交互式查询</strong>：在命令行工具中，通过提示词引导用户输入变量或参数。
*   <strong>IDE 辅助</strong>：在集成开发环境中，利用智能提示辅助编写复杂 SQL，减少语法错误。
*   <strong>模板复用</strong>：保存常用查询模板，通过提示词快速填充变量。

<strong>不适用场景</strong>
*   <strong>自动化脚本</strong>：自动化脚本通常不包含交互提示，直接执行 SQL 语句。
*   <strong>生产环境执行</strong>：生产环境中的 SQL 执行通常由应用层驱动，不涉及客户端提示词。

<strong>决策建议</strong>
提示词是开发效率工具，不影响数据库性能或功能。在选型时，应关注客户端工具对提示词的支持程度，而非数据库本身。

## 验证清单：PoC 测试与合规检查

在 PoC 阶段，需通过以下步骤验证查询提示、字段注释和提示词的功能生效及配置正确性。

<strong>1. 查询提示（Hints）验证</strong>
*   <strong>参数检查</strong>：确保数据库实例参数 `enable_hint` 已开启。
*   <strong>语法验证</strong>：编写包含 Hints 的 SQL 语句，确保 Hints 紧接在 `SELECT` 等关键字之后。
*   <strong>执行计划对比</strong>：
    *   执行 `EXPLAIN` 查看无 Hints 的执行计划。
    *   执行 `EXPLAIN` 查看有 Hints 的执行计划。
    *   确认执行计划中出现了 Hints 指定的访问路径或连接方式。
*   <strong>错误处理</strong>：故意放置错误的 Hints 位置，确认优化器忽略或报错，而非静默失败。

<strong>2. 字段注释验证</strong>
*   <strong>创建与存储</strong>：使用 `COMMENT ON COLUMN` 语句添加注释，确认语句执行成功。
*   <strong>数据字典查询</strong>：查询系统视图，确认注释文本已正确存储。
*   <strong>应用层读取</strong>：通过应用层元数据接口读取注释，确认返回内容与存储一致。
*   <strong>对象关联</strong>：修改表结构（如重命名列），确认注释仍与原对象关联。

<strong>3. 提示词（Prompt）验证</strong>
*   <strong>客户端显示</strong>：在 SQL 客户端中输入 SQL 语句，确认提示词正常显示。
*   <strong>交互功能</strong>：尝试使用提示词输入变量，确认变量值正确传递至 SQL 语句。
*   <strong>独立性确认</strong>：确认提示词不发送给数据库服务器，服务器日志中无相关记录。

<strong>4. 合规检查</strong>
*   <strong>语法规范</strong>：检查所有 SQL 语句中的 Hints 是否符合 KES 语法规范，避免位置错误。
*   <strong>注释嵌套</strong>：检查多行注释的嵌套是否正确，避免语法错误。
*   <strong>元数据一致性</strong>：检查字段注释是否与业务文档一致，避免误导。

通过上述验证，可确保 KES 中的查询提示、字段注释和提示词功能正确生效，满足业务需求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
