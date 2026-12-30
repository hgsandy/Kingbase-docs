# 金仓数据库｜KingbaseES SSL/TLS加密通信参数如何调优

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


在数字化转型的浪潮中，数据安全是企业不可逾越的红线。当你将业务系统迁移至金仓数据库 KingbaseES 时，往往会面临一个看似简单却至关重要的问题：如何确保客户端与数据库服务器之间的通信不被窃听或篡改？

这就好比你在银行办理业务，虽然柜台后面有保险柜（存储加密），但你在填表、签字的过程中，工作人员传递信息的纸条如果被路人看到，依然会造成隐私泄露。SSL/TLS 加密通信就是给这张“纸条”加上了一个只有你和银行内部人员能看懂的“加密信封”。

然而，加密并非开启就万事大吉。如果参数配置不当，不仅可能因为加密算法过于复杂导致业务响应变慢，还可能因为证书管理混乱导致连接失败。本文将带你深入 KingbaseES 的 SSL/TLS 配置细节，用通俗的方式解析如何通过参数调优，在“绝对安全”与“极致性能”之间找到最佳平衡点。

## 为什么你需要关注加密通信参数？

在很多场景下，业务人员或初级运维人员认为，只要开启了 SSL，数据就是安全的。这是一种误解。

KingbaseES 提供了丰富的 SSL/TLS 配置选项，这些选项直接决定了数据在网络中传输时的“包装方式”。如果参数调优不当，你可能会遇到以下痛点：

1.  <strong>性能瓶颈</strong>：复杂的加密算法会消耗大量的 CPU 资源。如果所有连接都强制使用高强度的 RSA 握手，而在内网环境中其实并不需要那么高的安全等级，这就像是用重型坦克去送快递，既浪费资源又拖慢速度。
2.  <strong>连接故障</strong>：证书路径配置错误、协议版本不匹配（例如强制 TLS 1.3 但客户端只支持 1.2），会导致客户端无法连接数据库，排查过程往往令人头疼。
3.  <strong>合规风险</strong>：金融行业等特定领域要求必须使用国密算法或特定的加密套件。如果默认配置不符合行业标准，系统上线前可能无法通过安全审计。

因此，调优 SSL/TLS 参数，本质上是在进行“安全策略”与“系统性能”的博弈。

## 核心参数解析：读懂 KingbaseES 的“安全语言”

在 KingbaseES 中，与 SSL/TLS 通信最核心的配置文件是 `kingbase.conf` 和 `sys_hba.conf`。我们需要关注的参数主要集中在以下几个方面。

### 1. 强制开启加密：`ssl` 参数

这是最基础的开关。在 `kingbase.conf` 中，你需要设置 `ssl = on`。

*   <strong>默认值</strong>：`off`
*   <strong>作用</strong>：明确告诉数据库引擎，是否启用 SSL/TLS 加密通信。
*   <strong>调优建议</strong>：在生产环境中，尤其是涉及敏感业务数据时，建议始终开启。对于测试环境或内网隔离环境，可根据安全评估决定。

### 2. 证书与密钥路径：`ssl_cert_file` 和 `ssl_key_file`

加密通信需要“公钥”和“私钥”。`ssl_cert_file` 指向服务器证书文件，`ssl_key_file` 指向服务器私钥文件。

*   <strong>关键细节</strong>：私钥文件必须严格限制访问权限，通常要求文件权限为 `0600`，且所有者为数据库启动用户（通常是 `kingbase` 或 `root`，视安装方式而定）。
*   <strong>调优建议</strong>：确保证书未过期。KingbaseES 在启动时会检查证书有效性，过期证书会导致服务无法启动。建议使用自动化脚本定期轮换证书，避免手动操作带来的疏漏。

### 3. 协议版本控制：`ssl_min_protocol_version` 和 `ssl_max_protocol_version`

随着网络安全技术的发展，旧的协议版本（如 SSL 3.0、TLS 1.0、TLS 1.1）因存在已知漏洞，已被主流标准废弃。

*   <strong>默认行为</strong>：KingbaseES 中 `ssl_min_protocol_version` 的默认值通常为 TLSv1。
*   <strong>调优建议</strong>：
    *   <strong>安全优先</strong>：建议将 `ssl_min_protocol_version` 设置为 `TLSv1.2` 或更高，彻底阻断旧协议连接。
    *   <strong>兼容性考量</strong>：如果你的客户端非常古老，无法支持 TLS 1.2，可能需要暂时放宽限制，但这会带来安全风险。最佳实践是升级客户端，而非降低服务器安全标准。

### 4. 加密套件选择：`ssl_ciphers`

这是性能调优的关键所在。`ssl_ciphers` 定义了允许使用的加密算法列表。

*   <strong>原理</strong>：客户端和服务器在握手时会从列表中协商出一个双方都支持的算法。不同的算法对 CPU 的消耗差异巨大。
*   <strong>调优建议</strong>：
    *   使用高性能的对称加密算法，如 `AES256-GCM` 或 `AES128-GCM`。GCM 模式不仅安全，而且支持硬件加速，性能远高于传统的 CBC 模式。
    *   避免使用 `NULL`、`EXPORT` 或弱哈希算法（如 MD5、SHA1）。
    *   可以参考金仓官方提供的安全基线配置或 OpenSSL 文档推荐的 cipher string 进行配置，通常已预置了兼顾安全与性能的算法列表。

### 5. 客户端认证：`sys_hba.conf` 中的 `hostssl`

在 `sys_hba.conf` 中，你可以指定哪些连接必须使用 SSL。

*   <strong>类型</strong>：
    *   `host`：允许明文或加密连接。
    *   `hostssl`：<strong>强制</strong>要求使用 SSL 加密连接。
*   <strong>调优建议</strong>：对于生产环境的公网或跨网段访问，务必使用 `hostssl`。例如：
    ```
    hostssl all all 0.0.0.0/0 scram-sha-256
    ```
    这行配置意味着：所有来自任何 IP 的连接，如果使用的是 scram-sha-256 认证，必须经过 SSL 加密。这能有效防止中间人攻击。

## 调优实战：分步操作与注意事项

理解了参数含义，接下来我们看看如何在 KingbaseES 中进行实际操作。

### 第一步：准备证书

你可以使用 OpenSSL 生成自签名证书，或使用 CA 签发的正式证书。

1.  生成私钥：`openssl genrsa -out server.key 2048`
2.  生成证书请求：`openssl req -new -key server.key -out server.csr`
3.  自签名证书（测试用）：`openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt`

<strong>注意</strong>：KingbaseES 要求证书文件（`.crt` 或 `.pem`）和私钥文件（`.key`）位于数据库数据目录或指定路径，且私钥文件权限必须严格。

### 第二步：修改配置文件

编辑 `kingbase.conf`：

```ini
ssl = on
ssl_cert_file = '/path/to/server.crt'
ssl_key_file = '/path/to/server.key'
ssl_min_protocol_version = 'TLSv1.2'
ssl_ciphers = 'HIGH:!aNULL:!MD5:!3DES'
```

编辑 `sys_hba.conf`，将需要加密的连接类型改为 `hostssl`。

### 第三步：重载配置

修改配置后，无需重启数据库，只需发送重载信号：

```sql
SELECT sys_reload_conf();
```

### 第四步：验证连接

使用 `psql` 或应用程序连接，并检查连接属性。在 psql 中可以使用 `\conninfo` 命令查看当前连接是否使用了 SSL。

```text
You are connected to database "test" as user "kingbase" on host "127.0.0.1" (address: 127.0.0.1) via SSL, port 5432
```

看到 `via SSL` 字样，即表示加密生效。

## 实际应用中的权衡与建议

在实际生产环境中，调优 SSL/TLS 参数需要结合具体的业务场景。

<strong>场景一：高并发交易型业务</strong>

*   <strong>挑战</strong>：每秒数千笔交易，CPU 资源紧张。
*   <strong>策略</strong>：优先选择硬件加速支持的加密算法（如 AES-NI 指令集支持的算法）。避免使用过于复杂的非对称算法进行每次数据传输的加密，应依赖 TLS 握手的非对称加密，后续数据传输使用对称加密。
*   <strong>金仓建议</strong>：KingbaseES 针对国密算法和高性能 TLS 协议有优化，建议启用支持硬件加速的加密套件，并在服务器端开启 TLS 1.3 以进一步减少握手延迟。

<strong>场景二：合规审计严格的金融/政务业务</strong>

*   <strong>挑战</strong>：必须符合等保三级或行业特定密码标准。
*   <strong>策略</strong>：强制使用国密算法（SM2/SM3/SM4）或指定的国际算法套件。即使性能略有下降，也必须满足合规要求。
*   <strong>金仓建议</strong>：KingbaseES 支持国密 SSL/TLS 扩展。需确保操作系统和 OpenSSL 库支持国密算法，并在 `ssl_ciphers` 中正确配置国密密钥交换和加密算法。

<strong>常见误区提醒</strong>

1.  <strong>认为开启 SSL 就能解决所有安全问题</strong>：SSL 仅保护传输层安全。数据库内部的存储加密、应用层的输入过滤、权限管理等同样重要。
2.  <strong>忽略证书过期</strong>：SSL 证书有有效期。一旦过期，所有加密连接将中断。务必建立证书监控和自动续期机制。
3.  <strong>混淆 `ssl` 和 `hostssl`</strong>：`kingbase.conf` 中的 `ssl=on` 是服务器能力声明，而 `sys_hba.conf` 中的 `hostssl` 才是连接强制要求。两者需配合使用。

## 结语

KingbaseES 的 SSL/TLS 参数调优，不是简单的“开与关”，而是一套精细化的安全策略管理。通过合理选择协议版本、加密套件和认证方式，你可以在保障数据通信安全的同时，最大限度地减少对业务性能的影响。

对于电科金仓（原人大金仓）的用户而言，遵循官方安全基线、定期更新证书、并根据实际硬件环境选择匹配的加密算法，是实现安全与性能双赢的关键。记住，最好的安全配置，是既符合合规要求，又与你的业务负载相匹配的配置。

### Q：如何检查当前 KingbaseES 连接是否使用了 SSL？

A：在 psql 客户端中执行 `\conninfo` 命令，如果输出中包含 `via SSL`，则表明连接已加密。或者在数据库中执行 `SELECT pg_ssl();`，如果返回 `t` (true)，则表示当前会话使用了 SSL。

### Q：SSL 加密会对数据库性能产生多大影响？

A：影响取决于加密算法的复杂度和硬件支持。在现代服务器配备 AES 硬件加速指令集（如 Intel AES-NI）的情况下，TLS 1.2 或 TLS 1.3 的加密开销通常非常小，对业务响应时间的影响通常在毫秒级以内，可忽略不计。但如果使用软件实现的复杂算法或旧版协议，CPU 占用率可能会显著上升。

### Q：KingbaseES 支持国密 SSL 吗？

A：是的，KingbaseES 支持国密 SSL/TLS 扩展。用户可以在配置中启用国密算法套件，以满足国内金融、政务等行业的合规要求。具体配置需参考对应版本的官方安全文档，并确保操作系统底层库支持国密算法。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
