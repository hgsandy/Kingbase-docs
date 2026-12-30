# How to Replace MySQL: Compatibility, Licensing and Migration | Kingbase (金仓数据库)

*Technical tools arranged on a clean surface representing the precision required for database migration*


Enterprise database architects face escalating licensing costs and vendor lock-in risks with legacy MySQL deployments, while struggling to maintain application compatibility during commercial migration. This guide provides a structured evaluation framework for a mysql database replacement, focusing on SQL syntax alignment, procedural logic verification, and native compatibility features to minimize migration friction and risk.
## Prerequisites

Before beginning the migration from MySQL to KingbaseES, ensure the following prerequisites are met:

*   Target Software: KingbaseES V9R1C10 (or later compatible version).
*   Access: Administrative access to the KingbaseES instance to modify initialization parameters.
*   Source Environment: A stable MySQL environment with a complete backup of schemas, data, and stored procedures.
*   Compatibility Mode: Knowledge of the specific MySQL compatibility mode supported by KingbaseES.

## Executable Steps: Enabling MySQL Compatibility Mode

KingbaseES achieves MySQL compatibility through initialization parameter control based on kernel compatibility. To enable this mode, you must configure the initialization parameters on the KingbaseES server.

1.  Locate Configuration File: Identify the `sys_hba.conf` and `kingbase.conf` (or equivalent initialization parameter file) in the KingbaseES data directory.
2.  Set Compatibility Parameter: Add or modify the initialization parameter to enable MySQL compatibility. The specific parameter controls the SQL dialect and function behavior.
    *   *Note:* The exact parameter name (e.g., `compatibility_mode` or similar kernel-level setting) must be verified against the KingbaseES V9R1C10 documentation.
3.  Reload Configuration: Apply the changes without restarting the database service if supported, or restart the service.
    ```sql
    -- Example command to reload configuration (verify exact function name in docs)
    SELECT sys_reload_conf();
    ```
4.  Verify Mode: Confirm the database is operating in the intended compatibility mode.
    ```sql
    -- Check current compatibility settings
    SHOW compatibility_mode;
    ```

## Verification: Validating Syntax and Functionality

After enabling the compatibility mode, you must verify that common SQL syntax, data types, and functions behave as expected. KingbaseES supports common functions of MySQL and is compatible with SQL syntax and the syntax foundation of PL/SQL procedural language.

1.  SQL Syntax Test: Execute standard SQL queries that utilize MySQL-specific syntax.
    ```sql
    -- Test common functions like IFNULL or GROUP_CONCAT if supported
    SELECT IFNULL(NULL, 'default_value') AS test_ifnull;
    ```
2.  Data Type Mapping: Verify that data types such as `DATETIME` and `TINYINT` preserve precision and range.
    ```sql
    -- Create a test table with MySQL-compatible types
    CREATE TABLE test_types (
        id INT PRIMARY KEY,
        dt DATETIME,
        val TINYINT
    );
    INSERT INTO test_types VALUES (1, '2023-10-01 12:00:00', 1);
    SELECT * FROM test_types;
    ```
3.  Procedural Logic Test: Test stored procedures and triggers. Since KingbaseES supports the syntax foundation of PL/SQL, complex procedural logic should execute correctly, but edge cases must be tested.
    ```sql
    -- Example: Create a simple procedure to test procedural execution
    CREATE OR REPLACE PROCEDURE test_proc()
    LANGUAGE plsql
    AS $$
    BEGIN
        -- Procedural logic here
        NULL;
    END;
    $$;
    CALL test_proc();
    ```

## Rollback Procedures

If critical compatibility issues arise post-migration, you must be able to revert to the legacy system. Specific rollback commands depend on your infrastructure and backup strategies.

1.  Stop Application Traffic: Halt all write operations to the new KingbaseES instance.
2.  Revert Connections: Update application connection strings and drivers to point back to the legacy MySQL system.
3.  Restore Data: If data was migrated, restore the legacy MySQL database from the pre-migration backup.
4.  Revert Configuration: If KingbaseES configuration changes were made to the shared environment, revert the initialization parameters or restart the service to the previous state.

## Migration Workload and Risk Assessment

Heterogeneous database migration workloads are heavy due to the need for extensive alignment of syntax, functions, data types, SQL language, PL/SQL language, and client application programming interfaces. While KingbaseES provides native support for MySQL syntax or functionality to reduce migration workload, the effort is significant.

*   Supported Features: For supported MySQL features, programs can run in the KingbaseES environment with little or even no modification.
*   Unsupported Features: For MySQL features not provided with native support, KingbaseES offers corresponding solutions. However, these may require custom implementation or application-level workarounds.
*   Risk Management: Migration is not guaranteed to be smooth with low cost and low difficulty for all workloads. It requires careful planning, extensive testing, and verification of procedural logic.

## Case Context

Enterprise migrations have demonstrated the capability to handle significant data loads. For example, a migration from 5x X86 Oracle 2-node ADG clusters to 7x X86 BCLinux KES 2-node clusters involved data volumes increasing from 100TB+ to 150TB+. This highlights the need for robust tools and processes, but each migration must be tailored to specific workload characteristics.

## FAQ

### How can we verify SQL compatibility (syntax, data types, PL/SQL) before committing to a database replacement?

Enable the target database's compatibility mode (e.g., MySQL mode) and run a representative subset of SQL queries and procedural logic tests. Verify that data types map correctly and that stored procedures execute without errors.

### What are the common failure modes in large-scale MySQL migrations and how to avoid them?

Common failure modes include character set mismatches, unsupported stored procedure logic, and client API incompatibilities. Avoid these by conducting a thorough dependency audit, leveraging native compatibility features, and performing comprehensive integration testing before full cutover.

### Does the alternative database support our specific MySQL version features and extensions?

Verify this by checking the vendor's documentation for supported MySQL versions and features. KingbaseES supports common SQL syntax, data types, and PL/SQL procedural language syntax foundations in MySQL mode, but specific extensions may require custom solutions.

### What is the estimated downtime and rollback strategy for a production database replacement?

Downtime depends on the data volume and migration tool efficiency. Define a rollback strategy that includes regular backups of the legacy system and clear procedures to revert application connections and data if critical issues arise post-migration. Specific rollback commands are not documented; plan this based on your infrastructure.

## Related reading

- [MySQL Database Replacement: Proving TCO and Risk Transfer](https://www.kingbaseglobal.com/blog/tech-blog/mysql-database-replacement-proving-tco-and-risk-transfer/)
- [Mitigate MySQL Licensing Risks With Commercial Alternatives](https://www.kingbaseglobal.com/blog/tech-blog/mitigate-mysql-licensing-risks-with-commercial-alternatives/)
- [Evaluate MySQL Alternatives: TCO, Benchmarks](https://www.kingbaseglobal.com/blog/tech-blog/evaluate-mysql-alternatives-tco-benchmarks/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
