# 金仓数据库｜KingbaseES 中 Oracle 函数参数如何设置

![文章示意图](https://ewidget.top/media/cf2dfae679a431bedfba663d.png)

在从 Oracle 数据库迁移到金仓数据库（KingbaseES）的过程中，你或许会遇到一个具体的困惑：那些在 Oracle 里配置得明明白白的函数参数，搬到金仓后该怎么设置？特别是当业务逻辑高度依赖这些参数时，你是否担心迁移后功能会“水土不服”？

事实上，这并非一个无解的难题。金仓数据库在兼容 Oracle 生态与语法方面做了大量工作。理解这些参数的设置逻辑，不仅能帮你顺利完成迁移，还能让你在优化数据库性能时更加得心应手。本文将为你拆解在 KingbaseES 中管理函数参数的核心方法。

## 函数参数的两种配置方式

在 Oracle 中，函数或存储过程的参数行为通常由定义时的默认值决定，而更精细的控制（如函数执行时的搜索路径、权限检查等）则往往依赖会话级或函数级的设置。在 KingbaseES 中，这些逻辑被清晰地映射为两种主要机制：<strong>定义时默认值</strong>和 <strong>ALTER FUNCTION 设置</strong>。

### 1. 定义时的默认值

当你创建一个函数时，参数的默认值是最基础的设置。这通常体现在函数定义的代码中。例如，在 Oracle 中你可能这样写：

```sql
CREATE OR REPLACE FUNCTION my_func(p_id NUMBER DEFAULT 0) RETURN VARCHAR2 IS
BEGIN
  RETURN 'test';
END;
/
```

在迁移到 KingbaseES 时，这种语法通常可以直接兼容。你不需要在数据库层面进行额外的复杂配置，只需确保代码中的默认值符合 SQL 标准即可。这是最直观、最不容易出错的部分。

### 2. 使用 ALTER FUNCTION 进行高级设置

对于更复杂的参数行为，比如修改函数的搜索路径、设置执行权限、或者标记函数的依赖关系，金仓提供了 `ALTER FUNCTION` 语句。这允许用户在不重新编译函数的情况下调整其运行属性。

例如，如果你想调整一个函数的自动搜索路径，确保它在特定的模式下查找对象，你可以使用如下语句：

```sql
ALTER FUNCTION my_func(text) SET search_path TO admin, sys_temp;
```

这条语句的作用是，当 `my_func` 函数被执行时，数据库会自动将 `search_path` 设置为 `admin` 和 `sys_temp`。这意味着函数内部调用的其他对象（如表、视图）将优先在这些模式下查找。

<strong>为什么这很重要？</strong>

在复杂的业务系统中，不同的模块可能使用不同的模式（Schema）。通过 `SET search_path`，你可以确保函数在独立的环境中运行，避免因为全局搜索路径配置不当而导致找不到对象或调用错误的对象。

## 关键参数详解

在 `ALTER FUNCTION` 中，有几个关键参数需要特别注意。它们决定了函数在集群环境中的行为。

### `SET configuration_parameter FROM CURRENT`

这个参数允许你将执行 `ALTER FUNCTION` 时的参数当前值，保存为进入该函数时要应用的值。这对于需要函数执行时继承当前会话环境非常有用。

```sql
ALTER FUNCTION my_func(text) SET my_param FROM CURRENT;
```

### `RESTRICT`

为了符合 SQL 标准，`RESTRICT` 参数被保留，但在实际使用中通常被忽略。如果你从 Oracle 迁移代码时看到类似关键字，可以安全地忽略它，或者保留以确保兼容性。

### `SECURITY DEFINER` 与 `SECURITY INVOKER`

在 Oracle 中，存储过程的执行权限由 `AUTHID` 子句控制。在金仓中，这对应于 `SECURITY DEFINER` 和 `SECURITY INVOKER`。

- `SECURITY DEFINER`：函数以创建者的权限执行，类似于 Oracle 的 `AUTHID DEFINER`。
- `SECURITY INVOKER`：函数以调用者的权限执行，这是默认行为，类似于 Oracle 的 `AUTHID CURRENT_USER`。

修改这些属性后，通常无需重启数据库实例，新设置即可生效。

## 在 KingbaseES RAC 集群中的注意事项

如果你使用的是 KingbaseES RAC（共享存储集群），函数参数的设置逻辑与单机数据库基本一致，但有一些集群特有的背景需要考虑。

KingbaseES RAC 采用共享存储架构，具备稳定、高可用、高性能和高扩展特性。在 RAC 环境中，多个节点共享同一份存储数据，这意味着函数参数的设置对所有节点都是全局可见的。

### 参数设置的全局性

当你在一台节点上执行 `ALTER FUNCTION` 时，这个更改会立即反映在集群的所有节点上。你不需要在每个节点上分别执行命令。这是共享存储架构带来的核心优势之一。

### 备份与恢复的影响

在 RAC 集群中，备份和恢复操作通常通过 `sys_rman` 工具进行。函数参数的设置属于数据库对象定义的一部分，会被包含在逻辑备份中。当你从备份恢复数据时，函数的参数设置也会随之恢复，确保业务逻辑的一致性。

需要注意的是，`sys_rman` 的备份存储（Repo）通常配置为独立的存储位置，建议部署在共享存储或专用备份服务器上，而非直接依赖于每个 DB 节点作为 Repo 节点，以确保备份数据的独立性和安全性。

## 迁移最佳实践

从 Oracle 迁移到金仓数据库时，关于函数参数的设置，建议遵循以下步骤：

1.  <strong>识别依赖</strong>：首先，使用迁移评估工具（如 KES DTS）扫描你的 Oracle 数据库，识别出所有使用了复杂参数设置的函数。重点关注那些依赖 `search_path`、权限检查或特定会话参数的函数。

2.  <strong>语法转换</strong>：对于大多数 Oracle 函数定义，金仓数据库可以直接兼容。对于使用了 Oracle 特有参数或语法的函数，可能需要手动调整为标准的 SQL 语法。例如，将 Oracle 的 `AUTHID CURRENT_USER` 转换为金仓的 `SECURITY INVOKER`，将 `AUTHID DEFINER` 转换为 `SECURITY DEFINER`。

3.  <strong>测试验证</strong>：在迁移后，务必在测试环境中运行你的业务应用，验证函数参数的行为是否符合预期。特别是要检查 `search_path` 的设置是否导致了对象解析错误。

4.  <strong>文档记录</strong>：记录所有经过修改的函数参数设置，以便后续维护。金仓数据库提供了完善的元数据视图，你可以查询 `pg_proc` 等系统表来查看函数的当前设置。

## 常见问题解答

### Q：如果函数参数设置错误导致报错，该如何排查？

A：首先检查函数的定义，确认参数类型和默认值是否正确。其次，检查 `ALTER FUNCTION` 的设置，特别是 `search_path` 和权限设置。最后，查看数据库日志，获取具体的错误信息。在金仓数据库中，你可以通过 `SHOW ALL` 命令查看当前的参数设置，帮助定位问题。

### Q：KingbaseES RAC 集群中，函数参数的设置是否会影响性能？

A：函数参数的设置本身对性能影响极小。然而，不正确的 `search_path` 设置可能导致数据库在解析对象时需要额外的查找时间，从而轻微影响性能。建议根据业务需求，将 `search_path` 设置为最常用的模式，以减少查找开销。

### Q：迁移后，是否需要重启数据库实例才能使函数参数设置生效？

A：大多数 `ALTER FUNCTION` 的设置是即时生效的，无需重启数据库实例。在 RAC 集群中，这些更改会立即对所有节点生效。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
