# AI Database vs Vector Database: RAG Architecture Guide | Kingbase (金仓数据库)

![Precision tools arranged in foam cutouts illustrating technical architecture components](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f79c0e9e-71d6-4f20-80b6-c84c1ed9991c.webp)

## Prerequisites and Environment Setup

Before implementing KingbaseES as the System of Record for a Retrieval-Augmented Generation (RAG) architecture, verify the following environment constraints. KingbaseES is a commercial database software developed by China Electronics Technology Kingbase (Beijing) Technologies Inc. It is not an open-source or source-available vector database.

*   **Version:** KingbaseES V9 or later.
*   **Vector Support:** KingbaseES does not have native vector data types or indexing methods comparable to specialized vector databases like Milvus or Pinecone based on available evidence. For RAG workloads requiring vector search, you must integrate an external vector store (e.g., Qdrant, Milvus, Weaviate) or use specific plugins if explicitly documented by the vendor for your version.
*   **Encryption:** Transparent encryption is supported. Performance loss is reported to be approximately 3% under specific test conditions, but this varies by workload and hardware.
*   **Authentication:** Supports national cryptographic (Guomi) authentication and standard password methods.

## Configuration: Encryption and Authentication

To secure the System of Record, configure transparent encryption and identity authentication. These steps assume a standard Linux-based KingbaseES installation.

### 1. Enable Transparent Encryption

Transparent encryption protects data at rest. While it introduces a performance overhead, it is critical for regulated data.

1.  **Verify Encryption Status:**
    Check if encryption is enabled in the configuration file (`kingbase.conf` or `postgresql.conf`).
    ```sql
    SHOW encryption;
    ```
    *Expected Output:* `on` or `off`.

2.  **Configure Encryption Parameters:**
    If not enabled, set the encryption parameters. Note that specific performance impact (e.g., 3% loss) depends on the test environment and workload type.
    ```sql
    -- Example configuration snippet (verify with vendor docs)
    -- encryption = on
    -- encryption_algorithm = 'AES256' -- or vendor-specific algorithm
    ```

3.  **Restart Service:**
    Apply changes by restarting the KingbaseES service.
    ```bash
    systemctl restart kingbasees
    ```

### 2. Configure Guomi Authentication

For compliance with national security standards, configure Guomi authentication.

1.  **Edit `kingbase.conf`:**
    Ensure the authentication method is set to support Guomi.
    ```ini
    # kingbase.conf
    authentication_method = 'guomi'
    ```

2.  **Edit `sys_hba.conf`:**
    Define access control rules.
    ```text
    # TYPE  DATABASE        USER            ADDRESS                 METHOD
    local   all             all                                     guomi
    host    all             all             127.0.0.1/32            guomi
    ```

3.  **Verify Authentication:**
    Attempt to connect using a client configured for Guomi authentication.
    ```bash
    ksql -U username -h localhost -d dbname
    ```

## Implementation Guide: Integrating Vector Retrieval

Since KingbaseES is a general-purpose relational database, it does not natively replace specialized vector databases for high-scale embedding storage. The recommended architecture uses KingbaseES for the System of Record (Layer 1) and a specialized vector database for the Vector Layer (Layer 2).

### Phase 1: System of Record Setup (KingbaseES)

1.  **Create Tables for Business Data:**
    ```sql
    CREATE TABLE rag_documents (
        doc_id SERIAL PRIMARY KEY,
        title VARCHAR(255),
        content TEXT,
        metadata JSONB,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    );
    ```

2.  **Insert Data:**
    ```sql
    INSERT INTO rag_documents (title, content, metadata)
    VALUES ('Example Doc', 'Sample content...', '{"status": "active", "region": "APAC"}');
    ```

### Phase 2: Vector Layer Integration

1.  **Generate Embeddings:**
    Use an external embedding model (e.g., BERT, OpenAI) to convert `content` into vectors.

2.  **Store in Vector Database:**
    Send the vector and `doc_id` to your vector database (e.g., Milvus, Qdrant).
    *   *Note:* Ensure the vector database is configured with appropriate indexes (HNSW/IVF) for fast nearest-neighbor search.

3.  **Synchronize Metadata:**
    Store the `doc_id` in KingbaseES. Do not store the vector in KingbaseES unless using a specific, verified plugin.

### Phase 3: Hybrid Query Implementation

1.  **Retrieve Candidates:**
    Query the Vector Database using the query embedding to get a list of candidate `doc_id`s.

2.  **Filter in KingbaseES:**
    Use the `doc_id`s to query KingbaseES for metadata filtering.
    ```sql
    SELECT doc_id, title, content
    FROM rag_documents
    WHERE doc_id IN (1, 2, 3) -- IDs from vector search
      AND metadata->>'status' = 'active';
    ```

3.  **Re-rank:**
    Combine the vector scores with the filtered results in the application layer.

## Verification and Troubleshooting

### Verification Checks

1.  **Encryption Verification:**
    ```sql
    SHOW encryption;
    ```
    Ensure the output is `on`.

2.  **Authentication Verification:**
    Check the `sys_hba.conf` file to ensure `guomi` is listed as a valid method.
    ```bash
    cat sys_hba.conf | grep guomi
    ```

3.  **Data Consistency Check:**
    Verify that the count of records in KingbaseES matches the count of vectors in the Vector Database.
    ```sql
    SELECT COUNT(*) FROM rag_documents;
    ```

### Troubleshooting Common Issues

1.  **Connection Pooling Errors:**
    *   *Symptom:* High latency or connection refused errors.
    *   *Resolution:* Check KingbaseES connection limits (`max_connections`) and configure a connection pooler (e.g., PgBouncer) if necessary.

2.  **Vector Index Corruption:**
    *   *Symptom:* Vector database returns errors or incomplete results.
    *   *Resolution:* Rebuild the vector index in the specialized vector database. Ensure the System of Record (KingbaseES) is the source of truth.

3.  **Synchronization Lag:**
    *   *Symptom:* Search results are stale.
    *   *Resolution:* Increase the frequency of the synchronization pipeline between KingbaseES and the Vector Database. Consider using triggers in KingbaseES to notify the vector store of updates.

## Rollback Procedure

In the event of a failed configuration or data corruption:

1.  **Rollback Encryption:**
    If encryption causes unacceptable performance degradation:
    ```sql
    ALTER SYSTEM SET encryption = 'off';
    SELECT pg_reload_conf();
    ```
    *Warning:* This exposes data at rest. Ensure data is backed up before disabling.

2.  **Rollback Authentication:**
    Revert `sys_hba.conf` to standard password authentication if Guomi causes access issues.
    ```text
    # sys_hba.conf
    local   all             all                                     md5
    ```
    Reload configuration:
    ```bash
    systemctl reload kingbasees
    ```

3.  **Data Recovery:**
    If vector data is corrupted, rebuild the vector index from the KingbaseES source data.
    ```sql
    -- Example: Re-extract data for vectorization
    SELECT doc_id, content FROM rag_documents WHERE status = 'active';
    ```

## Decision Framework

### Scenario A: Prioritize Data Consistency and Security

Choose KingbaseES as the System of Record if:
*   Data consistency is critical.
*   Security and compliance (e.g., Guomi authentication) are paramount.
*   Operational simplicity is a goal.
*   Your workload includes significant transactional data.

KingbaseES is a commercial database software. It supports transparent encryption and Guomi authentication. It features a self-developed optimizer with intelligent execution plans to improve complex query efficiency.

### Scenario B: Prioritize Extreme Scale and Specialized Optimization

Choose a specialized Vector Database (e.g., Milvus, Pinecone) for the Vector Layer if:
*   Your primary workload is vector search.
*   Latency for pure vector search is the critical metric.
*   You can manage the complexity of data synchronization.

### Scenario C: Hybrid Approach

Choose a hybrid approach if:
*   You have existing transactional databases.
*   You need to add vector search capabilities incrementally.
*   You can tolerate eventual consistency.

Use KingbaseES for the System of Record and a specialized Vector Database for the Vector Layer. Implement robust synchronization pipelines.

## FAQ

### How do I configure KingbaseES for RAG?

KingbaseES serves as the System of Record. Configure transparent encryption and Guomi authentication for security. For vector search, integrate an external vector database and synchronize data via application logic or triggers.

### What are the risks of data consistency in polyglot RAG architectures?

The primary risk is synchronization lag, causing stale search results. KingbaseES ensures strong consistency for its own data, but you must manage the consistency between KingbaseES and the external Vector Database.

### Does KingbaseES support native vector search?

KingbaseES is a commercial relational database. It does not have native vector data types or indexing methods comparable to specialized vector databases like Milvus or Pinecone. For vector search, use an external vector store or specific plugins.

### How does KingbaseES handle data sovereignty?

KingbaseES stores all data in one location, simplifying residency compliance. It supports transparent encryption and Guomi authentication to meet security standards.

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
