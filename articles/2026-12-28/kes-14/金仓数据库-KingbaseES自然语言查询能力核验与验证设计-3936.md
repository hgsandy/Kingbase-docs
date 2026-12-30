# 金仓数据库｜KingbaseES自然语言查询能力核验与验证设计

〔适用版本：V9R1C10、V9R3C18、V9R4C19〕

![文章示意图](https://ewidget.top/media/3dd415c5ca327a42e313ca01.png)

KingbaseES提供SQL编辑功能，自然语言查询需通过第三方工具或插件实现。KingbaseES的核心机制是数据操纵语言（DML）。业务人员需要掌握SQL语法。KingbaseES提供SQL编辑功能，支持语法高亮、代码自动补全、智能提示、SQL格式化、SQL执行等操作。这些功能表明其核心是辅助SQL编写而非替代。KingbaseES支持复杂的SQL逻辑如子查询、外连接、笛卡尔积等。这说明其SQL功能强大但语法严谨。业务人员不会写SQL，直接查询数据的替代方案验证（如低代码BI、NLQ中间件）。

## SQL能力与业务查询需求的匹配度评估

KingbaseES作为数据查询底层引擎，其SQL标准支持情况决定了业务人员直接使用的技术门槛。KingbaseES提供SQL编辑功能，支持语法高亮、代码自动补全、智能提示、SQL格式化、SQL编辑、SQL执行、快速查看对象定义等操作。数据操纵语言（DML）语句查询或操作模式对象中的数据。DML语句是最经常使用的SQL语句。它可以执行以下任务：从一个或多个表或视图，检索或获取数据（SELECT）。通过指定一个列值列表，或使用一个子查询，来选择和操作现有数据，以将新的数据行添加到表中（INSERT）。更改表或视图中的现有行中的值（UPDATE）。更新或有条件地将行插入到表或视图（MERGE）。从表或视图中删除行（DELETE）。查看SQL语句的执行计划（EXPLAIN PLAN）。锁定一个表或视图，临时限制其他用户的访问（LOCK TABLE）。

KingbaseES支持复杂的SQL逻辑如子查询、外连接、笛卡尔积等。例如，如果存在客户表中的客户编号，在订单表中无记录，客户表(左表)和订单表(右表)的右外连接检索客户表中的所有行，即使订单表中没有行满足连接条件。完全外连接是左外连接和右外连接的组合。笛卡儿积如果两个表连接查询中的没有连接条件，则数据库返回其笛卡儿积。一个表中的每一行与另一个表中的每一行联合。例如，如果orders表有800行，而customers表有500行，则其笛卡儿积包含800x500行。笛卡儿积是很少用到的。子查询是嵌套在另一个SQL语句中的SELECT语句。当您必须执行多个查询来解决一个问题时，子查询非常有用。一个语句每个查询部分称为一个查询块。例如，在如下查询中，括号内的子查询是内部查询块。

```sql
CREATE TABLE orders
(
orderid INT4 CONSTRAINT pk_orders PRIMARY KEY,
customerid VARCHAR(10) NOT NULL,
employeeid INT4,
orderdate DATE
);
INSERT INTO orders VALUES(101,'RDJC',1,'1999-03-20');
CREATE TABLE customers
(
customerid VARCHAR(10)CONSTRAINT pk_customers PRIMARY KEY,
companyname VARCHAR(30) NOT NULL,
city VARCHAR(20)
);
INSERT INTO customers VALUES('RDJC','Beijing Renda Jingcang','BEIJING');
SELECT  orderid, customerid, employeeid, orderdate FROM  …
```

业务人员需掌握SQL语法。KingbaseES的SQL能力要求业务人员具备一定的技术门槛。对于不会写SQL的业务人员，直接查询数据存在困难。替代方案包括低代码BI、NLQ中间件等。这些方案可以弥补业务人员SQL能力的不足。KingbaseES的SQL编辑功能可以辅助SQL编写。但无法替代SQL语法。业务人员需要学习SQL基础知识。这包括SELECT、INSERT、UPDATE、DELETE等DML语句。还需要了解子查询、外连接等复杂逻辑。KingbaseES支持这些复杂逻辑。但语法严谨。业务人员需要时间适应。

## 自然语言查询（NLQ）功能的独立验证方案

设计针对自然语言查询功能的独立测试用例，验证其准确性、覆盖场景及与KingbaseES原生SQL的差异。KingbaseES提供SQL编辑功能，自然语言查询需通过第三方工具或插件实现。需验证NLQ功能的准确率、响应时间及对复杂查询的支持度。

验证方案需关注以下方面：
1. <strong>准确率验证</strong>：输入自然语言查询请求，对比返回结果与预期SQL查询结果的一致性。
2. <strong>响应时间验证</strong>：测量NLQ工具将自然语言转换为SQL并执行所需的总时间。
3. <strong>复杂查询支持度验证</strong>：测试NLQ工具对子查询、外连接、笛卡尔积等复杂SQL逻辑的支持情况。
4. <strong>与KingbaseES原生SQL的差异验证</strong>：对比NLQ生成的SQL与手动编写的SQL在性能、执行计划上的差异。

由于KingbaseES提供SQL编辑功能，自然语言查询需通过第三方工具或插件实现，验证需聚焦于第三方工具或插件。业务人员不会写SQL，直接查询数据的替代方案验证（如低代码BI、NLQ中间件）。这些替代方案需要独立验证。验证方法包括：
- <strong>测试用例设计</strong>：准备涵盖简单查询、复杂查询、聚合查询、连接查询等场景的自然语言请求。
- <strong>数据准备</strong>：使用KingbaseES数据库中的测试数据，确保数据量级和分布具有代表性。
- <strong>执行与记录</strong>：执行NLQ请求，记录返回结果、响应时间、生成的SQL语句。
- <strong>结果对比</strong>：将NLQ返回结果与手动编写SQL的返回结果进行对比，计算准确率。
- <strong>性能分析</strong>：分析NLQ生成的SQL执行计划，评估性能差异。

验证NLQ功能时，需注意KingbaseES的SQL编辑功能支持语法高亮、代码自动补全、智能提示、SQL格式化、SQL执行等操作。这些功能可以辅助业务人员编写SQL。但NLQ功能需通过第三方工具实现。验证需明确第三方工具的名称、版本、配置等信息。

## 验证通过标准与常见误区排查

明确验证通过的具体指标，并指出在评估NLQ方案时容易出现的概念混淆或验证陷阱。

<strong>验证通过标准</strong>：
1. <strong>准确率</strong>：NLQ返回结果与预期SQL查询结果的一致性达到预定阈值（如95%以上）。
2. <strong>响应时间</strong>：NLQ工具将自然语言转换为SQL并执行所需的总时间在可接受范围内（如<5秒）。
3. <strong>复杂查询支持度</strong>：NLQ工具对子查询、外连接、笛卡尔积等复杂SQL逻辑的支持率达到预定阈值（如90%以上）。
4. <strong>性能差异</strong>：NLQ生成的SQL与手动编写的SQL在性能上的差异在可接受范围内（如<20%）。

<strong>常见误区排查</strong>：
1. <strong>概念混淆</strong>：将KingbaseES的SQL编辑功能误认为是NLQ功能。KingbaseES提供SQL编辑功能，支持语法高亮、代码自动补全、智能提示、SQL格式化、SQL执行等操作。这些功能表明其核心是辅助SQL编写而非替代。业务人员需掌握SQL语法。
2. <strong>验证陷阱</strong>：未验证第三方NLQ工具与KingbaseES的兼容性。验证需确保第三方工具与KingbaseES版本兼容。
3. <strong>性能误判</strong>：未考虑NLQ工具引入的额外开销。验证需测量NLQ工具将自然语言转换为SQL并执行所需的总时间。
4. <strong>复杂查询支持度不足</strong>：NLQ工具对子查询、外连接、笛卡尔积等复杂SQL逻辑支持度不足。验证需测试这些复杂查询的支持情况。

KingbaseES支持复杂的SQL逻辑如子查询、外连接、笛卡尔积等。这说明其SQL功能强大但语法严谨。业务人员需掌握SQL语法。NLQ功能需通过第三方工具实现。验证需关注第三方工具对复杂SQL逻辑的支持情况。

KingbaseES提供SQL编辑功能，支持语法高亮、代码自动补全、智能提示、SQL格式化、SQL执行等操作。这些功能可以辅助业务人员编写SQL。但无法替代SQL语法。业务人员需要学习SQL基础知识。这包括SELECT、INSERT、UPDATE、DELETE等DML语句。还需要了解子查询、外连接等复杂逻辑。KingbaseES支持这些复杂逻辑。但语法严谨。业务人员需要时间适应。

验证NLQ功能时，需注意KingbaseES的SQL编辑功能支持语法高亮、代码自动补全、智能提示、SQL格式化、SQL执行等操作。这些功能可以辅助业务人员编写SQL。但NLQ功能需通过第三方工具实现。验证需明确第三方工具的名称、版本、配置等信息。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
