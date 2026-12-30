# 金仓数据库生态｜Kingbase FlySync SSL加密配置：证书生成与安装实操

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

本文旨在指导运维工程师为电科金仓异构数据同步软件Kingbase FlySync（简称KFS）配置SSL加密传输，以满足生产环境对数据链路安全合规的要求。操作环境基于Linux服务器，依赖JDK 1.8及以上版本提供的`keytool`工具。KFS支持通过标准JDK工具生成密钥库和信任库，并在同步服务配置中启用SSL。

## 1. 操作目标与适用环境

本操作适用于已部署KFS的DBA和运维工程师。目标是在源数据库与目标数据库之间建立加密的同步链路，防止数据在传输过程中被窃听或篡改。

**适用环境：**
- **操作系统**：Linux或Windows服务器。
- **软件依赖**：JDK 1.8或更高版本。
- **KFS版本**：企业版（依据技术资料，企业版明确支持同步数据传输压缩及高级安全特性）。

**前置检查：**
1. 确认`keytool`命令可用，通常位于`$JAVA_HOME/bin/`目录下。
2. 确认KFS同步服务处于停止状态，因为修改证书配置后需要重启服务才能生效。

## 2. 证书生成与安装实操

KFS支持使用SSL进行加密连接传输，需通过JDK工具生成证书并配置相关参数。以下是基于确凿证据的证书生成步骤。

### 步骤 1：生成服务器密钥库 (Keystore)

在KFS服务器本地执行以下命令，生成包含私钥的密钥库文件。

```bash
keytool -genkeypair -alias flysync_server -keyalg RSA -keysize 2048 -keystore flysync_keystore.jks -validity 3650
```

**预期结果：** 当前目录下生成`flysync_keystore.jks`文件。
**注意：** 执行过程中需设置并牢记密钥库密码及密钥密码，后续配置中必须使用相同的密码。

### 步骤 2：导出服务器证书

从密钥库中导出公钥证书，以便分发给对端建立信任。

```bash
keytool -export -alias flysync_server -file server.cer -keystore flysync_keystore.jks
```

**预期结果：** 当前目录下生成`server.cer`文件。

### 步骤 3：生成客户端信任库 (Truststore)

将导出的证书导入到信任库中，KFS客户端将使用此信任库验证服务器身份。

```bash
keytool -import -alias flysync_server -file server.cer -keystore flysync_truststore.ts
```

**预期结果：** 当前目录下生成`flysync_truststore.ts`文件，其中包含对服务器的信任。

### 步骤 4：文件分发

将生成的`.jks`密钥库和`.ts`信任库文件拷贝至KFS服务器指定目录，例如`/opt/kingbase/flysync/conf/certs/`。确保KFS服务运行用户对这两个文件具有读取权限。

## 3. 配置步骤（通用框架指引）

**⚠️ 警告：** 以下参数名为通用示例，**具体键名（Key Name）需参考对应版本的官方文档**。严禁直接复制以下参数名而不查阅官方文档，不同版本可能存在差异。

### 步骤 1：修改同步服务配置

在KFS的配置文件（通常为`flysync.properties`或`ksyncer.conf`，视具体模块而定）中添加或修改SSL相关参数。

```ini
# 示例配置框架，请根据实际文档调整键名
ssl.enable=true
keystore.path=/opt/kingbase/flysync/conf/certs/flysync_keystore.jks
keystore.password=REDACTED
truststore.path=/opt/kingbase/flysync/conf/certs/flysync_truststore.ts
truststore.password=REDACTED
```

**预期结果：** 配置文件保存成功，包含完整的SSL路径和密码信息。

### 步骤 2：源端与目标端一致性配置

确保源端和目标端的KFS实例均配置相同的SSL参数。如果配置双向认证（Mutual TLS），则源端的信任库需包含目标端的证书，目标端的信任库需包含源端的证书。

**验证方法：** 检查两端配置文件中的`keystore.path`和`truststore.path`是否指向正确的文件，且密码无误。

## 4. 验证测试

配置完成后，需重启KFS服务并验证加密链路是否建立成功。

### 步骤 1：重启KFS服务

使用系统服务管理命令重启KFS同步服务。

```bash
systemctl restart kingbase-flysync
```

**预期结果：** 服务状态变为`active (running)`。

### 步骤 2：日志验证

查看KFS日志文件（如`ksyncer.log`或`server.log`），确认SSL握手成功。

**预期结果：** 日志中出现`SSL connection established`或`TLS handshake successful`字样，且无`SSLException`报错。

### 步骤 3：网络抓包验证（可选）

使用`tcpdump`或Wireshark抓取同步端口流量，验证数据包内容是否为加密乱码，而非明文SQL语句。

**预期结果：** 抓包结果显示数据内容为加密后的二进制流，无法直接读取。

## 5. 常见问题

### Q：KFS SSL加密配置中，密钥库和信任库的具体配置参数名是什么？
A：具体参数名（如`ssl.enable`、`keystore.path`）需查阅对应版本的官方文档。不同版本可能使用不同的键名，建议优先参考官方文档。

### Q：证书生成时，`-alias`参数在KFS中有什么特殊要求吗？
A：`-alias`用于标识密钥库中的条目，建议设置为具有描述性的名称（如`flysync_server`），便于管理。只要后续配置中引用的`keystore.path`和`keystore.password`正确，alias名称不影响功能。

### Q：如果源库和目标库都是KingbaseES，KFS SSL配置是否需要额外的数据库端配置？
A：不需要。KFS在应用层进行数据同步，SSL配置仅在KFS服务与数据库连接之间生效。KingbaseES数据库本身的SSL配置是独立的，KFS的SSL配置不依赖数据库端的SSL开关。

### Q：KFS支持双向SSL认证（Mutual TLS）吗？如何配置？
A：KFS支持双向SSL认证。配置时，需确保源端KFS的信任库包含目标端KFS的证书，目标端KFS的信任库包含源端KFS的证书。具体配置参数需参考官方文档中的双向认证章节。

### Q：启用SSL后，同步延迟会有明显增加吗？如何优化？
A：SSL加密会消耗少量CPU资源进行加解密，但KFS企业版支持传输压缩，建议结合使用以平衡安全与带宽。若延迟明显增加，可检查CPU负载，或考虑升级硬件资源。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
