# 3步掌握金仓数据库KES在K8s中的Helm Chart部署配置详解

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你是否曾面对 Kubernetes 中数据库部署的复杂性感到头疼？在传统运维中，数据库的安装、配置、备份往往依赖手工操作，而在容器化环境中，如何确保 KingbaseES 实例的状态管理、存储挂载和网络连通性成为新的技术挑战。

当业务需要从单体架构向云原生架构演进时，如何快速、标准化地交付金仓数据库实例，同时保证高可用和数据安全性，是每一位架构师和运维工程师必须跨越的门槛。

## 为什么选择 Helm 管理金仓数据库？

在 Kubernetes 生态中，Helm 被称为“包管理器”，它允许你像安装软件包一样部署应用。对于数据库这种有状态应用，Helm Chart 提供了一套标准化的描述方式，定义了副本数量、资源限制、持久化存储卷（PV）以及初始化脚本等关键配置。

相比手动编写 YAML 文件，Helm 的优势在于版本控制、模板复用和一键升级。对于金仓数据库而言，使用 Helm Chart 部署意味着你可以将复杂的集群配置抽象为简单的参数，从而降低运维门槛，提升交付效率。

## 核心概念：KingbaseES Helm Chart 的关键组件

在深入实践之前，我们需要理解 Helm Chart 中几个核心概念在数据库部署中的映射关系。

<strong>1. Deployment 与 StatefulSet</strong>
数据库通常使用 `StatefulSet` 而非 `Deployment` 来管理，因为数据库需要固定的网络标识和稳定的持久化存储。`StatefulSet` 确保每个 Pod 拥有唯一的名称（如 `kes-0`, `kes-1`），这对于主备集群中的节点识别至关重要。

<strong>2. Persistent Volume Claim (PVC)</strong>
数据库的数据文件必须持久化。Helm Chart 通过 PVC 自动请求存储资源，确保即使 Pod 重启或迁移，数据依然保留。

<strong>3. ConfigMap 与 Secret</strong>
敏感信息（如数据库密码）应存储在 `Secret` 中，而配置参数（如 `kingbase.conf` 的部分设置）可存储在 `ConfigMap` 中。这种分离提高了安全性和可维护性。

<strong>4. Init Container</strong>
在数据库主容器启动前，`Init Container` 可用于执行初始化脚本，如创建表空间、初始化数据库实例或执行迁移脚本。

## 第一步：环境准备与 Chart 获取

在开始部署之前，你需要确保 Kubernetes 集群环境就绪，并准备好金仓数据库的 Helm Chart 包。

首先，确认你的 Kubernetes 集群版本与金仓数据库的兼容性。目前，主流版本支持在主流的 Linux 发行版上运行。

其次，获取 Helm Chart。电科金仓通常提供官方维护的 Chart 包，或者你可以基于开源模板进行定制。如果你使用的是金仓提供的官方支持包，可以通过以下命令添加仓库：

```bash
helm repo add kingbase https://charts.kingbase.com.cn
helm repo update
```

*事实锚点：根据金仓官方文档，推荐使用 Helm 3 及以上版本进行部署，以支持更丰富的模板功能。*

## 第二步：配置参数与存储规划

这是最关键的一步。你需要编写或修改 `values.yaml` 文件，定义数据库实例的具体行为。

<strong>1. 存储规划</strong>
数据库对 IOPS 和延迟敏感。在 `values.yaml` 中，你需要指定 PVC 的存储类（StorageClass）和容量。

```yaml
persistence:
  enabled: true
  storageClass: "nfs-client"
  accessModes:
    - ReadWriteOnce
  size: 100Gi
```

<strong>2. 资源限制</strong>
为了防止数据库实例占用过多节点资源，必须设置 CPU 和内存限制。

```yaml
resources:
  limits:
    cpu: "4"
    memory: "8Gi"
  requests:
    cpu: "2"
    memory: "4Gi"
```

<strong>3. 初始化脚本</strong>
你可以挂载一个包含初始化 SQL 或 shell 脚本的 ConfigMap，在 `initContainers` 中执行。

```yaml
initContainers:
  - name: init-db
    image: busybox
    command: ['sh', '-c', 'cp /docker-entrypoint-initdb.d/* /var/lib/kingbase/data/']
    volumeMounts:
      - name: init-scripts
        mountPath: /docker-entrypoint-initdb.d
```

*事实锚点：金仓数据库支持通过初始化脚本或配置文件设置 SYSTEM 用户密码。*

## 第三步：部署与验证

配置完成后，使用 `helm install` 命令进行部署。

```bash
helm install my-kes kingbase/kingbase-es -f values.yaml
```

部署后，使用 `kubectl get pods` 检查 Pod 状态。确保所有 Pod 都处于 `Running` 状态。

<strong>验证数据库连通性</strong>

你可以启动一个临时容器，使用金仓提供的客户端工具连接数据库进行验证。

```bash
kubectl run -it --rm debug --image=kingbase/kes-client --restart=Never -- sh
ksql -h my-kes -U system -d testdb
```

*事实锚点：金仓数据库通常使用特定端口（如 54321，具体以安装配置为准），可通过 Helm Chart 的 values.yaml 自定义 Service 端口。*

## 深入分析：高可用与故障切换

在 K8s 中实现数据库高可用，通常依赖金仓数据库自带的高可用集群（基于流复制和 VIP 漂移）与 K8s 的调度能力相结合。

金仓数据库的高可用机制基于日志流复制。主库将 WAL 日志发送给备库，备库重放日志以保持数据一致。当主库故障时，通过 VIP（虚拟 IP）漂移或 DNS 更新，将流量切换到备库。

在 K8s 环境中，这种切换可以通过 Operator 模式实现，或者通过外部脚本监控 Pod 状态并触发切换。

<strong>金仓的实践方案</strong>

电科金仓提供了 <strong>金仓数据库运维管控平台</strong>，可以监控集群状态。对于 K8s 环境，金仓支持将数据库实例作为 StatefulSet 部署，并通过配置挂载共享存储（如 NFS 或分布式存储），实现主备节点数据文件的实时同步。

*事实锚点：金仓数据库支持 RPO=0 的同步复制模式，确保数据零丢失。*

## 实践应用：在生产环境中优化部署

在生产环境中，除了基本的部署，还需要考虑备份、监控和安全。

<strong>1. 自动备份</strong>

可以通过 CronJob 定期执行 `sys_rman` 备份工具，将备份数据上传到对象存储或 NFS 共享目录。

<strong>2. 安全加固</strong>

启用 SSL/TLS 加密传输。金仓数据库支持国密算法，在 K8s 中可以通过挂载证书 Secret 来配置 SSL。

<strong>3. 性能调优</strong>

根据业务负载，动态调整 `work_mem`、`shared_buffers` 等参数。这些参数可以通过 ConfigMap 动态注入，无需重启数据库。

*事实锚点：金仓数据库支持部分动态参数修改，无需重启实例即可生效，提升了运维灵活性。*

## 结语

通过 Helm Chart 部署金仓数据库，不仅实现了基础设施即代码（IaC），还为云原生环境下的数据库运维提供了标准化、自动化的解决方案。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
