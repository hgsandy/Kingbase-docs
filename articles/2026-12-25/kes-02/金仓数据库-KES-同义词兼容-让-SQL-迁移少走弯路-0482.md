# 金仓数据库 KES 同义词兼容，让 SQL 迁移少走弯路

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/9cdf4682-faf0-4693-a53e-e99246f7f765.webp)


当你面对一个庞大的遗留系统，准备将其迁移到国产数据库时，最让你头疼的往往不是底层存储引擎的替换，而是那些隐藏在应用代码深处的 SQL 语句。

尤其是当源数据库是 Oracle 时，<strong>同义词（Synonym）</strong> 就像一个个精心设计的“快捷方式”，它简化了对象访问，提高了安全性。然而，在迁移过程中，你是否曾因为一个看似简单的 `CREATE SYNONYM` 报错，而不得不逐行检查成百上千个存储过程？这种“由于兼容细节导致的迁移返工”，是许多 DBA 和开发者在异构迁移中必须跨越的鸿沟。

## 痛点：同义词迁移中的“隐形陷阱”

在传统的 Oracle 迁移场景中，同义词的使用非常普遍。开发者利用同义词屏蔽了底层表所在的模式（Schema）细节，使得 SQL 更加简洁。例如，在 Oracle 中，用户可以直接通过同义词访问其他模式下的表，而无需关心表的具体归属。

然而，当这种习惯直接复制到新的数据库环境中时，往往会出现意想不到的错误。

以金仓数据库（KingbaseES）为例，虽然它高度兼容 Oracle 语法，但在同义词的具体实现上，有着独特的逻辑。许多开发人员在迁移初期会直接沿用原有的 SQL 脚本，结果在创建同义词时频频报错。

> <strong>典型报错场景：</strong>
> 当你执行 `create synonym ps_t2 for t2;` 时，系统可能会抛出如下错误：
> `ERROR: missing or invalid synonym identifier, the current default schema is public.`

这个错误对于不熟悉金仓内部机制的人来说，简直是“天书”。为什么在 Oracle 中合法的语句，在金仓中却行不通？

问题的根源在于<strong>公有同义词与私有同义词的界定规则</strong>。在金仓数据库中，当创建同义词时，如果目标模式是 `public`，则必须显式添加 `PUBLIC` 关键字，否则系统会认为你试图在 `public` 模式下创建一个私有同义词，从而拒绝执行。

这种细微的语法差异，看似只是少写了一个关键字，但在实际迁移中，它意味着成千上万条 SQL 语句需要人工逐条修改。这不仅增加了迁移的工作量，更引入了大量的人为错误风险。

## 创新方案：KingbaseES 的同义词兼容策略

为了解决这一痛点，金仓数据库（KingbaseES）在同义词兼容性上做了深度的优化与设计。它不仅支持标准的 SQL 同义词操作，还针对 Oracle 生态提供了细粒度的兼容支持。

### 1. 明确的公有与私有同义词界定

在金仓 KES 中，同义词被明确划分为两类：<strong>公有同义词</strong>和<strong>私有同义词</strong>。

*   <strong>公有同义词</strong>：创建在 `public` 模式下，对所有用户可见。创建时必须使用 `CREATE PUBLIC SYNONYM` 语法。
*   <strong>私有同义词</strong>：创建在用户自己的模式下，仅对该用户或授权用户可见。

这种设计虽然与 Oracle 略有不同（Oracle 中用户即模式，公有同义词的概念略有差异），但金仓通过严格的语法约束，确保了数据库对象的安全性和访问的可控性。

### 2. 灵活的创建与替换机制

金仓 KES 提供了 `CREATE OR REPLACE SYNONYM` 命令，允许用户在同义词已存在的情况下，直接替换其定义，而无需先删除再创建。这一特性极大地简化了迁移过程中的脚本执行逻辑，避免了因对象已存在而导致的批量删除操作。

```sql
-- 创建或替换同义词
CREATE OR REPLACE SYNONYM myschema.mysynonym FOR target_table;
```

### 3. 跨库访问支持（DBLINK）

当数据库运行在 Oracle 兼容模式时，金仓 KES 还支持通过 `dblink` 引用远程数据库对象的同义词。这意味着，你可以为远程库中的表、视图、存储过程等创建本地同义词，从而实现透明的跨库访问。

```sql
-- 为通过 dblink 引用的远程对象创建同义词
SELECT * FROM dblink('link_name', 'SELECT * FROM remote_table') AS t(col1 type1, col2 type2);
```

### 4. 丰富的对象类型支持

金仓 KES 的同义词支持多种数据库对象，包括：

*   表（Table）
*   视图（View）
*   序列（Sequence）
*   存储过程（Stored Procedure）
*   函数（Function）
*   物化视图（Materialized View）
*   包（Package）

这种广泛的支持范围，确保了大多数常见的 SQL 迁移场景都能通过同义词机制平滑过渡。

## 体验对比：迁移前后的“确定感”

为了更直观地展示金仓 KES 在同义词兼容上的优势，我们来对比一下迁移前后的体验差异。

| 维度 | 迁移前（手动修改/适配） | 迁移后（金仓 KES 兼容支持） |
| :--- | :--- | :--- |
| <strong>语法适配</strong> | 需逐行检查 `CREATE SYNONYM` 语句，判断是否需加 `PUBLIC` | <strong>遵循 public 模式需显式添加 PUBLIC 关键字的规则</strong> |
| <strong>对象替换</strong> | 需先 `DROP SYNONYM` 再 `CREATE SYNONYM`，脚本复杂 | 支持 `CREATE OR REPLACE SYNONYM`，<strong>一步到位</strong> |
| <strong>跨库访问</strong> | 需编写复杂的视图或应用层代理 | 支持通过 `dblink` 直接创建同义词，<strong>透明访问</strong> |
| <strong>错误排查</strong> | 报错信息晦涩，需深入理解内部机制 | 错误提示明确，指向 `search_path` 或关键字缺失 |

### 场景还原：从“报错”到“顺畅”

<strong>场景一：在 Public 模式下创建同义词</strong>

*   <strong>错误做法</strong>：
    ```sql
    create synonym ps_t2 for t2;
    -- 报错：missing or invalid synonym identifier, the current default schema is public
    ```
*   <strong>正确做法</strong>：
    ```sql
    create public synonym ps_t2 for t2;
    -- 成功：CREATE SYNONYM
    ```

<strong>场景二：替换已存在的同义词</strong>

*   <strong>旧方式</strong>：
    ```sql
    drop synonym ps_t2;
    create synonym ps_t2 for new_t2;
    ```
*   <strong>金仓 KES 方式</strong>：
    ```sql
    create or replace synonym ps_t2 for new_t2;
    -- 成功：无需先删除，直接替换
    ```

通过这种体验上的优化，开发者不再需要花费大量时间去理解“为什么报错”，而是可以专注于业务逻辑的迁移。金仓 KES 通过明确的语法规则和灵活的命令支持，让迁移过程变得更加<strong>确定</strong>和<strong>可控</strong>。

## 用户价值：让迁移从“体力活”变成“技术活”

对于技术决策者和 DBA 而言，金仓 KES 的同义词兼容能力带来了显著的价值：

1.  <strong>降低迁移成本</strong>：通过提供 `CREATE OR REPLACE` 和明确的公有/私有同义词规则，减少了人工修改 SQL 脚本的工作量。迁移从繁琐的“体力活”变成了有章可循的“技术活”。
2.  <strong>提高迁移成功率</strong>：明确的错误提示和兼容的语法结构，降低了因语法细节导致的迁移失败风险。开发者可以更快地定位问题，而不是在报错信息中迷茫。
3.  <strong>增强应用可移植性</strong>：支持跨库同义词（DBLINK），使得应用在面对多源数据时，能够通过统一的同义词接口进行访问，提高了系统的灵活性和可移植性。
4.  <strong>保障数据安全</strong>：通过区分公有和私有同义词，金仓 KES 确保了数据库对象的访问权限得到严格管控。私有同义词仅在特定模式下可见，避免了敏感对象的不当暴露。

## 结语：细节之处见真章

数据库迁移从来不是一场简单的“复制粘贴”，而是一次对细节的极致考验。同义词，这个看似微不足道的数据库对象，却在迁移过程中扮演着“桥梁”的角色。

金仓 KES 通过对同义词语法的深度兼容和优化，不仅解决了迁移中的技术痛点，更提升了开发者的使用体验。它告诉我们，真正的兼容，不仅仅是语法的相似，更是对用户习惯的尊重和对技术细节的把控。

让 SQL 迁移少走弯路，从理解并善用每一个同义词开始。这不仅是技术的胜利，更是用户体验的胜利。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
