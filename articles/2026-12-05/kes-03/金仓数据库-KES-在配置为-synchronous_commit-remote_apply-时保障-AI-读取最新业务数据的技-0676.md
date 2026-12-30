# 金仓数据库 KES 在配置为 `synchronous_commit=remote_apply` 时保障 AI 读取最新业务数据的技术原理

在配置为 `synchronous_commit=remote_apply` 时，金仓 KES 可确保主备数据强一致，消除 AI 读取旧数据的风险，但代价是写入性能下降。该结论在数据延迟要求极低、且无法接受写入性能损失的严苛场景下成立。

## AI 读取最新业务数据的核心挑战

AI 模型在实时推理或微调时，依赖数据库提供最新业务数据。然而，在分布式或主备集群架构中，数据从主库同步到备库存在时间差。如果 AI 读取的是备库中尚未应用的事务，就会基于“过期”数据做出错误判断。

金仓 KES 解决该问题的技术路径，核心在于通过同步机制消除这种时间差。在默认配置下，KES 集群通过 `synchronous_commit` 参数控制同步备库的同步级别，确保主库和同步备库强一致。

## KES 主备强一致同步机制

金仓 KES 通过 `synchronous_commit` 参数控制同步备库的同步级别，集群中默认设置 `synchronous_commit=remote_apply` 保证主库和同步备库强一致。该参数有五个值可配置：

- `off`: 事务信息到了主库缓存，返回给用户。
- `local`: 事务信息到了主库 WAL 文件，返回给用户。
- `remote_write`: 事务信息到了备库缓存，返回给用户。
- `on`: 事务信息到了备库 WAL 文件，返回给用户。
- `remote_apply`: 事务信息到了备库 WAL 文件且应用到数据文件，返回给用户。

>

特别说明：
1. 同步的集群 `synchronous_commit` 为 `local`、`off`、`remote_write` 时，存在数据丢失风险。
2. 同步的集群 `synchronous_commit = on` 备库有暂时查询不到的可能（但不会丢失数据）。
3. 同步的集群 `synchronous_commit = remote_apply` 主备数据强一致性。
4. 从性能维度而言，从高到低：`off > local > remote_write > on > remote_apply`。

`remote_apply` 是保证 AI 读取最新业务数据的必要条件。在该模式下，事务信息不仅传输到备库，还必须在备库上完成 WAL 重放并应用到数据文件后，才向用户返回成功。这意味着备库上的数据状态与主库完全同步，AI 读取备库时不会遇到“部分应用”的中间状态。

## 同步级别对数据时效性的影响与权衡

不同同步级别对数据可见性与性能的影响差异显著。`remote_apply` 虽然保证了强一致性，但也带来了最大的写入性能开销，因为主库必须等待备库完成数据应用才能返回。

| 同步级别 | 数据可见性 | 写入性能 | 适用场景 |
| :--- | :--- | :--- | :--- |
| `off` | 仅主库可见 | 最高 | 对数据一致性要求极低，允许丢失的场景 |
| `local` | 主库 WAL 落盘即返回 | 高 | 允许备库短暂延迟，但要求主库数据不丢 |
| `remote_write` | 备库缓存可见 | 中 | 平衡性能与一致性，但备库可能读到未落盘数据 |
| `on` | 备库 WAL 落盘可见 | 中低 | 备库可能暂时查询不到最新数据，但不会丢失 |
| `remote_apply` | 备库应用完成可见 | 最低 | <strong>AI 强一致性要求，主备数据完全同步</strong> |

金仓 KES 在默认配置下采用 `remote_apply`，正是为了在数据一致性与性能之间做出明确取舍。对于 AI 业务而言，<strong>数据准确性优先于写入延迟</strong>，因此强一致性是必须的。

## 同步链路停滞故障对数据新鲜度的影响

即使配置了 `remote_apply`，同步链路的停滞仍会导致数据延迟累积，破坏 AI 数据的新鲜度。金仓 KFS 同步卡顿是常见故障场景，如长事务或心跳表误移出范围。

<strong>长事务导致 `oldestLsn` 过旧问题：</strong>
- <strong>KFS 进程解析的 Seqno（序列号）停止递增</strong>，长时间不变；
- <strong>数据库同步事件（Events）不再产生</strong>，目的端无法收到新数据；
- 源端数据库持续有写入，但同步链路完全停滞；
- 业务侧表现为目的端数据延迟累积，存在数据丢失风险。

<strong>心跳表误移出同步范围：</strong>
- <strong>KFS 进程解析的 Seqno（序列号）停止递增</strong>，长时间维持不动；
- 查询 KFS 解析到的最新数据，时间停留在前一日 23:01，此后再无推进；
- 源端业务仍在运行，但目的端数据更新停滞；
- 现象与此前的长事务卡顿故障高度相似，极易被误判为同一类问题。

在这些故障场景下，即使 KES 主备同步正常，KFS 的停滞也会导致 AI 读取的数据与源端业务数据脱节。运维需人工介入重启 KFS 进程恢复，或通过排查长事务、调整同步范围来恢复数据新鲜度。

## 保障 AI 数据新鲜度的配置与验证要点

为确保数据一致性，[金仓 KES](https://www.kingbase.com.cn/product/details_549_476.html) 集群部署时需检查关键参数一致性，确保环境符合强一致同步要求。

| 参数 | 检查命令 | 初始化参数 |
| :--- | :--- | :--- |
| `database_mode` | `SHOW database_mode;` | `-m oracle` |
| `server_encoding` | `SHOW server_encoding;` | `-E UTF8` |
| `lc_ctype` | `SHOW lc_ctype;` | `--lc-ctype=zh_CN.UTF-8` |
| `wal_segment_size` | `SHOW wal_segment_size;` | `--wal-segsize=16` |
| `enable_ci` | `SHOW enable_ci;` | `off` 时不加 `--enable-ci` |
| `data_checksums` | `SHOW data_checksums;` | `off` 时不加 `--data-checksums` |

PoC 验证事项：
1. 确认 `synchronous_commit` 设置为 `remote_apply`。
2. 模拟主库写入，验证备库是否立即可见。
3. 检查 KFS 同步链路是否稳定，Seqno 是否正常递增。

[金仓时序数据库](https://www.kingbase.com.cn/product/details_726_371189.html)正沿着三个方向持续演进：AI 融合，内置时序异常检测、趋势预测、根因分析；云原生与 Serverless，托管型数据库服务弹性伸缩按需付费；自治运维，AI 驱动自动巡检、自治优化，目标实现“自治、自愈、自优”。这些演进进一步强化了数据库作为 AI 数据底座的定位，确保 AI 能够获取最新、最准确的业务数据。

---

[本组目录](./README.md) · [当日文章](../README.md) · [金仓数据库文档](../../../README.md)
