# MongoDB Alternatives Comparison: Licensing | Kingbase (金仓数据库)

![Precision tools arranged on a workshop surface for technical evaluation](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c6e268b0-c6d5-4d10-9391-c6a6242a895a.webp)


Enterprise architects in Malaysia are increasingly seeking reliable mongodb alternatives comparison data to address rising licensing costs, support limitations, and data sovereignty concerns. This evaluation moves beyond simple feature parity to analyze Total Cost of Ownership, vendor accountability, and the technical realities of replacing a native document store with a commercial relational system like KingbaseES.
## Prerequisites and Environment Setup

Before initiating the migration from a document-oriented NoSQL database to a commercial relational system like KingbaseES, ensure the following prerequisites are met. This procedure assumes a target environment running KingbaseES V9 on a supported operating system (Linux, Windows, or Kylin) and hardware architecture (x86_64, Loongson, Phytium, or Shenwei).

Required Components:
*   Source Database: A running MongoDB instance with accessible collections and data.
*   Target Database: KingbaseES V9 installed and configured. Ensure the `sys_*` prefixed tools are available in the system path.
*   Network Connectivity: Bidirectional network access between the source and target for data synchronization and verification.
*   Administrative Access: Root or equivalent privileges on the target server to configure replication and security settings.

## Step 1: Configure High Availability and Replication

KingbaseES supports high availability through one-primary/one-standby and one-primary/multi-standby cluster architectures. Configure these settings to ensure data and instance-level fault tolerance before beginning data migration.

1.  Configure Primary-Standby Replication:
    Edit the `sys_hba.conf` file to allow replication connections from standby nodes.
    ```text
    # Example sys_hba.conf entry for replication
    host    replication     all             <standby_ip>/32           md5
    ```
2.  Initialize Standby Node:
    Use `sys_dump` to create a base backup from the primary, then restore it on the standby node.
    ```bash
    # On Primary
    sys_dump -U <admin_user> -F c -b -f /backup/base_backup.gz <database_name>

    # On Standby
    sys_restore -U <admin_user> -d <database_name> /backup/base_backup.gz
    ```
3.  Enable Logical Replication:
    For near-zero downtime migration, enable logical replication on the target KingbaseES instance. This allows synchronization of data changes from the source system.
    ```sql
    -- On KingbaseES Target
    ALTER SYSTEM SET wal_level = 'logical';
    SELECT sys_reload_conf();
    ```

## Step 2: Migrate Document Data

KingbaseES provides a 'Document Model' (KES Document) designed for the storage, querying, and management of document-based information. This feature supports data storage in flexible document formats, such as JSON, while maintaining relational engine strengths.

1.  Map Schema:
    Identify MongoDB collections and embedded documents. Map these to relational tables or JSON columns in KingbaseES. For complex nested structures, consider normalization or specific JSON handling using KingbaseES's SQL-compatible JSON functions.
2.  Execute Data Transfer:
    Use standard ETL tools or native migration utilities to transfer data. Ensure data types are correctly mapped, especially for JSON/JSONB fields.
    ```bash
    # Example command using sys_dump/sys_restore for structured data
    # Note: Specific MongoDB-to-KingbaseES migration tools may vary; verify with vendor documentation.
    ```
3.  Verify Document Storage:
    Confirm that documents are stored correctly in the KES Document format.
    ```sql
    -- Verify JSON data integrity
    SELECT json_data FROM <table_name> WHERE id = <document_id>;
    ```

## Step 3: Configure Distributed Scalability (Optional)

For workloads requiring horizontal scalability, KingbaseES utilizes the KSOne suite of distributed solutions. This includes KES Sharding for OLTP applications, KES TDC for distributed transactional processing, and KES ADC for analytical workloads.

1.  Assess Scalability Needs:
    Determine if the workload requires geographical distribution or high-volume transactional scaling.
2.  Deploy KSOne Solution:
    If KES Sharding is required, configure the sharding cluster to distribute and replicate data across independent KingbaseES databases.
    ```sql
    -- Example: Configure sharding parameters (Verify exact syntax with vendor documentation)
    ALTER SYSTEM SET ksone_sharding_enabled = on;
    SELECT sys_reload_conf();
    ```

## Step 4: Verification and Validation

Rigorous verification is essential to ensure data integrity and performance meet requirements.

1.  Data Integrity Check:
    Compare record counts and checksums between the source MongoDB and target KingbaseES. Verify that JSON fields are correctly stored and retrievable.
    ```sql
    -- Check record count
    SELECT COUNT(*) FROM <table_name>;
    ```
2.  Performance Benchmarking:
    Run workload simulations to ensure query response times and throughput meet SLA requirements. Compare performance against MongoDB baselines.
3.  Functionality Testing:
    Execute application test suites to verify that all business logic functions correctly with the new database. Pay special attention to complex queries and transactional workflows.
4.  Security Audit:
    Verify that access controls, encryption, and audit logging are configured according to enterprise security policies. Ensure compliance with relevant data protection regulations, such as Malaysia's PDPA, which mandates strict handling of personal data but does not create a blanket data-residency mandate.

## Troubleshooting

*   Replication Lag: If logical replication lags, check network connectivity and server resources. Ensure the `wal_level` is set to `logical`.
*   JSON Parsing Errors: If JSON data fails to parse, verify the data format matches KingbaseES's expected JSON structure. Use `sys_stat_statements` to identify slow queries related to JSON processing.
*   Sharding Issues: If KES Sharding fails to distribute data, verify the shard key configuration and network connectivity between shard nodes.

## Rollback Procedure

In the event of critical failures during the cutover, execute the following rollback steps:

1.  Traffic Re-routing:
    Switch application traffic back to the MongoDB environment.
2.  Data Synchronization:
    If any new data was written to KingbaseES during the cutover, identify it and either discard or manually reconcile with the MongoDB source.
3.  System Restoration:
    Ensure the MongoDB environment is fully operational and data-consistent. If logical replication was used, stopping the replication stream and reverting to the pre-migration snapshot allows for a clean rollback.

## FAQ

### What are the prerequisites for migrating from MongoDB to KingbaseES?

Prerequisites include a running MongoDB instance, a configured KingbaseES V9 target environment on supported OS/hardware, network connectivity for replication, and administrative access. Ensure `sys_*` tools are available and high availability settings are configured.

### How does KingbaseES handle document data compared to MongoDB?

KingbaseES provides a 'Document Model' (KES Document) that supports flexible document formats like JSON within a relational engine. This allows for schema flexibility while maintaining relational integrity, ACID transactions, and robust security models.

### What are the high availability options in KingbaseES?

KingbaseES supports one-primary/one-standby and one-primary/multi-standby cluster architectures for fault tolerance. For horizontal scalability, it offers KSOne solutions including KES Sharding, KES TDC, and KES ADC.

### How can I verify data integrity after migration?

Verify data integrity by comparing record counts and checksums between source and target. Use SQL queries to check JSON field storage and retrieve data to ensure correct formatting. Run performance benchmarks and functional tests to validate application behavior.

### What is the rollback strategy for a KingbaseES migration?

The rollback strategy involves re-routing traffic to the legacy MongoDB system, reconciling any new data written to KingbaseES, and restoring the MongoDB environment. If logical replication was used, stopping the replication stream and reverting to a pre-migration snapshot facilitates a clean rollback.

## Related reading

- [SQL Server Alternatives: Compatibility, TCO](https://www.kingbaseglobal.com/blog/tech-blog/sql-server-alternatives-compatibility-tco/)
- [SQL Server Alternatives Comparison for Enterprise Migration](https://www.kingbaseglobal.com/blog/tech-blog/sql-server-alternatives-comparison-for-enterprise-migration/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
