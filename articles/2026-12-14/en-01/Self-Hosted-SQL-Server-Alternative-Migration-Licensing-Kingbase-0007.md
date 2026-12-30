# Self-Hosted SQL Server Alternative: Migration, Licensing | Kingbase (金仓数据库)

*Technical tutorial concept showing structured migration steps on a workshop wall*


Migrating from Microsoft SQL Server to a self-hosted SQL Server alternative requires careful planning to manage licensing costs and technical debt. KingbaseES provides a commercial, on-premises solution with strong SQL Server compatibility features. This guide outlines the technical prerequisites, licensing setup, and migration steps for enterprise DBAs evaluating KingbaseES.
## SQL Server Migration Friction Points

Migrating from SQL Server introduces specific architectural and syntax challenges. T-SQL contains proprietary extensions and data types that differ from standard SQL. KingbaseES implements a large number of features compatible with SQL Server syntax and functions. It also supports almost all SQL Server-specific data types.

The primary friction points involve data type mapping, stored procedure adaptation, and client API changes. Developers must align data types and SQL language syntax. Client application programming interfaces also require adjustment.

KingbaseES supports high-concurrency business access. However, application development requires following standardized design principles and coding specifications to unleash kernel capabilities.

## Licensing TCO and KingbaseLAC Setup

Commercial licensing models differ significantly from subscription-based CALs. KingbaseLAC (Kingbase License Access Control) is designed for large-scale client licensing scenarios. It uses a client-server (C/S) architecture.

The LAC Server distributes licenses. The LAC Client (`lac_agent`) monitors and maintains license availability. It reports license status to the LAC server and requests new licenses when needed. The client instructs the database to reload the license as required.

This setup simplifies license deployment and administration. By installing required license files on the LAC server once, licenses distribute to multiple LAC clients. This improves license security and utilization.

KingbaseLAC provides a one-click client installation script. Use `KingbaseLAC-VxxxRxxxCxxxBXXX-linux-clientinstall.sh -k db_path`. The script requires the owner to be the same user who owns the database server directory.

## High-Availability and Data Residency

On-premises deployment ensures data sovereignty. KingbaseES supports high availability through streaming replication clusters. A witness node provides evidence that the primary server is unavailable during a failover situation.

The witness node is a normal KingbaseES instance. It is not part of the streaming replication cluster. Its purpose is to track the primary server's status.

To add a witness node, expand the currently created cluster. Right-click and select 'Add Witness Node' from the menu. Configure SSH settings as required. Complete the node configuration. This setup supports failover scenarios without relying on external cloud services.

## Migration Execution Checklist

Migration requires a phased approach. Align data types and SQL syntax before moving data.

1. Assess Compatibility: Verify SQL Server syntax and function compatibility with your target KingbaseES version. Check data type mapping for specific columns.
2. Prepare Environment: Install KingbaseLAC components. Ensure the `lac_agent` is in the KingbaseES directory. Verify the script owner matches the database server directory owner.
3. Schema Migration: Migrate table structures first. Map SQL Server data types to KingbaseES equivalents.
4. Stored Procedure Adaptation: Rewrite T-SQL stored procedures. KingbaseES supports stored procedure debugging in specific versions (e.g., PV-KES-V9R4C19, PV-KES-V8R6C7B12, PV-KES-V9R3C11, PV-KES-V9R3C18, PV-KES-V9R4C12). Use this feature to validate logic.
5. Data Load: Use `sys_dump` or equivalent tools to transfer data. Ensure data integrity during transfer. Note: `sys_dump` is a KingbaseES tool; verify compatibility with SQL Server data types against official migration documentation.
6. Application Update: Update client APIs. Align application code with KingbaseES standards.

## Verification and Rollback Protocols

Verification ensures data integrity and functional parity. Run comprehensive tests against the migrated database.

1. Data Integrity Checks: Compare row counts and checksums between source and target.
2. Functional Testing: Execute application workflows. Validate stored procedure outputs.
3. Performance Baseline: Measure query performance. Note: Specific benchmark data comparing KingbaseES transaction throughput with SQL Server is not provided in this article. Consult official KingbaseES benchmark reports for performance parity claims.

Rollback procedures are critical. Maintain a backup of the SQL Server database. If critical failures occur, revert to the backup. Ensure application connection strings point to the SQL Server instance during the rollback window.

KingbaseES provides a multi-dimensional identity authentication system. This includes password security controls, Multi-Factor Authentication (MFA), and hardware security integration. Use these features to secure the migrated environment.

## FAQ

### What are the critical failure modes when migrating complex T-SQL stored procedures to a non-Microsoft engine?

Complex T-SQL logic often relies on proprietary functions. These may not have direct equivalents in KingbaseES. Developers must rewrite these procedures. Stored procedure debugging support helps validate the rewritten logic.

### How does the licensing cost of a commercial self-hosted alternative compare to SQL Server CALs over a 5-year period?

SQL Server licensing often involves per-core or per-CAL costs. KingbaseES offers a commercial licensing model. KingbaseLAC simplifies large-scale client licensing. This can reduce administrative overhead and improve license utilization. Total cost of ownership depends on specific deployment size and support requirements.

### What verification steps are required to ensure data integrity after migrating from SQL Server to an alternative RDBMS?

Verify data integrity by comparing row counts, checksums, and key business metrics. Run application-level tests to ensure functional parity. Validate that stored procedures return expected results. Ensure high-availability features like witness nodes are functioning correctly.

### Decision Framework

If strict SQL compatibility, on-premises control, and predictable commercial licensing are the top priorities, evaluate commercial vendors like KingbaseES against open-source alternatives based on migration effort and support SLAs rather than just initial license cost.

## Related reading

- [Understanding Self-Hosted SQL Server Alternatives](https://www.kingbaseglobal.com/blog/tech-blog/understanding-self-hosted-sql-server-alternatives/)
- [Understanding Commercial SQL Server Alternatives](https://www.kingbaseglobal.com/blog/tech-blog/understanding-commercial-sql-server-alternatives/)
- [Enterprise SQL Server Alternative: TCO](https://www.kingbaseglobal.com/blog/tech-blog/enterprise-sql-server-alternative-tco/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
