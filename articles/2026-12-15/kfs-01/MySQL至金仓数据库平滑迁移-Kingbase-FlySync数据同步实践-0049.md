# MySQL至金仓数据库平滑迁移：Kingbase FlySync数据同步实践

<strong>单案例</strong>。本文复盘某金融机构将核心交易系统从MySQL迁移至金仓数据库（KingbaseES V9）的实践过程。该项目旨在解决业务连续性要求极高与异构数据量庞大的双重挑战。通过引入电科金仓异构数据同步软件Kingbase FlySync（简称KFS）与Kingbase Data Transformation Service（KDTS），我们构建了一套“全量搬迁+增量追平”的平滑迁移架构。

## 项目背景

该金融机构拥有超过10TB的历史交易数据，业务峰值并发高，对停机窗口极其敏感。传统停机迁移方案无法满足其“业务零中断”的核心诉求。架构师团队需要一种既能处理海量数据搬迁，又能实现秒级切换的解决方案。

## 核心挑战

<strong>1. 海量数据搬迁的性能瓶颈</strong>
TB级数据在异构数据库间传输，受限于网络带宽与IO性能，传统全量迁移耗时过长，极易超出窗口期。
<strong>2. 异构对象兼容性风险</strong>
MySQL与KingbaseES在字符集、数据类型及SQL语法上存在差异，直接迁移易引发业务逻辑错误。
<strong>3. 停机窗口极短</strong>
生产环境不允许长时间停服，要求在分钟级甚至秒级完成数据切换与业务割接。

## 解决方案

我们采用<strong>“KDTS全量搬迁 + KFS增量同步”</strong>的双阶段策略。

1.  <strong>全量搬迁</strong>：利用<strong>Kingbase Data Transformation Service（KDTS）</strong>进行初始数据迁移。KDTS支持多线程异步处理，通过读写分离线程池机制，实现数据与元数据的并行传输。
2.  <strong>增量同步</strong>：利用<strong>电科金仓异构数据同步软件Kingbase FlySync（简称KFS）</strong>解析MySQL的Redo日志，将增量数据实时同步至目标端，直至两端数据一致。
3.  <strong>平滑切换</strong>：在数据追平后，进行短暂停服，完成最终一致性校验与业务切换。

## 实施细节

### 阶段一：KDTS全量搬迁

针对10TB数据量，我们配置KDTS进行多线程全量迁移。

*   <strong>性能优化</strong>：开启读写分离线程池，将数据读写与元数据操作分离。采用双向队列，按记录数和大小对表进行排序，实现“快慢车道”分离。
*   <strong>容错机制</strong>：启用自动重试机制，应对网络闪断或源端抖动。
*   <strong>效率表现</strong>：在理想网络环境下，<strong>迁移效率最高可达200G/小时</strong>。实际项目中，10TB全量搬迁耗时约50小时，在业务低峰期完成。

### 阶段二：KFS增量追平

全量搬迁完成后，业务仍需运行并产生新数据。此时启动KFS进行增量同步。

*   <strong>日志解析</strong>：KFS连接MySQL源端，解析Binlog（Redo日志），捕获增量变更。
*   <strong>数据追平</strong>：将增量数据缓存并实时同步至KingbaseES目标端。通过监控SCN/LSN号，确保目标端数据与源端完全一致。
*   <strong>配置示例</strong>：
    在KFS配置中，需指定源端MySQL的连接信息、目标端KingbaseES的连接信息，以及同步对象（表/视图）。
    ```json
    {
      "source": {
        "type": "mysql",
        "host": "DB_HOST",
        "port": 3306,
        "database": "core_db"
      },
      "target": {
        "type": "kingbase",
        "host": "DB_HOST",
        "port": 54321,
        "database": "core_db_kes"
      },
      "sync_mode": "incremental",
      "log_parsing": "binlog"
    }
    ```

### 阶段三：平滑切换

当KFS同步延迟趋近于0时，执行切换：

1.  <strong>停止源端写入</strong>：短暂停止MySQL写入（秒级）。
2.  <strong>最终校验</strong>：确认KFS同步进度条达到100%，数据完全追平。
3.  <strong>业务割接</strong>：修改应用配置指向KingbaseES，启动业务。
4.  <strong>回退预案</strong>：若切换失败，可立即切回MySQL，确保业务不中断。

## 实施效果

*   <strong>停机时间</strong>：从原计划的4小时缩短至<strong>5分钟内</strong>，实现近乎零停机。
*   <strong>数据一致性</strong>：全量+增量模式确保了<strong>数据零丢失</strong>。
*   <strong>性能达标</strong>：全量搬迁在低峰期完成，<strong>未影响白天业务高峰</strong>。
*   <strong>业务无感知</strong>：应用层仅需修改少量SQL语法兼容性问题，<strong>无需重构核心业务逻辑</strong>。

## 💡 经验总结

1.  <strong>全量与增量解耦</strong>：TB级数据搬迁必须与业务运行解耦。KDTS负责“搬山”，KFS负责“追平”，两者各司其职，是平滑迁移的标准范式。
2.  <strong>线程池参数调优</strong>：KDTS的性能高度依赖线程池配置。建议根据服务器CPU核心数与内存，调整读写分离线程数，以发挥最大吞吐能力。
3.  <strong>增量监控是关键</strong>：KFS的同步延迟是判断切换时机的唯一标准。需建立实时监控看板，当延迟<1秒且持续稳定时，方可触发切换。
4.  <strong>兼容性预处理</strong>：迁移前使用KDMS进行兼容性扫描，提前修复SQL语法、字符集、数据类型差异，可大幅降低切换后的故障率。

## 适用边界

本方案适用于<strong>MySQL迁移至金仓数据库</strong>的场景，特别是：

*   <strong>数据量大</strong>：TB级以上数据量。
*   <strong>停机要求高</strong>：要求停机时间在分钟级以内。
*   <strong>异构环境</strong>：源端为MySQL，目标端为KingbaseES。

<strong>不适用场景</strong>：

*   源端为其他数据库（如Oracle、SQL Server）需使用对应迁移工具。
*   允许长时间停机（如小时级以上）且数据量较小（GB级）的场景，可直接使用KDTS全量迁移，无需引入KFS增量同步。
*   源端数据库不支持日志解析（如部分旧版本MySQL未开启Binlog），则无法使用KFS进行增量同步。

## FAQ

### Q：KFS在MySQL到KingbaseES迁移中支持哪些对象类型？
A：KFS支持表、视图等数据对象的增量同步。对于PLSQL对象（如存储过程、触发器），KFS主要依赖数据层面的同步，对象结构的变更建议在切换前或切换后通过其他方式处理。

### Q：如果迁移过程中源端MySQL发生DDL变更怎么办？
A：在不停机迁移过程中，<strong>KFS不支持DDL变更</strong>。若源端有DDL操作，需在迁移前或迁移完成后进行。建议在低峰期执行DDL，或通过切换窗口统一处理。

### Q：KFS的默认端口是多少？
A：KFS管控平台默认HTTP端口为<strong>8089</strong>，服务中心默认端口为<strong>8090</strong>，比对服务默认端口为<strong>8091</strong>。自定义端口需根据实际部署配置。

### Q：KDTS支持哪些迁移方式？
A：KDTS支持按条件、单表、多表迁移，支持按结构、按数据迁移。支持WEB UI和CLI命令行两种形态，具备完善的容错与重试机制。

### Q：KingbaseES版本对迁移有什么影响？
A：KingbaseES V8R3及部分早期V8R6版本不支持CSN，需使用特殊连接方式；支持CSN的V8R6（V008R006C005B0023及之后）及V9版本，可使用KDTS指定快照进行迁移，兼容性更佳。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
