# Vector Indexing vs Transactions: Scaling GenAI Storage | Kingbase (金仓数据库)

*A frosted glass sphere and a polished brass sphere resting side-by-side on a linen surface, illustrating the distinction between two adjacent but distinct architectural concepts.*


Designing a **scalable database for generative ai applications** requires separating transactional integrity from semantic retrieval. This article defines the architectural boundaries between ACID compliance and vector indexing, explaining how to manage metadata consistency alongside embedding freshness.
## Why Monolithic DBs Struggle with GenAI Scale

A common architectural error is attempting to force high-throughput vector ingestion and low-latency semantic search into a single monolithic engine. While modern databases offer hybrid search capabilities, the underlying storage structures often create conflicting performance profiles.

Transactional databases rely on B-Tree or LSM-Tree structures. These are optimized for point lookups, range scans, and strict ACID (Atomicity, Consistency, Isolation, Durability) compliance. They excel at maintaining the integrity of structured metadata and user state. However, they are inefficient for high-dimensional vector similarity searches.

Conversely, vector indexing structures like HNSW (Hierarchical Navigable Small World) and IVF (Inverted File Index) are designed for approximate nearest neighbor search. They prioritize retrieval speed over strict transactional isolation. When a single database attempts to handle both workloads with equal efficiency, it often faces a trade-off:

- Write Throughput: High-volume ingestion of embeddings can block transactional commits if the vector index is updated synchronously within the same transaction.
- Read Latency: Complex metadata filtering combined with vector distance calculations can increase query time, especially if the query planner must perform expensive operations before filtering.
- Resource Contention: CPU and I/O resources compete between maintaining transactional logs and rebuilding or updating vector indexes.

This is not a failure of the database software, but a limitation of the storage engine architecture. A monolithic approach may reduce the number of systems to manage, but it does not eliminate the computational cost of mixing deterministic and probabilistic search operations.

## Decoupling System of Record from Retrieval

To achieve true scalability, architects should decouple the "system of record" from the "retrieval layer." This layered architecture distinguishes between where data lives and how it is accessed.

1. System of Record (Transactional Layer): This layer stores the source text, metadata, and user state. It uses a robust SQL database to ensure ACID consistency. When a document is updated, the transaction commits the new text and metadata. This guarantees that the "truth" of the data is accurate and recoverable.
2. Retrieval Layer (Vector/Embedding Layer): This layer stores the vector embeddings generated from the source text. It is optimized for high-concurrency semantic search. It does not need to support complex joins or strict ACID transactions for the embeddings themselves, as these are derived data.

The connection between these layers is a unique identifier (UUID). When the system of record updates a document, it triggers an event. An external pipeline consumes this event, regenerates the embedding using the current document content and the latest model version, and upserts the new vector into the retrieval layer.

This separation ensures that the transactional layer remains fast and consistent, while the retrieval layer scales independently to handle the read-heavy nature of AI inference loops. It also simplifies model version migration: if the embedding model changes, only the retrieval layer needs to be re-processed, not the entire transactional database.

## Metadata Filtering vs. Semantic Search

Hybrid search combines two distinct operations: deterministic metadata filtering and probabilistic semantic vector search. Understanding their differences is critical for performance tuning.

| Feature | Metadata Filtering | Semantic Vector Search |
| :--- | :--- | :--- |
| Nature | Deterministic (Exact match, range, inequality) | Probabilistic (Similarity distance, cosine, dot product) |
| Data Type | Structured (Integers, strings, dates, booleans) | Unstructured (High-dimensional float vectors) |
| Index Structure | B-Tree, GiST, GIN, BRIN | HNSW, IVF, PQ |
| Consistency | Strict ACID required | Eventual consistency often acceptable |
| Latency Impact | Low (fast index lookup) | Higher (distance calculation across many vectors) |

Metadata filtering is a precise operation. It eliminates irrelevant documents before the vector search begins, or filters results after. In many architectures, this is done in the transactional layer using standard SQL indexes.

Semantic search is computationally expensive. It requires calculating the distance between the query vector and millions of stored vectors.

A "hybrid search" feature in a database is essentially a query planner that executes both operations. However, the efficiency depends on the implementation. If the database must scan the entire vector index to apply metadata filters, performance will degrade. If the database can use metadata indexes to reduce the candidate set before vector calculation, performance improves.

Architects must verify how the target database executes hybrid queries. Does it push metadata filters down to the storage engine? Does it use a two-stage retrieval process (retrieval followed by re-ranking)? The answer dictates the latency profile.

## Index Freshness and Ingestion Latency

In real-time RAG applications, "freshness" is a multi-layered concept. Confusing transaction commit latency with vector index freshness leads to stale data retrieval.

1. Document Freshness: The source text in the transactional database is updated and committed. This is immediate and atomic.
2. Embedding Freshness: The embedding vector reflects the current document content and the current model version. This requires a separate generation step. If the document is updated but the embedding is not regenerated, the vector becomes stale.
3. Vector Index Freshness: The updated vector is available for search in the physical index. This depends on the indexing structure. Some indexes (like HNSW) support incremental updates. Others (like IVF) may require periodic batch rebuilds to maintain search quality.

Coupling LLM generation loops directly with high-volume vector updates can create bottlenecks. If the embedding generation and index update happen synchronously within the application transaction, the user experience suffers.

A more scalable approach is asynchronous ingestion:

- The application updates the transactional database and commits.
- An event is published to a message queue.
- An ingestion service picks up the event, generates the embedding, and updates the vector index.
- The vector index becomes available for search shortly after, but not instantly.

This design accepts a brief window of staleness in exchange for high throughput and low latency in the transactional layer. For most enterprise applications, this trade-off is acceptable. For financial or medical applications requiring immediate consistency, the architecture must be more complex, potentially involving distributed transactions or specialized streaming databases.

## Evaluating Hybrid Search Capabilities

When evaluating a database for GenAI workloads, do not rely on marketing claims of "hybrid search." Instead, test the specific execution path for your workload.

Checklist for Evaluation:

- Query Planning: Does the database optimize the order of operations? Can it use metadata indexes to filter candidates before performing vector distance calculations?
- Concurrency: How does the database handle simultaneous vector upserts and metadata updates? Does vector indexing block transactional writes?
- Scalability Metrics: Measure write throughput (embeddings per second), read latency (p99 query time), and storage capacity (vector dimensionality and count) separately.
- Index Maintenance: How does the database handle vector index updates? Is it an incremental operation, or does it require a full rebuild? Full rebuilds cause downtime or latency spikes.
- Integration: How easily does the database integrate with existing LLM frameworks (LangChain, LlamaIndex)? Does it provide native drivers for vector operations?

A database may be excellent for metadata consistency but poor for vector search, or vice versa. The "best" database is the one that aligns with the primary bottleneck of your specific architecture. If metadata joins are complex, prioritize the transactional engine. If semantic search is the primary cost driver, prioritize the vector engine.

## Access Control and Identity Propagation

Security in a decoupled GenAI architecture requires careful identity propagation. Row-level security (RLS) in a transactional database does not automatically protect the retrieval layer.

- Metadata Protection: The transactional database enforces access control based on user roles. Only authorized users can query specific metadata fields.
- Vector Protection: The vector index stores embeddings. If the vector index is queried without metadata filtering, a user could retrieve embeddings for documents they are not authorized to read.

To enforce security, the application must propagate the user's identity and permissions to the retrieval layer. This can be achieved by:

1. Pre-filtering: The application queries the transactional database for authorized document IDs, then passes these IDs to the vector search to restrict results.
2. Vector-level Security: The vector index stores a hash or ID of the authorized documents, or the vector database itself supports metadata filtering with authentication.

Caching layers (Redis, Memcached) and reranking services must also respect these access controls. If a cached vector result is served without re-checking permissions, unauthorized data may be exposed. Security is not a single database feature; it is an architectural requirement spanning all layers.

## Unified vs. Polyglot Architecture Trade-offs

Architects often choose between a unified SQL architecture and a polyglot persistence strategy.

Unified SQL Architecture:

- Pros: Single source of truth, simplified data management, no cross-database replication, consistent security model.
- Cons: May require complex query planning to handle hybrid search efficiently, potential resource contention between transactional and vector workloads, vendor lock-in.
- Fit: Suitable for workloads where metadata consistency is paramount, and vector search volume is moderate.

Polyglot Persistence:

- Pros: Specialized engines for each workload (SQL for metadata, Vector DB for embeddings), independent scaling, optimized performance for each layer.
- Cons: Increased operational complexity, data synchronization challenges, higher infrastructure cost, complex identity propagation.
- Fit: Suitable for high-scale GenAI applications with massive vector datasets and high concurrency.

There is no universally superior architecture. A unified database may reduce operational complexity under specific conditions, but it does not eliminate the need for embedding generation and index maintenance. A polyglot approach may increase complexity but offers better performance isolation.

The choice depends on the team's expertise, the scale of data, and the latency requirements. For many enterprises, starting with a unified database for metadata and a specialized vector store for embeddings is a pragmatic path. As scale increases, the boundaries may blur, requiring more sophisticated orchestration.

## FAQ

### How do I choose a database that supports both semantic similarity and keyword filtering without compromising latency?

Evaluate the query execution plan. Choose a database that can use metadata indexes to filter candidates before performing vector distance calculations. Test with your actual data volume to measure p99 latency for hybrid queries.

### What are the common pitfalls when migrating existing data structures to support vector embeddings?

The most common pitfall is assuming that updating a document text automatically updates its embedding. Embeddings must be regenerated and re-indexed separately. Also, failing to plan for model version migration, which requires re-embedding all historical data.

### How can I ensure my database maintains consistency under high concurrency from multiple AI agents?

Use a transactional database for the system of record to ensure ACID compliance for metadata. For the vector layer, accept eventual consistency, as strict ACID on vector indexes is rarely supported and harms performance. Use optimistic locking or version numbers to handle concurrent updates.

### What metrics should I use to evaluate the scalability of a database for real-time RAG applications?

Measure write throughput (embeddings per second), read latency (p99 query time for hybrid search), and storage capacity (vector dimensionality and count). Also, monitor index rebuild frequency and duration, as this impacts availability.

## Related reading

- [Assess GenAI Database Migration Risks](https://www.kingbaseglobal.com/blog/tech-blog/assess-genai-database-migration-risks/)
- [Secure Database for Generative AI: RAG Architecture and Data](https://www.kingbaseglobal.com/blog/tech-blog/secure-database-for-generative-ai-rag-architecture-and-data/)
- [KingbaseES for RAG: Secure Record vs Vector Layer](https://www.kingbaseglobal.com/blog/tech-blog/kingbasees-for-rag-secure-record-vs-vector-layer/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
