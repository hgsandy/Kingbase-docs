# 金仓数据库｜KingbaseES 在 K8s 环境中的部署配置原理

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/420d05bf-3c7f-4fbc-b944-809a837011b3.webp)


你是否曾面临这样的困境：在传统的物理机或虚拟机上，金仓数据库的部署就像搭建一座坚固的堡垒，一切尽在掌控；但当你试图将这座堡垒搬进 Kubernetes (K8s) 这个动态变化的“云原生”社区时，却发现原本熟悉的配置文件、数据路径和权限管理突然变得陌生且脆弱？

特别是在处理 KingbaseES 这种对文件一致性、存储挂载和生命周期管理有严格要求的企业级数据库时，简单的 `docker run` 往往无法解决持久化存储（PV/PVC）的动态绑定、配置热更新以及故障自动恢复等核心问题。你需要的不仅仅是一个能跑起来的容器，而是一套符合 K8s 声明式 API 理念的自动化部署与配置体系。

## 容器化部署的核心挑战与数据持久化

在 K8s 中部署数据库，最大的技术挑战在于如何平衡“容器的无状态特性”与“数据库的有状态需求”。

容器本身是短暂的，一旦 Pod 重启或迁移，其内部的文件系统（Rootfs）会重置。对于 KingbaseES 而言，这意味着所有的数据文件（Data Directory）、配置文件（如 `kingbase.conf`）以及日志文件都必须被持久化到外部存储中，否则数据将随着容器的销毁而永久丢失。

这就引出了 K8s 中 <strong>PersistentVolume (PV)</strong> 和 <strong>PersistentVolumeClaim (PVC)</strong> 的概念。你可以将 PV 想象成云环境中的一块块“物理硬盘”，而 PVC 则是你向管理员申请的“硬盘使用券”。KingbaseES 在 K8s 中的部署，首要任务就是通过 PVC 将数据库的数据目录挂载到容器内的指定路径（例如 `/opt/Kingbase/ES/V9/data`）。

除了数据，配置文件的同步也是关键。在 K8s 的最佳实践中，我们通常使用 <strong>ConfigMap</strong> 来管理数据库的静态配置参数。ConfigMap 就像是一个配置文件的“模板库”，你可以将修改后的 `kingbase.conf` 或 `sys_hba.conf` 存入 ConfigMap，然后在 Pod 定义中将其挂载为 Volume。这样，当你需要调整连接数、内存池大小或日志级别时，只需更新 ConfigMap 并重启 Pod，而无需重新构建 Docker 镜像。

此外，<strong>Secret</strong> 资源用于管理敏感信息，如数据库超级用户密码、SSL 证书私钥等。将密码硬编码在镜像或配置文件中是严重的安全隐患，通过 K8s Secret 挂载，可以确保敏感数据在存储和传输过程中的加密与安全，符合企业级安全合规要求。

## 有状态应用的管理：StatefulSet 的妙用

为什么在 K8s 中部署数据库不建议使用普通的 Deployment，而是推荐使用 <strong>StatefulSet</strong>？

这是因为数据库是典型的“有状态应用”（Stateful Application）。普通的 Deployment 管理的 Pod 是无序的、可互换的，杀死一个 Pod 后，K8s 会随机创建一个新的，IP 地址和名称都会变化。但对于数据库集群而言，主备节点的身份、网络标识以及存储绑定关系必须保持固定和稳定。

StatefulSet 为每个 Pod 提供了稳定的网络标识（Hostname）和存储绑定。在 K8s 中，当你为 KingbaseES 创建一个 StatefulSet 时，K8s 会按照顺序创建 Pod（如 `kingbase-0`, `kingbase-1`），并为每个 Pod 绑定独立的 PVC。

以金仓数据库的主备集群为例：
1.  <strong>有序部署</strong>：StatefulSet 确保主节点先于备节点启动并完成初始化。
2.  <strong>稳定网络</strong>：即使底层节点故障导致 Pod 迁移，Pod 始终绑定在同一块持久化存储上，IP 地址也可能通过 Headless Service 保持稳定，确保应用层面的连接字符串无需频繁修改。
3.  <strong>独立存储</strong>：每个节点拥有独立的 PVC，避免了多节点共享同一块磁盘导致的文件锁竞争和性能瓶颈，这是分布式数据库架构的基础要求。

通过 StatefulSet，你实际上是在 K8s 中定义了一套“数字孪生”的数据库实例，它们的行为模式与传统物理机上的实例高度一致，但拥有了云原生的弹性伸缩能力。

## 高可用与自动化运维：从原理到落地

在 K8s 环境中，数据库的高可用（HA）不能仅依赖数据库内部的主备切换，还需要结合 K8s 自身的健康检查机制。

KingbaseES 提供了完善的健康检查接口，包括 TCP 端口探测和自定义的 SQL 探测。在 K8s 中，我们通过配置 <strong>Liveness Probe</strong>（存活探针）和 <strong>Readiness Probe</strong>（就绪探针）来实现自动化运维。

*   <strong>Liveness Probe</strong>：定期执行 `ksql -c "SELECT 1"` 或检查 KingbaseES 进程是否存在。如果连续失败，K8s 认为数据库已死，会自动重启该 Pod。
*   <strong>Readiness Probe</strong>：判断数据库是否准备好接收流量。例如，在主备切换期间，备库可能处于恢复状态，此时不应将其加入负载均衡后端。

在 KingbaseES V9 的高可用集群实现中，你可以利用 K8s 的 <strong>Init Containers</strong> 来执行前置初始化脚本，如同步配置文件、检查存储挂载状态等，确保主容器启动时环境完全就绪。

此外，金仓数据库在 K8s 中的部署还涉及 <strong>Service</strong> 的定义。通过创建一个 ClusterIP 类型的 Service 作为内部读写入口，以及一个 LoadBalancer 或 NodePort 类型的 Service 作为外部访问入口，你可以实现流量的高可用分发。配合 KingbaseES 的读写分离集群（RWC）功能，你可以将读请求指向备库，写请求指向主库，从而在 K8s 动态变化的网络环境中实现负载均衡与性能优化。

## 实践应用：KingbaseES 在 K8s 中的部署步骤

在实际项目中，部署 KingbaseES 到 K8s 通常遵循以下标准化流程，以 V9 版本为例：

1.  <strong>准备镜像与配置</strong>：
    使用金仓官方提供的 Docker 镜像，或基于官方镜像构建包含特定补丁的自定义镜像。将 `kingbase.conf`、`sys_hba.conf` 等配置文件打包为 ConfigMap，将密码打包为 Secret。

2.  <strong>定义存储类（StorageClass）</strong>：
    根据业务对 IOPS 的要求，定义不同的 StorageClass。例如，对于核心交易数据，选择基于 NVMe SSD 的存储后端，确保低延迟和高吞吐量。

3.  <strong>编写 StatefulSet 定义文件</strong>：
    ```yaml
    apiVersion: apps/v1
    kind: StatefulSet
    metadata:
      name: kingbase-cluster
    spec:
      serviceName: "kingbase-headless"
      replicas: 3
      selector:
        matchLabels:
          app: kingbase
      template:
        metadata:
          labels:
            app: kingbase
        spec:
          containers:
          - name: kingbase
            image: kingbase/kingbasees:v9
            ports:
            - containerPort: 54321
            volumeMounts:
            - name: data
              mountPath: /opt/Kingbase/ES/V9/data
            - name: config
              mountPath: /opt/Kingbase/ES/V9/etc
            livenessProbe:
              exec:
                command: ["ksql", "-c", "SELECT 1"]
              initialDelaySeconds: 30
              periodSeconds: 10
      volumeClaimTemplates:
      - metadata:
          name: data
        spec:
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 100Gi
    ```
    上述 YAML 文件定义了一个包含 3 个副本的 KingbaseES 集群，每个副本拥有 100GB 的独立持久化存储，并配置了每 10 秒执行一次的健康检查。

4.  <strong>部署与服务发现</strong>：
    应用 StatefulSet 后，K8s 会自动创建 Pod 和 PVC。随后，创建 Headless Service 以提供稳定的网络标识，以及普通 Service 以提供负载均衡入口。

5.  <strong>验证与监控</strong>：
    通过 K8s Dashboard 或命令行工具 `kubectl get pods` 观察 Pod 状态。确保所有 Pod 均处于 Running 状态，且日志中无启动错误。接入金仓的 KES OPS 或 KEMCC 等运维管控平台，实现对集群性能的实时监控与慢 SQL 分析。

## 结语

在 K8s 中部署金仓数据库，本质上是利用云原生的声明式 API 和自动化机制，将传统的有状态数据库服务转化为可弹性伸缩、高可用的现代化基础设施组件。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
