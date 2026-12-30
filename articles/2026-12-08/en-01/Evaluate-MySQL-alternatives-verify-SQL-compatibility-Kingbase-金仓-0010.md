# Evaluate MySQL alternatives: verify SQL compatibility | Kingbase (金仓数据库)

*Workshop wall with blank instruction cards in slots for database migration assessment*


Enterprise architects evaluating **MySQL alternatives** face increasing pressure from licensing shifts and performance limitations in high-concurrency environments. This guide provides a structured technical-tutorial framework to assess commercial database options, focusing on SQL dialect compatibility, transactional integrity, and automated migration workflows to ensure predictable total cost of ownership.
## Assess MySQL Dependency Depth

Before initiating any migration, you must quantify the technical debt embedded in your current MySQL deployment. "Compatibility" is not a binary state but a measurable metric. Manual migration often fails because it overlooks specific SQL modes, stored procedure logic, or trigger dependencies that behave differently in other engines.

Use a checklist to inventory these dependencies. This assessment identifies the specific risks before you write any conversion scripts.

*   **Stored Procedures and Functions**: Identify complex procedural logic.
*   **Triggers and Events**: Catalog database-level triggers and scheduled events that drive business logic.
*   **SQL Modes**: Document specific settings that affect data validation and casting.
*   **Data Types**: Review usage of source-specific types and their equivalents in the target system.
*   **Connection Handling**: Analyze how the application handles connection pooling and session variables.

This inventory forms the baseline for your migration assessment report. It prevents "surprise" refactoring costs during the later stages of the project.

## Configure MySQL Compatibility Mode

KingbaseES V009R003C010 is a commercial database version optimized for MySQL compatibility, performance, and high availability. To minimize application code changes, you must enable the specific "MySQL Mode" during installation and configuration. This mode aims to provide transparency to upper-layer applications, enabling low-cost and low-risk migration.

Follow these steps to configure the target environment:

1.  **Install KingbaseES**: Deploy the database software on your target operating system. Ensure you are using version V009R003C010 or later to access the specific MySQL compatibility optimizations.
2.  **Enable MySQL Mode**: During the instance initialization or configuration phase, explicitly set the compatibility mode to MySQL. Note: The specific configuration parameter for MySQL Mode may vary by version. Verify the exact syntax in the KingbaseES V009R003C010 documentation. This ensures that the SQL parser and execution engine adhere to MySQL dialect rules.
3.  **Configure Authentication**: Set up `sys_hba.conf` (the KingbaseES equivalent of PostgreSQL's `sys_hba.conf`) to manage user access. Ensure that authentication methods match your existing security policies.
4.  **Verify Session Settings**: Check default session parameters such as `character_set_server` and `collation`. Align these with your MySQL source configuration to prevent character encoding issues.

This configuration creates a compatible layer that handles SQL dialect nuances automatically. It does not, however, eliminate the need for logical data modeling reviews.

## Execute Automated Migration Assessment

Manual migration requires deep syntax knowledge of both source and target databases. This approach is prone to human error and is difficult to scale. Instead, use KingbaseES migration tools to automate the assessment and conversion process.

The Kingbase Data Migration System (KDMS) generates a "Migration Assessment Report" with quantitative metrics. This report identifies risks and guides your decision-making process before you begin actual data movement.

1.  **Connect KDMS to Source**: Point the assessment tool to your existing MySQL database.
2.  **Run Compatibility Scan**: Execute the scan to analyze schemas, objects, and data types.
3.  **Review Assessment Report**: Examine the generated report for syntax mismatches, unsupported features, and conversion needs.
4.  **Generate Conversion Scripts**: Use KDMS to automatically generate SQL/PLSQL scripts for the target database construction. This step removes the need for manual syntax translation.

This automated workflow significantly reduces the need for professional database syntax knowledge. It provides a clear roadmap of the work required, allowing you to estimate effort and cost accurately.

## Perform Offline Full Data Migration

Once the assessment is complete and the target environment is configured, proceed with the bulk data transfer. For most enterprise migrations, an offline full migration is the safest initial approach to ensure data consistency.

Kingbase Data Transfer System (KDTS) is designed for offline full migration. It handles the heavy lifting of data extraction, transformation, and loading (ETL) while maintaining referential integrity.

1.  **Stop Application Writes**: Halt all write operations to the source MySQL database to ensure a consistent snapshot.
2.  **Configure KDTS**: Set up the migration job, specifying source and target connection details.
3.  **Execute Migration**: Run the KDTS job to transfer all tables, indexes, and constraints.
4.  **Monitor Progress**: Watch the job logs for errors or performance bottlenecks.

After the transfer, you must validate the data. Do not assume the tool completed successfully without verification. Use the following methods to ensure integrity:

*   **MD5 Digest Comparison**: Compare checksums of the data blocks between source and target.
*   **Full Data Comparison**: Run row-by-row comparison queries to verify record counts and content.
*   **Structure Comparison**: Verify that all indexes, constraints, and foreign keys are correctly created in the target system.

This validation step is critical. It confirms that the data has moved correctly and is ready for application testing.

## Validate Transactional Integrity

A key requirement for enterprise workloads is transactional consistency. Your alternative database must handle common transaction patterns correctly to prevent data corruption or application errors.

KingbaseES supports transactional atomicity, including auto-commit, explicit, and implicit transaction modes. These modes are compatible with common transaction patterns found in enterprise environments.

*   **Auto-Commit**: Verify that the default behavior matches your application's expectations. Some applications rely on implicit commits for each statement.
*   **Explicit Transactions**: Test `BEGIN`, `COMMIT`, and `ROLLBACK` blocks to ensure they function as expected under load.
*   **Implicit Transactions**: Check if the database supports implicit transaction modes and how they interact with your connection pool.

Run a series of transactional tests in your staging environment. Insert, update, and delete records within explicit transaction blocks. Verify that the database maintains ACID properties even if the connection drops or an error occurs. This validation ensures that your application logic will not fail due to transaction handling differences.

## Analyze Performance Bottlenecks

Performance tuning is often the most difficult part of a database migration. Standard monitoring tools may only show instantaneous wait events, which are insufficient for diagnosing complex bottlenecks.

KingbaseES includes a performance tuning component called Kingbase Session History (KSH). This tool provides cumulative session history analysis, allowing you to identify long-term trends and persistent bottlenecks.

1.  **Enable KSH**: Activate the `sys_ksh` plugin in your target database.
2.  **Run Workload Simulation**: Execute your application's typical workload against the new database.
3.  **Generate KSH Reports**: Use the report tool to analyze session history.
4.  **Identify Top SQL**: Focus on the "TOP SQL" statements that consume the most resources.
5.  **Analyze Wait Events**: Review the cumulative wait events to identify I/O, lock, or CPU bottlenecks.

Unlike instantaneous stats, KSH provides a historical view of performance. This allows you to optimize indexes and queries based on actual usage patterns rather than guesswork. This capability is particularly valuable for complex transactional workloads where performance degradation is not immediately obvious.

## Verify High Availability Resilience

Enterprise applications cannot tolerate prolonged downtime. You must verify that your chosen database can handle failures gracefully before you cutover production traffic.

KingbaseES provides a High Availability Test Solution to verify fault tolerance in complex deployment architectures. This solution allows you to systematically validate the overall availability of the product in different scenarios.

*   **Primary/Standby Failover**: Simulate a primary node failure and verify that the standby node takes over automatically.
*   **Network Partition**: Test how the cluster handles network splits and data consistency upon recovery.
*   **Disk Failure**: Verify that the system can recover from disk errors without data loss.

Use this test solution to create a pre-cutover validation plan. This plan provides evidence that the new system is more resilient than your current setup. It also helps you define recovery time objectives (RTO) and recovery point objectives (RPO) accurately.

## Define Rollback and Cutover Strategy

No migration is without risk. You must define clear "Go/No-Go" criteria and a rollback plan before you begin the cutover process.

1.  **Define Validation Criteria**: Set specific thresholds for data integrity, performance, and transactional correctness. If any metric falls below these thresholds, you must abort the migration.
2.  **Prepare Rollback Plan**: Ensure that the source MySQL database is still accessible and that you can revert application configurations to point back to it.
3.  **Schedule Maintenance Window**: Plan the cutover during a low-traffic period to minimize user impact.
4.  **Execute Cutover**: Switch application connections to the new database.
5.  **Monitor Closely**: Watch for errors and performance issues in the first few hours of operation.

This strategy ensures that you can recover quickly if unexpected issues arise. It also provides confidence to stakeholders that the migration is controlled and reversible.

## FAQ

### Does KingbaseES 'MySQL Mode' require significant application code refactoring?

KingbaseES 'MySQL Mode' is designed to provide transparency to upper-layer applications, enabling low-cost and low-difficulty migration. It handles most SQL dialect nuances automatically. However, you should still review complex stored procedures and specific SQL modes to ensure full compatibility. It is not a zero-effort drop-in replacement, but it significantly reduces the need for manual code changes.

### How can I verify data integrity after migration from MySQL to KingbaseES?

You can verify data integrity using three main methods: MD5 digest comparison for checksums, full data comparison for row-by-row verification, and structure comparison for indexes and constraints. These methods ensure that the data has moved correctly and is consistent between the source and target systems.

### What are the hidden costs and technical risks of migrating from MySQL to an enterprise database like KingbaseES?

Hidden costs often include manual script writing, extended downtime, and post-migration tuning. Technical risks involve SQL dialect mismatches and transaction handling differences. Using automated tools like KDMS and KDTS reduces manual effort and cost. The 'MySQL Mode' and High Availability Test Solution further mitigate technical risks by ensuring compatibility and resilience before cutover.

## Related reading

- [MySQL Alternatives: Workload, Licensing, and TCO](https://www.kingbaseglobal.com/blog/tech-blog/mysql-alternatives-workload-licensing-and-tco/)
- [Evaluate MySQL Alternatives: TCO, Licensing and Migration](https://www.kingbaseglobal.com/blog/tech-blog/evaluate-mysql-alternatives-tco-licensing-and-migration/)
- [MySQL alternatives: architecture, licensing](https://www.kingbaseglobal.com/blog/tech-blog/mysql-alternatives-architecture-licensing/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
