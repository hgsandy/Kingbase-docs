# Migrate SQL Server to KingbaseES: T-SQL Conversion | Kingbase (金仓数据库)

*Precision tools arranged on a linen surface for a technical database migration tutorial*

## Pre-Migration T-SQL Compatibility Audit

Migrating from Microsoft SQL Server to KingbaseES requires a structured refactoring of T-SQL logic and schema definitions. This guide details the technical feasibility, data type mapping, and validation steps for enterprise architects replacing SQL Server while ensuring ACID compliance and minimizing cutover risks.

Legacy SQL Server systems often rely on proprietary syntax that lacks direct equivalents in KingbaseES. Assuming feature parity leads to runtime failures during the cutover. The first step is a static analysis of the source code to identify constructs that require manual refactoring.

KingbaseES is a commercial relational database that supports PL/pgSQL. It does not provide a direct, drop-in replacement for all T-SQL syntax. Specific constructs such as `TOP`, `GETDATE()`, and SQL Server-specific system stored procedures must be rewritten.

Identify the following friction points in your current workload:

*   Row Limiting: SQL Server uses `TOP n`. KingbaseES uses `LIMIT n` or `FETCH FIRST n ROWS ONLY`.
*   Date Functions: SQL Server uses `GETDATE()`. KingbaseES uses `CURRENT_TIMESTAMP` or `NOW()`.
*   String Concatenation: SQL Server uses `+`. KingbaseES uses `||`.
*   System Procedures: SQL Server system procedures (e.g., `sp_help`) must be replaced with KingbaseES catalog queries or information schema views.

Do not assume that KingbaseES provides official migration tools for automatic T-SQL conversion. Manual refactoring is the required path. Specific syntax mappings must be verified in official documentation.

Perform a code scan using static analysis tools or regex patterns to flag these constructs. Create a mapping document that pairs each T-SQL pattern with its KingbaseES PL/pgSQL equivalent. This audit defines the scope of the refactoring effort.

## Schema Refactoring and Data Type Mapping

Data type mismatches cause silent data truncation or precision loss. SQL Server and KingbaseES use different internal representations for dates, identifiers, and binary data.

Map the following critical types before exporting data:

| SQL Server Type | KingbaseES Equivalent | Notes |
| :--- | :--- | :--- |
| `DATETIME2` | `TIMESTAMP` | Check precision requirements. |
| `UNIQUEIDENTIFIER` | `UUID` | Verify native support or application-level conversion. |
| `NVARCHAR` | `VARCHAR` or `TEXT` | Ensure character set compatibility. |
| `BIT` | `BOOLEAN` | Logic inversion may be required. |
| `DATETIME` | `TIMESTAMP` | Timezone handling differs. |

KingbaseES supports Oracle-specific data types to reduce migration workload for Oracle workloads. However, SQL Server types require explicit mapping. There is no automatic conversion for `UNIQUEIDENTIFIER` to `UUID` without application code changes or trigger-based generation.

Verify the character set configuration. SQL Server often uses `UTF-16` or `UTF-8` depending on collation. KingbaseES defaults to `UTF8`. Ensure the client connection parameters match the database encoding to prevent mojibake (garbled text) in legacy applications.

## T-SQL to PL/pgSQL Procedure Conversion

Stored procedures contain the core business logic. Converting T-SQL to PL/pgSQL requires understanding the procedural differences, particularly in cursor handling and exception management.

KingbaseES PL/pgSQL is similar to Oracle PL/SQL but differs from T-SQL. The conversion process follows these steps:

1.  Declare Variables: T-SQL uses `DECLARE @var`. PL/pgSQL uses `DECLARE var TYPE;`.
2.  Set Values: T-SQL uses `SET @var = ...`. PL/pgSQL uses `var := ...;`.
3.  Control Flow: T-SQL uses `IF...ELSE`. PL/pgSQL uses `IF...THEN...ELSE`.
4.  Cursors: T-SQL cursors are often implicit or simple. PL/pgSQL cursors require explicit declaration and opening.

Refactor the stored procedures in a staging environment. Do not attempt to convert them directly in production.

Example of T-SQL vs. PL/pgSQL:

T-SQL:
```sql
DECLARE @Total INT;
SET @Total = (SELECT COUNT(*) FROM Orders);
IF @Total > 100
    PRINT 'High volume';
```

PL/pgSQL:
```sql
DECLARE
    total_count INT;
BEGIN
    SELECT COUNT(*) INTO total_count FROM Orders;
    IF total_count > 100 THEN
        RAISE NOTICE 'High volume';
    END IF;
END;
```

Validate the logic by comparing the output of the T-SQL procedure with the PL/pgSQL equivalent using test data. Pay special attention to error handling. T-SQL uses `TRY...CATCH`. PL/pgSQL uses `EXCEPTION WHEN... THEN`.

## Transaction Isolation and ACID Validation

SQL Server defaults to `READ COMMITTED`. KingbaseES also supports `READ COMMITTED`, but enterprise workloads often require stricter isolation to prevent phantom reads or non-repeatable reads.

KingbaseES supports `SERIALIZABLE` and `REPEATABLE READ` isolation levels. These levels provide stronger guarantees than the SQL standard.

*   Serializable: Transactions execute one after another. This avoids dirty reads, non-repeatable reads, and phantom reads. It offers the highest isolation but the lowest performance.
*   Repeatable Read: Sees only data committed before the transaction started. It prevents dirty reads, non-repeatable reads, and phantom reads, except for serialization anomalies.

Align your application's transaction isolation level with the business requirements. If the application assumes `READ COMMITTED SNAPSHOT` (RCSI) behavior, verify that KingbaseES handles concurrent updates similarly. RCSI is not a direct feature in KingbaseES; it relies on MVCC (Multi-Version Concurrency Control) semantics.

Test the transaction logic under `SERIALIZABLE` isolation in a staging environment. This ensures that the business logic does not regress due to phantom reads introduced by the new database engine.

## Data Consistency Verification Protocol

Data consistency is the primary validation metric. Use a multi-step verification process to prove that the migrated data matches the source.

1.  Row Counts: Compare the total row count of each table in SQL Server and KingbaseES.
2.  Checksums: Calculate checksums for critical data. Note that SQL Server `CHECKSUM` or `BINARY_CHECKSUM` functions are not directly supported in KingbaseES for identical validation; use standard hashing functions like `MD5` or `SHA256` available in KingbaseES.
3.  Random Sampling: Select random rows from both databases and compare field-by-field.
4.  JSON Validation: If the schema contains JSON data, use KingbaseES JSON extraction to validate structure.

KingbaseES supports JSON path expressions with wildcards and ranges. Use this for validating JSONB columns.

Example JSON extraction in KingbaseES:
```sql
SELECT JSON_EXTRACT('{"a": 1, "b": 2, "c": [3, 4, 5]}', '$.*');
SELECT JSON_EXTRACT('[1, 2, 3, 4, 5]', '$[1 to 3]');
```

If discrepancies are found, analyze the data type mapping. Common issues include precision loss in `DECIMAL` types or timezone shifts in `TIMESTAMP` fields. Resolve these issues before proceeding to cutover.

## Cutover Failure Modes and Rollback

Cutover is the highest-risk phase. Plan for failure modes such as data sync lag, connection pool exhaustion, and application connectivity errors.

Failure Mode 1: Data Sync Lag
If using a dual-write or CDC (Change Data Capture) strategy, lag can cause stale reads. Mitigation: Implement a read-replica check in the application code. If the lag exceeds a threshold, route traffic back to the source database.

Failure Mode 2: Connection Pool Exhaustion
KingbaseES may handle connections differently than SQL Server. Ensure the connection pool size in the application is adjusted to match KingbaseES `max_connections` and `superuser_reserved` settings.

Rollback Strategy
Maintain a snapshot of the SQL Server database at the cutover start time. If the cutover fails, restore this snapshot. For KingbaseES, ensure that backup initialization is complete if required for recovery procedures. Backup initialization must be performed by executing the `init` operation on the REPO node.

```bash
sys_backup.sh init
```

KingbaseES provides a client reuse mechanism to clear residual data from memory and disk. This covers static files, memory buffers, temporary files, and shared memory. Use this mechanism to prevent theft via memory dumps or disk imaging during the rollback process.

## High Availability and Connectivity Setup

Enterprise workloads require high availability (HA). KingbaseES supports HA configurations, but the specific topology (e.g., synchronous replication) must be designed based on the RPO (Recovery Point Objective) and RTO (Recovery Time Objective).

Configure secure connectivity. KingbaseES supports SSL certificate verification via `sslrootcert` and `sslcrl` parameters.

For backward compatibility, if a root CA file exists, `sslmode=require` acts the same as `verify-ca`. Ensure that the application connection strings include the correct SSL parameters.

```properties
sslrootcert=/path/to/root.crt
sslcrl=/path/to/crl.pem
```

Test the failover mechanism in a staging environment. Verify that the application can reconnect to the new primary node within the expected RTO.

## FAQ

### How to verify T-SQL syntax compatibility before full migration?

Perform a static code analysis to identify unsupported constructs like `TOP`, `GETDATE()`, and system stored procedures. Create a mapping document for manual refactoring.

### What are the specific version constraints for SQL Server and KingbaseES interoperability?

Evidence does not specify exact version constraints for SQL Server 2019/2022 interoperability. Consult vendor documentation for version-specific compatibility matrices.

### How to validate data consistency after schema conversion?

Use row counts, checksums, and random sampling. Validate JSONB columns using KingbaseES JSON path expressions.

### What are the failure modes during cutover and how to mitigate them?

Common modes include data sync lag and connection pool exhaustion. Mitigate by implementing read-replica checks and adjusting connection pool sizes.

### What are the local regulatory requirements for data residency?

Check local regulatory requirements for data residency and compliance.

## Related reading

- [SQL Server Alternatives: TCO and Migration Trade-offs](https://www.kingbaseglobal.com/blog/tech-blog/sql-server-alternatives-tco-and-migration-trade-offs/)
- [SQL Server Replacement: T-SQL and TCO Trade-offs](https://www.kingbaseglobal.com/blog/tech-blog/sql-server-replacement-t-sql-and-tco-trade-offs/)
- [Diagnose SQL Server Replacement Risks](https://www.kingbaseglobal.com/blog/tech-blog/diagnose-sql-server-replacement-risks/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
