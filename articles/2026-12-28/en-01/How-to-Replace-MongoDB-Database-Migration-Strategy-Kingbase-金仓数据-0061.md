# How to Replace MongoDB Database: Migration Strategy | Kingbase (金仓数据库)

![A technical tutorial guide for database migration strategy displayed on a workshop wall with blank instruction cards](https://ewidget.top/media/5a873067cc15429b72793369.png)

Replacing a MongoDB database is a strategic evaluation of total cost of ownership and architectural compatibility, not a simple vendor swap. Enterprise architects face escalating licensing costs, vendor lock-in risks, and the technical complexity of migrating high-write, JSON/BSON workloads without breaking application logic. This analysis provides a workload-driven framework to find a commercial alternative that offers schema flexibility and transactional integrity.
## TCO Drivers Beyond Licensing

The decision to replace legacy document stores often stems from Total Cost of Ownership (TCO) pressures that extend far beyond initial licensing fees. While NoSQL databases offer flexible schema designs, enterprise deployments frequently encounter hidden costs related to scaling penalties, maintenance overhead, and vendor lock-in risks. Understanding these drivers is essential for justifying migration to a commercial SQL or hybrid database.

Legacy document databases' consumption-based or per-core licensing models can become unpredictable as data volume and write throughput increase. Organizations often face steep costs for high availability configurations, where multiple replica sets are required to ensure fault tolerance. Additionally, the cost of application refactoring to support a new data model can be substantial if the target database lacks native compatibility with document-oriented query patterns.

In contrast, commercial databases often provide more predictable licensing structures. For example, KingbaseES offers an adaptive product pricing model with options for Cores, Servers, vCPU, Site License, and Hybrid billing. This flexibility allows enterprises to align costs with their specific infrastructure, such as using vCPU-based licensing for virtualized environments or Site Licenses for unlimited usage at a specific location. This approach can significantly reduce the recurring costs associated with scaling, unlike models that charge rigidly per core regardless of utilization.

The risk of vendor lock-in also contributes to TCO. Proprietary NoSQL solutions may limit data portability, making future migrations difficult and expensive. Commercial SQL databases, while often perceived as rigid, increasingly support document-oriented features, offering a middle ground. They provide the transactional integrity and structured querying of SQL while accommodating the schema flexibility of NoSQL, thereby reducing the long-term risk and cost of being tied to a single vendor's ecosystem.

## Schema Mapping Challenges

Mapping legacy document store workloads to a relational or hybrid architecture requires careful planning to minimize application refactoring. The core challenge lies in translating schema-less BSON/JSON documents into a target database that may enforce stricter data integrity rules.

KingbaseES V9 supports a Document Database architecture that handles this transition effectively. It supports common document formats such as JSON/BSON, storing data in the form of key-value pairs and key-arrays, and supports nested documents. This capability allows enterprises to preserve the flexibility of their existing data models without rewriting application code to fit a rigid relational schema.

The migration process involves three key steps to ensure schema compatibility:

1. Utilize Document-Oriented Storage: Store existing collections as JSON/BSON documents in KingbaseES. The database engine handles key-value pairs and key-arrays natively, preserving the hierarchical structure of the original data.
2. Leverage Schema-less Design: KingbaseES supports a schema-less design where the document structure can change dynamically without pre-defining the table structure. This allows for iterative development and evolving data models, mirroring the agility of legacy document stores.
3. Handle Complex Data Types: Ensure that complex types such as arrays, nested objects, and binary data are correctly mapped. KingbaseES supports these complex data types, ensuring that no data is lost or incorrectly formatted during the migration.

This approach minimizes the need for significant application refactoring. Applications that rely on JSON query patterns can continue to function with minimal changes, as the target database understands the document structure. This reduces the development effort and testing time associated with migration projects.

## Validating JSON Query Patterns

Before committing to a full migration, it is critical to validate that the replacement database supports your specific JSON query patterns. This validation ensures that application compatibility is maintained and that performance does not degrade under load.

KingbaseES V9 provides the necessary tools to validate these patterns. It supports complex data types, such as arrays, nested objects, and binary data, which are common in legacy document store workloads. The schema-less design allows document structures to change dynamically without pre-defining the table structure, ensuring that evolving query requirements are met.

To validate JSON query patterns, follow this checklist:

- Verify Data Storage: Confirm that JSON/BSON documents are stored correctly as key-value pairs or key-arrays. Check that nested documents are preserved without flattening or data loss.
- Test Query Compatibility: Execute representative JSON queries against the test environment. Ensure that queries for nested fields, array elements, and complex objects return expected results.
- Check Schema Flexibility: Verify that new fields can be added to documents without altering the underlying table schema. This confirms the schema-less design is functioning as intended.
- Assess Performance: Monitor query execution time for complex JSON operations. Ensure that the database can handle the expected read load without significant latency.

This validation process reduces the risk of post-migration issues. By confirming that the target database can handle your specific JSON patterns, you ensure a smoother transition and maintain application stability.

## Performance Parity in High-Write Scenarios

Validating performance parity in high-write scenarios is essential for ensuring that the replacement database can handle your workload. Legacy document stores are often chosen for their high write throughput, so the target database must match or exceed this capability.

KingbaseES V9 provides high availability through a Replica Set (Replication) cluster-level architecture. This deployment method ensures automatic data replication and improved fault tolerance, which is critical for maintaining write throughput during and after migration. The cluster-level architecture allows for seamless failover, ensuring that write operations are not interrupted by node failures.

To validate performance parity, consider the following factors:

- Write Throughput: Benchmark the write operations of the target database under load. Compare the results with your current legacy document store performance metrics. Ensure that the target database can handle the expected write volume without bottlenecks.
- Indexing Efficiency: Verify that indexes are created and maintained efficiently for JSON fields. Ensure that the database can quickly locate documents based on nested fields or array elements.
- High Availability: Test the Replica Set configuration to ensure that data replication is consistent and that failover occurs seamlessly. This ensures that write operations are not lost during node failures.
- Resource Utilization: Monitor CPU, memory, and I/O utilization during high-write scenarios. Ensure that the database can scale resources efficiently to meet demand.

By validating these aspects, you ensure that the target database can handle your high-write workloads without performance degradation. This validation is crucial for maintaining application responsiveness and user satisfaction.

## Phased Migration and Rollback Strategy

A phased migration strategy is often more effective than a big-bang cutover for complex legacy document store workloads. It allows for gradual data transfer, continuous validation, and easier rollback in case of issues.

To implement a phased migration, follow these steps:

1. Assess Current Workload: Analyze the current legacy document store workload characteristics, including write throughput, JSON query patterns, and data volume. Define the migration scope and identify critical tables or collections.
2. Prepare Target Environment: Set up the KingbaseES environment with the appropriate licensing (e.g., vCPU or Site License) and high availability configuration (Replica Set). Ensure that the environment is ready to receive data.
3. Execute Phased Data Transfer: Migrate data in phases, starting with less critical collections. Validate data integrity and application compatibility after each phase. This allows for early detection of issues and reduces the risk of large-scale data loss.
4. Validate and Optimize: After each phase, validate the data and optimize queries and indexes. Monitor performance and adjust configurations as needed.
5. Cutover and Monitor: Once all data is migrated and validated, perform the final cutover. Monitor the system closely for any issues and be prepared to rollback if necessary.

Rollback Procedures:

- Identify Rollback Checkpoints: Define clear checkpoints in the migration process where a rollback can be initiated. These should be after each major data transfer phase.
- Maintain Source Data: Keep the source legacy document store data intact until the final cutover is complete and verified. This ensures that you can revert to the original state if issues arise.
- Test Rollback: Perform a test rollback during the validation phase to ensure that the process is smooth and that data can be restored correctly.

This strategy mitigates the risk of downtime and data loss. By migrating in phases, you can identify and resolve issues early, ensuring a successful transition.

## Adaptive Licensing and Deployment

Licensing costs can be a significant barrier to migration. KingbaseES offers an adaptive product pricing model that allows enterprises to choose the most cost-effective option for their infrastructure.

KingbaseES supports several licensing models:

| Licensing Model | Description | Best For |
| :--- | :--- | :--- |
| Cores | Based on the number of CPU cores for database servers. | Dedicated physical servers with fixed core counts. |
| Servers | Based on the quantity of database servers. | Environments with a fixed number of server instances. |
| vCPU | Based on the number of virtual CPUs in VM/cloud environments. | Virtualized or cloud-based deployments. |
| Site License | Unlimited database usage at a specified physical location or project. | Large-scale deployments with high data volumes. |
| Hybrid Billing | Mixed licensing, e.g., CORE for core business + Server/vCPU for edge nodes. | Complex architectures with mixed workloads. |

For large-scale deployments, KingbaseLAC simplifies license management. It is a client-server (C/S) software license management system designed for large-scale client licensing scenarios. By installing the required license files on the LAC server once, licenses can be distributed to multiple LAC clients, greatly simplifying license deployment and administration.

To deploy KingbaseLAC:

1. Install LAC Server: Install the LAC Server to perform license distribution.
2. Install LAC Client: Install the LAC Client (`lac_agent`) in the KingbaseES directory on target servers.
3. Configure Monitoring: Configure `lac_agent` to automatically monitor license availability and report status to the LAC Server.
4. Use Installation Script: Use the one-click client installation script `KingbaseLAC-VxxxRxxxCxxxBXXX-linux-clientinstall.sh` with the `-k` option to specify the Kingbase home path.

This adaptive licensing and simplified management reduce the operational overhead of database deployments. It allows enterprises to optimize costs while maintaining high availability and performance.

## FAQ

### Does the alternative database provide native support for flexible schemas, or does it require rigid schema enforcement?

KingbaseES V9 supports a schema-less design where document structures can change dynamically without pre-defining table structures. This allows for flexible schema management similar to legacy document stores.

### What are the critical failure modes when migrating high-write-throughput legacy document store collections to a relational database?

Critical failure modes include data loss during transfer, performance degradation due to inefficient JSON indexing, and application incompatibility if JSON query patterns are not supported. Validating these aspects during the PoC phase mitigates these risks.

### What is the estimated effort and risk profile for a phased migration versus a big-bang cutover?

A phased migration offers a lower risk profile as it allows for gradual validation and easier rollback. A big-bang cutover carries higher risk due to the potential for large-scale downtime and data loss if issues arise. Phased migration is generally recommended for complex workloads.

## Related reading

- [Migrate MongoDB to Enterprise DB: ACID, Security](https://www.kingbaseglobal.com/blog/tech-blog/migrate-mongodb-to-enterprise-db-acid-security/)
- [MongoDB Alternative: Enterprise TCO and Support](https://www.kingbaseglobal.com/blog/tech-blog/mongodb-alternative-enterprise-tco-and-support/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
