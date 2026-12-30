# Migrate InfluxDB Time Series to KingbaseES: Steps | Kingbase (金仓数据库)

![A precision screwdriver set arranged in foam cutouts, illustrating the structured steps of a technical migration tutorial.](https://ewidget.top/media/921f9b281452a6e23b13edca.png)

Managing dual-engine architectures—InfluxDB for metrics and a separate relational system for transactions—creates data silos and ETL latency. A **time series database alternative to influxdb** like KingbaseES eliminates this overhead by converging high-frequency time-series ingestion with ACID-compliant transactional processing in a single platform. This tutorial guides enterprise architects through the specific steps to evaluate, configure, and migrate time-series workloads to KingbaseES, ensuring data integrity and operational continuity.
## Prerequisites for Hybrid Workloads

Before proceeding with the migration, verify that the target environment meets the commercial and technical requirements for KingbaseES V9. KingbaseES is a commercial database software, not open-source, and requires appropriate licensing for enterprise use.

Prerequisites Checklist:

*   License Verification: Confirm the acquisition of a commercial KingbaseES license suitable for hybrid OLTP/OLAP workloads.
*   Environment Setup: Ensure the target server meets the hardware requirements for high-frequency time-series data ingestion, which KingbaseES optimizes for millisecond-level writes of extremely large data volumes.
*   Compatibility Check: If migrating legacy applications, verify compatibility with existing ORM tools (e.g., Hibernate, MyBatis) or database drivers (ODBC, JDBC).
*   High Availability Plan: For multi-node read-write scenarios, verify that KingbaseES Clusterware is available to provide shared storage cluster support.

KingbaseES is optimized specifically for high-frequency time-series data, supporting efficient compression and time-window analysis. This makes it suitable for IIoT, smart grids, and intelligent manufacturing scenarios where device monitoring and real-time traffic conditions are critical.

## Configure Time-Partitioning with pg_pathman

InfluxDB manages data retention through built-in retention policies. KingbaseES achieves similar results using SQL-based range partitioning, which offers greater flexibility for complex queries and joins. The `pg_pathman` plugin provides the necessary tools to manage these partitions efficiently.

### Step 1: Enable the pg_pathman Extension

Ensure the `pg_pathman` plugin is available in your KingbaseES environment. This plugin provides the `create_range_partitions` function, which automates the creation of range partitions for time-series data.

### Step 2: Define the Partitioning Strategy

Create a table structure that includes a timestamp column to serve as the partition key. Use the `create_range_partitions` function to define the interval for each partition (e.g., monthly or yearly partitions for large-scale time-series data).

```sql
-- Example: Creating range partitions for a time-series table
-- Assuming 'iot_data' is the target table and 'timestamp_col' is the partition key
-- Interval is defined in a format compatible with the partition attribute type
-- Note: This syntax requires verification against KingbaseES V9 documentation.

SELECT create_range_partitions(
  relation      := 'iot_data'::REGCLASS,
  attribute     := 'timestamp_col',
  start_value   := '2023-01-01'::DATE,
  p_interval    := '1 year'::INTERVAL,
  p_count       := NULL,
  partition_data := TRUE
);
```

### Step 3: Verify Partition Creation

Query the system catalogs to verify that the partitions have been created correctly. Ensure that the `partition_data` parameter was set to `TRUE` to automatically move existing data into the appropriate partitions.

This approach replaces InfluxDB’s retention policies with a relational model that allows for efficient compression and time-window analysis while maintaining compatibility with standard SQL aggregation queries.

## Migrate Schema Using Online Redefinition

Migrating from a time-series specific storage engine to a relational model requires careful schema planning. KingbaseES supports online object redefinition, allowing logical or physical restructuring of database objects without recreating table structures or requiring full import/export cycles. This minimizes downtime during the migration and optimization phases.

### Step 1: Design the New Schema

Define the target table structure in KingbaseES, incorporating range partitioning for time-series data. Ensure that the schema supports the required Oracle compatibility features if migrating from an Oracle-based stack, such as `alter session set` or `TIME_ZONE` GUC parameters.

### Step 2: Perform Online Redefinition

Use KingbaseES’s online object redefinition capabilities to restructure the database objects. This process allows for logical or physical changes to the table structure without locking the table for extended periods.

### Step 3: Validate Data Integrity

After redefinition, validate that the data has been correctly migrated and that the new partitioning scheme is active. Use the built-in data corruption detection features to verify the integrity of the migrated data.

This method reduces the risk of downtime associated with traditional table rebuilds and allows for iterative schema adjustments based on performance feedback.

## Validate Integrity with Checksum Detection

Data integrity is critical for industrial IoT and smart grid applications. KingbaseES includes a data corruption detection feature that uses checksums for real-time monitoring and backup data verification. This feature ensures that high-frequency time-series data remains accurate and reliable.

Mechanism:

*   Real-Time Monitoring: The database continuously monitors data blocks for corruption using checksums.
*   Backup Verification: Checksums are also applied to backup data, ensuring that restored data is intact.

This level of data integrity assurance is essential for enterprises that cannot afford data loss or inconsistency, providing a robust alternative to the more opaque integrity mechanisms of some open-source time-series databases.

## Leverage Oracle Compatibility for Legacy Apps

Many enterprises migrating from InfluxDB are also managing legacy applications built on Oracle. KingbaseES offers extensive Oracle compatibility features, reducing the adaptation costs for these applications.

Key Compatibility Features:

*   Session Management: Support for `alter session set` syntax allows for fine-grained session parameter control.
*   Timezone Handling: Compatibility with `TIME_ZONE` GUC parameters and `tz_offset` functions ensures consistent timezone handling across applications.
*   PL/SQL Support: Full support for PL/SQL and Oracle Pro*C embedded PL/SQL enables the migration of complex stored procedures and embedded SQL applications.

```sql
-- Example: Oracle-compatible session and timezone operations
ALTER SESSION SET [parameter];
SELECT tz_offset('timezone');
SELECT regexp_replace(text, text, text, int, int);
```

These features allow enterprises to leverage existing SQL expertise and infrastructure, making the transition from legacy systems smoother and more cost-effective.

## Ensure High Availability with Clusterware

For time-series ingestion workloads, high availability is non-negotiable. KingbaseES Clusterware provides shared storage cluster support for multi-node read-write high availability. This ensures that the database remains accessible even during node failures or maintenance windows.

Clusterware Benefits:

*   Multi-Node Read-Write: Supports concurrent read and write operations across multiple nodes, distributing the load effectively.
*   Shared Storage: Utilizes shared storage to maintain data consistency across nodes, simplifying the architecture compared to distributed shared-nothing systems.
*   High Availability: Provides automatic failover and recovery mechanisms to minimize downtime.

This architecture is particularly suitable for environments requiring continuous data ingestion and real-time analysis, such as financial core systems, energy metering platforms, and billing systems.

## Rollback Strategies for Performance Gaps

During the evaluation phase, it is essential to have a rollback strategy in place. If KingbaseES fails to meet high-write throughput requirements or if the schema adjustments introduce performance bottlenecks, the ability to revert changes quickly is critical.

Rollback Procedure:

1.  Monitor Performance: Continuously monitor write throughput and query latency during the migration and optimization phases.
2.  Identify Bottlenecks: If performance gaps are identified, use the online object redefinition capabilities to adjust the schema or partitioning strategy without downtime.
3.  Revert Changes: If the adjustments do not resolve the issues, restore the database from a pre-migration backup to revert the schema to its previous state.
4.  Evaluate Alternatives: If KingbaseES cannot meet the specific high-velocity IoT ingestion requirements with simple queries, consider retaining InfluxDB for those specific workloads while using KingbaseES for complex transactional and analytical tasks.

This iterative approach allows for continuous optimization and risk mitigation during the migration process.

## FAQ

### Does KingbaseES offer native time-series functions comparable to InfluxDB, or does it require application-level adaptation?

KingbaseES is optimized for high-frequency time-series data, supporting millisecond-level writes, efficient compression, and time-window analysis. While it does not have a one-to-one feature parity with InfluxDB’s proprietary functions, it provides robust SQL-based tools for time-series analysis, such as range partitioning via `pg_pathman` and standard aggregation functions. Application-level adaptation is often required to leverage these SQL-based features, but this approach offers greater flexibility for complex joins and relational integrity.

### How does the migration path from InfluxDB's TSM-like storage to KingbaseES's relational storage impact data integrity and downtime?

KingbaseES supports online object redefinition, which allows for logical or physical restructuring of database objects without recreating table structures. This minimizes downtime during the migration and schema adjustment phases. Additionally, KingbaseES includes data corruption detection using checksums for real-time monitoring and backup verification, ensuring high data integrity during and after the migration.

### Does KingbaseES support time-series specific optimizations (e.g., time-partitioning, compression) out-of-the-box or via extensions?

KingbaseES supports time-series specific optimizations such as range partitioning via the `pg_pathman` plugin and efficient compression. These features are available as part of the commercial software package, allowing for efficient management of time-partitioned data and retention policies. The `create_range_partitions` function provides a structured approach to managing time-series data within the relational model.

## Related reading

- [Best InfluxDB Alternatives for Enterprise Time-Series Data](https://www.kingbaseglobal.com/blog/tech-blog/best-influxdb-alternatives-for-enterprise-time-series-data/)
- [Commercial InfluxDB Alternatives Explained](https://www.kingbaseglobal.com/blog/tech-blog/commercial-influxdb-alternatives-explained/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
