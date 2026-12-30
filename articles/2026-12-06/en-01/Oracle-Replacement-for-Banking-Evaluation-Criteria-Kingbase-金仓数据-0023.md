# Oracle Replacement for Banking: Evaluation Criteria | Kingbase (金仓数据库)

*Editorial still life of a walnut sorting tray with frosted glass and ceramic blocks representing database evaluation criteria*


Replacing Oracle in core banking requires a strategic evaluation framework that balances technical parity with long-term risk control. This guide provides enterprise IT decision-makers in Malaysia with a structured approach to selecting a commercial database alternative. It focuses on defining clear disqualifiers, measuring OLTP performance independently, and validating high-availability architectures through rigorous proof-of-concept testing.
## Disqualifiers for Core Banking DBs

Before evaluating technical features, establish hard disqualifiers to narrow the candidate pool. For financial institutions, the primary constraints are regulatory compliance, operational resilience, and total cost of ownership.

*   Local Support Infrastructure: Buyers must verify local support and regulatory compliance with the vendor directly. Without a verified partner network or local presence, response times during critical incidents may fail to meet banking SLAs.
*   Financial Sector Track Record: The database must have a proven history of deployment in critical financial systems. Buyers should request specific financial sector case studies from the vendor to validate stability in banking, securities, or insurance sectors.
*   Data Sovereignty Compliance: The solution must support the data residency and security standards required by local regulations. Buyers must verify that the vendor provides documentation on how their architecture and encryption modules meet these mandates.
*   Commercial Licensing Stability: Avoid solutions with unpredictable licensing models. The vendor must offer transparent, enterprise-grade commercial licensing that aligns with long-term budget planning.

## Measuring OLTP Parity Fairly

Performance parity is the most critical technical metric for core banking systems. Vendor-supplied benchmarks are often optimized for specific scenarios and may not reflect real-world transaction processing.

*   Independent TPC-C Testing: Rely on independent third-party benchmarks, such as TPC-C, which measure full-line OLTP performance. KingbaseES (KES) achieves a single-machine TPC-C performance of over 2.3 million tpmC, indicating strong raw processing power. This must be contextualized against your current Oracle baseline.
*   Real-World Transaction Latency: Conduct your own Proof of Concept (PoC) tests using your actual production data schemas and transaction mixes. Measure latency under peak concurrency conditions rather than relying on synthetic tests.
*   Concurrency Handling: Verify how the database handles high-concurrency transactions with strict ACID compliance. Test for lock contention, deadlocks, and rollback segment performance under heavy load.
*   Query Optimization: Evaluate the database’s ability to generate optimal execution plans for complex financial queries. KES V9 AI capabilities include automatic execution plan generation, which evidence suggests can improve query efficiency by 3 to 8 times.

## 5-Year TCO Calculation Model

Total Cost of Ownership (TCO) extends far beyond initial licensing. A comprehensive 5-year model must account for migration, operations, and risk mitigation.

1.  Licensing Costs: Compare perpetual vs. subscription models. Evaluate the cost of replacing Oracle’s proprietary licensing with the alternative vendor’s commercial terms.
2.  Migration Professional Services: Factor in the cost of external consultants and internal engineering hours for data migration, code refactoring, and testing. KES reduces migration costs by over 70% through deep compatibility with Oracle and MySQL.
3.  Retraining and Adoption: Budget for training DBAs and developers on the new syntax, administration tools, and operational procedures.
4.  Operational Overhead: Include costs for hardware, storage, network, and ongoing maintenance. High-availability architectures may require additional nodes, impacting infrastructure costs.
5.  Risk Mitigation: Allocate reserves for potential migration delays, performance tuning, and contingency planning. A structured PoC phase helps identify these risks early, reducing the likelihood of costly overruns.

## HA/DR Architecture Verification

Financial systems require near-zero data loss and minimal recovery time. Evaluate the candidate’s High Availability (HA) and Disaster Recovery (DR) architecture against these strict requirements.

| Architecture Feature | Requirement | Verification Method |
| :--- | :--- | :--- |
| Recovery Point Objective (RPO) | RPO = 0 (Zero Data Loss) | Test synchronous replication or distributed transaction commit mechanisms under failover conditions. |
| Recovery Time Objective (RTO) | RTO ≈ 0 (Second-Level Recovery) | Simulate node failure and measure time to service restoration. |
| Data Integrity | Strict ACID Compliance | Verify transaction atomicity and consistency across distributed nodes during network partitions. |
| Encryption Support | Hardware/Software Encryption | Validate compatibility with local encryption devices and ensure performance impact is minimized. |

Look for architectures that support "dual-active + arbitration" models. KES employs a 'dual-active + arbitration' disaster recovery architecture that achieves RPO=0 and RTO≈0 (second-level recovery), ensuring business continuity. Additionally, verify support for user-group-based access control and adaptation to multiple encryption devices to meet specific security mandates.

## PL/SQL Migration Risk Assessment

Migrating complex Oracle PL/SQL code is a primary source of project failure. The risk lies not just in syntax translation, but in preserving business logic and performance characteristics.

*   Syntax Compatibility Layer: The database must offer a robust compatibility layer that supports Oracle PL/SQL constructs. KES uses a syntax compatibility layer to support Oracle, MySQL, and SQL Server. Full-stack compatibility, from syntax to function, reduces the need for extensive code refactoring.
*   Logic Verification: Automated tools can assist in translation, but manual verification of complex business logic is essential. Test cases must cover all critical financial workflows.
*   Performance Parity Post-Migration: PL/SQL functions often contain embedded logic that affects performance. Ensure the new database can execute these functions with comparable or better efficiency. AI-driven performance tuning can help identify and optimize slow-running queries automatically.
*   Security and Access Control: Verify that the migration process preserves existing security policies. The target database should support granular access controls, such as user-group-based policies, to maintain data security standards.

## PoC Tests for Decision Making

A structured Proof of Concept (PoC) is the final gate before procurement. Use the following checklist to validate the candidate against your specific requirements.

*   [ ] Performance Benchmark: Run your top 20 most critical queries under peak load. Compare latency and throughput against the Oracle baseline.
*   [ ] Migration Feasibility: Perform a pilot migration of a non-critical but complex module. Measure the effort required for code adaptation and data loading.
*   [ ] HA/DR Failover Test: Simulate a primary node failure. Verify that the secondary node takes over with zero data loss and minimal downtime.
*   [ ] Security Validation: Test SQL injection detection and blocking capabilities. Verify that access control policies function as expected under concurrent user loads.
*   [ ] Operational Monitoring: Assess the ease of monitoring and troubleshooting. Verify that AI-based operational tools can predict hardware faults and optimize performance automatically.
*   [ ] Support Responsiveness: Engage the vendor’s support team during the PoC. Evaluate their technical expertise and response time to critical issues.

## FAQ

### What are the key performance and compliance criteria for selecting a non-Oracle database for core banking?

Key criteria include independent TPC-C performance metrics, strict ACID compliance under high concurrency, RPO=0 and low RTO in HA/DR architectures, and documented support for local data sovereignty and encryption standards.

### How does the TCO of migrating from Oracle to alternatives compare over a 5-year period?

TCO includes licensing, migration professional services, retraining, and operational overhead. While initial migration costs can be significant, deep syntax compatibility can reduce migration effort by over 70%. Long-term savings depend on avoiding escalating Oracle licensing fees and leveraging efficient AI-driven operations.

### What are the common failure modes and risks in migrating complex Oracle PL/SQL code to alternative databases?

Common risks include syntax incompatibility, logic errors in complex stored procedures, and performance degradation due to inefficient execution plans. Mitigation requires a robust compatibility layer, extensive pilot testing, and AI-assisted performance tuning.

### Which databases offer proven high availability and disaster recovery solutions for financial institutions?

Look for databases with "dual-active + arbitration" architectures that achieve RPO=0 and second-level RTO. Verify these claims with independent benchmarks or case studies from financial deployments.

### What evidence is required to verify a vendor's capability in handling high-concurrency banking workloads?

Required evidence includes independent TPC-C benchmarks, case studies from financial sector deployments, successful PoC results demonstrating performance parity, and documentation of local support infrastructure.

## Related reading

- [Oracle Banking Replacement: TCO, ACID, and Migration](https://www.kingbaseglobal.com/blog/tech-blog/oracle-banking-replacement-tco-acid-and-migration/)
- [Oracle Replacement Business Case: TCO & PoC Guide](https://www.kingbaseglobal.com/blog/tech-blog/oracle-replacement-business-case-tco-poc-guide/)
- [Diagnose Oracle Replacement Costs and Risks](https://www.kingbaseglobal.com/blog/tech-blog/diagnose-oracle-replacement-costs-and-risks/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
