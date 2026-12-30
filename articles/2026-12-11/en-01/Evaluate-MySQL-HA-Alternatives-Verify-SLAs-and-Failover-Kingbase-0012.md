# Evaluate MySQL HA Alternatives: Verify SLAs and Failover | Kingbase (金仓数据库)

![Close-up of a workshop wall with blank instruction cards in slots, symbolizing structured technical evaluation and verification processes](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/e1365f21-f94c-4926-a5d6-1b6d132fc9cc.webp)


Enterprise architects evaluating a **high availability mysql alternative** must distinguish between technical replication and contractual support accountability. This article provides a technical framework for assessing commercial database solutions that guarantee uptime and provide expert engineering support for mission-critical transactional systems.
## The HA Accountability Gap

Replication alone does not constitute high availability for enterprise workloads. The core distinction lies in the "accountability gap" between open-source and commercial solutions. Open-source HA patterns, such as MySQL Group Replication or Galera, rely on community support for configuration advice. When a cluster fails, the enterprise bears the operational risk of resolution.

Commercial database providers offer a different model. They provide contractual uptime guarantees and dedicated engineering support. This shifts the risk from the enterprise to the vendor. The vendor owns the stack from the kernel to the cluster manager. This ownership ensures accountability for uptime and data consistency.

Architects must evaluate solutions based on this accountability. A robust strategy requires a commercially supported engine with proven failover mechanisms. It also demands rigorous data consistency guarantees and enterprise-grade support contracts. This approach ensures that the database provider is responsible for the system's availability.

## Commercial HA Architectures Compared

Commercial databases offer distinct HA architectures, primarily active-passive and active-active models. These differ significantly from open-source alternatives.

Kingbase Data Watch Cluster provides an integrated data high-reliability solution. It prevents data loss or service interruption caused by hardware failures, software bugs, natural disasters, or human operations. This architecture ensures 7*24 uninterrupted database services.

Kingbase Read/Write Cluster (KingbaseRWC) ensures high availability and data protection through physical replication. It also provides load balancing for read requests. This separation of read and write workloads improves performance and availability.

| Feature | Open-source MySQL HA | KingbaseES HA Options |
| :--- | :--- | :--- |
| Replication Type | Logical/Row-based (Group Replication) | Physical replication (KingbaseRWC) |
| Read/Write Model | Active-Active (Multi-Master) | Active-Passive / Read-Write Split |
| Primary Mechanism | Consensus-based voting | Physical log shipping |
| Support Model | Community or Enterprise Edition | Commercial vendor support |

Physical replication, as used in KingbaseRWC, synchronizes data blocks rather than SQL statements. This reduces the risk of logical inconsistencies during failover. It also simplifies the recovery process. The architecture is verified by actual projects for high availability and data protection.

## Failover Mechanics and Configuration

Failover mechanics determine how quickly a system recovers from a node failure. Commercial databases offer granular control over this process. KingbaseES provides configurable failover types and methods to manage connection restoration.

### Failover Types

Failover types define how the client handles a broken connection.

*   Session: The default type. If a user's connection is lost, the system automatically creates a new session. It does not attempt to recover the operation being performed.
*   Select: Allows queries to be re-initiated after a failure. The driver does not support partial result sets or cursor retransmission. It retrieves all data in one query.
*   None: Disables automatic failover handling for the connection.

### Failover Methods

Failover methods define how the cluster manages connections during the switch.

*   Basic: The standard method. It closes existing connections and redirects new ones.
*   Preconnect: Establishes connections to backup instances in advance. This provides faster failover but requires backup instances to support all connections from each supported instance.

### Configuration Parameters

Configuration parameters control the timing and behavior.

*   failover_delay: The time to wait between connection attempts, in seconds. If retry is specified, the delay defaults to 1 second.
*   retry: The number of times to retry the connection after a failure.

Architects should choose preconnect for latency-sensitive applications. They should choose session for applications that can tolerate transaction restarts. The select type is suitable for read-heavy workloads where query re-execution is acceptable.

## Migration and Downtime Verification

Migrating from MySQL to a commercial HA database requires careful planning to minimize downtime. KingbaseES Read/Write Cluster enables physical replication for near-zero downtime migration.

### Prerequisites

*   Target KingbaseES cluster is operational.
*   Source MySQL database is accessible.
*   Network connectivity between source and target is stable.

### Steps for Physical Replication Migration

1.  Initialize Replication: Configure the KingbaseES Read/Write Cluster to replicate from the MySQL source. This uses physical replication mechanisms.
2.  Sync Data: Allow the cluster to sync historical data. Monitor the replication lag to ensure it is decreasing.
3.  Verify Consistency: Check the replication status. Ensure the target cluster has caught up with the source.
4.  Switchover: Redirect application connections to the KingbaseES cluster. The downtime is limited to the time required for the final sync and connection switch.
5.  Post-Migration Check: Verify data integrity and application functionality.

### Verification Checklist

*   [ ] Replication lag is near zero.
*   [ ] No data loss errors in the replication logs.
*   [ ] Application connections are successfully routed to the new cluster.
*   [ ] Data consistency checks pass on the target.

This method achieves seconds to minutes of downtime during migration to different servers. It relies on the robust physical replication provided by the Kingbase Read/Write Cluster.

## Licensing and TCO Assessment

KingbaseES is a commercial database software. Its licensing model differs from open-source MySQL. Understanding this difference is crucial for Total Cost of Ownership (TCO) assessment.

### Licensing Mechanism

KingbaseES uses an electronic license.dat file. This file controls capacity, functions, and time. The certificate is loaded when the application starts. The system verifies the certificate's validity at login or other key operations.

### TCO Implications

*   Upfront Cost: Commercial licenses require an upfront investment. This covers the software and initial support.
*   Support Cost: Ongoing support contracts provide access to expert engineering. This reduces the internal engineering burden.
*   Risk Mitigation: Contractual accountability reduces the risk of prolonged downtime. This has a direct financial impact on business continuity.

Open-source MySQL may have lower upfront costs. However, the cost of internal engineering to manage complex HA clusters and resolve issues can be significant. Commercial solutions transfer this risk to the vendor. The license.dat mechanism ensures that only licensed features are accessible. This provides clear boundaries for the enterprise's investment.

## Security and Connection Validation

Security is a critical component of HA. Secure connections prevent man-in-the-middle attacks during failover. KingbaseES supports advanced SSL certificate verification modes.

### SSL Verification Modes

*   verify-ca: Verifies that the server certificate is signed by a trusted Certificate Authority (CA). It does not verify the server's hostname.
*   verify-full: Verifies both the CA signature and the server's hostname. This provides the highest level of security.

### Configuration Parameters

*   sslrootcert: Specifies the path to the SSL root certificate file.
*   sslcrl: Specifies the path to the Certificate Revocation List (CRL) file.

### Implementation Steps

1.  Generate Certificates: Create CA, server, and client certificates.
2.  Configure Server: Place the server certificate and key in the KingbaseES data directory. Configure sys_hba.conf to require SSL.
3.  Configure Client: Set the sslrootcert and sslcrl parameters in the connection string.
4.  Test Connection: Verify that the connection is established using the verify-full mode.

These modes ensure that clients connect only to the legitimate database server. This is essential for maintaining data integrity during failover events. The verify-full mode is recommended for production environments.

## FAQ

### What are the specific failover verification and rollback procedures for MySQL migration?

Verification involves checking replication lag and data consistency before switchover. Rollback requires maintaining the source MySQL database in a read-only state until the new cluster is fully verified. If issues arise, redirect connections back to the source.

### How do failover times and data durability guarantees compare between other commercial databases and open-source alternatives for critical systems?

Failover times depend on the specific HA mechanism and network conditions. Other commercial databases offer managed failover with support SLAs. Open-source alternatives provide HA solutions with varying levels of commercial support. Commercial databases like KingbaseES offer configurable failover types and methods to optimize for specific latency and consistency requirements.

### Which commercial database offers the most seamless migration path and proven HA mechanisms for transactional workloads?

KingbaseES offers a seamless migration path through its Read/Write Cluster, which uses physical replication to minimize downtime. Its HA mechanisms, including Data Watch Cluster, are verified by actual projects for high availability and data protection. The commercial support model ensures accountability for uptime and data consistency.

## Related reading

- [High Availability MySQL Alternative: TCO and Risk Analysis](https://www.kingbaseglobal.com/blog/tech-blog/high-availability-mysql-alternative-tco-and-risk-analysis/)
- [KingbaseES vs Oracle: On-Prem HA & TCO](https://www.kingbaseglobal.com/blog/tech-blog/kingbasees-vs-oracle-on-prem-ha-tco/)
- [On-Premises High Availability Oracle Alternative](https://www.kingbaseglobal.com/blog/tech-blog/on-premises-high-availability-oracle-alternative/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
