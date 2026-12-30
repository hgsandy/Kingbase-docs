# Migrate Oracle PL/SQL for Financial Services: Verify | Kingbase (金仓数据库)

![Validation stamp and blank test sheet under morning window light](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/fd8b4682-428a-482c-92ce-5a52220febaa.webp)


Migrating Oracle PL/SQL for financial services demands a strategy that prioritizes data integrity and rollback readiness over simple syntax translation. This tutorial outlines a phased approach using KingbaseES V009R002C012+ to ensure zero-downtime for high-concurrency OLTP workloads. You will configure real-time synchronization via KFS, validate complex PL/SQL compatibility, and execute a verified cutover with immediate fallback options.
## Prerequisites: Verify PL/SQL Feature Parity

Financial institutions often assume that syntax compatibility equals functional parity. This assumption can lead to runtime failures in complex stored procedures. Before initiating migration, you must verify that the target database supports the specific PL/SQL constructs used in your Oracle environment. KingbaseES V009R002C012 enhances Oracle compatibility across SQL, PL/SQL, and client interfaces. In verified banking cases, zero modification was achieved for specific PL/SQL constructs.

You must map your existing Oracle logic to KingbaseES capabilities. The target database supports a multi-syntax native compatibility framework that is pluggable and extensible. Specifically, verify the following features in your Oracle schemas:

*   Collection Initialization: The database supports `NEW` initialization for nested tables and variable arrays. This matches the Oracle collection variable initialization method.
*   Rowtype Matching: When calling stored procedures, the system automatically identifies and matches different table record type parameters (`%ROWTYPE`). This reduces code adjustment costs.
*   Deterministic Functions: You can declare the `DETERMINISTIC` keyword in package headers. The system does not require you to repeat this declaration in the package body.
*   Parallel Execution: The database supports the `PARALLEL_ENABLE` subclause. You can use this to declare function concurrency attributes, enabling safe concurrent function calls across multiple processes.
*   Package Capacity: The `PACKAGE` capacity is expanded to support nearly 10,000 functions. This meets the needs of complex business encapsulation.
*   System Views: The database is compatible with key Oracle system views, including `V$VERSION`, `V$SESSION`, `V$LOCKED_OBJECT`, `ALL_PART_INDEXES`, `DBA__PART_INDEXES`, and `USER_PART_INDEXES`. These views are essential for maintaining regulatory audit trails and monitoring session states.
*   String and Date Functions: Verify support for `CONCAT` with arbitrary parameters, `TIMESTAMPADD`, and multi-format `TO_TIMESTAMP` conversions. The database also supports the `LISTAGG` function with the optional `WITH GROUP` clause.
*   Heterogeneous Data: The database supports the `ANYDATASET` collection data type. This allows you to store dynamic collections of different data types and extend their member functions and procedures.

If your workload relies on these specific features, KingbaseES V009R002C012 provides the necessary compatibility. You should confirm these features in a test environment before proceeding to data migration.

## Phase 1: Standby Setup with Real-Time Sync

The first phase of a migration strategy involves establishing KingbaseES as a standby system to Oracle. This phase ensures that historical and incremental data are synchronized. This architecture minimizes the risk of data loss during the transition.

Prerequisites:

*   KingbaseES V8 or later installed and configured in Oracle Mode.
*   Network connectivity between Oracle and KingbaseES servers.
*   KingbaseES Data Synchronization Tool (KFS) licensed. Refer to KingbaseES Migration Tool Documentation for specific configuration parameters.

Steps:

1.  Configure KFS Source: Refer to KingbaseES Migration Tool Documentation for specific configuration parameters to initialize the connector on the Oracle side.
2.  Configure KFS Target: Refer to KingbaseES Migration Tool Documentation for specific configuration parameters to initialize the connector on the KingbaseES side. Map the Oracle schema objects to the corresponding KingbaseES objects.
3.  Synchronize Historical Data: Use the KingbaseES Data Transfer Tool (KDTS) to migrate the full historical data from Oracle to KingbaseES. This step ensures that the standby database has a complete baseline before real-time synchronization begins. Verify the data volume and checksums after the transfer.
4.  Activate Real-Time Synchronization: Start the KFS synchronization process. Monitor the lag time between the Oracle primary and KingbaseES standby. The system ensures that new incremental data is applied to KingbaseES in real-time. This maintains data consistency between the two databases.
5.  Validate Consistency: Run data structure comparison and MD5 checksum comparison scripts. Compare the results from the Oracle primary and KingbaseES standby. Any discrepancies must be resolved before proceeding to Phase 2.

During this phase, KingbaseES can also share query business load. You can redirect read-only analytical queries to KingbaseES to reduce the load on the Oracle primary system. This improves overall performance while maintaining data consistency.

## Phase 2: Cutover and Primary Switchover

Once the standby system is fully synchronized and validated, you can proceed to the cutover. In this phase, KingbaseES becomes the primary system. Oracle serves as the standby. This role reversal allows for immediate failover if the new system encounters issues.

Prerequisites:

*   Successful completion of Phase 1.
*   Application connection strings updated to point to KingbaseES.
*   KFS configured for bidirectional or failover-ready synchronization.

Steps:

1.  Pause Oracle Writes: At the scheduled maintenance window, pause write operations on the Oracle primary database. This ensures a consistent state for the final synchronization. Notify all application layers to stop submitting transactions.
2.  Final Synchronization: Allow KFS to apply any remaining incremental changes from Oracle to KingbaseES. Monitor the synchronization queue to ensure it is empty. This step captures all transactions that occurred during the pause.
3.  Verify Final State: Run a final MD5 checksum comparison on critical tables. Verify that the row counts and data hashes match exactly between Oracle and KingbaseES. This step is critical for regulatory compliance and data integrity.
4.  Switch Application Connections: Update the application connection pools to point to the KingbaseES primary instance. Enable write operations on KingbaseES. The multi-syntax compatibility framework ensures that existing PL/SQL code executes without modification.
5.  Configure KFS for Reverse Sync: Reconfigure KFS to synchronize data from KingbaseES back to Oracle. This maintains Oracle as a standby system. If KingbaseES fails, you can switch back to Oracle using this standby link. This ensures business continuity.
6.  Monitor Performance: Monitor the transaction latency and throughput on KingbaseES. The V009R002C013 version achieves full-stack replacement from Oracle with syntax, function, and performance compatibility. Compare the performance metrics with your pre-migration benchmarks.

## Schema and Code Migration with KDMS/KDTS

Automated tools reduce the risk of human error during schema and data migration. KingbaseES provides KDMS for structure migration and KDTS for offline full data migration. These tools streamline the transition from Oracle to KingbaseES.

Prerequisites:

*   KDMS and KDTS installed on the migration server.
*   Source and target database credentials configured.
*   Schema mapping rules defined for complex objects.

Steps:

1.  Analyze Source Schema: Use KDMS to scan the Oracle source schema. The tool identifies tables, indexes, constraints, and PL/SQL objects. It generates a migration report highlighting any objects that require manual intervention.
2.  Map Schema Objects: Review the mapping report. Ensure that Oracle-specific data types are mapped to compatible KingbaseES types. The multi-syntax framework handles most common mappings automatically. Verify that sequence generators and triggers are correctly mapped.
3.  Execute Structure Migration: Run KDMS to create the schema objects in KingbaseES. The tool replicates the table structures, indexes, and constraints. It also migrates the PL/SQL packages, procedures, and functions. The compatibility features described in the prerequisites section ensure that the code executes correctly.
4.  Execute Data Migration: Use KDTS to migrate the full dataset from Oracle to KingbaseES. Configure the tool to handle large data volumes efficiently. Use parallel processing to speed up the transfer. Monitor the transfer rate and error logs.
5.  Validate Migrated Schema: After the migration, verify the schema integrity in KingbaseES. Check that all tables and indexes are created. Ensure that the PL/SQL objects are compiled without errors. Use the compatible system views (e.g., `V$VERSION`) to confirm the environment.

## Verification: MD5 Checksums and System Views

Data integrity is the most critical aspect of financial migration. You must mathematically prove that the data in KingbaseES matches the data in Oracle. This verification process supports regulatory audit trails and ensures that no data is lost or corrupted during the transition.

Prerequisites:

*   Access to both Oracle and KingbaseES databases.
*   Scripts for MD5 checksum calculation.
*   Access to system views for metadata comparison.

Checklist:

*   Row Count Verification: Compare the row counts of all critical tables between Oracle and KingbaseES. Any discrepancy indicates a migration error.
*   MD5 Checksum Comparison: Calculate the MD5 checksum for each row or block of data in critical tables. Compare the checksums between the source and target. The checksums must match exactly. This proves that the data content is identical.
*   System View Compatibility: Query the compatible system views in KingbaseES. Verify that `V$SESSION`, `V$LOCKED_OBJECT`, and `DBA__PART_INDEXES` return the expected metadata. This ensures that the database is correctly emulating the Oracle environment for monitoring tools.
*   PL/SQL Execution Test: Execute a sample of complex PL/SQL procedures in KingbaseES. Verify that the output matches the Oracle execution results. Check for any differences in floating-point calculations or string formatting.
*   Transaction Isolation Check: Test the transaction isolation levels in KingbaseES. Ensure that they behave identically to the Oracle settings. This is crucial for maintaining ACID compliance in high-concurrency environments.
*   Audit Trail Validation: Verify that the audit trails are correctly migrated. Ensure that the timestamps and user actions are preserved. This is essential for financial regulatory compliance.

## Rollback Strategy and Failure Modes

A robust rollback strategy is essential for minimizing downtime. If KingbaseES fails to meet performance targets or data integrity checks fail, you must be able to revert to the Oracle standby system immediately. The two-phase architecture established in Phase 1 and Phase 2 facilitates this rollback.

Prerequisites:

*   Oracle standby system is active and synchronized.
*   Application connection strings can be switched back to Oracle.
*   KFS is configured to sync from KingbaseES to Oracle.

Steps:

1.  Detect Failure: Monitor the KingbaseES primary system for performance degradation or data inconsistency. If the MD5 checksums do not match or the transaction latency exceeds the threshold, trigger the rollback procedure.
2.  Pause KingbaseES Writes: Immediately pause write operations on the KingbaseES primary system. This prevents further divergence from the Oracle standby data.
3.  Synchronize Final Changes: Use KFS to synchronize any changes made in KingbaseES back to Oracle. This ensures that the Oracle standby has the latest data. This step is critical if the rollback is triggered after the cutover.
4.  Switch Application Connections: Update the application connection pools to point back to the Oracle primary system. Enable write operations on Oracle. The application should resume normal operations using the Oracle database.
5.  Investigate Root Cause: Analyze the failure logs in KingbaseES. Identify the root cause of the performance or integrity issue. This could be related to PL/SQL compatibility, index fragmentation, or resource contention.
6.  Fix and Re-evaluate: Address the identified issues in KingbaseES. Re-run the verification checks. If the issues are resolved, you can attempt the cutover again. If the issues are fundamental, you may need to consider a different migration strategy or database version.

The V009R002C013 version introduces user-group-based autonomous access control strategies. This feature optimizes user access to database resources. Ensure that these access controls are correctly configured during the migration to prevent unauthorized access or performance bottlenecks.

## FAQ

### How can we ensure zero data loss during the cutover from Oracle to KingbaseES?

Use KFS for real-time synchronization of historical and incremental data. Perform MD5 checksum comparisons and data structure comparisons before and after the cutover. The two-phase architecture allows Oracle to remain a standby system, ensuring that a consistent copy of the data is always available.

### What are the specific limitations of KingbaseES compared to Oracle for complex stored procedures?

KingbaseES V009R002C012 supports complex PL/SQL features such as `NEW` initialization for nested tables, automatic `%ROWTYPE` matching, `DETERMINISTIC` declarations in package headers, and `PARALLEL_ENABLE` subclauses. The package capacity supports nearly 10,000 functions. Verify these features in your test environment.

### How do we validate data accuracy post-migration for regulatory reporting?

Run MD5 checksum comparisons on critical tables. Verify the row counts. Use compatible system views like `V$SESSION` and `DBA__PART_INDEXES` to validate metadata. Ensure that audit trails are preserved and timestamps are accurate.

### What is the estimated downtime window for a full schema migration in a high-availability environment?

The downtime window is determined by the cutover phase, not the initial schema migration. Schema migration can be performed offline using KDMS and KDTS. The cutover downtime is minimized by using KFS for real-time synchronization. The actual downtime is the time required to pause writes, apply final incremental changes, and switch application connections. This can be measured in seconds to minutes, depending on the final sync lag.

### Does KingbaseES offer native tools for Oracle PL/SQL conversion, or is manual refactoring required?

KingbaseES provides KDMS for structure migration and a multi-syntax compatibility framework. The framework supports deep compatibility with Oracle PL/SQL. In successful banking cases, millions of lines of PL/SQL code were migrated without modifying a single line of application code. Manual refactoring is generally not required if the compatibility features are verified.

## Related reading

- [Oracle Migration for Financial Services: Zero Data Loss](https://www.kingbaseglobal.com/blog/tech-blog/oracle-migration-for-financial-services-zero-data-loss/)
- [Oracle Migration for Energy: TCO, PoC and Disqualifiers](https://www.kingbaseglobal.com/blog/tech-blog/oracle-migration-for-energy-tco-poc-and-disqualifiers/)
- [Oracle Migration for Energy: Balancing Downtime and IoT](https://www.kingbaseglobal.com/blog/tech-blog/oracle-migration-for-energy-balancing-downtime-and-iot/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
