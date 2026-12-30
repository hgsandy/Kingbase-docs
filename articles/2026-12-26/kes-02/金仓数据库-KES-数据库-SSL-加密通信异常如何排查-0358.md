# 金仓数据库 KES 数据库 SSL 加密通信异常如何排查

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/0d3f456f-bb6c-45b5-a9c1-bf71dcc1ac1c.webp)


你是否遇到过这样的场景：配置了金仓数据库 KingbaseES 的 SSL 加密通信后，业务连接突然中断，或者客户端报出一串晦涩的认证错误？在网络环境日益复杂的今天，数据库作为核心信息资产，其通信安全至关重要。金仓数据库 KingbaseES 支持基于 SSL/TLS 协议的双向认证加密传输，虽然这为数据提供了重要的安全保障，但也让连接配置变得更为严谨。

当加密通道建立失败时，问题往往隐藏在证书信任链、配置文件参数或客户端连接字符串的细节中。本文将带你从零开始，理解双向认证背后的信任逻辑，并掌握排查 SSL/TLS 通信异常的实用方法，确保你的数据在传输过程中不被窃听、不被篡改，且通信双方身份真实可信。

## 理解双向认证的信任模型

在排查问题之前，首先要明白金仓数据库 SSL/TLS 双向认证的核心逻辑。与普通单向验证不同，双向认证要求通信双方必须互相验证身份。这需要一个可信的第三方机构（CA，Certificate Authority）来为双方签发数字证书，类似于现实生活中的公安局为公民签发身份证。

整个配置过程围绕三个关键角色展开：
- <strong>根证书颁发机构（CA）</strong>：整个信任体系的信任锚点，拥有自签名证书。
- <strong>KES 数据库服务端</strong>：需要向客户端证明“我是可信的 KES 服务器”。
- <strong>数据库客户端（ksql/JDBC 工具）</strong>：需要向服务端证明“我是经过授权的合法用户”。

配置的整体逻辑是一个层层递进的信任链构建过程：建立信任根（CA）→ 为通信双方签发身份凭证（证书）→ 配置服务端，使其“持证上岗”并“查验来客”→ 配置客户端，使其“亮证访问”→ 双方握手成功，建立加密通道。如果这个链条中的任何一环断裂，比如客户端不信任服务端证书，或者服务端不信任客户端证书，连接就会失败。

## 证书文件规划与部署检查

通信异常最常见的原因是证书文件缺失、格式错误或权限不当。在金仓数据库 KingbaseES 的配置中，证书文件的规划与部署是排查的第一步。我们需要确保服务端和客户端都持有正确的证书文件。

以下是标准的证书文件规划与用途对照：

| 文件名 | 说明 | 用途 |
|--------|------|------|
| `rootca.key` | CA 根证书私钥 | 签发服务端与客户端证书 |
| `rootca.crt` | CA 根证书（自签名） | 作为信任锚点，服务端与客户端均需持有 |
| `kingbase.key` | KES 服务端私钥 | 服务端身份认证 |
| `kingbase.csr` | KES 服务端证书请求文件 | 向 CA 申请证书时的中间文件 |
| `kingbase.crt` | KES 服务端证书 | 由 CA 签发，部署于服务端 |
| `client.key` | 客户端私钥 | 客户端身份认证（ksql 使用） |
| `client.csr` | 客户端证书请求文件 | 向 CA 申请证书时的中间文件 |
| `client.crt` | 客户端证书 | 由 CA 签发，部署于客户端 |
| `client.pk8` | 客户端私钥（PKCS#8 格式） | JDBC 工具（数据库对象管理工具）使用 |

<strong>排查要点：</strong>
1. <strong>服务端证书部署</strong>：确保 `kingbase.crt` 和 `kingbase.key` 已正确部署在 KingbaseES 的数据目录中。
2. <strong>客户端证书部署</strong>：确保 `client.crt` 和 `client.key`（或 `client.pk8`）已部署在客户端的 `~/.kingbase/` 目录中。
3. <strong>私钥权限</strong>：私钥文件极其敏感，必须确保其权限为 <strong>600</strong>（即只有所有者可读可写，其他用户无任何权限）。如果权限过于宽松，金仓数据库服务端出于安全考虑会拒绝启动或拒绝连接。
4. <strong>格式转换</strong>：JDBC 工具通常要求客户端私钥为 PKCS#8 格式。如果使用 `client.key` 连接失败，请检查是否已将其转换为 `client.pk8` 格式。

## 服务端配置验证：kingbase.conf 与 sys_hba.conf

服务端配置是 SSL 通信的“守门员”。如果服务端没有正确开启 SSL 或没有强制要求客户端证书，连接就会失败或降级。我们需要重点检查两个核心配置文件：`kingbase.conf` 和 `sys_hba.conf`。

首先，检查 `kingbase.conf` 文件，确保 SSL 功能已开启。在配置文件中，你应该能找到类似以下的设置：
```ini
ssl = on
```
如果这一项被设置为 `off` 或被注释掉，服务端将不会监听 SSL 连接，客户端尝试建立加密连接时会直接失败。

其次，检查 `sys_hba.conf` 文件，这是基于主机的认证配置文件。在双向认证模式下，我们需要强制使用 SSL 加密连接，并指定认证方法。典型的配置行如下：
```ini
hostssl all all 0.0.0.0/0 scram-sha-256 clientcert=verify-ca
```

<strong>参数解读：</strong>
- <strong>TYPE (hostssl)</strong>：确定允许连接的类型。`hostssl` 表示仅允许 SSL 加密的 TCP/IP 套接字连接。如果写成 `host`，则允许非加密连接，这与双向认证的安全目标相悖。
- <strong>DATABASE (all)</strong>：数据库名称。`all` 代表所有数据库，但不匹配流复制（replication）项。
- <strong>USER (all)</strong>：连接数据库的用户名。`all` 代表所有用户都可以连接（前提是证书合法）。
- <strong>ADDRESS (0.0.0.0/0)</strong>：指定主机地址或者是网络地址。`0.0.0.0/0` 表示允许来自任何 IP 的连接。
- <strong>METHOD (scram-sha-256)</strong>：登录数据库的验证方式。`scram-sha-256` 采用对应的加密方式验证。
- <strong>clientcert=verify-ca</strong>：这是双向认证的关键。它要求客户端提供证书，并验证该证书是否由受信任的 CA 签发。

<strong>排查要点：</strong>
1. <strong>是否使用了 hostssl</strong>：如果连接失败，检查 `sys_hba.conf` 中是否使用了 `hostssl`。如果使用 `host`，则可能未强制加密，或者在某些严格配置下导致认证不匹配。
2. <strong>证书验证级别</strong>：确认 `clientcert` 参数是否设置为 `verify-ca` 或 `verify-full`。如果未设置，默认行为可能不符合双向认证要求。
3. <strong>配置重载</strong>：修改 `sys_hba.conf` 后，必须执行 `sys_ctl reload` 命令使配置生效。如果未重载，旧配置仍在运行，连接会继续失败。

## 客户端连接字符串与 SSL 模式

服务端配置正确后，客户端的连接字符串设置决定了它如何与服务器握手。金仓数据库 KingbaseES 支持多种 SSL 模式，选择合适的模式对于排查连接问题至关重要。

在连接字符串中，你需要指定 `SSL Mode` 参数。常见的模式包括：
- <strong>Require</strong>：如果服务器没有设置加密，连接将失败。这是最安全的模式，强制使用加密连接。
- <strong>Prefer</strong>：如果服务器设置了加密，则使用加密，否则会回退到未加密状态。这种模式在兼容旧系统时常用，但在严格的安全要求下不推荐。

<strong>排查要点：</strong>
1. <strong>SSL 模式匹配</strong>：如果服务端强制要求 SSL（即 `sys_hba.conf` 中使用 `hostssl`），客户端的 `SSL Mode` 必须设置为 `Require`。如果设置为 `Prefer`，在某些情况下可能因回退机制导致连接不稳定或认证失败。
2. <strong>自签名证书验证</strong>：默认情况下，客户端会验证服务器的证书是否有效。如果你使用的是自签名证书（而非由权威 CA 签发），验证将会失败。
3. <strong>忽略验证（仅限测试环境）</strong>：在测试环境中，为了排除证书验证问题，你可以在连接字符串中指定 `Trust Server Certificate=true` 来指示客户端忽略验证。<strong>注意：此设置仅用于调试，生产环境严禁使用。</strong>
4. <strong>.NET 客户端特殊配置</strong>：如果你使用的是 .NET 客户端（Kdbndp），可以通过注册 `UserCertificateValidationCallback` 来精确控制服务器的证书验证逻辑，或通过 `ProvideClientCertificatesCallback` 向服务器提供客户端证书。

## 常见问题与诊断工具

即使配置看似正确，通信异常仍可能发生。以下是几种常见的异常场景及对应的诊断方法。

### 1. 连接被拒绝或超时
<strong>现象</strong>：客户端尝试连接时，报错“Connection refused”或长时间无响应。
<strong>原因</strong>：
- 服务端 SSL 端口未开放或防火墙拦截。
- `kingbase.conf` 中 `ssl = off`，服务端未监听 SSL 端口。
- `sys_hba.conf` 中未配置 `hostssl` 规则，或规则不匹配客户端 IP。

<strong>诊断</strong>：
- 检查服务端 `kingbase.conf` 中 `ssl` 参数是否为 `on`。
- 检查 `sys_hba.conf` 中是否存在匹配的 `hostssl` 记录。
- 使用 `netstat` 或 `ss` 命令检查端口是否处于 `LISTEN` 状态，并确认绑定的是 `0.0.0.0` 或具体 IP。

### 2. 证书验证失败
<strong>现象</strong>：报错“certificate verify failed”或“SSL error: certificate signed by unknown authority”。
<strong>原因</strong>：
- 客户端不信任服务端的 CA 证书。
- 服务端不信任客户端的 CA 证书。
- 证书过期或域名/IP 不匹配。

<strong>诊断</strong>：
- 检查客户端是否持有 `rootca.crt`（信任锚点）。
- 检查服务端 `sys_hba.conf` 中的 `clientcert` 参数是否正确配置。
- 使用 `openssl` 工具验证证书链：
  ```bash
  openssl verify -CAfile rootca.crt kingbase.crt
  openssl verify -CAfile rootca.crt client.crt
  ```

### 3. 连接成功但加密未生效
<strong>现象</strong>：连接建立成功，但未使用 SSL 加密，或加密协议版本过低。
<strong>原因</strong>：
- 客户端 `SSL Mode` 设置为 `Prefer`，且服务端未强制加密。
- 客户端和服务端支持的 TLS 版本不匹配（如服务端仅支持 TLSv1.3，客户端仅支持 TLSv1.2）。

<strong>诊断</strong>：
- 在客户端连接成功后，执行以下 SQL 查询以确认加密状态：
  ```sql
  SELECT * FROM sys_stat_ssl;
  ```
- 查看返回结果中的 `ssl` 字段。如果为 `t`（true），表示连接已加密；如果为 `f`（false），表示未加密。
- 检查 `sys_stat_ssl` 中的 `version` 字段，确认为 `TLSv1.3` 或更高版本。

## 小结

金仓数据库 KingbaseES 的 SSL/TLS 双向认证配置是一个系统工程，涉及 CA 信任根建立、服务端持证上岗、客户端亮证访问等多个环节。当通信异常发生时，排查思路应遵循：<strong>检查证书文件完整性 → 验证服务端配置（kingbase.conf/sys_hba.conf） → 确认客户端连接字符串 → 使用诊断工具验证加密状态</strong>。

通过以上配置，金仓数据库的通信安全得到了全方位保障——数据传输过程中不被窃听、不被篡改，通信双方的身份得到严格验证，有效抵御中间人攻击和非授权访问，同时满足行业法规的合规性要求。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
