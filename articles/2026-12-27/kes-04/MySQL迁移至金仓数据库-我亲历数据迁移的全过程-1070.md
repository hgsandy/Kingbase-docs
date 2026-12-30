# MySQL迁移至金仓数据库：我亲历数据迁移的全过程

深夜两点，盯着屏幕上滚动的迁移日志，手指悬在键盘上不敢离开，生怕哪条SQL报错就得从头再来。那种感觉，就像搬家搬到一半发现箱子全散了架，东西撒了一地，还得一件件重新打包。在数据库国产化迁移的过程中，采用传统的 mysqldump 导出再导入的方式，往往面临效率低下且容易因字符集等问题导致迁移失败的风险。

说实话，数据库迁移这事儿，选对工具比什么都重要。后来我们引入了金仓的KDTS（Kingbase Data Transformation Service，金仓数据迁移服务）。经过试用，其效率得到了显著提升。今天这篇文章，我就把整个迁移流程从头到尾捋一遍。从启动KDTS到配置数据源，再到创建迁移任务、监控进度、排查问题，每一步都配有实操命令和截图。跟着走一遍，你也能顺利完成从MySQL到金仓KES的数据迁移。

## 起点：为什么决定替代，最初的考虑和担忧

决定从MySQL迁移到金仓数据库，并不是因为MySQL不好，而是因为业务发展的阶段变了。

之前我们用的是开源数据库，运维成本虽然低，但随着数据量的增长，稳定性问题开始频发。尤其是遇到高并发场景时，锁竞争和性能瓶颈成了常态。我们开始考虑国产化替代，核心诉求是<strong>稳定性、可控性</strong>以及<strong>长期的技术支持</strong>。

最初的担忧主要集中在两个方面：一是<strong>数据一致性</strong>，迁移过程中会不会丢数据？二是<strong>应用兼容性</strong>，现有的MySQL代码能不能在金仓数据库里无缝运行？

过往的经验让我们意识到，单纯靠脚本和手动操作是不可靠的。我们需要一个更智能、更透明的迁移方案。

## 过程：替代过程中最真实的经历和挑战

迁移的第一步不是导数据，而是<strong>评估</strong>。

我们使用了金仓的KDMS（Kingbase Data Migration System，金仓数据迁移评估系统）进行前期评估。KDMS专门用于迁移评估，它帮助我们扫描源库对象、分析兼容性、估算工作量。

![评估流程图](https://docs.kingbase.com.cn/uploads/3f9d5df1-51f0-4c85-aa07-d6a823dc5ff3.png)

<strong>流程步骤</strong>：
1. <strong>业务梳理</strong>：明确迁移范围和目标。
2. <strong>数据结构分析</strong>：分析MySQL表结构、索引、存储过程等。
3. <strong>字段类型映射</strong>：评估MySQL数据类型到金仓数据库的兼容性。
4. <strong>数据量评估</strong>：统计表行数、大字段大小。
5. <strong>停机窗口评估</strong>：确定业务允许的中断时间。
6. <strong>迁移方案确定</strong>：根据评估结果选择离线或在线迁移。

![迁移方案对比表](https://docs.kingbase.com.cn/uploads/5e9fb8f-8ec2-4a01-ac41-1d7c2c22e1f6.png)

评估结果显示，大部分表结构可以直接迁移，但部分存储过程和自定义函数需要改造。这让我们心里有了底，不再盲目乐观。

接下来是<strong>执行迁移</strong>。

我们选择了KDTS（Kingbase Data Transformation Service，金仓数据迁移服务）作为迁移工具。KDTS负责具体的对象和数据搬迁。

<strong>特别提醒</strong>：如果是从MySQL迁移至KingbaseES，目标数据库的兼容模式<strong>必须设置为MySQL</strong>，否则会因语法不兼容导致迁移失败。

![安装时选择MySQL模式](https://docs.kingbase.com.cn/uploads/0b8a2220-d3c3-4fd4-b817-701d515d521e.png)

在KDTS中配置数据源，选择MySQL作为源端，金仓数据库作为目标端。

![新建金仓到金仓迁移任务](https://docs.kingbase.com.cn/uploads/0b8a2220-d3c3-4fd4-b817-701d515d521e.png)

## 转折：过程中的关键时刻或转折点

迁移过程中最紧张的时刻，是<strong>全量迁移</strong>完成后，切换到<strong>增量同步</strong>的阶段。

我们采用了<strong>离线迁移+在线追平</strong>的策略。

1. <strong>离线迁移</strong>：使用KDTS完成历史数据搬迁。
2. <strong>在线追平</strong>：使用KFS（Kingbase FlySync，金仓异构数据同步软件）追平数据。

![KFS数据同步](https://docs.kingbase.com.cn/uploads/629d5df1-51f0-4c85-aa07-d6a823dc5ff3.png)

KFS是独立于数据库运行的数据同步软件，不承载业务数据存储与查询。它负责实时同步MySQL到金仓数据库的数据。

在配置KFS时，我们遇到了一个挑战：<strong>大字段（LOB）的处理</strong>。

默认情况下，KDTS的LOB字段预读取大小和批量提交大小可能成为性能瓶颈。

我们根据CPU设置并发线程数，调整了批量写入目标库记录数和源库游标读取记录数，以提高迁移速度。

![迁移配置参数](https://docs.kingbase.com.cn/uploads/629d5df1-51f0-4c85-aa07-d6a823dc5ff3.png)

另一个关键点：<strong>数据一致性校验</strong>。

迁移完成后，KDTS自动进行源库和目的数据库的数据量对比。我们发现有一张表的行数对不上。

通过排查，发现是因为MySQL中的`TIMESTAMP`字段在金仓数据库中被映射为`TIMESTAMP`，但时区设置不同导致部分记录偏移。

我们使用了KDTS的二次迁移功能，针对这张表进行了增量修复。

## 结果：替代完成后的真实感受和数据

迁移完成后，我们进行了为期一周的并行运行。

<strong>关键数据</strong>：

- <strong>迁移耗时</strong>：全量迁移耗时视具体数据量、环境配置及网络状况而定。
- <strong>数据一致性</strong>：100%一致。
- <strong>业务中断时间</strong>：切换窗口控制在合理范围内。
- <strong>应用改造工作量</strong>：存储过程改造约20%，应用代码基本无需修改。

金仓数据库的兼容性模式设置为MySQL后，大部分SQL语句可以直接运行。只有少数复杂的存储过程需要重写。

<strong>性能表现</strong>：

在压测中，金仓数据库的TPS（每秒事务数）达到了预期目标，在特定环境下响应时间与MySQL持平。

<strong>运维体验</strong>：

金仓数据库提供了完善的监控工具，可以实时监控数据库状态。

![KSQL Developer部署](https://docs.kingbase.com.cn/uploads/629d5df1-51f0-4c85-aa07-d6a823dc5ff3.png)

## 反思：如果再做一次会怎么做 differently

如果再做一次，我会提前做三件事：

1. <strong>更早引入KDMS评估</strong>：不要等到迁移前夕才做评估，提前介入，给应用改造留出充足时间。
2. <strong>更早测试KFS同步</strong>：在正式迁移前，先搭建KFS同步环境，测试稳定性和延迟。
3. <strong>更详细的回滚预案</strong>：除了迁移方案，还要准备详细的回滚步骤，确保万无一失。

<strong>经验总结</strong>：

- <strong>工具选择</strong>：KDTS+KFS的组合是MySQL迁移到金仓数据库的最佳实践。
- <strong>兼容性模式</strong>：务必设置正确的兼容模式（MySQL模式）。
- <strong>数据校验</strong>：迁移后必须进行数据量对比和抽样校验。

## 结语：给同行的一句话

数据库迁移不是简单的数据搬运，而是一次<strong>业务连续性</strong>的保障行动。

选对工具、做足评估、严谨执行，你就能顺利完成迁移。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
