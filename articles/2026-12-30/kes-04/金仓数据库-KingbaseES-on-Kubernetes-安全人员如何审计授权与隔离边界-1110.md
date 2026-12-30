# 金仓数据库｜KingbaseES on Kubernetes：安全人员如何审计授权与隔离边界

安全团队在评估 KingbaseES 的容器化部署方案时，最常遇到的困惑是：数据库跑在 K8s 里，权限边界到底划在哪一层？是 Pod 级别、Namespace 级别，还是数据库实例内部？本文以一次典型的授权审计流程为主线，拆解从 K8s 资源隔离到 KingbaseES 数据库内部权限的完整链路，帮助安全工程师定位隔离缺口并给出修复路径。

## 隔离边界的三层模型

KingbaseES 部署在 Kubernetes 上时，安全隔离并非单一机制，而是由基础设施层、编排层和数据库层共同构成。很多故障和安全事件源于对这三层边界的误判——比如认为 NetworkPolicy 配好了就等于数据库网络隔离完成，实际上数据库内部的用户权限体系完全独立于 K8s 策略。

| 隔离层级 | 控制对象 | 典型配置载体 | 常见审计盲区 |
|---------|---------|-------------|-------------|
| 基础设施层 | 节点、存储卷、网络平面 | 节点标签、PV/PVC、CNI 插件 | 共享存储卷未做访问控制 |
| 编排层 | Pod 调度、服务发现、资源配额 | Namespace、RBAC、NetworkPolicy、ResourceQuota | 默认 Namespace 中残留高权限 ServiceAccount |
| 数据库层 | 用户、角色、对象权限、审计日志 | KingbaseES 内部 sys_authid、sys_roles、审计配置 | 超级用户远程登录未限制来源 IP |

安全人员拿到一套 KingbaseES 集群后，第一步应确认这三层各自的策略是否生效，而非仅检查其中一层。

## 授权审计的分步操作清单

以下流程适用于已部署完成的 KingbaseES Kubernetes 集群，安全人员可按顺序执行：

**第一步：审查 K8s 编排层权限。** 执行 `kubectl auth can-i --list --as=system:serviceaccount:<namespace>:<sa-name>` 确认数据库 Pod 使用的 ServiceAccount 是否拥有超出必要的 API 权限。重点关注是否能 `get secrets`、`create pods` 或跨 Namespace 操作。

**第二步：检查 NetworkPolicy 规则覆盖。** 确认数据库 Pod 所在 Namespace 是否配置了 ingress 和 egress 策略。KingbaseES 默认监听端口（通常为 54321）应仅对应用层 Pod 开放，禁止从集群外部或无关 Namespace 直接访问。使用 `kubectl describe networkpolicy -n <ns>` 逐条核对。

**第三步：进入数据库内部审计权限。** 通过已授权的运维通道连接 KingbaseES 实例，检查系统视图中的用户和角色定义。查询超级用户列表，确认是否存在非必要超级用户；检查各业务用户的对象级权限是否遵循最小权限原则；核实审计日志功能是否开启以及日志存储位置是否受 K8s 层保护。具体视图名称和审计配置方式，应参照当前部署版本的官方手册进行确认，不同版本间可能存在差异。

**第四步：验证存储隔离。** 检查 KingbaseES 数据目录挂载的 PersistentVolume 是否为独占模式。若多个实例共享同一 StorageClass，需确认 PV 的访问模式（ReadWriteOnce 或 ReadWriteMany）是否符合预期，避免数据越权读取。

**第五步：交叉验证。** 将 K8s 层的 RBAC 策略与数据库内部权限做交叉比对。典型风险场景：某个 Sidecar 容器的 ServiceAccount 权限过高，攻击者可通过该容器横向移动至数据库 Pod 并直接操作本地套接字或文件。

## 常见误区与恢复手段

审计过程中，以下几类问题出现频率最高：

**误区一：将 Namespace 隔离等同于数据库隔离。** KingbaseES 的数据库用户体系运行在进程内部，K8s 的 Namespace 和 RBAC 无法约束数据库内部的 SQL 权限。即便 Pod 被限制在特定 Namespace，数据库内部的 `sys_admin` 角色仍可能拥有跨库访问能力。恢复办法：在数据库层面创建专用运维账号，撤销默认超级用户的远程连接权限，通过 `pg_hba.conf`（或 KingbaseES 对应的主机认证配置文件）限制来源地址段。

**误区二：Secret 明文挂载未加密。** 数据库连接凭据常以 Kubernetes Secret 形式注入环境变量或配置文件。若 etcd 未启用静态加密，Secret 内容在存储层为明文。恢复办法：启用 etcd 加密配置，同时将 Secret 挂载为只读卷而非环境变量，减少进程空间泄露风险。

**误区三：误将 KingbaseES 一体机管理界面与 K8s API 混为一谈。** 部分安全人员使用 KingbaseES 配套的管理工具或迁移工具连接数据库时，认为该连接通道的安全策略等同于 K8s 集群安全策略。实际上，管理工具走的是数据库协议端口，其认证和加密完全由数据库层控制，与 K8s 的 TLS 配置无关。恢复办法：分别审计数据库连接加密配置和 K8s API Server 证书配置，确保两条通道独立加固。

**恢复操作的通用原则：** 发现隔离缺口后，先记录当前策略快照，再执行变更。对于数据库内部的权限回收，建议先在测试环境验证 SQL 语句的执行效果，确认不影响业务连接后再推广至生产集群。K8s 层面的策略变更应通过声明式配置（YAML 文件）提交至版本控制系统，避免手动 `kubectl edit` 导致策略漂移。

安全团队在完成上述审计后，应将三层隔离的验证结果形成基线文档，后续每次集群升级或配置变更均重新执行核查流程，确保授权边界始终可控。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
