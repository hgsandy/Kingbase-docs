# On-Premises MongoDB Alternative: Licensing and Migration | Kingbase (金仓数据库)

![A precision screwdriver set arranged in foam cutouts on a linen surface, representing the careful selection and configuration of on-premises database tools.](https://ewidget.top/media/4948ccd697b525b5c1ff83e8.png)

Evaluating an on-premises mongodb alternative requires balancing schema flexibility against strict commercial licensing and support SLAs. This guide provides a decision-trade-off framework for enterprise data architects to assess total cost of ownership, data sovereignty, and migration control. It focuses on commercial database options that ensure operational independence and verifiable support guarantees for document-data workloads.
## Prerequisites

Before attempting to migrate from MongoDB to an on-premises commercial database like KingbaseES, ensure the following prerequisites are met. KingbaseES is commercial software; it is not open-source or source-available.

*   Hardware: General-purpose hardware capable of running the target database software, either on-premises or in a private cloud environment.
*   Software: KingbaseES installed and configured. Note that KingbaseES supports storing, indexing, and querying JSON documents, but it is a relational database at its core.
*   Access: Administrative access to both the source MongoDB instance and the target KingbaseES environment.
*   Assessment Tools: Scripts or tools to inventory MongoDB collections, indexes, and application code dependencies.
*   Licensing: Understanding of KingbaseES licensing models (Core-based, Server-based, vCPU, Site License, or Hybrid) and KingbaseLAC for license management if applicable.

## Setup and Configuration

This section outlines the initial configuration steps for a KingbaseES environment intended to host migrated data.

1.  Install KingbaseES: Install the commercial database software on the designated general-purpose hardware.
2.  Configure Network: Ensure the database server is accessible from the application tier. Configure firewalls to allow traffic only from authorized IP ranges.
3.  Initialize Database: Create the target database instance.
4.  Configure JSON Support: Ensure the database engine is configured to handle JSON data types efficiently. KingbaseES supports storing, indexing, and querying JSON documents.
5.  Set Up Licensing: If using KingbaseLAC, configure the client-server license management system. This allows a single installation of licenses for distribution to multiple clients, which is useful for large-scale client licensing scenarios.

## Migration Assessment and Execution

Migration from MongoDB to KingbaseES involves significant technical challenges. Unlike a simple data copy, this process requires aligning data models and application code.

### Step 1: Inventory and Analysis

1.  Inventory Objects: List all MongoDB collections, indexes, and stored procedures.
2.  Analyze Code: Review application code for MongoDB-specific drivers, aggregation pipelines, and query structures.
3.  Estimate Volume: Calculate the total data volume and required network bandwidth for transfer.

### Step 2: Schema and Code Adaptation

KingbaseES implements features compatible with Oracle syntax and functions to reduce migration workload in relational contexts, but MongoDB is a document database. You must map MongoDB document structures to KingbaseES tables or JSON columns.

1.  Map Data Types: Convert MongoDB document fields to KingbaseES data types. For semi-structured data, use KingbaseES's native JSON support.
2.  Refactor Queries: Rewrite MongoDB queries into SQL or KingbaseES-specific functions.
3.  Handle Aggregations: Translate MongoDB aggregation pipelines into SQL queries or KingbaseES functions.

### Step 3: Data Transfer

1.  Extract: Use ETL processes or data replication tools to extract data from MongoDB. For high-frequency access or very large data volumes, ETL processes, data replication, or message queues are recommended alternatives to real-time DBLink access.
2.  Transform: Apply the schema mapping defined in Step 2.
3.  Load: Insert data into KingbaseES. Verify that JSON documents are stored, indexed, and queryable correctly.

## Verification

After migration, perform the following checks to ensure data integrity and functionality.

*   Row Count Validation: Compare the number of documents in MongoDB with the corresponding records in KingbaseES.
*   JSON Integrity: Query specific JSON documents in KingbaseES to ensure they are stored and indexed correctly.
*   Application Testing: Run application unit tests against the KingbaseES instance to verify that queries return expected results.
*   Performance Baseline: Measure query latency and throughput against the previous MongoDB baseline.

## Troubleshooting

Common issues during migration and their potential causes:

*   JSON Parsing Errors: Ensure the JSON data in MongoDB is well-formed. KingbaseES expects valid JSON strings.
*   Index Mismatch: MongoDB indexes do not directly translate to KingbaseES indexes. Rebuild indexes in KingbaseES based on query patterns.
*   Connection Timeouts: Check network configuration and KingbaseES `sys_hba.conf` (KingbaseES uses `sys_*` prefixed configuration files) to ensure the application server is allowed to connect.
*   Licensing Errors: If KingbaseLAC is used, verify that the license server is reachable and that the client has a valid license token.

## Rollback

In case of migration failure, follow these steps to rollback:

1.  Stop Application: Halt all write operations to the database.
2.  Restore Source: If the source MongoDB was modified during a dual-write strategy, revert to the last known good snapshot.
3.  Revert Application Config: Switch the application configuration back to point to the MongoDB instance.
4.  Verify Source Integrity: Ensure the MongoDB data is consistent and accessible.
5.  Resume Service: Restart the application and monitor for errors.

## Licensing and TCO Impact

Commercial databases require specific licensing, which impacts the Total Cost of Ownership (TCO). KingbaseES offers an adaptive product pricing model:

*   Core-based Licensing: Charges based on the number of processor cores.
*   Server-based Licensing: Charges per server instance.
*   vCPU Licensing: Suitable for virtualized or cloud environments.
*   Site License: Allows unlimited usage at a specified location.
*   Hybrid Billing: Combines different models for core business and edge nodes.

KingbaseLAC is a client-server (C/S) software license management system designed for large-scale client licensing scenarios. It allows a single installation of licenses for distribution to multiple clients.

## Enterprise-Grade Operational Resilience

KingbaseES provides enterprise-grade partitioning, compression, security, backup/restore, and disaster recovery. These features are critical for on-premises deployments that require high availability and data protection.

*   Partitioning: Allows for efficient management of large datasets.
*   Compression: Reduces storage costs and improves I/O performance.
*   Security: Includes encryption and access control features.
*   Backup/Restore: Ensures data can be recovered in case of failure.
*   Disaster Recovery: Supports replication and clustering capabilities to ensure high availability.

Unplanned downtime causes include site failures, cluster failures, node failures, network failures, storage failures, data corruption, human errors, and resource exhaustion. Proper configuration of these resilience features helps mitigate these risks.

## FAQ

### Which commercial databases offer native on-premises deployment with full enterprise support?

Commercial databases such as KingbaseES offer native on-premises deployment on general-purpose hardware. They provide enterprise support, though specific Service Level Agreements (SLAs) and response times are defined by the vendor contract and should be verified directly.

### What are the primary trade-offs between open-source document databases and commercial alternatives regarding support and compliance?

Open-source databases rely on community support or paid add-ons, which may lack guaranteed response times. Commercial alternatives provide dedicated engineering support and assume liability for the software's performance, reducing operational risk. Specific compliance certifications should be verified against the vendor's current documentation.

### How does the migration complexity compare when moving from MongoDB to a relational vs. document-oriented commercial database?

Migration complexity depends on the target database's schema flexibility. Commercial databases like KingbaseES support JSON document storage and indexing, facilitating migration from MongoDB. However, adapting application code and data models remains a significant challenge regardless of the target type.

### What specific features in a commercial database ensure backward compatibility with MongoDB's aggregation pipelines and data types?

Support for native JSON data types, JSON indexing, and complex document structures ensures compatibility. Multi-shard queries that combine relational and JSON data also help maintain functionality during migration. Note that KingbaseES Sharding supports relational/SQL and multi-shard queries.

### How can organizations verify that a commercial on-premises database meets their specific data sovereignty and security requirements?

Organizations should verify on-premises deployment capabilities, control over encryption keys, network isolation options, and internal control over backup and restore processes. Commercial vendors should provide documentation and support to validate these controls.

## Related reading

- [Evaluate MongoDB Alternatives: TCO](https://www.kingbaseglobal.com/blog/tech-blog/evaluate-mongodb-alternatives-tco/)
- [MongoDB Alternative: Enterprise TCO and Support](https://www.kingbaseglobal.com/blog/tech-blog/mongodb-alternative-enterprise-tco-and-support/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
