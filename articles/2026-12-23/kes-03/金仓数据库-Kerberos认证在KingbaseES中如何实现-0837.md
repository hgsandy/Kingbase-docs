# 金仓数据库｜Kerberos认证在KingbaseES中如何实现

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/cc47befc-9235-4765-be4a-507798e57570.webp)


你是否经历过这样的场景：为了连接数据库，你的应用程序里不得不硬编码数据库密码。每次修改密码，都要重新编译代码或修改配置文件，甚至要重启应用才能生效。如果黑客截获了这些明文传输的密码，后果不堪设想。在大型企业和金融系统中，这种“密码满天飞”的做法是严格禁止的。

为了解决这个问题，KingbaseES 引入了 Kerberos 认证机制。简单来说，它让你“一次登录，处处通行”，应用程序不再需要处理密码。本文将为你拆解这项技术在 KingbaseES 中的实现原理与配置步骤。

## 为什么需要“集成安全”？

传统的数据库登录通常依赖“用户名+密码”。这种方式最大的痛点在于安全性与便捷性的矛盾：密码必须存储在应用配置中，一旦配置文件泄露，数据库就失去了最后一道防线。

KingbaseES 提供了一种更安全的替代方案，称为<strong>集成安全性（Integrated Security）</strong>。它利用操作系统级别的认证（如 Kerberos 或 Windows Active Directory）来验证用户身份 [C3]。

在这种模式下，认证过程被移交给了操作系统。应用程序通过操作系统提供的已打开登录会话，将身份验证传递给数据库，而<strong>应用程序本身永远不需要处理或存储密码</strong> [C3]。这不仅消除了密码泄露的风险，还简化了应用的管理。

## Kerberos 的工作原理

Kerberos 是一种网络认证协议，其核心思想是“票据（Ticket）”交换，而非直接传输密码。在 KingbaseES 中，Kerberos 认证主要涉及三个角色：

1.  <strong>客户端（Client）</strong>：尝试连接数据库的应用程序或用户。
2.  <strong>认证服务器（AS）</strong>：负责验证用户身份并发放初始票据。
3.  <strong>门票分配服务器（TGS）</strong>：负责发放访问特定服务（如 KingbaseES 数据库）的票据 [C5]。

### 认证流程简述

当你尝试连接数据库时，过程如下：

1.  <strong>请求票据</strong>：客户端向认证服务器请求访问 TGS 的票据。
2.  <strong>获取 TGT</strong>：认证服务器验证客户端身份后，生成一个会话密钥和一个<strong>票据授予票据（TGT）</strong>，并将其加密发给客户端 [C5]。
3.  <strong>申请服务票据</strong>：客户端使用 TGT 向 TGS 申请访问 KingbaseES 数据库的特定服务票据 [C5]。
4.  <strong>建立连接</strong>：TGS 验证 TGT 后，发放数据库服务票据。客户端使用该票据与 KingbaseES 建立加密连接 [C5]。

整个过程对应用程序是透明的。你只需要在连接字符串中指定 `Integrated Security=true`，并删除密码参数即可 [C3]。

## KingbaseES 中的配置实现

要在 KingbaseES 中启用 Kerberos 认证，需要完成服务器端和客户端的配置。以下配置基于 KingbaseES V9 版本，主要涉及三个核心文件的修改。

### 1. 服务器端配置

首先，确保 KingbaseES 服务器在编译时已加入 Kerberos 支持（`--with-gssapi`） [C11]。

<strong>步骤一：修改 `kingbase.conf`</strong>

在 KingbaseES 的配置文件中，需要指定 Kerberos 的域名（Realm）和密钥表文件路径 [C11]。例如：

```ini
krb_server_keyfile = '/path/to/keytab/file'
krb_realm = 'EXAMPLE.COM'
```

*   `krb_server_keyfile`：指向包含数据库服务密钥的 `.keytab` 文件。
*   `krb_realm`：指定 Kerberos 域，如 `EXAMPLE.COM`。

<strong>步骤二：修改 `sys_hba.conf`</strong>

这是控制客户端连接认证方式的关键文件。你需要将认证方法从 `trust` 或 `md5` 改为 `gss` [C11]。

```ini
# 修改前
host   all   all   0.0.0.0/0   trust

# 修改后
host   all   all   DB_HOST/16   gss
```

*   `gss`：表示使用 GSS-API（通用安全服务应用程序接口）进行认证，底层即 Kerberos。
*   你可以同时指定 `krb_realm` 和 `map` 来限制允许的域和用户映射 [C11]。

<strong>步骤三：配置用户名映射 `sys_ident.conf`</strong>

Kerberos 中的用户名通常包含域名（如 `jack@EXAMPLE.COM`），而数据库中的用户名可能只是 `jack`。因此，需要在 `sys_ident.conf` 中建立映射关系 [C11]。

```ini
# MAPNAME    SYSTEM-USERNAME   KDB-USERNAME
krbmap      jack@EXAMPLE.COM    jack
```

*   `krbmap`：映射名称。
*   `jack@EXAMPLE.COM`：Kerberos 提供的全限定用户名。
*   `jack`：数据库中对应的数据库用户名。

如果不配置此映射，KingbaseES 将无法匹配数据库用户与 Kerberos 用户，导致认证失败 [C11]。

### 2. Kerberos 服务器端准备

在 KingbaseES 服务器配置之前，你需要在一个独立的 Kerberos 服务器（如 MIT Kerberos 或 Windows AD）上进行操作：

1.  <strong>创建数据库主体</strong>：在 Kerberos 数据库中创建一个与数据库主机名一致的服务主体 [C12]。
    ```bash
    kadmin: ank -randkey kingbase/test.example.com
    ```
2.  <strong>导出密钥表</strong>：将该主体的密钥导出到 KingbaseES 服务器指定的 `.keytab` 文件中 [C12]。
    ```bash
    kadmin: ktadd -k /path/to/kadm5.keytab kingbase/test.example.com
    ```
3.  <strong>创建数据库用户</strong>：在 Kerberos 数据库中创建与数据库用户同名的主体 [C12]。
    ```bash
    kadmin: ank jack
    ```

### 3. 客户端连接示例

配置完成后，客户端连接方式发生显著变化。

<strong>使用 `ksql` 命令行工具</strong>

```bash
# 获取用户 TGT
kinit jack

# 连接数据库，无需输入密码
./ksql -U jack -d test
```

*   `kinit jack`：向 Kerberos 服务器申请用户 `jack` 的票据授予票据（TGT） [C2]。
*   连接时，KingbaseES 客户端会自动利用系统缓存的 TGT 进行认证，无需输入密码 [C2]。

<strong>应用程序连接字符串</strong>

在应用程序中，连接字符串应设置为：

```text
Server=DB_HOST;Port=54321;Database=test;Username=jack;Integrated Security=true;
```

*   `Integrated Security=true`：启用集成安全，禁用密码认证 [C3]。
*   `Username`：指定数据库用户名。如果省略，客户端会尝试检测系统用户名 [C3]。

## 关键注意事项

### 时间同步至关重要

Kerberos 协议对时间非常敏感。KingbaseES 服务器、Kerberos 服务器以及客户端之间的时间差<strong>不能超过 5 分钟</strong> [C12]。如果时间不同步，会出现如下错误：

```text
kadmin: GSS-API (or Kerberos) error while initializing kadmin interface
```

配置前，请务必使用 `ntpdate` 或 `chronyd` 同步三台机器的时间 [C12]。

### 兼容性说明

KingbaseES 的 Kerberos 实现<strong>兼容 PostgreSQL 生态与语法</strong> [C11]。这意味着，如果你之前熟悉 PostgreSQL 的 GSSAPI 配置，迁移到 KingbaseES 时，大部分配置逻辑是相通的。

### 适用场景

*   <strong>企业内部网</strong>：用户已通过 Windows AD 或 Linux 域控登录，无需重复输入密码。
*   <strong>高安全要求行业</strong>：金融、政府等对数据泄露零容忍的场景。
*   <strong>自动化运维</strong>：脚本执行数据库任务时，无需在脚本中明文存储密码。

## 结语

Kerberos 认证在 KingbaseES 中的实现，本质上是将“密码管理”的责任从应用程序移交给了操作系统和 Kerberos 基础设施。通过配置 `kingbase.conf`、`sys_hba.conf` 和 `sys_ident.conf`，你可以轻松启用这一安全机制。

记住三个关键点：<strong>时间同步</strong>是前提，<strong>用户名映射</strong>是桥梁，<strong>集成安全连接</strong>是结果。一旦配置完成，你的数据库访问将更加安全、便捷。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
