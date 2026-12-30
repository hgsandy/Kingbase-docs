# 金仓数据库生态｜Kingbase FlySync SSL配置实操：证书生成与链路加密

本文档旨在指导已部署电科金仓异构数据同步软件[Kingbase FlySync（简称KFS）](https://www.kingbase.com.cn/product/details_552_584.html)的运维工程师完成传输层加密配置。KFS作为数据同步工具，其核心职责是高效、稳定地搬运数据，而<strong>链路加密是保障数据在源端、KFS集群与目标端之间传输安全的关键环节</strong>。通过配置SSL/TLS，可有效防止中间人攻击及数据窃听，满足金融、政务等对数据安全有严格合规要求的场景。

本文适用于已采购KFS并计划开启传输加密的DBA和运维工程师。操作环境基于Linux系统，依赖JDK 1.8及以上版本提供的`keytool`工具。请注意，KFS的SSL配置涉及证书管理、配置文件修改及服务重启，<strong>任何配置错误都可能导致同步链路中断，请务必在测试环境验证后操作</strong>。

## 1. 操作目标

### 1.1 本文适用范围

本指南覆盖从证书生成到服务启用的全流程。适用范围包括KFS管控平台（Manager）与同步节点（Agent）之间的通信加密，以及同步节点与源/目标数据库之间的连接加密。

### 1.2 安全收益说明

启用SSL后，KFS集群内部及与数据库间的通信将采用加密通道。这不仅能防止敏感数据（如用户信息、交易记录）在局域网内被嗅探，还能通过证书认证机制确保连接方身份的真实性。<strong>对于高敏感数据同步场景，开启SSL是基础的安全基线要求</strong>。

## 2. 环境准备

### 2.1 JDK版本要求

KFS的SSL功能依赖Java密钥库工具。根据官方文档指引，<strong>推荐使用JDK 1.8版本</strong>进行证书生成与管理。虽然较新版本的JDK通常向下兼容，但不同版本的`keytool`命令参数可能存在细微差异。

请执行以下命令检查版本：
```bash
java -version
```
确保输出中包含 `1.8.x` 或更高版本。若环境为JDK 11或17，请确认`keytool`命令语法无变化。

### 2.2 前置检查清单

在开始生成证书前，请确认：
1.  <strong>安装用户权限</strong>：操作用户需拥有对目标目录的读写权限。
2.  <strong>端口白名单</strong>：确认为KFS分配的端口（如RMI端口、KUFL端口、管控端口）已在防火墙中放行。
3.  <strong>证书存储路径</strong>：规划好JKS（密钥库）和TS（信任库）文件的存放位置，建议存放在非临时目录，如 `/opt/kfs/ssl/`。

## 3. 证书生成实操（关键步骤）

KFS支持通过JDK自带的`keytool`生成JKS和TS格式的证书。以下是标准生成流程。

### 3.1 生成KFS服务端密钥库（JKS）

此步骤生成包含私钥的服务端密钥库文件。

```bash
keytool -genkeypair -alias flysync_server -keyalg RSA -keysize 2048 -sigalg SHA256withRSA \
-keystore /opt/kfs/ssl/flysync_keystore.jks -storepass <您的密钥库密码> \
-keypass <您的私钥密码> -validity 3650 -dname "CN=KFS-Server, OU=IT, O=Kingbase, L=Beijing, ST=Beijing, C=CN"
```
<strong>预期结果</strong>：当前目录下生成 `flysync_keystore.jks` 文件。

### 3.2 导出服务端证书

为了构建信任链，需要将服务端证书从密钥库中导出。

```bash
keytool -exportcert -alias flysync_server -keystore /opt/kfs/ssl/flysync_keystore.jks \
-storepass <您的密钥库密码> -file /opt/kfs/ssl/server.cer
```
<strong>预期结果</strong>：生成 `server.cer` 文件。

### 3.3 生成客户端信任库（TS）

KFS客户端（或反向连接的服务端）需要信任服务端证书。创建一个空的信任库并导入服务端证书。

```bash
keytool -importcert -alias flysync_server -file /opt/kfs/ssl/server.cer \
-keystore /opt/kfs/ssl/flysync_truststore.ts -storepass <您的信任库密码> -noprompt
```
<strong>预期结果</strong>：生成 `flysync_truststore.ts` 文件。

### 3.4 关键验证：检查证书文件完整性

在修改配置前，务必验证证书是否可用。

```bash
keytool -list -v -keystore /opt/kfs/ssl/flysync_keystore.jks -storepass <您的密钥库密码>
```
<strong>验证方法</strong>：执行后应看到 `Alias name: flysync_server` 及 `Certificate chain length: 1`。若报错，请检查密码或文件路径。

## 4. SSL配置步骤（通用框架）

⚠️ <strong>警告</strong>：由于KFS不同版本或部署模式（HA/单机）的配置文件参数可能存在差异，且知识库中未提供具体的SSL参数键名，<strong>严禁盲目编造参数名</strong>。本节提供通用配置逻辑，请严格参照您所用版本的《用户手册》或联系技术支持获取确切的参数键名（如 `ssl.enable`、`keystore.path` 等）。

### 4.1 定位核心配置文件

KFS的配置文件通常位于安装目录的 `conf` 子目录下，常见文件名包括 `flysync.ini` 或 `config.properties`。
- 对于HA集群，`config.properties` 通常位于各节点的 `conf` 目录。
- 全局配置可能在 `flysync.ini` 中。

### 4.2 启用SSL开关

在配置文件中找到SSL相关段落。通常会有一个布尔值参数用于全局启用或禁用SSL。
<strong>操作</strong>：将类似 `ssl.enable` 或 `transport.protocol` 的参数设置为开启状态。
*示例逻辑（具体键名请以文档为准）：*
```ini
# 示例：启用SSL传输
ssl.enable=true
# 或
transport.protocol=SSL
```

### 4.3 配置证书路径与密码

这是最关键的一步。需要在配置文件中指定上一步生成的JKS和TS文件路径及密码。

<strong>操作</strong>：
1.  找到 `keystore.path` 或类似参数，填入 `/opt/kfs/ssl/flysync_keystore.jks`。
2.  找到 `keystore.password` 参数，填入您在生成JKS时设置的密码。
3.  找到 `truststore.path` 参数，填入 `/opt/kfs/ssl/flysync_truststore.ts`。
4.  找到 `truststore.password` 参数，填入信任库密码。

⚠️ <strong>注意</strong>：确保KFS运行用户对这两个 `.jks` 和 `.ts` 文件拥有<strong>只读权限</strong>。

### 4.4 端口变更说明

<strong>默认端口（如8081、3112、11000）在启用SSL后通常不发生变化</strong>，KFS会在现有端口上协商SSL握手。但部分严格的安全策略可能要求使用专用SSL端口（如8443）。
<strong>建议</strong>：查阅《Kingbase FlySync HA部署手册》中关于“SSL端口”的章节。若文档未明确说明端口切换，则默认复用现有端口。

### 4.5 配置后验证：语法检查

修改配置后，不要立即重启。先使用官方提供的校验工具检查配置合法性。

```bash
# 进入KFS安装目录的bin文件夹
./fspm validate
```
<strong>预期结果</strong>：若无错误输出，说明配置文件语法正确。若有报错，请根据提示修正路径或密码。

## 5. 验证测试

### 5.1 服务启动验证

重启KFS服务以加载新的SSL配置。

```bash
# 使用fspm或replicator命令重启
./replicator start
```
<strong>验证方法</strong>：执行 `fsrepctl services` 或 `fsrepctl -service <服务名> status`，确认输出中 `state: ONLINE`。若状态为 `ERROR`，请检查日志。

### 5.2 链路加密验证（日志/连接测试）

<strong>方法一：日志检查</strong>
查看 `fsrepsvc.log` 或 `replicator-user.log`。搜索关键词 `SSL`、`Handshake` 或 `Cipher`。
<strong>预期结果</strong>：日志中应出现类似 `SSL handshake completed` 或 `Using cipher suite TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256` 的记录，表明加密通道建立成功。

<strong>方法二：抓包测试</strong>
使用 `tcpdump` 抓取相关端口流量。
```bash
tcpdump -i any port 8081 -nn -A | grep -i "SSL\|TLS"
```
<strong>预期结果</strong>：若看到加密后的乱码数据而非明文SQL或数据块，说明SSL生效。若看到明文，则SSL未生效或配置错误。

## 6. 常见问题

### Q: KFS启用SSL后，默认的8081、3112、11000端口是否会自动变为加密端口，还是需要配置新的SSL端口？
A: 证据未明确说明端口映射关系。通常KFS可能复用现有端口进行SSL握手，也可能配置独立端口。请务必查阅您所用版本的《部署手册》中“SSL配置”章节，确认 `rmi-port` 或 `kufl-port` 在SSL模式下的行为，或联系技术支持确认端口策略。

### Q: 生成证书时，`keytool`命令中的别名（alias）和密钥库密码必须与配置文件中的保持一致吗？
A: 是的。配置文件中的密钥库路径、别名（alias）和密码必须与生成证书时设置的完全一致，否则KFS启动时会报 `KeyStoreException` 或 `UnrecoverableKeyException`。

### Q: 我只有一台KFS Manager，需要配置双向SSL（mTLS）吗？
A: 根据KFS架构，Manager与Agent之间通常需要进行双向认证以确保链路安全。建议生成Server证书供Agent验证Manager，同时生成Client证书供Manager验证Agent，或配置统一的信任库。具体取决于您的安全等级要求。

### Q: 配置SSL后，数据同步性能会下降吗？
A: SSL加密会增加CPU开销和网络握手时间，但在千兆/万兆局域网内，对于CDC同步场景，影响通常可忽略不计。若在高并发低延迟场景下，建议进行压测验证。

### Q: 如果忘记了JDK keytool生成的密码，如何重置？
A: `keytool`生成的密钥库一旦遗忘密码，无法直接找回。您需要删除旧的JKS/TS文件，使用相同的别名和主题重新生成证书，并更新KFS配置文件中的密码。

## 7. 最佳实践

### 7.1 证书定期轮换建议

SSL证书具有有效期（如上述示例为3650天）。<strong>建议建立证书到期监控机制</strong>，在证书过期前至少30天进行轮换。轮换流程包括生成新证书、更新配置文件、重启服务。

### 7.2 最小权限原则配置

- <strong>文件权限</strong>：JKS和TS文件应设置为仅KFS运行用户可读（如 `chmod 400`）。
- <strong>网络隔离</strong>：仅允许KFS集群节点及受信任的源/目标数据库IP访问SSL端口。
- <strong>密码管理</strong>：使用强密码策略，并将密码存储在安全的密钥管理服务中，避免明文硬编码在配置文件中（若KFS支持外部密钥引用）。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
