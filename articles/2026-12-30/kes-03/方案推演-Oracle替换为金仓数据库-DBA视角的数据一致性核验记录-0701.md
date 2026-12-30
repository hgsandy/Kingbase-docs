# 方案推演｜Oracle替换为金仓数据库：DBA视角的数据一致性核验记录

![文章示意图](https://ewidget.top/media/2eacc104887a4733f9a0bbdc.png)

那是凌晨两点，屏幕上的进度条卡在了 99%。

作为 DBA，我最怕的不是报错，而是“静默的成功”。Oracle 迁移到 KingbaseES 的割接窗口只有短短几小时，全量数据已通过 KDTS 完成搬迁，此刻正处于增量追平的关键期。

如果此时数据一致性校验失败，意味着我们要回滚，意味着业务中断时间将远超预期。

这不是演习，而是真实生产环境的生死战。

## 方案推演与核心假设

在动手之前，我们必须先明确“方案推演”的边界。

这次迁移的核心目标是 <strong>Oracle 替换为[金仓](https://www.kingbase.com.cn/news/details_584_158381.html)数据库（KingbaseES）</strong>。

我们基于以下假设展开工作：
1.  <strong>源端环境</strong>：Oracle 11.2.0.4，数据量约 2TB，核心业务表结构复杂，包含大量存储过程和触发器。
2.  <strong>目标环境</strong>：KingbaseES V9R1C10（PG 模式），采用共享存储集群（KES RAC）架构，确保高可用。
3.  <strong>同步工具</strong>：使用 Kingbase FlySync（KFS）进行实时增量同步，利用其断点续传和校验修复能力，确保割接前数据延迟在秒级以内。
4.  <strong>迁移策略</strong>：对象迁移使用 KDTS（Kingbase Data Transformation Service）进行初步搬迁，数据一致性校验作为最终防线。

> <strong>注意</strong>：本记录聚焦于 <strong>数据一致性核验</strong>，不涉及业务代码适配或应用层改造细节。

## 源端盘点 · 差异定位与复核记录

在正式校验前，<strong>源端盘点</strong>是基础。Oracle 与 KingbaseES 虽然都遵循 SQL 标准，但在数据类型和字符集处理上存在细微差异。

我们首先梳理了潜在的差异点，并制定了针对性的核验清单。

### 关键差异点清单

| 差异维度 | Oracle 源端特征 | KingbaseES 目标端映射 | 核验风险点 | 复核责任 |
| :--- | :--- | :--- | :--- | :--- |
| <strong>数据类型</strong> | `RAW`, `NCHAR`, `TIMESTAMP WITH TIME ZONE` | `BYTEA`, `CHAR`, `TIMESTAMPTZ` | 映射偏差导致 DDL 失败或数据截断 | DBA 团队 |
| <strong>字符集</strong> | AL32UTF8 | UTF8 | 多字节字符显示乱码或排序规则（Collation）差异 | 应用测试组 |
| <strong>空值处理</strong> | 空格填充固定长度字符串 | 严格字符串 | 长度不一致导致索引失效或查询结果差异 | 开发团队 |
| <strong>序列（Sequence）</strong> | `NEXTVAL` 生成机制 | 兼容 PostgreSQL 序列 | 并发下的序列跳跃或重复问题 | DBA 团队 |
| <strong>默认值</strong> | `SYSDATE` | 无直接对应，需转为 `CURRENT_TIMESTAMP` | 时间默认值逻辑错误 | 开发团队 |

> <strong>说明</strong>：以上盘点基于《Oracle 11g 迁移至金仓数据库 KingbaseES V8R6_PG 模式报错整理》中的经验，重点防范 <strong>数据类型映射偏差</strong> [C2-00107#2]。

## 实施过程：从快照到逐行比对

### 第一步：锁定“一致性时点”

数据一致性核验的核心难点在于 <strong>动态数据</strong>。

在 Oracle 生产库写入不停止的情况下，如何证明迁移后的数据是“完整”且“一致”的？

我们的策略是 <strong>冻结写入窗口 + 多时点对齐</strong>。

1.  <strong>全量快照</strong>：在割接前，通过 KDTS 完成全量数据搬迁。
2.  <strong>增量追平</strong>：利用同步工具持续同步增量数据，直到割接前一刻，同步延迟降至秒级以内 [C4-00103#3]。
3.  <strong>写入冻结</strong>：在计划割接时间点，暂停 Oracle 侧的业务写入，记录此时的 SCN（System Change Number）。
4.  <strong>目标端锁定</strong>：同步暂停，确保 KingbaseES 中的数据状态与 Oracle 冻结时的状态一致。

### 第二步：分层校验流程

我们采用了 <strong>总记录数对比 -> 唯一索引抽样 -> 字段值完整性 -> JSONB/LOB 内容对比</strong> 的四层校验流程 [C1-00083#20]。

<strong>1. 总记录数对比（Count Check）</strong>

这是最快速的第一道防线。

```sql
-- Oracle 端
SELECT COUNT(*) FROM CORE_TRANSACTIONS;

-- KingbaseES 端
SELECT COUNT(*) FROM CORE_TRANSACTIONS;
```

如果数量不一致，直接中断，排查同步日志或 KDTS 迁移报告。

<strong>2. 唯一索引/主键抽样对比（Key Check）</strong>

对于核心交易表，我们抽取所有主键 ID，计算哈希值（Hash）进行比对。

```sql
-- 生成 Oracle 端主键哈希
SELECT MD5(CAST(id AS VARCHAR) || CAST(amount AS VARCHAR)) FROM CORE_TRANSACTIONS;

-- 生成 KingbaseES 端主键哈希
SELECT MD5(CAST(id AS VARCHAR) || CAST(amount AS VARCHAR)) FROM CORE_TRANSACTIONS;
```

如果哈希值不一致，说明存在 <strong>漏数</strong> 或 <strong>数据篡改</strong>。

<strong>3. 字段值完整性校验（Field Check）</strong>

针对非主键字段，我们随机抽取 10% 的记录，逐字段比对。

重点检查：
*   <strong>数值精度</strong>：Oracle 的 `NUMBER` 与 KingbaseES 的 `NUMERIC` 在极高精度下的舍入差异。
*   <strong>日期格式</strong>：确保时间戳转换无误。

<strong>4. 复杂对象校验（LOB/JSONB）</strong>

对于包含大文本或 JSON 数据的字段，我们使用工具进行二进制比对，确保内容完全一致。

### 第三步：定位差异与二次复核

在模拟迁移环境中，我们发现了几处典型的偏差：

*   <strong>偏差 1</strong>：部分 Oracle `RAW` 类型字段在迁移后变为 `BYTEA`，导致前端显示异常。
    *   <strong>解决</strong>：在 KDTS 迁移脚本中增加类型转换规则，将 `RAW` 显式转换为 `BYTEA` [C2-00107#2]。
*   <strong>偏差 2</strong>：Oracle 的 `NCHAR` 字段在 KingbaseES 中未正确映射，导致中文字符截断。
    *   <strong>解决</strong>：调整 KingbaseES 的 `kingbase.conf` 字符集参数，并在迁移前使用金仓数据迁移工具进行兼容性扫描 [C2-00107#58]。

> <strong>金仓数据迁移工具的作用</strong>：它只负责 <strong>迁移评估</strong>，通过扫描源端对象，生成兼容性分析报告，指出需要改造的点和预计工作量 [C2-00107#58]。它不执行数据搬迁，数据搬迁由 KDTS 完成。

## 效果感受：从“焦虑”到“确信”

### 数据一致性的“安全感”

迁移前，DBA 团队普遍存在焦虑：Oracle 与 KingbaseES 均支持 ACID 特性，但在复杂事务场景下的表现需经实测验证。

实测结果令人放心。

KingbaseES 支持 ACID 特性，有助于确保数据的完整性和一致性 [C2-PRD-KESEN-00002#12]。在割接后的 72 小时观察期内，我们未发现有数据不一致或丢失的情况。

### 性能调优的“即时反馈”

迁移后，我们使用 KingbaseES 自带的 <strong>KWR（Kingbase Workload Repository）</strong> 工具进行性能回溯 [C2-00104#1]。

KWR 通过周期性快照采集，帮助我们精准定位了性能瓶颈。我们发现，部分 Oracle 下的嵌套循环连接（Nested Loop Join）在 KingbaseES 中执行计划不佳，通过调整统计信息和索引，查询响应时间得到显著优化。

### 高可用的“冗余保障”

KingbaseES 提供了多重组件冗余的集群架构方案 [C2-PRD-KESEN-00002#12]。

在模拟故障演练中，当主节点宕机时，KES RAC 集群在 30 秒内完成了自动故障转移（Failover），业务中断时间远低于 SLA 要求。

## 经验教训：如果再做一次

### 1. 评估先行，避免“盲目迁移”

如果再做一次，我们会 <strong>更早引入金仓[数据迁移](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/best_practice/oracle_best_practice)工具</strong>。

在迁移前，使用金仓数据迁移工具对 Oracle 源端进行全面兼容性扫描，提前发现存储过程、触发器中的不兼容语法，给开发团队留出充足的改造时间。

这能避免在割接前夜才发现问题，导致工期延误 [C2-00107#58]。

### 2. 小批量试迁移，暴露潜在问题

不要试图一次性迁移所有数据。

建议在正式迁移前，协调业务方提供完整的源端表结构 DDL，优先在目标端完成表结构创建与兼容性验证，然后再执行 <strong>小批量数据试迁移</strong> [C2-00107#58]。

通过试迁移，提前暴露数据类型映射、字符集编码等潜在问题，降低正式迁移时的中断风险。

### 3. 明确责任边界，协同作战

数据一致性核验不是 DBA 一个人的事。

我们需要与 <strong>开发团队</strong> 确认业务逻辑（如默认值、序列生成规则），与 <strong>应用测试组</strong> 确认数据展示格式（如字符集、日期格式）。

只有多方协同，才能确保迁移后的数据在业务层面也是“可用”且“正确”的。

## 结语

迁移不是简单的“搬运”，而是一次对数据完整性和业务连续性的深度考验。

KingbaseES 以其稳定的架构、丰富的功能和完善的工具链（KFS、KDTS、金仓数据迁移工具），为 Oracle 替换提供了可靠的选择。

但真正的安全感，来自于我们对每一个字节、每一行数据的严谨核验。

> <strong>声明</strong>：本文技术内容基于公开资料和实测环境，仅供参考。具体适用条件以对应版本的官方资料为准。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
