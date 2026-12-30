# On-Premises Enterprise Knowledge Base: Architecture | Kingbase (金仓数据库)

*Nested transparent glass shells surrounding a solid ceramic core, illustrating the separation of core definition from peripheral layers*


An on-premises enterprise knowledge base database is a composite infrastructure strategy, not a single monolithic product. It separates transactional integrity from vector retrieval to ensure data sovereignty and AI accuracy. This approach centralizes fragmented internal data while maintaining strict compliance with Malaysian PDPA and ISO 27001. The architecture manages unstructured documents, structured metadata, and semantic embeddings within a private boundary. This design prevents sensitive intellectual property from leaving the enterprise network.
## Deconstructing the Monolithic Myth

The term "on-premises enterprise knowledge base database" often creates a misconception that a single software package can seamlessly handle all aspects of data storage, retrieval, and AI processing. In reality, a robust knowledge base is a composite system. It must distinctly separate transactional data integrity (ACID), unstructured document storage, vector embedding management, and orchestration logic. This separation of concerns is the foundational principle for ensuring data sovereignty, compliance, and AI accuracy.

A standard operational database is designed for transactional processing (OLTP) or analytical processing (OLAP). It is not inherently optimized for the semantic retrieval required by modern AI applications. When an enterprise attempts to force a single database to handle high-volume document ingestion, complex schema management, and vector search simultaneously without architectural distinction, it often encounters performance bottlenecks and consistency errors.

The "monolithic myth" suggests that buying a single database license solves the problem of fragmented internal data. This is incorrect. The enterprise must instead evaluate a layered architecture. The first layer is the System of Record, which handles structured metadata and audit trails. The second layer manages the raw documents. The third layer handles the vector embeddings. The fourth layer orchestrates the retrieval process. Conflating these layers leads to operational complexity and increased risk of data staleness.

## Transactional Integrity vs. Vector Freshness

A critical technical distinction exists between ACID compliance for structured data and vector index freshness for unstructured embeddings. These are two different consistency models that must be managed separately.

Transactional consistency ensures that values submitted within a database transaction are committed atomically. If a metadata record is updated, the change is either fully applied or fully rolled back. This guarantees the integrity of the structured data. However, this consistency does not automatically extend to the vector embeddings used for semantic search.

Embedding freshness refers to whether the embedding was regenerated from the current document content and the intended embedding-model version. Vector-index maintenance refers to whether an updated vector value is reflected in the physical search index. These concepts are distinct from ACID.

When a document is updated, the application must regenerate the embedding. Updating the document text does not automatically regenerate the embedding. If the application updates the embedding column, the database may maintain the index through normal DML behavior. However, whether a separate rebuild or refresh command is required depends on the exact vector extension and index implementation.

Failure to manage this distinction results in stale search results. The database may return a high-confidence vector match for a document that has since been revised. The transactional log will show the metadata update as consistent, but the semantic retrieval layer will serve outdated information.

To mitigate this risk, enterprises must implement a pipeline that detects document changes, regenerates embeddings, and updates the vector index. This pipeline must operate independently of the transactional commit process. The transactional system ensures the metadata is correct. The vector pipeline ensures the semantic representation is current.

## The Four-Layer On-Premises Architecture

A secure, air-gapped or VPC-hosted data layer for internal RAG pipelines requires a specific four-layer architecture. This design maps the business scenario of centralizing fragmented data to distinct technical components.

1. Transactional System of Record: This layer handles structured metadata, user permissions, and audit logs. It uses a commercial SQL database to ensure strict ACID compliance. This layer is the source of truth for who can access what and when.
2. Document/Chunk Store: This layer stores the raw unstructured data, such as PDFs, Word documents, and HTML files. It may use a file system, an object store, or a document database. The primary requirement is efficient storage and retrieval of large binary objects.
3. Vector Retrieval Layer: This layer stores the numerical embeddings generated from the documents. It supports high-concurrency read operations for semantic search. This layer may be a specialized vector database or a module within a traditional database, depending on the workload scale.
4. Orchestration/Generation: This layer manages the RAG workflow. It retrieves relevant chunks from the vector layer, assembles the context, and sends the prompt to the LLM. It enforces access control by filtering results based on the user's identity from the transactional layer.

This architecture allows each component to be scaled and updated independently. For example, the vector layer can be optimized for search performance without affecting the transactional system. The orchestration layer can be updated to support new LLMs without changing the storage infrastructure.

## Hybrid Search and Metadata Filtering

Hybrid search combines keyword-based retrieval with vector-based semantic retrieval. This approach improves recall and precision, especially for technical documents that contain specific terminology.

Metadata filtering is essential for enforcing fine-grained access control. The system must filter results based on the user's permissions before returning them. This ensures that users only see documents they are authorized to access.

The execution order of metadata filtering and vector calculation depends on the database implementation. Some systems apply metadata filters before vector calculation to reduce the search space. Others apply them after. The actual performance depends on the indexes, query planning, and implementation.

Row-level security in the transactional layer does not automatically protect every RAG component. Protection depends on query execution identity, policy configuration, application service accounts, caching, reranking, and context assembly. The orchestration layer must enforce these policies. It must verify the user's identity against the transactional system before retrieving vectors.

This separation ensures that the vector store does not need to understand complex business logic. It only needs to store and retrieve vectors. The access control logic resides in the orchestration layer or the transactional layer. This design simplifies the vector store and enhances security.

## Compliance and Sovereignty Boundaries

On-premises deployment is a primary enabler for data sovereignty. It allows the enterprise to keep sensitive intellectual property within physical or logical boundaries controlled by the organization.

However, on-premises hosting does not automatically guarantee compliance with regulations such as Malaysia's PDPA or ISO 27001. The architecture must be designed to support audit trails, data residency, and access controls. The enterprise must implement proper logging, encryption, and key management.

Commercial software provides specific support models and certification paths. Open-source components may lack the same level of enterprise support and liability coverage. Enterprises must evaluate the risks of using open-source components in commercial on-premises enterprise software. This includes assessing the long-term support sustainability and vendor lock-in avoidance.

The enterprise must also consider the Total Cost of Ownership (TCO). This includes hardware, licensing, maintenance, and operational overhead. A consolidated architecture may reduce TCO by simplifying the infrastructure. A specialized architecture may reduce TCO by optimizing performance for specific workloads. The decision depends on the specific workload characteristics.

## Consolidation vs. Specialization Trade-offs

Enterprises must evaluate the trade-off between using a purpose-built vector database and a consolidated traditional database. Infrastructure consolidation may outweigh specialization when the workload does not demand it.

Consider a product documentation knowledge base with 10M embedded documents, processing 500QPS, and requiring hybrid search. Traditional databases handle this workload effectively. They can simultaneously manage log collection, full-text search, and query analytics alongside vector workloads.

This consolidation reduces the number of systems to manage. It simplifies data synchronization and identity propagation. It may avoid cross-database replication. However, it requires careful management of embedding generation and vector-index maintenance.

If the workload scales beyond 10M documents or 500QPS, or requires ultra-low latency for real-time upserts, a specialized vector database may become more appropriate. The enterprise must benchmark the target workload. It must evaluate the performance latency of local semantic search against cloud alternatives.

The decision should be based on TCO, performance requirements, and operational complexity. There is no one-size-fits-all solution. The architecture must match the workload characteristics.

## Integration and Legacy Connectivity

The knowledge base must integrate with existing enterprise infrastructure. This includes Active Directory for identity propagation and legacy systems for data ingestion.

Identity propagation is critical for access control. The system must verify the user's identity against the directory service. This ensures that the vector retrieval respects the user's permissions. The application must pass the user's identity to the retrieval layer.

Legacy systems often contain valuable unstructured data. The enterprise must ingest this data into the knowledge base. This requires robust ETL pipelines that can handle various formats and schemas. The pipelines must ensure data quality and consistency.

Vendor lock-in is a significant risk. The enterprise should use open standards and API-first approaches. This allows for easier migration or replacement of individual components. Commercial software licensing must be evaluated for long-term sustainability.

The integration architecture must be secure. Data must be encrypted in transit and at rest. Access must be logged and audited. The enterprise must implement proper key management and rotation policies.

## Evaluation Checklist for Architects

Architects can use the following checklist to evaluate their on-premises knowledge base architecture. This checklist synthesizes the previous sections into actionable evaluation points.

- Consistency: Does the architecture clearly separate transactional consistency (ACID) from vector index freshness? Is there a pipeline for regenerating embeddings when documents change?
- Latency: Has the enterprise benchmarked the target workload? Does the architecture meet the performance requirements for 500QPS and 10M documents?
- Security: Does the architecture enforce fine-grained access control? Is identity propagation from Active Directory to the retrieval layer implemented?
- TCO: Does the consolidated architecture reduce operational complexity? Is the TCO lower than a polyglot architecture for the specific workload?
- Compliance: Does the on-premises deployment support audit trails and data residency requirements? Is the commercial software support model suitable for enterprise needs?

This checklist helps architects make informed decisions. It ensures that the architecture meets the business requirements. It prevents the adoption of monolithic solutions that do not fit the workload.

## FAQ

### What are the architectural requirements for deploying a secure, air-gapped knowledge base?

The architecture requires a four-layer design: a transactional system of record, a document store, a vector retrieval layer, and an orchestration layer. It must enforce strict access control through identity propagation and metadata filtering. Data must be encrypted in transit and at rest.

### How does an on-premises solution ensure ACID compliance alongside high-concurrency semantic queries?

ACID compliance is ensured by the transactional system of record for structured metadata. High-concurrency semantic queries are handled by the vector retrieval layer. The two layers are managed separately to avoid consistency conflicts. The orchestration layer coordinates the retrieval process.

### What are the risks of using open-source components in commercial on-premises enterprise software?

The risks include lack of enterprise support, liability coverage gaps, and long-term sustainability issues. Commercial software provides specific support models and certification paths. Enterprises must evaluate the total cost of ownership and vendor lock-in risks.

### How to evaluate the performance latency of local semantic search compared to cloud alternatives?

Enterprises must benchmark the target workload. They should test with 10M documents and 500QPS. They should measure the latency of hybrid search and metadata filtering. They should compare the results with cloud alternatives, considering network latency and data residency requirements.

### What integration capabilities are required for Active Directory and legacy system connectivity?

The system requires LDAP/AD integration for identity propagation. It requires robust ETL pipelines for legacy system connectivity. The pipelines must handle various formats and schemas. The integration must be secure and auditable.

## Related reading

- [Deploy On-Premises Enterprise Knowledge Base Database](https://www.kingbaseglobal.com/blog/tech-blog/deploy-on-premises-enterprise-knowledge-base-database/)
- [Architect Hybrid Vector Search with ACID Consistency](https://www.kingbaseglobal.com/blog/tech-blog/architect-hybrid-vector-search-with-acid-consistency/)
- [Consolidate your enterprise knowledge base to cut TCO](https://www.kingbaseglobal.com/blog/tech-blog/consolidate-your-enterprise-knowledge-base-to-cut-tco/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
