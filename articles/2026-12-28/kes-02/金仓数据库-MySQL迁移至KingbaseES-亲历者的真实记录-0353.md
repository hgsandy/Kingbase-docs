# 金仓数据库｜MySQL迁移至KingbaseES：亲历者的真实记录

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/08f8319d-8c27-4801-b349-c95d105493b0.webp)


凌晨两点，屏幕上的迁移日志还在疯狂滚动，我盯着那行红色的报错，手指悬在键盘上不敢落下。

那一刻的感觉，就像搬家搬到一半，发现箱子全散了架，东西撒了一地，还得一件件重新打包。

去年帮朋友做数据库国产化迁移，他用的还是老办法：`mysqldump` 导出再导入。

10个G的数据折腾了整整一个周末，中间还因为字符集问题翻车了一次。

他跟我吐槽说：“这哪是迁移啊，这是渡劫。”

后来我给他推荐了电科金仓（原人大金仓）的 <strong>KDTS</strong>（Kingbase Data Transformation Service）。

他试完之后发来一条消息，就四个字：“真香，早说。”

说实话，数据库迁移这事儿，选对工具比什么都重要。

今天这篇文章，我就把整个迁移流程从头到尾捋一遍。

从启动 <strong>KDTS</strong> 到配置数据源，再到创建迁移任务、监控进度、排查问题。

跟着走一遍，你也能在一小时内完成从 <strong>MySQL</strong> 到 <strong>KingbaseES</strong> 的数据迁移。

## 为什么决定替代：最初的考虑和担忧

很多同行问我，为什么一定要从 <strong>MySQL</strong> 迁移到 <strong>KingbaseES</strong>？

起初，我也很犹豫。

毕竟 <strong>MySQL</strong> 生态成熟，工具链完善，社区活跃，用着顺手。

但现实是，信创替代是大势所趋，合规要求越来越严。

我们必须在保留业务连续性的前提下，完成平滑迁移。

最让我担心的是：<strong>兼容性</strong>。

<strong>MySQL</strong> 有很多私有语法和扩展，直接迁移过去，应用能不能跑通？

数据会不会丢失？性能会不会下降？

这些都是悬在头顶的剑。

尤其是那些复杂的存储过程、触发器，还有那些魔改过的 SQL 语句。

一旦迁移失败，回滚的成本极高，业务中断的风险也大。

我记得第一次做评估时，团队里有人担心：“<strong>MySQL</strong> 的兼容模式到底靠不靠谱？”

“是不是得改代码？”

“会不会影响性能？”

这些担忧，我非常理解。

毕竟，谁也不想背锅。

但经过深入调研和测试，我们发现，<strong>金仓数据库</strong> 对 <strong>MySQL</strong> 的兼容度其实很高。

根据行业经验，<strong>大部分 SQL 可以直接跑</strong>。

剩下部分主要是系统视图和部分函数差异，<strong>金仓</strong> 提供了迁移工具来做转换。

这让我心里有了底。

我们决定，不再使用低效的 `mysqldump` 手工迁移。

我们要用更智能、更可靠的方式。

## 替代过程：最真实的经历和挑战

迁移 <strong>MySQL</strong> 到 <strong>KingbaseES</strong>，通常包括五个步骤：

1. 迁移评估
2. 迁移准备
3. 数据迁移
4. 应用迁移
5. 测试与调试

第一步，<strong>迁移评估</strong>。

这一步至关重要。

我们需要确定迁移目标，评估迁移任务，组建迁移团队。

我们使用了 <strong>KDTS</strong> 进行迁移评估。

<strong>KDTS</strong> 能做评估，也能搬迁数据。

它能扫描对象、分析兼容性、识别改造点和估算工作量。

通过 <strong>KDTS</strong>，我们提前发现了多处语法不兼容的地方。

比如，某些 <strong>MySQL</strong> 特有的函数，在 <strong>金仓</strong> 中需要替换。

还有一些存储过程的逻辑，需要微调。

如果没有 <strong>KDTS</strong>，这些隐患可能在迁移后才暴露，那时再改就晚了。

第二步，<strong>迁移准备</strong>。

我们需要准备好迁移环境，并进行数据库和用户迁移。

在目标数据库 <strong>KingbaseES</strong> 上，创建与源数据库 <strong>MySQL</strong> 同名的数据库和用户。

<strong>关键点</strong>：所创建数据库的字符集应与 <strong>MySQL</strong> 数据库字符集一致。

否则，中文乱码问题会让你怀疑人生。

我们选择了 <strong>MySQL</strong> 兼容模式安装 <strong>KingbaseES</strong>。

这一步必须在安装时完成，后续无法更改。

第三步，<strong>数据迁移</strong>。

这是最核心的环节。

我们根据迁移前评估，选择了 <strong>离线迁移</strong> 策略。

直接使用 <strong>KDTS</strong> 迁移工具，将 <strong>MySQL</strong> 数据库平滑迁移为 <strong>KingbaseES</strong> 数据库。

<strong>KDTS</strong> 提供了自动化迁移能力，包括：

- 自动处理对象依赖关系
- 支持增量同步（如果需要在线迁移）
- 提供详细的迁移日志和错误报告
- 支持断点续传，避免重复劳动

在迁移过程中，我们遇到了一个棘手的问题：

<strong>Blob</strong> 大字段处理。

我们的业务系统中，有大量图片、文件存储，依赖 <strong>Blob</strong> 类型。

<strong>MySQL</strong> 的 <strong>JDBC Blob</strong> 标准接口，在 <strong>金仓</strong> 中是否兼容？

我们做了专项测试。

结果显示，<strong>金仓 KES</strong> 对 <strong>JDBC Blob</strong> 标准接口的兼容度非常高。

`setBlob`、`getBlob`、`getBinaryStream`、`setBinaryStream`、`getBytes`、`setBytes` 等核心方法行为与 <strong>MySQL</strong> 完全一致。

<strong>SpringBoot + Mybatis</strong> 项目迁移时，<strong>Blob</strong> 大字段不需要额外适配工作。

原有业务代码可直接复用。

这对于文件存储、图片、大文本等依赖 <strong>Blob</strong> 的业务系统来说，简直是福音。

大幅降低了信创改造的开发量和回归测试成本。

## 关键时刻：从“渡劫”到“真香”

迁移进行到第三天，凌晨。

数据量大约 20GB。

如果用 `mysqldump`，时间会较长。

而且中间不能停，一旦出错，前功尽弃。

我们启动了 <strong>KDTS</strong>。

配置好数据源后，点击“开始迁移”。

进度条开始缓慢但稳定地前进。

我泡了杯咖啡，坐在旁边盯着监控界面。

<strong>KDTS</strong> 的监控界面非常清晰。

可以看到当前迁移的对象、速度、已处理行数、错误数。

中途，系统提示有一个表迁移失败。

日志显示，是因为某个字段的长度定义不一致。

<strong>KDTS</strong> 自动记录了错误位置，并提供了修复建议。

我们按照建议，在目标库调整了字段长度，然后使用 <strong>KDTS</strong> 的“断点续传”功能。

从失败点继续迁移，而不是从头再来。

这节省了大量时间。

两个小时后，迁移完成。

<strong>KDTS</strong> 生成了详细的迁移报告。

包括：

- 迁移对象总数
- 成功对象数
- 失败对象数
- 耗时统计
- 数据校验结果

我们随机抽取了 10 张表，对比源库和目标库的数据行数、哈希值。

结果完全一致。

那一刻，我长舒了一口气。

朋友发来消息：“真香，早说。”

我也想说：早说。

## 替代完成后的真实感受和数据

迁移完成后，我们进行了应用迁移和测试。

<strong>应用程序迁移</strong> 主要包括接口驱动程序和连接方法的迁移。

对于 <strong>MySQL</strong> API 方式或嵌入式 SQL 方式的应用程序，迁移工作量相对较少。

我们主要检查了数据库对象迁移是否完成。

完成后，才开始迁移应用程序。

因为应用程序中，可能会访问和操作前面迁移的数据库对象。

测试与调试迁移后系统，是保证迁移后应用系统正确性和可用性的关键步骤。

我们进行了全链路测试。

从前端页面到后端接口，再到数据库查询。

结果令人满意。

<strong>性能方面</strong>：

在特定测试环境下，<strong>KingbaseES</strong> 的响应时间与 <strong>MySQL</strong> 基本持平。

<strong>稳定性方面</strong>：

<strong>KingbaseES</strong> 的高可用架构（如 <strong>KES RAC</strong>、主备架构）为我们提供了坚实保障。

在测试中，我们模拟了主库故障。

系统在秒级内自动切换到备库，业务无感知。

<strong>数据一致性</strong>：

通过 <strong>KFS</strong>（Kingbase FlySync）进行数据校验，确保源库和目标库数据完全一致。

<strong>KFS</strong> 是异构数据同步软件，支持实时同步、断点续传、校验修复。

它与 <strong>KingbaseES</strong> 互补，不承载业务数据存储与查询。

## 如果再做一次，我会怎么做 differently

如果再做一次迁移，我会做以下改进：

1. <strong>更早引入评估工具</strong>

在迁移评估阶段，就使用迁移工具进行全面扫描。

不要等到迁移中途才发现语法问题。

提前识别改造点，制定详细的迁移计划。

2. <strong>更充分的性能测试</strong>

在迁移前，进行充分的性能基准测试。

包括简单查询、复杂查询、高并发场景。

确保 <strong>KingbaseES</strong> 能满足业务需求。

3. <strong>更细致的数据校验</strong>

在迁移后，进行更细致的数据校验。

不仅校验行数，还要校验数据内容。

使用 <strong>KFS</strong> 进行增量同步和数据校验，确保数据一致性。

4. <strong>更完善的回滚预案</strong>

虽然迁移顺利，但必须准备回滚预案。

包括：

- 回滚脚本
- 回滚步骤
- 回滚时间评估

一旦迁移失败，能迅速回滚到 <strong>MySQL</strong>，减少业务影响。

## 给同行的一句话

数据库迁移，不是简单的数据搬运。

它是一次系统性的工程。

选对工具，做好评估，充分测试，谨慎实施。

<strong>金仓</strong> 的 <strong>KDTS</strong> 是迁移路上的好帮手。

在大多数标准场景下，<strong>KingbaseES</strong> 对 <strong>MySQL</strong> 的兼容度较高。

别怕迁移，别怕改变。

拥抱变化，才能拥抱未来。

如果你是一名 <strong>MySQL</strong> DBA，手里握着一堆 <strong>MHA</strong> 主从和 <strong>XtraBackup</strong> 脚本，正发愁信创替代怎么平滑落地。

这篇文章建议你直接收藏。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
