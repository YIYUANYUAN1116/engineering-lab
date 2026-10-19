# 普通 Task 写入实例与下载 claim（P4b）

> **2026-10-19 范围调整：** 本文为此前设计/实现记录。当前仅完整普通文件使用 Cached；TaskFileLifecycle、写入 Ticket/Claim、普通 create/GC 行为改造及专用 unlink 扫描已撤出。原 Storage 历史问题不作为 Cached 前置修复，Persistent Cached 和公共库暂缓。以 [收敛后的实现](./urma-completed-file-cache.md) 为准。

日期：2026-10-19。分支：`urma-cached-source`。按用户要求先提交 P3a–P4a：代码 `ab7382b`、文档 `88c8fea`，均未 push。本文件记录提交后的继续实现，后续代码/文档尚未提交。接续 [Storage 文件快照](./urma-storage-file-snapshot.md)。

## 1. 本批完成范围

普通 Task 的客户端 Source、TCP Parent、RM READ 写入已迁移到同一个 PieceWriteTicket：在下载开始时绑定文件实例和本次下载 claim，写入只使用捕获的 FD，完成提交重新核对当前文件与 claim。失败和取消不再仅凭 Piece ID 清理普通 Task 的状态。

新增同一 inode/Piece 范围的写入许可，stream blocking writer 与 RM READ pwrite 自己持有该许可；future 取消不会提前允许同范围重试。

生产 cached 配置仍未启用；Persistent/PersistentCache 的硬链接、创建和写入尚未迁移。旧普通 Storage 完成接口暂留兼容/既有测试，daemon 的普通 Task 调用点已迁移；后续应清理或约束这些未绑定入口，不能把本批描述为所有 Storage 公共调用均已获得相同保证。

## 2. 身份与所有权

| 身份/资源 | 用途 |
|---|---|
| Task/Piece ID、number、offset、length | 校验属于当前 Task 的固定 Piece 几何 |
| 打开的 write FD、dev/inode | 捕获物理实例；inode 在 FD 被持有时不会复用 |
| Arc<Notify> claim | 复用 PieceNotifier 的进程内所有权；旧 ticket 持有 Arc，不能与新 claim 混淆 |
| Piece.created_at / geometry | 额外拒绝被改写的 metadata；不以时间戳作为唯一下载身份 |
| 文件范围 Semaphore | 绑定 dev/inode/offset/length，串行同范围真实写入 |

Ticket 是具体 Storage 类型，不序列化，不创建公共 crate，不携带 native handle。Task 生命周期读 guard 仅覆盖 claim 与 FD 获取，获取后释放，不跨网络等待、READ DMA、pwrite 或注册调用。

新的普通写入绕过路径型 FD cache，以免迟到的旧 open/旧缓存条目把新下载绑定到错误实例。完成验证也在 Task 读 guard 下 fresh open/fstat。这个改动没有修复 FDCache 的所有其它使用者；Persistent/旧接口及读取侧仍需单独审计，不宣称通用 FDCache 竞态已消失。

## 3. 开始、完成与失败

开始时，共享原来的 Piece 单下载者选举与完成等待逻辑。download_piece_for_write 返回已完成的本地 Piece，或未完成 Piece 与独占 ticket。请求身份、Task 几何和实际文件长度必须一致；本地完成命中也要重新检查 Task/file。

文件打开可能 await，新增 pending claim guard 覆盖该窗口；请求取消、打开失败或回复结果被丢弃都能清理自己的 claim。Ticket 自身 Drop 继续负责失败清理，因此普通客户端移除了重复的 Piece-ID scope guard。

完成时：

1. 获取本次文件范围许可，确认 claim 仍是当前生产者。
2. 使用 ticket 中捕获的 FD 写完整 Piece，等待真实写入与 CRC 完成。Parent digest mismatch 不发布完成，TCP fallback 可以沿用同一个 ticket 完整重写。
3. 在短 Task 读 guard 下打开当前文件并比较 dev/inode。旧 FD 即使已经写完，也不能提交到重建的新 Task。
4. 持有 PieceNotifier 的同一 claim shard，原子核对 Arc 身份、当前 Piece metadata、几何和 digest，再提交完成记录并移除/通知本 claim。

metadata 提交期间的 claim shard 不跨文件 I/O、网络或 native 调用。GC/新选举使用同一索引，因此迟到旧 guard 不会移除新的 notifier。已完成 ticket 不可再次写入；普通 Parent 的 TCP 返回 offset 也必须匹配请求 offset。

GC 在成功删除 Task metadata 后移除并通知该 Task 的下载 claim；创建新内容时也清除残留 claim。旧 ticket 可以继续保有原 inode，GC 不等待它，旧提交会失败。已知 Task 几何变化现在明确拒绝，即使暂时没有已完成 Piece，也不在有旧写入时复用同 inode 改变分片规则。

## 4. 取消后的实际写入

许可索引保存 weak Semaphore，key 是 `(dev, inode, offset, length)`；当前 ticket 或 blocking 操作持有 strong 引用。新下载者即使使用相同 Piece ID，只要旧写入仍在同 inode/范围执行，就会取得同一 Semaphore 并等待。

stream 路径的 guarded write_range_from_stream 把许可 clone 移入每个 blocking pwritev。RM READ 的普通 Task 路径使用捕获 FD，同样把许可移入实际 pwrite closure；digest closure不修改文件。外层 future 被取消后，blocking writer 仍拥有 FD、数据和许可，完成后才允许范围复用。

RM READ 正常返回仍等待 pwrite 和 digest join、回收 destination lease，之后校验并提交 metadata。取消时沿用既有 armed lease 保留策略；没有把 future drop 当成 CPU worker 排空。原 Storage commit/pwrite 观测事件及主要字段保留；捕获 FD 路径的实际 Content 写入阶段不再重新 open，file_open_ns 为 0，不能与旧的临写 open 耗时混为同一阶段。

这个范围 key 依赖普通 Task 的 Piece 几何保持固定；不覆盖不同 Piece 几何的重叠区间或跨硬链接别名的写入，后续 Persistent 审计不能直接假定已经解决。

## 5. 普通 Piece 等待者修正

发现等待超时和无 notifier 时的 metadata 清理可与新生产者/完成提交交错：等待者读到未完成后，生产者提交完成，等待者再删除了新完成记录。

普通 Task 的 wait timeout 现在只结束本次等待，不删除生产者 metadata/claim。无生产者的孤立 metadata 清理通过 when_unclaimed 持有相同 claim shard；出现新 claim 时不清理，已有完成记录直接返回。Persistent/Cache 的旧等待路径未在本批扩大修改。

## 6. 验证

新增 6 个无硬件回归，Storage **313 passed、0 failed、1 ignored**；Client 启用 URMA 与默认 offline check 均无 warning，fmt/diff 通过。

- 旧 FD 在 GC/同 Task 重建后仍只修改旧 inode，无法提交新 Task，旧 ticket Drop 不删除新 claim。
- digest 失败后同 ticket 完整重试可完成，完成 ticket 再写被拒绝，本地完成命中无新 ticket。
- 同 inode 新 claim 等待旧操作许可，旧 ticket Drop 不误删新生产者。
- 单 blocking thread 下人为占满线程池，真实 pwrite 排队后取消调用者：metadata/claim 清理，但许可保持占用，直到 queued writer 实际运行结束；之后完整重试可成功。
- 同样阻塞文件打开，取消 capture 不泄露 pending claim，可再次开始下载。
- 普通等待者超时不会取消活跃 claim，原生产者之后仍能完成。

日志：`/tmp/urma-piece-write-tests.log`、`/tmp/urma-piece-write-full.log`、`/tmp/urma-piece-write-client.log`、`/tmp/urma-piece-write-default.log`。含真实普通文件 I/O 与取消控制；未访问 provider，RM READ native 路径仅编译与软件回归，未新增吞吐/撤权结论。

## 7. 下一步

1. 审计 Persistent/PersistentCache 的多步创建、hardlink、注册 Piece 与写入/完成流程，确定可接受的文件不可变契约并单独适配。
2. 约束或整理旧未绑定 Storage 接口，明确 cached policy 能选择的 Task kind；再接实际 Parent snapshot/policy 与 piece/cached 配置。
3. 独立磁盘压力/占盘治理继续待做：未链接旧 inode 也可能被在途写入 ticket 持有，不能只统计映射的 Region 字节。
4. 真机验证并发、取消、旧 capability 撤权和多 Child 生命周期；继续保持 Storage GC 不等待 native 清理。
