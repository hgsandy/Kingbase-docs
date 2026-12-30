# Replace InfluxDB: Enterprise Migration | Kingbase (金仓数据库)

![Precision tools arranged on linen representing technical migration steps](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/c4b5bd1e-496d-452c-b516-2463f7e4c080.webp)


Replacing InfluxDB requires more than a syntax change; it demands a strategic shift from a specialized time-series store to a robust enterprise RDBMS that unifies time-series workloads with transactional consistency. This guide details the technical steps to migrate high-volume telemetry data to **KingbaseES**, ensuring commercial support stability and licensing certainty.
## Prerequisites and Environment Setup

Migrating from a specialized time-series database to an enterprise relational database requires careful preparation. This guide outlines the technical steps to migrate telemetry data to **KingbaseES**, focusing on commercial support stability and licensing certainty.

Prerequisites:
*   Target Database: KingbaseES (Commercial Software). Version V9R1C10 or later is recommended for stable replication features.
*   License Management: KingbaseLAC Server and Client (`lac_agent`) installed for large-scale licensing scenarios.
*   Source Data: Exported data from the source system (e.g., CSV, JSON, or Parquet).
*   Network: Connectivity between source export servers and KingbaseES instances.

Note on Product Identity: KingbaseES is a commercial database software product. It is not open-source or source-available.

## Modeling Time-Series Data in Relational Structures

InfluxDB uses a measurement-based schema with tags and fields. Relational databases like KingbaseES require a different approach using tables, rows, and columns. KingbaseES does not have a native 'time-series' data type identical to InfluxDB; instead, it uses standard SQL types and partitioning to handle time-series workloads.

### Schema Design Principles

1.  Time Column: Use a `TIMESTAMP` or `TIMESTAMPTZ` column as the primary time identifier. Index this column heavily for range queries.
2.  Tags as Columns: Convert high-cardinality tags to columns. If cardinality is extremely high (millions of unique values), consider partitioning or using a separate lookup table to avoid performance degradation.
3.  Fields as Values: Store metric values in columns. Use appropriate data types (`INTEGER`, `DOUBLE PRECISION`, `TEXT`).
4.  Partitioning: Partition tables by time (e.g., monthly or yearly) to optimize query performance and manage data lifecycle. This is critical for high-volume write workloads.

### Example: Mapping Source Measurement to SQL

| Source Concept | SQL Equivalent (KingbaseES) | Notes |
| :--- | :--- | :--- |
| Measurement | Table Name | e.g., `system_metrics` |
| Tag (Low Cardinality) | Column | e.g., `host_id`, `region` |
| Tag (High Cardinality) | Separate Table or Partition Key | Avoid wide tables with unique tags |
| Field | Column | e.g., `cpu_usage`, `memory_bytes` |
| Time | `TIMESTAMP` Column | Primary index for time-range queries |

## Executing the Migration: Setup and Configuration

Before migrating data, ensure the target environment is ready. This procedure assumes a Linux-based deployment.

### Setup Steps

1.  Install KingbaseLAC Client:
    The KingbaseLAC Client (`lac_agent`) must be installed in the KingbaseES directory. Use the provided one-click script for Linux environments to simplify deployment.

    ```bash
    # Example command structure; verify specific parameters with vendor documentation
    ./KingbaseLAC-VxxxRxxxCxxxBxxx-linux-clientinstall.sh -k /path/to/kingbase/data
    ```

    This command installs `lac_agent`, which automatically monitors and maintains license availability by reporting to the LAC Server.

2.  Configure KingbaseES Instance:
    Ensure the database instance is running. Verify the `sys_hba.conf` file allows connections from your migration tool’s IP address.

3.  Create Target Schema:
    Create the tables and partitions as defined in the modeling section. Use `CREATE TABLE` with `PARTITION BY RANGE` on the timestamp column.

## Data Transfer and Integrity Verification

Use a vendor-neutral ETL (Extract, Transform, Load) process. Do not rely on direct connectors unless officially supported.

### Transfer Procedure

1.  Extract: Export source data to CSV or Parquet files.
2.  Transform: Clean and format data to match the KingbaseES schema. Ensure timestamps are in ISO 8601 format.
3.  Load: Use standard SQL `COPY` commands or `sys_dump`/`sys_restore` utilities if migrating from a compatible SQL source. For CSV, use:

    ```sql
    -- Example syntax; verify table structure with vendor documentation
    COPY system_metrics (timestamp, host_id, cpu_usage) FROM '/path/to/data.csv' WITH (FORMAT csv, HEADER true);
    ```

### Verification Checks

1.  Row Count Comparison: Compare the number of rows in the source export vs. KingbaseES table.
2.  Sample Data Validation: Query a random sample of records in KingbaseES and compare values with the source.
3.  System Health Monitoring: Use KingbaseES instance monitoring to check CPU, memory, disk, and QPS/TPS metrics during load. Ensure no resource bottlenecks occur.
    *   Check `sys_stat_statements` for query performance.
    *   Monitor buffer hit rates to ensure efficient caching.

## Validating Performance and Query Capabilities

KingbaseES handles high-volume transactional workloads effectively. For example, the Beijing Public Transit Smart Card Clearing & Settlement Platform adopted KingbaseES to replace Oracle, handling 15M+ daily transactions and 16M+ overnight batch processes, managing 1,600+ data tables and 12.3TB of static data.

Disclaimer: The provided evidence does not contain specific performance benchmarks comparing KingbaseES to InfluxDB for high-write time-series workloads. Validation should be performed against your specific workload requirements.

### Validation Steps

1.  Write Throughput Test:
    Insert a large batch of time-series records. Monitor QPS/TPS using KingbaseES monitoring tools. Compare against your baseline.

2.  Complex Aggregation Test:
    Run SQL queries that mimic your source aggregations.
    *   *Source Query Example:* `SELECT mean("value") FROM "measurement" WHERE time > now() - 1h GROUP BY time(10m)`
    *   *SQL Equivalent:*

        ```sql
        SELECT
            date_trunc('minute', timestamp) + interval '10 minutes' * (extract(epoch from timestamp) / 600)::int AS time_bucket,
            AVG(field_value) AS avg_value
        FROM system_metrics
        WHERE timestamp > NOW() - INTERVAL '1 hour'
        GROUP BY time_bucket
        ORDER BY time_bucket;
        ```

3.  Index Efficiency:
    Verify that time-range queries use the index on the timestamp column. Check execution plans using `EXPLAIN ANALYZE`.

## Configuring Commercial Licensing and Support

KingbaseES provides a structured commercial licensing model via KingbaseLAC. This system supports single installation and distribution to multiple clients, simplifying license management for large-scale deployments.

### KingbaseLAC Architecture

*   LAC Server: Central license server that distributes licenses.
*   LAC Client (`lac_agent`): Installed on each KingbaseES instance. It monitors license status and reports to the server.

### Setup Steps

1.  Install LAC Server: Deploy on a secure, accessible server.
2.  Install LAC Client: Use the one-click script on each KingbaseES node.
3.  Verify Connectivity: Ensure `lac_agent` can reach the LAC Server. Check logs for license acquisition success.
4.  Support Review: Review your commercial support contract for response times and coverage. This is distinct from community support, offering guaranteed resolution paths.

## Ensuring High Availability with Witness Nodes

KingbaseES supports streaming replication clusters with witness nodes for high availability. Witness nodes are normal KingbaseES instances that do not participate in data replication but provide evidence of primary server unavailability during failover.

### Witness Node Configuration

1.  Deploy Witness Instance: Install a standard KingbaseES instance on a separate host.
2.  Configure Replication: Add the witness node to the streaming replication cluster via GUI or CLI.
3.  Failover Testing: Simulate primary node failure. Verify that the witness node triggers failover to the standby node.
4.  Monitor Status: Use KingbaseES monitoring to track replication lag and witness node status.

## Rollback Strategy and Risk Mitigation

Migration risks include data loss, performance degradation, or application incompatibility. A rollback plan is essential.

### Rollback Checklist

*   [ ] **Backup Source:** Ensure a full backup of source data is available.
*   [ ] **Application Switchback:** Prepare scripts to revert application connection strings to source endpoints.
*   [ ] **Data Validation Failure Criteria:** Define clear thresholds (e.g., >1% data mismatch, >20% latency increase) that trigger rollback.
*   [ ] **Communication Plan:** Notify stakeholders of rollback initiation.
*   [ ] **Post-Rollback Verification:** Confirm source system is serving traffic and data integrity is intact.

## FAQ

### What are the specific prerequisites and version constraints for migrating time-series data to a SQL-based enterprise database?

Prerequisites include a stable KingbaseES version (V9R1C10+ recommended), KingbaseLAC client installation, and exported source data in a standard format (CSV/Parquet). Version constraints depend on your application’s SQL dialect compatibility.

### How do commercial support SLAs and licensing models of alternative databases compare to source-available models?

Commercial models like KingbaseES offer contractual stability, guaranteed support response times, and predictable licensing costs. Source-available licenses may allow term changes and may limit enterprise support, creating business risk.

### What are the common failure modes and troubleshooting steps when converting source measurement schemas to relational table structures?

Common failures include high-cardinality tag explosion (use partitions or lookup tables) and timestamp format mismatches. Troubleshoot by checking index usage on timestamp columns and validating data types during the load phase.

### Is there a verified rollback procedure to restore the source system if the migration to the new database fails validation checks?

Yes. The procedure involves reverting application connection strings, restoring the source system from backup if data was modified, and verifying service health. Define clear failure criteria to trigger this process automatically or manually.

## Related reading

- [InfluxDB Replacement: TCO and Migration Evaluation](https://www.kingbaseglobal.com/blog/tech-blog/influxdb-replacement-tco-and-migration-evaluation/)
- [InfluxDB Alternatives: Diagnosing Enterprise Licensing Risks](https://www.kingbaseglobal.com/blog/tech-blog/influxdb-alternatives-diagnosing-enterprise-licensing-risks/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
