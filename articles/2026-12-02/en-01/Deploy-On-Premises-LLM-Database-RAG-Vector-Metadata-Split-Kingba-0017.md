# Deploy On-Premises LLM Database: RAG Vector Metadata Split | Kingbase (金仓数据库)

*A precision screwdriver set arranged in foam cutouts on a linen surface, illustrating the careful separation of tools for technical architecture.*


Deploying an **on-premises llm application database** requires separating vector similarity search from structured metadata management to ensure data sovereignty and sub-100ms latency. This guide outlines a decoupled architecture where KingbaseES serves as the secure transactional store for metadata, while a specialized vector engine handles embeddings.
## Analyze the Hybrid Retrieval Latency Bottleneck

Monolithic database engines often struggle with the distinct computational demands of Retrieval-Augmented Generation (RAG). When a single system attempts to perform vector similarity search and complex metadata filtering simultaneously, it creates a performance bottleneck.

Vector search relies on approximate nearest neighbor (ANN) algorithms that consume significant CPU cycles for distance calculations. Metadata filtering requires index lookups and join operations on structured data. Executing both within the same transactional engine forces the database to serialize these operations. This leads to latency spikes that exceed the strict timing requirements for real-time LLM context injection.

Decoupling the workload resolves this conflict. By separating the high-volume vector storage from the structured metadata store, each component can optimize its storage engine for its specific workload. The vector engine handles the math-heavy similarity search, while the relational database manages the complex logical filtering and data integrity.

This separation allows the on-premises infrastructure to maintain low latency even as the volume of embeddings grows. KingbaseES, a commercial database software, functions effectively as the system of record for the structured side of this equation. It ensures that sensitive enterprise data remains within the private data center while offloading the computational intensity of vector retrieval to a dedicated component.

## Design Schema for Metadata-Vector Separation

To support a decoupled architecture, the database schema must explicitly separate vector embeddings from structured metadata. KingbaseES should not store raw vector arrays if native vector support is unverified or unavailable. Instead, it should manage the metadata that describes those vectors. This approach ensures data sovereignty by keeping all sensitive document attributes, user permissions, and content hashes within the on-premises KingbaseES instance.

The following schema pattern demonstrates this separation:

1.  **Document Metadata Table**: Stores structured information about each document chunk.
2.  **Vector Reference Table**: Stores the mapping between the metadata and the vector storage location (e.g., an ID or URI in the external vector engine).

### Metadata Table Structure (KingbaseES)

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `doc_id` | `VARCHAR(255)` | Primary key; unique identifier for the document chunk. |
| `tenant_id` | `VARCHAR(100)` | Multi-tenancy support; isolates data by organizational unit. |
| `content_hash` | `CHAR(64)` | SHA-256 hash of the text content for integrity verification. |
| `metadata_json` | `JSON` | Flexible storage for tags, authors, dates, and custom attributes. |
| `vector_ref_id` | `VARCHAR(255)` | Reference ID pointing to the vector in the external engine. |
| `created_at` | `TIMESTAMP` | Timestamp of ingestion. |

### Implementation Steps

1.  Create the metadata table in KingbaseES using standard SQL DDL commands.
2.  Define indexes on `tenant_id` and `metadata_json` fields to optimize filtering queries.
3.  Ensure the `vector_ref_id` is unique and indexed to allow rapid joins during retrieval.
4.  Use JSON for metadata to allow flexible schema evolution without altering the table structure, which is critical for dynamic LLM application requirements.

This design keeps KingbaseES focused on transactional integrity and structured querying. The vector embeddings themselves reside in the external vector engine, referenced only by the `vector_ref_id`. This minimizes the data footprint in KingbaseES and prevents the database from becoming a bottleneck during vector ingestion.

## Configure Hybrid Search via External Vector Engine

Hybrid search in an on-premises LLM application requires querying both the vector engine for similarity and KingbaseES for metadata filtering. The application layer or an orchestration service acts as the coordinator. It sends metadata filters to KingbaseES and vector queries to the external engine, then merges the results.

### Prerequisites

*   KingbaseES instance running on-premises with the metadata schema deployed.
*   External vector engine (e.g., Milvus, Qdrant, or similar) deployed in the same private data center.
*   Application server with network access to both KingbaseES and the vector engine.

### Configuration Steps

1.  **Establish Connections**: Configure the application to maintain separate connection pools for KingbaseES and the vector engine. This prevents resource contention.
2.  **Metadata Filtering Query**: Write a SQL query for KingbaseES that filters the `document_metadata` table based on user inputs (e.g., date range, tenant, tags).

    ```sql
    SELECT doc_id, vector_ref_id
    FROM document_metadata
    WHERE tenant_id = 'enterprise_alpha'
      AND metadata_json @> '{"category": "financial"}'
      AND created_at > '2023-01-01';
    ```

3.  **Vector Search Query**: Send the embedding vector to the external engine, using the `doc_id` list from the previous step as a pre-filter or post-filter.
    *   *Pre-filtering*: Pass the `doc_id` list to the vector engine to limit the search space.
    *   *Post-filtering*: Retrieve top-K vectors, then filter the results against the metadata returned by KingbaseES.
4.  **Result Merging**: The application merges the ranked vector results with the metadata from KingbaseES to construct the final context for the LLM.

This pattern ensures that KingbaseES handles the complex logical filtering while the vector engine handles the similarity calculation. It avoids vendor lock-in by keeping the vector storage agnostic to the metadata store.

## Verify Sub-100ms Retrieval Performance

Validating that the on-premises setup meets latency requirements is critical for real-time LLM applications. The target is typically sub-100ms for the entire retrieval pipeline, including metadata filtering, vector search, and result merging.

### Verification Checklist

*   [ ] **Baseline Measurement**: Measure the latency of a standalone KingbaseES metadata query with 1 million rows. It should complete in under 10ms.
*   [ ] **Vector Engine Latency**: Measure the latency of a vector search query with 1 million vectors. It should complete in under 50ms.
*   [ ] **End-to-End Pipeline**: Measure the total time from user input to context injection. This includes network latency between the application server, KingbaseES, and the vector engine.
*   [ ] **Concurrency Testing**: Simulate 100 concurrent users querying the system. Ensure the p95 latency remains under 100ms.
*   [ ] **Network Latency**: Verify that the network round-trip time between the application server, KingbaseES, and the vector engine is minimal (<1ms in a local data center).

### Troubleshooting Latency Issues

*   **High Metadata Query Latency**: Check for missing indexes on filtered columns. Ensure JSON queries use appropriate GIN indexes.
*   **High Vector Search Latency**: Verify that the vector index is optimized (e.g., HNSW parameters). Check for network bottlenecks between the application and the vector engine.
*   **High Merge Latency**: Optimize the application code to minimize data serialization and deserialization between the two stores.

## Manage Failures and Index Consistency

In a decoupled architecture, consistency between the vector index and the metadata store is a key challenge. If a document is deleted or updated in KingbaseES, the corresponding vector must be removed or updated in the external engine. Failure to do so leads to "stale" vectors that return irrelevant results.

### Failure Modes

1.  **Index Drift**: Vectors exist in the engine but not in KingbaseES. This occurs if vector ingestion fails after metadata insertion.
2.  **Metadata Loss**: Metadata exists in KingbaseES but the vector is missing. This occurs if vector ingestion fails before metadata insertion.

### Consistency Strategies

*   **Idempotent Ingestion**: Design the ingestion pipeline to be idempotent. If a document with the same `doc_id` is ingested again, update both KingbaseES and the vector engine.
*   **Periodic Reconciliation**: Run a nightly job that compares the `doc_id` list in KingbaseES with the vector engine. Remove vectors that are no longer present in the metadata store.
*   **Soft Deletes**: Instead of hard deleting records, mark them as inactive in KingbaseES. The vector engine can ignore vectors associated with inactive IDs.

Monitoring tools can track ingestion success rates and latency trends. High failure rates in ingestion jobs indicate a need for immediate intervention to prevent index drift.

## Execute Rollback for AI Schema Changes

Modifying the database schema for an on-premises LLM application carries risk. A flawed schema change can break the RAG pipeline, causing application downtime. A structured rollback plan is essential.

### Rollback Procedure

1.  **Backup Metadata**: Before any schema change, create a logical backup of the KingbaseES metadata tables using vendor-neutral backup tools.

    ```bash
    # Replace with verified KingbaseES backup command (e.g., sys_dump if documented)
    backup_command -U sysdba -d rag_db -t document_metadata -f backup_pre_change.sql
    ```

2.  **Apply Schema Change**: Execute the ALTER TABLE or CREATE TABLE commands in a transaction if supported, or in a controlled maintenance window.
3.  **Validate Schema**: Verify that the new schema allows successful metadata queries and that the application can ingest new documents.
4.  **Monitor Ingestion**: Watch the ingestion pipeline for errors. If new documents fail to ingest, the schema change may have introduced incompatibilities.
5.  **Rollback if Necessary**: If validation fails, restore the backup.

    ```bash
    # Replace with verified KingbaseES restore command (e.g., sys_restore if documented)
    restore_command -U sysdba -d rag_db backup_pre_change.sql
    ```

6.  **Revert Vector Engine**: If the schema change affected how vector references are stored, update the vector engine to align with the restored metadata structure.

This process ensures that any disruption to the LLM application can be quickly reversed, minimizing downtime and data loss.

## FAQ

### How to design an on-premises RAG architecture that keeps data within local infrastructure for compliance?

Decouple the vector storage from the metadata store. Store all sensitive metadata, user data, and document attributes in an on-premises relational database like KingbaseES. Store vector embeddings in a separate vector engine also located in the private data center. This ensures that no data leaves the local infrastructure, satisfying strict data sovereignty requirements.

### What is the recommended approach for hybrid search (vector + metadata) if the primary database does not natively support vector types?

Use an external vector engine for similarity search and the relational database for metadata filtering. The application layer coordinates the queries. Send metadata filters to the relational database to get a list of valid document IDs. Then, use those IDs to filter the vector search results in the external engine. This avoids the latency bottleneck of hybrid search in a single engine.

### How to verify low-latency performance for on-premises vector retrieval?

Measure the end-to-end latency of the retrieval pipeline. Include the time for metadata filtering in KingbaseES, vector search in the external engine, and result merging in the application. Ensure that the p95 latency is under 100ms. Test under concurrent load to simulate real-world usage.

### What are the rollback steps for migrating on-premises AI database schemas?

1.  Backup the current metadata schema using vendor-neutral backup tools.
2.  Apply the schema change in a controlled window.
3.  Validate ingestion and querying.
4.  If validation fails, restore the backup.
5.  Reconcile the vector engine with the restored metadata.

### How to ensure data sovereignty when deploying LLM applications on-premises?

Deploy all components, including the database, vector engine, and application server, within the private data center. Do not send data to external cloud APIs for processing. Use local LLM models or on-premises model servers. Ensure that network policies prevent outbound data transfer for inference or training purposes.

## Related reading

- [On-Premises LLM Database: RAG Workload Evaluation Criteria](https://www.kingbaseglobal.com/blog/tech-blog/on-premises-llm-database-rag-workload-evaluation-criteria/)
- [Scale LLM apps: decouple vector storage from metadata](https://www.kingbaseglobal.com/blog/tech-blog/scale-llm-apps-decouple-vector-storage-from-metadata/)
- [Architect Scalable LLM Database: Prerequisites, Steps](https://www.kingbaseglobal.com/blog/tech-blog/architect-scalable-llm-database-prerequisites-steps/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
