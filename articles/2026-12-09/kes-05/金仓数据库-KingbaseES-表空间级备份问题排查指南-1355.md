# 金仓数据库｜KingbaseES 表空间级备份问题排查指南

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage/8721319d-ac7d-447f-bb1f-481f5e1b2113.webp)


你正在使用电科金仓（原人大金仓）的 KingbaseES 数据库，在执行表空间级备份时遇到了报错。

表空间是数据库逻辑结构中的物理存储单元，备份出错往往意味着存储层面的数据完整性或权限校验未通过。这不仅影响日常数据保护，更可能在灾难恢复时导致业务中断。

本文将针对 KingbaseES 在表空间备份中的常见故障，提供清晰的排查路径。

## 备份报错的常见场景与原因

表空间级备份（Tablespace-level Backup）是指针对特定表空间内的数据进行备份。

这种备份方式通常用于：
1.  <strong>精细化管理</strong>：仅备份特定业务模块的数据，减少备份窗口。
2.  <strong>性能优化</strong>：避免全库备份对系统资源的过度占用。
3.  <strong>故障隔离</strong>：当某个表空间损坏时，单独恢复该表空间。

当备份工具（如 `sys_backup`）执行时，报错可能源于：
- <strong>系统 ID（system-id）不一致</strong>：备份集与当前实例不匹配。
- <strong>主节点不可达</strong>：在集群环境中，无法连接到主节点进行备份。
- <strong>权限不足</strong>：执行备份的用户不具备超级用户或表空间属主权限。
- <strong>存储空间不足</strong>：备份目标（REPO）磁盘空间低于阈值。

## 概念解释：什么是表空间备份与 system-id？

<strong>表空间</strong>是数据库中用于存储数据库对象的逻辑容器，它对应操作系统上的一个或多个目录。

<strong>system-id</strong> 是数据库实例初始化时自动生成的唯一标识符。

在流复制集群中，主库和备库的 system-id 必须一致。备份工具会校验当前实例的 system-id 与备份集中记录的 system-id 是否匹配。如果不匹配，备份工具会拒绝操作，以防止错误的数据恢复。

表空间级备份默认会将该表空间包含在备份集中。如果表空间内的文件权限异常或文件缺失，备份过程也会失败。

## 排查步骤一：检查 system-id 一致性

<strong>故障现象</strong>：
在日志中出现 `system-id` 不一致的错误，并伴随归档失败。

<strong>排查步骤</strong>：

1.  <strong>查看当前数据库 system-id</strong>：
    使用 `sys_controldata -D <data_directory>` 命令查看当前实例的 system-id。
    ```bash
    sys_controldata -D /path/to/kingbase/data
    ```

2.  <strong>查看备份 repo-path 下的 system-id</strong>：
    进入备份仓库（repo-path）目录，查看备份信息记录文件（如 `*.info` 文件）。
    比较当前实例的 system-id 与备份集中记录的 system-id。

3.  <strong>处理不一致</strong>：
    如果两者不一致，说明备份集来自不同的数据库实例，不能用于当前实例的恢复。
    需要重新执行全库备份，生成新的备份集。

## 排查步骤二：检查集群主节点连接

<strong>故障现象</strong>：
在 KingbaseES 集群中，执行 `sys_backup.sh init` 时，出现 `can not find primary node` 错误。

<strong>排查步骤</strong>：

1.  <strong>检查集群节点状态</strong>：
    使用 `repmgr cluster show` 命令查看集群中各节点的状态。
    ```bash
    repmgr -h <host> -U <user> -d <dbname> -p <port> cluster show
    ```

2.  <strong>确认主节点可用性</strong>：
    确保主节点（primary）处于 `running` 状态，并且网络可达。

3.  <strong>检查备份节点配置</strong>：
    如果备库作为 repo-path 节点，确保其配置正确指向主节点。
    检查 `sys_backup.conf` 和 `sys_rman.conf` 中的主节点连接信息。

4.  <strong>处理连接失败</strong>：
    如果主节点不可用，先恢复主节点服务。
    如果配置错误，修正连接字符串后重新初始化备份。

## 排查步骤三：检查存储空间与权限

<strong>故障现象</strong>：
备份过程中断，提示存储空间不足或权限拒绝。

<strong>排查步骤</strong>：

1.  <strong>检查 REPO 磁盘空间</strong>：
    金仓数据库提供存储空间检测功能，当剩余空间低于预设的告警阈值时发出告警，低于报错阈值时中止备份。

    检查 REPO 所在磁盘分区的剩余容量。
    ```bash
    df -h /path/to/repo
    ```

2.  <strong>调整存储阈值</strong>：
    如果空间确实不足，清理旧备份或扩容磁盘。
    也可以在 `sys_backup.conf` 或 `sys_rman.conf` 中自定义告警线和报错线。

3.  <strong>检查文件权限</strong>：
    确保执行备份的用户对数据库数据目录和 REPO 目录有读写权限。
    表空间属主或超级用户才能执行删除或备份操作。

4.  <strong>检查表空间状态</strong>：
    确保表空间未被锁定，且没有临时文件阻碍删除或备份。

## 实际应用与最佳实践

<strong>适用场景</strong>：
- 企业级数据库日常维护。
- 数据库迁移前的数据备份。
- 灾难恢复演练。

<strong>注意事项</strong>：
- <strong>备份频率</strong>：根据业务数据变化频率，制定合理的备份策略。
- <strong>备份验证</strong>：定期执行恢复演练，验证备份集的有效性。
- <strong>监控告警</strong>：启用存储空间检测功能，避免磁盘满导致备份失败。

<strong>金仓数据库优势</strong>：
- <strong>自动化备份</strong>：支持定时备份，减少人工干预。
- <strong>高可用性</strong>：与集群无缝集成，支持快速故障切换。
- <strong>兼容性</strong>：兼容 PostgreSQL 生态，便于应用平滑迁移。

## 结语

表空间级备份出错通常源于 system-id 不匹配、主节点不可达或存储空间不足。

通过检查系统日志、验证集群状态和监控磁盘空间，你可以快速定位并解决备份问题。

定期备份和恢复演练是保障数据安全的关键。

> 声明：本文技术内容仅供参考；具体适用条件以对应版本的官方资料为准

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
