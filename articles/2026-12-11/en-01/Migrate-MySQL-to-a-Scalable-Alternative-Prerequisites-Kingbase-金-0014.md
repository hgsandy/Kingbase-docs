# Migrate MySQL to a Scalable Alternative: Prerequisites | Kingbase (金仓数据库)

*Step-by-step instruction cards in a wooden organizer for technical migration planning*


Architects evaluating a scalable mysql alternative often find MySQL sharding layers introduce diminishing returns and high operational overhead for high-concurrency OLTP. Adopting a commercial database with native distributed architecture reduces the cognitive load of managing sharding consistency. This guide provides a technical tutorial for migration readiness, focusing on prerequisites, executable steps, verification, and rollback for enterprise readers.
## Prerequisites for Migrating to KingbaseES

This guide provides a technical tutorial for evaluating KingbaseES as a scalable alternative to MySQL. It focuses on prerequisites, executable steps, verification, and rollback for enterprise readers. KingbaseES is a commercial database software.

### Migration Assessment Checklist

Before attempting migration, you must audit the existing infrastructure and workload characteristics. This assessment establishes a baseline for performance parity and identifies potential bottlenecks in the new environment. You need to collect specific technical parameters to ensure the target system can handle the transaction volume.

*   **Database Version**: Current MySQL version and engine configuration.
*   **Operating System**: OS version and kernel parameters of the source servers.
*   **Server Model**: Hardware specifications of the source infrastructure.
*   **CPU Configuration**: Core count and clock speed.
*   **Memory (RAM)**: Available memory and buffer pool settings.
*   **Disk Profile**: Storage type (SSD/HDD), IOPS, and throughput capabilities.
*   **Server Count**: Total number of nodes in the current cluster.
*   **User Volume**: Average number of unique users per day.
*   **Transaction Volume**: Average number of transactions per day.
*   **Database Size**: Current data size and projected growth rate.
*   **Schema**: Target user definitions and object structures.
*   **Application Mode**: Primary workload type (OLTP, OLAP, or hybrid).
*   **Middleware**: Application server and connection pool configurations.
*   **Client Types**: Supported client applications and API versions.

Collecting this data ensures you can size the target KingbaseES environment correctly. It also highlights discrepancies in data types or connection handling that may require adjustment during the migration process.

## Configuring MySQL Compatibility for Migration

KingbaseES provides MySQL compatibility features to reduce the workload of migration. These features provide native support for MySQL in terms of syntax or functionality. Therefore, during the migration process, MySQL programs can run in the KingbaseES environment with little or even no modification.

To leverage this compatibility, you must configure the database instance to recognize MySQL-specific data types and SQL dialects. This step minimizes the need for extensive code refactoring in the application layer.

### Configuration Steps

1.  **Install KingbaseES**: Deploy the database software on the target servers.
2.  **Enable Compatibility Mode**: Configure the instance to support MySQL syntax. This often involves setting specific compatibility flags in the configuration files.
3.  **Verify Data Type Mapping**: Ensure that MySQL data types (e.g., `TINYINT`, `DATETIME`) map correctly to KingbaseES equivalents.
4.  **Test SQL Syntax**: Run a sample set of MySQL queries against the configured instance to verify syntax recognition.
5.  **Validate API Connectivity**: Confirm that the application can connect and execute basic operations using the existing client libraries.

This configuration reduces the cognitive load associated with rewriting SQL statements. It allows the engineering team to focus on performance tuning rather than syntax translation.

## Executing Heterogeneous Data Migration with KDTS

Heterogeneous database migration involves heavy workloads due to the alignment of data types, SQL language, PL/SQL language, and client APIs. KingbaseES includes a data migration tool named KDTS and a data synchronization tool named KFS to streamline this process.

KDTS is designed for heterogeneous data migration, handling the conversion of schema and data. KFS supports structure migration, full data migration, column name mapping, and data filtering.

### Migration Procedure

1.  **Prepare Source and Target**: Ensure the MySQL source is accessible and the KingbaseES target is configured with the compatibility mode enabled.
2.  **Configure KDTS**: Set up the migration project in KDTS. Define the source connection (MySQL) and the target connection (KingbaseES).
3.  **Define Schema Mapping**: Use KDTS to map MySQL tables to KingbaseES tables. Handle any differences in primary keys or indexes.
4.  **Configure Data Filtering**: Use KFS or KDTS to define filters for data that does not need to be migrated (e.g., temporary tables or logs).
5.  **Execute Structure Migration**: Run the structure migration first to create the schema in the target database.
6.  **Execute Full Data Migration**: Run the full data migration to transfer the historical data.
7.  **Validate Column Mapping**: Verify that column names and data types are correctly translated, especially for complex types like JSON or BLOBs.

This structured approach ensures that both schema and data are transferred accurately. It reduces the risk of data loss or corruption during the migration process.

## Verifying Data Consistency and Performance

After migration, you must verify that the data integrity is maintained and that the performance meets the SLA requirements. This step is critical for high-concurrency OLTP systems where transactional consistency is paramount.

### Verification Checklist

*   **Row Count Comparison**: Compare the total number of rows in source and target tables.
*   **Checksum Validation**: Run checksums on critical data sets to ensure byte-level accuracy.
*   **Transaction Testing**: Execute a suite of OLTP transactions to verify ACID compliance.
*   **Query Performance**: Run representative queries and compare execution plans and response times.
*   **Application Connectivity**: Confirm that the application can handle peak load without errors.
*   **Data Type Integrity**: Check that complex data types (e.g., dates, decimals) are preserved accurately.

This verification process ensures that the new architecture functions as expected. It provides confidence before switching production traffic to the new system.

## Troubleshooting SQL and API Alignment Issues

Common alignment issues arise from differences in SQL syntax, data types, and client APIs. Heterogeneous migration involves heavy workloads due to the alignment of these components. You must be prepared to troubleshoot these issues during the migration process.

### Common Issues and Solutions

*   **Syntax Differences**: MySQL uses backticks for identifiers, while KingbaseES may use double quotes. Configure the compatibility mode to handle this automatically.
*   **Data Type Mismatches**: MySQL `DATETIME` may map to KingbaseES `TIMESTAMP`. Verify the precision and timezone handling.
*   **Function Divergence**: MySQL functions like `IFNULL` may have different equivalents. Use KingbaseES compatibility functions or rewrite SQL.
*   **API Compatibility**: Ensure that the client drivers are compatible with the KingbaseES dialect. Test connection pooling and transaction handling.

Addressing these issues early reduces the risk of migration failure. It ensures that the application can interact with the new database seamlessly.

## Configuring Witness Nodes for Failover

High availability is critical for OLTP systems. KingbaseES includes witness nodes for cluster failover. A witness node is a normal KingbaseES instance and is not part of the streaming replication cluster; its purpose is to provide evidence that the primary server itself is unavailable if a failover situation occurs.

### Setup Steps

1.  **Deploy Witness Instance**: Install KingbaseES on a dedicated server or container for the witness node.
2.  **Configure Replication**: Set up streaming replication between the primary and secondary nodes.
3.  **Register Witness Node**: Configure the witness node to monitor the primary server.
4.  **Test Failover**: Simulate a primary server failure to ensure the witness node triggers the failover correctly.
5.  **Monitor Health**: Set up monitoring for the witness node to ensure it remains available.

This configuration ensures that the system can recover quickly from hardware or software failures. It maintains service continuity during unexpected outages.

## Rollback Strategies for Migration Failure

If the new distributed architecture fails to meet SLA requirements, you must have a rollback plan. This strategy ensures that you can restore the original MySQL state and data without significant business disruption.

### Rollback Procedure

1.  **Pause Migration**: Stop all migration jobs and disconnect the application from the target database.
2.  **Restore Source Data**: If data was modified during migration, restore the MySQL source to its pre-migration state.
3.  **Reconnect Application**: Switch the application connection string back to the MySQL source.
4.  **Validate Source Integrity**: Verify that the MySQL data is consistent and accessible.
5.  **Analyze Failure**: Investigate the root cause of the migration failure before attempting another migration.

This rollback plan minimizes downtime and data loss. It provides a safety net for the migration process.

## FAQ

### How does KingbaseES reduce the workload of migrating from MySQL?

### What tools are available for migrating data from MySQL to KingbaseES?

KingbaseES includes a data migration tool named KDTS and a data synchronization tool named KFS. KDTS is used for heterogeneous data migration, while KFS supports structure migration, full data migration, column name mapping, and data filtering.

### How can I ensure high availability and failover in KingbaseES?

KingbaseES supports witness nodes for cluster failover. A witness node is a normal KingbaseES instance and is not part of the streaming replication cluster; its purpose is to provide evidence that the primary server itself is unavailable if a failover situation occurs.

### What are the key parameters to evaluate during a migration assessment?

Key parameters include database version, operating system version, server model, CPU configuration, memory (RAM), disk (DiskProfile), number of servers, number of users per day, number of transactions per day, current database size, database growth rate, target user (Schema), application mode (OLTP/OLAP), application server (middleware), and client application type.

### Does KingbaseES support AI-driven database management for troubleshooting?

Yes, KingbaseES includes an AI-driven autonomous closed-loop architecture (AI4DB) for monitoring and diagnostics. This includes 1-minute anomaly discovery, 3-minute root cause positioning (>98% accuracy), and AI-driven SQL rewriting.

## Related reading

- [Diagnosing MySQL Scaling Limits: Test, Fix, or Switch](https://www.kingbaseglobal.com/blog/tech-blog/diagnosing-mysql-scaling-limits-test-fix-or-switch/)
- [MySQL HA risks? Evaluate commercial alternatives](https://www.kingbaseglobal.com/blog/tech-blog/mysql-ha-risks-evaluate-commercial-alternatives/)
- [Lower Cost MySQL Alternative: TCO and Compatibility](https://www.kingbaseglobal.com/blog/tech-blog/lower-cost-mysql-alternative-tco-and-compatibility/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
