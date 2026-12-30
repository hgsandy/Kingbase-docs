# AI Data Infrastructure for Banking: Decoupling OLTP | Kingbase (金仓数据库)

*A frosted glass sphere paired with a polished brass sphere representing the distinction between transactional and vector data layers*


Effective AI data infrastructure for banking requires a deliberate decoupling of high-integrity transactional systems from semantic retrieval layers. This architectural shift prevents performance bottlenecks while maintaining strict regulatory compliance. Banks must distinguish between data submitted in a database transaction and embeddings generated for AI models. A polyglot approach ensures that core banking stability remains intact while supporting modern analytics.
## Why Monolithic DBs Fail AI Workloads

The core banking system serves as the source of truth for financial ledgers, but it is not the source of truth for artificial intelligence. Traditional transactional databases optimize for row-based access, strict consistency, and low-latency updates. These systems ensure that a debit and a credit match exactly.

Vector search systems optimize for high-dimensional similarity calculations. They use indexes such as HNSW or IVF to make nearest-neighbor search fast.

Forcing a single database type to handle both workloads creates a technical mismatch. A monolithic approach often sacrifices transactional integrity to accommodate vector operations. Alternatively, it may degrade query performance for vector searches due to locking or resource contention.

Modern enterprise business needs extend beyond single relational models to include documents, time-series, graphs, and vectors within frontline business processes.

The differences between vector search systems manifest in latency, throughput, cost, and operational complexity. These differences show up in latency, throughput, cost, and the operational complexity you are signing up for on day 60 of a project.

A unified architecture may reduce cross-system replication, but it does not eliminate the need for embedding generation or index maintenance.

## Decoupling OLTP from Vector Retrieval

A robust AI data infrastructure separates concerns into distinct functional layers. This separation allows each layer to optimize for its specific workload.

1. Transactional System of Record: This layer handles core banking operations. It guarantees ACID compliance. Values submitted within a database transaction are committed atomically. KingbaseES is a commercial relational database designed for this role. It is not a vector database. It does not natively support vector search, HNSW/IVF indexes, or metadata filtering for vectors.

2. Document and Chunk Store: This layer stores the raw source text. It ensures document freshness. The stored source text must be current.

3. Vector Retrieval Layer: This layer stores numerical embeddings. It handles semantic search. It supports cosine, dot-product, and L2 distance metrics. Systems like Qdrant, Milvus, Weaviate, Pinecone, and pgvector are examples of specialized vector search systems. They accept embeddings from user-defined models.

These layers interact but do not merge. A unified database may reduce cross-system replication, but it does not eliminate embedding generation. It does not eliminate chunk regeneration. It does not eliminate model-version migration.

Updating document text does not regenerate the embedding. The application must supply a new embedding when the document changes. This requires a clear pipeline.

The pipeline must handle retries. The pipeline must handle failed update handling. The pipeline must handle backfills. The pipeline must detect stale vectors. The pipeline must clean up orphan vectors.

## Hybrid Retrieval: Beyond Vector Search

Vector search alone is rarely enough in production. In production, you usually need hybrid retrieval. Banking applications like fraud detection require precise metadata filtering alongside semantic similarity.

Vector search systems generally support metadata filtering. They accept embeddings from user-defined models. However, metadata filtering in SQL databases depends on indexes, query planning, and implementation. SQL does not necessarily perform metadata filtering before vector calculation.

Hybrid retrieval combines vector similarity with keyword or metadata constraints. This approach improves precision. It reduces false positives in high-stakes environments.

A SQL-based retrieval architecture can enforce strict access control policies. It can verify transactional history before returning AI-generated insights.

KingbaseES serves as the transactional source of truth. It does not provide native vector search capabilities. For hybrid search workloads, the vector layer relies on a specialized system. Verify whether the target KingbaseES version supports the specific vector extension required for your hybrid search workload. If the evidence does not confirm native vector capabilities, the database may serve as the transactional source. The vector layer may then rely on a specialized system.

## Index Freshness and Data Sync Risks

Keeping vector indexes in sync with transactional data is a critical operational challenge. Document freshness, embedding freshness, and vector-index maintenance are distinct concepts.

*   Document Freshness: Whether the stored source text is current.
*   Embedding Freshness: Whether the embedding was regenerated from the current document content and the intended embedding-model version.
*   Vector-Index Maintenance: Whether an updated vector value is reflected in the physical search index according to the target implementation.

Updating an embedding column may cause a native database index to be maintained through normal DML behavior. Whether a separate rebuild, refresh, or maintenance command is required depends on the exact vector extension and index implementation. Do not prescribe "refresh the index" as a universal step.

Real-time data streaming can reduce latency. It does not guarantee zero downtime. It does not guarantee identical behavior across all nodes.

Access control depends on query execution identity, policy configuration, application service accounts, caching, reranking, and context assembly.

## Governance in a Polyglot Environment

Data sovereignty and regulatory compliance must propagate across all architectural layers. A unified SQL architecture is one option, not the default best architecture. It may avoid cross-database replication under specific conditions. It does not automatically enforce access control.

Row-level security in the transactional layer does not automatically protect every RAG component. Protection depends on the configuration of the retrieval layer. Identity propagation is required. Version-specific validation is required.

Malaysia's PDPA does not create a blanket data-residency mandate. Regulatory statements require retrieved evidence and precise conditions. Banks must verify specific Bank Negara Malaysia guidelines for their jurisdiction.

Do not infer a Malaysian office, engineer, data centre, customer, certification, local response SLA, regulatory approval, or compliance status from the target market.

## Evaluating Infrastructure Readiness

CIOs and CDOs must assess their current architecture against AI requirements. The goal is not to replace the core banking system. The goal is to extend it.

Use this checklist to evaluate readiness:

*   Separation of Concerns: Does the architecture clearly distinguish between transactional integrity and semantic retrieval?
*   Embedding Pipeline: Is there a defined process for regenerating embeddings when source documents change?
*   Hybrid Retrieval: Does the system support combining vector similarity with strict metadata filtering?
*   Governance Propagation: Are access controls and data residency policies enforced in the retrieval layer, not just the source?
*   Operational Complexity: Has the team evaluated the "day 60" reality of maintaining vector indexes and managing model versions?

A polyglot architecture allows banks to balance regulatory strictness with AI innovation. It prevents the performance bottlenecks of monolithic systems. It ensures that the core banking system remains stable.

## FAQ

### What are the essential architectural differences between traditional transactional systems and AI-Ready data platforms?

Transactional systems prioritize ACID compliance and row-based access. AI-Ready platforms prioritize high-dimensional vector search and semantic retrieval. They use different indexing mechanisms and consistency models.

### How can banks ensure data governance and compliance while adopting AI data infrastructure?

Governance must propagate across all layers. Access control depends on query execution identity and policy configuration. Data residency requirements must be verified against specific regulatory evidence.

### What are the common risks and mitigation strategies when migrating core banking data to AI-Ready platforms?

Risks include stale vector indexes and inconsistent embeddings. Mitigation requires a clear pipeline for embedding regeneration. It requires handling retries and failed updates. It requires verifying whether the target KingbaseES version supports the required vector extensions.

## Related reading

- [AI Data Infrastructure Banking: PoC Tests and TCO Criteria](https://www.kingbaseglobal.com/blog/tech-blog/ai-data-infrastructure-banking-poc-tests-and-tco-criteria/)
- [Diagnosing AI Data Infrastructure Latency and Silos](https://www.kingbaseglobal.com/blog/tech-blog/diagnosing-ai-data-infrastructure-latency-and-silos/)
- [AI Data Infrastructure: KingbaseES vs Vector DBs](https://www.kingbaseglobal.com/blog/tech-blog/ai-data-infrastructure-kingbasees-vs-vector-dbs-2/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
