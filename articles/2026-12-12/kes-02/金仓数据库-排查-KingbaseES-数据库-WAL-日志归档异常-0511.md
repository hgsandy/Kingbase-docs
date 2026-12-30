# 金仓数据库｜排查 KingbaseES 数据库 WAL 日志归档异常

![文章示意图](https://kingbase-bbs.oss-cn-beijing.aliyuncs.com/qywx/blogImage-1/%E9%80%9A%E7%94%A8.png)

在 KingbaseES 数据库的日常运维中，[WAL（Write-Ahead Logging）日志归档](https://bbs.kingbase.com.cn/knowledge/kes/运维与故障诊断/日志管理/在线WAL日志)是保障[数据持久性与高可用性](https://docs.kingbase.com.cn/cn/KES-V9R1C10/administration/troubleshooting/数据安全)的核心机制。当归档功能出现异常时，数据库可能面临数据丢失风险或主备同步中断。排查此类问题，需遵循从现象确认到参数核查，再到配置修正与验证的闭环流程。

## 现象确认与日志定位

排查归档异常的第一步是确认具体表现并定位日志。当归档功能失效时，数据库通常不会直接报错停止运行，但备份任务会失败，或者主备复制链路中断。此时，需进入数据库的数据目录，检查 `./DATA/sys_log/` 下的日志文件。

在日志中，重点检索 `archive-push` 相关的异常信息。该日志条目直接反映了归档进程在尝试推送 WAL 文件时的状态。若日志中出现 `archive-push` 错误，通常意味着数据库内核已检测到归档命令执行失败，这是定位问题的关键线索。

```bash
# 进入数据库数据目录下的日志目录
cd ./DATA/sys_log/

# 检索 archive-push 异常信息
grep "archive-push" *.log
```

通过读取日志中的具体报错内容，可以初步判断是参数配置错误、路径权限问题还是磁盘空间不足。在多数情况下，日志会明确指向参数设置不当，为后续的步骤提供明确方向。

## 归档模式参数核查

确认日志指向参数问题后，需核查 `archive_mode` 参数。该参数控制数据库是否启用归档功能。若此参数未开启，数据库将不会尝试执行任何归档操作，导致 WAL 日志无法自动推送至备份存储。

登录数据库，查询当前 `archive_mode` 的值。该值必须设置为 `ON`，归档功能才能生效。若查询结果为 `OFF` 或 `MINIMAL`，则需进行修改。

```sql
-- 查询当前归档模式状态
SHOW archive_mode;
```

若当前值不为 `ON`，需修改 `kingbase.conf` 或 `es_rep.conf` 配置文件。在配置文件中找到 `archive_mode` 参数，将其值设置为 `ON`。

```ini
# 修改 kingbase.conf 或 es_rep.conf
archive_mode = ON
```

确保参数修改后，数据库能够识别并启用归档模式。这是归档功能正常工作的基础前提。

## 归档命令路径校验

`archive_mode` 开启后，数据库依赖 `archive_command` 参数定义的命令来执行实际的归档操作。若该命令中的路径配置错误，归档进程将无法找到目标存储位置，导致 WAL 日志归档失败。

重点检查 `archive_command` 参数中的 `repo_path`。该参数指定了备份文件的存储路径。若路径发生变更或拼写错误，归档进程会因找不到目录而报错。

```sql
-- 查询当前归档命令配置
SHOW archive_command;
```

对比配置中的 `repo_path` 与实际存在的备份目录。若路径不一致，需修改 `kingbase.conf` 或 `es_rep.conf` 文件，将 `repo_path` 指定为正确的 repo 备份路径。

```ini
# 修改 kingbase.conf 或 es_rep.conf
archive_command = 'cp %p /correct/repo/path/%f'
```

确保路径指向的目录存在且数据库进程具有读写权限。路径错误是导致归档失败的常见原因之一，需仔细核对。

## 配置生效与重启验证

修改 `kingbase.conf` 或 `es_rep.conf` 配置文件后，部分参数变更需要重启数据库才能生效。特别是 `archive_mode` 和 `archive_command` 的修改，重启是确保配置正确加载的最可靠方式。

执行数据库重启操作。重启后，数据库将读取新的配置参数，并尝试启动归档进程。

```bash
# 重启 Kingbase 数据库
# 具体命令视部署方式而定，例如：
sys_ctl restart -D ./DATA
```

重启完成后，验证 WAL 日志归档功能是否恢复正常。可通过生成新的检查点或执行写入操作，触发 WAL 日志切换，观察归档日志中是否出现新的 `archive-push` 成功记录。

```sql
-- 手动触发检查点，生成新的 WAL 日志
SELECT pg_switch_wal();
```

检查 `./DATA/sys_log/` 日志，确认无 `archive-push` 异常信息。同时，验证备份目录中是否生成了新的归档文件。若归档功能正常，数据即可安全归档，保障数据库的可靠性与可恢复性。

若重启后问题依旧，需再次检查日志，确认是否有权限或其他系统级错误。确保所有配置步骤准确无误，是解决归档异常的关键。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
