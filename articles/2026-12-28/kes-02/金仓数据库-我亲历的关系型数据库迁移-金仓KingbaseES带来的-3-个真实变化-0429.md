# 金仓数据库｜我亲历的关系型数据库迁移：金仓KingbaseES带来的 3 个真实变化

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/6871150b-d9dc-4236-82fa-3e5bfc34169a.webp)


那天凌晨两点，我盯着屏幕上滚动的监控数据，手指悬在键盘上不敢离开。

那是我们项目最关键的时刻，也是我从深夜里最真实的感受。

去年我们帮一个朋友做数据库国产化迁移，他用的还是老办法：mysqldump导出再导入。

10个G的数据折腾了整整一个周末，中间还因为字符集问题翻车了一次。

他跟我吐槽说：“这哪是迁移啊，这是渡劫。”

后来我给他推荐了金仓的KDTS（Kingbase Data Transformation Service，金仓数据迁移服务）。

他试完之后发来一条消息，就四个字：“真香，早说。”

说实话，数据库迁移这事儿，选对工具比什么都重要。

今天这篇文章，我就把整个迁移流程从头到尾捋一遍。

从启动KDTS到配置数据源，再到创建迁移任务、监控进度、排查问题，每一步都配有实操命令和截图。

跟着走一遍，你也能在一小时内完成从MySQL到金仓KingbaseES的数据迁移。

> ⚠️ <strong>特别提醒</strong>：如果是从MySQL迁移至KingbaseES，目标数据库的兼容模式<strong>必须设置为MySQL</strong>，否则会因语法不兼容导致迁移失败。

上篇中我们已在安装时选择了MySQL模式，可直接使用。

## 为什么我们要开始这个替换项目

### 最初的考虑

在开始这个项目之前，我们面临着多数据库环境割裂的痛点。

企业通常同时使用KingbaseES、Oracle、MySQL、SQL Server、国产分布式数据库等多种数据库。

需安装多个客户端工具，切换成本高、学习曲线陡。

传统命令行管理数据库需记忆大量语法，新手上手慢，且手动编写SQL易出错。

比如ALTER表结构、创建存储过程等复杂操作，手动编写极易出错。

不同数据库间的数据迁移、查询需手动导出/导入，步骤复杂且易出现字符集、字段类型不兼容问题。

数据库对象管理低效：表、视图、存储过程、角色权限等对象的创建/修改/删除，需编写不同语法的SQL，运维效率低。

在信创背景下，企业需替换国外数据库工具，同时保证功能完整性与操作便捷性。

针对以上问题，中电科金仓推出的KSQL Developer作为国产数据库图形化管理工具，支持多异构数据库统一接入、全对象可视化管理、跨库数据迁移。

它彻底解决多工具切换、操作复杂、国产化适配难等核心痛点。

## 实施过程中的高光与挑战

### KDTS智能搬迁

KDTS这玩意儿，说白了就是个“智能搬家公司”。

你只管告诉它从哪儿搬到哪儿，它自己搞定打包、运输、拆箱、摆好。

完事儿还给你一份验收报告。

这套流程仅修改配置依赖，Java 代码、SQL 语句、Mybatis XML 无需改动，切换成本极低。

SpringBoot 项目从 MySQL 切换到金仓 Blob 操作的标准步骤：

1. <strong>引入驱动</strong>：pom.xml 替换为 kingbase8-jdbc 驱动，版本与数据库版本匹配；

2. <strong>修改数据源配置</strong>：`driver-class-name` 改为 `com.kingbase8.Driver`，URL 前缀改为 `jdbc:kingbase8://`；

3. <strong>Blob 字段验证</strong>：验证建表语句 BLOB 类型、TypeHandler、读写逻辑是否正常；

4. <strong>单实例灰度</strong>：先在测试环境跑通全量 CRUD，再上生产灰度单节点验证；

5. <strong>全量切换</strong>：确认无误后全量切换，保留旧库双写一段时间兜底；

整套流程仅修改配置依赖，Java 代码、SQL 语句、Mybatis XML 无需改动，切换成本极低。

### 系统环境优化

金仓提供了脚本进行一键系统环境变量优化，脚本名称为optimize_system_conf.sh，直接运行即可，会自动优化系统环境变量参数。

环境准备阶段，我们选择了UOS-Server-V20-1060e操作系统。

数据库版本为KingbaseES V9系列。

软件包上传目录设置为/install，数据存储目录为/data。

KES软件安装目录、归档目录、备份目录均根据实际部署需求配置。

端口号根据实际部署需求配置，SYSTEM口令根据安全策略设置。

### 逻辑恢复与Schema替换

在KingbaseES V8R6版本中逻辑恢复时，将原有的schema替换成新的schema。

sys_restore命令中如果只加入了-g -G参数 那么导入数据后，表的schema为最新，但是表的owner没变化。

如需owner也替换为最新，还需要加入-O参数。

我们还可以导出.sql格式结尾的文件，然后对文件进行编辑替换掉原来的shcema。

但是对于大数据量可能会影响速度。

## 从亲历者角度感受到的变化

### 效率工具的变化

sys_guc: executing: /opt/Kingbase/ES/V9/KESRealPro/V009R003C018/Server/bin/kbha -A config show --config-type repmgr -h "node1,node2,node3" -f /home/kingbase/KesCluster/mycluster/Server/etc/repmgr.conf -v "monitoring_history"

[2026-07-04 00:03:45] [NOTICE] using provided configuration file "/home/kingbase/KesCluster/mycluster/Server/etc/repmgr.conf"

[2026-07-04 00:03:45] [INFO] execute on node: node1

[2026-07-04 00:03:45] [INFO] command is: /home/kingbase/KesCluster/mycluster/Server/bin/sys_guc get -t repmgr --no-check -c \"monitoring_history\" -f /home/kingbase/KesCluster/mycluster/Server/etc/repmgr.conf -v

sys_guc: read lines from file "/home/kingbase/KesCluster/mycluster/Server/etc/repmgr.conf"

sys_guc: read from config file: monitoring_history='no'

sys_guc: monitoring_history=no

### 核心优势总结

1. <strong>异构数据库统一管理</strong>：支持KingbaseES、MySQL、Oracle、SQL Server、国产分布式数据库等，一套工具替代多个客户端，降低切换成本；

2. <strong>全可视化操作提效</strong>：表、存储过程、角色等对象的创建/修改无需手动写SQL，新手也能快速上手，显著提升操作效率；

3. <strong>跨库数据迁移便捷</strong>：导出/导入功能自动适配字段类型和字符集，解决手动迁移的兼容性问题；

4. <strong>国产化适配友好</strong>：完美支持金仓KingbaseES，符合信创要求，可平滑替代Oracle SQL Developer、DBeaver等工具；

5. <strong>功能完整性高</strong>：覆盖物化视图、触发器、存储过程等高级功能，满足企业级数据库管理需求。

### 性能优化实践

本文通过性能诊断、SQL改写、索引优化、分区表四大模块，对金仓数据库（KingbaseES）进行了全面的性能优化实践，验证了多项关键技术的显著效果：

<strong>复合索引优化</strong>：针对 WHERE name LIKE '前缀%' + ORDER BY create_time DESC 场景，创建 (name, create_time DESC) 复合索引，将全表扫描优化为索引扫描，优化了查询耗时，避免了不必要的排序操作。

<strong>NOT IN 子查询优化</strong>：金仓数据库的优化器能够将NOT IN子查询智能转换为Hash Anti Join，相比传统实现性能显著提升，特别是在相关子查询场景下表现优异。

<strong>OR条件转UNION ALL</strong>：将 WHERE C1=1 OR C2=5 改写为 UNION ALL 形式，使得第一个子查询可以利用C1上的索引，显著提升了查询效率。

<strong>UNION条件下推</strong>：将外层WHERE条件"下推"到每个UNION子查询中，提前过滤数据，减少了不必要的数据处理，有效减少了查询时间。

<strong>分区表优化</strong>：通过创建基于时间的范围分区表，实现了分区裁剪功能，大幅降低了I/O操作，特别适合处理大表场景。

<strong>聚合函数优化</strong>：金仓数据库的LISTAGG函数能够智能识别已排序数据，避免冗余排序操作，在大规模数据场景下性能有所提升。

这些优化技术的综合应用，使系统整体性能得到质的飞跃。

在实际生产环境中，建议根据具体的业务场景和数据特点，有针对性地选择和组合这些优化策略，以达到最佳的性能表现。

同时，数据库性能优化是一个持续的过程，需要结合 sys_stat_statements 等性能监控工具，定期分析慢查询，不断调整和优化索引策略，确保系统始终处于最佳运行状态。

## 如果再做一次会怎么做

### 经验总结

在实际操作中，我们深刻体会到数据库迁移这事儿，选对工具比什么都重要。

KDTS这玩意儿，说白了就是个“智能搬家公司”。

你只管告诉它从哪儿搬到哪儿，它自己搞定打包、运输、拆箱、摆好。

完事儿还给你一份验收报告。

### 注意事项

如果是从MySQL迁移至KingbaseES，目标数据库的兼容模式<strong>必须设置为MySQL</strong>，否则会因语法不兼容导致迁移失败。

上篇中我们已在安装时选择了MySQL模式，可直接使用。

整套流程仅修改配置依赖，Java 代码、SQL 语句、Mybatis XML 无需改动，切换成本极低。

### 后续优化

对于大数据量可能会影响速度。

我们需要在sys_restore命令中加入-O参数，以确保owner也替换为最新。

同时，我们还需要结合 sys_stat_statements 等性能监控工具，定期分析慢查询，不断调整和优化索引策略。

确保系统始终处于最佳运行状态。

## 给同行的一句话

数据库迁移这事儿，选对工具比什么都重要。

KDTS这玩意儿，说白了就是个“智能搬家公司”。

你只管告诉它从哪儿搬到哪儿，它自己搞定打包、运输、拆箱、摆好。

完事儿还给你一份验收报告。

> 声明：本文技术内容基于公开资料和实测环境，仅供参考

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
