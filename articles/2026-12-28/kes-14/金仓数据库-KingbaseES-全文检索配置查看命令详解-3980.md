# 金仓数据库｜KingbaseES 全文检索配置查看命令详解

![文章示意图](https://ewidget.top/media/466cf4cb9174521cfc06b6cd.png)

在 KingbaseES（基于自主可控内核）中，文档数据模型通常指基于 JSONB 等类型的存储与查询，而全文检索（Text Search）则是关系型数据库中处理文本搜索的核心功能。本文档旨在澄清 KingbaseES V9 中用于查看和配置全文检索相关对象的命令，避免与 NoSQL 风格的“文档数据库”查询命令混淆。

## 全文检索配置查看命令

KingbaseES 提供了一系列元数据命令，用于查看全文检索相关的配置对象。这些命令以 `\dF` 开头，是数据库管理员进行全文检索配置排查的重要工具。

- <strong>\dF</strong>：查看全文检索配置（Text Search Configuration）的详细信息。
- <strong>\dFd</strong>：查看全文检索字典（Text Search Dictionary）的配置。
- <strong>\dFp</strong>：查看全文检索解析器（Text Search Parser）的定义。
- <strong>\dFt</strong>：查看全文检索模板（Text Search Template）的信息。

这些命令主要用于查看系统内置或用户自定义的全文检索组件，而非针对 JSONB 文档内容的查询操作。

## 全文检索配置查看命令详解

以下是上述命令的具体用途说明，帮助用户理解其在全文检索配置管理中的作用。

- <strong>\dF</strong>：显示当前数据库中所有全文检索配置的列表及简要属性，如关联的解析器和字典。
- <strong>\dFd</strong>：展示全文检索字典的内部参数设置，例如词干提取器或同义词列表的配置细节。
- <strong>\dFp</strong>：列出全文检索解析器的规则定义，包括标记类型和解析逻辑。
- <strong>\dFt</strong>：查看全文检索模板的源码或定义，模板用于定义词法分析的具体行为。

通过上述命令，DBA 可以高效地诊断全文检索配置问题，确保文本搜索功能符合业务需求。

## 结语

KingbaseES 作为关系型数据库，其全文检索能力通过标准的 Text Search 机制实现。正确理解 `\dF` 系列命令的用途，有助于区分关系型数据库的全文检索配置与 NoSQL 文档查询的差异，避免技术概念混淆。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
