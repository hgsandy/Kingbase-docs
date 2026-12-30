# 金仓数据库 KES 基于 StatefulSet 管理实战

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


你是否在深夜的运维监控大屏前，看着 Kubernetes 集群中数据库 Pod 反复重启、IP 漂移而焦虑不已？

在云原生架构转型的浪潮中，许多 DBA 和运维工程师都面临着同一个灵魂拷问：<strong>为什么关系型数据库不能像 Web 服务那样，随意扩缩容、随意重启？</strong>

当你试图将传统的单机数据库直接塞进 Kubernetes 的 Pod 中时，往往会发现：Pod 重建后 IP 变了，应用连不上了；副本重启后数据不一致了；想升级版本时，整个集群都要停机维护。这些痛点并非技术不可行，而是因为我们试图用“有状态”的思维方式去运行“无状态”的编排系统。

今天，我们就来深入探讨如何利用 <strong>StatefulSet</strong> 这一 Kubernetes 核心控制器，结合 <strong>金仓数据库（KingbaseES）</strong> 的企业级特性，构建一套既具备云原生弹性，又满足数据库严格一致性要求的管理方案。

## 一、 为什么数据库不能“随便”重启？

在 Kubernetes 中，最常用的工作负载控制器是 Deployment。对于无状态的 Web 应用，Deployment 会随机分配 Pod 名称和 IP，并允许随时销毁和重建。

然而，数据库是有状态的（Stateful）。

<strong>StatefulSet</strong> 正是为了解决这一问题而设计的。它保证了每个 Pod 拥有<strong>稳定的、唯一的网络标识（Stable Network ID）</strong>和<strong>稳定的存储标识（Stable Storage ID）</strong>。

简单来说，StatefulSet 管理的 Pod：
1.  <strong>名字是固定的</strong>：如 `db-node-0`、`db-node-1`，重启后名字不变。
2.  <strong>IP 是固定的</strong>：即使 Pod 迁移到不同节点，其虚拟 IP 保持不变。
3.  <strong>存储是绑定的</strong>：每个 Pod 对应独立的 PersistentVolumeClaim（PVC），重启后挂载的仍是原来的那块“硬盘”。

> 如果把 Deployment 比作“临时旅馆”，客人（Pod）每次入住都住不同的房间（IP/Name），退房后房间重新分配给新客人。
> 而 StatefulSet 就像“产权公寓”，每位业主（Pod）拥有固定的门牌号（Name/IP）和专属的储藏室（PVC），无论业主出差多久，回来时依然住自己的房间，拿自己的东西。

对于数据库而言，数据文件（PGDATA）就是那个“专属储藏室”。如果重启后挂载错了盘，或者 IP 变了导致主备复制链路断开，整个数据库集群就会崩溃。

## 二、 核心概念解析：StatefulSet 的三大支柱

要管理好数据库，必须理解 StatefulSet 的三大核心机制。

### 1. 稳定的网络标识（Headless Service）

StatefulSet 依赖于一个 <strong>Headless Service</strong>（无头服务，`clusterIP: None`）来管理网络。

它不分配 Cluster IP，而是通过 DNS 记录为每个 Pod 提供稳定的域名解析。例如，在名为 `db-cluster` 的服务下，Pod 的 DNS 名称为 `db-node-0.db-cluster.default.svc.cluster.local`。

<strong>这对数据库意味着什么？</strong>
在主备复制场景中，备节点（Standby）需要通过固定的地址去连接主节点（Primary）。如果 IP 随机变化，`kingbase.conf` 或金仓的 `kingbase.conf` 中的复制参数就需要频繁修改，这在自动化运维中是不可接受的。

### 2. 有序的部署与伸缩（Ordered Deployment）

StatefulSet 严格按照 <strong>0, 1, 2...</strong> 的顺序创建 Pod。
- 先创建 `db-node-0`，等待其 Running 且 Ready。
- 再创建 `db-node-1`。
- 删除时，则按 <strong>N, N-1, ..., 0</strong> 的反序删除。

<strong>这对数据库意味着什么？</strong>
在启动数据库集群时，通常需要先启动主节点，再启动备节点。StatefulSet 的有序创建特性，天然契合这种依赖关系。你无需编写复杂的启动脚本去等待前一个 Pod 就绪，Kubernetes 会替你完成这一串行过程。

### 3. 稳定的存储（PVC Template）

StatefulSet 为每个 Pod 自动创建独立的 PVC。这些 PVC 的生命周期独立于 Pod。即使 Pod 被删除，PVC 依然保留，数据不会丢失。

<strong>这对数据库意味着什么？</strong>
数据库重启、升级、迁移，本质上是容器的重建。只要 PVC 保留，数据就安然无恙。这是云原生数据库实现“高可用”和“弹性伸缩”的基石。

## 三、 深入分析：金仓数据库在 StatefulSet 中的架构落地

理解了原理，我们来看具体的技术实现。在金仓数据库（KingbaseES）的云原生实践中，通常采用 <strong>一主多备</strong> 或 <strong>读写分离集群</strong> 的架构。

### 1. 架构选型：集中式 + 高可用

金仓数据库提供多种集群架构。在 Kubernetes 中，最常用的是基于 StatefulSet 的 <strong>主备集群</strong> 或 <strong>KES RAC（共享存储集群）</strong>。

- <strong>主备集群</strong>：通过流复制实现数据同步。主节点负责读写，备节点负责只读或故障切换。
- <strong>KES RAC</strong>：基于共享存储，实现多节点并行服务，内存融合，适用于高并发场景。

对于大多数云原生场景，<strong>主备集群</strong> 因其架构简单、数据一致性高，成为首选。

### 2. 配置管理：ConfigMap 与动态参数

数据库的核心配置文件 `kingbase.conf` 和 `sys_hba.conf`（访问控制）不适合硬编码在镜像中。

<strong>最佳实践：</strong>
使用 Kubernetes 的 <strong>ConfigMap</strong> 来管理配置。
- 将 `kingbase.conf` 中的 `wal_level`, `max_connections`, `listen_addresses` 等参数提取到 ConfigMap。
- 通过 Volume 挂载到 Pod 的 `/data/kdb/data/` 目录下。

> <strong>注意</strong>：`kingbase.conf` 中的部分参数（如 `data_directory`）必须在启动前确定，且不能动态修改。而 `wal_level` 等参数可以在运行时通过 `ALTER SYSTEM` 修改，但重启后生效。

### 3. 存储规划：本地盘 vs 网络存储

- <strong>本地盘（Local PV）</strong>：性能最高，延迟最低。适用于对 I/O 敏感的 OLTP 业务。但伸缩性受限，因为 PVC 绑定在特定节点上。
- <strong>网络存储（NFS/Ceph/Rook-Ceph）</strong>：支持动态供给，Pod 迁移后存储可跟随。适用于对 I/O 不极端敏感或需要频繁迁移的场景。

<strong>金仓数据库的适配：</strong>
金仓数据库对文件系统有特定要求，例如需要支持 `O_DIRECT` 或特定的 `fsync` 行为。在云原生环境中，通常推荐使用 <strong>高性能网络存储</strong> 或 <strong>云厂商提供的云盘</strong>，并挂载为 `ReadWriteMany`（RWM）或 `ReadWriteOnce`（RWO）类型。

### 4. 初始化：Init Container 的妙用

数据库首次启动时，需要执行 `initdb` 或 `kes_init` 来初始化数据目录。

<strong>问题：</strong> 如果 PVC 已存在，不应重复初始化；如果 PVC 不存在，需要初始化。

<strong>解决方案：</strong>
使用 <strong>Init Container</strong> 执行初始化脚本。
1.  Init Container 检查 `/data/kdb/data/` 是否为空。
2.  如果为空，执行 `initdb` 并生成默认配置。
3.  如果不为空，跳过初始化。
4.  主容器启动时，读取已初始化的数据目录。

这种模式确保了 <strong>幂等性</strong>：无论 Pod 重启多少次，数据目录只初始化一次。

## 四、 实践应用：金仓数据库 StatefulSet 部署步骤

以下是在 KingbaseES V9 中，基于 StatefulSet 部署主备集群的典型流程。

### 步骤 1：创建 Headless Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db-cluster
spec:
  ports:
  - port: 54321  # 金仓默认端口
    targetPort: 54321
  clusterIP: None  # 关键：无头服务
  selector:
    app: db-cluster
```

### 步骤 2：配置 ConfigMap

将 `kingbase.conf` 和 `sys_hba.conf` 放入 ConfigMap。

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: db-config
data:
  kingbase.conf: |
    listen_addresses = '*'
    port = 54321
    max_connections = 200
    # 其他参数...
  sys_hba.conf: |
    local   all             all                                     trust
    host    all             all             127.0.0.1/32            trust
    host    all             all             0.0.0.0/0               md5
```

### 步骤 3：创建 StatefulSet

这是核心部分。注意 `serviceName` 指向 Headless Service，`replicas` 控制副本数。

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db-cluster
spec:
  serviceName: "db-cluster"
  replicas: 3  # 1主2备
  selector:
    matchLabels:
      app: db-cluster
  template:
    metadata:
      labels:
        app: db-cluster
    spec:
      containers:
      - name: kingbase
        image: kingbasees/v9:latest
        ports:
        - containerPort: 54321
          name: db
        env:
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        volumeMounts:
        - name: db-data
          mountPath: /data/kdb/data/
        - name: db-config
          mountPath: /data/kdb/data/kingbase.conf
          subPath: kingbase.conf
        - name: db-hba
          mountPath: /data/kdb/data/sys_hba.conf
          subPath: sys_hba.conf
      initContainers:
      - name: init-db
        image: kingbasees/v9:latest
        command: ['sh', '-c', 'if [ ! -f /data/kdb/data/PG_VERSION ]; then initdb -D /data/kdb/data/; fi']
        volumeMounts:
        - name: db-data
          mountPath: /data/kdb/data/
  volumeClaimTemplates:
  - metadata:
      name: db-data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

### 步骤 4：主备切换与高可用

StatefulSet 本身不提供自动故障切换。你需要结合 <strong>外部控制器</strong>（如 Patroni、Kubebuilder 或金仓自带的 <strong>KES OPS</strong> 智能运维平台）来实现。

<strong>金仓数据库的最佳实践：</strong>
1.  <strong>使用 KES OPS 进行监控</strong>：通过 KES OPS 的可视化管控平台，实时监控每个 Pod 的健康状态。
2.  <strong>自动化故障切换</strong>：当主节点 Pod 宕机时，KES OPS 或 Patroni 检测到故障，通过 API 将 `db-node-1` 提升为主节点，并更新配置。
3.  <strong>数据一致性保障</strong>：在切换过程中，确保 WAL 日志已同步到备节点，避免数据丢失。

> <strong>安全提示</strong>：
> 金仓数据库支持 <strong>等保三级</strong> 要求的安全配置。在云原生环境中，建议启用 <strong>SSL/TLS 双向认证</strong>，确保 Pod 间通信加密。
> 同时，启用 <strong>三权分立</strong> 管理：
> - <strong>数据库管理员（system）</strong>：负责创建库、表空间、备份。
> - <strong>安全管理员（sso）</strong>：负责用户授权、密码策略。
> - <strong>审计管理员（sao）</strong>：负责审计日志查看。
> 这种权限隔离在容器化环境中同样重要，防止权限滥用。

## 五、 总结

金仓数据库 KES 基于 StatefulSet 的管理实战，核心在于 <strong>利用 Kubernetes 的稳定标识能力，解决数据库有状态数据的持久化与网络连通性问题</strong>。

通过 <strong>Headless Service</strong> 保证 IP 稳定，通过 <strong>PVC</strong> 保证数据持久，通过 <strong>Init Container</strong> 保证初始化幂等，再结合 <strong>金仓数据库的高可用集群架构</strong> 和 <strong>智能运维体系</strong>，你可以构建出一个既具备云原生弹性，又满足企业级数据安全与一致性要求的数据库平台。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
