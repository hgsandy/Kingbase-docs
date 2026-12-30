# 金仓数据库 MySQL 自增列迁移与适配指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/4566c587-93b2-4a68-8a5b-a9db0f5c5ff6.webp)


你是否在深夜面对迁移工具生成的脚本时感到困惑：明明在 MySQL 中自增列跑得好好的，为什么迁移到金仓数据库（KingbaseES）后，数据要么重复，要么断号？

在传统的数据库迁移项目中，自增列（Auto Increment）往往是引发数据错位的“隐形地雷”。对于习惯了 MySQL 的开发者而言，迁移到国产数据库时，不仅要关注数据能否搬过去，更要确保业务逻辑中的 ID 生成机制不发生偏移。

## 迁移前的核心挑战：自增列的本质差异

自增列不仅仅是数据库的一个属性，它背后涉及到序列（Sequence）的生成机制、事务隔离级别以及并发控制。在 MySQL 中，自增主键通常与主键索引紧密绑定，而在 KingbaseES 中，其实现机制更接近于 PostgreSQL 的序列对象。

这种底层实现的差异，直接导致了迁移时可能出现的问题：

1.  <strong>初始值不一致</strong>：迁移工具可能仅复制了表数据，却未正确重置目标端的自增起始值，导致新插入数据与历史数据冲突。
2.  <strong>并发竞争</strong>：在高并发场景下，如果自增列的实现未考虑事务隔离，可能出现主键冲突。
3.  <strong>数据类型映射</strong>：MySQL 的 `BIGINT AUTO_INCREMENT` 在 KingbaseES 中需要映射为 `BIGINT` 配合序列使用，而非简单的类型拷贝。

## 概念解析：KingbaseES 中的“自增”是如何实现的？

在深入迁移细节之前，我们需要明确 KingbaseES 处理自增列的技术原理。

### 序列（Sequence）是核心

在 KingbaseES（兼容 PostgreSQL 生态）中，所谓的“自增”并非像某些嵌入式数据库那样硬编码在表结构中，而是通过独立的<strong>序列对象</strong>来实现。

你可以将序列想象成一个<strong>“全局计数器”</strong>。
- 当你创建一张带有自增主键的表时，KingbaseES 实际上创建了两个对象：
    1.  <strong>表对象</strong>：存储数据。
    2.  <strong>序列对象</strong>：负责生成唯一的数字。
- 表的自增列默认值被设置为 `nextval('序列名')`，即每次插入时，去序列里取下一个数。

### 为什么这种设计更安全？

因为序列是独立的，它可以被多个表共享，也可以独立于表存在。这意味着：
- <strong>断号恢复更容易</strong>：如果某次批量插入失败，序列可以手动调整到正确位置，而不需要重做整个表。
- <strong>跨表共享 ID</strong>：你可以让订单表和日志表共用同一个序列，确保全局唯一 ID。

## 深入分析：迁移过程中的三个关键步骤

迁移 MySQL 自增列到 KingbaseES，核心在于<strong>“对象迁移”</strong>与<strong>“数据校验”</strong>的分离。根据金仓官方迁移最佳实践，迁移必须遵循严格的顺序，否则会导致后续步骤受阻。

### 1. 数据库与用户迁移（基础环境）

在迁移数据之前，必须先在 KingbaseES 中创建与源 MySQL 同名的数据库和用户。

- <strong>字符集一致性</strong>：这是数据完整性的基石。KingbaseES 的字符集配置必须与 MySQL 保持一致，特别是对于包含中文、生僻字或特殊符号的场景。
- <strong>权限对齐</strong>：确保迁移用户具备创建表、序列的权限，以及后续对自增列的 `USAGE` 权限。

### 2. 对象迁移：结构先行

使用迁移工具（如 KDTS）迁移表结构时，自增列的处理是关键。

- <strong>类型映射</strong>：MySQL 的 `AUTO_INCREMENT` 属性在迁移到 KingbaseES 时，会被转换为 `DEFAULT nextval('序列名')`。
- <strong>序列创建</strong>：迁移工具会自动创建对应的序列对象，并设置初始值。

<strong>注意</strong>：如果迁移工具配置不当，可能会遗漏序列的创建，或者将自增列错误地迁移为普通列，导致后续插入数据时必须手动指定 ID，破坏应用逻辑。

### 3. 数据迁移：增量同步与校验

对于大规模数据，通常采用<strong>离线迁移 + 在线同步</strong>的策略。

- <strong>离线迁移</strong>：使用 KDTS（Kingbase Data Transformation Service）进行全量数据搬迁。KDTS 支持智能转换，能够自动识别自增列并处理序列的初始值。
- <strong>在线同步</strong>：在业务割接前，使用 Kingbase FlySync（KFS）进行增量数据同步，确保源端 MySQL 与目标端 KingbaseES 的数据最终一致。

<strong>KFS 是独立于数据库运行的数据同步软件，专注于数据的实时同步与迁移，而非业务数据存储与查询平台。</strong>

## 实践应用：KingbaseES 中的自增列适配指南

在实际项目中，如何确保自增列迁移后的稳定运行？以下结合 KingbaseES 的最佳实践，提供具体操作建议。

### 步骤一：迁移前评估与工具配置

在使用 KDTS 进行迁移前，建议先进行迁移评估。

1.  <strong>启动 KDTS（Kingbase Data Transformation Service）</strong>：
    在迁移任务管理中，新建 MySQL 到 KingbaseES 的迁移任务。
2.  <strong>配置数据源</strong>：
    - <strong>源端</strong>：配置 MySQL 连接信息（主机、端口、数据库名）。
    - <strong>目标端</strong>：配置 KingbaseES 连接信息。
3.  <strong>对象选择</strong>：
    确保勾选需要迁移的表，特别是包含自增主键的表。

### 步骤二：处理自增列的初始值

迁移完成后，最常见的错误是<strong>“序列初始值小于表中的最大 ID”</strong>。

- <strong>问题现象</strong>：插入新数据时，提示主键冲突。
- <strong>原因</strong>：迁移工具可能未正确计算序列的 `nextval` 初始值。
- <strong>解决方案</strong>：
    在 KingbaseES 中，你可以手动修正序列的初始值。

    ```sql
    -- 查看当前序列的最大值
    SELECT last_value FROM 序列名;

    -- 查看表中自增列的最大值
    SELECT MAX(自增列名) FROM 表名;

    -- 如果序列值小于表最大值，重置序列
    SELECT setval('序列名', (SELECT MAX(自增列名) FROM 表名));
    ```

    在 KingbaseES 中，你可以通过 `setval` 函数轻松调整序列的起点，确保新插入的数据 ID 大于历史最大值。

### 步骤三：应用程序适配

对于使用 ORM 框架或嵌入式 SQL 的应用程序，通常无需修改代码，因为 KingbaseES 兼容 PostgreSQL 生态与语法，对 `AUTO_INCREMENT` 的语义支持良好。

- <strong>JDBC 驱动</strong>：确保使用兼容 KingbaseES 的 JDBC 驱动。
- <strong>插入语句</strong>：在应用代码中，插入语句无需指定自增列，由数据库自动处理。

    ```sql
    -- 正确做法：不指定自增列
    INSERT INTO users (name, email) VALUES ('张三', 'zhangsan@example.com');

    -- 错误做法：手动指定 ID，可能导致冲突
    -- INSERT INTO users (id, name, email) VALUES (100, '张三', 'zhangsan@example.com');
    ```

### 步骤四：数据校验与一致性检查

迁移完成后，必须进行数据校验。

1.  <strong>行数校验</strong>：对比源端 MySQL 和目标端 KingbaseES 的表行数。
2.  <strong>ID 范围校验</strong>：检查自增列的最小值和最大值是否一致。
3.  <strong>业务逻辑测试</strong>：在测试环境中，模拟高并发插入场景，验证自增列是否会出现冲突或断号。

<strong>KFS（Kingbase FlySync）在此阶段可提供实时数据校验能力，辅助确保源端与目标端数据同步的准确性。</strong>

## 常见问题与优化建议

### Q：迁移后，自增列从 1 开始，而不是从最大值继续？

A：这通常是因为迁移工具未正确迁移序列的初始值。你可以使用 `setval` 函数手动修正序列值，使其大于表中现有最大 ID。

### Q：高并发下，自增列是否会出现重复 ID？

A：在 KingbaseES 中，自增列基于序列实现，序列本身是线程安全的，不会出现重复 ID。但如果应用层存在缓存或重试机制，可能导致业务逻辑上的“重复”感知，需从应用层排查。

### Q：如何优化自增列的性能？

A：
- <strong>索引优化</strong>：自增主键通常伴随聚集索引，确保索引选择合理。
- <strong>批量插入</strong>：使用批量插入而非逐条插入，减少序列调用的开销。
- <strong>参数调整</strong>：适当调整 `work_mem` 等参数，提升排序和哈希操作的性能。

## 结语

MySQL 自增列迁移到金仓数据库，核心在于理解 KingbaseES 基于序列的实现机制，并通过 KDTS 和 KFS 等工具确保对象与数据的一致性。掌握 `setval` 等关键操作，即可轻松应对迁移中的自增列挑战。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
