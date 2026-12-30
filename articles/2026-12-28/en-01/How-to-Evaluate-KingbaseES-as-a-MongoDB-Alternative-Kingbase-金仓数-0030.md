# How to Evaluate KingbaseES as a MongoDB Alternative | Kingbase (金仓数据库)

![Validation stamp and blank test sheet under morning window light](https://ewidget.top/media/0df268b315e80623cdc0eba7.png)

Replacing MongoDB with an enterprise-grade relational database like KingbaseES requires a fundamental shift from schema-less document storage to structured relational modeling, prioritizing data integrity and transactional consistency over raw write speed, while leveraging commercial support to mitigate migration risks.

This evaluation addresses the specific problem of evaluating commercial database replacements for MongoDB to address licensing costs, support requirements, or specific performance needs in high-volume transactional environments.
## Prerequisites

Before evaluating KingbaseES as an alternative to legacy document stores, ensure the following environment and tools are available:

*   **Target Environment**: A server or virtual machine with KingbaseES installed.
*   **Licensing Tools**: KingbaseLAC components (LAC Server and `lac_agent`) if deploying in a large-scale client licensing scenario.
*   **Migration Tools**: An ETL (Extract, Transform, Load) tool capable of extracting data from the source document database and loading it into KingbaseES.
*   **SQL Client**: A command-line or GUI SQL client to execute verification queries.
*   **Source Data**: A representative subset of the source document database (e.g., BSON/JSON collections) for Proof of Concept (PoC) testing.

## Licensing & TCO: Core vs. Node Models

The primary driver for evaluating an alternative to legacy document stores is often the total cost of ownership (TCO) and the rigidity of licensing models. Legacy commercial databases often employ rigid, per-core pricing structures that scale linearly and expensively with hardware expansion. For instance, Oracle charges tens of thousands of dollars per CPU core and requires a 22% annual maintenance fee, which must be paid retroactively if service is suspended. This model creates significant financial risk, especially during virtualization or supply chain disruptions.

KingbaseES offers a commercial licensing model with flexible pricing structures for diverse deployment needs. This adaptive product pricing model allows enterprises to select the most cost-effective metric for their infrastructure.

| Licensing Metric | Description | Best Use Case |
| :--- | :--- | :--- |
| Cores | Number of CPU cores for database servers. | Bare-metal deployments with fixed hardware. |
| Servers | Quantity of database servers. | Traditional on-premise clusters. |
| vCPU | Number of virtual CPUs in VM/cloud environments. | Cloud-native or virtualized deployments. |
| Site License | Unlimited database usage at a specified physical location/project. | Large-scale internal projects with unlimited scaling needs. |
| Hybrid Billing | Mixed licensing (e.g., CORE for core business + Server/vCPU for edge nodes). | Hybrid architectures with central and edge components. |

For large-scale deployments, KingbaseLAC (License Access Control) simplifies license installation and management. KingbaseLAC is a client-server (C/S) software license management system designed for large-scale client licensing scenarios. It enables a single installation of licenses for distribution to multiple clients, significantly improving license security and utilization.

The system consists of a LAC Server and a LAC Client (`lac_agent`). The LAC Server performs license distribution, while the `lac_agent` must be installed in the KingbaseES directory to work. Once configured, `lac_agent` automatically monitors and maintains license availability, reports license status to the LAC server, requests new licenses when needed, and instructs the database to reload the license as required.

To deploy the client, KingbaseLAC provides a one-click client installation script: `KingbaseLAC-VxxxRxxxCxxxBXXX-linux-clientinstall.sh`. The script usage is:

```bash
KingbaseLAC-VxxxRxxxCxxxBXXX-linux-clientinstall.sh -k db_path
```

Key options include:
*   `-k/--kingbase-home`: Kingbase path to install to.
*   `-f/--force`: Force installation.
*   `--skip-conf`: Keep original configuration file during forced installation.
*   `-V/--version`: Print version.
*   `-h/-?/--help`: Print help.

This centralized management contrasts with the decentralized or per-node licensing often found in other commercial databases, reducing administrative overhead in large enterprise environments.

## Architecture: Relational vs. Document Store

The technical shift from a document store to KingbaseES involves moving from a native document store to a relational database that supports semi-structured data. Document stores like MongoDB typically store data as BSON documents, offering schema flexibility out of the box. KingbaseES, being a relational database, requires a structured schema for its primary tables. However, it supports JSONB columns, allowing it to store and query JSON data alongside structured relational data.

This architecture does not support a drop-in replacement. Developers must map the source document's nested structures to KingbaseES's hybrid relational/JSONB model. This requires schema mapping and application logic adjustments.

| Feature | Legacy Document Store | KingbaseES |
| :--- | :--- | :--- |
| Primary Data Model | Document (BSON) | Relational (SQL) + JSONB |
| Schema Enforcement | Flexible/Schema-less | Strict (with JSONB flexibility) |
| ACID Transactions | Supported (with limitations) | Full ACID Compliance |
| Query Language | Document Query Language | SQL |
| Semi-structured Data | Native | JSONB Columns |

KingbaseES uses JSONB to store binary JSON. This approach provides the flexibility needed for semi-structured data while maintaining the integrity and performance benefits of a relational engine. The trade-off is that application code must be adapted to use SQL and JSONB functions instead of the source database's native document operations. Specific JSONB indexing and querying performance characteristics should be verified against vendor documentation for the specific KingbaseES version in use.

## Migration Strategy: JSON/BSON to Relational

Migrating from a document store to KingbaseES requires a structured approach to data transformation. Since specific migration commands and tools vary by source system, this section outlines a vendor-neutral procedural framework for evaluation and execution.

1.  **Assess Data Structure**: Analyze source collections to identify nested documents, arrays, and varying schemas. Determine which fields are frequently queried and which are rarely accessed.
2.  **Design Hybrid Schema**: Create KingbaseES tables with a combination of structured columns (for indexed, frequently accessed fields) and JSONB columns (for semi-structured or infrequently accessed data).
3.  **Extract and Transform (ETL)**: Extract data from the source document database. Transform the BSON/JSON documents into the designed KingbaseES schema. This may involve flattening nested documents or splitting them into related tables.
4.  **Load Data**: Load the transformed data into KingbaseES. Use bulk load utilities for large datasets to ensure performance.
5.  **Validate Data Integrity**: Compare record counts, checksums, and sample data between the source and KingbaseES. Ensure all JSONB fields are correctly parsed and queryable.
6.  **Application Adaptation**: Update application code to use SQL queries and KingbaseES JSONB functions. Implement connection pooling and transaction management suitable for a relational database.
7.  **Proof of Concept (PoC)**: Conduct a PoC with a subset of production data to validate performance, query speed, and application compatibility before full-scale migration.

This process emphasizes the need for careful planning and testing. Rushing the migration without a PoC can lead to significant performance degradation and data integrity issues.

## Verification

After migration, verify data integrity and functionality using the following SQL queries. Note that specific JSONB operators may vary; consult KingbaseES documentation for exact syntax.

**1. Verify Record Counts**
Ensure the total number of records in KingbaseES matches the source.
```sql
SELECT count(*) FROM target_table;
```

**2. Validate JSONB Data Presence**
Check that JSONB fields are populated and not null.
```sql
SELECT count(*) FROM target_table WHERE jsonb_field IS NOT NULL;
```

**3. Test JSONB Querying**
Verify that specific JSONB queries return expected results.
```sql
SELECT * FROM target_table WHERE jsonb_field @> '{"key": "value"}';
```

**4. Check Schema Compliance**
Ensure that structured columns adhere to defined constraints.
```sql
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'target_table';
```

## Performance Validation: High-Volume Transactions

Enterprises evaluating an alternative to legacy document stores often worry about performance, particularly in high-volume transactional environments. Document stores are often known for horizontal scalability and write speed. KingbaseES, however, relies on vertical scaling and ACID compliance for performance.

KingbaseES has been proven in high-volume, national-level payment hubs. The Beijing Public Transit Smart Card Clearing & Settlement Platform adopted KingbaseES at scale to replace Oracle. The platform handles 15M+ daily transactions with 16M+ overnight batch processes. It manages 1,600+ data tables, 12.3TB static data, and 40,000,000+ daily incremental records.

This case study demonstrates KingbaseES's capability to handle massive transaction volumes and large datasets. It builds national-level payment hub capabilities, indicating robust performance and reliability. While document stores excel in horizontal scaling, KingbaseES offers comparable throughput for centralized, high-integrity transaction processing. Enterprises should benchmark their specific workloads to ensure KingbaseES meets their performance requirements, especially for read-heavy or complex analytical queries that benefit from SQL optimization.

## Enterprise Support & License Management

Enterprise support SLAs are a critical factor in database selection. KingbaseES provides enterprise-class support as part of its commercial offering.

KingbaseLAC simplifies license management for large-scale deployments, which is a key differentiator for enterprises with many nodes. The LAC Server and `lac_agent` work together to ensure license availability and compliance. This centralized management reduces the risk of license violations and simplifies audits.

Specific details about KingbaseES commercial support SLAs and regional support scope are not confirmed in the provided evidence. Enterprises should contact Kingbase directly to obtain specific SLA details and regional support availability. The presence of KingbaseLAC, however, indicates a mature licensing infrastructure designed for enterprise environments.

## Rollback & Failure Mitigation Plan

A robust rollback plan is essential for any database migration. This checklist outlines the verification steps and rollback procedures if the migration from a document store to KingbaseES fails or underperforms.

*   **Pre-Migration Backup**: Ensure full backups of source data and application code are available.
*   **Data Integrity Check**: Verify that all data has been successfully migrated to KingbaseES. Check for missing records, corrupted JSONB fields, or schema mismatches.
*   **Performance Benchmark**: Compare query response times and transaction throughput between the source and KingbaseES. Identify any significant performance degradation.
*   **Application Compatibility**: Test all application functions that interact with the database. Ensure that SQL queries and JSONB operations work as expected.
*   **Rollback Triggers**: Define clear triggers for rollback, such as:
    *   Data inconsistency > 0.01%.
    *   Query response time > 2x baseline.
    *   Application errors > 1% of requests.
*   **Rollback Procedure**:
    1.  Stop application writes to KingbaseES.
    2.  Revert application configuration to point back to the source database.
    3.  Verify source data integrity.
    4.  Resume application operations.
    5.  Analyze the root cause of the failure before attempting migration again.

This plan ensures that any issues during migration can be quickly mitigated, minimizing business disruption.

## FAQ

### Does KingbaseES support native document storage like legacy document stores, or is schema mapping required?

KingbaseES does not support native document storage like legacy document stores. It uses JSONB columns to store semi-structured data within a relational schema. Schema mapping and application logic adjustments are required to adapt from the document model to KingbaseES's hybrid relational/JSONB model.

### How does KingbaseLAC simplify license management for large-scale deployments?

KingbaseLAC is a client-server license management system that supports single installation and distribution to multiple clients. It uses a LAC Server and `lac_agent` clients to automatically monitor license availability, report status, and reload licenses, significantly reducing administrative overhead in large-scale deployments.

### What is the rollback plan if the migration fails or performance benchmarks are not met?

The rollback plan involves stopping writes to KingbaseES, reverting application configuration to the source database, verifying source data integrity, and resuming operations. Rollback triggers include data inconsistency, significant performance degradation, or high application error rates. Pre-migration backups are essential for a successful rollback.

## Related reading

- [Evaluate MongoDB Alternatives: TCO](https://www.kingbaseglobal.com/blog/tech-blog/evaluate-mongodb-alternatives-tco/)
- [MongoDB Alternative: Enterprise TCO and Support](https://www.kingbaseglobal.com/blog/tech-blog/mongodb-alternative-enterprise-tco-and-support/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
