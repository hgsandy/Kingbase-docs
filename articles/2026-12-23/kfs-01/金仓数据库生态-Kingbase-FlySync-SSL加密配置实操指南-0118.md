# 金仓数据库生态｜Kingbase FlySync SSL加密配置实操指南

本文档旨在指导已部署电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的运维工程师，完成源端与目标端之间数据传输通道的SSL加密配置。通过配置SSL，可确保同步链路中的数据在传输过程中被加密，防止窃听或篡改，满足企业安全合规要求。操作环境需基于JDK 1.8，配置涉及密钥库（JKS）与信任库（Truststore）的生成，并在KFS配置文件中正确引用证书路径。

## 1. 操作目标

本指南的核心目标是实现KFS同步链路的数据加密。KFS作为独立于数据库运行的数据同步软件，其同步服务（Replicator）与提取器（Extractor）之间的通信，以及HA集群节点间的通信，均支持SSL加密。配置完成后，<strong>源端与目标端之间的所有同步数据将通过加密通道传输</strong>，确保数据在公网或不可信网络环境下的安全性。

## 2. 环境准备

在开始配置之前，必须确保服务器环境满足KFS对SSL加密的基础要求，并确认相关端口未被占用。

### 2.1 JDK环境要求

KFS的SSL加密功能依赖Java密钥工具（keytool）。根据官方证据，<strong>必须使用JDK 1.8环境</strong>进行证书生成与配置。请勿使用其他版本的JDK，以免出现兼容性问题导致同步服务启动失败。

请执行以下命令检查Java版本：
```bash
java -version
```
预期结果：输出中包含 `1.8` 或 `1.8.x` 字样。若版本不符，请切换至JDK 1.8环境。

### 2.2 端口与前置检查

KFS各组件默认使用特定端口进行通信，配置SSL时需确保这些端口在防火墙中已开放，且未被其他进程占用。以下是关键端口及其默认值：

*   <strong>RMI端口</strong>：默认 <strong>11000</strong>，用于服务间远程调用。
*   <strong>KUFL端口</strong>：默认 <strong>3112</strong>，用于源端日志捕获与传输。
*   <strong>HA节点端口</strong>：默认 <strong>8081</strong>，用于高可用集群节点间通信。

⚠️ <strong>警告</strong>：请勿随意修改默认端口，除非您熟悉KFS的网络架构并已完成所有相关配置文件的端口替换。若需自定义端口，请确保在 `flysync.ini` 和 `config.properties` 中同步更新。

## 3. 证书生成（关键步骤）

SSL加密的核心是证书。我们需要使用JDK 1.8自带的 `keytool` 工具生成服务端密钥库、服务端证书以及客户端信任库。

### 3.1 生成密钥库与证书

密钥库（Keystore）包含私钥和证书，用于服务端身份认证。

1.  <strong>生成密钥库</strong>：
    ```bash
    keytool -genkeypair -alias flysync_server -keyalg RSA -keysize 2048 -keystore flysync_keystore.jks -validity 3650
    ```
    执行过程中需设置密钥库密码及个人信息（CN、OU、O、L、C、ST）。<strong>请牢记设置的密码</strong>，后续配置需引用。

2.  <strong>导出服务端证书</strong>：
    ```bash
    keytool -export -alias flysync_server -keystore flysync_keystore.jks -file server.cer
    ```
    此命令将生成 `server.cer` 文件，该文件将用于生成信任库。

### 3.2 生成信任库

信任库（Truststore）包含受信任的证书，用于客户端验证服务端身份。

1.  <strong>生成信任库并导入服务端证书</strong>：
    ```bash
    keytool -import -alias flysync_server -file server.cer -keystore flysync_truststore.ts
    ```
    执行时需设置信任库密码。导入成功后，<strong>客户端（如监控工具或需验证连接的脚本）将信任由该密钥库签发的服务端证书</strong>。

确保生成的三个文件位于KFS安装目录下的 `conf` 或专门的 `ssl` 目录中，并设置严格的文件权限（如 `chmod 600`），防止私钥泄露。

## 4. KFS配置步骤

KFS的配置主要通过 `flysync.ini` 和 `config.properties` 完成。由于知识库未提供具体的SSL参数键名（如 `ssl.keystore.path`），以下配置基于通用框架描述，<strong>具体参数名需参考您所用KFS版本的官方文档或联系厂商确认</strong>。

### 4.1 配置文件定位

*   <strong>flysync.ini</strong>：位于 `$HOME` 或安装目录，包含全局默认配置及各服务段配置。
*   <strong>config.properties</strong>：位于HA包 `conf` 目录下，仅包含HA集群相关的四个核心键：`dataPath`、`groupId`、`nodeId`、`nodeLists`。

### 4.2 SSL参数设置

在 `flysync.ini` 的相关服务段（如 `[mysql_master]` 或 `[kes_slave]`）中，需添加SSL证书路径引用。虽然具体键名未知，但通常包括以下逻辑配置：

1.  <strong>启用SSL</strong>：在对应服务段添加类似 `ssl-enabled=true` 的参数（具体键名需核实）。
2.  <strong>指定密钥库路径</strong>：指向 `flysync_keystore.jks`。
3.  <strong>指定信任库路径</strong>：指向 `flysync_truststore.ts`。
4.  <strong>设置密码</strong>：分别设置密钥库密码和信任库密码。

示例配置结构（<strong>注意：以下为结构示例，非确切键名</strong>）：
```ini
[mysql_master]
role=master
# ... 其他原有配置 ...
# SSL配置示例（具体键名请查阅版本文档）
ssl-enabled=true
ssl-keystore-path=/opt/kfs/conf/flysync_keystore.jks
ssl-keystore-password=<密钥库密码>
ssl-truststore-path=/opt/kfs/conf/flysync_truststore.ts
ssl-truststore-password=<信任库密码>
```

对于HA集群，需在 `config.properties` 或HA相关配置中指定节点间通信的SSL证书路径，确保所有HA节点使用相同的信任库以相互信任。

⚠️ <strong>警告</strong>：配置SSL后，<strong>源端和目标端的KFS服务必须同时启用SSL</strong>，且证书链必须完整匹配。若一端启用而另一端未启用，或证书不匹配，同步服务将启动失败或连接中断。

## 5. 验证测试

配置完成后，必须通过以下步骤验证SSL连接是否生效。

### 5.1 服务启动验证

重启KFS服务以加载新配置。

1.  <strong>停止服务</strong>：
    ```bash
    fsrepctl stop
    ```
2.  <strong>启动服务</strong>：
    ```bash
    replicator start
    ```
3.  <strong>检查状态</strong>：
    ```bash
    fsrepctl services
    ```
    预期结果：服务状态显示为 `state: ONLINE`。若出现 `ERROR` 或启动失败，请检查日志文件 `fsrepsvc.log` 或 `replicator-user.log`，查看是否有SSL握手失败的错误信息。

### 5.2 链路加密验证

1.  <strong>查看日志</strong>：在 `replicator-user.log` 中搜索 `SSL` 或 `Cipher` 关键字，确认连接建立时使用了加密套件。
2.  <strong>网络抓包</strong>：使用 `tcpdump` 或 `Wireshark` 抓取RMI（11000）或KUFL（3112）端口的流量。
    ```bash
    tcpdump -i any port 11000 -w ssl_test.pcap
    ```
    预期结果：抓包内容应为乱码或加密数据，而非明文SQL或日志数据。若能看到明文，则SSL配置未生效。

## 6. 常见问题

### Q：KFS SSL加密是否支持JDK 11或更高版本？
A：根据当前官方证据，<strong>KFS SSL加密功能明确要求使用JDK 1.8环境</strong>。使用其他版本可能导致证书生成或加载失败，建议严格遵循JDK 1.8要求。

### Q：生成JKS密钥库时，私钥别名（alias）是否有固定要求？
A：证据中未指定固定别名。通常使用如 `flysync_server` 等易于识别的名称即可，但<strong>必须确保在配置文件中引用的别名与生成时设置的一致</strong>。

### Q：如果HA节点（8081）和同步服务端口（11000）都启用SSL，配置方式是否相同？
A：HA节点间通信与同步服务间通信均使用SSL，但<strong>具体配置参数可能因组件不同而异</strong>。HA配置通常在 `config.properties` 或HA专属配置中，而同步配置在 `flysync.ini` 的服务段中。需分别配置，确保证书链互通。

### Q：客户端连接时，如何确保信任库中包含服务端证书？
A：必须使用 `keytool -import` 命令将服务端导出的 `server.cer` 导入到客户端的 `flysync_truststore.ts` 中。若信任库中缺少该证书，客户端将因无法验证服务端身份而拒绝连接。

### Q：配置SSL后，同步性能会有显著下降吗？
A：SSL加密会增加CPU开销和网络握手时间，<strong>对性能有一定影响</strong>，但在现代硬件上通常可接受。若出现性能瓶颈，建议检查网络带宽及服务器CPU负载，必要时优化同步批处理大小。

## 7. 最佳实践

💡 <strong>建议</strong>：<strong>定期轮换证书</strong>。SSL证书通常有有效期（如示例中的3650天），请在证书过期前至少一个月完成轮换，避免同步服务因证书过期而中断。轮换时需同步更新源端和目标端的密钥库与信任库。

💡 <strong>建议</strong>：<strong>保护私钥文件</strong>。`flysync_keystore.jks` 包含私钥，一旦泄露，SSL加密形同虚设。请设置文件权限为 `600`，并限制访问用户仅为KFS运行用户。

💡 <strong>建议</strong>：<strong>统一密码管理</strong>。密钥库密码和信任库密码应纳入企业密码管理体系，避免硬编码在配置文件中明文存储（若KFS支持加密存储配置，请启用）。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
