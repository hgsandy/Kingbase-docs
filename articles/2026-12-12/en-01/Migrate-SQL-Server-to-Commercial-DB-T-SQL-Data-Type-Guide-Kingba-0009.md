# Migrate SQL Server to Commercial DB: T-SQL & Data Type Guide | Kingbase (金仓数据库)

*Technical tools arranged for precision assessment, symbolizing the careful migration process from SQL Server to KingbaseES*


Migrating from Microsoft SQL Server to a commercial **KingbaseES** instance requires more than a software swap. Enterprise architects must address T-SQL compatibility gaps, map data types precisely, and configure high-availability clusters with witness nodes. This guide provides the technical steps to validate parity, optimize performance, and ensure safe rollback during on-premises transitions.
## Prerequisites for T-SQL Compatibility Assessment

A successful migration to a commercial database alternative begins with a rigorous code audit. Microsoft SQL Server relies heavily on T-SQL, a proprietary procedural language. KingbaseES is a commercial enterprise database that does not natively execute T-SQL. Attempting a direct "lift-and-shift" without refactoring leads to immediate syntax failures.

The assessment phase must identify every dependency. You need to inventory stored procedures, triggers, views, and user-defined functions. The goal is to define a compatibility layer strategy. This usually involves rewriting T-SQL logic into the target database's procedural language, such as PL/pgSQL, or abstracting the logic at the application layer.

Before proceeding, ensure the following prerequisites are met:

*   Source Inventory: A complete list of all T-SQL objects, including dependencies and execution contexts.
*   Target Environment: A staging environment running KingbaseES V9R1C10 or later, isolated from production traffic.
*   Compatibility Assessment Plan: A vendor-neutral procedure for assessing data type and syntax compatibility, as no official mapping matrix is provided.
*   Resource Planning: Calculation of CPU and memory overhead for the procedural rewrite process.

Do not assume automatic compatibility. The absence of native T-SQL support means that every line of procedural code requires manual review or conversion. T-SQL conversion requires manual refactoring or third-party tools; no native T-SQL support or official migration scripts are evidenced.

## Assessing Data Type Compatibility

Data type mapping is the most common source of integrity loss during migration. SQL Server uses specific types like `datetime2` and `nvarchar` that do not have identical counterparts in all relational databases.

KingbaseES follows SQL standards closely, but exact 1:1 parity requires verification. The following procedure outlines how to assess compatibility for common SQL Server types.

1.  Identify the SQL Server data type (e.g., `datetime2`, `nvarchar(max)`, `bit`, `uniqueidentifier`, `money`).
2.  Determine the equivalent standard SQL type in KingbaseES (e.g., `TIMESTAMP`, `TEXT`, `BOOLEAN`, `UUID`, `NUMERIC`).
3.  Verify precision and length constraints. For `nvarchar`, check if KingbaseES character set definitions match the source. For `datetime2`, verify if the target column supports fractional seconds.
4.  Test boundary values in the staging environment. Insert minimum/maximum dates and empty strings to verify stored values match the source exactly.

When mapping `nvarchar`, note that KingbaseES handles Unicode data efficiently, but character set definitions must match the source. For `datetime2`, precision loss can occur if the target column does not support fractional seconds. Always validate the range of dates. SQL Server supports a wider range of years than standard SQL timestamps in some configurations.

Test these mappings in the staging environment. Insert boundary values (e.g., minimum/maximum dates, empty strings) and verify the stored values match the source exactly.

## Converting Stored Procedures and Triggers

Converting T-SQL stored procedures requires rewriting the procedural logic. Since KingbaseES does not support T-SQL syntax, you must translate the logic into the target's supported procedural language.

Triggers present a specific performance challenge during bulk data imports. In SQL Server, triggers fire for every row inserted. In KingbaseES, the same behavior applies. Firing triggers during a large migration batch causes significant performance degradation and potential deadlocks.

Follow these steps to manage procedural migration and trigger behavior:

1.  Disable Triggers: Before initiating bulk data imports, disable all relevant triggers. This reduces the overhead of transaction logging and constraint checking for each row.
2.  Execute Bulk Load: Import the data using optimized methods, such as the binary format for COPY operations. This method is faster but less portable across architectures.
3.  Re-enable Triggers: After the import completes successfully, re-enable the triggers.
4.  Validate Logic: Run a sample of transactions to ensure the rewritten stored procedures execute without syntax errors.

Ensure that trigger transactions remain consistent with business transactions. If a trigger modifies data, it must be part of the same transaction block to avoid partial updates or deadlocks.

## Configuring High Availability with Witness Nodes

SQL Server Always On Availability Groups provide robust failover capabilities. KingbaseES achieves similar resilience through streaming replication clusters. For on-premises deployments, configuring a witness node is critical for automatic failover decisions.

A witness node is a normal KingbaseES instance. It is not part of the streaming replication cluster itself. Its purpose is to provide evidence that the primary server is unavailable, allowing the secondary node to take over. This prevents split-brain scenarios.

Use the following procedure to add a witness node in KingbaseES V9R1C10:

1.  Expand the Cluster: Identify the existing primary and secondary nodes in your streaming replication setup.
2.  Configure SSH Settings: Set up SSH settings for the new witness node. Ensure the same SSH configuration used for adding standard nodes.
3.  Complete the Node Configuration Process: Finalize the node configuration. The witness node will now monitor the primary's health.

This setup ensures that if the primary node fails, the witness node confirms the failure, and the secondary node promotes itself automatically. This mirrors the quorum-based failover logic found in other commercial enterprise databases.

## Performance Tuning for Bitmap Scans and Bulk Imports

Performance tuning in KingbaseES requires attention to specific parameters that affect query execution and data ingestion. Two key areas are asynchronous I/O for scans and the format used for bulk data transfers.

The `effective_io_concurrency` parameter controls asynchronous I/O requests. In KingbaseES, this parameter defaults to `1`. It currently affects only bitmap heap scans. Increasing this value can improve performance on systems with multiple independent drives, such as RAID 0 striping or RAID 1 mirroring.

Set `effective_io_concurrency` to the number of independent drives. The allowed range is `1` to `1000`. Set it to `0` to disable asynchronous I/O requests. Test this setting in your staging environment to determine the optimal value for your hardware.

For bulk imports, consider the binary format. The binary format option causes all data to be stored and read in binary format. This is faster than text or CSV formats. However, binary-format files are less portable across machine architectures and KingbaseES versions. They are also data type specific. You cannot output a `smallint` in binary format and read it into an `integer` column if the sizes differ.

Use binary format for performance-critical migrations within the same architecture. Use text or CSV for cross-version or cross-platform migrations.

## Validation, Troubleshooting, and Rollback Procedures

Validation ensures that the migration meets business requirements. Troubleshooting addresses failures during the process. Rollback procedures protect data integrity if the migration cannot be completed.

Start by verifying data integrity. Compare row counts, checksums, and sample data between the source SQL Server and the target KingbaseES instance. Pay special attention to complex relational joins and aggregations. Ensure that the rewritten stored procedures return the same results as the original T-SQL code.

If a migration batch fails integrity checks, follow this rollback strategy:

1.  Stop Services: Halt all application connections to the target database.
2.  Preserve Evidence: Keep the current state of the target database for root cause analysis. Do not overwrite the failed state immediately.
3.  Restore from Backup: Use KingbaseES backup and restore capabilities to revert to the pre-migration state. The first step after data loss is to recover lost data as quickly as possible.
4.  Analyze Root Cause: Review logs and trigger states. Identify if the failure was due to syntax errors, data type mismatches, or trigger deadlocks.
5.  Retry or Refactor: Fix the identified issues and retry the migration, or proceed with application-level refactoring if necessary.

Maintain a detailed log of all validation steps. This log is essential for auditing and future migration planning.

## FAQ

### What are the prerequisites for migrating SQL Server workloads to a commercial alternative like KingbaseES?

You must complete a full T-SQL code audit, define a procedural language conversion strategy, and set up an isolated staging environment running KingbaseES V9R1C10 or later.

### How does the target commercial database handle T-SQL syntax and stored procedure conversion?

KingbaseES does not natively execute T-SQL. You must rewrite T-SQL logic into the target's supported procedural language, such as PL/pgSQL, or abstract the logic at the application layer.

### What are the common failure modes in SQL Server to commercial database migrations?

Common failures include T-SQL syntax errors, data type precision loss (especially with `datetime2` and `nvarchar`), and performance degradation caused by firing triggers during bulk data imports.

### How to verify data integrity after migrating complex relational joins?

Compare row counts, checksums, and sample query results between the source and target. Validate that rewritten stored procedures return identical results for complex aggregations and joins.

### What is the rollback strategy if migration fails during validation?

Stop application connections, preserve the current database state for analysis, and use KingbaseES backup and restore capabilities to revert to the pre-migration snapshot.

## Related reading

- [SQL Server Alternative TCO: Licensing and Migration](https://www.kingbaseglobal.com/blog/tech-blog/sql-server-alternative-tco-licensing-and-migration/)
- [SQL Server Alternative: Assessing Commercial TCO and T-SQL](https://www.kingbaseglobal.com/blog/tech-blog/sql-server-alternative-assessing-commercial-tco-and-t-sql/)
- [Migrate SQL Server: T-SQL Compatibility, TCO & Rollback](https://www.kingbaseglobal.com/blog/tech-blog/migrate-sql-server-t-sql-compatibility-tco-rollback/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
