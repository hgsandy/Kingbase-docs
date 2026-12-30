# Deploy On-Premises Knowledge Base Database: Steps & | Kingbase (金仓数据库)

*Precision tools arranged on a walnut surface representing structured on-premises database architecture*


Deploying an **on-premises enterprise knowledge base database** requires a hybrid architecture that strictly separates structured metadata management from vector retrieval. This approach ensures data sovereignty for Malaysian enterprises while maintaining the performance needed for internal queries. The following guide details the technical steps to configure a secure, local environment using KingbaseES as the system of record.
## Prerequisites for On-Premises Infrastructure

Before initiating the installation, verify that the local infrastructure meets the hardware and operating system requirements for a production-grade deployment. KingbaseES is a commercial enterprise-grade relational database developed by China Electronics Technology Kingbase (Beijing) Technologies Inc., and it supports deployment on physical servers, cloud virtual machines, and via Docker images. The system must support Windows, Linux, and domestic Linux-based operating systems such as Kylin and UOS.

Use the following checklist to validate your environment:

*   **Processor**: Use x86_64 or domestic architectures including Hygon, Kunpeng, or Phytium. Ensure the server has a minimum of 8 cores.
*   **Memory**: Allocate at least 16 GB of RAM. Configure the `shared_buffers` parameter to 40% of the physical memory.
*   **Storage**: Implement a RAID10 array to ensure data safety. Use Solid State Drives (SSDs) for storing Write-Ahead Logging (WAL) files and data files to optimize I/O performance.
*   **Network**: Install dual Gigabit Network Interface Cards (NICs). For production environments, configure 10 Gigabit NICs to handle high-concurrency read operations.
*   **Operating System**: Ensure the OS is a supported version of Windows, a standard Linux distribution, or a domestic OS like Galaxy Kylin V10.

## Architecting the Hybrid Knowledge Topology

A robust on-premises enterprise knowledge base requires a layered architecture. KingbaseES functions as the secure system of record for structured enterprise data, such as HR records, documentation metadata, and access logs. It does not natively support vector embeddings storage or approximate nearest-neighbor (ANN) indexing for Retrieval-Augmented Generation (RAG) pipelines based on current evidence. Therefore, you must decouple the vector retrieval layer from the transactional database.

In this topology, KingbaseES stores the structured metadata that indexes and filters unstructured documents. The vector embeddings themselves are stored in a separate, dedicated vector database or a multi-model system configured for high-dimensional search. This separation ensures that the strict data residency and on-premises control requirements are maintained without compromising query latency.

The workflow operates as follows:

1.  **Ingestion**: Unstructured data is processed, and embeddings are generated.
2.  **Vector Storage**: Embeddings are stored in the external vector layer.
3.  **Metadata Indexing**: The primary keys and metadata are stored in KingbaseES.
4.  **Retrieval**: The application queries KingbaseES for metadata filtering, then uses the results to query the vector store for semantic similarity.

This design prevents the performance bottlenecks associated with monolithic databases that attempt to handle both heavy transactional loads and high-dimensional vector calculations simultaneously.

## Installing KingbaseES on Local Nodes

Deploy KingbaseES on your selected local infrastructure. The installation process varies slightly depending on whether you are using a physical server, a virtual machine, or a Docker container.

1.  **Download the Installer**: Obtain the commercial installation package for KingbaseES compatible with your specific operating system (Windows, Linux, Kylin, or UOS).
2.  **Prepare the Environment**: Ensure the `kingbase` user exists and has the necessary permissions to access the installation directory and database ports.
3.  **Execute Installation**:
    *   **Linux/Unix**: Run the installation script with elevated privileges. Follow the prompts to specify the installation path and the data directory.
    *   **Windows**: Run the `.exe` installer and follow the wizard to define the service account and data storage location.
    *   **Docker**: Pull the official KingbaseES Docker image and run the container with the appropriate volume mounts for persistent data storage.
4.  **Initialize the Cluster**: Use the provided initialization tool to create the first database instance. Define the cluster name, port, and locale settings.
5.  **Start the Service**: Enable and start the KingbaseES service to ensure it persists across reboots.

Verify that the service is running by checking the process list or attempting to connect to the default port using a client tool.

## Tuning Kernel and Configuration Files

Production stability depends on optimizing kernel parameters and database configuration files. Failure to adjust these settings can lead to runtime errors, particularly regarding shared memory and file descriptors.

### Optimizing Kernel Parameters

You must check and set kernel parameters related to the filesystem, shared memory, semaphores, and network settings. These adjustments are critical for preventing resource contention during high-concurrency operations.

1.  **Shared Memory**: Increase the maximum shared memory size to accommodate the `shared_buffers` setting (40% of physical RAM).
2.  **Semaphores**: Adjust the semaphore limits to allow the database to manage its processes and locks effectively.
3.  **File Descriptors**: Increase the maximum number of open files to handle concurrent connections and data file access.
4.  **Network**: Configure TCP keepalive settings to detect and handle stale connections promptly.

Apply these changes using the system configuration tool (e.g., `sysctl` on Linux) and consult the operating system documentation for specific validation commands.

### Configuring KingbaseES

The `kingbase.conf` file contains the primary runtime configuration for the database.

1.  **Locate the Configuration File**: Find `kingbase.conf` in the data directory of your KingbaseES installation.
2.  **Set Memory Parameters**: Ensure `shared_buffers` is set to 40% of the physical memory. Adjust `effective_cache_size` to reflect the available memory for caching.
3.  **Configure WAL Settings**: Tune Write-Ahead Logging parameters to balance durability and performance. Use SSDs for WAL storage to minimize I/O latency.
4.  **Network and Security**: Set the `listen_addresses` to the local interface or specific IP addresses. Configure `max_connections` based on your concurrency requirements.

Modifications to `kingbase.conf` parameters automatically update the control file without manual maintenance. The control file contains static information generated during database creation and configuration information from `kingbase.conf`. This synchronization ensures that the database state remains consistent with your configuration.

## Integrating Identity and Access Control

Enterprise knowledge bases require strict access control to protect sensitive internal documentation and HR records. KingbaseES supports integration with existing enterprise identity providers to enforce these policies on-premises.

1.  **Configure Authentication Methods**: Consult the KingbaseES documentation for the specific authentication configuration file and supported methods. Define authentication rules to integrate with enterprise directories or use password-based authentication.
2.  **Define Roles and Privileges**: Create database roles that map to organizational units. Assign specific privileges to these roles to restrict access to sensitive tables and views.
3.  **Enable SSL/TLS**: Configure SSL certificates to encrypt data in transit between clients and the database server. This is essential for maintaining data integrity and confidentiality within the on-premises network.
4.  **Audit Logging**: Enable audit logging to track access and modifications. This supports compliance with data protection regulations by providing a traceable record of who accessed what data and when.

## Verifying Data Integrity and Control Files

After configuration, verify that the database is operating correctly and that the control file accurately reflects the system state. This step is critical for ensuring data sovereignty and integrity.

1.  **Check Control File Consistency**: Verify that the control file contains the correct static information from creation and the latest configuration from `kingbase.conf`.
2.  **Test Connectivity**: Connect to the database using a standard client tool. Execute a standard SQL query to confirm that the server is responding and that authentication is working as configured.
3.  **Validate Configuration**: Consult the KingbaseES documentation for the appropriate configuration validation commands to ensure that all parameters are valid and that there are no syntax errors in `kingbase.conf`.
4.  **Confirm Data Residency**: Ensure that all data files and WAL logs are stored on the local RAID10 array. Verify that no data is being written to external or cloud storage locations.
5.  **Stress Test**: Run a simulated workload to verify that the `shared_buffers` setting and kernel parameters are handling the load without errors.

## Rollback Procedures for Integration Failures

If the hybrid integration fails or the database update causes instability, you must have a clear rollback procedure to restore business continuity.

1.  **Stop the Service**: Immediately stop the KingbaseES service to prevent further writes to the database.
2.  **Restore from Backup**: Use the vendor-supported backup utility to restore the database to the last known good state. Ensure the backup was taken before the configuration changes were applied.
3.  **Revert Configuration Changes**: If the failure was caused by incorrect kernel parameters or `kingbase.conf` settings, revert these files to their previous versions.
4.  **Disconnect Vector Layer**: If the vector layer integration caused issues, disconnect the application from the vector store to prevent data inconsistency.
5.  **Restart and Verify**: Start the KingbaseES service and verify that the control file and configuration are synchronized. Run the verification checks to ensure the system is stable.

## FAQ

### How to verify on-premises database compatibility with RAG workflows?

Verify compatibility by confirming that KingbaseES correctly stores and retrieves the structured metadata required for RAG pipelines. Test the integration with your external vector store to ensure that metadata filtering and semantic search queries execute within acceptable latency thresholds.

### What are the rollback procedures for failed knowledge base migrations?

Rollback involves stopping the database service, restoring the data directory from a pre-migration backup, and reverting any changes to `kingbase.conf` and kernel parameters. After restoration, verify the control file consistency and restart the service to resume operations.

### Which verification checks ensure data sovereignty in on-premises deployments?

Ensure data sovereignty by verifying that all data files, WAL logs, and backups are stored exclusively on local hardware. Confirm that the network configuration restricts external access and that SSL/TLS is enabled for all connections. Regularly audit the system to ensure no data is inadvertently transmitted to external cloud services.

## Related reading

- [Deploy On-Premises Enterprise Knowledge Base Database](https://www.kingbaseglobal.com/blog/tech-blog/deploy-on-premises-enterprise-knowledge-base-database/)
- [Evaluate Hybrid Search for Enterprise RAG](https://www.kingbaseglobal.com/blog/tech-blog/evaluate-hybrid-search-for-enterprise-rag/)
- [Assess RAG Database Migration Risks](https://www.kingbaseglobal.com/blog/tech-blog/assess-rag-database-migration-risks/)

---

[Back to index](./README.md) · [金仓数据库](../../../README.md)
