# 金仓数据库｜金仓KES SSL/TLS通信故障排查：从证书配置到握手失败

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/876f5642-74df-4fcc-a367-79d7e975f819.webp)


你是否遇到过这样的场景：在应用日志里看到一堆红色的SSL报错，明明证书文件都在，参数也配了，但就是连不上数据库？或者更令人头疼的是，连接偶尔成功，偶尔失败，日志里只留下一句晦涩的“SSL handshake failed”，让你对着满屏的配置文件无从下手？

对于运维和开发同学来说，数据库的通信安全配置往往是一个“黑盒”。平时相安无事，一旦因为证书过期、格式错误或信任链断裂导致连接中断，排查过程就像在迷宫里找出口。特别是当涉及到双向认证这种比单向认证更严格的模式时，任何一个环节的小疏忽——比如私钥权限不对、证书CN不匹配——都会直接导致握手失败。

本文将带你深入金仓数据库 KingbaseES 的 SSL/TLS 通信底层，从信任模型的建立到具体的握手细节，拆解那些常见的“坑”，并给出可落地的排查思路。

## 为什么“连得上”不等于“安全”？

在网络通信中，数据以明文形式传输存在被窃听、篡改和身份冒充的严重风险。对于数据库系统而言，客户端与服务器之间传输的往往是最核心、最敏感的业务数据。

SSL（Secure Sockets Layer，安全套接层）及其继任者 TLS（Transport Layer Security，传输层安全）协议，正是为解决这些问题而设计的行业标准。在金仓数据库 KingbaseES 中，默认情况下连接是未加密的。你可以根据需要开启 SSL/TLS 加密，但这不仅仅是开关一个参数那么简单。

开启加密后，通信双方需要经历一个复杂的“握手”过程。这个过程不仅仅是建立加密通道，更是建立信任的过程。如果信任关系没有正确构建，握手就会失败，连接自然也就无法建立。这就是为什么很多同学在配置 SSL 时，觉得“明明配置都对了，为什么还是连不上”。

## 双向认证的信任模型：像公安局发身份证

要理解 SSL 握手失败的原因，首先要理解双向认证（Mutual Authentication）的信任模型。

在单向认证中，客户端只需要验证服务器的身份，就像你去银行，你验证柜员是否有工牌，但银行不验证你是谁。而在双向认证中，通信双方必须互相验证身份。

这需要一个<strong>可信的第三方机构（CA，Certificate Authority）</strong> 来为双方签发数字证书。你可以把这个 CA 想象成现实生活中的公安局，它为公民（服务器和客户端）签发身份证（数字证书）。

整个配置过程围绕三个角色展开：
1.  <strong>根证书颁发机构（CA）</strong>：整个信任体系的信任锚点，拥有自签名证书。
2.  <strong>KES 数据库服务端</strong>：需要向客户端证明“我是可信的 KES 服务器”。
3.  <strong>数据库客户端（ksql/JDBC工具）</strong>：需要向服务端证明“我是经过授权的合法用户”。

配置的整体逻辑是一个层层递进的信任链构建过程：
*   建立信任根 (CA)
*   为通信双方签发身份凭证 (证书)
*   配置服务端，使其“持证上岗”并“查验来客”
*   配置客户端，使其“亮证访问”
*   双方握手成功，建立加密通道

如果你跳过其中任何一步，或者证书与配置不匹配，握手就会在中间某个环节断裂，表现为连接超时或握手失败错误。

## 证书文件规划与密钥管理

在开始配置之前，清晰的证书文件规划是避免混乱的第一步。在金仓数据库 KingbaseES 的双向认证场景中，你需要管理以下几类关键文件：

| 文件名 | 说明 | 用途 |
| :--- | :--- | :--- |
| `rootca.key` | CA 根证书私钥 | 签发服务端与客户端证书 |
| `rootca.crt` | CA 根证书（自签名） | 作为信任锚点，服务端与客户端均需持有 |
| `kingbase.key` | KES 服务端私钥 | 服务端身份认证 |
| `kingbase.crt` | KES 服务端证书 | 由 CA 签发，部署于服务端 |
| `kingbase.client.key` | 客户端私钥 | 客户端身份认证（ksql 使用） |
| `kingbase.client.crt` | 客户端证书 | 由 CA 签发，部署于客户端 |
| `kingbase.client.pk8` | 客户端私钥（PKCS#8 格式） | JDBC 工具（数据库对象管理工具）使用 |

<strong>注意</strong>：JDBC 工具通常要求私钥采用 PKCS#8 格式，因此需要将原始的客户端私钥转换为 `kingbase.client.pk8`。这是很多 Java 应用连接失败的主要原因之一。

此外，私钥文件的权限至关重要。在 Linux 环境下，私钥文件的权限必须设置为 <strong>600</strong>（即仅所有者可读可写，其他用户无任何权限）。如果权限设置过于宽松（如 644 或 777），KingbaseES 出于安全考虑，会直接拒绝加载私钥，导致握手失败。

## 服务端配置：让服务器“持证上岗”

服务端配置的核心在于告诉 KingbaseES 如何加载证书，以及如何验证客户端。

首先，你需要修改 `kingbase.conf` 文件，开启 SSL 支持并指定证书路径：
```ini
ssl = on
ssl_cert_file = 'kingbase.crt'
ssl_key_file = 'kingbase.key'
ssl_ca_file = 'rootca.crt'
```
*   `ssl = on`：启用 SSL。
*   `ssl_cert_file`：服务器证书文件。
*   `ssl_key_file`：服务器私钥文件。
*   `ssl_ca_file`：CA 根证书文件，用于验证客户端证书。

接下来是关键的一步：修改 `sys_hba.conf`（基于主机的认证配置文件）。你需要添加一条规则，强制使用 SSL 连接，并验证客户端证书。

```text
hostssl all all 0.0.0.0/0 scram-sha-256 clientcert=verify-ca
```

*   <strong>hostssl</strong>：仅允许 SSL 加密的 TCP/IP 套接字连接。如果使用 `host`，则允许非加密连接，这会破坏你的安全策略。
*   <strong>scram-sha-256</strong>：推荐使用强加密的身份验证方法。
*   <strong>clientcert=verify-ca</strong>：要求客户端提供证书，并验证该证书是否由可信的 CA 签发。

这里有一个常见的误区：`clientcert=verify-ca` 只验证证书是否由受信任的 CA 签发，但不验证证书中的主机名是否与连接的主机匹配。如果你需要更严格的验证，可以使用 `clientcert=verify-full`，但这要求证书中的 Common Name (CN) 或 Subject Alternative Name (SAN) 必须与连接的主机名完全一致。

## 客户端配置：如何“亮证访问”

客户端配置的重点在于告诉驱动程序或命令行工具去哪里找证书。

在 KingbaseES 中，客户端可以通过以下几种方式指定证书位置：

1.  <strong>默认路径</strong>：
    客户端可通过设置环境变量或连接参数指定证书路径，也可将证书文件放置在客户端默认的证书目录中（具体路径视客户端版本和配置而定）。只需在连接参数中指定 `sslmode=verify-ca` 即可。

2.  <strong>环境变量</strong>：
    通过设置环境变量 `PGSSLROOTCERT`、`PGSSLCERT`、`PGSSLKEY` 指定证书位置。

3.  <strong>连接字符串参数（绝对路径）</strong>：
    在连接字符串中直接指定证书路径，这是最灵活的方式，尤其适用于应用程序。
    ```text
    sslmode=verify-ca
    sslrootcert=C:\path\to\root.crt
    sslcert=C:\path\to\kingbase.client.crt
    sslkey=C:\path\to\kingbase.client.key
    ```

<strong>SSL Mode 的选择</strong>：
*   `disable`：禁用 SSL。
*   `require`：强制使用 SSL，但不验证服务器证书（不推荐用于生产环境，易受中间人攻击）。
*   `verify-ca`：强制使用 SSL，并验证服务器证书是否由可信 CA 签发。
*   `verify-full`：强制使用 SSL，并验证服务器证书是否由可信 CA 签发，且主机名必须匹配。

对于双向认证，客户端必须提供证书，因此 `sslmode` 至少应为 `verify-ca` 或 `verify-full`。

## 握手失败的常见原因与排查

当连接失败时，不要盲目重启服务。按照以下逻辑逐步排查：

1.  <strong>检查证书有效期</strong>：
    证书是否过期？可以使用 `openssl x509 -in cert.crt -noout -dates` 查看。过期的证书会导致握手失败。

2.  <strong>检查私钥权限</strong>：
    在服务端和客户端，确认私钥文件的权限是否为 600。
    ```bash
    ls -l kingbase.key
    # 输出应为: -rw------- 1 kingbase kingbase ...
    ```

3.  <strong>检查证书链</strong>：
    客户端和服务端都必须持有 CA 的根证书 (`rootca.crt`)。如果缺少根证书，客户端无法验证服务器证书，反之亦然。

4.  <strong>检查 CN/SAN 匹配</strong>：
    如果使用 `verify-full` 模式，确保证书中的 CN 或 SAN 与连接的主机名一致。例如，如果通过 IP 地址连接，证书中必须包含该 IP 地址作为 SAN。

5.  <strong>检查加密算法兼容性</strong>：
    确保服务端和客户端支持的加密套件（Cipher Suites）有交集。金仓数据库 KingbaseES 支持 TLSv1.3，较旧的客户端可能不支持，导致无法协商出共同的加密算法。

6.  <strong>查看日志</strong>：
    KingbaseES 的日志中通常会有更详细的 SSL 错误信息。检查 `kingbase.log` 或 `syslog` 中关于 SSL 的报错。

## 实践建议：构建安全的通信体系

在金仓数据库 KingbaseES 的实际项目中，配置 SSL/TLS 不仅是技术实现，更是合规要求。许多行业法规（如网络安全法、等级保护制度）明确要求对敏感数据的传输进行加密。

为了简化证书管理，建议采用自动化工具生成和管理证书。同时，定期轮换证书和私钥，避免长期有效证书带来的安全风险。

在 KingbaseES V9 中，你可以通过 `pg_stat_ssl` 视图确认当前连接是否成功使用了 SSL 加密：
```sql
SELECT * FROM pg_stat_ssl WHERE pid = pg_backend_pid();
```
如果返回结果为空或 `ssl` 列为 `f`，则说明当前连接未使用 SSL，需要重新检查配置。

通过严谨的证书规划和细致的配置检查，你可以建立起一个安全的加密数据传输通道。这不仅保护了数据在传输过程中的机密性和完整性，也有效抵御了中间人攻击和非授权访问。

## 总结

SSL/TLS 握手失败的核心往往不在于复杂的加密算法，而在于<strong>信任链的断裂</strong>。从 CA 根证书的签发，到服务端和客户端证书的部署，再到 `sys_hba.conf` 中 `hostssl` 和 `clientcert` 参数的正确配置，每一步都至关重要。记住，<strong>权限、有效期、信任锚点</strong>是排查 SSL 问题的三大关键要素。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
