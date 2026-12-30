# 金仓数据库生态｜Kingbase FlySync SSL加密连接配置实操指南

本文档旨在指导已采购电科金仓异构数据同步软件Kingbase FlySync（简称KFS）的DBA和运维工程师，在生产环境中配置SSL加密连接。操作目标是利用JDK 1.8环境，通过`keytool`生成密钥库与证书，并在KFS配置中启用加密传输，以保障异构数据同步过程中的数据安全。

适用环境为Linux操作系统，要求已安装JDK 1.8。本文聚焦于KFS作为独立数据同步软件自身的SSL配置，不涉及底层数据库内核的SSL设置。

## 1. 操作目标与适用环境

在数据同步场景中，明文传输存在被窃听或篡改的风险。KFS支持通过SSL加密连接进行数据传输，确保源端与目标端之间的同步链路安全。

<strong>操作目标</strong>：完成KFS服务端的SSL证书生成、密钥库导入及配置文件修改，实现基于SSL的数据传输加密。

<strong>适用环境</strong>：
- 操作系统：Linux（主流发行版）
- Java环境：<strong>JDK 1.8</strong>（必须版本，其他版本可能存在兼容性问题）
- 软件版本：Kingbase FlySync（具体版本兼容性建议向厂商确认）

## 2. 环境准备

在开始配置前，需确保运行KFS的服务节点满足基础环境要求。

### 2.1 系统前置检查清单

1. 确认服务器时间同步正常，证书有效期验证依赖系统时间。
2. 确认防火墙已开放KFS所需端口，包括默认管控平台端口<strong>8089</strong>、服务中心端口<strong>8090</strong>及比对服务端口<strong>8091</strong>。
3. 确认HA集群节点间通信端口<strong>8081</strong>已互通（若启用HA）。

### 2.2 JDK 1.8 环境验证

KFS的SSL模块依赖JDK 1.8提供的`keytool`工具。请执行以下命令验证环境：

```bash
java -version
```

预期结果：输出中包含 `version "1.8.x"` 字样。若版本低于1.8或高于1.8（如11/17），可能导致SSL握手失败或证书解析异常。

## 3. SSL 证书生成与密钥库创建

本步骤使用JDK自带的`keytool`生成服务端密钥库和信任库。

<strong>⚠️ 警告</strong>：生成的密钥库文件（`.jks`）包含私钥，请严格限制文件权限（建议 `chmod 600`），并妥善保管密码。

### 3.1 生成服务端密钥库 (Keystore)

在KFS安装目录下创建安全目录，并生成密钥库。

```bash
# 创建目录
mkdir -p /opt/kfs/ssl

# 生成密钥库 flysync_keystore.jks
# 注意：-validity 设置证书有效期，建议生产环境设置较长周期
keytool -genkeypair -alias flysync -keyalg RSA -keysize 2048 \
  -keystore /opt/kfs/ssl/flysync_keystore.jks \
  -storepass <your_keystore_password> \
  -keypass <your_key_password> \
  -validity 3650 \
  -dname "CN=kingbase-flysync-server, OU=IT, O=Kingbase, L=Beijing, ST=Beijing, C=CN"
```

预期结果：生成 `/opt/kfs/ssl/flysync_keystore.jks` 文件。

### 3.2 导出服务器证书 (Server Certificate)

从密钥库中导出公钥证书，用于分发给客户端或构建信任库。

```bash
keytool -exportcert -alias flysync \
  -keystore /opt/kfs/ssl/flysync_keystore.jks \
  -storepass <your_keystore_password> \
  -file /opt/kfs/ssl/server.cer
```

预期结果：生成 `/opt/kfs/ssl/server.cer` 文件。

### 3.3 创建信任库 (Truststore) 并导入证书

KFS服务自身也需要信任自己的证书（或在双向认证场景下信任客户端证书）。此处演示创建信任库并导入服务端证书。

```bash
# 创建信任库
keytool -importcert -alias flysync \
  -file /opt/kfs/ssl/server.cer \
  -keystore /opt/kfs/ssl/flysync_truststore.ts \
  -storepass <your_truststore_password> \
  -noprompt
```

预期结果：生成 `/opt/kfs/ssl/flysync_truststore.ts` 文件，提示“证书已添加到密钥库中”。

## 4. KFS 配置步骤

KFS通过配置文件指定密钥库和信任库路径。由于不同版本参数键名可能存在差异，请根据实际版本文档调整。

### 4.1 关键配置文件定位

主要配置文件通常位于KFS安装目录下的 `conf` 或 `config` 子目录中，常见文件名为 `config.properties` 或同步任务配置文件。

### 4.2 SSL 相关参数配置框架

在配置文件中添加或修改SSL相关参数。由于知识库未提供确切键名，以下提供通用配置框架，<strong>具体键名需查阅对应版本的《KFS配置参数参考手册》</strong>。

```properties
# 示例配置框架，请替换为实际版本支持的键名
# 启用SSL
ssl.enabled=true

# 指定密钥库路径
ssl.keystore.path=/opt/kfs/ssl/flysync_keystore.jks
ssl.keystore.password=<your_keystore_password>

# 指定信任库路径
ssl.truststore.path=/opt/kfs/ssl/flysync_truststore.ts
ssl.truststore.password=<your_truststore_password>

# 指定密钥库类型
ssl.keystore.type=JKS
```

<strong>💡 建议</strong>：配置完成后，务必检查路径是否正确，密码是否包含特殊字符（若包含特殊字符，建议将密码放入独立文件并通过变量引用，避免配置解析错误）。

### 4.3 HA 集群节点间 SSL 配置注意事项

若部署KFS HA集群，节点间通信（默认端口<strong>8081</strong>）也需考虑加密。

1. <strong>端口一致性</strong>：启用SSL后，底层TCP端口<strong>8081</strong>保持不变，SSL在传输层之上建立加密隧道。
2. <strong>证书互信</strong>：HA集群所有节点必须使用相同的信任库，或相互信任对方的证书。确保每个节点的 `flysync_truststore.ts` 包含集群内所有节点的证书。
3. <strong>配置同步</strong>：HA节点间的 `config.properties` 中的 `nodeLists` 和 `nodeId` 必须保持一致，且SSL参数需在各节点同步配置。

## 5. 验证测试

配置完成后，需验证SSL连接是否生效及同步是否正常。

### 5.1 服务启动与日志检查

重启KFS服务，检查日志文件 `fsrepsvc.log` 和 `replicator-user.log`。

```bash
# 查看启动日志，搜索SSL相关关键词
grep -i "ssl\|tls\|certificate" /opt/kfs/logs/fsrepsvc.log
```

预期结果：日志中应出现SSL握手成功、证书加载成功的记录，<strong>无SSLHandshakeException或CertificateException错误</strong>。

### 5.2 连接加密验证方法

使用网络抓包工具（如 `tcpdump` 或 `Wireshark`）抓取KFS通信端口（如8081或同步端口）的数据包。

```bash
# 示例：抓取8081端口流量
tcpdump -i any port 8081 -w /tmp/kfs_ssl.pcap
```

预期结果：在Wireshark中打开抓包文件，查看TLS握手过程。若配置成功，应能看到 <strong>TLS Client Hello</strong> 和 <strong>TLS Server Hello</strong> 消息，且后续数据传输内容为加密密文，而非明文SQL或数据块。

<strong>💡 建议</strong>：在生产环境验证时，建议先在测试环境进行抓包验证，确认加密生效后再切换至生产环境。

## 6. 常见问题

### 6.1 证书信任失败排查

<strong>Q: 配置后连接报错 "Untrusted Certificate" 或 "PKIX path building failed"？</strong>
A: 这通常意味着客户端或KFS服务端的信任库中未包含服务器证书。请检查 `ssl.truststore.path` 指向的 `truststore` 文件中是否已导入 `server.cer`。若为双向认证，还需确保证书链完整。

### 6.2 HA 集群通信中断处理

<strong>Q: 启用SSL后，HA集群节点间心跳丢失？</strong>
A: 检查各节点的 `flysync_truststore.ts` 是否一致。HA集群要求所有节点互信，若某节点证书未导入其他节点的信任库，会导致节点间通信被SSL层拒绝。同时，确认端口<strong>8081</strong>在防火墙中已放行。

### 6.3 端口冲突与防火墙策略

<strong>Q: 服务启动失败，提示端口被占用？</strong>
A: 确认默认端口未被其他服务占用。KFS默认使用RMI端口<strong>11000</strong>、KUFL端口<strong>3112</strong>、管控平台<strong>8089</strong>、服务中心<strong>8090</strong>及HA通信端口<strong>8081</strong>。若自定义端口，请确保防火墙策略已更新。

## 7. 最佳实践

### 7.1 证书生命周期管理

SSL证书具有有效期。建议建立证书轮换机制，在证书过期前至少30天生成新证书并更新KFS配置。

<strong>💡 建议</strong>：使用自动化脚本定期检查证书有效期，并在过期前自动触发证书更新流程，避免同步服务因证书过期而中断。

### 7.2 性能与安全平衡建议

SSL加密会增加CPU开销和网络延迟。对于高吞吐量的同步场景，建议：

1. <strong>硬件加速</strong>：若性能瓶颈明显，可评估使用支持SSL加速的硬件或优化JVM参数。
2. <strong>最小权限原则</strong>：密钥库文件权限设为 `600`，仅KFS运行用户可读。
3. <strong>网络隔离</strong>：在可能的情况下，将KFS同步链路部署在内网隔离环境中，结合SSL实现纵深防御。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
