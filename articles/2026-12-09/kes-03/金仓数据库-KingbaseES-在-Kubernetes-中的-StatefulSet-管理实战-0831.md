# 金仓数据库｜KingbaseES 在 Kubernetes 中的 StatefulSet 管理实战

你是否曾经历过这样的时刻：在 Kubernetes 集群中部署数据库时，面对 Pod 重启后 IP 地址随机变化、数据卷挂载混乱、主备节点无法正确选举的困境？这种“无状态应用”强行运行“有状态数据”带来的错位感，往往是生产环境数据库上云初期的常态痛点。

当业务从传统虚拟机迁移到容器化平台，数据库作为核心资产，其稳定性要求远高于普通微服务。如何在 Kubernetes 的弹性调度中，为电科金仓数据库（KingbaseES）构建一个既具备云原生弹性，又严格遵循数据一致性原则的运行环境？这不仅是运维配置的问题，更是架构设计的核心命题。

## 为什么数据库需要 StatefulSet？

在传统运维中，我们习惯通过固定 IP 和静态主机名来管理数据库实例。但在 Kubernetes 中，Pod 是短暂的、可被任意节点调度的。如果直接使用普通的 Deployment 来部署数据库，每次 Pod 重建，其 IP 和名称都会改变。

想象一下，你正在经营一家拥有固定门牌号的银行（数据库），但银行大楼突然变成了“流动性商铺”（普通 Pod）。今天它在 A 区，明天搬到 B 区，客户（应用系统）每次都要重新查地图才能找到账本。更糟糕的是，如果 A 区是“主行”，B 区是“备行”，当主行突然消失，备行该如何知道自己是新的主行？

这就是数据库必须使用 <strong>StatefulSet</strong> 的原因。

StatefulSet 是 Kubernetes 中专门用于管理有状态应用的控制器。它通过稳定的网络标识（Stable Network Identity）和稳定的存储标识（Stable Storage Identity），确保每个 Pod 拥有唯一的、持久的身份。

| 特性维度 | 普通 Deployment (无状态) | StatefulSet (有状态) |
| :--- | :--- | :--- |
| <strong>网络标识</strong> | 随机生成，重启后变化 | 固定顺序命名，如 `kingbase-0`, `kingbase-1` |
| <strong>存储挂载</strong> | 通常挂载共享 PVC，无节点绑定 | 可绑定特定 PVC，确保数据持久化 |
| <strong>启动顺序</strong> | 并行启动，无先后顺序 | 严格有序启动，如 `0` 先于 `1` |
| <strong>适用场景</strong> | Web 服务、微服务、缓存 | 数据库、消息队列、分布式存储 |

在 Kubernetes 下管理电科金仓数据库，核心挑战在于如何平衡“云原生的弹性”与“数据库的确定性”。StatefulSet 提供了这种确定性的基础框架，但仅仅创建 StatefulSet 是不够的，还需要结合金仓数据库特有的高可用架构进行深度定制。

## 深入解析：金仓数据库在 K8s 中的高可用架构

理解 StatefulSet 只是第一步，关键在于如何将金仓数据库的集群特性映射到 Kubernetes 的抽象层上。

金仓数据库 KingbaseES 在企业级应用中，通常采用主备集群（Master-Standby）架构来保障业务连续性。在主备架构中，主节点负责写操作，备节点负责读操作或故障切换时的接管。这种架构依赖于底层存储的数据同步和主备角色的感知。

在 Kubernetes 环境中，这种主备关系不能仅靠数据库内部的进程维持，还需要 Kubernetes 层面的资源隔离和网络连通性保障。

以金仓数据库为例，其 StatefulSet 的实现方案通常包含以下关键组件：

1.  <strong>Headless Service（无头服务）</strong>：这是 StatefulSet 的核心。它不提供负载均衡的 ClusterIP，而是通过 DNS 记录直接解析到各个 Pod 的 IP。这意味着应用可以直接通过 `kingbase-0.kingbase-headless` 这样的域名访问特定的数据库实例。
2.  <strong>PersistentVolumeClaim（PVC）</strong>：每个数据库 Pod 都需要独立的 PVC 来存储数据文件（PGDATA 或 Kingbase 的数据目录）。StatefulSet 会自动为每个 Pod 创建唯一的 PVC，如 `data-kingbase-0`，确保即使 Pod 被迁移到不同节点，数据也不会丢失。
3.  <strong>Init Containers（初始化容器）</strong>：在数据库主容器启动前，初始化容器用于检查主备状态、同步配置或执行必要的脚本。例如，在备节点启动时，初始化容器可以触发与主节点的数据同步流程。

<strong>技术原理层面</strong>，金仓数据库在 K8s 中的高可用实现，依赖于操作系统层面的进程监控和数据库层面的流复制。Kubernetes 负责确保计算资源的隔离和网络的连通，而金仓数据库负责数据的一致性。

当主节点 Pod 发生故障时，Kubernetes 会重启该 Pod，但 IP 可能会变。此时，金仓数据库的自动故障切换机制（如通过 Patroni 或金仓自带的集群管理工具）需要能够识别新的 Pod 身份，并重新建立主备关系。这就是为什么 StatefulSet 的有序启动和稳定域名至关重要——它让数据库的集群管理软件能够预测和识别节点的身份变化。

## 实践应用：KingbaseES StatefulSet 的最佳实践

在实际项目中，构建一个生产可用的金仓数据库 K8s 部署，需要遵循以下最佳实践。这些实践不仅涉及 YAML 配置，更涉及运维逻辑的设计。

### 1. 定义 StatefulSet 与 Headless Service

首先，你需要创建一个 Headless Service，用于暴露数据库实例的网络端点。

```yaml
apiVersion: v1
kind: Service
metadata:
  name: kingbase-headless
spec:
  ports:
  - port: 54321 # 示例端口
    name: db
  clusterIP: None # 关键：无头服务
  selector:
    app: kingbase
```

接着，定义 StatefulSet。注意 `serviceName` 必须与上面的 Service 名称一致，且 `replicas` 数量决定了集群的大小。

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
        image: kingbasees:v9 # 使用金仓官方镜像
        ports:
        - containerPort: 54321
          name: db
        volumeMounts:
        - name: data
          mountPath: /opt/Kingbase/ES/V9/data
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 100Gi
```

在这个配置中，`volumeClaimTemplates` 是关键。它告诉 Kubernetes 为每个 Pod 创建独立的 PVC。在 KingbaseES 中，每个实例的数据目录是独立的，这种隔离确保了单个实例的故障不会影响其他实例的数据。

### 2. 配置金仓数据库的高可用参数

在容器化环境中，数据库的配置需要适应动态变化的网络环境。金仓数据库支持通过环境变量或 ConfigMap 注入配置。

你需要在 `kingbase.conf` 中配置 `listen_addresses` 为 `*`，以便监听所有网络接口。同时，配置 `wal_level` 为 `replica` 以支持流复制。

```ini
listen_addresses = '*'
wal_level = replica
max_wal_senders = 10
```

在 K8s 中，这些配置通常通过 ConfigMap 挂载到 Pod 中。例如：

```yaml
volumeMounts:
- name: config
  mountPath: /opt/Kingbase/ES/V9/data/kingbase.conf
  subPath: kingbase.conf
```

### 3. 实现自动故障切换

Kubernetes 本身不提供数据库层面的主备切换功能。因此，你需要引入第三方工具或金仓自带的集群管理方案。

在电科金仓的解决方案中，通常结合金仓数据库的高可用集群软件与 Kubernetes 的 Liveness/Readiness Probes 来实现。

<strong>Liveness Probe</strong> 用于检测数据库进程是否存活。如果进程挂掉，Kubernetes 会重启 Pod。

<strong>Readiness Probe</strong> 用于检测数据库是否准备好接受流量。只有当数据库完成启动、加载数据并完成主备同步后，才会被加入 Service 的端点列表。

```yaml
livenessProbe:
  exec:
    command:
    - pg_isready
    - -h
    - localhost
    - -p
    - 54321
  initialDelaySeconds: 30
  periodSeconds: 10
readinessProbe:
  exec:
    command:
    - bash
    - -c
    - |
      # 检查数据库是否就绪
      pg_isready -h localhost -p 54321 && \
      # 检查是否为主节点或同步中的备节点
      is_primary_or_sync_standby
  initialDelaySeconds: 60
  periodSeconds: 10
```

在 KingbaseES 中，你可以通过自定义的脚本 `is_primary_or_sync_standby` 来检查数据库的当前状态。这个脚本可以调用金仓的系统函数 `sys_is_in_recovery()` 来判断当前实例是主节点还是备节点。

### 4. 数据备份与恢复策略

在 K8s 环境中，数据备份需要考虑到 Pod 的动态性。金仓数据库支持在线备份，但建议在备份前通过 Readiness Probe 确保备份的是最新的数据。

你可以使用金仓的 `sys_dump` 或 `sys_backup` 工具，结合 Kubernetes 的 CronJob 实现定时备份。

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: kingbase-backup
spec:
  schedule: "0 2 * * *" # 每天凌晨 2 点
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: backup
            image: kingbasees:v9
            command:
            - /bin/sh
            - -c
            - |
              # 备份主节点数据
              sys_dump -h kingbase-0.kingbase-headless -U system -F c -f /backup/dump_$DATE.dump
          restartPolicy: OnFailure
```

在这个例子中，备份作业连接到 `kingbase-0`，即 StatefulSet 中的第一个实例，通常被配置为主节点。通过这种方式，你可以确保备份的是最新的数据。

## 结语

在 Kubernetes 下管理金仓数据库，核心在于利用 StatefulSet 提供稳定的网络和存储身份，结合金仓数据库自身的高可用机制，构建一个既弹性又可靠的数据库集群。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

## FAQ

### Q：StatefulSet 中的 Pod 重启后，IP 地址会变化吗？
A：不会。StatefulSet 为每个 Pod 分配了稳定的网络标识。即使 Pod 被删除并重新创建，它会恢复原来的名称（如 `kingbase-0`）和 IP 地址（如果集群网络支持）。这是通过 Kubernetes 的 DNS 服务和 Headless Service 实现的。

### Q：如何确保金仓数据库的主备同步在 Pod 重启后自动恢复？
A：金仓数据库的流复制机制依赖于 WAL 日志。当备节点 Pod 重启后，它会从主节点请求最新的 WAL 位置，并继续应用。你需要确保主备节点之间的网络连接畅通，并且金仓数据库的 `sys_hba.conf` 配置允许备节点连接主节点。

### Q：KingbaseES 在 K8s 中是否支持读写分离？
A：是的。金仓数据库支持读写分离集群（KES RWC）。在 K8s 环境中，你可以通过配置不同的 Service 来分别暴露主节点（写）和备节点（读）。应用层可以通过连接池（如 HikariCP）配置读写分离策略，将读请求路由到备节点。

### Q：在 K8s 中部署金仓数据库，性能会有损失吗？
A：容器化会带来轻微的资源开销，但通过合理的资源配置（如 CPU 限制、内存限制）和存储优化（如使用本地 SSD 存储），可以将性能损失控制在可接受范围内。金仓数据库针对容器环境进行了优化，支持在 K8s 中高效运行。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
