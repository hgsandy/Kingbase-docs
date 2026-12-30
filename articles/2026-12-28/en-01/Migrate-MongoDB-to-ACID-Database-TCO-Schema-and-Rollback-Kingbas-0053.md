# Migrate MongoDB to ACID Database: TCO, Schema and Rollback | Kingbase (金仓数据库)

![Precision tools arranged on linen representing technical migration planning](https://ewidget.top/media/3869612ad081047517c9bce8.png)

Migrating from MongoDB to a replacement for mongodb requires shifting from flexible schemas to strict ACID compliance. This tutorial details how to design referential integrity, configure high-availability clusters with witness nodes, and calculate Total Cost of Ownership for enterprise transactional systems.
## Prerequisites

Before beginning the migration from MongoDB to KingbaseES, ensure the following prerequisites are met. This procedure assumes a standard Linux environment.

*   **Software Versions**: Verify the specific versions of KingbaseES and MongoDB in use. Consult the vendor documentation for supported version pairs and compatibility matrices.
*   **Network Requirements**: Ensure network connectivity between the source MongoDB cluster, the target KingbaseES instances, and any intermediate migration tools. Firewall rules must allow traffic on required ports (e.g., MongoDB default port 27017, KingbaseES default port 5432).
*   **User Permissions**: The migration user must have read access to the MongoDB source collections and appropriate write/alter privileges on the target KingbaseES schema. For license management, ensure the KingbaseLAC server is accessible.
*   **Backup**: Perform a full backup of the existing MongoDB data and the target KingbaseES schema (if re-migrating) before starting.

## Schema Shock: NoSQL to Relational Design

The primary technical risk in migrating from a document store to a relational system is the "Schema Shock." MongoDB allows flexible, nested documents, which encourages application-side data validation. Enterprise transactional systems, however, require strict referential integrity and predictable performance under heavy write loads. Migrating without a structured schema design leads to performance degradation and data inconsistency.

The goal is to map MongoDB's nested documents to relational tables or JSONB columns while minimizing JOIN overhead. A converged database architecture, such as KingbaseES, supports multi-model data integration, including relational, document, time-series, vector, and GIS models. This allows you to store structured relational data and semi-structured document data in the same engine, eliminating the need for complex cross-database data integration.

To mitigate schema shock, follow this phased design strategy:

1.  Analyze Document Structure: Identify frequently accessed fields and nested arrays in your MongoDB collections. Fields accessed together should be grouped into the same relational table to reduce JOINs.
2.  Define Normalization Levels: Avoid over-normalization, which increases JOIN complexity. Aim for a balanced normalization level (typically 3NF) that preserves referential integrity without excessive joins.
3.  Leverage Multi-Model Capabilities: For data that remains semi-structured or changes frequently, use the document model support within KingbaseES. This allows you to store JSONB data alongside relational data, preserving the flexibility of MongoDB while maintaining ACID compliance for transactional fields.
4.  Index Strategy: Relational databases rely heavily on indexes for performance. Plan your indexing strategy before migration. Covering indexes for common query patterns can reduce the need for table scans.

## ACID vs. Eventual Consistency

MongoDB's default behavior often relies on eventual consistency for high throughput. Enterprise core systems, particularly those handling financial or critical business logic, require strict ACID (Atomicity, Consistency, Isolation, Durability) compliance. This shift is non-negotiable for ensuring data integrity during concurrent transactions.

KingbaseES is a commercial, ACID-compliant database software. It supports standard transaction isolation levels, including Read Committed, Repeatable Read, and Serializable. These levels provide the predictability required for complex business logic that cannot tolerate dirty reads or non-repeatable reads.

When evaluating the transition, consider these isolation level implications:

*   **Read Committed**: The default for many systems. It prevents dirty reads but allows non-repeatable reads. Suitable for reporting and read-heavy workloads.
*   **Repeatable Read**: Prevents dirty and non-repeatable reads. It ensures that once a transaction reads a row, it sees the same data throughout its duration, even if other transactions modify it. This is often the required level for core transactional systems.
*   **Serializable**: The highest isolation level. It prevents all anomalies, including phantom reads. It provides the strongest consistency guarantee but may impact concurrency and performance under heavy write loads.

To ensure a smooth transition, verify that your application's ORM or data access layer correctly handles these isolation levels. Test your critical transactions under Repeatable Read or Serializable isolation to identify potential deadlocks or performance bottlenecks before production cutover.

## HA & DR: Witness Nodes & Data Loss Mitigation

High availability is critical for enterprise systems. A single point of failure can lead to significant business disruption. KingbaseES provides robust High Availability (HA) solutions, including Read/Write Cluster and Clusterware Cluster, designed to ensure high availability and automatic switchover.

The Read/Write Cluster uses synchronous streaming replication to maintain a primary and standby instance. A key feature for failover reliability is the support for witness nodes. A witness node is a normal KingbaseES instance that is not part of the streaming replication cluster. Its purpose is to provide evidence that the primary server is unavailable, facilitating automatic failover to the standby.

To configure a resilient HA architecture, follow these steps:

1.  Deploy Primary and Standby Instances: Install KingbaseES on two separate nodes. Configure synchronous streaming replication between them.
2.  Configure Witness Node: Install a third instance as the witness node. This node does not hold data but participates in the quorum process. It ensures that the cluster can detect primary failure accurately and trigger failover.
3.  Enable Automatic Switchover: Configure the cluster to automatically switch to the standby instance if the primary fails. This process is designed to minimize data loss because synchronous replication ensures that committed transactions are written to the standby before acknowledging the client.
4.  Test Failover Scenarios: Simulate primary node failure to verify that the witness node triggers the switchover correctly and that the standby becomes the new primary.

For even higher availability, consider the Clusterware Cluster, which provides multi-node parallel services. This architecture is suitable for large-scale enterprise deployments requiring both high availability and high performance.

## TCO: Licensing & Support

Total Cost of Ownership (TCO) for a commercial database includes licensing, maintenance, infrastructure, and support. While open-source databases may have no licensing fees, they often incur higher operational costs due to the need for in-house expertise and lack of vendor accountability. KingbaseES is a commercial database software with a transparent licensing model designed for enterprise predictability.

KingbaseES provides KingbaseLAC (Kingbase License Access Control), a client-server (C/S) software license management system. This system simplifies license installation and management for large-scale deployments. It supports single installation and distribution to multiple clients, reducing administrative overhead.

When calculating TCO, consider these factors:

| TCO Component | Open-Source Approach | Commercial Approach (KingbaseES) |
| :--- | :--- | :--- |
| Licensing | No upfront fees. | Perpetual or subscription licensing via KingbaseLAC. |
| Maintenance | Internal team manages upgrades and patches. | Vendor-managed updates and patches included in support. |
| Support SLA | Community support or paid third-party. | Enterprise support SLAs with vendor accountability. |
| Infrastructure | May require polyglot persistence (multiple DBs). | Converged architecture reduces infrastructure complexity. |
| Risk Mitigation | High risk of vendor lock-in or lack of support. | Low risk with vendor-backed SLAs and commercial support. |

## Rollback: Database-Level Recovery

Even with thorough planning, migration failures can occur. A common failure mode is the inability of the new schema to handle peak concurrency, leading to deadlocks or performance degradation. A robust rollback plan is essential to minimize downtime and data loss.

The rollback procedure should be triggered if performance metrics (e.g., query latency, transaction throughput) fall below acceptable thresholds during the cutover phase. The goal is to revert to the previous MongoDB state safely and quickly.

To execute a safe rollback, follow these steps:

1.  Define Rollback Criteria: Establish clear metrics for triggering a rollback, such as query latency exceeding 500ms or transaction failure rate above 1%.
2.  Prepare Backup: Ensure a full backup of the existing MongoDB data is available. If a dual-write or logical replication strategy was used, ensure the replication lag is minimal before stopping writes to the new system.
3.  Execute Rollback: Stop the application write traffic to the new KingbaseES database. Revert the application configuration to point to the MongoDB cluster.
4.  Validate Data Consistency: Verify that the MongoDB cluster is healthy and that data is consistent. If any data was written to KingbaseES during the cutover window, assess whether it needs to be reconciled or discarded based on business rules.
5.  Resume Operations: Restart the application and monitor performance to ensure stability.

A successful rollback requires that the migration process is reversible. This means that data written to the new database during the cutover phase must be accounted for. If dual-write architecture is used, ensure that data is synchronized between the old and new systems before cutover.

## Verification

After migration, validate data consistency using the following methods:

*   **Row Count Comparison**: Compare the total document count in MongoDB with the row count in the corresponding KingbaseES tables.
*   **Checksum Validation**: For critical datasets, generate checksums (e.g., MD5 or SHA-256) of key fields in MongoDB and compare them with the corresponding fields in KingbaseES.
*   **Query Result Verification**: Execute a sample of complex queries (including joins and aggregations) on both systems and compare the results for accuracy and completeness.
*   **ACID Compliance Check**: Verify that concurrent transactions in KingbaseES adhere to the configured isolation levels by running stress tests and checking for anomalies like dirty reads or phantom reads.

## Troubleshooting

Common issues during migration include "Schema Shock" errors. Below are typical problems and solutions:

*   **JSONB Parsing Errors**: If migrating semi-structured data to JSONB columns, ensure that the source JSON is well-formed. Use KingbaseES's `jsonb` validation functions to check data integrity before bulk insertion.
*   **Foreign Key Constraint Violations**: When converting to relational tables, ensure that all referenced keys exist in the parent tables. Disable constraints temporarily during bulk load if necessary, but re-enable and verify them immediately after.
*   **Index Performance Degradation**: If query performance drops, review the execution plans. Ensure that indexes are created on frequently queried columns. Consider using covering indexes for common query patterns.
*   **License Management Issues**: If KingbaseLAC client agents (`lac_agent`) fail to connect, verify network connectivity to the KingbaseLAC server and ensure the installation script was executed with the correct parameters for the specific KingbaseES version.

## FAQ

### What are the key risks and mitigation strategies for migrating from a schema-less document model to a schema-based relational structure?

The key risk is "Schema Shock," where the lack of referential integrity in MongoDB clashes with the strict requirements of relational systems. Mitigation involves analyzing document structures, defining appropriate normalization levels, leveraging multi-model capabilities for semi-structured data, and implementing a robust indexing strategy before migration.

### How does a converged database architecture handle multi-model data integration compared to polyglot persistence?

A converged database, such as KingbaseES, supports unified storage and hybrid access for relational, document, time-series, vector, and GIS models within a single engine. This eliminates the need for cross-database data integration and reduces infrastructure complexity. Polyglot persistence requires managing multiple databases, each optimized for a specific data model, which increases operational overhead and complexity.

### What are the specific HA and DR capabilities for ensuring data durability during failover?

KingbaseES provides High Availability through Read/Write Cluster and Clusterware Cluster. The Read/Write Cluster uses synchronous streaming replication to ensure data durability. It supports witness nodes for failover evidence, which enables automatic switchover to the standby instance. This architecture ensures that committed transactions are replicated to the standby before being acknowledged, minimizing the risk of data loss during a primary node failure.

## Related reading

- [MongoDB Alternative: Enterprise TCO and Support](https://www.kingbaseglobal.com/blog/tech-blog/mongodb-alternative-enterprise-tco-and-support/)
- [MongoDB Alternative: Diagnose Licensing, Scaling and TCO](https://www.kingbaseglobal.com/blog/tech-blog/mongodb-alternative-diagnose-licensing-scaling-and-tco/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
