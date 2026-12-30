# 金仓数据库｜金仓KES数据库如何设置Oracle NLS字符集参数

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/4f3b18ad-f1fc-4042-8a67-62d8c17d497d.webp)


在处理跨数据库迁移或应用平滑升级时，你是否遇到过这样的困惑：明明数据库里存的是中文字符，为什么在报表里显示成了乱码？或者在从Oracle迁移至金仓数据库时，发现原本正常的字符串长度计算出现了偏差，导致业务逻辑报错？这往往不是数据本身的问题，而是底层字符集（NLS）参数配置没有对齐造成的。

对于业务人员和技术入门者而言，数据库的字符集参数听起来可能有些晦涩，但它们直接决定了你能否正确地“看懂”和“存储”数据。电科金仓（原人大金仓）的[KingbaseES数据库在兼容Oracle环境时](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/Config_Mgmt/)，提供了一系列细致的NLS参数配置。正确设置这些参数，能确保你在进行数据迁移或混合部署时，文本数据的一致性得到保障，避免因存储单位（字节 vs 字符）或排序规则不同而产生的隐形故障。

## 理解NLS参数与字符集的基础概念

在深入配置之前，我们需要先搞清楚什么是NLS（National Language Support，国家语言支持）参数以及字符集。简单来说，字符集就像是数据库的“字典”，决定了数据库能识别哪些符号，比如是只认识英文字母，还是能同时处理中文、日文等复杂字符。而NLS参数则像是字典的“使用说明书”，它告诉数据库在显示、排序和存储这些字符时，应该遵循什么样的规则。

KingbaseES数据库支持各种字符集，包括单字节字符集（如ISO 8859系列）和多字节字符集（如UTF-8、EUC等）。默认情况下，字符集是在使用`initdb`初始化KingbaseES数据库集簇时选择的。例如，可以通过`./initdb -E UTF-8`将缺省字符集设置为UTF-8。这意味着，如果你希望数据库支持全球通用的多语言文本，UTF-8通常是首选，因为它能涵盖绝大多数语言的字符。

然而，仅仅设置好字符集是不够的。特别是在从Oracle迁移至金仓数据库的场景中，Oracle有一套独特的NLS参数体系。如果KingbaseES中的相关参数与Oracle不一致，即便字符集都是UTF-8，也可能出现数据展示异常。因此，理解这些参数背后的逻辑，是成功迁移的第一步。

## 关键NLS参数详解：nls_length_semantics

在KingbaseES中，与Oracle兼容性最紧密、也最容易引发问题的参数之一是`nls_length_semantics`。这个参数决定了`CHAR`类型字段默认是以“字节（byte）”为单位还是以“字符（char）”为单位。

在Oracle数据库中，`NLS_LENGTH_SEMANTICS`参数由数据库参数决定，它影响了字符类型字段的存储方式。而在KingbaseES中，系统参数`nls_length_semantics`的缺省值是"CHAR"。这意味着，如果你不进行修改，金仓数据库会默认以字符为单位来限制`CHAR`类型字段的长度。此外，标识符的最大长度也以此值为单位：如果设为`char`，则标识符最大长度受此值限制；如果设为`byte`，则为对应字节数限制。

**为什么这个参数如此重要？** 因为Oracle的`NLS_LENGTH_SEMANTICS`默认值可能与KingbaseES不同。如果Oracle中设置为`BYTE`，而KingbaseES保持默认的`CHAR`，在进行`CHAR`类型数据迁移时，可能会因为数据库存储的类型单位不同，导致迁移后的数据存在多余的空格，或者在查询时出现长度截断的问题。

为了确保兼容性，建议在实际操作中，将KingbaseES的`nls_length_semantics`参数调整为与待迁移的Oracle数据库一致。你可以通过SQL语句查询Oracle端的当前设置，并在KingbaseES中进行相应的配置。这不仅能避免数据迁移后的显示错误，还能确保应用层对字符串长度的判断逻辑保持一致。

## 其他重要NLS参数：search_path 与 default_with_oids

除了`nls_length_semantics`，还有两个会话级兼容参数在Oracle兼容场景中至关重要，分别是`search_path`和`default_with_oids`。

首先是`search_path`，即模式搜索路径。它决定了数据库在执行SQL语句时，优先在哪个模式下查找对象。例如，当`search_path`设置为`$USER,SCOTT,PUBLIC`时，系统会首先搜索与登录用户同名的模式对象，然后搜索`SCOTT`模式对象，最后搜索`PUBLIC`模式对象。在迁移过程中，保持`search_path`的一致性可以确保应用代码在不修改Schema引用的情况下，依然能正确找到对应的表和视图。

其次是`default_with_oids`，这是OID（对象标识符）伪列的开关。KingbaseES的OID伪列可以兼容Oracle的ROWID伪列。如果源Oracle数据库中的表使用了`ROWID`，在金仓数据库中，建议用OID伪列进行替代。通过开启`default_with_oids`，你可以让KingbaseES的行为更接近Oracle，从而减少应用层的适配工作。

这些参数共同构成了KingbaseES兼容Oracle环境的基础。正确配置它们，能够为后续的数据迁移和业务运行提供一个稳定的底层环境。

## 实际操作步骤：如何设置与验证

知道了参数的重要性，接下来我们看看如何在KingbaseES中进行实际操作。整个过程可以分为环境准备、参数配置和验证三个步骤。

**第一步：环境准备**
在目的数据库KingbaseES上，创建与源数据库Oracle同名的用户和数据库。你需要授予新建用户具有使用该数据库和新建模式的所有或适当的权限。另外，所创建数据库的字符集应与Oracle数据库字符集一致。如果KingbaseES中已有同名数据库，则登录该数据库后，只需创建同名用户即可。这一步确保了对象结构的对应关系。

**第二步：参数配置**
登录到KingbaseES数据库后，你可以使用`ALTER SYSTEM`或`ALTER DATABASE`命令来设置会话级参数。例如，设置`nls_length_semantics`为`BYTE`（假设Oracle端为BYTE）：
```sql
ALTER SYSTEM SET nls_length_semantics = 'BYTE';
```
或者针对特定会话设置：
```sql
SET nls_length_semantics = 'BYTE';
```
同时，配置`search_path`和`default_with_oids`：
```sql
SET search_path = "$USER", "SCHEMA_NAME", PUBLIC;
SET default_with_oids = true;
```
**注意**：`nls_lang`参数（如果使用`oracle_fdw`插件）也可以设置，格式为`"language_territory.charset"`（如`AMERICAN_AMERICA.AL32UTF8`）。这必须与你的数据库编码匹配。如果未设置，`oracle_fdw`会自动尝试正确配置，但建议明确设置以避免潜在警告。

**第三步：验证与优化**
配置完成后，你可以使用`SHOW`命令来验证参数是否生效：
```sql
SHOW nls_length_semantics;
SHOW search_path;
SHOW default_with_oids;
```
此外，为了提高迁移速度，还应对目的库KingbaseES进行性能优化配置。例如，根据迁移数据规模的大小，调整`shared_buffers`等内存参数。`shared_buffers`等内存参数的默认值需参考对应版本的官方文档，并在生产环境中根据服务器内存大小进行适当调整，以优化I/O性能。

## 实际应用中的注意事项

在实际迁移项目中，设置NLS参数只是其中一环。你还需要注意以下几点，以确保迁移过程的平滑。

首先，**字符集兼容性**是基础。KingbaseES的每个数据库的字符集必须和数据库的`LC_CTYPE`（字符分类）和`LC_COLLATE`（字符串排序顺序）设置兼容。例如，在创建数据库时，可以使用`CREATE DATABASE`命令指定编码和区域设置：
```sql
CREATE DATABASE korean WITH ENCODING 'EUC_KR' LC_COLLATE='ko_KR.euckr' LC_CTYPE='ko_KR.euckr' TEMPLATE=template0;
```
虽然UTF-8通常能兼容大多数场景，但在处理特定语言（如韩语、日语）时，可能需要更细致的区域设置。

其次，**数据迁移工具的选择**。电科金仓提供了迁移工具，建议用户在迁移前手动检查 NLS 参数，确保源端和目标端的NLS参数配置正确，可以大幅减少迁移后的数据清洗工作量。

最后，**应用层的适配**。即使数据库层配置完美，如果应用层代码中硬编码了字符串长度或排序逻辑，仍可能出现不一致。因此，建议在迁移前对应用代码进行审查，特别是涉及字符串处理、排序和分页的部分。

通过合理设置KingbaseES的NLS字符集参数，你可以有效降低从Oracle迁移至金仓数据库的风险，确保数据的一致性和业务的连续性。这不仅是一个技术配置问题，更是保障企业数据资产安全的重要环节。

### Q：如果Oracle端使用UTF8，KingbaseES也应该使用UTF8吗？
A：是的，通常建议保持一致。KingbaseES支持UTF-8作为默认或推荐的字符集，能够很好地兼容Oracle的AL32UTF8。在创建KingbaseES数据库时，可以指定`ENCODING 'UTF8'`，并确保`LC_COLLATE`和`LC_CTYPE`与UTF-8兼容。

### Q：nls_length_semantics设置为CHAR和BYTE有什么区别？
A：设置为`CHAR`时，`CHAR(n)`表示最多存储n个字符；设置为`BYTE`时，表示最多存储n个字节。在UTF-8编码下，一个中文字符可能占用3个字节。如果Oracle端是`BYTE`而金仓是`CHAR`，可能导致存储容量计算差异，进而引发数据截断或填充空格的问题。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
