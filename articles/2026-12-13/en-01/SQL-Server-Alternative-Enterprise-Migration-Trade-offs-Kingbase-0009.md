# SQL Server Alternative: Enterprise Migration Trade-offs | Kingbase (金仓数据库)

*Precision tools arranged on a workbench representing technical migration trade-offs*


Enterprise architects in Malaysia are seeking an **alternative to Microsoft SQL Server** to mitigate escalating licensing costs and vendor lock-in risks. This guide evaluates KingbaseES as a commercial enterprise database option, focusing on adaptive pricing, T-SQL compatibility, and high availability configurations to support informed migration decisions.
## Prerequisites

Before beginning the migration from Microsoft SQL Server to KingbaseES, ensure the following environment and version constraints are met. This tutorial assumes a migration to KingbaseES V9R1C10 or later, which provides the specific compatibility features detailed in the evidence.

-   **Target Database**: KingbaseES V9R1C10 (or compatible commercial version).
-   **Source Database**: Microsoft SQL Server (any version, subject to T-SQL compatibility limits).
-   **Operating System**: Linux (for KingbaseLAC client deployment).
-   **User Permissions**: The user executing installation scripts must own the KingbaseES server directory.
-   **Licensing Infrastructure**: For large-scale deployments, a KingbaseLAC Server must be deployed and accessible.

## Step-by-Step Migration and Configuration Guide

This section outlines the technical steps for configuring High Availability (HA) with witness nodes and deploying the KingbaseLAC license management system.

### 1. Configure High Availability with Witness Nodes

KingbaseES supports witness nodes to facilitate failover decisions in clustering scenarios. A witness node is a normal KingbaseES instance that is not part of the streaming replication cluster itself but provides evidence of primary server unavailability.

1.  **Deploy Primary and Standby Instances**: Install KingbaseES on the primary and standby servers. Configure streaming replication between them.
2.  **Deploy Witness Node**: Install a third KingbaseES instance on a separate host. This instance acts as the witness.
3.  **Configure Cluster Voting**: Configure the cluster to include the primary, standby, and witness nodes. The witness node monitors the health of the primary server.
4.  **Enable Failover Logic**: Ensure the cluster configuration is set to use the witness node's status to break ties during failover scenarios, ensuring a clear path to recovery if the primary becomes unavailable.

### 2. Deploy KingbaseLAC License Management

For environments requiring centralized license management, deploy the KingbaseLAC system. This consists of an LAC Server for distribution and LAC Clients (`lac_agent`) for local maintenance.

1.  **Prepare the Client Environment**:
    -   Identify the KingbaseES installation directory (`db_path`).
    -   Ensure the script owner is the same user who owns the database Server directory.
2.  **Locate the Installation Script**:
    -   Find the one-click client installation script, typically named `KingbaseLAC-VxxxRxxxCxxxBXXX-linux-clientinstall.sh`.
3.  **Execute Installation**:
    -   Run the script with the `-k` parameter followed by the database path.
    ```bash
    ./KingbaseLAC-VxxxRxxxCxxxBXXX-linux-clientinstall.sh -k db_path
    ```
4.  **Verify Agent Status**:
    -   Confirm that the `lac_agent` process is running in the KingbaseES directory.
    -   Verify that the client is communicating with the LAC Server and reporting license availability.

## Validation and Compatibility Assessment

Validate the migration by checking T-SQL compatibility and system functionality. KingbaseES supports basic SQL syntax, data types (basic, complex, special), operators, functions, system variables, and procedural SQL. It also supports special clauses such as `TOP`, multi-table joint DML, and `COMPUTE`.

### 1. T-SQL Compatibility Check

Use the following vendor-neutral procedure to assess compatibility risks, as specific T-SQL dialect matrices are not provided in the evidence.

1.  **Audit Stored Procedures**: Review existing T-SQL stored procedures for unsupported features.
    -   *Note*: Features such as SSIS/SSRS integration, memory-level local temporary tables, implicit table IDs, reference partitioning, and incremental refresh for materialized views are not supported.
2.  **Run Compatibility Queries**: Execute critical queries against the KingbaseES instance.
3.  **Check System Views**: Verify that system variables and functions behave as expected. Note that KingbaseES uses `sys_*` prefixed names for its tools and configuration files (e.g., `sys_dump`, `sys_hba.conf`, `sys_reload_conf()`, `sys_stat_statements`). Do not mix `sys_*` and `pg_*` forms for the same object.

### 2. License and HA Validation

1.  **License Verification**:
    -   Check the `lac_agent` logs for successful license acquisition from the LAC Server.
    -   Confirm that the license status is "Available" and not expired or blocked.
2.  **HA Failover Test**:
    -   Simulate a primary server failure.
    -   Verify that the witness node detects the unavailability.
    -   Confirm that the standby server is promoted and the application reconnects successfully.

## Troubleshooting

Address common issues during migration and configuration.

### T-SQL Compatibility Errors

-   **Issue**: Stored procedures fail due to unsupported procedural logic or syntax.
-   **Resolution**: Refactor unsupported T-SQL features (e.g., specific procedural extensions) to standard SQL or KingbaseES-compatible procedural language. Remove dependencies on unsupported features like SSIS/SSRS integration or memory-level local temporary tables.
-   **Issue**: Data type mismatches for complex or special types.
-   **Resolution**: Map SQL Server complex/special data types to their KingbaseES equivalents. Verify that the `sys_*` system views reflect the correct data types.

### KingbaseLAC Deployment Issues

-   **Issue**: `lac_agent` fails to start or report license status.
-   **Resolution**:
    -   Verify that the script owner matches the database server directory owner.
    -   Check network connectivity between the LAC Client and LAC Server.
    -   Ensure the `db_path` parameter in the installation script is correct and accessible.

### HA Failover Issues

-   **Issue**: Failover does not occur when the primary server is unavailable.
-   **Resolution**:
    -   Verify that the witness node is running and reachable by the cluster manager.
    -   Check cluster logs for errors in voting or tie-breaking logic.
    -   Ensure streaming replication is healthy before initiating the failover test.

## Rollback Procedures

If migration validation fails or critical issues are discovered, follow these steps to revert to the original SQL Server environment.

1.  **Stop KingbaseES Services**: Shut down the KingbaseES instances and the KingbaseLAC client agents.
2.  **Restore SQL Server**:
    -   Restore the SQL Server database from the pre-migration backup.
    -   Verify data integrity and consistency.
3.  **Revert Application Configuration**:
    -   Update application connection strings to point back to the SQL Server instance.
    -   Restart application services.
4.  **Validate SQL Server Functionality**:
    -   Run critical queries and stored procedures against the restored SQL Server.
    -   Confirm that all business logic executes correctly.
5.  **Document Findings**: Record the specific compatibility or performance issues encountered to inform future migration attempts.

## FAQ

### How do I install and configure the KingbaseLAC license management client?

Run the one-click client installation script `KingbaseLAC-VxxxRxxxCxxxBXXX-linux-clientinstall.sh` with the `-k db_path` parameter. The script owner must be the same user who owns the database Server directory.

### What level of T-SQL compatibility does KingbaseES offer for existing applications?

KingbaseES supports SQL Server syntax, data types (basic, complex, special), operators, functions, system variables, and procedural SQL. It also covers special clauses like TOP, multi-table joint DML, and COMPUTE. Unsupported features include SSIS/SSRS integration, memory-level local temporary tables, implicit table IDs, reference partitioning, and incremental refresh for materialized views.

### How is high availability configured in KingbaseES using witness nodes?

KingbaseES uses witness nodes, which are normal instances not part of the streaming replication cluster. They provide evidence of primary server unavailability to facilitate failover decisions and maintain business continuity.

### How does KingbaseES's licensing model compare to SQL Server's per-core pricing?

KingbaseES offers adaptive pricing with options for Cores, Servers, vCPU, Site License, and Hybrid billing. This flexibility contrasts with SQL Server's rigid per-core model and potential full-physical-CPU charging in virtualized environments.

## Related reading

- [SQL Server Alternatives: Commercial vs Open Source](https://www.kingbaseglobal.com/blog/tech-blog/sql-server-alternatives-commercial-vs-open-source/)
- [Understanding SQL Server Alternatives: Workload-Driven](https://www.kingbaseglobal.com/blog/tech-blog/understanding-sql-server-alternatives-workload-driven/)
- [SQL Server Alternative TCO: A Value-Proof Evaluation](https://www.kingbaseglobal.com/blog/tech-blog/sql-server-alternative-tco-a-value-proof-evaluation/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
