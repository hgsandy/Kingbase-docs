# 电科金仓数据库如何兼容 Oracle？

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/f62f948a-9cc2-48f4-921d-aa500f8577ff.webp)


你是不是正在为公司的核心系统“换芯”发愁？

以前很多关键业务系统，比如财务、ERP，都是基于 Oracle 数据库开发的。Oracle 功能强大，但授权费贵、维护成本高，而且对国产化环境的支持有时不够灵活。现在，越来越多的企业想要把系统迁移到国产数据库上，但开发人员最怕的就是：“以前写的 SQL 语句还能跑吗？”“现有的程序需要大改吗？”

这就是数据库兼容性的核心价值——<strong>让你无需重写代码，也能平滑切换到新平台。</strong>

今天，我们就来聊聊电科金仓（原人大金仓）的 KingbaseES 是如何做到“兼容 Oracle”的。简单来说，就是让习惯了 Oracle 的开发者和 DBA（数据库管理员），能以最少的改动，甚至零改动，把应用迁移到金仓数据库上。

## 什么是“兼容模式”？

在深入技术细节之前，我们先搞懂一个核心概念：<strong>兼容模式</strong>。

很多人以为，数据库兼容就是“支持 Oracle 的语法”。这没错，但不完整。真正的兼容，是<strong>“开箱即用”</strong>。

想象一下，你以前住的是 Oracle 家的房子，家具摆设、水电线路都是按 Oracle 的标准设计的。现在你要搬到金仓的新房子里。如果金仓的房子结构和 Oracle 一模一样，你只需要把家具搬过来就能住，不需要重新打墙、改管道。这个“一模一样的结构”，就是<strong>兼容模式</strong>。

KingbaseES 提供了专门的 <strong>Oracle 兼容模式</strong>。在这个模式下，金仓数据库会模拟 Oracle 的行为，让你觉得它就是一个 Oracle 数据库。

## 兼容模式怎么开启？

不管你是用传统的 Windows/Linux 安装，还是用更现代的 Docker 容器化部署，开启兼容模式都非常简单。核心就一个参数：<strong>`DB_MODE=oracle`</strong> 或者在实例配置时选择 <strong>Oracle 兼容模式</strong>。

### 1. Docker 部署：一行命令搞定

如果你习惯使用 Docker 容器，开启兼容模式只需要在启动命令中加上一个环境变量。

比如，部署 KingbaseES 的 Oracle 兼容版时，你可以这样写命令：

```bash
docker run -tid --privileged \
--name kingbase_oracle \
--restart=always \
-p 54321:54321 \
-v /opt/kingbase/data:/home/kingbase/userdata \
-e NEED_START=yes \
-e DB_USER=system \
-e DB_PASSWORD=YourStrongPassword \
-e DB_MODE=oracle \
-e ENCODING=UTF8 \
kingbase:latest /usr/sbin/init
```

<strong>划重点：</strong>
*   <strong>`-e DB_MODE=oracle`</strong>：这是最关键的一行。它告诉金仓数据库：“请模拟 Oracle 的行为模式”。
*   <strong>`-e ENCODING=UTF8`</strong>：推荐设置字符集为 UTF8，避免中文乱码问题。
*   <strong>默认用户</strong>：通常使用 `system` 作为默认管理员账号，密码由你自定义。

通过这个简单的配置，你的金仓数据库就已经具备了 Oracle 的“灵魂”。

### 2. Windows 本地安装：图形界面选择

对于习惯在 Windows 上操作的朋友，金仓也提供了非常友好的图形化安装向导。

在安装过程中，当配置数据库实例参数时，你会看到一个选项叫 <strong>“兼容模式” (Mode)</strong>。
*   一定要选择 <strong>Oracle 兼容模式</strong>。
*   字符集推荐选择 <strong>UTF8</strong>（或者 GBK，视你原有系统而定，但 UTF8 更通用）。
*   大小写敏感：如果你之前习惯 Oracle 的行为（默认不敏感），建议选择 <strong>NO</strong>（不敏感）。

这样配置后，你创建的实例就完全按照 Oracle 的标准来运行了。

## 兼容了哪些东西？

开启了兼容模式后，KingbaseES 并不是简单地“能跑”，而是从语法、对象到系统视图，全方位地模拟 Oracle。

### 1. SQL 语法与函数

这是开发人员最关心的部分。Oracle 有很多特有的 SQL 语法，比如 `DECODE` 函数、`NVL` 函数、`SYSDATE` 日期处理、以及复杂的 `CONNECT BY` 递归查询等。

在 Oracle 兼容模式下，KingbaseES 原生支持这些语法和函数。你不需要修改代码中的 SQL 语句，金仓数据库就能正确解析和执行它们。

<strong>举个例子：</strong>
如果你有一段代码用了 Oracle 特有的 `DECODE` 函数：
```sql
SELECT DECODE(status, 1, '正常', 0, '异常', '未知') FROM orders;
```
在兼容模式下，金仓数据库会直接识别并执行 `DECODE`，就像在 Oracle 里一样。

### 2. 数据库对象

Oracle 数据库里有很多特有的对象，比如：
*   <strong>序列 (Sequence)</strong>：用于生成唯一 ID。
*   <strong>视图 (View)</strong>：特别是 Oracle 特有的物化视图语法。
*   <strong>存储过程与函数</strong>：Oracle 的 PL/SQL 语言非常强大，金仓兼容了大部分 PL/SQL 语法。
*   <strong>同义词 (Synonym)</strong>：用于简化对象访问。

在迁移过程中，这些对象的结构和定义都会被金仓兼容。你不需要重新编写存储过程，金仓能直接运行它们。

### 3. 系统视图

Oracle 数据库提供了一些系统视图（如 `dual` 表、`v$session` 等），供管理员和应用程序查询数据库状态。

KingbaseES 在 Oracle 兼容模式下，也提供了类似的系统视图。这意味着，如果你的应用程序里硬编码了查询 `dual` 表来获取当前时间（如 `SELECT SYSDATE FROM dual`），在金仓里也能正常运行。

<strong>注意：</strong> 虽然兼容了大部分系统视图，但极少数非常底层或特定版本的视图可能需要微调。不过，对于 90% 以上的业务应用，这些细节是可以忽略的。

## 迁移过程中需要注意什么？

虽然兼容模式非常强大，但“兼容”不等于“完全一致”。在从 Oracle 迁移到金仓的过程中，你还需要注意以下几点。

### 1. 数据类型差异

Oracle 和 KingbaseES 在数据类型上有一些细微差别。例如，Oracle 的 `VARCHAR2` 对应金仓的 `VARCHAR` 或 `VARCHAR2`（兼容模式下支持）。

<strong>建议：</strong>
*   在迁移前，使用金仓提供的 <strong>迁移评估工具 (KDMS)</strong> 对源数据库进行扫描。
*   KDMS 会自动分析你的 Oracle 数据库，找出所有不兼容的对象和数据类型，并生成一份详细的 <strong>兼容性分析报告</strong>。
*   这份报告会告诉你：“这里有个字段类型不兼容，建议改成 XX”。这样你就能心中有数，提前修改代码或调整表结构。

### 2. 字符集问题

字符集不匹配是迁移中最常见的“坑”。如果 Oracle 库是 `ZHS16GBK`，而金仓库是 `UTF8`，可能会出现乱码或字符长度计算错误。

<strong>建议：</strong>
*   在创建金仓实例时，务必确认字符集与源库一致，或者在应用层做好字符集转换。
*   推荐使用 `UTF8`，因为它是国际标准，兼容性更好，能避免很多潜在的乱码问题。

### 3. 性能调优

虽然语法兼容了，但底层执行计划可能不同。Oracle 和优化器金仓兼容 PostgreSQL 生态，但针对 Oracle 场景做了深度优化）的执行计划生成机制有差异。

<strong>建议：</strong>
*   迁移后，进行充分的 <strong>性能测试</strong>。
*   金仓数据库提供了强大的 <strong>性能监控工具</strong> 和 <strong>性能分析报告</strong>，可以帮助你分析慢查询。
*   如果发现某些 SQL 在金仓上变慢，可以使用 `EXPLAIN` 命令查看执行计划，必要时调整索引或重写 SQL。

## 总结

KingbaseES 的 Oracle 兼容模式，不是简单的“语法翻译器”，而是一个<strong>全方位的行为模拟器</strong>。

*   <strong>对开发者而言</strong>：意味着<strong>代码复用</strong>。你不需要重写 SQL 和存储过程，大大降低了迁移成本。
*   <strong>对 DBA 而言</strong>：意味着<strong>管理平滑</strong>。你熟悉的 Oracle 管理工具和命令，在金仓里大部分也能继续使用。
*   <strong>对企业而言</strong>：意味着<strong>自主可控</strong>。在享受国产数据库安全、稳定、服务优势的同时，避免了巨大的重构风险。

从 Oracle 迁移到金仓，不是一场“推倒重来”的革命，而是一次“平滑过渡”的进化。通过开启兼容模式、使用迁移评估工具、并进行充分的测试，你可以轻松实现这一目标。

> <strong>声明：</strong> 本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
