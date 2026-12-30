# Migrate MongoDB to SQL: Schema, Transactions, Rollback | Kingbase (金仓数据库)

![Stacked configuration binders with a blank red tab representing rollback strategy in technical migration](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/28cb0575-8be6-4609-8f46-fa0bcc51ddc0.webp)


Migrating from a document store to a structured SQL alternative requires rethinking data architecture, not just syntax. This guide helps enterprise architects evaluate the technical feasibility of moving unstructured data to a relational model. It addresses schema design, transaction management, and rollback strategies for consistent, integrity-driven workloads.
## Prerequisites

Before beginning the migration from MongoDB to a relational database, ensure the following prerequisites are met. This tutorial assumes a target environment using KingbaseES, a commercial database software product.

*   **Source Database**: MongoDB instance (v4.0+ for replica set transactions, v4.2+ for sharded cluster transactions).
*   **Target Database**: KingbaseES instance. Ensure the version is compatible with your enterprise requirements.
*   **Access Rights**: Read access to the MongoDB cluster and Write/Admin access to the KingbaseES instance.
*   **Schema Design**: A finalized relational schema design document mapping MongoDB collections to KingbaseES tables.
*   **Migration Tooling**: ETL tools or scripts capable of extracting JSON documents and transforming them into SQL `INSERT` statements.
*   **Backup**: A verified, restorable backup of the source MongoDB data.

## Step 1: Schema Design and Table Creation

MongoDB’s flexible schema must be replaced with a rigid relational structure. This step involves defining tables, primary keys, and foreign keys to enforce referential integrity.

**Action**: Create the target tables in KingbaseES. Since specific MongoDB source schemas vary, use the following vendor-neutral SQL structure as a template. Adjust data types and constraints to match your specific business logic.

```sql
-- Example: Creating a normalized structure for a typical document entity
CREATE TABLE IF NOT EXISTS entities (
    entity_id SERIAL PRIMARY KEY,
    original_doc_id VARCHAR(255) UNIQUE NOT NULL, -- Maps to MongoDB _id
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(50) CHECK (status IN ('active', 'inactive', 'archived'))
);

CREATE TABLE IF NOT EXISTS entity_details (
    detail_id SERIAL PRIMARY KEY,
    entity_id INTEGER REFERENCES entities(entity_id) ON DELETE CASCADE,
    key_name VARCHAR(255),
    value_text TEXT,
    value_num NUMERIC,
    UNIQUE (entity_id, key_name)
);
```

**Note**: KingbaseES supports standard SQL constraints. Ensure that foreign key constraints are enabled to maintain referential integrity, which is a key advantage over document stores.

## Step 2: Data Extraction and Transformation (ETL)

Extract data from MongoDB and transform it into a format suitable for SQL insertion. This process requires flattening nested JSON structures into relational rows.

**Action**: Use your ETL tool to extract data. If using a script, ensure it handles the following:
1.  **Flattening**: Convert nested objects into separate rows in related tables.
2.  **Array Handling**: Convert embedded arrays into junction tables for many-to-many relationships.
3.  **Type Conversion**: Ensure JSON types (string, number, boolean) are correctly mapped to SQL types (VARCHAR, NUMERIC, BOOLEAN).

**Verification**: Check the transformation log for any records that failed to map. Unmapped records indicate schema mismatches that must be resolved before loading.

## Step 3: Data Loading

Load the transformed data into KingbaseES.

**Action**: Execute bulk insert operations. For large datasets, use KingbaseES’s bulk load utilities if available, or optimized multi-row `INSERT` statements.

```sql
-- Example: Bulk insert into entities table
INSERT INTO entities (original_doc_id, created_at, status)
VALUES
('mongo_doc_001', '2023-01-01 00:00:00', 'active'),
('mongo_doc_002', '2023-01-02 00:00:00', 'active');
```

**Note**: KingbaseES is a commercial database product. Consult the specific version documentation for optimal bulk load parameters.

## Step 4: Transaction Management

MongoDB supports multi-document transactions with ACID compliance and snapshot isolation starting from version 4.0 (replica sets) and version 4.2 (sharded clusters). However, SQL databases offer strict serializability and complex transactional logic across multiple tables.

**Action**: Wrap your data loading and validation steps in explicit transactions to ensure atomicity.

```sql
BEGIN;

-- Load data
INSERT INTO entities (...) VALUES (...);
INSERT INTO entity_details (...) VALUES (...);

-- Verify integrity within the transaction
-- If any step fails, ROLLBACK will revert all changes
COMMIT;
```

**Note**: KingbaseES supports high-availability testing solutions for various deployment architectures. Ensure your transaction logic is tested under failover conditions to verify that data integrity is maintained during infrastructure changes.

## Verification

After loading the data, perform rigorous verification to ensure data accuracy and integrity.

**Action**: Execute the following SQL queries to validate the migration.

1.  **Record Count Verification**:
    ```sql
    -- Compare counts between source (via ETL log) and target
    SELECT COUNT(*) FROM entities;
    ```

2.  **Referential Integrity Check**:
    ```sql
    -- Find orphaned records in detail table
    SELECT d.*
    FROM entity_details d
    LEFT JOIN entities e ON d.entity_id = e.entity_id
    WHERE e.entity_id IS NULL;
    ```

3.  **Data Sample Validation**:
    ```sql
    -- Verify specific fields match expected values
    SELECT original_doc_id, value_text
    FROM entity_details
    WHERE key_name = 'critical_field'
    LIMIT 10;
    ```

**Note**: The FAW Group migration case from MySQL to KingbaseES emphasized the importance of these validation steps to ensure data accuracy and integrity. Apply similar methodologies to your migration.

## Troubleshooting

Common issues during migration from MongoDB to SQL include:

*   **Schema Mismatch**: Nested structures that cannot be easily flattened.
    *   *Resolution*: Refine the schema design to better accommodate the data hierarchy. Consider using JSON columns if the SQL database supports them, but be aware that this may reduce query performance for structured data.
*   **Data Type Errors**: JSON types not mapping correctly to SQL types.
    *   *Resolution*: Update the ETL transformation logic to explicitly cast types. For example, ensure numeric strings are cast to `NUMERIC` or `INTEGER`.
*   **Performance Degradation**: Complex joins causing slow queries.
    *   *Resolution*: Analyze the execution plan. Add appropriate indexes on foreign keys and frequently queried columns.

## Rollback

If critical errors are detected during verification, execute the rollback procedure.

**Action**:

1.  **Stop Write Traffic**: Halt all application write operations to both MongoDB and KingbaseES.
2.  **Revert Configuration**: Update application configuration to point back to the MongoDB cluster.
3.  **Restore Data (If Necessary)**: If the KingbaseES load corrupted the source data (unlikely if source is read-only), restore from the MongoDB backup.
4.  **Resume Operations**: Restart the application and monitor for errors.

```sql
-- If you need to clear the KingbaseES table for a retry
TRUNCATE TABLE entity_details;
TRUNCATE TABLE entities;
```

**Note**: Maintain regular backups of the MongoDB cluster. Ensure that the backups are restorable before starting the migration.

## FAQ

### What are the prerequisites for migrating from MongoDB to KingbaseES?

You need a finalized relational schema, access to both MongoDB and KingbaseES instances, and ETL tools capable of transforming nested JSON into relational tables. KingbaseES is a commercial database software product, so ensure you have the appropriate licenses and support contracts.

### How do I handle MongoDB's multi-document transactions in SQL?

MongoDB supports multi-document transactions with ACID compliance and snapshot isolation starting from version 4.0 (replica sets) and version 4.2 (sharded clusters). In SQL, you use explicit `BEGIN`, `COMMIT`, and `ROLLBACK` statements to manage transactions across multiple tables, ensuring strict consistency and referential integrity.

### How can I verify data integrity after migration?

Verify integrity by comparing record counts, checking for orphaned records using foreign key constraints, and validating sample data against source records. Use SQL queries like `COUNT(*)` and `LEFT JOIN` checks to ensure no data was lost or corrupted during the transformation.

## Related reading

- [Relational Database Alternative to MongoDB: Baseline and TCO](https://www.kingbaseglobal.com/blog/tech-blog/relational-database-alternative-to-mongodb-baseline-and-tco/)
- [Assess MongoDB Migration Risks: Compatibility and Rollback](https://www.kingbaseglobal.com/blog/tech-blog/assess-mongodb-migration-risks-compatibility-and-rollback/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
