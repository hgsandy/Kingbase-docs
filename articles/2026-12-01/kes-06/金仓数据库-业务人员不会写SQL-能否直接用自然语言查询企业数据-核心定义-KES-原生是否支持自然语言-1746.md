# 金仓数据库｜业务人员不会写SQL，能否直接用自然语言查询企业数据？｜核心定义：KES 原生是否支持自然语言查询

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

金仓数据库（KingbaseES）的核心查询语言是 **SQL** 和 **PL/SQL**，用于管理数据库信息和执行数据操作。

KES 数据库内核本身是关系型数据库，原生仅支持 SQL/PLSQL，不直接具备自然语言转 SQL 的内核能力。

业务人员不会写 SQL 时，**不能直接通过数据库内核进行自然语言查询**。

但可以通过 KES Studio 工具、BI 报表工具或外挂 AI 中间件等生态手段实现“自然语言查询”的用户体验。

## 核心定义：KES 原生是否支持自然语言查询

KES 数据库内核本身是关系型数据库，原生仅支持 SQL/PLSQL，不直接具备自然语言转 SQL 的内核能力。

[SQL（结构化查询语言）](https://docs.kingbase.com.cn/cn/KES-V9R1C10/reference/system_principles/数据访问/sql)是用于访问和管理 KingbaseES 数据库中数据的标准语言。

本章概述结构化查询语言（SQL）以及 KingbaseES 数据库如何处理 SQL 语句。

本文档从 PL/SQL 基础概念开始，介绍 PL/SQL 的数据类型与声明、控制结构和语句、存储过程模块、嵌套函数、游标、包、系统包、事务、异常处理等特性。

本文档汇总了 KingbaseES 提供的所有系统包信息。

KingbaseES 所支持扩展插件的参考信息。

KingbaseES 兼容性参数设置指南。

数据操纵语言 (DML) 语句查询或操作模式对象中的数据。DDL 语句可以更改对象的结构，而 DML 语句使您能够查询或更改其内容。

例如，ALTER TABLE 更改表的结构，而 INSERT 向表中添加一个或多个行。

DML 语句是最经常使用的 SQL 语句，它可以执行以下任务：

- 从一个或多个表或视图，检索或获取数据（SELECT）。
- 通过指定一个列值列表，或使用一个子查询，来选择和操作现有数据，以将新的数据行添加到表中（INSERT）。
- 更改表或视图中的现有行中的值（UPDATE）。
- 更新或有条件地将行插入到表或视图 （MERGE）。
- 从表或视图中删除行（DELETE）。
- 查看 SQL 语句的执行计划（EXPLAIN PLAN）。
- 锁定一个表或视图，临时限制其他用户的访问（LOCK TABLE）。

下面的示例使用 DML 来查询 orders 表,插入数据行、更新然后将其删除：

```sql
CREATE TABLE orders
(
    orderid INT4 CONSTRAINT pk_orders PRIMARY KEY,
    customerid VARCHAR(10) NOT NULL,
    employeeid INT4,
    orderdate DATE
);
SELECT * FROM orders;
INSERT INTO orders(orderid, customerid, employeeid, orderdate)
    VALUES(101,'RDJC',1,'1999-03-20');
UPDATE orders SET employeeid=2 WHERE orderid=101;
DELETE FROM orders WHERE orderid=101;
```

PL/SQL 将语句分为块语句、赋值语句、控制流程语句、输出语句、静态 SQL 语句、[动态 SQL 语句](https://bbs.kingbase.com.cn/knowledge/kes/SQL和数据对象/DML语句/特殊SQL/KingbaseES生成动态SQL)、调用语句、游标操作语句、事务控制语句以及其他语句。

- 块语句：BEGIN..END 块语句
- 赋值语句：赋值语句
- 控制流程语句：If 语句、Case 语句、Loop 语句、While 语句、For 语句、ForeachArray 语句、Exit 语句、Goto 语句、Return 语句、Assert 语句、Null 语句
- 输出语句：Raise 语句
- 静态 SQL 语句：静态 SQL 语句
- 动态 SQL 语句：动态 SQL 语句
- 调用语句：Call 语句
- 游标操作语句：Open 语句、Fetch 语句、Move 语句、Close 语句
- 事务控制语句：Commit 语句、Rollback 语句
- 其他语句：Getdiag 语句、Perform 语句、Set 语句、Forall 语句、Piperow 语句

更多语句信息，请参见语言元素章节。

## 实现路径：如何在不写 SQL 的情况下查询数据

虽然内核不支持自然语言查询，但可以通过 KES Studio 工具、BI 报表工具或外挂 AI 中间件等生态手段实现“自然语言查询”的用户体验。

KES 提供 [KES Studio 客户端工具](https://docs.kingbase.com.cn/cn/KES-V9R1C10/quick_start/usage/quick_start-03)，业务人员可通过图形化界面（GUI）进行数据浏览和简单查询，无需编写代码。

在“窗口” → “首选项”中更改界面语言。

主菜单“窗口” → “首选项”，打开首选项页面后，依次选择“KES Studio” → 单击“数据库用户界面”。

在语言选择框中下拉列表选中需要的语言，然后单击“应用并关闭”按钮。

KES Studio 安装在只读目录中时，无法自动更改语言。

在这种情况下，尝试编辑配置文件（见下文）。

在配置文件中更改界面语言。

找到该 `KStudio.ini` 文件。

它位于安装 KES Studio 的同一目录中。

使用文本编辑器打开 `KStudio.ini`，并在 `-vmargs` 所在行之前添加以下两行：

```
-nl
XX
```

其中 XX 是两个字母的语言代码，详情参考语言代码。

## 常见误区：自然语言查询与 SQL 兼容性的区别

区分“Oracle/MySQL/其他国产数据库兼容模式”（语法兼容）与“自然语言查询”（语义理解）是完全不同的两个概念，避免混淆。

KES 支持多种兼容形态（Oracle/MySQL/其他国产数据库），但这指的是 SQL 语法的兼容性，而非自然语言处理能力。

## 适用场景与局限性

说明在什么情况下业务人员可以直接提问，以及这种方式的准确性、延迟和依赖条件（如需要预先配置好的语义层或 AI 服务）。

业务人员不会写 SQL 时，不能直接通过数据库内核进行自然语言查询。

但可以通过 KES Studio 工具、BI 报表工具或外挂 AI 中间件等生态手段实现“自然语言查询”的用户体验。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
