# 金仓数据库生态｜Kingbase FlySync Kafka外部监听与SASL认证配置实操

本文档面向已采购 <strong>电科[金仓异构数据同步软件Kingbase FlySync](https://www.kingbase.com.cn/product/details_552_584.html)（简称KFS）</strong> 的DBA和运维工程师，旨在提供一份“跟着做就能跑通”的实操指南。我们将完成KFS对接外部Kafka集群的核心配置，重点解决Kafka外部网络访问限制（监听配置）以及数据同步时的身份认证问题（SASL/Kerberos）。通过本指南，您可以快速验证连通性，确保异构数据同步链路的安全与稳定。

## 操作目标与环境准备

在开始配置前，请确认以下环境已就绪：
1. <strong>KFS环境</strong>：KFS软件已安装并初始化，`flysync.ini` 配置文件位于安装目录下。
2. <strong>Kafka环境</strong>：Kafka集群已部署完成，且KFS服务器与Kafka服务器之间的网络互通。
3. <strong>权限准备</strong>：拥有Kafka集群的管理员权限（用于修改监听配置）以及KFS安装目录的写权限。

<strong>预期结果</strong>：具备修改Kafka服务端配置及KFS客户端配置的操作权限。

## Kafka服务端外部监听配置

Kafka默认可能仅监听本地回环地址（`localhost`），这会导致外部KFS节点无法连接。我们需要修改Kafka的服务端配置文件，使其接受来自外部IP的连接。

### 步骤 1：修改 Kafka 监听地址

找到Kafka安装目录下的 `config/server.properties` 文件，定位到 `listeners` 参数。

```properties
# 修改前（仅允许本地访问）
# listeners=PLAINTEXT://localhost:9092

# 修改后（允许外部IP访问，请将 0.0.0.0 替换为实际对外IP或保留 0.0.0.0 监听所有网卡）
listeners=PLAINTEXT://0.0.0.0:9092
```

⚠️ <strong>警告</strong>：将监听地址设置为 `0.0.0.0` 或具体公网IP会暴露Kafka服务。在生产环境中，建议结合防火墙策略（如iptables或云安全组），仅允许KFS所在网段访问该端口，严禁直接对公网开放。

### 步骤 2：重启 Kafka 服务

保存配置后，重启Kafka服务使配置生效。

```bash
# 根据实际部署方式重启，例如：
bin/kafka-server-stop.sh
bin/kafka-server-start.sh config/server.properties
```

### 验证方法

在KFS服务器上使用 `telnet` 或 `nc` 命令测试Kafka端口连通性。

```bash
# 假设Kafka服务器IP为 DB_HOST
telnet DB_HOST 9092
```

<strong>预期结果</strong>：如果看到 `Connected to ...` 或屏幕变黑等待输入，说明外部监听配置成功，网络层连通。

## KFS 端 SASL 认证配置

Kafka集群通常启用SASL或Kerberos认证以保障数据安全。KFS通过 `flysync.ini` 中的 `replicator.applier` 相关属性来配置认证凭据。

### 步骤 1：开启认证开关

在KFS的 `flysync.ini` 配置文件中，找到或新建对应Kafka数据源的配置段（通常命名为 `[kafka_source]` 或类似名称）。首先开启用户登录验证。

```ini
[kafka_source]
# ... 其他基础配置如 datasource-type=kafka ...

# 开启身份认证
property=replicator.applier.dbms.userLogin=true
```

### 步骤 2：指定认证方式

KFS支持 `SASL` 和 `KERBEROS` 两种认证方式。根据Kafka集群实际启用的机制进行配置。此处以常见的 `SASL` 为例。

```ini
# 指定认证方法为 SASL
property=replicator.applier.dbms.loginMethod=SASL
```

若使用Kerberos，请将值改为 `KERBEROS`，并需配置后续的JAAS文件路径。

### 步骤 3：配置用户名与密码

在开启SASL认证后，必须提供有效的用户名和密码。

```ini
# 配置SASL用户名
property=replicator.applier.dbms.username=kafka_sync_user

# 配置SASL密码
property=replicator.applier.dbms.password=REDACTED
```

⚠️ <strong>警告</strong>：密码明文存储在配置文件中。请确保 `flysync.ini` 文件的权限设置为仅安装用户可读（如 `chmod 600 flysync.ini`），防止敏感信息泄露。

### 验证方法

配置完成后，启动KFS同步服务并观察日志。

```bash
# 启动或重启同步服务
replicator start

# 查看同步服务日志，确认无认证错误
tail -f /opt/kfs/install/logs/fsrepsvc.log
```

<strong>预期结果</strong>：日志中应出现连接成功的信息，且无 `Authentication failed` 或 `SASL negotiation failed` 等报错。

## 验证测试与故障排查

配置完成后，建议执行一次全量或增量同步任务，验证端到端的数据流转。

### 步骤 1：执行同步任务

在KFS管控平台或通过命令行发起一个针对Kafka数据源的同步任务。

### 步骤 2：检查同步状态

使用 `fsrepctl` 命令检查同步服务的运行状态。

```bash
fsrepctl services
```

<strong>预期结果</strong>：
- 服务状态显示为 `state: ONLINE`。
- `appliedLastSeqno` 数值持续增长。
- `appliedLatency` 保持在合理范围。

### 常见问题排查

<strong>Q：KFS 连接 Kafka 报错 "Connection refused" 怎么办？</strong>
A：这通常是网络或监听配置问题。请检查：1. Kafka服务器防火墙是否放行了9092端口；2. `server.properties` 中的 `listeners` 是否已修改为非localhost地址；3. Kafka服务是否已重启生效。

<strong>Q：如何确认 Kafka 的 SASL 认证机制是 PLAIN 还是 SCRAM？</strong>
A：KFS配置中 `loginMethod=SASL` 是通用入口。具体的子机制（如 PLAIN, SCRAM-SHA-256）通常由Kafka服务端决定，KFS会根据服务端协商的机制自动适配。若认证失败，请检查Kafka服务端配置的 `sasl.enabled.mechanisms` 与KFS提供的用户名密码是否匹配。

<strong>Q：KFS 中 `replicator.applier.dbms.loginMethod` 可以设为 Kerberos 吗？</strong>
A：可以。若Kafka启用Kerberos，请将 `loginMethod` 设置为 `KERBEROS`，并配置 `property=replicator.applier.dbms.clientConfig=/path/to/jaas.conf` 指向JAAS配置文件。

<strong>Q：Kafka `listeners` 配置为 `PLAINTEXT://0.0.0.0:9092` 是否安全？</strong>
A：`PLAINTEXT` 表示数据未加密传输。在生产环境中，若网络不可信，建议Kafka启用SSL/TLS加密（配置 `listeners=SSL://...`），并在KFS端配置相应的SSL证书信任链。

<strong>Q：KFS 管控平台默认端口是多少？与 Kafka 端口冲突吗？</strong>
A：KFS管控平台默认端口为 <strong>8089</strong>，服务中心为 <strong>8090</strong>，比对服务为 <strong>8091</strong>。Kafka默认业务端口通常为 <strong>9092</strong>。两者端口不同，一般不会冲突。但在HA集群配置中，示例配置可能使用 <strong>8081</strong> 等端口，请注意区分KFS内部HA通信端口与外部Kafka业务端口，避免配置混淆。

## 最佳实践建议

💡 <strong>建议</strong>：在生产环境中，建议将Kafka的 `listeners` 配置为具体的内网IP而非 `0.0.0.0`，并配合网络ACL限制访问源。同时，定期轮换Kafka同步用户的密码，并在KFS配置中更新，以符合安全合规要求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
