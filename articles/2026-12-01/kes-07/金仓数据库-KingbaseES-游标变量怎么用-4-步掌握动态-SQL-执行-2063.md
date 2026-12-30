# 金仓数据库｜KingbaseES 游标变量怎么用？4 步掌握动态 SQL 执行

你是否曾遇到过这样的开发困境：在编写存储过程时，需要处理的 SQL 语句在编译阶段根本无法确定？比如，查询的表名需要根据用户输入动态生成，或者过滤条件随着业务规则实时变化。面对这种“动态”需求，传统的静态 SQL 往往显得捉襟见肘，要么被迫拼接出脆弱且易受攻击的 SQL 字符串，要么陷入性能低下的循环逐行处理泥潭。

更令人头疼的是，当动态查询返回多行结果时，如何优雅地将这些结果集传递给其他模块或进行批量处理？很多开发者在尝试使用变量存储结果集时发现行不通，因为普通的变量只能容纳单行数据。这时候，你需要一种能够指向“结果集地址”的指针，而不仅仅是数据本身。这就是 KingbaseES 游标变量（Cursor Variable）登场的时刻。它不仅是动态 SQL 的搭档，更是解决复杂数据流处理问题的关键钥匙。

## 静态与动态的博弈：为什么需要游标变量？

在深入代码之前，我们先厘清一个核心概念：游标（Cursor）与游标变量（Cursor Variable）的区别。

你可以把**游标**想象成一张固定的“电影票”。票面上印好了具体的场次（SQL 语句），一旦打印出来（声明），它就锁定了一场特定的电影，不能中途换片。在 KingbaseES 中，静态游标在编译时就与特定的 SQL 语句绑定，无法在运行时改变其指向的查询。

而**游标变量**则更像是一个“通用播放器”。它本身不包含电影画面，只是一个容器或指针。你可以在运行时，往里面装入任何格式兼容的“电影”（SQL 查询结果集）。这种灵活性使得游标变量成为动态 SQL 执行的最佳伴侣。

在 KingbaseES 中，这种灵活性被进一步放大。你不再需要为每一个可能的查询变体编写独立的存储过程，而是可以通过一个统一的接口，动态地打开、读取和关闭不同的结果集。

## 4 步掌握动态 SQL 执行与游标变量

要真正掌握 KingbaseES 中的游标变量，尤其是配合动态 SQL 使用时，可以将其拆解为四个标准步骤：**声明、打开、获取、关闭**。这不仅是语法流程，更是资源管理的最佳实践。

### 第一步：声明游标变量

在 PL/SQL 代码中，你不能直接创建一个普通的变量来存储结果集。你需要定义一个 REF CURSOR 类型，然后声明该类型的变量。

KingbaseES 提供了两种类型的游标变量：

1.  **强类型（Strong REF CURSOR）**：指定了返回的具体行类型（RETURN return_type）。它更安全，因为编译器会检查查询返回的列是否与定义的类型匹配。
2.  **弱类型（Weak REF CURSOR）**：不指定返回类型，通常使用预定义的 `SYS_REFCURSOR`。它更灵活，可以关联任何查询，但需要在运行时确保类型兼容。

对于动态 SQL 场景，**弱类型游标变量**通常是首选，因为它允许你在 `OPEN FOR` 语句中传入任意复杂的 SQL 字符串。

```sql
DECLARE
    -- 定义弱游标变量类型
    TYPE weak_cursor_type IS REF CURSOR;
    -- 声明游标变量
    my_cursor weak_cursor_type;

    -- 定义接收数据的变量
    v_id INT;
    v_name VARCHAR(50);
BEGIN
    -- 后续步骤...
END;
```

### 第二步：动态打开（OPEN FOR）

这是游标变量发挥威力的核心步骤。与普通游标不同，游标变量必须使用 `OPEN ... FOR` 语句来打开。在动态 SQL 场景下，`FOR` 子句后面跟随的是一个**字符串表达式**，而不是固定的 SQL 语句。

KingbaseES 支持在 `OPEN FOR` 语句中使用 `USING` 子句来绑定变量，这不仅能解决 SQL 注入风险，还能提升执行效率。

```sql
-- 假设我们要动态查询某个表
sql_str := 'SELECT id, name FROM users WHERE age > :1 AND status = :2';

-- 动态打开游标，并绑定参数
OPEN my_cursor FOR sql_str USING 18, 'ACTIVE';
```

在这个过程中，KingbaseES 后端会解析该 SQL 字符串，分配资源，并定位到结果集的第一行之前。注意，`DECLARE` 命令本身不会将语句发送到后端，只有执行到 `OPEN` 时，真正的游标才会被创建。

### 第三步：循环获取（FETCH）

打开游标后，你需要从结果集中逐行提取数据。在 KingbaseES 中，这通过 `FETCH` 语句完成。

由于动态查询返回的结构可能在运行时才确定，使用弱类型游标时，你需要确保 `FETCH INTO` 的变量列表与动态 SQL 返回的列在数量和类型上严格匹配。

```sql
LOOP
    FETCH my_cursor INTO v_id, v_name;

    -- 检查是否还有数据
    EXIT WHEN my_cursor%NOTFOUND;

    -- 处理业务逻辑
    DBMS_OUTPUT.PUT_LINE('ID: ' || v_id || ', Name: ' || v_name);
END LOOP;
```

这里有一个关键的性能考量：对于大数据量结果集，游标逐行获取的性能通常低于 `BULK COLLECT` 一次性获取。但在处理极大量数据或需要逐行进行复杂逻辑判断时，游标变量提供了必要的流式处理能力。

### 第四步：关闭与资源释放

无论循环是否正常结束，当不再需要游标时，必须显式调用 `CLOSE` 语句。

```sql
CLOSE my_cursor;
```

关闭游标变量会释放与其关联的数据库资源（如内存缓冲区、锁等）。在 KingbaseES 中，关闭后的游标变量可以被重新打开，关联到另一个完全不同的 SQL 查询，这就是它被称为“变量”的原因——它像变量一样可以复用，但其值（指向的查询）是动态的。

## 深入分析：动态 SQL 与游标变量的底层协同

理解了“怎么用”，我们需要进一步理解“为什么这么设计”。

在数据库内核层面，SQL 执行分为编译时（Compile-time）和运行时（Run-time）。静态 SQL 在编译时就完成了语法分析、语义检查和执行计划生成。而动态 SQL 的 SQL 文本直到运行时才构成完整字符串，因此无法在编译期优化。

KingbaseES 通过 **EXECUTE IMMEDIATE** 和 **OPEN FOR** 两种机制处理动态 SQL：

1.  **单行/非查询动态 SQL**：使用 `EXECUTE IMMEDIATE`。它直接执行 SQL（如 INSERT, UPDATE, DELETE）或返回单行的 SELECT，不需要游标。
2.  **多行查询动态 SQL**：必须使用游标变量（或 `BULK COLLECT`）。因为结果集是动态生成的，数据库内核需要在运行时分配一个临时的结果集缓冲区，并通过游标指针来管理这个缓冲区的迭代。

**游标变量的本质是一个指针。**

在 KingbaseES 的 PL/SQL 引擎中，游标变量存储的是 SQL 工作区（SQL Work Area）的地址。当你执行 `OPEN my_cursor FOR 'SELECT ...'` 时，数据库内核：
1.  解析 SQL 字符串。
2.  生成执行计划。
3.  在共享内存或进程私有内存中开辟结果集缓冲区。
4.  将缓冲区的起始地址赋值给 `my_cursor` 变量。

这种设计允许你将游标变量作为**子程序参数**传递。你可以编写一个通用的数据处理函数，接收一个 `SYS_REFCURSOR` 作为输入，而无需关心该数据来自哪张表、经过什么过滤。这极大地提升了代码的复用性和模块化程度。

此外，KingbaseES 对 **DBMS_SQL** 包也提供了支持，允许通过过程化方式更细粒度地控制动态 SQL 的执行（如绑定变量、定义列描述等），但对于大多数应用开发场景，原生 PL/SQL 的游标变量语法已经足够强大且易用。

## 实践应用：在 KingbaseES 中的最佳实践

在实际项目中，如何高效且安全地使用游标变量？以下是基于 KingbaseES 特性的几点建议。

### 1. 利用强类型提升安全性

虽然弱类型（`SYS_REFCURSOR`）灵活，但在大型项目中，推荐使用**强类型游标**。

```sql
-- 定义一个强类型游标，明确指定返回结构
TYPE emp_cursor_type IS REF CURSOR RETURN employees%ROWTYPE;

-- 声明变量
emp_cv emp_cursor_type;

-- 打开时，如果 SQL 返回的列与 employees 表结构不匹配，
-- KingbaseES 会在运行时抛出异常，提前发现错误。
OPEN emp_cv FOR SELECT * FROM employees WHERE department_id = 10;
```

这种方式结合了动态 SQL 的灵活性和静态类型的编译/运行期检查，特别适合从 Oracle 等强类型数据库迁移而来的应用。电科金仓在 KingbaseES 中提供了对 Oracle PL/SQL 的兼容性支持，使得这类强类型游标在迁移过程中能够较好地对接。

### 2. 动态过滤与参数绑定

在构建通用报表或数据导出模块时，游标变量结合 `USING` 子句是最佳方案。

```sql
PROCEDURE export_data(p_table_name IN VARCHAR2, p_min_id IN INT) IS
    sql_stmt VARCHAR2(1000);
    rc SYS_REFCURSOR;
BEGIN
    -- 构建动态 SQL
    sql_stmt := 'SELECT * FROM ' || p_table_name || ' WHERE id > :min_id';

    -- 绑定参数，防止 SQL 注入
    OPEN rc FOR sql_stmt USING p_min_id;

    -- 处理结果...
    -- ...

    CLOSE rc;
END;
```

### 3. 资源管理与异常处理

游标是数据库资源，必须在 `EXCEPTION` 块中确保关闭。

```sql
BEGIN
    OPEN rc FOR 'SELECT ...';
    LOOP
        FETCH rc INTO ...;
        EXIT WHEN rc%NOTFOUND;
        -- 业务逻辑
    END LOOP;
EXCEPTION
    WHEN OTHERS THEN
        IF rc%ISOPEN THEN
            CLOSE rc;
        END IF;
        RAISE;
END;
```

KingbaseES 遵循 PL/SQL 标准的游标属性（如 `%ISOPEN`, `%FOUND`, `%NOTFOUND`），开发者应充分利用这些属性来管理流程。例如，在重新打开一个游标变量前，KingbaseES 的行为遵循 PL/SQL 标准，但显式关闭有助于更早释放锁和内存资源，特别是在高并发场景下。

### 4. 与 KingbaseES 高可用及运维体系的结合

在 KingbaseES 的主备集群架构中，游标变量的执行发生在应用连接的主库或备库上。由于游标操作涉及行锁（如果使用 `FOR UPDATE`）和结果集内存分配，在高并发场景下，合理的游标使用策略（如及时关闭、避免长事务持有游标）对系统稳定性至关重要。

金仓数据库的运维监控工具可以监控慢 SQL 和长时间运行的事务。如果游标使用不当（如忘记关闭导致游标泄漏），可能会在监控平台上表现为异常的连接占用或事务堆积。因此，结合运维监控工具的慢查询分析功能，定期审查存储过程中游标变量的生命周期管理，是保障数据库健康的重要手段。

## 结语

掌握 KingbaseES 游标变量的核心，在于理解它作为“动态结果集指针”的角色——通过声明、动态打开、循环获取、显式关闭四步，你将获得处理不确定数据结构的强大能力，同时借助 KingbaseES 对 Oracle 兼容生态的深度支持，让动态 SQL 的执行既灵活又安全。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
