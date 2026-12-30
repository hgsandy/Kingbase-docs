# 金仓数据库｜MySQL迁移至电科金仓：KFS数据同步与KDTS迁移实践

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/d01e70ea-2cbb-40a4-a476-00b65ea39bfa.webp)


在数据库国产化替代的浪潮中，许多技术决策者面临着一个共同的困境：业务系统不能停，但底层数据库必须换。

你是否经历过这样的场景？在深夜两点，盯着屏幕上滚动的迁移日志，手指悬在键盘上不敢离开，生怕哪条SQL报错就得从头再来。那种感觉，就像搬家搬到一半发现箱子全散了架，东西撒了一地，还得一件件重新打包。

去年，某金融机构的技术负责人曾向我吐槽，他们尝试用传统的 `mysqldump` 工具进行数据导出导入。10GB 的数据折腾了整整一个周末，中间还因为字符集和语法兼容性问题翻车了一次。他感叹道：“这哪是迁移啊，这是渡劫。”

这种“渡劫”般的体验，并非个例。在从 MySQL 迁移至电科金仓（KingbaseES）的过程中，<strong>数据一致性、业务连续性和语法兼容性</strong>是横在面前的三座大山。

但如果你选对了工具，大部分问题都可以被工具扛下。本文将结合真实案例，拆解如何利用 <strong>KDTS（Kingbase Data Transformation Service）</strong> 完成核心数据的平滑搬迁，以及如何利用 <strong>KFS（Kingbase FlySync）</strong> 实现异构数据源的实时同步与校验，为你提供一套可落地的替代路径。

## 替代背景：从“手工搬运”到“智能搬迁”

### 为什么必须做替代？

随着信创政策的深入，许多行业从合规、安全可控的角度出发，开始规划数据库替代方案。

对于许多企业而言，MySQL 曾是互联网业务的主力数据库，但在面对高并发、复杂事务以及国产化适配需求时，往往需要引入额外的中间件或进行复杂的分库分表改造。

<strong>金仓数据库</strong>是国产数据库的重要选择之一，其 <strong>KingbaseES</strong> 版本提供了与多种开源数据库生态与语法的兼容能力。

然而，替代的核心难点不在于数据库本身，而在于<strong>迁移过程</strong>。

传统的迁移方式通常依赖 DBA 手动编写脚本、使用命令行工具导出数据再导入。这种方式存在几个显著痛点：
1.  <strong>效率低下</strong>：大数据量下，全量迁移耗时极长，容易超时。
2.  <strong>风险不可控</strong>：网络闪断、权限不足、对象依赖关系复杂等问题，往往导致迁移中断，且难以断点续传。
3.  <strong>缺乏校验</strong>：迁移完成后，如何证明数据没有丢失、没有损坏？传统方式往往缺乏自动化的校验机制。

因此，选择一个具备<strong>智能翻译、并行迁移、完善容错</strong>能力的迁移工具，成为替代项目成功的关键。

## 评估选型：为什么选择金仓的迁移组合？

在评估阶段，我们主要关注三个维度：<strong>工具的专业性、迁移的效率、以及同步的实时性</strong>。

### KDTS：专业的“智能搬家公司”

<strong>KDTS（Kingbase Data Transformation Service）</strong> 是电科金仓官方提供的专业数据库迁移工具。

与通用的命令行工具不同，KDTS 的核心能力在于其针对异构数据库迁移的深度优化：

*   <strong>智能翻译</strong>：自动处理源库（如 MySQL）与目标库（KingbaseES）之间的数据类型映射和语法转换。你不需要一行行手动改写 SQL，工具会自动完成结构迁移。
*   <strong>并行迁移</strong>：基于多线程异步处理机制，单机多线程迁移效率显著高于串行处理工具，大幅缩短迁移窗口时间。
*   <strong>完善容错</strong>：支持断点续传、二次迁移、出错继续/终止等策略。网络闪断了也不怕，任务可以从断点处继续，无需从头开始。
*   <strong>双形态支持</strong>：提供 BS 版（Web 界面）和 SHELL 版（命令行），既适合新手图形化操作，也适合脚本化批量运维。

### KFS：实时同步的“最后一公里”

数据迁移完成后，业务切换往往需要一段“双写”或“同步校验”期。此时，<strong>KFS（Kingbase FlySync）</strong> 的作用就凸显出来了。

KFS 是异构数据同步软件，独立于数据库运行，不承载业务数据存储与查询。它的核心价值在于：
1.  <strong>实时同步</strong>：在迁移完成后，KFS 可以持续捕获源端 MySQL 的增量数据，同步至目标端金仓数据库，确保目标端数据与源端保持最终一致。
2.  <strong>数据校验</strong>：KFS 具备数据校验能力，可以定期比对源端与目标端的数据一致性，为业务割接提供信心。

<strong>选型结论</strong>：
*   <strong>KDTS</strong> 负责“搬家”：完成全量结构迁移和数据搬迁。
*   <strong>KFS</strong> 负责“同步”：在迁移后及业务割接期，保证数据实时一致。

两者配合，构成了从“静态搬迁”到“动态同步”的完整替代闭环。

## 替代路径：KDTS 迁移实操步骤

以下基于某金融机构从 MySQL 迁移至 KingbaseES 的实践，梳理出标准化的迁移步骤。

### 第一步：迁移前检查与准备

在动手之前，确认以下几件事，能省掉后面 80% 的麻烦：

1.  <strong>网络互通</strong>：迁移工具所在服务器能访问源端 MySQL 和目标端 KingbaseES 的 IP 和端口。
2.  <strong>源端权限</strong>：MySQL 迁移账号需具备读取元数据和全量数据的权限（如 `SELECT`, `SHOW VIEW`, `LOCK TABLES` 等）。
3.  <strong>目标端权限</strong>：KingbaseES 账号需具备 `sysdba` 或同等管理员权限，以便创建用户、表空间及对象。
4.  <strong>防火墙开放</strong>：KDTS Web 端口（默认 <strong>54523</strong>）需要开放。

```bash
[root@openeuler-server mnt]# firewall-cmd --zone=public --add-port=54523/tcp --permanent
success
[root@openeuler-server mnt]# firewall-cmd --zone=public --add-port=54523/tcp --permanent
success
[root@openeuler-server mnt]# firewall-cmd --reload
success
```

> <strong>特别提醒</strong>：如果是从 MySQL 迁移至 KingbaseES，目标数据库的兼容模式<strong>必须设置为 MySQL</strong>。否则，KingbaseES 将默认使用其他兼容模式，导致语法不兼容，迁移失败。

### 第二步：KDTS 工具启动与配置

KDTS 在 KingbaseES 安装时通常已内置。

1.  <strong>启动服务</strong>：
    使用 `kingbase` 用户登录服务器，切换到 KDTS 目录。
    ```bash
    [kingbase@openeuler-server ~]$ cd /redo/Kingbase/ES/V8/ClientTools/guitools/KDts
    [kingbase@openeuler-server KDts]$ ls
    KDTS-CLI  KDTS-WEB
    ```
    执行启动脚本：
    ```bash
    ./startup.sh
    ```
    浏览器访问 `http://<IP>:54523`，使用默认凭证登录（具体版本默认凭证请以官方发布说明为准）。

2.  <strong>配置数据源</strong>：
    *   <strong>源数据源</strong>：填写 MySQL 的连接信息（IP、端口、用户名、密码），点击“测试连接”，确保通过。
    *   <strong>目标数据源</strong>：填写 KingbaseES 的连接信息，同样测试连接。

### 第三步：创建并执行迁移任务

1.  <strong>新建任务</strong>：
    进入「迁移任务管理」→「新建任务」。
    *   <strong>任务名称</strong>：例如 `MySQL_to_KES_迁移任务`。
    *   <strong>源数据源</strong>：选择上一步创建的 MySQL 数据源。
    *   <strong>目标数据源</strong>：选择 KingbaseES 数据源。

2.  <strong>选择对象与参数</strong>：
    *   勾选需要迁移的数据库、表、视图、存储过程等对象。
    *   配置迁移参数，如“是否忽略建表语句错误”、“是否跳过数据校验”等。建议开启“生成校验报告”选项。

3.  <strong>保存并执行</strong>：
    点击「保存并迁移」，系统开始执行。KDTS 将按以下顺序执行：
    *   <strong>结构迁移</strong>：创建表结构、索引、约束。
    *   <strong>数据搬迁</strong>：抽取源端数据并写入目标端。
    *   <strong>校验验证</strong>：迁移完成后自动生成校验报告。

整个过程不需要写一行 SQL，不需要敲一条复杂的迁移命令。

## 风险与应对：迁移中的关键挑战

### 风险一：字符集与编码问题

<strong>现象</strong>：MySQL 默认字符集多为 `utf8` 或 `utf8mb4`，而 KingbaseES 默认可能为 `SQL_ASCII` 或 `UTF8`。若配置不当，可能导致中文乱码或特殊表情符号丢失。

<strong>应对</strong>：
*   在创建 KingbaseES 目标数据库时，明确指定 `ENCODING = 'UTF8'`。
*   在 KDTS 迁移任务参数中，确认字符集映射规则。
*   迁移后，使用 KFS 进行数据校验，重点检查含特殊字符的字段。

### 风险二：大对象与复杂结构迁移

<strong>现象</strong>：MySQL 中的 `JSON` 类型、`ENUM` 类型或复杂的存储过程，在金仓中可能需要转换。

<strong>应对</strong>：
*   KDTS 的“智能翻译”功能通常能处理大部分常见类型映射。
*   对于复杂存储过程，建议先在测试环境进行小规模迁移验证，查看转换后的 SQL 语法是否正确。
*   若遇到无法自动转换的对象，可手动修改迁移脚本或使用 KES Studio 进行辅助开发。

### 风险三：业务连续性中断

<strong>现象</strong>：全量迁移期间，业务系统可能面临短暂停机或数据不一致。

<strong>应对</strong>：
*   利用 KDTS 的并行迁移能力，缩短全量迁移时间。
*   迁移完成后，立即启动 <strong>KFS</strong>，开启从 MySQL 到 KingbaseES 的增量实时同步。
*   在 KFS 同步延迟极低（通常秒级）且数据校验通过后，进行业务切换。
*   切换后，KFS 继续运行一段时间，确保源端产生的任何新数据都能同步到目标端，实现“无缝割接”。

## 替代效果：量化验证与最佳实践

### 效果验证

在某金融机构的实践中，采用 <strong>KDTS + KFS</strong> 的组合方案，取得了以下效果：

1.  <strong>迁移效率提升</strong>：相比传统的 `mysqldump`，KDTS 的并行迁移机制显著缩短了迁移时间，且支持断点续传，极大降低了重试成本。
2.  <strong>数据一致性保障</strong>：迁移完成后，KDTS 自动生成的校验报告与 KFS 的实时数据比对，确保了源端与目标端数据的一致性。<strong>数据高一致性</strong> 是迁移成功的核心指标。
3.  <strong>运维复杂度降低</strong>：图形化界面降低了操作门槛，DBA 无需深入理解底层迁移逻辑，只需配置数据源和任务参数即可。

### 给替代规划者的核心建议

1.  <strong>先评估，后迁移</strong>：
    在正式迁移前，建议使用 <strong>KDMS（Kingbase Data Migration System）</strong> 进行迁移评估。KDMS 可以自动扫描源库对象，分析兼容性差异，生成改造点与工作量评估报告。这能让你在动手前就清楚“坑”在哪里。

2.  <strong>测试环境先行</strong>：
    务必在测试环境中完整跑一遍迁移流程，包括结构迁移、数据搬迁、KFS 同步、业务验证。不要在生产环境首次尝试。

3.  <strong>关注兼容模式</strong>：
    再次强调，从 MySQL 迁移至 KingbaseES，<strong>目标库的兼容模式必须设置为 MySQL</strong>。这是语法兼容的基础。

4.  <strong>同步工具不可少</strong>：
    不要认为 KDTS 迁移完就结束了。<strong>KFS</strong> 的实时同步与校验能力，是保障业务平滑切换、降低回滚风险的“安全带”。

5.  <strong>保留回滚方案</strong>：
    在业务切换期间，保持 MySQL 可写，或保留 MySQL 的只读副本，以便在切换失败时快速回滚。

数据库替代不是简单的“复制粘贴”，而是一次系统性的工程。选对工具、理清路径、把控风险，才能让替代过程从“渡劫”变为“真香”。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
