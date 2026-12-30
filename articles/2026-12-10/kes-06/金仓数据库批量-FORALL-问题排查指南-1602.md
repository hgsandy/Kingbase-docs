# 金仓数据库批量 FORALL 问题排查指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c17c9969-9fc7-49a0-ab5d-e801037df5d0.webp)


在数据库开发中，你是否遇到过这样的场景：一段在业务逻辑中看似正常的循环插入代码，在数据量小的时候运行飞快，可一旦数据量增大，系统响应就开始变慢，甚至直接导致数据库连接超时？很多时候，我们习惯性地使用 FOR LOOP 逐条发送 SQL，却忽略了这种“逐个击破”的方式在批量操作时会带来巨大的网络开销和上下文切换成本。

当你发现批量操作的性能瓶颈时，通常是因为 PL/SQL 引擎与 SQL 引擎之间的交互过于频繁。每一次循环都意味着一次 SQL 解析、执行计划生成和结果返回，这种频繁的“往返”在大数据量下是致命的。那么，如何从“逐条发送”进化到“批量发送”，从而彻底解决这类性能瓶颈呢？

## 从“逐条发送”到“批量发送”

在 KingbaseES 数据库中，FORALL 语句正是为了解决上述痛点而生的批量 SQL 功能。

要理解 FORALL，我们不妨把数据库想象成一个繁忙物流中心。如果你使用传统的 FOR LOOP 循环来插入数据，就像是每有一个包裹（数据行），你就单独去一趟仓库（数据库引擎）登记入库。如果有 1000 个包裹，你就得跑 1000 趟。而 FORALL 语句则是把这些包裹一次性打包成一个大包裹，只去一趟仓库，批量完成所有入库操作。

这种“打包”的方式，将原本分散在 PL/SQL 引擎中的多条 DML 语句，合并为一次发送给 SQL 引擎的操作。虽然 FOR LOOP 可以在循环体内写多条不同的 SQL，但 FORALL 专注于处理同一类操作（如批量插入、批量更新、批量删除）在不同数据值上的执行。

在 KingbaseES 中，你可以通过 `FORALL` 语法来替代传统的循环结构。它通常比等效的 FOR LOOP 语句快得多，特别是在处理数千甚至数万条数据时，性能优势更为显著。

## 深入理解 FORALL 的底层逻辑

从技术原理层面看，FORALL 的核心价值在于减少了 PL/SQL 与 SQL 引擎之间的上下文切换次数。

在传统的 FOR LOOP 中，每一条 DML 语句（如 INSERT、UPDATE、DELETE）都需要经过 PL/SQL 引擎的解析，然后发送到 SQL 引擎执行，最后结果返回给 PL/SQL 引擎。这种频繁的交互会产生大量的系统开销。而 FORALL 语句允许你将这些操作合并，仅通过一次交互完成所有数据的处理。

具体来说，FORALL 语句的语法结构包括索引变量、边界子句以及 DML 语句。索引变量用于遍历集合，边界子句定义了遍历的范围，而 DML 语句则是实际执行的操作。关键在于，DML 语句中的值必须来自现有的填充集合，这些值在 VALUES 和 WHERE 子句中会被替换。

需要注意的是，FORALL 语句需在数据库服务端执行的 PL/SQL 块中使用。这是因为它依赖于数据库内核的批量绑定机制。

KingbaseES 支持多种集合遍历方式，包括连续索引、稀疏索引以及通过 `VALUES OF` 子句指定的特定索引。这种灵活性使得开发者可以根据实际业务需求，选择最合适的遍历策略。

## 实战中的异常处理与性能监控

在实际项目中，批量操作往往伴随着异常处理的需求。如果批量插入中的一条数据违反约束，是全部回滚，还是跳过错误数据继续执行？

KingbaseES 提供了 `SAVE EXCEPTIONS` 子句来增强批 DML 在发生异常时的处理能力。当某些 DML 语句执行失败时，PL/SQL 不会立即引发异常，而是将错误信息保存在隐式游标属性 `SQL%BULK_EXCEPTIONS` 中，并允许 FORALL 语句继续处理剩下的 DML 语句。

例如，如果一条 FORALL SAVE EXCEPTIONS 语句运行了 100 条 DML 语句，而第 10 条和第 64 条失败，那么 `SQL%BULK_EXCEPTIONS.COUNT` 将为 2，分别记录了失败语句的索引和错误代码。这种延迟处理异常的方式，使得批量操作更加健壮，能够容忍部分数据异常而不中断整体流程。

此外，获取受 FORALL 语句影响的行数也是排查问题的重要手段。通过隐式游标属性 `SQL%BULK_ROWCOUNT`，你可以获取每个 DML 语句影响的行数，类似于一个关联数组。而 `SQL%ROWCOUNT` 则提供了受影响的总行数。

在 KingbaseES 中，你可以通过以下代码片段来利用这些属性进行性能监控和异常处理：

```sql
DECLARE
  TYPE id_table IS TABLE OF NUMBER INDEX BY PLS_INTEGER;
  ids id_table;
  e_insert EXCEPTION;
  PRAGMA EXCEPTION_INIT(e_insert, -20000);
BEGIN
  -- 假设 ids 集合已填充
  FORALL i IN INDICES OF ids SAVE EXCEPTIONS
    INSERT INTO student (id, name) VALUES (ids(i), 'Name_' || i);
EXCEPTION
  WHEN e_insert THEN
    FOR i IN 1 .. SQL%BULK_EXCEPTIONS.COUNT LOOP
      DBMS_OUTPUT.PUT_LINE('Error on element: ' || SQL%BULK_EXCEPTIONS(i).ERROR_INDEX);
      DBMS_OUTPUT.PUT_LINE('Error code: ' || SQL%BULK_EXCEPTIONS(i).ERROR_CODE);
    END LOOP;
END;
```

在大规模数据迁移或 ETL 场景中，这种批量处理方式结合[金仓提供的 KES DTS](https://www.kingbase.com.cn/solution/details_659_30349.html)（Kingbase Data Transformation Service）迁移工具，可以显著提升数据导入效率。KES DTS 支持异构数据库对象与数据迁移，可与数据库内部批量处理技术配合使用，确保迁移过程的稳定性和高效性。

## 常见问题与排查建议

在实际应用中，开发者可能会遇到一些与 FORALL 相关的问题。例如，如何确定 FORALL 语句的边界？如何处理稀疏集合？

FORALL 语句的边界子句引用了稀疏集合时，要找到导致 DML 语句失败的集合元素，必须逐个遍历元素，直到找到索引为 `SQL%BULK_EXCEPTIONS(i).ERROR_INDEX` 的元素。如果 FORALL 语句使用 `VALUES OF` 子句将指针集合引用到另一个集合，则必须找到索引为 `SQL%BULK_EXCEPTIONS(i).ERROR_INDEX` 的另一个集合的元素。

此外，FORALL 语句中的 DML 语句可以引用多个集合，但性能优势仅适用于使用 FORALL 索引变量作为索引的集合引用。这意味着，如果集合索引不连续，或者使用了复杂的表达式作为索引，性能提升可能会打折扣。

建议在实际项目中，优先使用连续索引的集合，并避免在 FORALL 语句中使用过于复杂的索引表达式。同时，对于大规模数据操作，建议先在小批量数据上进行测试，验证批量处理的正确性和性能，然后再应用到生产环境。

在 KingbaseES 中，你可以通过启用性能监控工具，实时监控批量操作的执行计划和资源消耗，从而进一步优化 FORALL 语句的使用效果。

## 结语

FORALL 语句是金仓数据库批量 SQL 优化的重要工具，通过减少上下文切换和批量绑定，显著提升了批量数据操作的性能。合理运用 FORALL 及其异常处理机制，可以帮助开发者构建更高效、更健壮的数据库应用。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
