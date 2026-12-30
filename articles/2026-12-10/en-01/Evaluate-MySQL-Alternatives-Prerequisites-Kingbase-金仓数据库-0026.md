# Evaluate MySQL Alternatives: Prerequisites | Kingbase (金仓数据库)

![Precision tools arranged on a clean surface representing technical evaluation and migration readiness](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/85dbb90d-2353-48cd-8eab-a23f09630e17.webp)


Selecting the **best mysql alternative** requires moving beyond feature parity to evaluate migration readiness. This tutorial outlines the technical prerequisites for transitioning from open-source MySQL to KingbaseES, focusing on syntax alignment, license management, and high-availability validation for enterprise architects.
## Prerequisites: Syntax and Data Type Alignment

Selecting the **best mysql alternative** requires moving beyond feature parity to evaluate migration readiness. This tutorial outlines the technical prerequisites for transitioning from MySQL to KingbaseES, focusing on syntax alignment, license management, and high-availability validation for enterprise architects.

Disclaimer: Specific Service Level Agreement (SLA) definitions, response times, and licensing cost structures for KingbaseES are vendor-specific. No standard international SLA tiers or cost data are provided in this documentation. These details must be obtained directly from Kingbase (Beijing) Technology Co., Ltd.

Migrating from MySQL to a commercial alternative involves aligning SQL dialects, stored procedures, and client APIs. KingbaseES V009R003C018 (V9) targets transparent upper-layer application migration by providing native support or conversion support for MySQL syntax and functionality. This compatibility has evolved from functional compatibility to high-performance and comprehensive ecological compatibility. Migration with low cost and low risk is realized **based on kernel compatibility and initialization parameter control**; these conditions do not constitute absolute guarantees for all scenarios.

To reduce migration workload, KingbaseES implements MySQL compatibility features that provide native support for syntax or functionality. During migration, MySQL programs can run in the KingbaseES environment with little or even no modification for supported features. Unsupported features may require alternatives or code refactoring.

The following table details the scope of MySQL data type compatibility in KingbaseES V9. This alignment minimizes application code changes by supporting native types or conversion mechanisms for standard MySQL categories.

| MySQL Data Type Category | KingbaseES Support Mechanism | Notes |
| :--- | :--- | :--- |
| Numeric (Integer, Floating-point, Fixed-point) | Native Support | Direct mapping for standard numeric operations. |
| Text (CHAR, VARCHAR, TINYTEXT, MEDIUMTEXT, LONGTEXT) | Native Support | Compatible with standard string operations. |
| Bit | Native Support | Supports bit-level data storage and retrieval. |
| Date/Time (YEAR, TIME, DATE, DATETIME, TIMESTAMP) | Native Support | Aligns with standard temporal functions. |
| ENUM and SET | Native Support | Presets and set-based operations are supported. |
| Binary (BINARY, VARBINARY, BLOB) | Native Support | Handles binary large objects and fixed-length data. |
| Spatial (GEOMETRY, POINT, LINESTRING, POLYGON) | Native Support | Supports spatial data types and functions. |
| JSON (Objects, Arrays) | Native Support | Compatible with JSON manipulation functions. |

KingbaseES supports all MySQL operators and data type conversion functions. For example, `CASE` expression clauses demonstrate true seamless migration capability at the syntax level, handling implicit type conversions with flexibility consistent with native MySQL behavior. This was verified in real environment tests covering five major syntax categories.

## Deployment: Enterprise License Management

Commercial databases require predictable licensing models to manage Total Cost of Ownership (TCO). KingbaseLAC is a client-server (C/S) license management system designed for large-scale client licensing. It allows a single license installation on a server to be distributed to multiple clients, simplifying license deployment and administration.

KingbaseLAC consists of a LAC Server for license distribution and a LAC Client (`lac_agent`) for local license monitoring and status reporting. The `lac_agent` automatically monitors and maintains license availability. Once configured, it reports license status to the LAC server, requests new licenses when needed, and instructs the database to reload the license as required.

Deploying KingbaseLAC requires installing the LAC server and client within the KingbaseES directory. The client installation can be performed via a one-click script with specific options for path and force installation.

Follow these steps to install the KingbaseLAC client:

1.  **Navigate to the Installation Directory**: Locate the KingbaseES installation directory on the target server.
2.  **Execute the Client Installation Script**: Run the provided shell script with the `-k` option to specify the KingbaseES home path.
    ```bash
    ./KingbaseLAC-VxxxRxxxCxxxBXXX-linux-clientinstall.sh -k <db_path>
    ```
    **Note:** The version string `VxxxRxxxCxxxBXXX` is a placeholder. You must verify the exact version string from your vendor documentation or installation media before execution. Replace `<db_path>` with the actual path to your KingbaseES installation.
3.  **Force Installation (Optional)**: If you need to overwrite existing configurations, use the `-f` or `--force` option.
    ```bash
    ./KingbaseLAC-VxxxRxxxCxxxBXXX-linux-clientinstall.sh -k <db_path> -f
    ```
4.  **Verify Installation**: Ensure the `lac_agent` process is running and communicating with the LAC Server.

This setup ensures that licenses are distributed efficiently across multiple client nodes, addressing the constraint of licensing model preference in large-scale enterprise environments.

## Verification: High-Availability and Failover

Enterprise workloads require high availability. KingbaseES Witness Nodes are normal instances used to provide evidence of primary server unavailability during failover scenarios. They are distinct from streaming replication cluster members.

A witness node is not part of the streaming replication cluster. Its purpose is to provide evidence that the primary server itself is unavailable if a failover situation occurs. This architectural choice ensures that failover decisions are based on clear evidence of primary failure rather than network partitions alone. Note that this is one method for providing failover evidence and does not preclude other high-availability solutions.

When validating high-availability configurations, architects should verify the following:

*   **Witness Node Status**: Confirm that the witness node is running as a normal KingbaseES instance.
*   **Failover Trigger**: Test the failover process by simulating primary server unavailability.
*   **Evidence Collection**: Ensure the witness node correctly records and reports the primary server's unavailability.
*   **Cluster Integrity**: Verify that the remaining streaming replication members are unaffected by the witness node's role.

This verification step is critical for mission-critical workloads where downtime must be minimized. The witness node's role as an independent evidence provider adds a layer of reliability to the failover process.

## Troubleshooting: Compatibility Gaps and Migration Risks

Migration complexity often arises from unsupported syntax or data type mismatches. KingbaseES V9 covers five major categories of syntax features with behavior consistent with native MySQL. However, unsupported features may require alternatives or code refactoring.

Common failure modes during migration include:

*   **Stored Procedure Logic**: Complex stored procedures with MySQL-specific functions may require refactoring if native support is not available.
*   **Data Type Conversion**: While KingbaseES supports most MySQL data types, edge cases in JSON or spatial data may require manual conversion or application-level handling.
*   **Client API Compatibility**: Ensure that the application's database driver is compatible with KingbaseES. KingbaseES provides compatibility views and functions to bridge gaps, but driver-specific issues may arise.

To mitigate these risks, perform a thorough compatibility assessment before migration. Use the KingbaseES compatibility documentation to identify unsupported features in your MySQL schema. Refactor application code to use standard SQL or KingbaseES-supported functions where necessary.

## Rollback: PoC Failure and Recovery

If a Proof of Concept (PoC) reveals critical compatibility issues or performance regressions, a rollback strategy is essential. Rollback involves reverting application connection strings, restoring original data, and deactivating the new database environment.

Follow these steps to execute a rollback:

1.  **Stop Application Traffic**: Redirect application traffic back to the original MySQL database.
2.  **Verify Data Integrity**: Ensure that no data was lost or corrupted during the PoC. Compare checksums or row counts between the original and new databases.
3.  **Revert Connection Strings**: Update application configuration files to point back to the MySQL database.
4.  **Deactivate KingbaseES**: Stop the KingbaseES service and deactivate the KingbaseLAC license if necessary.
5.  **Document Findings**: Record the specific compatibility issues or performance bottlenecks encountered during the PoC.

This structured approach ensures that the organization can recover from a failed migration without disrupting business operations.

## FAQ

### Which commercial database provides the best balance of MySQL compatibility, support SLAs, and licensing flexibility for mission-critical workloads?

KingbaseES offers high compatibility with MySQL syntax and data types, along with a flexible licensing model via KingbaseLAC. Support SLAs depend on the commercial support contract, which should be negotiated based on specific enterprise requirements.

### What are the specific technical prerequisites and version constraints for migrating from MySQL to a commercial alternative?

Prerequisites include aligning SQL dialects, data types, and client APIs. KingbaseES V009R003C018 (V9) provides native support or conversion support for most MySQL data types and syntax. Unsupported features may require code refactoring.

### How can we validate data integrity and performance after migrating from MySQL to a new enterprise database?

Validate data integrity by comparing checksums, row counts, and query results between the source and target databases. Performance validation should include benchmarking transactional throughput and high-availability failover times against baseline MySQL metrics.

### What are the rollback procedures for failed MySQL database migration?

Rollback involves stopping application traffic, reverting connection strings to the original MySQL database, verifying data integrity, and deactivating the new database environment. Documenting the failure reasons is critical for future migration attempts.

### What are the limitations and failure modes of MySQL compatibility layers?

Limitations include unsupported syntax or data types that may require conversion or alternatives. Failure modes often involve complex stored procedures or edge cases in JSON/spatial data that do not map directly to the target database.

## Related reading

- [Evaluate MySQL Alternatives: TCO](https://www.kingbaseglobal.com/blog/tech-blog/evaluate-mysql-alternatives-tco/)
- [Diagnose MySQL Risks: 3 Tests for Enterprise Alternatives](https://www.kingbaseglobal.com/blog/tech-blog/diagnose-mysql-risks-3-tests-for-enterprise-alternatives/)
- [MySQL Alternative: TCO, Support and Migration Criteria](https://www.kingbaseglobal.com/blog/tech-blog/mysql-alternative-tco-support-and-migration-criteria/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
