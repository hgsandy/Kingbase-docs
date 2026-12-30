# Lower Cost SQL Server Alternative: T-SQL Migration Guide | Kingbase (金仓数据库)

*Precision tools arranged on a linen surface representing technical migration planning*


Enterprise IT leaders facing unsustainable Microsoft SQL Server licensing costs and rigid vendor lock-in often evaluate a **lower cost sql server alternative** that preserves transactional integrity and T-SQL compatibility. KingbaseES provides a commercially supported, T-SQL compatible database solution that reduces total cost of ownership through predictable licensing and enterprise-grade support. This guide details the technical evaluation of migrating to KingbaseES, covering data type mapping, function migration strategies, and large-scale license management.
## Prerequisites

Before beginning the migration from SQL Server to KingbaseES, ensure the following prerequisites are met:

*   Source Environment: Access to the SQL Server instance with read permissions for schema and data extraction.
*   Target Environment: KingbaseES V9R1C10 installed and configured. This version is selected as it explicitly implements features compatible with SQL Server syntax and functions, supporting almost all SQL Server-specific data types.
*   Licensing: If deploying in a large-scale client-server scenario, ensure KingbaseLAC (Kingbase License Access Control) is configured. This system allows a single installation of licenses on a server to be distributed to multiple clients, simplifying administration.
*   Tools: A database extraction tool capable of dumping SQL Server schema and data into a format compatible with KingbaseES import utilities.

## Mapping SQL Server Data Types to KingbaseES

Heterogeneous database migration involves significant effort in aligning data types between the source and target systems. SQL Server utilizes specific data types such as `NUMBER`, `VARCHAR`, and various date/time formats that must be accurately mapped to the target database to prevent data truncation or conversion errors during migration.

KingbaseES V9R1C10 implements features compatible with SQL Server syntax and functions to reduce this migration workload. Specifically, KingbaseES supports almost all SQL Server-specific data types. This compatibility ensures that schema definitions from SQL Server can be translated with minimal structural refactoring.

For example, when migrating a schema containing SQL Server-specific types, KingbaseES handles the conversion directly. This reduces the need for custom data type definitions in the target environment. The following table illustrates the general approach to data type alignment:

| SQL Server Data Type | KingbaseES Handling | Migration Impact |
| :--- | :--- | :--- |
| `NUMBER` | Native support | No conversion required |
| `VARCHAR` | Native support | No conversion required |
| `DATETIME` | Compatible type mapping | Minimal adjustment |

By supporting these specific types, KingbaseES minimizes the risk of data integrity issues during the initial schema migration phase. This compatibility layer allows database administrators to focus on application logic validation rather than fundamental data structure corrections.

## Handling Unsupported T-SQL Functions

While data types are largely supported, T-SQL stored procedures and functions often contain proprietary logic that may not have direct equivalents in other database engines. This is a primary source of migration risk, as unsupported functions can cause application failures if not properly addressed.

KingbaseES provides migration suggestions for SQL Server functions that are not natively supported. Instead of requiring developers to manually rewrite every unsupported function, the migration tools or documentation provide corresponding migration suggestions. This guidance helps developers identify alternative implementations or necessary code adjustments.

The process for handling unsupported functions involves the following steps:

1.  Identify Unsupported Functions: Run a compatibility check or use migration tools to flag T-SQL functions that lack native equivalents in KingbaseES.
2.  Review Migration Suggestions: Consult the provided migration suggestions for each flagged function. These suggestions outline the recommended syntax or logic adjustments.
3.  Refactor Code: Apply the suggested changes to the stored procedures. This may involve rewriting specific logic blocks or replacing proprietary functions with standard SQL equivalents.
4.  Validate Logic: Test the refactored procedures to ensure they produce the same results as the original SQL Server versions.

This structured approach reduces manual code refactoring effort and ensures that business logic remains intact. By leveraging these suggestions, teams can accelerate the migration timeline and reduce the likelihood of post-migration bugs related to function compatibility.

## Simplifying Large-Scale License Deployment

Enterprise deployments often involve thousands of client connections or distributed application servers. Managing individual license keys for each node can become administratively burdensome and prone to errors. SQL Server’s per-core licensing model, while straightforward, can become costly and complex to manage at scale.

KingbaseLAC (Kingbase License Access Control) is a client-server (C/S) software license management system designed for large-scale client licensing scenarios. It allows a single installation of licenses on a server to be distributed to multiple clients. This architecture simplifies license deployment and administration by centralizing license management.

The KingbaseLAC system consists of two main components:

*   LAC Server: Holds the central license files and manages the distribution of licenses to clients.
*   LAC Client (`lac_agent`): Installed on client machines or application servers. It automatically monitors and maintains license availability, reports license status to the LAC server, and requests new licenses when needed.

This client-server model offers several advantages for enterprise environments:

*   Centralized Management: Administrators can update or renew licenses on the server once, and the changes propagate to all connected clients.
*   Dynamic Allocation: The `lac_agent` monitors usage and requests licenses dynamically, optimizing license utilization.
*   Reduced Administrative Overhead: Eliminates the need to manually install and track individual license keys on every node.

By using KingbaseLAC, organizations can streamline the operational aspects of their database deployment. This is particularly beneficial for large-scale environments where license compliance and availability are critical. The system ensures that database instances can access the necessary licenses without manual intervention, reducing the risk of service interruptions due to license expiration or misconfiguration.

## Executing the Migration: Schema and Data

Migrating from SQL Server to KingbaseES requires a structured approach to ensure data integrity and application functionality. The migration process involves aligning data types, converting SQL language constructs, and validating the client application programming interfaces (APIs).

The following steps outline a minimum viable configuration for a heterogeneous database migration:

1.  Assess Compatibility: Use the V9R1C10 compatibility documentation to identify supported data types and functions. Flag any unsupported elements for manual refactoring.
2.  Export Schema and Data: Use a reliable extraction tool to dump the SQL Server schema and data. Ensure that the dump format is compatible with KingbaseES import utilities.
3.  Convert Schema: Apply the data type mappings discussed earlier. Adjust any T-SQL specific syntax that is not natively supported.
4.  Import Data: Load the converted schema and data into KingbaseES. Monitor for any conversion errors or data truncation issues.
5.  Validate Application Connectivity: Update the application connection strings and drivers to point to the KingbaseES instance. Test basic CRUD operations to ensure compatibility.

## Verification

After the migration steps are complete, perform the following verification checks to ensure data integrity and functional correctness:

*   Row Count Comparison: Compare the total number of rows in key tables between the SQL Server source and the KingbaseES target to ensure no data loss occurred during export/import.
*   Checksum Validation: Calculate checksums for critical data sets in both databases to verify byte-level accuracy.
*   Functional Testing: Execute key business process queries and stored procedures against the KingbaseES instance to confirm that logic produces identical results to the SQL Server baseline.
*   Application Connectivity: Verify that the application can successfully connect to KingbaseES using the updated drivers and connection strings, performing basic Create, Read, Update, and Delete (CRUD) operations.

Any discrepancies identified during verification should be investigated and resolved before proceeding to full production cutover.

## Rollback

If the migration fails verification or critical issues are discovered in the KingbaseES environment, follow these steps to revert to the original SQL Server setup:

1.  Stop Services: Halt all application services connecting to the KingbaseES instance to prevent data corruption or inconsistent reads.
2.  Revert Configuration: Update application connection strings and driver configurations to point back to the original SQL Server instance.
3.  Restore Data: If any data was written to KingbaseES during testing, truncate or drop the affected tables in KingbaseES to maintain a clean state for future attempts. Ensure the SQL Server database remains untouched and backed up.
4.  Restart Services: Restart the application services to reconnect with SQL Server.
5.  Verify Restoration: Perform basic connectivity and data retrieval tests against SQL Server to confirm normal operations have resumed.

## FAQ

### Is KingbaseES a commercial database or open-source?

KingbaseES is a commercial database software product. It is not open-source or source-available. It provides enterprise-grade support and stability comparable to proprietary databases like SQL Server.

### How does KingbaseES handle SQL Server-specific data types?

KingbaseES supports almost all SQL Server-specific data types, such as `NUMBER` and `VARCHAR`. This compatibility reduces the need for extensive schema refactoring during migration.

### What is KingbaseLAC and how does it simplify license management?

KingbaseLAC is a client-server (C/S) software license management system. It allows a single installation of licenses on a server to be distributed to multiple clients. The `lac_agent` client monitors license availability and reports status, simplifying administration for large-scale deployments.

### Does KingbaseES support T-SQL syntax to reduce migration effort?

Yes. KingbaseES implements features compatible with SQL Server syntax and functions. This compatibility is documented in version V9R1C10 and helps reduce the migration workload for existing T-SQL code.

### What happens if a SQL Server function is not supported in KingbaseES?

For SQL Server functions not natively supported, KingbaseES provides corresponding migration suggestions. These suggestions guide developers on how to refactor or replace unsupported functions to ensure application functionality is preserved.

## Related reading

- [Lower Cost SQL Server Alternative: TCO Evaluation Framework](https://www.kingbaseglobal.com/blog/tech-blog/lower-cost-sql-server-alternative-tco-evaluation-framework/)
- [Migrate SQL Server to Linux: Commercial Support & TCO](https://www.kingbaseglobal.com/blog/tech-blog/migrate-sql-server-to-linux-commercial-support-tco/)
- [Migrate SQL Server to Linux: KingbaseES T-SQL Compatibility](https://www.kingbaseglobal.com/blog/tech-blog/migrate-sql-server-to-linux-kingbasees-t-sql-compatibility/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
