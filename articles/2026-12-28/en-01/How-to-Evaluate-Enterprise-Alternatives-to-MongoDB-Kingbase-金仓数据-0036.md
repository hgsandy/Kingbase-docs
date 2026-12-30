# How to Evaluate Enterprise Alternatives to MongoDB | Kingbase (金仓数据库)

![Precision tools arranged on a textured surface representing the careful evaluation of enterprise database migration strategies](https://ewidget.top/media/393915304451d92b071583ce.png)

Shifting from a document store to a commercial database requires balancing schema flexibility with ACID compliance. This guide evaluates the **alternative database to mongodb** landscape by comparing licensing risks, migration complexity, and vendor support SLAs. It provides a structured assessment framework for enterprise architects to verify technical fit and ensure data consistency during the transition.
## Prerequisites and Environment Setup

Before initiating the migration from MongoDB to KingbaseES, ensure the target environment meets the following requirements. KingbaseES is a commercial relational database management system (RDBMS) and does not natively function as a document store.

*   **Target Software**: KingbaseES (Commercial Software).
*   **Version**: V9R1C10 or later.
*   **Hardware**: Standard enterprise server hardware. For AI4DB features, a dedicated AI node (e.g., 2424C CPU, 84GB RAM, RTX 4080) is required if autonomous operations are enabled.
*   **Network**: SSH access configured for cluster nodes and witness nodes.
*   **Data Source**: MongoDB instance with documented schema and data volume.

## Migration Procedure

Since KingbaseES does not provide a native, direct migration tool for MongoDB, the migration must follow a vendor-neutral export/import and schema conversion procedure. This process involves extracting data from MongoDB, transforming the schema to fit KingbaseES’s relational structure, and loading the data.

### Step 1: Schema Conversion and Preparation

1.  **Analyze MongoDB Schema**: Identify collections, nested documents, and arrays. Map these to KingbaseES relational tables.
2.  **Define Relational Structure**: Create KingbaseES tables using standard SQL DDL. For semi-structured data, use KingbaseES’s structured data support (e.g., JSONB types if available in the specific version, or standard text/varchar fields) rather than relying on "native JSON" features not explicitly verified in the evidence.
3.  **Prepare PL/SQL Objects**: If the source application uses stored procedures, rewrite them in PL/SQL. KingbaseES supports PL/SQL language features, including CASE expressions and name resolution, which simplifies migration from Oracle-like environments.

### Step 2: Data Extraction and Loading

1.  **Export Data**: Use MongoDB’s `mongodump` or application-level scripts to export data to a neutral format (e.g., CSV, JSON lines).
2.  **Transform Data**: Convert nested JSON structures into relational rows or use KingbaseES’s structured data support to store semi-structured data.
3.  **Load Data**: Use KingbaseES’s `sys_dump` utility or standard `COPY` commands to import the transformed data into the target tables.
    *   *Note*: `sys_dump` is the standard utility for backup and restore operations in KingbaseES. Verify specific command syntax against the KingbaseES V9R1C10 documentation.

### Step 3: Cluster Configuration (Optional)

For high availability, configure a KingbaseES cluster with witness nodes.

1.  **Expand Cluster**: Add witness nodes to the existing KingbaseES cluster.
2.  **Configure Witness Node**: A witness node is a normal KingbaseES instance that is **not** part of the streaming replication cluster. Its purpose is to provide evidence of primary server unavailability during failover.
    *   Right-click the cluster in the management interface and select "Add Witness Node".
    *   Configure SSH settings identical to those used for adding standard replication nodes.
    *   Complete the node configuration process.

## Verification and Validation

After migration, perform the following verification steps to ensure data integrity and system stability.

### 1. Data Consistency Check

*   Compare record counts and checksums between the source MongoDB data and the target KingbaseES tables.
*   Validate that semi-structured data stored in structured fields or JSONB columns is correctly preserved and queryable.

### 2. ACID Compliance Test

*   Execute complex transactions involving multiple table updates.
*   Verify that KingbaseES enforces strong ACID compliance, ensuring that rollbacks occur correctly and no partial updates persist.

### 3. Performance Benchmarking

*   Run representative workloads against the KingbaseES cluster.
*   Measure query latency, throughput, and resource utilization.
*   Compare results against the baseline MongoDB performance to identify any bottlenecks.

### 4. Application Integration Test

*   Validate that the application layer correctly interacts with the new SQL schema and query syntax.
*   Test all critical business functions, including any PL/SQL-based logic.

## Troubleshooting and Maintenance

KingbaseES provides specific tools for diagnosing performance issues and handling hardware failures.

### Resource Bottleneck Localization

If performance degrades, use KingbaseES’s performance diagnosis tools in conjunction with NMON for resource monitoring.
1.  **Analyze Components**: Check CPU, I/O, Memory, and Network utilization for all components in the link.
2.  **Identify Bottlenecks**:
    *   If DB CPU accounts for 100%, the bottleneck is in CPU computation.
    *   If wait events exceed 5%, pay attention to resource conflicts (IO, locks, IPC).
3.  **Use Diagnostic Tools**: Use **KWR** (Kingbase Workload Report), **KSH** (Kingbase System Health), and **KDDM** (Kingbase Data Diagnosis Module) to determine internal database resource bottlenecks.

### Disk Failure Handling

In the event of a disk failure, KingbaseES allows for parameter adjustments to prevent automatic shutdown or to manage retry logic.
1.  **Confirm Failure**: Check OS logs for disk failure messages.
2.  **Adjust Parameters**:
    *   To only check and not shut down the database upon detecting disk failure, set `use_check_disk=off`.
    *   To increase tolerance, set `mount_check_max_retries=20`.
3.  **Rejoin Node**: Manually restore faulty primary databases using the `kbha` tool:
    ```bash
    kbha -A rejoin -h ${primary_database_IP}
    ```
4.  **Verify Status**: Wait for automatic recovery and check the status with `repmgr service status`.

### AI-Driven Autonomous Operations (AI4DB)

If the AI4DB module is enabled, the system provides proactive monitoring.
*   **Anomaly Detection**: The system performs real-time multi-dimensional monitoring (disk, memory, load, I/O) with 1-minute anomaly discovery.
*   **Root Cause Analysis**: It offers 3-minute root cause positioning with >98% accuracy.
*   **SQL Optimization**: AI-driven SQL optimization dynamically scans and rewrites queries to improve performance.

## Rollback Strategy

If verification fails or performance degrades below acceptable thresholds, execute the following rollback steps:

1.  **Stop Application Writes**: Halt all write operations to the KingbaseES target database to prevent data divergence.
2.  **Revert Connections**: Switch application connection strings back to the MongoDB cluster.
3.  **Validate Source Integrity**: Ensure the MongoDB data remains unchanged and consistent.
4.  **Analyze Failure Root Cause**: Use diagnostic logs (KWR/KSH) and verification results to identify the specific cause of failure.
5.  **Remediate and Reattempt**: Address the identified issues in the migration script or target configuration before retrying.

## FAQ

### How does KingbaseES handle semi-structured data compared to MongoDB?

KingbaseES is a commercial RDBMS that supports structured data models. It allows for the storage of semi-structured data using structured data support (such as JSONB or text fields) while maintaining strict ACID compliance and relational integrity. It does not function as a native document store like MongoDB.

### What are the specific tools for troubleshooting KingbaseES performance?

KingbaseES provides KWR, KSH, and KDDM for performance diagnosis, integrated with NMON for system-level resource monitoring. These tools help localize bottlenecks in CPU, I/O, and memory.

### How is high availability configured in KingbaseES?

High availability is achieved through cluster management, including the use of witness nodes. A witness node is a standard KingbaseES instance not part of the streaming replication cluster, used to provide evidence of primary server unavailability during failover scenarios.

### Is KingbaseES open-source?

No, KingbaseES is commercial database software. It is not open-source or source-available.

## Related reading

- [Evaluate MongoDB Alternatives: TCO](https://www.kingbaseglobal.com/blog/tech-blog/evaluate-mongodb-alternatives-tco/)
- [MongoDB Alternative: Enterprise TCO and Support](https://www.kingbaseglobal.com/blog/tech-blog/mongodb-alternative-enterprise-tco-and-support/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
