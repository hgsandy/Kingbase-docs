# Decoupling Vector Search from ACID Transactions for Scalable | Kingbase (金仓数据库)

![Stacked transparent acetate sheets representing progressive definition depth in scalable semantic search architecture](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/410e1d1b-0de3-4708-9b42-7440abf16b41.webp)

## Defining the Scalable Semantic Search Architecture

A scalable semantic search database is not a single monolithic product. It is a logical architecture that manages the separation of concerns between vector retrieval and transactional data. The term describes a system capable of handling high-throughput vector indexing and retrieval while maintaining complex metadata filtering.

The concept differs significantly from a standalone vector database. A standalone vector database focuses solely on vector workloads. It often lacks robust transactional guarantees for business data. In contrast, a scalable semantic search architecture may integrate vector capabilities within a broader data management system.

Multi-model databases offer a unified approach. They support multiple data models within a single system. This includes relational, document, spatial, time series, text, vector, key-value, and property graph data. KingbaseES is a commercial multi-model database software. It aims to support these diverse data models in one environment.

The architecture must handle the separation of vector and transactional workloads. It does not merge these concepts. A unified database may reduce cross-system replication. It does not eliminate the need for embedding generation or chunk regeneration. The system must manage the distinct requirements of each workload.

## Indexing vs. Retrieval: The Two-Phase Pipeline

The retrieval architecture distinguishes between index-time operations and query-time operations. This separation is critical for maintaining low latency during retrieval.

Index-time operations occur when data is ingested. This phase includes document chunking, embedding generation, and vector indexing. The system must handle retries and failed update handling during this phase. It must also manage backfills for historical data.

Query-time operations occur when users search for information. This phase includes vector similarity search and metadata filtering. The system must return results quickly. It must also apply access control checks.

The vector indexing layer stores the embeddings. The document store holds the source text. The transactional system of record manages business data. These layers may be unified in a multi-model database. They remain logically distinct.

Document updates require embedding regeneration. The application must supply a new embedding if the document content changes. Updating the document text does not automatically regenerate the embedding. The system must track embedding model versions. It must handle model-version migration.

## Hybrid Search: Why Vectors Alone Fail at Scale

Vector search alone is rarely enough for production systems. It requires hybrid retrieval. Hybrid retrieval combines vector similarity with structured filters. This approach overcomes the limitations of pure vector search.

Pure vector search lacks precision for complex queries. It cannot effectively filter by date, user ID, or document type. Hybrid search adds these structured filters to the vector results. This improves relevance and accuracy.

Metadata filtering significantly impacts performance. The database must filter data before or during vector calculation. The actual execution depends on indexes, query planning, and implementation. It does not always perform metadata filtering before vector calculation.

The system must handle high concurrency. It must maintain low latency for real-time retrieval. This requires careful architectural design. The system must balance throughput with consistency.

## ACID Consistency vs. Embedding Freshness

ACID consistency governs data submitted within the database transaction. It does not guarantee embedding freshness. Embedding freshness refers to whether the embedding was regenerated from the current document content and the intended embedding model version.

Vector-index maintenance is a separate concern. It refers to whether an updated vector value is reflected in the physical search index. Updating an embedding column may cause a native database index to be maintained through normal DML behavior. Whether a separate rebuild or refresh is required depends on the exact vector extension and index implementation.

Transactional consistency ensures that values are committed atomically. It does not ensure that the vector index is up to date. The system must handle stale-vector detection. It must also manage orphan-vector cleanup.

A unified database may reduce cross-database replication. It does not eliminate the need for version-specific validation. The system must verify that the embedding model version matches the index version. This requires identity propagation across components.

## Unified vs. Polyglot: Architectural Trade-offs

Architects must choose between specialized vector databases and unified enterprise databases. Each option has distinct trade-offs.

| Feature | Specialized Vector Database | Unified Enterprise Database |
| :--- | :--- | :--- |
| Primary Focus | Vector similarity and retrieval | Multiple data models (Relational, Vector, etc.) |
| Transactional Integrity | Often eventual consistency | Strong ACID compliance |
| Data Governance | Limited or separate | Integrated with business data |
| Operational Complexity | Specialized tooling required | Unified administration |
| Scalability | Horizontal vector scaling | Horizontal scaling for mixed workloads |

Specialized vector databases focus on vector workloads. They use indexes such as HNSW or IVF to make nearest-neighbor search fast. They may require additional tools for transactional data.

Unified systems like KingbaseES support multiple data models. KingbaseES V9 (KFS Ultra) natively supports vector data types and real-time synchronization of vector data. This drives AI and machine learning applications. It supports conventional data types alongside vector data types.

A unified SQL architecture is one option, not the default best architecture. It may reduce operational complexity under specific conditions. It requires version-specific validation for vector capabilities. It must be benchmarked for the target workload.

## Access Control and Identity Propagation

Enterprise data governance requires robust access control. AI models must not retrieve unauthorized information. This requires identity propagation from the transactional layer to the retrieval layer.

Database permissions do not automatically protect every RAG component. Row-level security may not automatically protect vector data. Protection depends on query execution identity, policy configuration, application service accounts, caching, reranking, and context assembly.

The system must enforce access control at the query level. It must verify user permissions before returning results. This requires careful integration of the vector layer with the access control system.

The system must maintain audit trails. It must track who accessed which documents. This is critical for regulated industries. The system must handle identity propagation across components.

## Evaluating TCO and Vendor Support for AI Infra

Total Cost of Ownership (TCO) includes licensing, infrastructure, and operational costs. Vendor support is critical for enterprise AI infrastructure.

Evaluate vendor support based on response times and expertise. Ensure the vendor provides local support in your region. Verify the licensing model for transparency.

Consider the cost of embedding generation. This is an ongoing operational expense. The system must handle embedding updates efficiently.

Evaluate the cost of data governance. This includes access control and audit trail management. A unified system may reduce costs by eliminating separate tools.

## FAQ

### What is the difference between a dedicated vector database and a multi-model database with vector capabilities?

A dedicated vector database focuses solely on vector workloads and retrieval. A multi-model database supports multiple data models, including relational and vector, within a single system.

### Why is hybrid search (vector + metadata filtering) necessary for production RAG systems?

Pure vector search lacks precision for complex queries. Hybrid search combines vector similarity with structured filters to improve relevance and accuracy.

### How do I ensure strong consistency and ACID compliance when using vector search alongside transactional data?

ACID consistency governs data submitted within the database transaction. It does not guarantee embedding freshness. The system must manage embedding regeneration and index maintenance separately.

### What are the key architectural differences between standalone vector databases and hybrid search solutions?

Standalone vector databases focus on vector workloads. Hybrid search solutions integrate vector retrieval with structured filtering and transactional integrity.

### How can I measure and optimize latency for real-time semantic search in high-volume environments?

Measure latency by benchmarking query response times under high concurrency. Optimize by tuning indexes, query planning, and embedding update pipelines.

## Related reading

- [Decouple RAG: Scale Vector Search Without Compromising Data](https://www.kingbaseglobal.com/blog/tech-blog/decouple-rag-scale-vector-search-without-compromising-data/)
- [Secure Semantic Search: Diagnose RLS Gaps](https://www.kingbaseglobal.com/blog/tech-blog/secure-semantic-search-diagnose-rls-gaps/)
- [Secure Semantic Search: KingbaseES vs Vector DBs](https://www.kingbaseglobal.com/blog/tech-blog/secure-semantic-search-kingbasees-vs-vector-dbs/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
