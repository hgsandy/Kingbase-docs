# How to Replace SQL Server Database: Migration Steps | Kingbase (金仓数据库)

![Precision tools arranged on a walnut surface, symbolizing the careful step-by-step process of database migration](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/20639224-20a8-4d3f-96fe-b3bfcb59d442.webp)


Heterogeneous database migration from Microsoft SQL Server to an alternative enterprise-grade RDBMS requires a structured strategy to handle complex T-SQL dependencies and minimize downtime. This guide outlines a phased migration approach using KingbaseES, focusing on schema parity, automated T-SQL to native dialect conversion, and rigorous data validation to ensure business continuity.
## Pre-Migration Readiness: Version & Network Constraints

Heterogeneous database migration from Microsoft SQL Server to KingbaseES requires a structured strategy to handle complex T-SQL dependencies and minimize downtime. This guide outlines a phased migration approach using KingbaseES, focusing on schema parity, automated T-SQL to native dialect conversion, and rigorous data validation to ensure business continuity.

Before initiating a heterogeneous database migration, you must verify that the target environment can support the source workload. Heterogeneous migrations involve aligning data types, SQL language syntax, and client application programming interfaces. Failure to align these components often results in runtime failures after cutover.

KingbaseES supports migration from SQL Server versions 2000, 2005, 2008, 2012, 2014, 2016, 2017, and 2019. This broad version support allows enterprises with legacy SQL Server installations to plan migrations without immediate infrastructure upgrades.

Prerequisites Checklist:

*   Source Database: Confirm the SQL Server version is within the supported range (2000–2019).
*   Target Database: Install KingbaseES V9R1C10 or later to ensure compatibility with migration tools.
*   Network Connectivity: Ensure low-latency, high-bandwidth connectivity between the SQL Server and KingbaseES instances. The migration tools dynamically load database access interfaces, which requires stable network handshakes.
*   Permissions: The migration user must have `SELECT` privileges on all source tables and `CREATE`/`INSERT` privileges on the target KingbaseES database.
*   Disk Space: Allocate sufficient temporary storage on the KingbaseES server for the migration workspace, including logs and intermediate data files.

## Mapping Data Types & T-SQL Logic Gaps

The hidden complexity of heterogeneous migration lies in procedural logic and data type mapping. SQL Server uses T-SQL, while KingbaseES is based on PostgreSQL. While KingbaseES implements features compatible with SQL Server syntax and functions internally, manual review is still required for complex logic.

KingbaseES supports almost all SQL Server-specific data types. This high level of compatibility reduces the effort needed for schema transformation. However, differences in date handling, string functions, and stored procedure structures remain the primary sources of migration friction.

Key Compatibility Considerations:

*   Data Types: KingbaseES supports almost all SQL Server-specific data types. Most direct mappings require no manual intervention, but specific type mappings should be verified against official documentation.
*   Syntax Alignment: KingbaseES has implemented a large number of features compatible with SQL Server syntax. This includes support for common T-SQL constructs, reducing the need for full code rewrites.
*   Unsupported Functions: For SQL Server functions not natively supported, KingbaseES provides corresponding migration suggestions. These suggestions guide developers on how to rewrite specific functions using KingbaseES-native equivalents.
*   Stored Procedures: Complex T-SQL stored procedures with heavy use of SQL Server-specific system stored procedures may require manual conversion. The goal is to leverage KingbaseES's compatibility features first, then refactor only the unsupported logic.

## Phase 1: Historical Data Migration with KDTS

For most enterprise migrations, a phased approach is recommended. The first phase involves migrating historical data while the application remains running or is paused. KingbaseES Data Transfer Tool (KDTS) handles this offline migration.

KDTS dynamically loads the database access interfaces of the databases to be migrated. This flexibility allows it to connect to various SQL Server versions and map structures to KingbaseES.

Note: Specific GUI instructions, command-line parameters, and configuration file paths for KDTS are not provided in this guide due to version and tool variations. Users should consult official KingbaseES documentation for executable steps.

Step-by-Step Historical Migration Workflow:

1.  Deploy KDTS on a machine with network access to both the SQL Server and KingbaseES instances.
2.  Create a new migration task in KDTS, selecting SQL Server as the source and KingbaseES as the target.
3.  Configure connection details, including IP, port, username, and password for both source and target.
4.  Select the schemas, tables, and views to migrate. You can select specific tables or use wildcard patterns for bulk selection.
5.  Review the automatic data type mapping. Verify that SQL Server types map correctly to KingbaseES equivalents.
6.  Configure filtering (Optional): If you need to migrate only a subset of data, configure `WHERE` conditions in the table mapping settings. KDTS supports data filtering via `WHERE` clauses for the tables to be migrated.
7.  Execute the migration task. KDTS will perform structure migration (creating tables, indexes, constraints) followed by full data migration.
8.  Monitor progress. The detailed progress is logged in `kdts_plus_*.log` files.

Expected Output:

*   Successful creation of table structures in KingbaseES.
*   Transfer of historical data rows.
*   Generation of a migration result directory.

## Phase 2: Continuous Sync & Cutover with KFS

When application services cannot be halted or the cutover window is extremely short, you must minimize downtime. The recommended workflow is to use KDTS for historical data first, and then use KingbaseES Data Synchronization Tool (KFS) for continuous synchronization.

KFS supports structure migration, full data migration, column name mapping, and data migration filtering. By running KFS in the background, you capture changes (INSERT, UPDATE, DELETE) occurring on the SQL Server during the migration process.

Note: Specific GUI instructions, command-line parameters, and configuration file paths for KFS are not provided in this guide due to version and tool variations. Users should consult official KingbaseES documentation for executable steps.

Step-by-Step Continuous Synchronization Workflow:

1.  After KDTS completes the historical load, start a new synchronization task in KFS.
2.  Configure source and target connections, pointing KFS to the same SQL Server source and KingbaseES target.
3.  Select tables. Ensure the tables selected in KFS match those migrated by KDTS.
4.  Start synchronization. KFS will capture ongoing transactions from SQL Server and apply them to KingbaseES.
5.  Monitor lag. Watch the synchronization latency. The goal is to keep the lag minimal (seconds or milliseconds) until cutover.
6.  Prepare cutover. When the application is ready to switch, pause writes to SQL Server (if possible) or ensure KFS has caught up to the latest transaction.
7.  Execute cutover. Redirect application connections to KingbaseES.
8.  Stop synchronization. Once the application confirms connectivity and functionality on KingbaseES, stop the KFS task.

Verification During Sync:

*   Ensure `kdts_plus_*.log` shows no errors during the initial phase.
*   Monitor KFS logs for replication errors or connection drops.

## Verifying Integrity: Logs & HTML Reports

Migration success is defined by data integrity and application functionality, not just volume transfer. KingbaseES provides detailed verification tools to validate the migration.

After the KDTS task completes, you must inspect the result directory. The tool generates HTML reports and log files that provide a granular view of the migration outcome.

Verification Checklist:

*   Check Result Directory: Navigate to the `result` directory. The structure may vary by version; consult documentation for the exact path.
*   Review Main Report: Open `index.html` to get an overview of the migration task, including success rate and error summary.
*   Inspect Detailed Reports: Open `detail_XXX.html` for specific tables. This report contains detailed information such as table structure, table data counts, and table primary keys.
*   Analyze Logs: Open the `kdts_plus_*.log` file. This log contains information of the entire migration process, including task startup, migration progress, and result summary.
*   Check Script Directories:
    *   SuccessScript: Contains SQL scripts that executed successfully.
    *   FailedScript: Contains SQL scripts that failed to execute. Review these files to identify objects that did not migrate correctly.

Validation Steps:

1.  Compare row counts between SQL Server and KingbaseES for critical tables.
2.  Run sample queries on KingbaseES to verify data content and data types.
3.  Review `FailedScript` files to determine if any objects require manual intervention.

## Handling Failures & Rollback Procedures

Heterogeneous migrations can fail due to syntax errors, data type mismatches, or network interruptions. A robust rollback strategy is essential to protect business operations.

If the migration fails or data integrity is compromised after cutover, you must be able to revert to the original SQL Server state.

Troubleshooting Common Failures:

*   Object Creation Failure: If KDTS fails to create an object (e.g., a stored procedure or index), it saves the creation SQL to the `FailedScript` directory under the folder of this migration task. Review these `.sql` files to understand why the creation failed.
*   Data Type Mismatch: If data conversion errors occur, check the `kdts_plus_*.log` file for specific error messages related to data types.
*   Syntax Errors in Procedures: If stored procedures fail to migrate, you may need to manually rewrite them using KingbaseES-compatible syntax.

Rollback Procedure:

1.  Stop Application: Immediately stop all application services connecting to KingbaseES.
2.  Verify SQL Server: Confirm that the SQL Server database is still intact and accessible. Since the migration was likely a copy, the source data remains unchanged.
3.  Redirect Connections: Reconfigure the application to point back to the SQL Server database.
4.  Validate Application: Ensure the application functions correctly with the SQL Server backend.
5.  Analyze and Fix: Investigate the root cause of the migration failure using the logs and `FailedScript` files. Fix the issues in the KingbaseES environment.
6.  Retry Migration: Once the issues are resolved, you can retry the migration process from the beginning or resume from the failed point, depending on the severity of the failure.

## FAQ

### How do we ensure ACID compliance is maintained during the heterogeneous migration process?

KingbaseES is a commercial enterprise database that supports strict ACID compliance. During migration, ensure that the target KingbaseES instance is configured with appropriate transaction isolation levels. Use KDTS and KFS to maintain transactional consistency. For critical data, validate transaction logs after migration to ensure no data was lost or corrupted during the transfer.

### What is the estimated effort for converting complex T-SQL stored procedures to KingbaseES?

Effort varies based on complexity. KingbaseES implements many features compatible with SQL Server syntax and functions, which reduces the conversion workload. Simple procedures may require little to no modification. Complex procedures using SQL Server-specific system stored procedures or advanced T-SQL features will require manual rewriting. Use the migration suggestions provided by KingbaseES for unsupported functions to guide this process.

### How can we validate data consistency post-migration without significant downtime?

Use KFS for continuous synchronization to keep the KingbaseES database updated with changes from SQL Server. This allows you to validate data consistency on the KingbaseES side while the application is still running on SQL Server. Once KFS has caught up and logs show no errors, you can perform a final validation check before cutover. This minimizes the downtime window to only the final switch-over.

### What are the common failure modes in heterogeneous database migrations involving T-SQL logic?

Common failure modes include syntax incompatibilities in stored procedures, data type mismatches (e.g., date formats), and unsupported functions. KingbaseES provides migration suggestions for unsupported functions, but manual review is still required. Always check the `FailedScript` directory for objects that failed to create and review `kdts_plus_*.log` for detailed error messages.

## Related reading

- [Replace SQL Server Database: TCO and Migration Strategy](https://www.kingbaseglobal.com/blog/tech-blog/replace-sql-server-database-tco-and-migration-strategy/)
- [Microsoft SQL Server Alternatives: TCO and Migration](https://www.kingbaseglobal.com/blog/tech-blog/microsoft-sql-server-alternatives-tco-and-migration/)
- [Understanding SQL Server Alternatives: Workload-Driven](https://www.kingbaseglobal.com/blog/tech-blog/understanding-sql-server-alternatives-workload-driven/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
