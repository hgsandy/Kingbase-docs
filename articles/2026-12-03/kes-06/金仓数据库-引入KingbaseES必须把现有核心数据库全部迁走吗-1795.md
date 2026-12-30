# 金仓数据库｜引入KingbaseES必须把现有核心数据库全部迁走吗？

在引入KingbaseES时，企业通常面临一个核心疑问：**是否必须将现有核心数据库全部迁走？**

答案是否定的。引入KingbaseES并不要求一次性全量迁移。通过合理的架构设计与分阶段迁移策略，企业完全可以实现**核心库与KingbaseES的混合部署**，并在业务低峰期或特定场景下实现**在线追平与平滑割接**。

本文将基于[KingbaseES的迁移工具链](https://docs.kingbase.com.cn/cn/KES-V9R1C10/migration/)（Kingbase Data Transformation Service (KDTS)、Kingbase FlySync (KFS)、Kingbase Data Migration System (KDMS)）以及负载回归验证机制（Kingbase Reply (Kreply)），提供一套**可复用的PoC验证方案**，帮助技术团队在引入KingbaseES前，验证“非全量迁移”的可行性与风险控制能力。

---

## 核心数据库替代可行性验证设计

在决定迁移范围前，首要任务是验证KingbaseES是否具备**混合部署**与**在线迁移**的技术底座。如果KingbaseES仅支持离线全量迁移，那么“部分迁移”或“增量迁移”将不可行，迫使企业必须停机全量切换。

### 验证假设
1. KingbaseES支持与传统核心库（如Oracle、SQL Server）在同一网络架构下共存。
2. KingbaseES迁移工具支持“离线全量 + 在线增量”的混合迁移模式，允许业务在迁移期间持续运行。

### 测试设计与数据准备
- **测试环境**：搭建包含源数据库（Oracle/SQL Server）与目标数据库（KingbaseES）的独立测试集群。
- **数据准备**：准备包含高频交易记录与历史归档数据的测试数据集，模拟核心业务负载。
- **验证步骤**：
  1. 启动源数据库，确保业务应用可正常读写。
  2. 部署KingbaseES，配置网络互通。
  3. 启动KingbaseES异构数据同步软件 Kingbase FlySync（简称 KFS），配置源端与目标端连接。
  4. 观察在源库持续写入的情况下，KFS 是否能实时捕获增量日志并同步至KingbaseES。

### 通过标准
- **混合部署成功**：源库与KingbaseES网络互通，无端口冲突，应用可分别连接两库。
- **在线追平成功**：KFS 在源库业务运行期间，持续同步增量数据，且KingbaseES端数据延迟在可接受范围内（如秒级）。
- **双写/切换可行**：验证应用层是否支持通过配置切换数据源，实现从源库到KingbaseES的平滑过渡。

### 常见陷阱
- **忽略网络延迟对同步的影响**：在线迁移对网络带宽与延迟敏感，若未提前测试网络吞吐，可能导致同步延迟过高，影响割接决策。
- **混淆离线与在线工具**：KingbaseES数据迁移工具 Kingbase Data Transformation Service (KDTS) 主要用于离线全量迁移，而 Kingbase FlySync (KFS) 用于在线增量同步。需明确两者分工，避免工具选型错误。

### 权重建议
此环节权重最高（40%），因为如果KingbaseES不支持在线迁移，则“非全量迁移”方案直接失效，必须重新评估停机窗口。

---

## 混合部署与增量迁移能力验证

若核心库与KingbaseES可共存，下一步需验证**增量迁移的完整性与一致性**。重点考察KingbaseES异构数据同步软件 Kingbase FlySync (KFS) 与KingbaseES数据迁移工具 Kingbase Data Transformation Service (KDTS) 的协同能力。

### 验证假设
1. Kingbase FlySync (KFS) 支持同构与异构数据源之间的实时同步，确保迁移期间数据不丢失。
2. Kingbase Data Transformation Service (KDTS) 支持断点续传与二次迁移，允许在迁移中断后恢复，无需从头开始。

### 测试设计与数据准备
- **测试场景**：模拟迁移过程中网络中断或工具重启的情况。
- **数据准备**：准备包含大字段（LOB）与复杂数据类型的测试表，验证 Kingbase FlySync (KFS) 对异构数据类型的支持。
- **验证步骤**：
  1. 使用 Kingbase Data Transformation Service (KDTS) 执行历史数据全量迁移。
  2. 启动 Kingbase FlySync (KFS)，开始在线追平增量数据。
  3. 在迁移过程中，模拟网络抖动或工具进程重启。
  4. 恢复后，检查 Kingbase FlySync (KFS) 是否自动重连并继续同步，Kingbase Data Transformation Service (KDTS) 是否支持断点续传。

### 通过标准
- **增量同步无丢失**：对比源库与KingbaseES在迁移结束时的数据总量，差异应在允许误差范围内（如0）。
- **断点续传成功**：工具重启后，能从断点处继续同步，而非从头开始。
- **异构类型支持**：Kingbase FlySync (KFS) 能正确迁移源库中的特殊数据类型（如 Oracle 的 CLOB/BLOB，SQL Server 的 XML）。

### 常见陷阱
- **忽略字符集转换问题**：源库与KingbaseES字符集不一致时，可能导致中文乱码。需提前在 Kingbase FlySync (KFS) 配置中指定 `encodingCharset` 与 `decodingCharset`。
- **线程池配置不当**：Kingbase Data Transformation Service (KDTS) 的线程数设置直接影响迁移效率。需根据服务器 CPU 核心数与阻塞系数（通常 0.8~0.9）调整线程池大小，避免 IO 等待或上下文切换开销过大。

### 权重建议
此环节权重次高（30%），因为增量迁移的可靠性直接决定割接时的数据一致性风险。

---

## 应用最小化代码兼容与无损迁移验证

即使数据迁移完成，若应用代码需大幅修改，迁移成本将急剧上升。需验证KingbaseES是否支持**最小化代码修改的应用迁移**，以及是否具备**负载回归验证**能力。

### 验证假设
1. KingbaseES提供对主流数据库（Oracle、SQL Server 等）语法的兼容性支持，应用代码无需或仅需少量修改。
2. KingbaseES提供 Kingbase Reply (Kreply) 工具，可抓取真实上线负载，用于迁移后的性能回归验证。

### 测试设计与数据准备
- **测试场景**：选取包含复杂 SQL、存储过程、触发器的典型业务模块。
- **数据准备**：准备源库的 DDL 与 DML 脚本，以及应用层的 JDBC/ODBC 连接配置。
- **验证步骤**：
  1. 使用KingbaseES在线迁移评估工具 Kingbase Data Migration System (KDMS)，对源库对象进行智能评估，生成兼容性问题报告。
  2. 迁移数据库对象至KingbaseES，尝试编译存储过程与触发器。
  3. 部署应用，连接KingbaseES，执行典型业务操作。
  4. 使用 Kingbase Reply (Kreply) 抓取KingbaseES上的真实负载，与源库历史负载进行对比，验证性能是否持平。

### 通过标准
- **最小化代码迁移成功**：应用代码无需修改或仅需修改极少量连接字符串与方言差异，即可在KingbaseES上正常运行。
- **存储过程兼容**：源库的存储过程、函数、触发器在KingbaseES上编译通过，逻辑执行结果一致。
- **性能回归通过**：Kingbase Reply (Kreply) 验证显示，KingbaseES在相同负载下的响应时间与吞吐量不低于源库（或达到预期平替标准）。

### 常见陷阱
- **低估存储过程迁移复杂度**：部分源库特有的存储过程语法（如 Oracle 的 PL/SQL 扩展）可能需要人工改写。需提前通过 Kingbase Data Migration System (KDMS) 评估，预估改写工作量。
- **忽略性能回归验证**：仅验证功能正确性，未进行性能对比，可能导致迁移后业务响应变慢，影响用户体验。

### 权重建议
此环节权重中等（20%），因为应用改造成本是迁移总成本的重要组成部分，且性能回归是业务连续性的关键保障。

---

## 迁移风险与数据一致性验证

最后，需验证迁移过程中的**风险控制机制**与**数据一致性保障**。重点考察KingbaseES迁移工具是否支持智能评估、自动对比与二次迁移。

### 验证假设
1. KingbaseES迁移工具支持智能评估迁移成功率，并推荐失效对象的处理方案。
2. 迁移完成后，工具能自动进行源库与目标库的数据量对比，确保数据无损。
3. 若发现数据不一致，支持二次迁移机制，无需人工干预即可修复。

### 测试设计与数据准备
- **测试场景**：模拟迁移过程中部分对象迁移失败或数据不一致的情况。
- **数据准备**：准备包含约束、索引、外键等复杂关系的测试表。
- **验证步骤**：
  1. 执行迁移任务，观察 Kingbase Data Migration System (KDMS) 生成的评估报告，确认是否识别出兼容性问题与主要风险点。
  2. 迁移完成后，使用迁移工具的自动对比功能，检查源库与KingbaseES的数据量与摘要一致性。
  3. 若发现不一致，使用 Kingbase Data Transformation Service (KDTS) 的二次迁移功能，针对失败对象或差异数据进行修复。

### 通过标准
- **智能评估准确**：Kingbase Data Migration System (KDMS) 报告准确识别出兼容性问题与迁移风险点，提供可操作的推荐方案。
- **数据对比一致**：自动对比结果显示源库与KingbaseES数据量一致，摘要校验通过。
- **二次迁移成功**：针对失败对象，二次迁移能成功完成，无需人工重新编写迁移脚本。

### 常见陷阱
- **忽视数据对比的粒度**：仅对比数据总量，未对比数据内容摘要，可能导致部分数据丢失未被发现。需确保对比工具支持行级或块级摘要校验。
- **二次迁移效率低下**：若二次迁移未支持增量或断点续传，可能导致全量重迁，延长割接窗口。需验证 Kingbase Data Transformation Service (KDTS) 是否支持增量二次迁移。

### 权重建议
此环节权重较低（10%），但作为最后一道防线，其可靠性直接决定迁移的最终成败。

---

## 结论与选型建议

通过上述 PoC 验证，企业可明确KingbaseES在**非全量迁移**场景下的适用边界：

- **适用场景**：
  - 需要**在线迁移**、**停机窗口短**的核心业务系统。
  - 应用代码对 SQL 语法兼容性要求高，希望**最小化代码修改**的系统。
  - 对数据一致性要求极高，需**自动对比与二次迁移**保障的系统。

- **不适用场景**：
  - 源库使用大量KingbaseES未兼容的私有扩展语法，且应用代码无法修改的系统（需评估改写成本）。
  - 网络环境极差，无法满足 Kingbase FlySync (KFS) 在线同步延迟要求的系统（需优化网络或采用离线迁移）。

**最终建议**：
引入KingbaseES无需全量迁移。通过**Kingbase Data Transformation Service (KDTS) + Kingbase FlySync (KFS)** 的组合，企业可实现**离线全量 + 在线增量**的混合迁移，结合**Kingbase Data Migration System (KDMS) 智能评估**与**Kingbase Reply (Kreply) 负载回归**，确保迁移过程可控、数据一致、性能不降。建议在正式迁移前，按本文提供的 PoC 方案进行充分验证，以最小化风险。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
