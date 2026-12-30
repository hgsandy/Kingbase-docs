# 金仓数据库｜KingbaseES一库多模下对象状态如何在不同引擎间流转

![文章示意图](https://ewidget.top/media/bac99aaeedd83bdaa0f26364.png)

在 KingbaseES（KES）五模融合架构中，追踪一个 PL/SQL 函数对象在不同引擎间流转的过程，可以清晰展示数据库内核如何维持对象状态的一致性。该通用模型以**PL/SQL 函数对象**为核心，起始状态为**创建时的 VALID（有效）状态**，最终可观察状态为**依赖对象失效后的 INVALID（无效）状态**。通过依赖链的传递，对象状态在关系型存储与过程化引擎间同步变化。

## 对象创建与初始状态确立

KingbaseES 数据库内核支持向量、关系、文档、时序和空间等多种数据模型。其中，向量数据模型相关的类型、索引（HNSW/IVFFlat/DiskANN）与相似度检索能力由 KES Vector 组件提供。在这样统一的存储引擎中，模式对象将数据存储在文件中，而视图和序列等对象仅包含元数据 。KingbaseES 数据库在表空间中物理存储模式对象的数据，表空间可以包含来自不同模式的对象数据，而一个模式的对象也可以存储在不同的表空间中 。

对于 PL/SQL 对象（包括函数、存储过程、触发器、包、包体、对象类型、对象类型体和匿名块），其状态属性在创建时即被确立。匿名块即用即销，不具有状态属性；而其他具有状态属性的 PL/SQL 对象在创建时，需要根据编译结果设置相应的状态 。

以一个简单的函数对象为例，其创建过程如下：

```sql
\set SQLTERM /
CREATE OR REPLACE FUNCTION func_test1 RETURN INT IS
BEGIN
    INSERT INTO t1 VALUES(1,1);
    RETURN 1;
END;
/
\set SQLTERM ;
```

在创建 `func_test1` 时，KingbaseES 会检查其引用的关系对象 `t1` 是否存在且有效。若编译过程中无任何异常抛出，则该函数对象的状态被定义为 **VALID（有效）** 。此时，可以通过查询系统视图确认可观察证据：

```sql
SELECT status FROM USER_OBJECTS WHERE object_name = 'FUNC_TEST1';
```

输出结果确认为 `VALID`。这标志着对象在关系引擎（存储 `t1` 表）和过程化引擎（执行 `func_test1` 函数）间的初始连接已建立。

## 依赖链与状态蔓延机制

KingbaseES 通过系统表 `sys_depend` 存储数据库对象之间的依赖关系 。当被依赖对象（如表 `t1`）被删除或变为无效状态时，这种无效状态会蔓延至所有引用该对象的 PL/SQL 对象上 。

继续追踪 `func_test1` 对象。假设我们删除了它所依赖的表 `t1`：

```sql
DROP TABLE T1;
```

此时，关系引擎中的 `t1` 对象消失。依赖管理器检测到这一变化，并通过 `sys_depend` 表查找所有引用 `t1` 的对象。`func_test1` 被标记为受影响对象。

随后，查询 `func_test1` 的状态：

```sql
SELECT status FROM USER_OBJECTS WHERE object_name = 'FUNC_TEST1';
```

输出结果变为 `INVALID` 。这表明，尽管函数本身的代码未变，但由于其依赖的关系对象失效，函数对象的状态已自动更新为无效。这就是**状态蔓延**（Status Propagation）机制。

## 被动刷新与重新编译

当应用尝试调用处于 `INVALID` 状态的 `func_test1` 时，KingbaseES 会对其进行有效性检查 。若当前调用对象无效，则需要对其进行重新编译 。

重新编译过程中，数据库内核会再次检查依赖对象是否存在。由于 `t1` 已被删除，编译过程会发现错误。此时，对象的状态保持为 `INVALID`，并在调用时抛出异常提示 。

若重新编译过程中未发现异常（例如，我们重新创建了 `t1` 表），则对应对象的状态会被刷新为 **VALID（有效）** 并继续调用 。

值得注意的是，KingbaseES **暂不支持嵌套编译** 。这意味着，如果在创建对象时引用了数据库中已存在的无效对象，无法对其进行自动刷新操作 。这一限制在追踪对象状态时至关重要：对象的“已传送”（代码已定义）并不等同于“已可见”或“已生效”（状态为 VALID）。只有当依赖链完整且编译通过时，对象才真正可用。

## 互相引用导致的无效状态

KingbaseES 的依赖关系不仅限于单向引用。当出现两个 PL/SQL 对象互相引用的情况时，这两个对象也总会处于无效状态 。

例如，创建 `func_test1` 和 `func_test2`，其中 `func_test2` 调用 `func_test1`：

```sql
\set SQLTERM /
CREATE OR REPLACE FUNCTION func_test2 RETURN INT IS
a1 INT;
BEGIN
    a1 := func_test1();
    RAISE NOTICE '5';
    RETURN 1;
END;
/
\set SQLTERM ;
```

在创建 `func_test2` 时，它依赖于 `func_test1`。如果 `func_test1` 此时是无效的，`func_test2` 也会变为无效 。反之，如果 `func_test1` 依赖 `func_test2`，情况类似。这种互相引用导致编译无法通过，从而总是处于无效状态 。

## 状态追踪表

以下表格总结了 `func_test1` 对象在依赖链变化过程中的状态追踪：

| 阶段 | 对象标识 | 变化及可观察证据 |
|------|----------|------------------|
| 初始创建 | `func_test1` | 状态：`VALID`；证据：`SELECT status FROM USER_OBJECTS` 返回 `VALID`  |
| 依赖对象删除 | `func_test1` | 状态：`INVALID`；证据：`DROP TABLE T1` 后查询返回 `INVALID`  |
| 重新编译失败 | `func_test1` | 状态：`INVALID`；证据：调用时抛出异常，状态未恢复  |
| 互相引用 | `func_test1` & `func_test2` | 状态：`INVALID`；证据：互相引用导致编译无法通过  |

## 逆向核对与边界说明

从最终可观察结果 `INVALID` 逆向核对起点：
1.  **起点**：`func_test1` 被创建，状态为 `VALID` 。
2.  **变化**：依赖对象 `t1` 被删除 。
3.  **传播**：`sys_depend` 表检测到依赖断裂，状态蔓延至 `func_test1` 。
4.  **终点**：`func_test1` 状态变为 `INVALID` 。

这一过程清晰展示了 KingbaseES 如何在五模融合架构中维护对象状态的一致性。状态蔓延机制确保了当底层数据模型（如关系表）发生变化时，上层过程化对象（如函数）能够及时感知并进入待修复状态。

**边界说明**：
- **嵌套编译不支持**：KingbaseES 暂不支持嵌套编译，因此在创建对象引用数据库中已存在的无效对象时，无法对其进行刷新操作 。
- **动态 SQL 异常**：动态 SQL 中的异常不会在编译阶段抛出，也不会影响当前创建对象的有效性 。
- **对象类型状态**：对于对象类型（object type），声明要么创建成功，要么创建失败，创建成功就一定是有效的。但 body 即使创建成功，也可能是无效的 。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
