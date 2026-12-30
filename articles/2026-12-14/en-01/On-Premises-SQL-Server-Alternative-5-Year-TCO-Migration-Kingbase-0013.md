# On-Premises SQL Server Alternative: 5-Year TCO & Migration | Kingbase (金仓数据库)

*A precision screwdriver set arranged in foam cutouts, representing the technical tools and methodology for migrating from legacy SQL Server to a commercial on-premises alternative.*


Replacing legacy Microsoft SQL Server instances requires a strategic shift from rigid per-core licensing to predictable commercial support models that prioritize T-SQL compatibility, robust high availability, and verifiable vendor accountability. This evaluation examines the technical feasibility of adopting a commercially supported on-premises alternative to mitigate migration risks and control long-term infrastructure costs.
## TCO Drivers: Licensing Predictability vs. Core Costs

Enterprise architects managing legacy SQL Server deployments often face escalating licensing costs and complex compliance requirements. The traditional per-core licensing model can become unpredictable as hardware scales or virtualization layers change. A commercial on-premises alternative addresses this by offering an adaptive product pricing model that aligns costs with actual infrastructure usage.

This pricing framework supports multiple billing structures to suit different enterprise procurement needs. It includes options for cores, servers, virtual CPUs (vCPU), site licenses, and hybrid billing. This flexibility allows organizations to choose a model that best fits their hardware environment, whether they run on physical servers or virtual machines.

| Pricing Model | Description | Best Use Case |
| :--- | :--- | :--- |
| Cores | Licenses based on the number of CPU cores for database servers. | Physical server deployments with fixed hardware. |
| Servers | Licenses based on the quantity of database servers. | Environments with a stable number of physical nodes. |
| vCPU | Licenses based on the number of virtual CPUs in VM environments. | Virtualized deployments. |
| Site License | Unlimited database usage at a specified physical location or project. | Large enterprises with extensive internal usage needs. |
| Hybrid | Mixed licensing options combining different billing methods. | Complex environments with mixed physical and virtual workloads. |

This adaptive approach reduces the uncertainty associated with long-term Total Cost of Ownership (TCO). It allows procurement teams to forecast costs based on the selected billing structure. The model supports deployment on general-purpose hardware, ensuring that the licensing structure aligns with the organization's infrastructure choices.

## Migration Feasibility: T-SQL & Data Type Alignment

Migrating from SQL Server involves significant technical risk, primarily due to differences in SQL dialects and data types. A key factor in reducing migration workload is the target database's compatibility with SQL Server syntax and functions. KingbaseES has implemented a large number of features compatible with SQL Server syntax and functions. This compatibility extends to data types, supporting almost all SQL Server-specific data types.

This high level of compatibility minimizes the need for extensive application code refactoring. Developers can migrate stored procedures and queries with fewer modifications. The alignment of SQL statements and functions ensures that existing business logic remains intact during the transition.

The migration process primarily involves syntax and functional alignment for data types, SQL language, and client application programming interfaces (APIs). This approach reduces the complexity of the migration project. It allows database administrators to focus on data integrity and performance tuning rather than rewriting application code.

## HA/DR Architecture: Witness Nodes & Sharding

High availability and disaster recovery are critical for enterprise transactional processing. SQL Server Always On provides robust clustering capabilities. The commercial alternative offers distinct mechanisms for high availability and scalability, including witness nodes and sharding.

Witness nodes provide evidence of primary server unavailability during failover situations. A witness node is a normal KingbaseES instance and is not part of the streaming replication cluster. Its purpose is to provide evidence that the primary server itself is unavailable if a failover occurs. This setup enhances the reliability of the database cluster by ensuring that failover decisions are based on verified evidence.

For large-scale deployments, KingbaseES Sharding supports multi-master replication. This architecture allows for linear scalability and fault isolation. It supports relational and SQL queries across multiple shards, ensuring strong consistency and ACID transactions. The sharding solution also provides enterprise-grade partitioning, compression, security, backup, restore, and disaster recovery capabilities.

KingbaseES Sharding supports linear scalability, fault isolation, and document storage capabilities similar to other NoSQL databases, but with the added benefit of relational/SQL query support, multi-master replication, ACID transactions, and enterprise-grade features like partitioning and compression. This architecture offers a viable path for enterprises that require both relational integrity and horizontal scalability. It supports deployment on general-purpose hardware.

## License Management: Centralized Control for Scale

Large-scale client licensing scenarios require efficient management tools to reduce administrative overhead. KingbaseLAC is a client-server (C/S) software license management system designed for these environments. It allows a single installation of licenses on a server for distribution to multiple clients. This setup simplifies license installation and management.

The KingbaseLAC architecture consists of a LAC Server for license distribution and tracking, and LAC Clients (`lac_agent`) installed in the KingbaseES directory. The LAC Server performs license distribution in large-scale client licensing scenarios. By installing the required license files on the LAC server once, licenses can be distributed to multiple LAC clients.

### Prerequisites for KingbaseLAC Configuration

1.  **Access**: Administrative access to the server hosting the LAC Server and all database servers hosting KingbaseES.
2.  **Software**: KingbaseLAC Server software and KingbaseES installation directories containing the `lac_agent` component.
3.  **Network**: Network connectivity between the LAC Server and all LAC Clients on the designated license management port.
4.  **License Files**: Valid KingbaseES license files required for activation.

### Configuration Steps

1.  **Install the LAC Server**:
    *   Deploy the KingbaseLAC server on a dedicated machine.
    *   Install the required license files on this server.
    *   *Expected Output*: LAC Server service starts successfully and listens on the configured port.
    *   *Verification*: Check service status or logs for "LAC Server started".

2.  **Deploy LAC Clients**:
    *   Install the LAC client (`lac_agent`) in the KingbaseES directory on each database server.
    *   *Command Placeholder*: `To be verified with vendor: [Install lac_agent]`
    *   *Expected Output*: `lac_agent` process is running in the background.

3.  **Configure Communication**:
    *   Configure `lac_agent` to point to the LAC Server IP/Hostname.
    *   *Command Placeholder*: `To be verified with vendor: [Configure lac_agent connection]`
    *   *Expected Output*: `lac_agent` logs show successful connection to LAC Server.

4.  **Verify License Availability**:
    *   The LAC client automatically monitors and maintains license availability. It reports license status to the LAC server and requests new licenses when needed.
    *   *Verification*: Check `lac_agent` logs for "License check successful" or query the LAC Server dashboard for active clients.

5.  **Reload Licenses**:
    *   The client instructs the database to reload the license as required.
    *   *Command Placeholder*: `To be verified with vendor: [Reload license command]`
    *   *Expected Output*: Database logs confirm license reload.

### Rollback Procedure

If the LAC Server becomes unavailable or misconfigured:
1.  Stop the `lac_agent` service on all database servers.
2.  Verify that KingbaseES instances are running without license enforcement (if a grace period or fallback mode exists, as per vendor documentation).
3.  Restore the previous LAC Server configuration or switch to a backup LAC Server.
4.  Restart `lac_agent` and verify reconnection.

This centralized management reduces the risk of license expiration or mismanagement. It ensures that all database instances have access to valid licenses without manual intervention on each node.

## Hardware & Deployment: General-Purpose Flexibility

Enterprise architects often need to deploy databases on existing infrastructure. KingbaseES supports deployment on general-purpose hardware. This flexibility allows organizations to use their current servers or virtual machines without requiring specialized hardware.

The solution supports deployment on general-purpose hardware. This ensures that the database can fit into existing IT strategies. It allows for environments where workloads run on-premises.

The hardware requirements are standard for enterprise database deployments. This compatibility reduces the need for significant infrastructure upgrades. Organizations can leverage their existing investments in servers and storage.

## Migration Risk Assessment: Compatibility & Support

Migrating from SQL Server to a non-Microsoft commercial database involves technical and commercial trade-offs. The following checklist helps architects evaluate the risks and benefits of the transition.

-   **Compatibility**: Verify that the target database supports the required SQL Server syntax, functions, and data types. This minimizes application refactoring.
-   **High Availability**: Assess the HA/DR capabilities, including witness nodes and sharding. Ensure they meet the enterprise's availability requirements.
-   **Licensing**: Evaluate the adaptive pricing model. Compare it to the current per-core licensing to forecast TCO.
-   **License Management**: Check the availability of centralized license management tools like KingbaseLAC. This reduces administrative overhead.
-   **Hardware**: Confirm that the solution supports deployment on general-purpose hardware. This ensures compatibility with existing infrastructure.
-   **Vendor Support**: Verify the availability of vendor support. Ensure that the vendor provides reliable support for critical production issues.
-   **Proof of Concept**: Conduct a PoC to validate compatibility, performance, and HA/DR capabilities. This reduces migration risks.

The decision to migrate should be based on a thorough evaluation of these factors. The commercial alternative offers a viable path for enterprises seeking to reduce licensing costs and improve deployment flexibility.

### Malaysia Local Support Verification

Specific local engineering support presence and Service Level Agreements (SLAs) for critical production issues in Malaysia are not covered in this general overview. Organizations operating in Malaysia must verify the following with the local vendor:

-   [ ] Existence of dedicated local engineering teams.
-   [ ] Defined SLAs for critical production issues.
-   [ ] Response times for on-site support if required.
-   [ ] Availability of local training and certification programs.

## FAQ

### What are the hidden costs and technical risks associated with migrating from SQL Server to a new on-premises database?

Hidden costs often include application refactoring, data migration tools, and extended downtime. Technical risks involve SQL dialect differences and data type mismatches. A high compatibility level with SQL Server syntax and functions reduces these risks. Conducting a proof-of-concept (PoC) helps identify specific technical challenges before full-scale migration.

### How do the high availability and disaster recovery capabilities of alternative databases compare to our current SQL Server setup?

Alternative databases offer distinct HA mechanisms, such as witness nodes for failover evidence and sharding for multi-master replication. These features provide linear scalability and fault isolation. They support ACID transactions and strong consistency. The specific capabilities depend on the chosen architecture, such as shared-nothing or shared-disk clustering.

### Is the licensing model of the alternative database more predictable and cost-effective than SQL Server's core-based licensing?

The alternative offers an adaptive product pricing model, including cores, servers, vCPU, site licenses, and hybrid billing. This flexibility allows organizations to choose a model that best fits their infrastructure. It can provide more predictable TCO compared to rigid per-core licensing. The cost-effectiveness depends on the specific deployment size and hardware configuration.

## Related reading

- [Evaluate On-Premises SQL Server Alternatives for TCO](https://www.kingbaseglobal.com/blog/tech-blog/evaluate-on-premises-sql-server-alternatives-for-tco/)
- [Diagnose SQL Server TCO and Migration Risks](https://www.kingbaseglobal.com/blog/tech-blog/diagnose-sql-server-tco-and-migration-risks/)
- [Self-Hosted SQL Server Alternative: Migration, Licensing](https://www.kingbaseglobal.com/blog/tech-blog/self-hosted-sql-server-alternative-migration-licensing/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
