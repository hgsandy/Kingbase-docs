# MongoDB Replacement: Schema Mapping and Migration Strategy | Kingbase (金仓数据库)

![Precision tools arranged on linen for a technical migration strategy](https://ewidget.top/media/751eb74199832cdbcc6443ff.png)

## Prerequisites

Before initiating the migration from MongoDB to KingbaseES, ensure the following environment and software requirements are met. This guide assumes a migration to KingbaseES V9 or later, which supports the necessary JSON/JSONB document models and high-availability features.

*   Target Database: KingbaseES V9 (Commercial Software).
*   Source Database: MongoDB (Version compatible with your application).
*   Hardware: Server infrastructure supporting KingbaseES ecosystem adaptation (verified against KingbaseES compatibility lists for CPUs, storage, and OS).
*   Software Dependencies:
    *   KingbaseES client tools (e.g., `ksql`).
    *   Migration utilities for parallel data export/import.
    *   Network connectivity between source and target clusters.
    *   Administrative privileges on both source and target databases.

## Step 1: Schema Mapping and Configuration

MongoDB uses a schema-less, document-oriented model. KingbaseES supports similar flexibility through JSON and JSONB data types, allowing for nested objects, arrays, and binary data without rigid pre-defined table structures.

1.  Analyze Source Schema: Review MongoDB collections to identify common fields, nested levels, and data types.
2.  Design Target Tables: Create relational tables for structured, frequently queried attributes.
3.  Configure JSONB Columns: Add `JSONB` columns to store flexible, semi-structured data. This preserves the original document structure while enabling SQL indexing and querying.
    *   *Note:* Ensure that application queries are refactored to use standard SQL or KingbaseES-specific JSON operators instead of MongoDB query language.
4.  Set Access Control: Configure role-based access control (RBAC) to protect both relational and document data components.

## Step 2: Data Migration Execution

KingbaseES provides parallel data export and import capabilities, supporting both homogeneous and heterogeneous data migration. This reduces the workload associated with moving data from other systems.

1.  Initial Data Load:
    *   Perform a full data dump from the MongoDB source.
    *   Import the data into KingbaseES using parallel import tools.
    *   *Verification:* Check import logs for errors. Verify row counts match the source.
2.  Enable Change Data Capture (CDC):
    *   Set up CDC to track inserts, updates, and deletes in the source MongoDB system.
    *   *Note:* Specific CDC configuration parameters are vendor-specific; verify with KingbaseES documentation for your version.
3.  Synchronize Data:
    *   Run the CDC process to keep the KingbaseES target synchronized with the source.
    *   Monitor the lag between source and target to ensure real-time or near-real-time consistency.
4.  Validate Data Consistency:
    *   Compare row counts and checksums between source and target.
    *   Verify application functionality using a subset of production traffic against the target database.

## Step 3: High Availability Configuration

KingbaseES offers a comprehensive high-availability solution designed to address unpredictable downtime and planned maintenance. It supports automatic failover and multiple clustering modes, including physical and logical synchronization.

1.  Deploy High-Availability Cluster:
    *   Configure KingbaseES clustering modes (physical or logical synchronization) based on your latency and consistency requirements.
    *   *Note:* Physical and logical synchronization options allow for flexible deployment architectures.
2.  Configure Automatic Failover:
    *   Set up automatic failover mechanisms to handle instance and hardware failures.
    *   *Verification:* Test failover scenarios to ensure the system switches to the standby node without manual intervention.
3.  Establish Backup Strategies:
    *   Configure physical and logical backups to ensure data recovery in case of failure.
    *   *Note:* KingbaseES supports various backup methods; select those that align with your recovery time objectives (RTO).

## Step 4: Verification

Post-migration verification is critical to ensure data integrity and application functionality.

1.  Data Integrity Checks:
    *   Run SQL queries to compare row counts and checksums between the source and target databases.
    *   Example: `SELECT count(*) FROM target_table;`
2.  Query Validation:
    *   Run critical application queries against the new KingbaseES database to verify results match the source.
    *   Ensure JSONB queries return expected nested structures.
3.  Performance Testing:
    *   Conduct load testing to ensure the new system meets performance SLAs.
    *   Monitor write throughput, latency (99th percentile), and resource utilization.
4.  Application Monitoring:
    *   Monitor application logs for errors or anomalies during the initial transition period.

## Troubleshooting

*   CDC Lag: If CDC lag increases, check network bandwidth and source database load. Ensure KingbaseES parallel import tools are not blocking write operations.
*   JSONB Indexing Errors: If JSONB queries are slow, verify that appropriate GIN indexes are created on JSONB columns.
*   Failover Issues: If automatic failover does not trigger, check cluster configuration and network connectivity between nodes. Ensure physical/logical synchronization is stable.

## Rollback

If critical issues arise during the cutover, execute the rollback plan immediately.

1.  Switch Connections: Revert application connection strings to point to the source MongoDB database.
2.  Verify Source State: Ensure the source database remains in a consistent state throughout the migration process.
3.  Clean Up Target: Optionally, drop the migrated data in KingbaseES if it was not needed for further analysis.
4.  Post-Mortem: Analyze the failure mode (e.g., data inconsistency, performance degradation) before attempting migration again.

## FAQ

### Can KingbaseES replace MongoDB for applications requiring flexible JSON schemas?

Yes. KingbaseES supports JSON and JSONB data types, allowing for the storage and querying of flexible document structures without pre-defining rigid table schemas.

### How does KingbaseES handle high availability compared to MongoDB's replica sets?

KingbaseES provides automatic failover and supports physical and logical synchronization. This offers a more predictable high-availability solution than MongoDB's replica set elections.

### What is the migration effort for moving from MongoDB to KingbaseES?

Migration requires schema mapping and application refactoring to use standard SQL. KingbaseES provides parallel data export/import tools to facilitate the data transfer process.

### Does KingbaseES support ACID transactions for document data?

Yes. KingbaseES is a commercial relational database that supports full ACID transactional integrity for all data types, including JSON documents.

### Is KingbaseES a drop-in replacement for MongoDB drivers?

No. KingbaseES is not a drop-in replacement for MongoDB drivers. Applications must be refactored to use standard SQL and compatible drivers instead of the MongoDB query language.

## Related reading

- [MongoDB Alternative: Enterprise TCO and Support](https://www.kingbaseglobal.com/blog/tech-blog/mongodb-alternative-enterprise-tco-and-support/)
- [MongoDB Alternative: Diagnose Licensing, Scaling and TCO](https://www.kingbaseglobal.com/blog/tech-blog/mongodb-alternative-diagnose-licensing-scaling-and-tco/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
