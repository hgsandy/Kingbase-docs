# Oracle Banking Replacement: Risk-First Migration | Kingbase (金仓数据库)

![Half-open industrial shutter representing controlled risk and rollback capability in banking system migration](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/4cba62cf-df77-4cb8-a48a-9488bf8f49be.webp)


Replacing Oracle in core banking systems requires a risk-first migration framework that prioritizes data integrity and regulatory compliance over simple cost reduction. This strategy identifies unsupported PL/SQL constructs, mandates parallel-run validation, and establishes explicit rollback criteria to control migration risks without promising zero downtime.
## Compatibility Assessment

Migrating core banking workloads from Oracle involves significant complexity due to proprietary extensions. KingbaseES Oracle mode maintains deep compatibility with standard SQL and PL/SQL, including packages, triggers, and anonymous blocks. It preserves Oracle data types such as NUMBER, VARCHAR2, CLOB, BLOB, and DATE. However, this compatibility is not absolute and requires rigorous verification.

Banking applications often rely on specific DBMS_* packages. While KingbaseES supports many standard DBMS_* built-ins, niche banking logic may require remediation. For example, complex scheduling or locking mechanisms might need refactoring. A detailed compatibility matrix for specific banking PL/SQL packages (e.g., DBMS_JOB, DBMS_LOCK) is required from the vendor to assess migration feasibility accurately. The migration tool KDTS assists with object definition conversion and handles standard syntax well. However, it cannot automatically rewrite complex business logic that depends on undocumented Oracle behaviors.

Developers must audit every stored procedure and identify every call to unsupported packages. Replace them with standard SQL or KingbaseES equivalents. This process requires time and is the largest source of migration effort. Do not assume 100% compatibility. Verify each package against the target version documentation.

## Parallel-Run Validation

Running Oracle and the target database simultaneously is the only way to validate data consistency. This phase, known as parallel run, allows teams to compare results before final cutover. It exposes logic gaps that unit tests miss.

The migration tool KDTS handles object and data migration. For incremental changes during the parallel run, Kingbase FlySync (KFS) provides log-based synchronization. It captures transaction logs from the source and applies them to the target. Note that KFS performance is dependent on network and hardware configuration. This keeps the two databases consistent.

Follow this validation sequence:

1. Deploy the application to both Oracle and KingbaseES.
2. Route a small percentage of live traffic to the new system.
3. Use KFS to synchronize changes from Oracle to KingbaseES.
4. Compare transaction results row-by-row.
5. Check for latency differences or data truncation.
6. Gradually increase traffic to the new system as consistency is confirmed.

This approach does not guarantee zero downtime. It reveals risks early. It allows teams to fix issues while Oracle still serves users. It is a controlled engineering process.

## Risk Control and Rollback

Migration failures can occur. Data corruption, performance degradation, or application errors may trigger a rollback. A clear rollback plan is essential for business continuity.

Define measurable thresholds before starting. If error rates exceed a set percentage, abort the cutover. If response times double, pause and investigate. These criteria must be technical and objective.

Rollback feasibility depends on your data movement strategy. If you use KFS for continuous synchronization, the target database holds recent data. You can revert application routing to Oracle quickly. Oracle retains the source of truth during the parallel run.

If you use batch-only migration, rollback is harder. You must restore Oracle from a pre-migration backup. This takes time. It may cause data loss for transactions processed during the window. Plan for this risk. Test the rollback procedure in a staging environment. Do not assume it works.

## High-Concurrency Performance

Banking systems face peak loads during transaction windows. Performance degradation during these periods is unacceptable. The replacement database must handle high-concurrency OLTP workloads.

KingbaseES uses a distributed transaction processing engine. It achieves high throughput. Single-machine TPC-C performance can exceed 2.3 million tpmC. This capacity supports heavy transaction volumes. It meets strict ACID compliance requirements.

Availability is critical. KingbaseES offers a "Dual Active + Arbitration" disaster recovery architecture. This setup provides RPO=0. It aims for RTO≈0 (second-level recovery). However, achieving this requires specific disaster recovery hardware and network configurations. It is not automatic.

Benchmark your specific workload. Generic tpmC numbers do not reflect banking logic. Test your stored procedures under load. Measure latency. Ensure the new system meets your SLA. Do not rely on vendor claims alone. Validate with your own data.

## AI-Driven Operational Risks

Operational risks increase during migration. Manual tuning and fault detection are error-prone. KingbaseES V9 introduces AI capabilities to mitigate these risks. These features target specific operational pain points.

The V9 release includes hardware fault prediction. It uses deep learning to predict failures. The accuracy is claimed at 98%. This allows proactive maintenance. It reduces unexpected downtime. However, it requires compatible hardware telemetry. It is not a software-only fix.

Query optimization is another AI feature. It generates optimal execution plans. It claims a 3-8x efficiency gain. This reduces manual DBA effort. It improves performance for complex queries. But the gain depends on workload complexity. It is not guaranteed for all SQL statements.

Security is also enhanced. SQL injection detection uses behavior analysis. It claims a 99.9% interception rate. This protects against common attacks. It requires the V9 version and enabled security modules.

These AI features reduce operational risk. They do not eliminate migration risk. They support the database team. They do not replace the need for thorough testing. Use them as tools. Verify their effectiveness in your environment.

## Multi-Load and Vector Retrieval Capabilities

KingbaseES supports multi-load processing, including OLTP, HTAP, and vector retrieval. It is important to clarify that vector retrieval is not a default feature for core transactional processing. It is available for specific workloads, such as semantic search in customer data, and requires specific configuration.

The system employs a multi-modal data fusion engine to support relational, document, and time-series data. This allows for flexible data handling but requires careful architectural planning to ensure transactional integrity is not compromised by non-relational workloads.

## Migration Cost and Readiness

KingbaseES claims to reduce user migration costs by over 70% compared to Oracle or MySQL through its syntax compatibility layer. This reduction is dependent on specific PL/SQL complexity and application architecture. Organizations should engage the vendor for a detailed Total Cost of Ownership (TCO) assessment to validate these savings.

Before proceeding with an Oracle replacement for banking, complete these steps. This checklist ensures you have addressed the primary risks.

- Audit all PL/SQL code for unsupported packages.
- Define parallel-run traffic splitting strategy.
- Configure KFS for incremental data synchronization.
- Establish technical rollback thresholds.
- Test rollback procedure in staging.
- Benchmark peak transaction loads.
- Verify hardware for AI features.
- Engage vendor for TCO assessment.

## Regulatory and Local Considerations

For organizations operating in Malaysia, regulatory compliance is a critical part of the migration assessment. KingbaseES supports standard audit trails and data security features. However, specific Bank Negara Malaysia (BNM) compliance requirements, including data residency and audit trail specifics, must be verified by the customer. KingbaseES does not provide automatic regulatory approval for BNM; customers must ensure their deployment meets local legal requirements.

## FAQ

### How do we validate application code compatibility before full cutover?

Run a parallel test with a subset of traffic. Compare results between Oracle and the target database. Use KDTS to convert objects. Manually review complex stored procedures. Fix unsupported constructs before scaling traffic.

### What are the proven rollback procedures if migration fails mid-process?

If using KFS, revert application routing to Oracle. Oracle retains the source of truth. If using batch migration, restore from a pre-migration backup. Define rollback thresholds before starting. Test the procedure in staging.

### Can the alternative database handle peak transaction volumes without performance degradation?

KingbaseES supports high-concurrency OLTP. Single-machine TPC-C can exceed 2.3 million tpmC. Validate with your specific workload. Measure latency under load. Ensure it meets your SLA. Do not assume generic benchmarks apply.

### What is the realistic timeline for parallel-run testing and validation?

Parallel run depends on data volume and code complexity. It requires sufficient time to compare results. Plan for weeks or months. It is not a quick switch. Allow time for remediation and retesting.

### How does the alternative database ensure ACID compliance for financial transactions?

KingbaseES supports standard ACID properties. It uses transaction isolation levels. It ensures data consistency. Verify this with your specific banking logic. Test under high concurrency. Confirm with your own benchmarks.

### What are the data residency and BNM compliance requirements for KingbaseES in Malaysia?

KingbaseES supports standard audit trails. Specific Bank Negara Malaysia (BNM) compliance, including data residency mandates, must be verified by the customer. The vendor does not provide automatic regulatory approval for local jurisdictions.

## Related reading

- [Diagnose Oracle Replacement Costs and Risks](https://www.kingbaseglobal.com/blog/tech-blog/diagnose-oracle-replacement-costs-and-risks/)
- [Oracle Replacement Business Case: TCO & PoC Guide](https://www.kingbaseglobal.com/blog/tech-blog/oracle-replacement-business-case-tco-poc-guide/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
