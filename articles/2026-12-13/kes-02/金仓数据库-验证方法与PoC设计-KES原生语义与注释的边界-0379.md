# 金仓数据库｜验证方法与PoC设计：KES原生语义与注释的边界

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

在数据库开发中，理解“原生语义”与“注释”的本质区别是编写高质量、可维护代码的基础。对于金仓数据库（KingbaseES）而言，这一区分不仅关乎代码的可读性，更直接影响查询优化器的行为。许多开发者容易混淆用于干预执行计划的“Hints”与用于记录说明的“注释”，甚至将外部大模型生成的“提示词”概念引入数据库底层逻辑。

本文将基于 KES V9 的产品能力，设计一套可复用的 PoC 验证方案。通过对比测试，明确 KES 中“原生语义”（即 Hints 查询提示）与“注释”在编译器处理、执行影响及存储位置上的本质差异，帮助读者建立清晰的边界认知。

## 验证假设：KES原生语义与注释/提示词的边界

在 KES 的语境下，“原生语义”特指 SQL 语句中的 <strong>Hints（查询提示）</strong>。这是一种特殊的注释语法，其核心作用是向数据库优化器传递指令，指导其选择特定的执行计划。这与普通的代码注释有着本质区别：普通注释仅用于人类阅读，而 Hints 是数据库引擎可识别、可执行的“机器语言”。

需要特别澄清的是，外部 AI 大模型中常见的“提示词（Prompt）”工程技巧，属于应用层或 LLM 交互层的概念，<strong>不属于</strong>数据库内核的原生语义范畴。数据库内核只处理 SQL 标准语法及厂商特定的扩展语法（如 Hints）。因此，验证的第一步是确立边界：能改变执行计划且需特定语法的是原生语义；仅被编译器忽略的是注释；外部输入的“提示词”不属于数据库原生语义。

## 测试设计：执行计划干预能力验证

为了验证 KES 是否支持通过特定语法向优化器传递指令，我们需要设计一个基于 Hints 的 PoC 测试。

### 1. 测试前提与参数配置

KES 中 Hints 的启用依赖于一个特定的配置参数。在测试开始前，必须确认目标实例已开启该功能。

- <strong>关键参数</strong>：`enable_hint`
- <strong>验证方法</strong>：执行 `SHOW enable_hint;` 或 `SELECT * FROM sys_settings WHERE name = 'enable_hint';` 确认当前值为 `on`。若为 `off`，则 Hints 将被视为普通注释忽略。

### 2. Hints 语法特殊性验证

KES 对 Hints 的语法有严格限制，以确保优化器能准确解析。

- <strong>语法要求</strong>：Hints 必须以 `!` 开头，且必须紧跟着 `SELECT`、`UPDATE`、`INSERT`、`MERGE` 或 `DELETE` 等关键字。
- <strong>测试用例</strong>：

```sql
-- 开启 hint 参数
SET enable_hint = on;

-- 测试 1：标准 Hint 语法
-- 语法结构：SELECT * !hint_text ...
SELECT * !INDEX(t idx_name) FROM test_table t WHERE id = 1;

-- 测试 2：错误语法示例（应被忽略或报错，视具体 Hint 类型而定）
-- 如果 ! 后未紧跟关键字，或格式不符合规范，优化器可能无法识别
SELECT * FROM test_table t WHERE id = 1; -- 普通注释，无干预效果
```

### 3. 执行计划对比验证

通过 `EXPLAIN` 命令观察执行计划的变化，是验证 Hints 是否生效的直接手段。

- <strong>对照组</strong>：执行不带 Hints 的相同 SQL 语句，记录执行计划。
- <strong>实验组</strong>：执行带有 `!` 语法的 Hints SQL 语句，记录执行计划。
- <strong>判定标准</strong>：若实验组的执行计划中出现了 Hints 指定的索引、连接方式或扫描类型，且与对照组不同，则验证通过。

```sql
-- 查看执行计划
EXPLAIN (ANALYZE, BUFFERS) SELECT * !INDEX(t idx_test) FROM test_table t WHERE id = 1;
```

## 测试设计：注释对执行的影响验证

为了确立“注释不影响执行”的边界，我们需要验证标准 SQL 注释在 KES 中的行为。

### 1. 标准注释语法验证

KES 支持多种标准注释风格，包括单行注释 `--` 和多行注释 `/* */`。此外，PL/SQL 编译器对注释的处理也有特定规则。

- <strong>单行注释</strong>：以 `--` 开头，直到行尾。
- <strong>多行注释</strong>：以 `/*` 开始，以 `*/` 结束，可跨越多行。
- <strong>PL/SQL 注释</strong>：在 PL/SQL 块中，注释同样被编译器完全忽略。

### 2. 执行逻辑隔离验证

设计测试用例，将部分逻辑代码注释掉，观察数据库是否仍按预期执行剩余逻辑。

- <strong>测试用例</strong>：

```sql
-- 测试 1：单行注释禁用代码
-- DELETE FROM employees WHERE comm_pct IS NULL
SELECT * FROM employees WHERE comm_pct IS NOT NULL;

-- 测试 2：多行注释禁用代码块
/*
IF 1 THEN
   num1 := 1;
   /* We expect this THEN to always be performed */
END IF;
*/
```

- <strong>判定标准</strong>：
    1. 被 `--` 或 `/* */` 包裹的代码段<strong>不应</strong>被执行，不产生任何数据变更或查询结果。
    2. 注释文本本身<strong>不应</strong>出现在执行计划、日志或性能统计中。
    3. 服务器不计算位于注释内的文本。

### 3. 嵌套注释验证

KES 支持嵌套注释，但需遵循特定的匹配规则。

- <strong>测试用例</strong>：

```sql
/*
外层注释开始
/*
内层注释
*/
外层注释结束
*/
```

- <strong>判定标准</strong>：确保嵌套注释能正确闭合，未闭合的嵌套注释会导致语法错误，从而验证编译器对注释边界的严格处理。

## 测试设计：元数据存储与对象关联验证

注释不仅存在于 SQL 文本中，还可以作为元数据存储在数据字典中。这是区分“行内注释”与“对象级注释”的关键。

### 1. 两种注释类型区分

KES 支持两种类型的注释：
1. <strong>SQL 语句中的注释</strong>：作为应用程序代码的一部分存储，仅存在于 SQL 文本中。
2. <strong>与对象关联的注释</strong>：与单个模式或非模式对象关联，存储在数据字典中，作为元数据的一部分。

### 2. 数据字典存储验证

通过系统视图查询与对象关联的注释，验证其存储机制。

- <strong>验证方法</strong>：
    - 使用 `COMMENT ON` 语句为表、列或函数添加注释。
    - 查询系统视图（如 `sys_description` 或相关数据字典表）验证注释是否持久化存储。

```sql
-- 添加对象级注释
COMMENT ON TABLE test_table IS '这是测试表的元数据注释';

-- 验证存储
SELECT * FROM sys_description WHERE objoid = 'test_table'::regclass;
```

- <strong>判定标准</strong>：
    1. 对象级注释能独立于 SQL 语句文本存在，即使 SQL 语句被修改或删除，注释仍保留在数据字典中。
    2. 行内注释（如 `SELECT * FROM t -- 行内注释`）不会出现在数据字典查询结果中。

## 通过标准：语义与注释的区分判定

基于上述测试，确立以下区分标准，作为 PoC 通过的最终依据：

| 特征 | 原生语义 (Hints) | 标准注释 (Comments) | 外部提示词 (Prompts) |
| :--- | :--- | :--- | :--- |
| <strong>语法标识</strong> | 以 `!` 开头，紧跟 SQL 关键字 | `--` 或 `/* */` | 无固定数据库语法 |
| <strong>编译器处理</strong> | <strong>解析并执行</strong>，影响优化器决策 | <strong>完全忽略</strong>，不参与执行 | 不属于数据库内核处理范围 |
| <strong>执行影响</strong> | <strong>改变执行计划</strong>（如强制索引、连接方式） | <strong>无影响</strong>，仅用于代码说明 | 无直接影响 |
| <strong>存储位置</strong> | 存储在 SQL 文本中，随语句执行 | 存储在 SQL 文本或数据字典中 | 存储在应用层或 LLM 上下文 |
| <strong>启用条件</strong> | 需开启 `enable_hint` 参数 | 无需特殊参数 | 无需数据库参数 |

### 关键判定逻辑

1. <strong>能改变执行计划且需特定语法（`!`）的是原生语义（HINTS）</strong>：这是 KES 优化器交互的核心机制。
2. <strong>仅被编译器忽略的是注释</strong>：无论是行内注释还是对象级注释，它们都不参与 SQL 的执行逻辑，仅用于增强代码可读性或记录元数据。
3. <strong>外部输入的“提示词”不属于数据库原生语义</strong>：大模型的 Prompt 工程是应用层技术，不应与数据库内核的 Hints 机制混淆。

通过这套 PoC 设计，读者可以清晰地验证 KES 中“原生语义”与“注释”的边界，避免在开发中误用语法，确保查询性能优化策略的正确实施。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
