# Secure RAG Data Platform Explained | Kingbase (金仓数据库)

![Stacked transparent acetate sheets on a linen surface representing layered security boundaries in a RAG architecture](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/26f57958-b04f-43ca-9d9a-8fb51eefb25b.webp)

## Deconstructing the "Secure RAG" Myth: Architecture Over Monoliths

Enterprise architects often search for a single software product that guarantees both high-speed semantic search and strict data governance. This search is fundamentally flawed because the requirements for transactional integrity and vector similarity are technically distinct. A secure RAG data platform is defined by its modularity. It relies on a composite stack rather than a single vendor solution.

The architecture typically involves four distinct security boundaries. These boundaries isolate risk and prevent a failure in one layer from compromising the entire system.

1. System of Record (SoR): This layer holds the source documents, metadata, and strict access control policies. It is responsible for ACID integrity.
2. Embedding/Ingestion Layer: This component converts text into vectors. It must enforce data isolation policies before data leaves the secure SoR environment.
3. Vector Storage Layer: This layer handles high-dimensional similarity search. It stores the mathematical representations of data but relies on the SoR for governance rules.
4. Orchestration Layer: This layer manages the workflow, including query routing, reranking, and context assembly. It enforces the final security checks before presenting results to the user.

Treating the RAG pipeline as a single unit creates security gaps. For example, a standard vector database may store a vector efficiently, but it often lacks the native row-level security (RLS) required for enterprise multi-tenancy. A secure architecture ensures that the SoR defines who can access what, and this policy is enforced at every stage of retrieval.

## The Four Security Boundaries: Isolating Risk in the RAG Pipeline

Understanding these boundaries helps architects identify where security controls must be applied. Each boundary serves a specific function in maintaining data integrity and confidentiality.

### System of Record (SoR)

The SoR is the source of truth. It stores the actual text content, version history, and ownership metadata. In this layer, ACID transactions ensure that document updates are atomic. If a document is updated, the system ensures the old version is properly archived and the new version is correctly tagged. The SoR also manages the "who, what, and where" of the data. It defines which users or roles have permission to view specific documents.

Commercial databases such as KingbaseES may serve as the SoR component in this architecture. KingbaseES provides SQL-based governance and ACID integrity for the source data. It is not the vector store itself, nor does it handle LLM inference or model training. Its role is strictly limited to managing the transactional layer and metadata filtering.

### Embedding/Ingestion Layer

This layer acts as the gateway. It retrieves text from the SoR, processes it into chunks, and generates embeddings. Security here is critical. The ingestion process must respect the access policies defined in the SoR. If a user does not have permission to view a document in the SoR, the ingestion layer must not generate or store a vector for that document. This prevents unauthorized vectors from entering the storage layer.

### Vector Storage Layer

The vector store focuses on performance. It optimizes for low-latency similarity search using algorithms like HNSW or IVF. However, performance cannot come at the cost of security. The vector store must support efficient metadata filtering. This allows the system to apply access control rules during the search query itself, rather than retrieving all vectors and filtering them in memory, which would be a security risk.

### Orchestration Layer

The orchestrator manages the conversation flow. It sends the user query to the vector store, retrieves candidate documents, and sends them to the LLM. This layer must ensure that the final response does not contain unauthorized information. It relies on the metadata filters applied in the vector store to guarantee that only permitted documents are included in the context.

## System of Record vs. Vector Store: Preserving ACID Integrity

A common misconception is that a single database can handle both transactional governance and vector search equally well. While unified architectures exist, they require careful management to avoid performance bottlenecks or security compromises.

The SoR and the Vector Store have different primary objectives. The SoR prioritizes consistency and durability. The Vector Store prioritizes recall and latency.

| Feature | System of Record (SoR) | Vector Storage Layer |
| :--- | :--- | :--- |
| Primary Goal | Data integrity and governance | High-dimensional similarity search |
| Consistency Model | ACID (Atomicity, Consistency, Isolation, Durability) | Eventual or Strong Consistency (varies by implementation) |
| Data Type | Structured text, JSON, binary | High-dimensional floating-point vectors |
| Access Control | Row-Level Security (RLS), RBAC | Metadata filtering, ACLs |
| Update Mechanism | Transactional commits | Upserts, index rebuilds, or incremental updates |

Using the SoR for governance ensures that data sovereignty is maintained. For example, if a company needs to comply with data residency regulations, the SoR can enforce that specific documents remain in a specific geographic region. The vector store may replicate data globally for performance, but the SoR remains the anchor for compliance.

Transactional consistency only governs data submitted within the database transaction. If a document is updated in the SoR, the vector representation may become stale. The architecture must handle this discrepancy. It cannot assume that the vector store is automatically in sync with the SoR. The embedding update pipeline must be designed to detect and regenerate stale vectors.

## Surviving the Transition: Metadata Filtering and Row-Level Security

Data isolation is the core challenge of a secure RAG platform. When a user submits a query, the system must ensure that the retrieved vectors belong to documents the user is authorized to see. This is achieved through metadata filtering and Row-Level Security (RLS).

Metadata filtering involves attaching security tags to each vector. These tags might include tenant IDs, department codes, or sensitivity levels. The vector store uses these tags to filter results before returning them to the orchestrator.

Row-Level Security (RLS) operates at the database level. It enforces access policies directly on the queries. When a user queries the SoR, the RLS engine automatically adds a filter to the query based on the user's identity. This ensures that the user never sees unauthorized data, even if they attempt to manipulate the query.

Integrating RLS with vector search requires a coordinated approach. The vector store must support efficient filtering on the same metadata fields used in the SoR. If the metadata schemas differ between the SoR and the vector store, synchronization errors can occur. These errors can lead to data leakage or retrieval failures.

The orchestration layer plays a key role in this integration. It must pass the user's security context to the vector store. This context includes the user's role and permissions. The vector store uses this context to apply the correct metadata filters. This ensures that the retrieval process respects the access controls defined in the SoR.

## Mitigating Embedding Leakage: Governance in the Ingestion Layer

Embedding leakage occurs when sensitive data is converted into vectors without proper access controls. This can happen if the ingestion pipeline does not check permissions before generating embeddings. Once a vector is stored, it is difficult to revoke access. The vector itself does not contain the original text, but it represents it. If an unauthorized user can retrieve the vector, they can potentially reconstruct the sensitive information.

To mitigate this risk, the ingestion layer must enforce strict governance. The process should follow these steps:

1. Retrieve Metadata: The ingestion service queries the SoR for the document metadata and access policies.
2. Check Permissions: The service verifies that the ingestion process has the necessary rights to process the document.
3. Apply Security Tags: The service attaches security metadata to the vector. This metadata must match the structure used in the SoR for consistent filtering.
4. Store Vector: The vector is stored in the vector store with the attached metadata.
5. Log Activity: The ingestion event is logged for audit purposes.

This process ensures that only authorized documents are embedded. It also ensures that the resulting vectors carry the necessary security context for later retrieval. If a document is deleted or revoked in the SoR, the corresponding vector must be removed or invalidated in the vector store. This cleanup process is essential for maintaining data sovereignty.

## Balancing Latency and Security: The Hybrid Retrieval Trade-off

Security checks add overhead to the retrieval process. Metadata filtering and RLS require additional computational resources. This can increase latency, which is critical for user experience in RAG applications.

Hybrid retrieval combines keyword search and vector similarity. This approach improves recall and precision. However, applying security filters to hybrid search can be complex. The system must apply the filters to both the keyword results and the vector results. It must then merge the results while respecting the security constraints.

Optimizing this process requires careful index design. The vector store must support efficient filtering on the metadata fields used for security. If the metadata filters are not indexed, the system may need to scan all vectors, which is slow and insecure.

Architects must balance the depth of security with the speed of retrieval. In some cases, pre-filtering at the SoR level can reduce the load on the vector store. The SoR can identify the subset of documents the user is authorized to see. The vector store then searches only within this subset. This approach reduces the search space and improves latency.

However, this approach requires synchronization between the SoR and the vector store. If the authorization policies change frequently, the pre-filtering strategy may become outdated. The architecture must handle policy updates gracefully. It must ensure that the vector store reflects the current state of the SoR's access policies.

## Auditability and Traceability: From Vector Back to Source

Compliance requires proof that the data used in a RAG response was authorized. Audit trails must trace vectors back to their source documents. This traceability is essential for regulatory compliance and internal governance.

The SoR is the best place to maintain these audit trails. It stores the original document, the version history, and the access logs. The vector store can store a reference to the source document ID. This reference allows the system to link a vector back to the original text.

When a user requests a response, the orchestration layer can log the specific vectors used. These logs can be correlated with the SoR's access logs. This correlation provides a complete audit trail. It shows which user accessed which document, when it was accessed, and what response was generated.

To ensure effective auditability, the architecture must support:

* Immutable Logs: Audit logs must be tamper-proof.
* Source References: Vectors must store a pointer to the source document in the SoR.
* Access Logging: Every retrieval query must be logged with the user's identity and the applied security filters.
* Retention Policies: Logs must be retained according to regulatory requirements.

This level of traceability distinguishes a dedicated secure data platform from a standard vector database. Standard vector databases often lack the native integration with transactional audit systems. They may store vectors efficiently, but they do not provide the comprehensive governance required for enterprise compliance.

## FAQ

### How does a secure RAG data platform enforce data isolation between different tenant or department knowledge bases?

It enforces isolation through metadata filtering and Row-Level Security (RLS). Each vector is tagged with tenant or department identifiers. The vector store applies these tags as filters during retrieval. The SoR enforces RLS to ensure that only authorized data is ingested and accessible.

### What are the specific security risks associated with storing and retrieving vector embeddings for proprietary enterprise data?

The primary risk is embedding leakage. If sensitive data is embedded without proper access controls, unauthorized users may retrieve the vectors. Since vectors represent the semantic meaning of the text, they can potentially be used to reconstruct the original information. Another risk is stale vectors, where deleted or updated documents in the SoR still have active vectors in the store, leading to data inconsistency.

### How can organizations balance low-latency hybrid retrieval with rigorous row-level security and audit requirements?

Organizations can balance latency and security by optimizing index structures for metadata filtering. They can also use pre-filtering at the SoR level to reduce the search space in the vector store. Additionally, caching frequently accessed, authorized data can reduce latency. However, caching must be managed carefully to ensure that security policies are not bypassed.

### What distinguishes a dedicated secure data platform for RAG from a standard vector database with added plugins?

A dedicated secure data platform integrates transactional governance with vector retrieval. It ensures that access controls defined in the SoR are enforced throughout the embedding lifecycle. A standard vector database with plugins may lack native support for complex RLS, ACID integrity for metadata, and comprehensive audit trails. The dedicated platform treats security as a first-class citizen, not an afterthought.

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
