# Converged Database for Financial Services: Evaluate HTAP | Kingbase (金仓数据库)

![Frosted glass compartments on a walnut surface holding distinct material samples for technical evaluation](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/bea112c8-d4c5-4888-8682-94909e1f5000.webp)


Malaysian financial institutions face escalating operational friction from maintaining separate siloed systems for transaction processing and real-time analytics. This article evaluates the converged database for financial services as an architectural solution to consolidate these workloads. It provides a rigorous decision framework for CTOs and architects to assess latency risks, ACID integrity, and Total Cost of Ownership (TCO) before committing to a new platform.
## Decision Framework for Converged Database Selection

Selecting a converged database for financial services requires a structured evaluation of workload requirements, stakeholder needs, and operational constraints. This framework helps buyers narrow candidates by defining clear criteria, weights, and disqualifiers before engaging in Proof of Concept (PoC) testing.

### Workload and Stakeholder Requirements

Before evaluating specific vendors, define the technical and business requirements:

*   Workload Profile: Determine the ratio of Online Transaction Processing (OLTP) to Online Analytical Processing (OLAP) queries. Financial institutions often require high-concurrency transactional throughput alongside complex analytical scans.
*   Stakeholder Matrix:
    *   DBAs/Operations: Require tools for performance tuning, resource isolation, and simplified management of a single platform.
    *   Security/Compliance: Require granular access control, encryption standards, and audit trails.
    *   Business/IT Leadership: Require reduced Total Cost of Ownership (TCO) and faster time-to-value through consolidation.

### Evaluation Criteria and Weights

Use the following weighted criteria to score candidates. Ensure all vendors are assessed against identical metrics.

| Criterion | Weight | Evidence Required | Disqualifier |
| :--- | :--- | :--- | :--- |
| **HTAP Resource Isolation** | 30% | Benchmark data showing transaction latency stability under concurrent analytical load. | Inability to maintain sub-second transaction latency during heavy analytical scans. |
| **Legacy Compatibility** | 20% | Documentation of syntax, function, and stored procedure compatibility with existing systems (e.g., Oracle, MySQL). | Significant code refactoring required for core applications. |
| **Security & Access Control** | 20% | Verification of encryption standards (at rest/in transit) and role-based/user-group-based access policies. | Lack of granular access control or audit capabilities. |
| **Operational Tooling** | 15% | Availability of performance tuning tools (e.g., session history, workload reports) and client utilities. | Absence of diagnostic tools for performance bottleneck analysis. |
| **TCO & Licensing** | 15% | Transparent licensing model and comparison of infrastructure/operational costs vs. siloed architecture. | Hidden costs for essential features or high operational overhead. |

### Decision Trade-offs

When evaluating converged databases, consider the trade-off between raw throughput and ACID compliance/resource isolation. Some solutions may offer high analytical throughput but struggle with transactional latency under mixed loads. Others may prioritize strict ACID compliance but lack advanced HTAP features. The optimal choice depends on which risk—latency spikes or data inconsistency—is less acceptable to the institution.

## Competitor Comparison

This section compares KingbaseES against other commercial converged database solutions using the criteria defined above. Note that specific version scopes and feature availability may vary by vendor and region.

| Feature | KingbaseES | Oracle Database (with In-Memory) | PostgreSQL-based HTAP Solutions (e.g., Citus, Greenplum) |
| :--- | :--- | :--- | :--- |
| **Architecture** | Converged engine with kernel-level fusion for OLTP, HTAP, and vector retrieval. | Traditional RDBMS with optional in-memory column store for analytics. | Often relies on distributed architectures or extensions for HTAP capabilities. |
| **Legacy Compatibility** | Supports Oracle, MySQL, and SQL Server compatibility modes (e.g., V009R002C013). | Native Oracle SQL compatibility. | Native PostgreSQL SQL compatibility; Oracle/MySQL compatibility may require migration tools. |
| **HTAP Performance** | Claims multi-load collaborative processing via kernel-level fusion. | In-memory column store accelerates analytics; transactional engine remains separate. | Varies by solution; some use shared-nothing architectures for parallel analytics. |
| **Security Features** | Supports transparent encryption with adapted devices and user-group-based access control. | Robust encryption, auditing, and fine-grained access control. | Varies; often relies on community extensions or enterprise editions for advanced security. |
| **Commercial Support** | Commercial enterprise software with dedicated support. | Commercial enterprise software with extensive global support. | Varies; open-source core with commercial support from vendors like EDB or others. |

Note: This comparison is based on publicly available information and vendor documentation. Specific performance metrics, compatibility levels, and security certifications should be verified through PoC testing and direct vendor engagement.

## Migration from Legacy Silos

Replacing legacy siloed systems is a complex endeavor. Financial institutions often rely on Oracle, MySQL, or SQL Server for core systems. A successful migration requires minimizing code refactoring and reducing the learning curve for DBAs.

A key evaluation criterion is the database's compatibility with existing SQL dialects. The platform should support syntax, function, and performance compatibility modes for major legacy systems. This "full-stack replacement" capability reduces the effort required to rewrite stored procedures, triggers, and complex SQL queries.

KingbaseES V009R002C013, for example, emphasizes full-stack replacement capabilities from syntax to performance compatibility. This allows organizations to migrate from Oracle or MySQL environments. However, migration complexity depends on specific application code. While syntax and function compatibility are supported, behavioral identity is not guaranteed. Organizations should assess the specific risks associated with their application code and plan for potential adjustments. The goal is to achieve a smooth transition where the new platform supports existing applications, while offering the benefits of a converged architecture.

## TCO of Consolidation vs. Silos

Maintaining separate OLTP and OLAP stacks incurs high Total Cost of Ownership (TCO). Costs include dual hardware infrastructure, separate licensing fees, and the operational overhead of managing multiple database platforms. Consolidating these workloads into a single converged engine can significantly reduce these expenses.

The following table breaks down the TCO components to consider during evaluation:

| TCO Component | Siloed Architecture (Legacy) | Converged Database Architecture |
| :--- | :--- | :--- |
| Infrastructure | Separate servers for OLTP and OLAP; duplicated storage. | Unified hardware pool; optimized resource utilization. |
| Licensing | Multiple licenses per platform (e.g., Oracle + Teradata). | Single license for combined workloads. |
| Operations | Multiple DBA teams; complex data synchronization (ETL). | Unified DBA team; real-time data availability. |
| Data Latency | Hours or days for batch ETL processes. | Real-time data availability for analytics. |

While specific TCO calculations vary by institution, the trend favors consolidation. The operational efficiency of managing a single platform often outweighs the initial migration costs. Evaluate the long-term savings in hardware, licensing, and personnel. The converged database for financial services should offer a clear path to reducing these operational burdens.

## Security and Data Residency

Financial data requires robust security measures, including encryption and strict access control. Malaysian financial institutions must comply with local data residency and regulatory standards. While specific regulatory certifications vary, the underlying security architecture must be enterprise-grade.

Key security features to evaluate include:
*   Transparent Encryption: Support for encryption at rest and in transit, often with hardware security module (HSM) integration.
*   Access Control: Granular role-based or user-group-based access policies to enforce separation of duties.
*   Auditing: Comprehensive audit trails for all database activities to support regulatory reporting.

KingbaseES supports transparent encryption with multiple adapted encryption devices and user-group-based autonomous access control policies. These features help enforce strict security standards required in the financial sector. When assessing vendors, verify that the database supports the specific encryption algorithms and access control models mandated by your institution's security policy. Regulatory compliance verification should be conducted locally to ensure alignment with Malaysian financial authorities. Specific certifications, such as those required by Bank Negara Malaysia (BNM) or compliance with the Personal Data Protection Act (PDPA), must be verified directly with the vendor, as no specific Malaysian regulatory certifications are evidenced in public documentation.

## PoC Tests for HTAP Validation

Proof of Concept (PoC) testing is essential to validate performance and consistency claims. Generic benchmarks do not reflect real-world financial workloads. Design PoC tests that simulate your institution's specific mixed workload patterns.

Recommended PoC tests include:
1.  Mixed Workload Stress Test: Run TPC-C-like transactional loads concurrently with TPC-H-like analytical queries. Measure transaction latency and query completion times.
2.  Latency Spike Analysis: Verify that analytical queries do not cause transaction latency to exceed acceptable thresholds (e.g., >100ms).
3.  ACID Integrity Check: Perform concurrent updates and scans. Verify that no data inconsistencies or deadlocks occur.
4.  Recovery Time Objective (RTO) Test: Simulate a failure scenario. Measure the time to restore service and data consistency.

Use tools like Kingbase Session History (KSH) and Kingbase Workload Report (KWR) to analyze performance bottlenecks during the PoC. These tools provide detailed session history and wait event analysis, helping DBAs tune the system for optimal performance. The decision to proceed with a vendor should be based on passing these specific, evidence-gated tests in your environment.

## Vendor Questions for PoC

When engaging with vendors, ask the following questions to clarify capabilities and limitations:
*   What specific encryption devices and standards are supported for transparent encryption?
*   How does the database handle resource isolation between OLTP and OLAP workloads under peak load?
*   What is the verified compatibility level with Oracle/MySQL stored procedures and complex queries?
*   What are the documented RPO/RTO metrics for disaster recovery scenarios?
*   Are there any known limitations or disclaimers regarding the "full-stack replacement" claim?

## Conditional Recommendation

KingbaseES is suitable for workloads requiring Oracle compatibility and HTAP convergence, provided the PoC validates resource isolation and security requirements. Institutions should verify specific encryption device support and regulatory compliance with local authorities. For organizations prioritizing strict ACID compliance and reduced TCO through consolidation, KingbaseES presents a viable option among other commercial converged databases. However, the final decision should be based on independent PoC results that confirm the system meets the institution's specific performance and security thresholds.

## FAQ

### What are the disqualifying criteria for a database in a high-availability financial environment?

Disqualifying criteria include inability to maintain ACID compliance under concurrent load, failure to meet 99.99% uptime SLAs, and lack of robust disaster recovery mechanisms (RPO/RTO). If a system cannot isolate analytical queries from transactional latency, it is unsuitable for high-frequency financial operations.

### How does a converged database reduce TCO compared to separate OLTP and OLAP infrastructures?

Converged databases reduce TCO by eliminating the need for separate hardware, licensing, and operational teams for OLTP and OLAP. They also remove the cost and latency associated with batch ETL processes, providing real-time data availability.

### What specific PoC tests validate ACID compliance and query performance under mixed workloads?

PoC tests should include concurrent TPC-C and TPC-H runs to measure latency spikes and data consistency. Verify that transaction commit times remain stable while analytical queries execute. Use performance tuning tools like KSH to analyze wait events and resource contention.

### Which security and compliance certifications are mandatory for financial data in Malaysia?

Mandatory certifications depend on specific regulatory guidelines from authorities like Bank Negara Malaysia. Institutions must verify that the database supports required encryption standards (e.g., AES-256) and access control models. Local compliance verification is essential as specific vendor certifications may vary.

### What are the common failure modes of HTAP architectures in high-concurrency banking scenarios?

Common failure modes include resource contention where analytical queries starve transactions, leading to latency spikes. Other issues include lock escalation causing deadlocks and insufficient memory for MVCC versions, leading to performance degradation. Proper resource isolation and tuning are critical to mitigate these risks.

## Related reading

- [Assess Migration Risks for Converged Financial DBs](https://www.kingbaseglobal.com/blog/tech-blog/assess-migration-risks-for-converged-financial-dbs/)
- [Oracle Migration for Financial Services: Verify TCO](https://www.kingbaseglobal.com/blog/tech-blog/oracle-migration-for-financial-services-verify-tco/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
