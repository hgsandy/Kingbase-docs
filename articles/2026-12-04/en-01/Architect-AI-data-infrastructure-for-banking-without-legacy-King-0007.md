# Architect AI data infrastructure for banking without legacy | Kingbase (金仓数据库)

![A close-up of a leather-bound ledger with a brass seal, illustrating the foundational integrity required for banking data infrastructure.](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/15dd8946-0a7e-4bb6-b9fd-b6db446c9b22.webp)


Building an AI data infrastructure for banking requires moving beyond legacy silos to establish a governed transactional foundation that feeds validated data to external vector retrieval layers. This approach ensures strict compliance and data integrity while enabling low-latency AI inference.
## The Transactional-AI Split-Brain Risk

Malaysian banks face a critical bottleneck when deploying AI-driven use cases like fraud detection or credit scoring. The core problem is the "split-brain" risk: the conflict between maintaining ACID compliance for transactional integrity and meeting the high-throughput, low-latency requirements of vector retrieval for AI models. Legacy core banking systems are designed for consistency, not the real-time, high-volume ingestion needed for modern machine learning pipelines.

When banks attempt to integrate heterogeneous data sources—core banking transactions, CRM records, and unstructured documents—into a single AI pipeline, data drift becomes a significant risk. Legacy systems often lack the native capabilities to support the hybrid retrieval (vector + metadata filtering) required for effective semantic search. This fragmentation leads to poor data quality for model training and increased latency in real-time inference.

Regulatory compliance adds another layer of complexity. Bank Negara Malaysia (BNM) guidelines on technology risk management emphasize the need for robust data governance, security, and availability. Feeding AI models from siloed legacy systems without a unified governance framework creates compliance risks. Data sovereignty requirements mean that sensitive financial data must be handled with strict access controls and lineage tracking, which are difficult to maintain across disparate systems.

The cost of this fragmentation is high. Maintaining separate legacy silos while building parallel AI pipelines results in duplicated efforts and operational overhead. The lack of a unified foundation leads to inconsistent data views, causing models to make decisions based on outdated or conflicting information. This undermines the reliability of AI-driven decisions and increases the total cost of ownership (TCO).

## Architecting for Governance-First Retrieval

Effective AI data infrastructure in banking is not about replacing the system of record with a vector database. It is about establishing a robust, governed transactional layer that seamlessly feeds and validates data for external or integrated vector retrieval layers. This architecture separates the "System of Record" from the "System of Intelligence," ensuring that compliance and data integrity are maintained at the source.

The first step is to define clear roles for each component in the data stack. The transactional database serves as the trusted source of truth for structured financial data. It handles high-volume transactional data ingestion with strict ACID compliance. The vector retrieval layer, which may be a specialized vector database or a hybrid search engine, handles semantic search and embedding generation. This separation prevents vendor lock-in and allows banks to choose the best tool for each specific function.

Metadata filtering and access control must be enforced at the transactional layer. By applying governance rules early in the pipeline, banks ensure that only authorized data is exposed to AI models. This approach aligns with BNM's emphasis on data security and privacy. It also simplifies the audit trail, as all access to sensitive data is logged and controlled at the source.

Integration with existing legacy core banking systems is a key consideration. Many banks rely on proprietary or older relational databases that may not natively support modern AI workloads. A migration or integration strategy must account for syntax compatibility and data migration complexity. Tools that support compatibility modes can ease the transition, allowing banks to modernize their data foundation without a complete rewrite of existing applications.

## Implementation Readiness Evaluation Framework

Before embarking on an AI infrastructure transformation, banks must evaluate their current data architecture. This assessment should focus on the readiness of the transactional layer to support AI workloads. Key metrics include query latency, high availability (HA) capabilities, and syntax compatibility with modern application frameworks.

A robust transactional foundation must support high availability and performance under heavy loads. Online cluster expansion capabilities are essential for scaling without disrupting ongoing banking operations. The ability to monitor business metrics during expansion ensures that service continuity is maintained. These features are critical for banks that require high availability for core systems.

Syntax compatibility is another crucial factor. Many legacy banking applications are built on Oracle syntax. A database that supports Oracle-compatible modes during initialization can significantly reduce the effort required to modernize the underlying data layer. This compatibility allows banks to leverage existing codebases while upgrading the database engine to a more modern, AI-Ready platform.

Installation and operational complexity also play a role in readiness. A commercial enterprise-grade database should provide clear deployment paths and require standard security practices, such as non-root user permissions and specific environment variable configurations. These factors contribute to a stable and secure operational environment, which is a prerequisite for reliable AI data pipelines.

## TCO Analysis: Legacy ETL vs. Unified Foundation

The total cost of ownership for AI data infrastructure involves more than just licensing fees. It includes the operational overhead of maintaining legacy ETL pipelines, the cost of data inconsistency, and the risk of regulatory non-compliance. Comparing the TCO of maintaining fragmented silos against a unified, governed transactional layer reveals the long-term value of modernization.

| TCO Component | Legacy Silos Approach | Unified Foundation Approach |
| :--- | :--- | :--- |
| **Licensing** | Multiple licenses for disparate systems (legacy DB, ETL tools, vector stores). | Consolidated licensing for a primary transactional database and specialized AI components. |
| **Operational Overhead** | High. Managing multiple data formats, schemas, and integration points. | Lower. Centralized governance and a single source of truth reduce management complexity. |
| **Data Quality & Drift** | High risk. Manual ETL processes lead to inconsistencies and delayed updates. | Lower risk. Automated, governed pipelines ensure data freshness and consistency. |
| **Compliance & Audit** | Complex. Tracing data lineage across silos is difficult and error-prone. | Streamlined. Centralized access control and metadata management simplify audits. |
| **Migration & Integration** | High cost. Continuous integration with evolving AI models requires frequent updates. | Lower cost. A stable foundation allows AI models to be updated without changing the data layer. |

Data residency and localization requirements in Malaysia add specific variables to the TCO model. Banks must ensure that their data infrastructure complies with local regulations. A unified foundation that supports high availability can help meet these requirements more efficiently than a fragmented approach.

The cost of inaction is also significant. As AI use cases expand, the burden on legacy systems increases. Performance degradation and compliance risks can lead to operational disruptions and reputational damage. Investing in a modern, governed transactional foundation mitigates these risks and provides a scalable platform for future AI innovation.

## RAG Limitations in Regulated Environments

Retrieval-Augmented Generation (RAG) is a common architecture for banking AI applications. However, it introduces specific challenges in highly regulated environments. Key concerns include index freshness, retrieval latency, metadata filtering, and access control. Understanding these limitations is crucial for designing a resilient AI data infrastructure.

Index freshness is a critical issue. Vector embeddings must be regenerated when the underlying source data changes. In a banking context, where data changes frequently, maintaining a fresh and accurate vector index requires robust automation. Delays in index updates can lead to AI models retrieving outdated information, resulting in incorrect decisions.

Retrieval latency is another constraint. Hybrid retrieval, which combines vector similarity search with metadata filtering, can be computationally intensive. Banks require low-latency responses for real-time use cases like fraud detection. The architecture must be optimized to minimize the time between data ingestion and retrieval.

Access control is paramount. AI models must only access data that the user is authorized to see. Vector databases often lack fine-grained access control mechanisms. Therefore, it is essential to enforce access control at the source, in the transactional database, before data is embedded and indexed. This ensures that sensitive financial data is protected throughout the retrieval process.

KingbaseES serves as the trusted transactional foundation in this architecture. It is a commercial, enterprise-grade relational database developed by CETC Kingbase. It is not a vector database and does not provide native vector search capabilities. Its role is to provide high-integrity, governed data that can be securely fed to external vector retrieval layers. This clear separation of concerns ensures that the transactional system remains stable and compliant, while the AI layer handles the specific requirements of semantic search.

## Implementation Case Studies: Contextual Performance

To understand the value of a modernized transactional foundation, it is useful to examine verified case studies from other sectors. These examples demonstrate how upgrading the underlying database can improve performance and operational efficiency. However, it is important to note that these cases are from industrial and medical contexts, not direct banking fraud detection benchmarks.

At FAW (First Automobile Works), KingbaseES was used to replace legacy database systems. The fusion engine reduced system query response times from seconds to milliseconds. This performance improvement enabled real-time fault warning and precise remote control in an industrial setting. The key takeaway is that a high-performance transactional layer can significantly reduce latency for time-sensitive applications.

Similarly, at Changde Second People's Hospital, KingbaseES supported over 30 core hospital systems. This integration reduced patient waiting time by 20%. The case highlights the ability of the database to handle high-volume, heterogeneous workloads while maintaining stability. For banking, this suggests that a unified foundation can improve the responsiveness of customer-facing applications and internal processes.

These cases illustrate the benefits of a modernized data foundation: reduced latency, improved stability, and better support for diverse workloads. For Malaysian banks, the implication is that investing in a robust transactional layer can provide the necessary performance and reliability to support AI-driven applications. The specific metrics from FAW and Changde Hospital should be used as a reference for potential improvements, but banks must conduct their own performance validation in their specific environment.

## FAQ

### What are the measurable trade-offs between building a custom data lakehouse vs. adopting a managed vector database for banking AI?

A custom data lakehouse offers flexibility but requires significant engineering resources to build and maintain governance, ETL pipelines, and integration layers. A managed vector database offers ease of use but may lack the deep transactional integrity and fine-grained access control required for core banking data. The trade-off is between control/customization and operational simplicity.

### How can banks quantify the improvement in model accuracy and latency after migrating from siloed legacy systems to a unified AI data infrastructure?

Banks should establish baseline metrics for model accuracy (e.g., precision, recall) and inference latency before migration. Post-migration, these metrics should be measured under identical workload conditions. The improvement is quantified by comparing the new metrics against the baseline, accounting for variables such as data freshness and volume.

### What are the critical failure modes and limitations when implementing Retrieval-Augmented Generation (RAG) in highly regulated banking environments?

Critical failure modes include index staleness (outdated embeddings), retrieval latency exceeding SLA requirements, and access control gaps where sensitive data is exposed to unauthorized users. Limitations also include the difficulty of maintaining data lineage across vector and transactional systems and the risk of model drift due to inconsistent data quality.

### Which baseline metrics should be established before migration to accurately assess the ROI of AI data infrastructure upgrades?

Key baseline metrics include current query response times, data ingestion latency, ETL pipeline failure rates, and the cost of maintaining legacy integration layers. Additionally, baseline model performance metrics (accuracy, latency) should be recorded. These metrics provide a reference point for measuring the impact of the new infrastructure.

### How does data residency compliance in Malaysia impact the choice of cloud vs. on-premise AI data infrastructure?

Data residency compliance requires that sensitive financial data remains within Malaysia's jurisdiction. This may limit the use of public cloud services that do not offer local data centers or may require specific encryption and access control measures. Banks must evaluate infrastructure options based on their ability to meet these regulatory requirements, often favoring on-premise or hybrid solutions with strict governance controls.

## Related reading

- [Build Hybrid AI Data Infrastructure for Banking](https://www.kingbaseglobal.com/blog/tech-blog/build-hybrid-ai-data-infrastructure-for-banking/)
- [AI Data Infrastructure: KingbaseES vs Vector DBs](https://www.kingbaseglobal.com/blog/tech-blog/ai-data-infrastructure-kingbasees-vs-vector-dbs-2/)
- [AI Application Data Infrastructure Explained](https://www.kingbaseglobal.com/blog/tech-blog/ai-application-data-infrastructure-explained-4/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
