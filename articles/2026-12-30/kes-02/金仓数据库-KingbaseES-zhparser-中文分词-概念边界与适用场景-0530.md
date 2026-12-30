# 金仓数据库｜KingbaseES zhparser 中文分词：概念边界与适用场景

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a9ece5fa-1df4-48ec-af92-8b0e4c5e4e00.webp)


你是否曾遇到过这样的困惑：在数据库里执行全文搜索，明明关键词就在文本中，搜索结果却总是“差强人意”？

比如，你搜索“数据库优化”，系统却把“数据库内核”和“优化算法”这类无关内容也抛了出来。或者更糟糕的是，当用户输入“[KingbaseES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/reference/system_principles/数据库概念)中文分词插件”时，系统要么报错，要么返回一堆乱码。对于许多正在构建内容检索、日志分析或智能问答系统的技术决策者来说，这不仅仅是“搜不到”的问题，而是底层引擎完全“听不懂”中文的结构性缺陷。

在关系型数据库的生态中，英文天然拥有空格作为天然的分词界限，但中文不同。每一个汉字都是一个独立的语义单元，词语之间没有显式的分隔符。因此，要实现高效的中文全文检索，必须引入专门的中文分词器。今天我们要深入探讨的，正是 KingbaseES 数据库兼容并支持的开源扩展组件——zhparser。它不仅是解决中文检索痛点的钥匙，更是理解数据库如何“读懂”中文的关键。

## 为什么你需要一个“懂中文”的引擎？

想象一下，如果你要在一本没有标点符号、词语紧密相连的中文书里查找“苹果”这个词。人类可以凭借语义直觉轻松定位，但计算机不行。计算机看到的是一串连续的字符流。如果缺乏正确的分词逻辑，计算机无法区分“苹果手机”里的“苹果”和“苹果水果”里的“苹果”，更无法判断这两个“苹果”在搜索意图上的差异。

这就是传统数据库在应对中文场景时的盲区。许多开发者试图通过简单的模糊查询（LIKE '%关键词%'）来解决搜索问题。这种方法在数据量小、结构简单的场景下或许能勉强凑合，但在海量数据和高并发检索场景下，它会导致全表扫描，性能呈指数级下降。

真正的解决方案，是将非结构化的文本转化为结构化的“词向量”。在这个过程中，zhparser 扮演了“翻译官”的角色。它负责将连续的中文文本切分成独立的词汇单元，并为每个词汇打上词性标签（如名词、动词、形容词等）。只有经过这一步，数据库才能利用倒排索引（Inverted Index）技术，实现毫秒级的精准检索。

以金仓数据库为例，其兼容支持的 zhparser 扩展正是为了解决这一核心痛点而设计。它不仅仅是一个简单的分词工具，更是一个具备高度可配置性的文本处理引擎。通过理解 zhparser 的工作机制，你可以更好地评估其在不同业务场景下的适用性，避免技术选型的误区。

## 概念边界：zhparser 到底是什么？

在深入安装步骤之前，我们必须先厘清 zhparser 的技术边界。很多开发者容易将其与“数据库全文搜索”或“自然语言处理（NLP）大模型”混淆。

<strong>zhparser 是 KingbaseES 兼容并支持的开源扩展插件，主要用于全文搜索的中文分词。</strong> 请注意，它的核心职责是“分词”，而非“语义理解”或“答案生成”。

为了更清晰地界定其能力，我们来看一个对照表：

### 概念边界与反例对照表

| 概念维度 | zhparser 的实际能力 | 常见的误解/反例 |
| :--- | :--- | :--- |
| <strong>核心功能</strong> | 将中文文本切分为独立的词汇单元（Token），并支持词性标注。 | 误解：它能理解句子的情感倾向或生成摘要。实际上，它只负责“切分”，不负责“理解”。 |
| <strong>字符集支持</strong> | 支持当前数据库实例配置的字符集（如 <strong>utf8</strong>、<strong>gbk</strong> 等），需确保实例字符集与插件配置一致。 | 误解：它支持所有 Unicode 字符且独立于服务器。实际上，需确保数据库实例字符集与插件配置一致，否则可能出现乱码。 |
| <strong>依赖关系</strong> | 作为 KingbaseES 的扩展模块，通常随安装包一并升级，无需单独编译内核。 | 误解：需要修改数据库内核源码。实际上，它是标准的 SQL 扩展（Extension），即插即用。 |
| <strong>应用场景</strong> | 适用于日志分析、内容检索、关键词提取等基于倒排索引的场景。 | 误解：适用于复杂的语义问答。实际上，对于需要深层语义理解的场景，需结合向量数据库或 LLM。 |
| <strong>配置灵活性</strong> | 支持自定义词典、忽略标点、短词复合等细粒度参数调整。 | 误解：一旦安装，分词结果不可调。实际上，通过修改 `kingbase.conf` 可动态调整分词策略。 |

理解这些边界至关重要。zhparser 解决的是“如何准确切分词汇”的问题，而不是“如何理解词汇含义”的问题。如果你的需求是构建一个基于关键词匹配的检索系统，zhparser 是最佳选择；如果你的需求是构建一个能理解用户意图的智能客服，那么你需要的是向量数据库或大模型接口，而非单纯的文本分词器。

## 技术原理：从字符流到词向量

要深入理解 zhparser，我们需要窥探其背后的技术原理。在 KingbaseES 中，全文搜索依赖于 `tsvector`（文本向量）和 `tsquery`（文本查询）这两种特殊的数据类型。zhparser 的作用，就是充当这两者之间的转换器。

当一段中文文本进入数据库时，zhparser 引擎会执行以下步骤：

1.  <strong>词法分析（Lexical Analysis）</strong>：zhparser 内置了复杂的中文分词算法。它不仅仅基于简单的字典匹配，还结合了二元分词、短词复合等策略。例如，对于“中华人民共和国”，它可以切分为“中华”、“人民”、“共和国”，也可以根据配置聚合为“中华人民共和国”。
2.  <strong>词性标注（Part-of-Speech Tagging）</strong>：在切分的同时，zhparser 会为每个词汇分配一个唯一的 `tokid`（词 ID）。例如，名词、动词、形容词、数词、代词等都有对应的 ID。这使得数据库能够区分“银行”（名词，指机构）和“银行”（动词，指操作）。
3.  <strong>映射与过滤（Mapping & Filtering）</strong>：通过 `ALTER TEXT SEARCH CONFIGURATION` 命令，用户可以定义不同词性的处理方式。例如，可以将所有动词（v）映射到 `simple` 处理器进行标准化，而忽略所有标点符号（p）。

以 KingbaseES 的实际操作为例，其实现方案非常直观。首先，你需要创建扩展：

```sql
CREATE EXTENSION zhparser;
```

接着，你需要创建一个文本搜索配置（Text Search Configuration），并将 zhparser 指定为解析器（Parser）：

```sql
CREATE TEXT SEARCH CONFIGURATION testzhcfg (PARSER = zhparser);
```

最后，你可以配置词性映射。例如，将名词（n）、动词（v）、形容词（a）、数词（i）、代词（e）、连词（l）映射到 `simple` 处理器，这意味着这些词将被保留并参与搜索，而其他词性（如标点）可能被忽略：

```sql
ALTER TEXT SEARCH CONFIGURATION testzhcfg ADD MAPPING FOR n,v,a,i,e,l WITH simple;
```

当你对文本 `KingbaseES中文分词插件测试` 执行分词时，zhparser 会输出如下结构：

| tokid | token |
| :--- | :--- |
| 101 | KingbaseES |
| 110 | 中文 |
| 118 | 分词 |
| 110 | 插件 |
| 118 | 测试 |

可以看到，每个词都被赋予了唯一的 ID，并且保持了原始顺序。这种结构化的输出，使得后续的 `to_tsvector` 和 `to_tsquery` 操作成为可能，从而实现了高效的全文检索。

值得注意的是，zhparser 支持将词典全部加载到内存中（通过 `zhparser.mem_dicts` 参数，默认 false），这有助于减少磁盘 I/O 开销，优化分词性能。同时，它支持忽略所有标点符号（`zhparser.ignore_punct`，默认 false），这有助于减少噪音数据对搜索结果的影响。

## 实践应用：安装与配置步骤

在理解了概念和原理之后，我们进入最关键的实践环节。在 KingbaseES 中，安装和配置 zhparser 是一个标准化、可复用的过程。以下是在典型生产环境中部署 zhparser 的标准路径。

### 第一步：环境检查与扩展安装

首先，确保你的 KingbaseES 实例正在运行，并且具有足够的权限（通常是 superuser 或具备 `CREATE EXTENSION` 权限的用户）。

由于 zhparser 通常随着 KingbaseES 安装包一并升级，你只需要在目标数据库中创建扩展即可：

```sql
CREATE EXTENSION zhparser;
```

执行成功后，系统会注册 `zhparser` 解析器。此时，你可以验证是否安装成功：

```sql
SELECT * FROM ts_parse('zhparser', 'KingbaseES中文分词插件测试');
```

如果返回了上述的分词结果表格，说明安装成功。

### 第二步：创建文本搜索配置

默认情况下，KingbaseES 提供的中文配置可能并不完全符合你的业务需求。例如，你可能希望忽略某些特定的停用词，或者对特定词性进行不同的处理。因此，创建自定义配置是最佳实践。

```sql
CREATE TEXT SEARCH CONFIGURATION testzhcfg (PARSER = zhparser);
```

这里，`testzhcfg` 是你自定义的配置名称，`PARSER = zhparser` 指定了使用 zhparser 作为底层解析引擎。

### 第三步：配置词性映射与自定义词典

这是最具灵活性的步骤。你可以通过 `ALTER TEXT SEARCH CONFIGURATION` 来定义哪些词性需要被索引，哪些需要被忽略。

例如，以下命令将名词、动词、形容词、数词、代词、连词映射到 `simple` 处理器（即保留原词，进行标准化处理），而其他词性（如标点）默认被忽略：

```sql
ALTER TEXT SEARCH CONFIGURATION testzhcfg ADD MAPPING FOR n,v,a,i,e,l WITH simple;
```

此外，如果你需要支持特定的行业术语（如“金仓数据库”、“[KES](https://docs.kingbase.com.cn/cn/KES-V9R1C10/introduction/) RAC”等），你可以添加自定义词典。自定义词典文件必须放在 `share/tsearch_data` 目录下，并通过 `kingbase.conf` 进行配置：

```sql
-- 在 kingbase.conf 中设置
zhparser.extra_dicts = 'mydict.txt'
```

重启数据库服务后，配置生效。

### 第四步：验证与测试

配置完成后，务必进行全面的验证。使用 `to_tsvector` 生成文本向量，并使用 `to_tsquery` 构建查询条件。

```sql
-- 生成文本向量
SELECT to_tsvector('testzhcfg', 'KingbaseES中文分词插件测试');
-- 结果: 'kingbasees':1 '中文':2 '分词':3 '插件':4 '测试':5

-- 构建查询并测试匹配
SELECT to_tsvector('testzhcfg', 'KingbaseES中文分词插件测试') @@ to_tsquery('testzhcfg', '分词');
-- 结果: t (true)
```

通过这种方式，你可以确保分词结果符合预期，并且查询效率达到最优。

## 常见问题与最佳实践

在实际项目中，开发者常遇到一些典型问题。以下是基于经验的解答：

<strong>Q：zhparser 支持哪些字符集？</strong>

A：zhparser 支持当前数据库实例配置的字符集（如 <strong>utf8</strong>、<strong>gbk</strong> 等）。请确保你的数据库实例字符集与插件配置一致，以避免乱码问题。

<strong>Q：如何优化分词性能？</strong>

A：zhparser 支持将词典全部加载到内存中。在 `kingbase.conf` 中设置 `zhparser.mem_dicts = true`，将词典加载到内存中可以减少磁盘 I/O 开销，有助于优化分词性能。此外，合理配置 `zhparser.ignore_punct` 可以减少不必要的解析开销。

<strong>Q：自定义词典如何生效？</strong>

A：自定义词典文件（如 `mydict.txt`）必须放置在 `share/tsearch_data` 目录下，并在 `kingbase.conf` 中通过 `zhparser.extra_dicts` 参数指定。修改配置后，需重启数据库服务。

<strong>Q：zhparser 能否处理英文？</strong>

A：zhparser 主要针对中文优化。虽然它能识别英文单词，但其分词逻辑是基于中文语境的。对于纯英文文本，建议使用 KingbaseES 内置的 `simple` 或 `english` 解析器，以获得更好的性能。

## 结语

zhparser 是 KingbaseES 实现中文全文检索的核心基石。通过理解其概念边界、技术原理和配置方法，你可以构建出高效、精准的中文检索系统。记住，分词是第一步，也是最重要的一步。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
