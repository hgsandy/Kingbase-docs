# 金仓数据库KES如何配置Kerberos认证：Kerberos 是什么？为什么需要它？

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)


在企业的IT环境中，数据库往往是核心资产所在。如果只靠“账号+密码”来验证身份，就像是用一把钥匙开所有的门，一旦密码泄露，后果不堪设想。

Kerberos 是一种广泛使用的网络认证协议。它通过“票据（Ticket）”机制，让你只需要登录一次，就能访问所有被授权的资源。对于金仓数据库（KingbaseES，简称 KES）而言，配置 Kerberos 认证意味着从“单次密码验证”升级为“安全票据验证”，大幅提升了数据库访问的安全性。

本文将为你详细拆解如何在 KingbaseES 中配置 Kerberos 认证，从环境准备到具体参数修改，带你一步步实现这一安全加固。

## Kerberos 是什么？为什么需要它？

简单来说，Kerberos 的核心是“单点登录”和“票据交换”。

在传统模式下，你每次连接数据库，都要把密码发给服务器验证。如果网络被窃听，密码就可能泄露。而在 Kerberos 模式下，你首先向一个可信的第三方（KDC，密钥分发中心）证明你的身份，获得一张有时效性的“入场券”（TGT）。之后，你用这张票去连接数据库，数据库验证票的有效性即可，无需再次传输密码。

这种机制解决了两个核心问题：
1. <strong>密码不落地</strong>：密码不需要在客户端和数据库服务器之间通过网络明文传输。
2. <strong>集中管理</strong>：身份认证由 KDC 统一处理，便于企业统一权限策略。

对于金仓数据库用户来说，配置 Kerberos 意味着你的数据库访问将符合更严格的安全合规要求（如等保2.0三级），并显著提升防窃取能力。

## 环境准备与服务器端配置

在开始配置之前，你需要确保环境中已经部署了 Kerberos 服务器（KDC），并且数据库服务器与 KDC 服务器之间的时间同步误差不能超过 <strong>5分钟</strong>。如果时间不同步，Kerberos 票据将失效，导致认证失败。

### 1. 基础软件安装

在 Linux 环境中，你需要安装 Kerberos 相关的客户端和服务端软件包。通常包括 `krb5-libs`、`krb5-server` 和 `krb5-workstation`。这些软件提供了 Kerberos 协议的基础支持。

### 2. 修改 hosts 文件

为了确保数据库客户端和服务器能正确解析 KDC 的主机名，你需要修改客户端的 `/etc/hosts` 文件。

假设 KDC 服务器的 IP 是 `DB_HOST`，域名是 `kdc.example.com`，你需要添加如下映射：

```text
DB_HOST   kdc.example.com    kdc
DB_HOST   Kerberos.example.com    Kerberos
```

同时，确保数据库服务器 `test.example.com` 的 IP `DB_HOST` 也能被正确解析。

### 3. 创建数据库用户

在 KingbaseES 中，创建一个用于测试 Kerberos 认证的数据库用户。注意，Kerberos 认证时，数据库用户名通常需要与 Kerberos Principal 中的用户名保持一致或进行映射。

```sql
CREATE USER jack WITH PASSWORD 'REDACTED';
```

虽然创建了密码，但在 Kerberos 模式下，该密码将不再用于常规登录，而是作为备用或初始设置。

## 核心配置：sys_hba.conf 与 sys_ident.conf

KingbaseES 的客户端认证主要依赖两个配置文件：`sys_hba.conf` 和 `sys_ident.conf`。配置 Kerberos 的核心就是修改这两个文件。

### 1. 配置 sys_ident.conf（身份映射）

`sys_ident.conf` 的作用是将 Kerberos 服务器提供的用户名映射到 KingbaseES 数据库的用户名。如果不配置这一层映射，KingbaseES 服务器将无法匹配 Kerberos 提供的用户名与数据库中的用户。

编辑 `sys_ident.conf`，在末尾添加一行映射规则：

```text
# MAPNAME    SYSTEM-USERNAME   KDB-USERNAME
krbmap      jack@EXAMPLE.COM    jack
```

这里解释一下各部分的含义：
*   `krbmap`：自定义的映射名称（MAPNAME），需要在 `sys_hba.conf` 中引用。
*   `jack@EXAMPLE.COM`：Kerberos 服务器上的用户主体（Principal）。
*   `jack`：KingbaseES 数据库中对应的用户名。

### 2. 配置 sys_hba.conf（认证方式）

`sys_hba.conf` 是控制谁可以从哪里以什么方式登录数据库的核心文件。你需要将认证方式从传统的 `trust` 或 `md5` 改为 `gss`（GSSAPI，Kerberos 的底层协议）。

假设你希望允许 `DB_HOST/16` 网段的用户通过 Kerberos 连接：

```text
# 修改前
host   all   all   0.0.0.0/0   trust

# 修改后
host   all   all   DB_HOST/16  gss   map=krbmap   krb_realm=EXAMPLE.COM
```

关键参数说明：
*   `gss`：指定使用 Kerberos (GSSAPI) 认证方式。
*   `map=krbmap`：引用 `sys_ident.conf` 中定义的映射名称。
*   `krb_realm=EXAMPLE.COM`：限制仅允许 `EXAMPLE.COM` 域中的用户连接，增强安全性。

### 3. 配置 kingbase.conf

确保 `kingbase.conf` 中配置了正确的 Kerberos 服务器信息，并确认数据库服务器能够 Ping 通 KDC 服务器。此外，需要确保 Kingbase 在编译时加入了 `--with-gssapi` 选项，这是支持 Kerberos 认证的前提。

## 客户端认证与连接测试

服务器端配置完成后，接下来是客户端的操作。你需要在客户端获取 Kerberos 票据，然后使用数据库客户端工具连接。

### 1. 获取用户票据 (TGT)

在客户端机器上，使用 `kinit` 命令向 Kerberos 服务器请求票据授予票据（TGT）。

```bash
kinit jack
```

系统会提示你输入密码。输入正确的密码后，使用 `klist` 命令检查是否成功获取票据：

```bash
klist
```

如果成功，你会看到类似以下的输出，显示默认主体（Default principal）为 `jack@EXAMPLE.COM`，以及票据的有效期限：

```text
Default principal: jack@EXAMPLE.COM

Valid starting       Expires              Service principal
2023-03-30T19:06:44  2023-03-31T19:06:44  krbtgt/EXAMPLE.COM@EXAMPLE.COM
```

### 2. 连接数据库

获取票据后，你可以使用 KingbaseES 的命令行客户端 `ksql` 进行连接。

```bash
./ksql -U jack -d test
```

此时，客户端会自动使用已获取的 Kerberos 票据进行认证，而无需再次输入数据库密码。如果配置正确，你将成功登录数据库。

## 注意事项与最佳实践

配置 Kerberos 认证虽然提升了安全性，但也引入了额外的复杂性。在实际生产环境中，请注意以下几点：

1.  <strong>时间同步至关重要</strong>：Kerberos 协议对时间非常敏感。客户端、KDC 服务器和数据库服务器之间的时间差不能超过 5 分钟。如果时间不同步，认证将失败，并可能报出 `GSS-API error` 等错误。
2.  <strong>避免配置冲突</strong>：在 `sys_hba.conf` 中，认证规则是按顺序匹配的。确保 Kerberos 规则的位置正确，不会与其他规则（如 `trust`）产生冲突。如果配置错误，可能导致原有认证失效，造成数据库连接中断。
3.  <strong>生产环境慎用身份映射</strong>：虽然 `sys_ident.conf` 提供了灵活性，但在生产环境中，建议仔细评估身份映射的需求。不建议在生产中随意配置复杂的用户名映射，以免增加安全风险。
4.  <strong>密钥表权限</strong>：如果配置服务主体（Service Principal）的密钥表（Keytab），请确保密钥表文件的权限设置正确，仅允许 Kingbase 服务用户读取，防止密钥泄露。
5.  <strong>兼容性说明</strong>：KingbaseES 兼容 PostgreSQL 生态与语法，其 Kerberos 配置逻辑与 PostgreSQL 类似，但具体参数名（如 `sys_hba.conf`）遵循金仓数据库的规范。

## 总结

通过配置 Kerberos 认证，金仓数据库（KingbaseES）实现了从“密码验证”到“票据验证”的安全升级。这不仅提升了数据库访问的安全性，还简化了多应用环境下的身份管理。

核心步骤回顾：
1.  <strong>环境准备</strong>：确保时间同步，安装 Kerberos 软件。
2.  <strong>服务器配置</strong>：修改 `sys_ident.conf` 建立用户名映射，修改 `sys_hba.conf` 启用 `gss` 认证。
3.  <strong>客户端操作</strong>：获取 TGT 票据，使用客户端工具连接。

这一配置过程虽然涉及多个文件，但只要理清 `sys_hba.conf`（控制谁能连）和 `sys_ident.conf`（控制名字怎么映射）的关系，就能顺利完成。对于追求高安全等级的企业用户，这是一项值得投入的基础安全建设。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
