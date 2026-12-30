# 金仓数据库 KingbaseES 实例 SSL/TLS 双向认证配置实战：从原理到落地

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0a3b5cca-d18d-4eb9-8403-2c7de2896569.webp)


你是否曾遇到过这样的困境：在开发环境中，数据库连接畅通无阻，一旦部署到生产环境，因为网络策略收紧或安全合规要求，原本简单的密码认证突然被禁止，导致业务连接频频中断？或者，当你试图通过公网或不可信的网络传输敏感数据时，内心总有一丝不安：这些数据在传输过程中是否会被窃听？是否有人伪造服务器身份，诱导客户端连接到一个恶意节点？

在日益复杂的网络环境中，数据库作为核心信息资产，其通信安全已不再是“锦上添花”，而是“底线要求”。许多行业法规（如网络安全法、等级保护制度）明确要求对敏感数据的传输进行加密，而仅仅依靠用户名和密码认证，无法解决中间人攻击（MITM）和身份仿冒的风险。

本文将深入探讨金仓数据库 KingbaseES 实例的 SSL/TLS 双向认证配置步骤。我们将从技术原理出发，结合具体的配置步骤，展示如何通过建立完整的证书信任链，实现通信双方的严格身份验证和数据加密传输，从而满足高安全标准的合规性要求。

## 为什么需要双向认证？

在传统的数据库连接中，客户端通常只验证服务器的身份（例如通过检查证书域名），而服务器往往只验证客户端的用户名和密码。这种单向或弱认证模式存在明显的安全盲区：

1.  <strong>数据机密性缺失</strong>：如果不使用加密通道，数据包在网络中传输时可能被截获。即使数据本身是加密存储的，明文传输依然会导致信息泄露。
2.  <strong>身份仿冒风险</strong>：默认情况下，如果客户端不验证服务器证书，攻击者可以通过修改 DNS 记录或接管服务器 IP 地址，伪造服务器身份，诱导客户端连接。
3.  <strong>未授权访问</strong>：仅依靠密码认证，一旦密码泄露或被暴力破解，攻击者即可直接接入数据库。

金仓数据库 KingbaseES 支持基于 SSL/TLS 协议的双向认证（Mutual Authentication），利用该协议实现通信双方的严格身份验证和数据加密传输：

*   <strong>数据机密性</strong>：通过 TLS 加密通道传输数据，即使数据包被截获，攻击者也无法解读其内容。
*   <strong>数据完整性</strong>：TLS/SSL 协议能检测数据在传输过程中是否被恶意篡改，确保接收到的数据与发送的数据完全一致。
*   <strong>身份真实性</strong>：在双向认证模式下，不仅客户端验证服务器身份，服务器也会验证客户端身份，仅允许持有合法证书的授权客户端连接。

这种机制有效抵御了中间人攻击和非授权访问，是满足行业合规性要求的基础举措。

## 技术原理：构建信任链

要理解 SSL 配置，首先需要理解“信任链”的概念。SSL/TLS 的核心在于非对称加密和数字证书。

*   <strong>CA（证书颁发机构）</strong>：信任的根。它负责签发证书，就像公安局负责签发身份证。
*   <strong>服务端证书</strong>：服务器的“身份证”，证明服务器的身份。
*   <strong>客户端证书</strong>：客户端的“身份证”，证明客户端的身份。
*   <strong>私钥</strong>：用于解密和签名，必须严格保密，就像你的身份证号码和签名印章。

在双向认证中，服务器和客户端都需要向对方出示自己的证书，并验证对方证书是否由受信任的 CA 签发。这就像进入一个高安全级别的实验室，不仅保安要查验你的身份证（客户端证书），你也要确认保安的身份牌（服务器证书）是真的。

金仓数据库 KingbaseES 提供了灵活的 SSL 配置选项，允许管理员根据安全需求，从简单的单向加密到严格的双向证书认证进行灵活配置。

## 配置实战：从零搭建证书体系

以下配置基于 KingbaseES 企业版环境，根据实际环境配置数据库端口及 SSL 协议支持版本。

### 第一步：生成 CA 根证书

首先，我们需要建立一个信任根。使用 OpenSSL 工具生成 CA 私钥和自签名根证书。

```bash
# 生成 CA 私钥
openssl genrsa -out rootca.key 2048

# 生成自签名根证书（有效期 20 年）
openssl req -new -x509 -days 7300 -key rootca.key -out rootca.crt
```

生成的 `rootca.key` 和 `rootca.crt` 将作为整个信任体系的基石。服务端和客户端都需要持有 `rootca.crt` 来验证对方证书的真实性。

### 第二步：签发服务端和客户端证书

接下来，分别为服务端和客户端生成私钥和证书请求，并使用 CA 签发正式证书。

<strong>1. 服务端证书生成：</strong>

```bash
# 生成服务端私钥
openssl genrsa -out kesserver.key 2048

# 生成服务端证书请求
openssl req -new -key kesserver.key -out kesserver.csr

# 使用 CA 签发服务端证书（有效期 10 年）
openssl x509 -req -days 3650 -in kesserver.csr -CA rootca.crt -CAkey rootca.key -CAcreateserial -out kesserver.crt
```

<strong>2. 客户端证书生成：</strong>

```bash
# 生成客户端私钥
openssl genrsa -out kingbase.key 2048

# 生成客户端证书请求
openssl req -new -key kingbase.key -out kingbase.csr

# 使用 CA 签发客户端证书
openssl x509 -req -days 3650 -in kingbase.csr -CA rootca.crt -CAkey rootca.key -CAcreateserial -out kingbase.crt
```

<strong>3. 客户端私钥格式转换：</strong>

对于 JDBC 工具或数据库对象管理工具，可能需要将客户端私钥转换为 PKCS#8 格式：

```bash
openssl pkcs8 -topk8 -inform PEM -in kingbase.key -outform PEM -nocrypt -out kingbase.pk8
```

### 第三步：服务端配置

将生成的证书文件部署到数据库数据目录，并修改配置文件。

<strong>1. 文件部署：</strong>

将 `rootca.crt`、`kesserver.crt`、`kesserver.key` 复制到数据库数据目录（例如 `/data`）。

<strong>2. 修改 `kingbase.conf`：</strong>

开启 SSL 功能，并指定 CA 证书文件（用于验证客户端证书）：

```ini
ssl = on
ssl_ca_file = 'rootca.crt'
```

<strong>3. 修改 `sys_hba.conf`：</strong>

强制要求 SSL 连接，并启用客户端证书验证。将 `host` 修改为 `hostssl`，并在方法后添加 `clientcert=1`：

```text
# TYPE  DATABASE        USER            ADDRESS                 METHOD
hostssl all             all             0.0.0.0/0             scram-sha-256 clientcert=1
```

这里 `clientcert=1` 表示要求客户端提供证书。如果使用 `verify-ca`，则仅验证证书是否由受信任的 CA 签发；如果使用 `verify-full`，则还会验证证书中的域名或 IP 是否与连接地址匹配，安全性更高。

<strong>4. 权限设置：</strong>

确保所有证书和私钥文件的权限为 `600`，防止未授权访问：

```bash
chmod 600 rootca.crt kesserver.crt kesserver.key kingbase.crt kingbase.key
```

### 第四步：客户端配置

将客户端证书部署到用户主目录下的 `.kingbase` 目录中。

```bash
mkdir -p ~/.kingbase
cp rootca.crt kingbase.crt kingbase.pk8 ~/.kingbase/
chmod 600 ~/.kingbase/*
```

### 第五步：验证连接

重启数据库服务后，使用 `ksql` 客户端进行连接测试，并通过系统视图确认加密状态。

```bash
# 连接数据库
ksql -h <server_ip> -p <port> -U kingbase -d testdb

# 在数据库内查询 SSL 状态
SELECT * FROM sys_stat_ssl;
```

如果 `sys_stat_ssl` 视图中显示 `ssl` 为 `t`（true），且 `protocol` 为支持的 TLS 版本，则表明 SSL 双向认证成功，通信通道已加密。

## 关键注意事项与最佳实践

在实际生产环境中配置 SSL 时，有几个关键点需要特别注意：

1.  <strong>私钥 PIN 码</strong>：如果私钥文件设置了 PIN 码，服务器在启动或重新加载配置时需要输入 PIN 码。注意，在 Windows 系统上，带 PIN 码的私钥文件可能无法使用。
2.  <strong>证书撤销列表（CRL）</strong>：可以通过配置 `ssl_crl_file` 参数来启用 CRL 检查，以便在证书过期前吊销其有效性。
3.  <strong>服务器行为</strong>：服务器在启动时读取 SSL 配置文件。如果在 Windows 系统上，每当为新客户端连接生成新的后端进程时，这些配置也会被重新读取。如果配置有误，服务器将拒绝启动。
4.  <strong>避免冲突</strong>：在 `sys_hba.conf` 中配置认证策略时，要确保 `hostssl` 规则与 `host` 规则不冲突。如果策略配置不当，可能导致原有认证失效，造成数据库连接中断。

## 结语

金仓数据库 KingbaseES 的 SSL/TLS 双向认证配置，虽然步骤稍显繁琐，但它是构建数据安全防线的基石。通过建立完整的证书信任链，你不仅能保护数据传输的机密性和完整性，还能严格验证通信双方的身份，从而满足高等级的安全合规要求。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
