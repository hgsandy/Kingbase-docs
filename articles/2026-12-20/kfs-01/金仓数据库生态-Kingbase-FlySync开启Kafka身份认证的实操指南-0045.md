# 金仓数据库生态｜Kingbase FlySync开启Kafka身份认证的实操指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d5802a04-028f-4670-9357-efabf2212087.webp)

本文档旨在指导运维工程师在电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)中配置Kafka身份认证。通过本指南，您可以安全地建立KFS与Kafka之间的同步链路，确保数据在传输过程中的身份可信。操作环境需确保Kafka服务正常运行，且KFS管理节点与Kafka服务节点网络互通。

## 操作目标与环境准备

在开始配置前，需明确KFS作为独立于数据库运行的数据同步软件，负责异构数据源的实时同步与校验。本次操作的核心目标是启用Kafka源端或目标端的身份验证，防止未授权访问。

<strong>前置检查清单：</strong>
1. 确认Kafka服务状态正常，监听端口为默认值 <strong>9092</strong>（若自定义端口，请同步修改配置）。
2. 确认KFS管控平台默认端口 <strong>8081</strong> 可达，确保管理指令能正常下发。
3. 准备Kafka认证所需的凭证信息：
   - 若使用SASL：需获取用户名和密码。
   - 若使用Kerberos：需获取JAAS配置文件路径。

## KFS身份认证配置步骤

KFS通过修改配置文件来指定Kafka的连接参数与认证方式。请根据实际部署的Kafka集群类型选择SASL或Kerberos模式。

### 1. 修改核心配置文件

找到KFS安装目录下的配置文件（通常为 `config.properties` 或同步任务配置文件）。在配置文件中添加或修改以下关键参数，以开启身份验证功能。

```properties
# 开启身份验证功能
property=replicator.applier.dbms.userLogin=true
```

### 2. SASL 认证配置详解

若Kafka集群启用了SASL认证，需指定认证方法并配置凭据。

```properties
# 选择身份验证方式为 SASL
property=replicator.applier.dbms.loginMethod=SASL

# 配置SASL用户名
property=replicator.applier.dbms.username=<您的Kafka用户名>

# 配置SASL密码
property=replicator.applier.dbms.password=<您的Kafka密码>
```

<strong>注意：</strong> 请确保密码字符串中的特殊字符已正确转义，避免解析错误。

### 3. Kerberos 认证配置详解

若Kafka集群基于Kerberos进行安全认证，需指向JAAS配置文件。

```properties
# 选择身份验证方式为 KERBEROS
property=replicator.applier.dbms.loginMethod=KERBEROS

# 配置Kerberos JAAS文件路径
# 该文件需包含Kafka客户端所需的Principal和KeyTab信息
property=replicator.applier.dbms.clientConfig=/path/to/kafka_client_jaas.conf
```

<strong>⚠️ 警告：</strong> JAAS文件路径必须为绝对路径，且运行KFS服务的用户对该文件具有读取权限。

## 验证与测试

配置保存后，需重启KFS同步服务以使配置生效，并验证链路连通性。

### 1. 服务重启

执行以下命令重启相关服务（具体命令视部署架构而定，通常为重启Replicator服务）：

```bash
# 示例：重启KFS同步服务
systemctl restart kfssync
# 或
fspm restart
```

### 2. 日志检查

查看KFS同步服务日志，确认无认证失败报错。关键日志文件通常为 `fsrepsvc.log` 或 `replicator-user.log`。

```bash
# 查看实时日志
tail -f /opt/kfs/install/logs/replicator-user.log
```

<strong>预期结果：</strong> 日志中应出现连接Kafka成功、握手完成等正向信息，<strong>严禁</strong>出现 `Authentication failed` 或 `Access denied` 等错误。

### 3. 同步链路连通性验证

启动一个测试同步任务，观察数据是否开始同步。

```bash
# 使用fsrepctl检查服务状态
fsrepctl services
```

<strong>预期结果：</strong> 服务状态应显示为 `state: ONLINE`，且 `appliedLastSeqno` 持续增长，`appliedLatency` 保持在合理范围。

## 常见问题与排查

### Q: KFS支持哪些类型的Kafka身份认证方式？
A: KFS支持 <strong>SASL</strong> 和 <strong>Kerberos</strong> 两种主要的身份验证方式，可根据Kafka集群的安全策略灵活选择。

### Q: 开启Kafka认证后，KFS的默认管理端口（8081）和Kafka监听端口（9092）是否需要修改？
A: 不需要修改KFS管理端口。KFS管理端口（默认8081）用于内部服务通信，与Kafka认证无关。Kafka监听端口（默认9092）若未自定义，则保持默认；若Kafka集群使用了非标准端口，需在KFS配置中同步修改 `replication-port` 参数。

### Q: 配置SASL认证时，`replicator.applier.dbms.loginMethod` 应该设置为什么值？
A: 应设置为 <strong>SASL</strong>。注意大小写敏感，建议严格使用大写 `SASL`。

### Q: 如果配置Kerberos认证，`replicator.applier.dbms.clientConfig` 参数指向的是什么文件？
A: 指向Kafka客户端的 <strong>JAAS (Java Authentication and Authorization Service)</strong> 配置文件。该文件需包含Kafka客户端的Principal和KeyTab路径信息。

### Q: 配置完成后，如何判断KFS是否成功连接至带认证的Kafka？
A: 通过检查KFS服务状态是否为 `state: ONLINE`，并观察日志中是否有认证成功记录及数据同步量（`appliedLastSeqno`）的增长。

## 最佳实践

💡 <strong>建议：</strong> 在修改任何生产环境的同步配置前，<strong>务必对 `config.properties` 及相关配置文件进行备份</strong>。

💡 <strong>建议：</strong> 对于Kerberos认证，建议将JAAS文件权限设置为 `600`，仅允许KFS运行用户访问，以符合最小权限原则。

💡 <strong>建议：</strong> 定期轮换Kafka账户密码，并同步更新KFS配置中的密码字段，确保同步链路的安全性。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
