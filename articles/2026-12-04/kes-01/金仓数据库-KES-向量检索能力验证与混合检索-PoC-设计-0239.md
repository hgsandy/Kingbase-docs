# 金仓数据库｜KES 向量检索能力验证与混合检索 PoC 设计

在数据库应用中，长文本与图片等非结构化数据的检索需求日益增长。对于 KingbaseES（KES）而言，明确其当前版本在向量检索方面的能力边界，是设计有效检索方案的前提。本次验证的核心在于确认 KES 原生向量检索能力的表现，并在此基础上设计基于全文索引的替代方案，以及验证与外部向量引擎的集成路径。

## KES 向量检索能力边界与替代方案验证

在启动 PoC 之前，必须首先厘清 KES 在向量检索方面的实际能力。根据现有资料，KES 提供了强大的全文索引（Text Search）功能，包括分词、倒排索引构建、相关性排名及结果高亮等。同时，KES 提供原生向量检索能力，可直接在数据库层完成向量相似度计算。这意味着，如果业务场景强依赖语义相似度检索（如基于 Embedding 的向量匹配），KES 本身可以独立完成从文本到向量索引的全链路。

确认这一边界至关重要，因为它直接决定了 PoC 的设计方向。如果误以为 KES 仅支持全文索引，可能会设计出无法落地的测试方案。因此，验证的第一步是验证 KES 原生向量检索能力的表现。这并非否定 KES 的能力，而是为了更准确地定位其在检索架构中的角色。KES 在全文检索领域表现成熟，可以通过 `tsvector` 和 `tsquery` 实现高精度的关键词匹配与相关性排序。对于长文本，这种基于倒排索引的全文检索方案是可行的替代路径，尤其适用于对精确匹配要求高、对语义模糊匹配要求低的场景。

## 基于全文索引的类向量检索 PoC 设计

既然 KES 提供原生向量检索能力，PoC 的重点应转向验证其全文索引（Text Search）作为替代方案的可行性，以及原生向量能力的表现。这一方案的核心是利用 KES 内置的全文索引功能，模拟关键词检索，并验证其分词、排名及高亮功能是否满足业务需求。

测试设计应包含以下关键步骤：首先，准备一批包含长文本的测试数据，这些文本应覆盖不同的主题和领域，以便验证分词的准确性。其次，在 KES 中创建全文索引，使用 `to_tsvector` 函数将文本转换为 `tsvector` 类型，并创建相应的索引。接着，使用 `tsquery` 构建查询条件，并执行检索。最后，验证检索结果的排名和高亮功能。

在排名验证方面，KES 提供了 `ts_rank` 和 `ts_rank_cd` 两个预定义的排名函数。`ts_rank` 基于向量的匹配词位的频率来排名向量，而 `ts_rank_cd` 则考虑匹配词位相互之间的接近度，计算覆盖密度排名。PoC 需要验证这两个函数在不同查询条件下的表现，特别是当查询词在文档中出现频率较高但位置分散时，`ts_rank_cd` 是否能更准确地反映文档的相关性。

高亮功能的验证同样重要。KES 提供了 `ts_headline` 函数来实现搜索结果的高亮显示。该函数接受文档和查询，并返回一个引用，其中来自查询的术语会被加亮。通过配置 `StartSel`、`StopSel`、`MaxWords`、`MinWords` 等选项，可以控制高亮显示的样式和范围。PoC 需要验证这些选项是否能够满足业务对高亮显示的具体要求，例如是否支持自定义高亮标签、是否支持限制返回片段的长度等。

```sql
-- 示例：创建全文索引
CREATE INDEX idx_ts ON table_name USING GIN (to_tsvector('chinese', text_column));

-- 示例：执行检索并排名
SELECT ts_rank(to_tsvector('chinese', text_column), query) AS rank
FROM table_name
WHERE to_tsvector('chinese', text_column) @@ query;

-- 示例：高亮显示
SELECT ts_headline('chinese', text_column, query, 'StartSel=<b>, StopSel=</b>') AS headline
FROM table_name
WHERE to_tsvector('chinese', text_column) @@ query;
```

## 外部向量引擎集成验证

对于强依赖语义相似度检索的场景，KES 需要与外部向量引擎或 AI 中间件集成。PoC 需要验证 KES 与外部向量引擎的集成方式，确认数据同步链路及混合检索（关键词+向量）的实现路径。

集成验证的核心在于数据同步链路。KES 可以通过多种方式将数据同步到外部向量引擎，例如使用 KFS（Kingbase FlySync）进行实时数据同步，或者通过 ETL 工具进行批量同步。PoC 需要验证这些同步方式的延迟、一致性和可靠性。特别是对于实时性要求高的场景，需要验证 KFS 的同步延迟是否在可接受范围内。

混合检索的实现路径也是验证的重点。混合检索通常需要将关键词检索和向量检索的结果进行融合。KES 本身支持向量检索，因此混合检索的逻辑可以在数据库层或应用层实现。PoC 需要验证这种混合检索的实现是否可行，以及融合算法的效果如何。例如，可以使用 RRF（Reciprocal Rank Fusion）算法将关键词检索和向量检索的结果进行融合，并验证融合后的检索结果是否比单一检索更准确。

```sql
-- 示例：KFS 同步配置片段（假设）
-- KFS 配置文件中定义源端 KES 和目标端向量数据库的连接信息
source:
  type: kingbase
  host: <kes_host>
  port: <kes_port>
  database: <kes_db>
  user: <kes_user>
  password: <kes_password>

target:
  type: vector_db
  host: <vector_db_host>
  port: <vector_db_port>
  index: <index_name>
```

## 长文本与图片内容的预处理验证

长文本和图片等非结构化数据在入库前需要进行预处理，包括文本提取、分块及向量化前的清洗步骤。PoC 需要验证 KES 处理这些数据的预处理流程是否顺畅，以及预处理后的数据是否适合进行检索。

对于长文本，预处理的主要步骤包括文本提取、分词、去停用词和词干提取。KES 的全文索引功能已经内置了这些步骤，但 PoC 需要验证其分词词典是否覆盖业务所需的领域术语，以及去停用词和词干提取的效果是否满足需求。如果业务有特殊的分词需求，可能需要自定义分词词典或配置分词器。

对于图片，预处理的主要步骤包括 OCR 提取文本、文本清洗和分块。KES 本身不支持图片处理，因此图片的预处理需要在应用层或专门的图片处理服务中完成。PoC 需要验证 OCR 提取的文本质量，以及文本清洗和分块的效果。特别是对于包含大量噪声的图片，需要验证 OCR 的准确率是否足够高，以及清洗后的文本是否适合进行全文检索。

```python
# 示例：长文本预处理伪代码
def preprocess_text(text):
    # 文本清洗
    cleaned_text = clean_text(text)
    # 分词
    tokens = tokenize(cleaned_text)
    # 去停用词
    filtered_tokens = remove_stopwords(tokens)
    # 词干提取
    stemmed_tokens = stem_words(filtered_tokens)
    return stemmed_tokens
```

## PoC 通过标准与数据准备

PoC 的通过标准应定义具体的指标，如查询延迟、相关性排序准确率等。测试数据的准备要求也应明确，以确保测试结果的可靠性和可重复性。

查询延迟是衡量检索性能的重要指标。PoC 需要验证在不同数据规模下，KES 全文索引的查询延迟是否在可接受范围内。例如，对于百万级数据量，查询延迟应小于 100ms；对于千万级数据量，查询延迟应小于 500ms。这些阈值需要根据业务需求进行调整。

相关性排序准确率是衡量检索质量的重要指标。PoC 需要验证 KES 全文索引的排名结果是否与人工评估的相关性一致。可以通过构建一个包含查询和预期结果集的测试集，计算 NDCG（Normalized Discounted Cumulative Gain）或 MAP（Mean Average Precision）等指标来评估排序准确率。

测试数据的准备要求包括数据的多样性、规模和标注质量。数据应覆盖不同的主题、领域和语言，以验证 KES 全文索引的泛化能力。数据规模应根据 PoC 的目标进行调整，通常建议至少准备百万级数据量。数据标注质量应高，以确保评估指标的准确性。

```sql
-- 示例：评估排序准确率的 SQL 查询
SELECT
    COUNT(CASE WHEN rank <= 10 THEN 1 END) AS top_10_hits,
    COUNT(*) AS total_hits,
    COUNT(CASE WHEN rank <= 10 THEN 1 END) * 1.0 / COUNT(*) AS precision_at_10
FROM (
    SELECT
        id,
        ts_rank(to_tsvector('chinese', text_column), query) AS rank_score,
        ROW_NUMBER() OVER (ORDER BY ts_rank(to_tsvector('chinese', text_column), query) DESC) AS rank
    FROM table_name
    WHERE to_tsvector('chinese', text_column) @@ query
) ranked_results;
```

通过上述验证，可以明确 KES 在长文本与图片内容检索方面的能力边界，并设计出切实可行的检索方案。对于关键词匹配需求，KES 的全文索引是成熟可靠的解决方案；对于语义相似度检索需求，KES 提供原生向量检索能力，可直接在数据库层完成向量相似度计算，也可通过 KFS 等工具实现数据同步和混合检索。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
