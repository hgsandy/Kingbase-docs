# 金仓数据库｜KingbaseES Oracle 兼容模式关键参数设置指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/857d0eb3-5929-4d22-b0fa-b8fb542f6d47.webp)


当你接手一个从 Oracle 迁移到金仓数据库的任务时，最头疼的往往不是数据搬过去，而是跑起来后那些“微妙”的报错。明明 SQL 语句没写错，为什么 Oracle 里能查出来的数据，到了金仓数据库（KingbaseES）里就报错？或者，为什么原本 10 个字符的字段，现在存进去的数据长度对不上？

这通常不是金仓数据库坏了，而是“方言”没对齐。

Oracle 和 KingbaseES 虽然都遵循 SQL 标准，但在底层对字符串长度、日期格式、甚至保留关键字的处理上，有着各自的历史习惯。为了让业务系统能“平滑”地过渡，KingbaseES 提供了强大的 Oracle 兼容模式。但这就像把一部老式汽车开上高速公路，除了换引擎，你还需要调整悬挂高度和方向盘灵敏度。

本文将为你拆解在 KingbaseES 中，那些决定兼容成败的关键参数。

## 核心开关：让数据库“说”Oracle 的话

要让 KingbaseES 具备 Oracle 兼容能力，第一步不是写代码，而是配置数据库的“灵魂开关”。

在创建数据库实例时，你必须在初始化阶段明确指定兼容模式。这就像是给数据库设定一个“人格”。

在 Windows 环境下部署 KingbaseES 时，如果你使用安装向导，需要在配置实例参数环节，将 <strong>兼容模式（Mode）</strong> 选为 <strong>Oracle</strong> [461941.png](https://docs.kingbase.com.cn/uploads/0038e402-f435-4a2d-8aa8-6aea511709b2.png)。

如果你是在 Linux 容器环境中部署，核心参数则是通过环境变量 `DB_MODE=oracle` 来传递 [KB2-CKB-S4-00085]。

这一步至关重要。如果选错模式，后续所有的参数调整都将无效。因为不同的兼容模式（如 PG 模式、MySQL 模式）对应着完全不同的内核行为逻辑。选中 Oracle 模式，只是拿到了“入场券”，接下来要做的，是让金仓数据库的细节行为尽可能贴近 Oracle 的习惯。

## 字符串长度：最容易被忽视的“隐形坑”

在 Oracle 迁移中，最经典的报错莫过于“数据截断”或“长度不匹配”。这通常源于对 `char` 类型字段长度单位的理解差异。

在 Oracle 中，`char` 类型的长度默认是按 <strong>字符（char）</strong> 计算的。也就是说，一个 `char(10)` 可以存 10 个汉字，也可以存 10 个英文字母。

而在标准的 PostgreSQL 生态（以及金仓的默认 PG 模式）中，字符串长度默认是按 <strong>字节（byte）</strong> 计算的。一个 `char(10)` 在 UTF-8 编码下，可能只能存 3 个汉字（因为一个汉字占 3 个字节）。

如果直接迁移，原本能存 10 个汉字的字段，在金仓里可能只能存 3 个，剩下的就被截断了，或者因为长度不够导致应用报错。

<strong>解决方案：</strong>

你需要调整 KingbaseES 的一个关键参数：`nls_length_semantics`。

1.  <strong>参数作用</strong>：设定 `char` 类型字段默认单位是 *byte* 还是 *char*。
2.  <strong>设置建议</strong>：为了与 Oracle 保持一致，建议将其设置为 `char` [KB2-PRD-KES-V9R2C16-00805]。
3.  <strong>效果</strong>：设置后，金仓数据库中 `char` 类型的最大长度将以字符为单位计算。例如，标识符最大长度也将遵循此规则，确保与 Oracle 的 63 个字符限制对齐 [KB2-PRD-KES-V9R2C16-00805]。

> <strong>注意</strong>：这个参数通常在会话级或实例级配置。在迁移准备阶段，务必确认目标库 KingbaseES 的参数与源 Oracle 库的 `NLS_LENGTH_SEMANTICS` 设置一致 [KB2-PRD-KES-V9R2C16-00805]。

## 日期与空值：让数据“长得”更整齐

除了长度，数据的“长相”也是迁移中的重灾区。

### 1. 日期格式的“隐形转换”

在 Oracle 中，如果你插入一个字符串如 `'2023-10-01'`，Oracle 会根据会话的 `NLS_DATE_FORMAT` 自动尝试将其转换为日期。如果格式不对，就会报错。

在默认的 PG 模式下，KingbaseES 可能不会这么“贴心”地自动转换，或者转换逻辑不同。

<strong>关键参数：`ora_style_nls_date_format`</strong>

-   <strong>作用</strong>：当设置为 `on` 时，日期时间的隐式输入与输出字符串格式，才会使用参数 `nls_date_format`、`nls_timestamp_format` 等的配置 [KB2-CKB-S1-00109]。
-   <strong>建议</strong>：开启此参数，可以让 KingbaseES 像 Oracle 一样，尊重你设定的日期格式习惯，减少因格式不匹配导致的插入失败 [KB2-CKB-S1-00109]。

### 2. 空字符串的“生死存亡”

在 Oracle 中，空字符串 `''` 被视为 `NULL`。这是 Oracle 的一个著名特性。

在标准的 SQL 标准中，空字符串和 `NULL` 是两个不同的概念。

<strong>关键参数：`ora_input_emptystr_isnull`</strong>

-   <strong>作用</strong>：控制输入空字符串时的处理措施。
    -   `on`：将输入的空字符串作为 `NULL` 值处理（符合 Oracle 习惯） [KB2-CKB-S1-00109]。
    -   `off`：不处理，保留空字符串为空字符串 [KB2-CKB-S1-00109]。
-   <strong>建议</strong>：如果你的应用代码中大量使用了空字符串判断，建议开启此参数，以避免 `''` 和 `NULL` 混用带来的逻辑错误 [KB2-CKB-S1-00109]。

## 高级开关：函数、关键字与 OID

对于更复杂的业务系统，还有一些“硬核”参数需要关注。

### 1. 保留关键字的“冲突”

Oracle 和 KingbaseES 都有一些保留关键字（如 `level`, `order`, `user` 等）。在某些情况下，Oracle 允许你在未加引号的情况下使用某些关键字作为标识符，而 KingbaseES 可能会报错。

<strong>关键参数：`exclude_reserved_words`</strong>

-   <strong>作用</strong>：在 Oracle 模式下使用 KingbaseES 的保留关键字时，是否需要设置此参数项 [KB2-PRD-KES-V9R2C16-00092]。
-   <strong>建议</strong>：如果遇到关键字冲突，查阅 KingbaseES 的 Oracle 系统配置文档，根据具体关键字设置排除列表 [KB2-PRD-KES-V9R2C16-00092]。

### 2. OID 伪列的支持

在旧版本的 Oracle 迁移中，有些应用可能依赖 OID（对象标识符）伪列。

<strong>关键参数：`default_with_oids`</strong>

-   <strong>作用</strong>：OID 伪列开关。开启时，新创建的表会包含 OID 列 [KB2-PRD-KES-V9R2C16-00804]。
-   <strong>现状</strong>：KingbaseES 在 Oracle 兼容模式下，对 OID 的支持情况需参考具体版本文档 [KB2-PRD-KES-V9R2C16-00804]。目前金仓数据库支持 OID 伪列功能 [CLM-ade85c51f2496600]，但在现代开发中，通常建议避免依赖 OID，而是使用主键。

### 3. 函数多态与列名大小写

-   <strong>`ora_forbid_func_polymorphism`</strong>：是否禁用函数多态。开启后，同模式下不能创建同名的函数或存储过程，这有助于避免与 Oracle 中严格的函数重载规则冲突 [KB2-CKB-S1-00109]。
-   <strong>`enable_upper_colname`</strong>：开关打开，查询结果的列名将转换为大写。这在 Oracle 模式下非常有用，因为 Oracle 默认将未加引号的标识符转为大写 [KB2-CKB-S1-00109]。

## 配置与管理：在哪里改？

知道了参数，怎么改？金仓数据库提供了灵活的配置途径。

1.  <strong>全局配置</strong>：修改数据库实例 `data` 目录下的 `kingbase.conf` 文件。这是最彻底的方式，所有新会话都会继承这些设置 [KB2-PRD-KES-V9R2C16-00804]。
2.  <strong>初始化配置</strong>：在创建数据库实例时直接指定。这适合新建库的场景 [KB2-PRD-KES-V9R2C16-00804]。
3.  <strong>会话级配置</strong>：在用户登录后的 SQL 会话中，使用 `SET` 命令动态调整。这适合临时调试或针对特定用户的兼容调整 [KB2-PRD-KES-V9R2C16-00804]。

<strong>建议</strong>：对于生产环境的迁移，推荐在 `kingbase.conf` 中进行全局配置，以确保行为的一致性。

## 结语

Oracle 兼容模式的参数设置，本质上是金仓数据库在“标准 SQL 行为”与“Oracle 历史习惯”之间寻找平衡。

你不需要记住所有参数。核心记住三点：
1.  <strong>初始化时选对模式</strong>：这是地基。
2.  <strong>字符集长度要一致</strong>：`nls_length_semantics` 设为 `char`，避免数据截断。
3.  <strong>空值与日期要兼容</strong>：`ora_input_emptystr_isnull` 和 `ora_style_nls_date_format` 酌情开启，减少数据格式报错。

通过这些关键参数的微调，你可以让 KingbaseES 更好地承载从 Oracle 迁移来的业务系统，让迁移过程更加平滑、可控。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
