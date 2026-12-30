# 金仓数据库｜Kerberos 认证在 KingbaseES 中的实现

在金仓数据库（KingbaseES）中启用 Kerberos 认证，核心结论是：通过配置 `kingbase.conf` 中的 `krb_server_keyfile` 和 `krb_srvname`，并在 `pg_hba.conf` 中将认证方法指定为 `krb5`，即可实现基于 MIT Kerberos 或 Active Directory 的单点登录。该机制利用票据授予服务（TGS）验证客户端身份，无需在应用层或连接层传递明文密码，从而显著提升企业内网环境下的数据库访问安全性与审计合规性。

## 前置环境与依赖准备

实施 Kerberos 认证前，必须确保底层操作系统与 Kerberos 密钥分发中心（KDC）处于正常通信状态。金仓数据库（KingbaseES）本身不包含 KDC 服务，它仅作为 Kerberos 服务端的客户端程序运行，因此依赖外部成熟的 Kerberos 基础设施，如 MIT Kerberos 或 Microsoft Active Directory。

首先，需安装并配置好 KDC 服务。若使用 Linux 环境，通常安装 `krb5-server` 和 `krb5-workstation` 包；若集成 AD，则需确保数据库服务器已加入域且时间同步服务（NTP）已配置，因为 Kerberos 协议对时间偏差极为敏感，通常允许偏差不得超过 5 分钟。

其次，准备数据库服务器的主机名。Kerberos 服务名（Service Principal）通常绑定在完全限定域名（FQDN）上，而非 IP 地址。因此，需确保数据库服务器的主机名解析正确，且 DNS 记录与 KDC 中的记录一致。若使用内部 DNS，需更新 A 记录；若使用 AD，需确认服务账户已正确注册。

最后，检查金仓数据库（KingbaseES）的二进制文件是否支持 Kerberos。大多数企业版发行版默认编译了 GSSAPI 支持，可通过执行 `kingbase --configure --with-gssapi` 检查编译选项，或使用 `ldd` 命令查看二进制文件是否链接了 `libgssapi_krb5` 等动态库。若不支持，需重新编译安装。

## 金仓数据库服务端配置

配置的核心在于修改金仓数据库（KingbaseES）的两个关键配置文件：`kingbase.conf` 和 `pg_hba.conf`。这些文件通常位于数据库数据目录（$DATA_DIR）下。

在 `kingbase.conf` 中，需设置以下参数以告知数据库如何与 KDC 交互：

1.  `krb_server_keyfile`：指定密钥文件的路径。该文件存储了数据库服务在 KDC 注册的密钥，通常格式为 `FILE:/etc/krb5.keytab` 或 `FILE:/var/lib/kingbase/krb5.keytab`。此文件权限必须严格限制，仅数据库运行用户可读，防止密钥泄露。
2.  `krb_srvname`：指定 Kerberos 服务名。该名称必须与在 KDC 中创建的 Principal 名称中的服务部分一致。例如，若 Principal 为 `kingbase/db.example.com@EXAMPLE.COM`，则 `krb_srvname` 应设为 `kingbase`。若省略此参数，数据库通常默认使用主机名作为服务名，但显式指定可避免歧义。
3.  `krb_local_user`：可选参数，用于指定本地操作系统用户与 Kerberos 用户的映射关系。若启用，Kerberos 用户将被映射为指定的本地用户进行数据库登录，简化权限管理。

配置完成后，需重启金仓数据库（KingbaseES）实例以使配置生效。

## 密钥表生成与 Principal 创建

密钥文件是 Kerberos 认证的关键凭证。在 Linux 环境中，通常使用 `kadmin` 或 `kadmin.local` 工具在 KDC 端创建服务 Principal 并导出密钥表。

假设数据库服务器主机名为 `db.example.com`，域为 `EXAMPLE.COM`，需执行以下操作：

1.  登录 KDC 管理界面：`kadmin.local`
2.  创建服务 Principal：`addprinc -randkey kingbase/db.example.com@EXAMPLE.COM`。注意，Principal 名称中的服务部分（`kingbase`）需与 `kingbase.conf` 中的 `krb_srvname` 对应，主机部分需与服务器 FQDN 一致。
3.  导出密钥表：`ktadd -k /var/lib/kingbase/krb5.keytab kingbase/db.example.com@EXAMPLE.COM`。

生成的 `krb5.keytab` 文件需复制到金仓数据库服务器的指定路径，并确保文件所有者为数据库运行用户（如 `kingbase`），权限设置为 `600`。若权限过宽，Kerberos 客户端可能会拒绝读取密钥表，导致认证失败。

若使用 Active Directory，可在域控上通过 `ktpass` 命令或 AD 管理工具创建服务账户并导出密钥表，过程类似，但需注意密码策略和 SPN（服务主体名称）的注册。

## 客户端连接与验证测试

服务端配置就绪后，需从客户端进行连接测试。金仓数据库（KingbaseES）支持通过 `ksql` 命令行工具或支持 GSSAPI 的 JDBC/ODBC 驱动进行 Kerberos 认证。

使用 `ksql` 测试步骤如下：

1.  客户端需获取有效的 Kerberos 票据。执行 `kinit username@EXAMPLE.COM` 并输入密码，若成功，则票据缓存中会有 TGT。
2.  执行连接命令：`ksql -h db.example.com -p 5432 -U kingbase -d testdb`。注意，此处 `-U` 指定的用户需与 Kerberos Principal 中的用户部分一致，或通过映射规则关联。
3.  若配置正确，客户端将自动发起 GSSAPI 握手，向 KDC 请求服务票据，并向数据库服务器出示票据。数据库服务器验证票据签名后，若验证通过，则建立连接。

对于应用层连接，需在 JDBC 连接字符串中添加 `authenticationMethod=krb5` 或类似参数（具体取决于驱动版本），并确保客户端类路径中包含 Kerberos 相关库。

## 运维维护与常见风险

Kerberos 认证虽安全，但运维复杂度高于传统密码认证。主要风险与维护点包括：

1.  **时间同步**：这是最常见的故障原因。数据库服务器与客户端、KDC 之间的时间偏差必须控制在允许范围内（通常 5 分钟）。建议所有节点配置统一的 NTP 源。
2.  **密钥表轮换**：密钥表中的密钥可能因安全策略需要定期轮换。需制定流程，在 KDC 更新 Principal 密钥后，重新导出 `krb5.keytab` 并替换数据库服务器上的文件，同时重启数据库服务。
3.  **票据过期**：Kerberos 票据有生命周期。若客户端票据过期，需重新 `kinit`。应用层需处理票据刷新逻辑，或配置票据缓存的自动续期机制。
4.  **防火墙与端口**：Kerberos 认证涉及 KDC 通信。需确保数据库服务器能访问 KDC 的 88 端口（UDP/TCP），且客户端能访问数据库服务器的 5432 端口。若使用 AD，还需确保能访问 AD 的其他必要端口。
5.  **故障排查**：若认证失败，需检查数据库日志（`kingbase.log`）中的 GSSAPI 错误信息，以及 KDC 日志。常见错误包括“Clock skew too great”（时间偏差过大）、“Client not found in Kerberos database”（Principal 不存在）或“Key table file not found”（密钥表路径错误或权限问题）。

通过严格遵循上述配置与维护步骤，金仓数据库（KingbaseES）可稳定提供基于 Kerberos 的高安全认证服务，满足企业级合规要求。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
