# 金仓数据库 Kerberos 认证参数调优指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/7c0dd4e2-9cd3-4efe-bb5d-4187b2914bae.webp)


在企业的数据库运维日常中，你是否遇到过这样的场景：应用程序在测试环境运行正常，一旦部署到生产环境，尤其是涉及多节点集群或混合云架构时，数据库连接突然报错，提示认证失败？排查发现，问题往往不是密码错误，而是 Kerberos 票据（Ticket）过期、时间不同步，或者连接字符串中的参数配置与服务器端的期望不匹配。

更令人头疼的是，当企业从传统的用户名/密码认证迁移到基于 Kerberos 的集成安全（Integrated Security）时，连接池的复用机制可能与 Krb5 的票据生命周期产生冲突。你不仅要确保 Kerberos 域（Realm）正确映射，还要处理用户名剥离（Realm Stripping）的逻辑。如果参数调优不当，轻则导致部分服务间歇性断开，重则引发大规模连接故障，甚至迫使运维团队回退到安全性较低的密码明文传输方案。

今天，我们就深入探讨 KingbaseES V9 中 Kerberos 认证的核心参数调优，帮助你在保证安全性的同时，实现连接的稳定与高效。

## 为什么放弃密码认证？Kerberos 的核心优势

在数据库安全领域，传统的用户名加密码认证（Password Authentication）存在天然短板：密码必须在应用程序代码或配置文件中存储，这意味着应用程序必须明文或加密访问你的密码。这不仅增加了凭证泄露的风险，也带来了密钥管理的复杂性。

Kerberos 协议提供了一种更优雅的解决方案，即“集成安全”。它利用 GSS（Generic Security Services）或 SSPI（Security Support Provider Interface）机制，将身份验证传递给操作系统。其核心优势在于：应用程序在连接数据库时，不再需要处理密码参数，而是使用操作系统中已经存在的登录会话（Login Session）来获取 Kerberos 票据。

以金仓数据库为例，KingbaseES 深度兼容 PostgreSQL 生态，支持通过 Kerberos 进行强化身份验证。在这种模式下，认证过程在后台由 Kerberos 服务器（KDC）完成，数据库服务器只信任 KDC 颁发的票据。这不仅消除了密码在传输和存储中的风险，还实现了单点登录（SSO）的体验，用户只需登录一次操作系统，即可无缝访问所有受信任的服务，包括数据库。

## Kerberos 认证工作原理与关键参数解析

要调优 Kerberos 认证，首先必须理解其背后的工作原理。Kerberos 协议基于对称密钥加密，涉及三个主要实体：客户端（Client）、认证服务器（AS）和门票分配服务器（TGS）。

### 认证流程简述

1.  **获取 TGT**：客户端向认证服务器请求，获得访问 TGS 的门票（Ticket Granting Ticket, TGT）。
2.  **获取服务票据**：客户端使用 TGT 向 TGS 请求访问特定服务（如 KingbaseES 数据库）的票据。
3.  **建立连接**：客户端将服务票据发送给数据库服务器，服务器验证票据有效性后，建立信任连接。

在这个过程中，KingbaseES 需要配置几个关键参数，以确保流程顺畅。

### 核心参数：include_realm

在 KingbaseES 中，最常被调优的参数之一是 `include_realm`。默认情况下，Kerberos 用户名通常包含域名后缀，例如 `user@EXAMPLE.COM`。然而，数据库系统中的本地用户名通常只是 `user`。如果直接将 `user@EXAMPLE.COM` 与数据库用户 `user` 进行匹配，认证可能会失败，因为两者不完全一致。

`include_realm` 参数控制着 KingbaseES 服务器在接收用户名时，是否保留或剥离域名部分。

-   **当 `include_realm = on` (默认)**：服务器期望接收到的用户名包含 Realm 部分。此时，你需要确保数据库中的用户名与 Kerberos Principal 完全一致，或者在 `sys_hba.conf` 中配置复杂的映射规则。
-   **当 `include_realm = off`**：服务器会自动剥离用户名中的 Realm 部分。例如，接收到 `jack@EXAMPLE.COM`，服务器内部将其视为 `jack`。这大大简化了数据库用户的配置，你只需在数据库中创建名为 `jack` 的用户即可。

**调优建议**：对于大多数企业内部部署，建议将 `include_realm` 设置为 `off`（即数值 0），这样可以避免域名后缀带来的匹配歧义，提升配置的简洁性和鲁棒性。

### 认证方法：gss 与 map

在 `sys_hba.conf` 文件中，你需要指定认证方法为 `gss`。同时，必须配置 `map` 参数。

`map` 参数指向一个用户名映射文件（通常是 `sys_ident.conf`）。这个映射文件定义了 Kerberos 用户名与数据库用户名之间的对应关系。例如：

```conf
# sys_ident.conf
krbmap    jack@EXAMPLE.COM    jack
```

这里，`krbmap` 是映射名称，`jack@EXAMPLE.COM` 是 Kerberos 提供的用户名，`jack` 是 KingbaseES 数据库中的本地用户名。如果没有这个映射，KingbaseES 将无法把 Kerberos 传来的身份转换为数据库内部的身份。

## 深入分析：时间同步与票据生命周期

Kerberos 认证对时间极其敏感。Kerberos 协议依赖于时间戳来防止重放攻击（Replay Attack）。因此，客户端、KDC（Kerberos 服务器）和 KingbaseES 服务器三者的时间必须严格同步。

**行业通用挑战**：在分布式环境中，确保多台机器时间同步是一个常见的运维痛点。如果时间偏差超过 Kerberos 配置的容忍度（通常为 5 分钟），认证将直接失败，报错信息可能晦涩难懂，如 `GSS-API error while initializing kadmin interface`。

**金仓实践案例**：在 KingbaseES 的部署实践中，我们强烈建议在部署前使用 NTP（Network Time Protocol）服务确保所有节点时间同步。如果配置 `krb_realm` 参数，还可以限制特定 Realm 的用户连接，增强安全性。例如，在 `sys_hba.conf` 中配置：

```conf
host   all   all   0.0.0.0/0   gss   krb_realm=EXAMPLE.COM   map=krbmap
```

这行配置不仅指定了 `gss` 认证，还限制了只有 `EXAMPLE.COM` 域内的用户才能连接，并通过 `map=krbmap` 指定了用户名映射规则。

### 连接字符串调优

对于应用程序而言，连接字符串的配置同样关键。在 KingbaseES 中，启用 Kerberos 认证通常需要在连接字符串中设置 `Integrated Security=true`，并移除 `Password` 参数。

但是，有一个细节需要注意：即使启用了集成安全，某些驱动程序（如 Kdbndp）可能仍然需要发送用户名。如果连接字符串中未指定 `Username`，驱动程序可能会尝试检测系统用户名。如果系统用户名与 Kerberos Principal 不一致，可能会导致问题。

**调优建议**：
1.  **显式指定用户名**：在连接字符串中明确指定 `Username` 参数，确保其与 `sys_ident.conf` 中映射的数据库用户名一致。
2.  **配置 `include_realm`**：如前所述，在 `kingbase.conf` 中设置 `include_realm = 0`，让服务器自动处理域名剥离，减少客户端配置的复杂性。
3.  **TGT 生命周期管理**：应用程序应确保在连接前，操作系统用户已成功获取有效的 TGT。可以使用 `kinit` 命令手动获取，或通过 PAM 模块在用户登录时自动获取。

## 实践应用：KingbaseES Kerberos 配置步骤

下面，我们通过一个完整的示例，演示如何在 KingbaseES V9 中配置 Kerberos 认证。假设我们有一个简单的场景：
-   Kerberos 服务器：`kdc.example.com`
-   KingbaseES 服务器：`test.example.com`
-   数据库用户：`jack`
-   Kerberos Principal：`jack@EXAMPLE.COM`
-   服务 Principal：`kingbase/test.example.com@EXAMPLE.COM`

### 第一步：环境准备与用户创建

首先，确保 KingbaseES 在编译时加入了 `--with-gssapi` 选项。创建数据库用户：

```sql
CREATE USER jack WITH PASSWORD 'REDACTED';
```
*注：虽然启用了 Kerberos，但创建用户时仍需提供密码占位，实际认证时该密码字段被忽略，仅用于满足SQL语法要求。*

### 第二步：配置 Kerberos 服务器

在 Kerberos 服务器上，创建与数据库用户同名的用户，并生成服务密钥表。

1.  创建用户：
    ```bash
    kadmin: ank jack
    ```
2.  创建服务 Principal 并导出密钥表：
    ```bash
    kadmin: ank -randkey kingbase/test.example.com
    kadmin: ktadd -k /home2/bliu/p_install/etc/kadm5.keytab kingbase/test.example.com
    ```
    确保密钥表文件 `kadm5.keytab` 的权限设置正确，KingbaseES 进程用户拥有读取权限。

### 第三步：配置 KingbaseES 服务器

1.  修改 `kingbase.conf`：
    ```conf
    include_realm = 0
    ```
2.  修改 `sys_hba.conf`：
    ```conf
    host   all   jack   0.0.0.0/0   gss   krb_realm=EXAMPLE.COM   map=krbmap
    ```
3.  修改 `sys_ident.conf`：
    ```conf
    krbmap    jack@EXAMPLE.COM    jack
    ```

### 第四步：客户端配置与测试

1.  配置客户端 `/etc/hosts`，确保能解析 Kerberos 服务器和 KingbaseES 服务器。
2.  获取 TGT：
    ```bash
    kinit jack
    ```
3.  验证 TGT：
    ```bash
    klist
    ```
    如果看到 `krbtgt/EXAMPLE.COM@EXAMPLE.COM`（注：EXAMPLE.COM 为示例域名），说明获取成功。
4.  连接数据库：
    ```bash
    ./ksql -U jack -d test
    ```
    如果连接成功，说明 Kerberos 认证配置无误。

## 结语

Kerberos 认证为 KingbaseES 提供了企业级的安全增强，通过消除密码传输风险和支持单点登录，显著提升了数据库访问的安全性。调优的关键在于理解 `include_realm` 的用户名映射逻辑，确保时间同步，并正确配置 `sys_hba.conf` 中的 `gss` 认证与 `map` 规则。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考；具体适用条件以 KingbaseES V9 官方文档为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
