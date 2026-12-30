# AI Database vs Traditional Database: A Decoupled | Kingbase (金仓数据库)

![Precision tools arranged on a clean surface representing technical architectural components](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/5180c4f0-1dbb-4a20-ab0d-1674dcaadadc.webp)


Enterprise data architects face a critical choice when integrating AI workloads: adopt a monolithic **AI database vs traditional database** approach or implement a decoupled architecture. This analysis resolves the uncertainty around architectural fit for enterprise AI initiatives by distinguishing between transactional integrity and semantic retrieval. We demonstrate how to leverage KingbaseES as a secure transactional system of record while offloading vector operations to external platforms, ensuring data consistency without compromising AI inference latency.
## Prerequisites and Environment Setup

Before implementing the decoupled architecture, ensure the following environment is prepared. This tutorial assumes a standard enterprise Linux environment.

Required Components:
1.  **KingbaseES Instance**: A running instance of KingbaseES (commercial software) configured for transactional workloads.
    *   *Note*: Specific version numbers for integration APIs should be verified against the vendor’s current release notes.
2.  **External Vector Store**: A dedicated vector database or vector-enabled store (e.g., Milvus, Pinecone, pgvector) to handle embedding storage and similarity search.
3.  **Embedding Model**: An external service or library (e.g., Hugging Face Transformers, OpenAI API) capable of generating vector embeddings from text data.
4.  **Network Connectivity**: Secure network paths between KingbaseES, the external vector store, and the LLM inference service.

## Implementation Steps

This section details the executable steps to integrate KingbaseES with an external vector store for RAG (Retrieval-Augmented Generation) workflows.

### Step 1: Configure Metadata Storage in KingbaseES

KingbaseES acts as the system of record. Store structured metadata and document identifiers in KingbaseES tables. This allows for precise filtering before vector retrieval.

1.  **Create a Metadata Table**: Define a table to store document IDs, content hashes, and metadata attributes.

    ```sql
    CREATE TABLE document_metadata (
        doc_id VARCHAR(255) PRIMARY KEY,
        content_hash VARCHAR(64),
        category VARCHAR(100),
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        status VARCHAR(50)
    );
    ```

2.  **Insert Sample Data**: Populate the table with test data to verify SQL filtering capabilities.

    ```sql
    INSERT INTO document_metadata (doc_id, content_hash, category, status)
    VALUES ('doc_001', 'hash_a1b2c3', 'finance', 'active');
    ```

### Step 2: Generate and Store Embeddings

When new data is inserted into KingbaseES, trigger a process to generate embeddings and store them in the external vector store.

1.  **Extract Data**: Query KingbaseES for new or updated records.
    ```sql
    SELECT doc_id, content_hash FROM document_metadata WHERE status = 'active';
    ```
2.  **Generate Embeddings**: Send the text content to the embedding model.
    *   *Vendor-Neutral Procedure*: Use an API call to your chosen embedding service.
    *   *Example Payload*:
        ```json
        {
          "input": "Financial report Q3 2023...",
          "model": "text-embedding-ada-002"
        }
        ```
3.  **Store in Vector Store**: Save the resulting vector and the `doc_id` in the external vector store. Ensure the `doc_id` is indexed for fast lookups.

### Step 3: Implement Metadata Filtering

To optimize retrieval, filter records in KingbaseES *before* querying the vector store. This reduces the number of vectors sent to the vector engine and ensures only relevant data is considered.

1.  **Define Filter Criteria**: Identify metadata fields (e.g., `category`, `created_at`) that should restrict the search scope.
2.  **Execute SQL Filter**: Run a query to retrieve candidate `doc_id`s.
    ```sql
    SELECT doc_id FROM document_metadata
    WHERE category = 'finance'
    AND created_at > '2023-01-01';
    ```
3.  **Pass IDs to Vector Store**: Use the resulting list of `doc_id`s to filter the vector search query.
    *   *Technical Detail*: Most vector stores support `pre-filtering` or `metadata filtering` using these IDs. Pass this list as a filter parameter in your vector API call.

### Step 4: Execute Hybrid Retrieval

Combine the filtered results from KingbaseES with semantic search results from the vector store.

1.  **Vector Search**: Query the external vector store using the user’s query embedding and the `doc_id` filter from Step 3.
2.  **Retrieve Content**: Use the returned `doc_id`s to fetch the full text or summary from KingbaseES.
    ```sql
    SELECT content FROM documents WHERE doc_id IN ('doc_001', 'doc_002');
    ```
3.  **Construct Prompt**: Assemble the retrieved context into the LLM prompt.

## Verification

Validate the integration to ensure data consistency and retrieval accuracy.

1.  **Verify Metadata Sync**:
    *   Insert a test record into KingbaseES.
    *   Wait for the sync process to complete.
    *   Query the external vector store to confirm the embedding exists and is associated with the correct `doc_id`.
2.  **Verify Filtering**:
    *   Query KingbaseES with a specific metadata filter (e.g., `category = 'legal'`).
    *   Confirm that the vector store only returns results for documents in the 'legal' category.
3.  **Verify Latency**:
    *   Measure the time taken for the SQL query + vector search + prompt construction.
    *   *Note*: Latency is workload-dependent. Establish a baseline for your specific environment.

## Troubleshooting

*   **Stale Data**: If vector results do not reflect recent KingbaseES updates, check the Change Data Capture (CDC) or sync job logs for failures.
*   **Filter Mismatch**: If vector results include irrelevant documents, verify that the `doc_id` mapping between KingbaseES and the vector store is consistent.
*   **Embedding Errors**: If embeddings fail to generate, check the connectivity to the embedding model service and the format of the input text.

## Rollback

If the integration causes data inconsistency or performance degradation:

1.  **Disable Sync**: Stop the middleware or job responsible for pushing data to the vector store.
2.  **Revert Application Logic**: Modify the application code to bypass the vector store and rely solely on KingbaseES SQL queries for data retrieval.
3.  **Clean Up Vector Store**: Optionally, delete the vectors associated with the test or problematic data to maintain a clean state.
4.  **Monitor**: Observe system performance and data accuracy to ensure stability.

## RAG Coverage: Technical Details

A robust RAG implementation requires attention to several technical components beyond simple retrieval.

*   **Embeddings Generation**: Embeddings must be generated consistently. Ensure the same model and parameters are used for both indexing (when storing data) and querying (when searching). Inconsistencies here lead to poor retrieval accuracy.
*   **Metadata Filtering**: Use KingbaseES to filter high-cardinality metadata (e.g., user ID, date ranges) before vector search. This reduces the search space and improves relevance.
*   **Index Freshness**: Implement a mechanism to track the last sync time between KingbaseES and the vector store. Stale indexes can lead to hallucinations if the LLM retrieves outdated information.
*   **Access Control**: Ensure that the vector store respects the same access control policies as KingbaseES. If a user cannot see a document in KingbaseES, they should not be able to retrieve its embedding from the vector store.
*   **Latency Management**: Decoupled architectures introduce network latency. Optimize by batching requests and using efficient serialization formats.

## FAQ

### How do I implement metadata filtering in a decoupled architecture?

Use KingbaseES to filter structured metadata (e.g., date, category) via standard SQL `WHERE` clauses. Pass the resulting document IDs to the external vector store as a pre-filter parameter. This ensures that the vector search only operates on a relevant subset of data.

### What are the prerequisites for integrating KingbaseES with an external vector store?

You need a running KingbaseES instance, an external vector store, an embedding model service, and network connectivity between these components. The integration logic (middleware) must be configured to handle data synchronization and API calls.

### How does KingbaseES help reduce LLM hallucinations?

KingbaseES stores the authoritative structured data and metadata. By retrieving relevant context from KingbaseES and combining it with semantic search results from an external vector store, the LLM is provided with grounded, accurate information. This reduces the likelihood of the model generating fabricated responses.

### What security features does KingbaseES provide for AI data access?

KingbaseES offers security governance features such as weak password scanning, user permission statistics views, and end-to-end auditing. These features help ensure that only authorized users can access the data used in AI workflows, maintaining compliance and security.

## Related reading

- [AI Database vs Traditional Database Explained](https://www.kingbaseglobal.com/blog/tech-blog/ai-database-vs-traditional-database-explained-2/)
- [AI Database vs Vector Database: Diagnosing RAG Architecture](https://www.kingbaseglobal.com/blog/tech-blog/ai-database-vs-vector-database-diagnosing-rag-architecture/)
- [AI Database vs Vector Database Explained](https://www.kingbaseglobal.com/blog/tech-blog/ai-database-vs-vector-database-explained-2/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
