# Migrate SQL Server HA: Architecture, Licensing | Kingbase (金仓数据库)

![Precision tools arranged on a workbench surface for a technical tutorial on database architecture migration](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/a945ec6c-7f0e-4253-a73d-e25d62891150.webp)


Enterprise architects facing escalating SQL Server licensing costs and the operational burden of Always On shared-disk infrastructure need a high availability sql server alternative that simplifies the underlying architecture. This guide details how to configure shared-nothing streaming replication with automatic degradation to maintain service continuity during network partitions, reducing Total Cost of Ownership while preserving transactional integrity.
## Shared-Nothing vs. Shared-Disk HA Complexity

SQL Server Always On Availability Groups rely heavily on shared-disk or shared-memory clustering mechanisms. This architecture introduces significant operational complexity, as the cluster depends on external storage systems and shared memory locks. If the shared storage experiences latency or failure, the entire availability group can become unstable or unavailable. This dependency creates a single point of failure in the infrastructure layer, forcing administrators to manage both the database software and the complex storage networking simultaneously.

In contrast, a shared-nothing architecture eliminates these storage dependencies by distributing data across independent nodes. Each node operates with its own CPU, memory, and storage resources. This design allows for simpler scaling and greater resilience. If one node fails, the remaining nodes continue to operate without relying on a shared storage array.

KingbaseES utilizes this shared-nothing model with streaming replication to achieve high availability. Instead of managing shared disks, the system replicates transaction logs between independent instances. This approach reduces the operational burden on infrastructure teams. It also simplifies disaster recovery planning, as recovery points are defined by replication lag rather than storage array health.

To further enhance reliability, KingbaseES supports witness nodes in cluster setups. A witness node is a standard instance that does not hold data but provides voting evidence for failover decisions. This mechanism helps prevent split-brain scenarios in active-passive configurations. By using a witness node, the cluster can determine if the primary server is truly unavailable before initiating a failover. This adds a layer of safety that is often missing in basic streaming replication setups.

The shift from shared-disk to shared-nothing changes the failure model. In SQL Server, storage latency affects all nodes. In KingbaseES, node failures are isolated. The system handles these failures through replication protocols, ensuring that the database remains available as long as a majority of nodes are reachable. This architectural choice directly addresses the need for simpler, more elastic high availability solutions.

## Configure Maximum Availability Mode

Setting up high availability in KingbaseES requires configuring streaming replication with specific synchronization modes. The recommended approach for enterprise workloads is "Maximum Availability Mode." This mode balances data safety with service continuity. It ensures that transactions are committed synchronously under normal conditions, preventing data loss. However, it also includes logic to handle network partitions gracefully.

Follow these steps to configure Maximum Availability Mode.

1.  Install KingbaseES on all nodes.
    Ensure that the primary and standby nodes run the same version. Install the software on Linux or Windows servers. Verify network connectivity between all nodes.

2.  Configure the primary node.
    Vendor-specific details require verification for allowing replication connections and setting the WAL level. Start the primary instance.

3.  Configure the standby node.
    Vendor-specific details require verification for creating a backup of the primary database and restoring it on the standby node. Configure the standby to connect to the primary. Vendor-specific details require verification for setting the synchronous standby names parameter.

4.  Enable Maximum Availability Mode.
    Vendor-specific details require verification for setting the synchronous commit parameter. Ensure that the standby node is registered as a synchronous standby. This configuration forces the primary to wait for the standby to acknowledge receipt of the WAL before committing the transaction.

5.  Add a witness node (Optional but Recommended).
    Deploy a third instance to act as a witness. Configure it to monitor the primary and standby. This node will participate in quorum decisions during failover events. It does not replicate data.

6.  Verify the replication status.
    Vendor-specific details require verification for querying the system catalog to confirm that the standby is in streaming state and is marked as synchronous.

The system is now configured for Maximum Availability Mode. Under normal operations, the primary waits for the standby to confirm data receipt. In Maximum Availability Mode under normal conditions, this guarantees zero data loss. If the network is stable, performance is slightly reduced due to the synchronous wait, but data integrity is maximized.

## Verify Zero Data Loss and Degradation

Validating the high availability setup requires simulating failure conditions. The critical test is to verify that the database remains available even if the synchronous standby disconnects. In rigid quorum systems, losing the last synchronous standby often causes the primary to halt to prevent data loss. KingbaseES handles this differently by degrading to asynchronous mode.

Perform the following verification steps to confirm this behavior.

1.  Establish a baseline.
    Confirm that the primary and standby are in sync. Write a test transaction on the primary. Verify that the transaction appears on the standby immediately. This confirms synchronous replication is active.

2.  Simulate standby disconnection.
    Stop the network service on the standby node or block the replication port using a firewall rule. This simulates a network partition or standby failure.

3.  Observe primary behavior.
    Continue writing transactions on the primary. In Maximum Availability Mode, the primary detects the standby's unavailability. It automatically degrades the synchronous commit setting to local or async. The primary no longer waits for the standby acknowledgment.

4.  Verify service continuity.
    Check that new transactions commit successfully on the primary. The database service remains available to applications. No downtime occurs. This is the key advantage over strict synchronous modes that block writes when quorum is lost.

5.  Restore the standby.
    Re-enable the network connection on the standby. Restart the database service if necessary. The standby will catch up with the WAL logs from the primary.

6.  Confirm re-synchronization.
    Check the replication status again. The standby should transition back to streaming state. The primary should revert to synchronous mode once the standby confirms it has received the pending WAL data.

This test proves that the architecture prioritizes availability during partitions. The system sacrifices strict consistency temporarily to keep the service running. Once the network is restored, data is re-synchronized, ensuring that no data is lost in the long term. This behavior is essential for enterprises that cannot tolerate downtime due to network issues.

## Assess T-SQL Compatibility Gaps

Migrating from SQL Server requires addressing significant dialect differences. KingbaseES is based on PostgreSQL, not SQL Server. While it supports standard SQL, it does not offer full T-SQL compatibility. Architects must identify specific syntax patterns that require refactoring. This section outlines the key areas of concern for migration planning.

Review the following compatibility gaps before starting the migration.

- Stored Procedures and Triggers:
  SQL Server uses T-SQL for procedural logic. KingbaseES uses PL/pgSQL. The syntax for variables, control structures, and error handling differs. Stored procedures that use SQL Server-specific functions (e.g., GETDATE(), ISNULL()) must be rewritten. Triggers in SQL Server often use INSERTED and DELETED virtual tables. KingbaseES uses NEW and OLD variables. This requires code changes in all procedural logic.

- System Views and Metadata:
  SQL Server relies on system views like sys.tables and sys.columns. KingbaseES uses pg_catalog views. Scripts that query system metadata for reporting or monitoring will fail. These queries must be updated to use the correct catalog names.

- Data Types:
  SQL Server uses DATETIME and DATETIME2. KingbaseES uses TIMESTAMP and TIMESTAMPTZ. The BIT type in SQL Server has different semantics than the BIT type in KingbaseES. Large Object (LOB) handling also differs. Applications that cast or manipulate these types directly must be reviewed.

- Advanced Features:
  SQL Server features like MERGE, OUTPUT clauses, and table-valued parameters are not directly supported in KingbaseES. These features require alternative implementations using standard SQL joins and temporary tables.

To mitigate these risks, conduct a Proof of Concept (PoC) focused on syntax analysis. Use static analysis tools to scan the SQL Server codebase. Identify all T-SQL specific constructs. Estimate the effort to rewrite these components in PL/pgSQL. Do not assume that a drop-in replacement is possible. Plan for significant refactoring of application logic that relies on database-side processing.

## Evaluate Licensing and TCO Impact

Licensing costs are a primary driver for evaluating high availability sql server alternative options. SQL Server Enterprise Edition uses a per-core licensing model. This model can become expensive as hardware scales. Adding more CPU cores to improve performance directly increases licensing costs. This creates a financial disincentive for horizontal scaling.

Commercial databases often use different licensing metrics. KingbaseES licensing models should be evaluated based on the vendor's specific terms, which may differ from per-core models. This structure can significantly reduce the Total Cost of Ownership (TCO) for large-scale deployments. When adding nodes to a shared-nothing cluster, the licensing cost scales linearly with hardware, but without the per-core multiplier found in SQL Server.

Consider the following factors when calculating TCO.

1.  Hardware Scaling:
    Shared-nothing architectures allow horizontal scaling. You can add commodity servers to increase capacity. With SQL Server, adding servers often requires additional core licenses. With KingbaseES, the licensing model may allow for more flexible scaling based on socket counts or node counts.

2.  Support Costs:
    Enterprise support contracts for SQL Server are priced based on the edition and coverage level. Commercial database support is also priced based on the contract terms. Compare the annual support fees for comparable support levels.

3.  Infrastructure Complexity:
    SQL Server Always On requires shared storage and Windows Failover Clustering. This adds hardware and software costs. KingbaseES uses shared-nothing storage. This reduces the need for expensive SAN/NAS arrays. The infrastructure cost savings can offset licensing differences.

4.  Operational Overhead:
    Managing shared-disk clusters requires specialized skills. Shared-nothing clusters are often easier to manage. Reduced operational overhead translates to lower long-term costs.

The licensing advantage of KingbaseES becomes more pronounced as the cluster size grows. For small deployments, the difference may be negligible. For large, multi-node clusters, the per-core cap of SQL Server can make KingbaseES a more cost-effective choice. Evaluate the specific licensing terms provided by the vendor for your target deployment size.

## Plan Rollback and Cutover Strategy

Database migration involves risk. A rollback plan is essential to minimize downtime if the cutover fails. The strategy depends on the data volume and the chosen replication method. This section outlines a standard rollback procedure for HA migrations.

Follow these steps to plan a safe cutover and rollback.

1.  Establish a Parallel Environment.
    Deploy the KingbaseES cluster in parallel with the existing SQL Server environment. Do not shut down SQL Server immediately. Keep both systems running.

2.  Synchronize Initial Data.
    Use a full backup and restore to copy the initial state of the database. Ensure that the KingbaseES cluster is up to date with the SQL Server data.

3.  Configure Logical Replication (Optional).
    If supported, set up logical replication from SQL Server to KingbaseES. This keeps the target database in sync with incremental changes. If logical replication is not available, use a periodic full backup and restore strategy.

4.  Test the Cutover Process.
    Perform a dry run. Switch a non-production application to the KingbaseES cluster. Monitor performance and errors. Verify that all transactions complete successfully. This step validates the application configuration and connection strings.

5.  Execute the Cutover.
    Schedule a maintenance window. Stop writes to the SQL Server database. Perform a final synchronization. Update the application connection strings to point to the KingbaseES cluster. Restart the applications.

6.  Monitor and Validate.
    Monitor the KingbaseES cluster closely. Check for errors and performance issues. Validate data integrity by comparing row counts and checksums.

7.  Define Rollback Criteria.
    Establish clear metrics for rollback. If error rates exceed a threshold or latency increases significantly, initiate rollback. Do not wait for a full day of operation to decide.

8.  Execute Rollback if Necessary.
    If the cutover fails, switch the application connection strings back to SQL Server. Restart the applications. Resume writes to SQL Server. The KingbaseES cluster can remain idle or be used for read-only testing.

The rollback process should be tested regularly. The time required for rollback depends on the data volume and the speed of the network. For large databases, the rollback window can be significant. Plan the maintenance window accordingly. The goal is to ensure that the business can revert to the known-good state if the new system fails.

## FAQ

### How does KingbaseES handle service availability if the last synchronous standby disconnects?

In Maximum Availability Mode, if the last synchronous standby disconnects, the primary database automatically degrades to asynchronous mode. This allows transactions to commit locally without waiting for the standby. The database service remains available, preventing downtime. Once the standby reconnects and catches up, the system reverts to synchronous mode.

### What specific T-SQL features require manual refactoring during migration?

KingbaseES does not support full T-SQL compatibility. Stored procedures, triggers, and functions written in T-SQL must be rewritten in PL/pgSQL. Specific features like MERGE, OUTPUT clauses, and SQL Server system views require alternative implementations. Data types such as DATETIME and BIT also need review and potential modification.

### Can KingbaseES support failover across availability zones and regions?

Yes, KingbaseES supports advanced failover at the availability zone and region levels. This is achieved through its shared-nothing architecture and streaming replication capabilities. Witness nodes can be deployed in different zones to provide failover evidence. This setup allows the cluster to recover from regional failures while maintaining high availability.

## Related reading

- [Diagnose SQL Server HA Issues: Cost, Risk & Migration Path](https://www.kingbaseglobal.com/blog/tech-blog/diagnose-sql-server-ha-issues-cost-risk-migration-path/)
- [Evaluate Linux Alternatives to SQL Server for TCO](https://www.kingbaseglobal.com/blog/tech-blog/evaluate-linux-alternatives-to-sql-server-for-tco/)
- [Migrate SQL Server to Linux: KingbaseES T-SQL Compatibility](https://www.kingbaseglobal.com/blog/tech-blog/migrate-sql-server-to-linux-kingbasees-t-sql-compatibility/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
