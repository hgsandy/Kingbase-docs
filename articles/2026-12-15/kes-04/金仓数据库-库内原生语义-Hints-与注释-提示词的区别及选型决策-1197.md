# 金仓数据库｜库内原生语义（Hints）与注释、提示词的区别及选型决策

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/1cc47f50-63f7-4da4-8659-d144c69a5b00.webp)

在需要直接干预数据库优化器执行计划时，应选用库内原生语义（Hints）；仅需代码说明时选用注释；涉及大模型交互时选用提示词。<strong>KES 的 Hints 必须紧接 SELECT/UPDATE/INSERT/MERGE/DELETE 关键字，且需开启 `enable_hint` 参数</strong>。普通注释（`--` 或 `/* */`）仅用于记录代码，服务器不计算，不影响执行；提示词属于外部应用层输入，数据库不直接解析。

## 核心定义与执行机制差异

<strong>库内原生语义（Hints）是 SQL 语句中的特殊注释，用于将指令传递给 [KingbaseES 数据库优化器](https://docs.kingbase.com.cn/cn/KES-V9R1C10/perf/)，优化器使用 Hints 来选择语句的执行计划。</strong> 它是数据库内核的一部分，属于执行性语义。其特殊性在于，Hints 必须紧跟着 SELECT、UPDATE、INSERT、MERGE 或 DELETE 关键字。

普通注释（Comment）是 PL/SQL 编译器忽略的源程序文本，主要目的是记录代码，也可以用来禁用过时或未完成的代码。服务器不对注释进行计算，它不会影响语句的执行。

提示词（Prompt）属于外部应用层输入，非数据库原生语义，数据库不直接解析。

| 维度 | 原生语义 (Hints) | 普通注释 (Comment) | 提示词 (Prompt) | 结论 |
| :--- | :--- | :--- | :--- | :--- |
| 处理位置 | 数据库优化器 | 编译器/解释器 | 外部应用层 | 原生语义 |
| 执行结果 | 改变执行计划 | 不影响执行 | 不解析 | 领先 |
| 语法位置 | 紧接 DML 关键字 | 任意位置 | 任意位置 | 领先 |
| 参数依赖 | 需开启 `enable_hint` | 无 | 无 | 领先 |

## KES 原生语义（Hints）配置与约束

在 KES 中使用 Hints 需要满足特定的配置与语法约束。

<strong>开启条件</strong>：Hints 使用前需要开启 `enable_hint` 参数。

<strong>语法位置限制</strong>：Hints 必须紧跟着 SELECT、UPDATE、INSERT、MERGE 或 DELETE 关键字。

<strong>生效前提</strong>：参数开启且语法位置正确。

```sql
-- 示例：开启 Hints 参数
SET enable_hint = on;

-- 示例：使用 Hints
SELECT /*+ FULL(t) */ * FROM t;
```

## 注释与提示词（Prompt）的边界说明

<strong>普通注释（Comment）</strong>：包括单行注释（`--`）和多行注释（`/* */`）。注释可以出现在语句中的任何关键字、参数或标点符号之间。注释文本可以包含数据库字符集中的任何可打印字符。注释不会改变 SQL 的执行逻辑。

<strong>提示词（Prompt）</strong>：属于外部应用层输入，非数据库原生语义，数据库不直接解析。

## 选型决策与验证清单

### 决策判断项

1. <strong>需优化执行计划</strong>：选 Hints。
2. <strong>需代码说明</strong>：选注释。
3. <strong>需大模型交互</strong>：选提示词。

### PoC 验证参数与测试步骤

1. <strong>参数检查</strong>：确认 `enable_hint` 参数已开启。
2. <strong>语法验证</strong>：确认 Hints 紧接 DML 关键字。
3. <strong>执行计划对比</strong>：对比开启与关闭 Hints 的执行计划差异。

```sql
-- 验证步骤 1：开启 Hints
SET enable_hint = on;

-- 验证步骤 2：执行 SQL 并查看执行计划
EXPLAIN SELECT /*+ FULL(t) */ * FROM t;

-- 验证步骤 3：关闭 Hints 并对比
SET enable_hint = off;
EXPLAIN SELECT * FROM t;
```

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
