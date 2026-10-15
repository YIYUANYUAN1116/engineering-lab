# 多节点 RM READ 限制与 Storage 观测补齐

日期：2026-10-14。基于 `aedd863`。用户接受先补 Storage 观测，并要求审查 1→7/7→1 并发连接。观测代码已于 2026-10-15 提交 `4d77738`；本次原始审查未调整准入/线程模型，后续 WR 背压修复见文末。

## Storage 观测实施

content_linux.rs 原有每 Piece 完成日志增加：

| 字段 | 口径 |
|---|---|
| digest_blocking_queue_ns | 提交 CRC spawn_blocking 到 closure 开始执行 |
| pwrite_blocking_queue_ns | 已取得 pwrite permit 后，提交 spawn_blocking 到 closure 开始执行 |
| pwrite_admission_ns（原有） | 等待写入 semaphore；与 blocking pool 队列分开 |
| digest_ns / pwrite_ns（原有） | closure 内执行时间；不包含 blocking pool 排队 |
| pwrite_calls（修正） | 使用 write_all_vectored_at 返回的实际 syscall 尝试次数，包含成功完成路径中的 partial-write/EINTR 重试；不再写死 1 |

pwrite_blocking_queue_ns 同时附在原有 pwrite 完成事件。没有新增逐 WR 事件。保留 CRC/pwrite 并行、两个 blocking worker join 后回收 lease、现有取消 fail-closed 和 writeback 顺序。修正 helper 的 RX/window 遗留注释。B7 汇总脚本尚未增加新队列字段，当前可读原始日志；社区 PR 按既有约定清理这些实验观测埋点。

验证：content_linux 文件/写入用例 **25 passed**，Client 启用 URMA offline check 无 warning，fmt/diff 通过。未真机或性能验证；不以新字段存在宣称 Storage 加速。

## 1→7 和 7→1

结构允许多 peer，不存在一对一硬编码。连接/控制/owner identity 按 lane 分开；所有 peer 共用进程级 Fabric、owner thread、RM Jetty/JFR 和 JFC。

- 1→7：一个 Parent 发布 source 给 7 个 Child；各 Child 自己 post READ。Parent 主要共享 source 注册/注销执行能力、source 预算和 NIC 响应带宽。Parent 仅发布 source 时不会为远端 READ 消耗本地 Child WR credit。
- 7→1：一个 Child 从 7 个 Parent READ，共用本机 endpoint/JFS/CQ、owner post/poll、destination budget、pool 与 Storage 执行能力。
- 同机同时上传/下载共用该 Fabric；source/destination 分区各受预算限制。7 个连接低于默认连接上限，但这不证明真实 provider 的多 target 并发、错误隔离或吞吐。

## 当前限制

| 层级 | 默认及行为 |
|---|---|
| Parent 连接 admission | maxConcurrentTransfers=64 被用作全局已接纳连接 semaphore；超限关闭新 stream |
| 单 lane transfer admission | 同一个 maxConcurrentTransfers=64 又限制每 lane transfer；超限当前终结 lane，而非排队/BUSY |
| 下载并发 | concurrentPieceCount=8，按任务设 semaphore；16 是此前预算估算前提，代码默认未改变 |
| 单 peer/lane READ credits | maxOutstandingPerPeer=8，由该 peer 全部 Piece 共享；同值还用作每 Piece driver 的窗口 |
| 进程 WR credits | shared JFS 的有效 send_depth，受配置和 provider 限制；所有 peer 共用 |
| 内存 | total 32 GiB，source/destination 各16 GiB、per-peer 各8 GiB、quarantine 1 GiB；准入失败不会普遍变成等待，空闲 pool 留存另按 destination 会计约束 |
| source 执行 | sourceWorkers=0 默认仍由 owner 串行执行；显式启用 worker 才并行，需 provider 并发契约 |
| 控制命令 | Fabric 普通命令 capacity=16，owner 每轮最多处理16条；有等待准入，生命周期 urgent 命令保留独立路径 |

per-peer 指 ReadPeer/lane，并非物理机器。相同机器的多个连接分开计 peer，但仍受进程预算和 endpoint 容量限制。普通 peer abort 不 flush 整个 Jetty，等该 peer 的 owner/target 引用退休后单独回收；endpoint/CQ 致命错误会 poison 共享 Fabric，影响其它 peer。

## 优先问题：WR credit 不足被当作失败

静态链路：

```text
ReadWrCredits::acquire（wr_admission.rs）
    credits exhausted
→ CreditedChild::post 返回 ChildPost::Rejected
→ ChildOwner 停止该 Piece
→ ReadOwners::post 将 owner 隔离并中断 waiter
→ Child transfer 失败
→ downloader 普通错误策略退休 lane/Parent 退避与 TCP fallback
```

这不是等 CQE 归还 credit 的背压。若同一 lane 有 16 个整 Piece READ 同时在途需求，而 credit 默认只有 8，则存在因暂时 credit 不足失败的条件；并不表示每次 CC16 都必定失败，取决于提交与 CQE 交错。若 provider 让每 Piece 分成多条 WR，更容易耗尽共享额度。

7→1 且每个 Parent 分散负载时，各 peer credit 分开，但共用全局 JFS。1→7 的每个 Child 也仍可能在自己的 Parent lane 上耗尽8个额度。单纯连接7台不是失败条件，增加预算也不改变此 WR 条件。

建议多节点/CC16 性能测试前优先设计可等待的 WR credit 准入，保持 native post 未发生与已接受/不确定两类失败分开；明确 per-Piece window 与 per-peer shared capacity 的配置职责，归还 credit 后唤醒其它同 peer 的等待 Piece，并覆盖 peer drain/cancel/shutdown。仅提高 credit 值可以作为有界试验配置，不能代替背压，分块 Piece 仍可能抢光额度。本轮只校正配置注释，没有改准入行为。

后续真机验证至少包括 1→7、7→1、混合双向、同 Parent 多任务、不同 Piece/provider WR 大小、单 peer 断开和 endpoint 错误；报告各 peer 成功率/fallback/retained、shared WR occupancy、注册/Storage queue 和整体吞吐。当前结论为代码边界审查，不是多节点硬件门禁。

日志：/tmp/urma-storage-observation-tests.log、/tmp/urma-storage-observation-check.log。

## 后续修复（2026-10-14，代码提交 `d79c69c`）

上文是修复前的历史审查：共享credit默认8和耗尽失败已按用户授权修复，当前默认共享64、每Piece独立窗口8，额度不足等待CQE通知并受deadline/生命周期约束。修复实现与回归见 [WR credit背压](./urma-rm-read-wr-backpressure.md)。其它连接、预算和共享endpoint限制保留。
