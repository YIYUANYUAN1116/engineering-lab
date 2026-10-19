# 普通 Task 文件生命周期与读取快照（P4a）

> **2026-10-19 范围调整：** 本文为此前设计/实现记录。当前仅完整普通文件使用 Cached；TaskFileLifecycle、写入 Ticket/Claim、普通 create/GC 行为改造及专用 unlink 扫描已撤出。原 Storage 历史问题不作为 Cached 前置修复，Persistent Cached 和公共库暂缓。以 [收敛后的实现](./urma-completed-file-cache.md) 为准。

日期：2026-10-19。分支：`urma-cached-source`。代码基线 `e9bdc2d`，文档基线 `521fbc7`；P3a–P4a 后续改动均未提交、未 push。接续 [独立回收与 shutdown](./urma-cache-maintenance-and-shutdown.md)。

## 1. 本批解决范围

为普通 Task 增加创建/删除/读取快照之间的 Storage 内部协调，提供供后续 cached policy 使用的“打开文件 + Piece 元数据 + 当前窗口完成范围”入口。该入口不查询 URMA cache，不调用 Fabric/native，也不替代 scheduler 或 Storage 可用性判断。

**生产 cached 配置仍未开放，当前 serve_read_transfer 仍逐 Piece。** 本批只解决普通 Task 的文件创建、删除和快照交错；写入/完成提交的文件代次以及 Persistent 硬链接发布还没接入，不能把当前快照用于生产共享注册并声称已解决所有文件生命周期竞态。

READ 仍为 v6、控制仍 TCP。本批未抽公共 crate。

## 2. 发现的竞态

原路径先读取已完成 Piece metadata，再按 Task 路径打开文件。GC 可以在中间删除旧 metadata、unlink，再由相同 Task ID 创建新内容：只验证 offset/length 不能证明 metadata 属于打开的 inode。

另一个问题是 GC 可能留下残余文件或 Piece metadata。create_task 看到文件存在就复用；若新 Task 因此覆盖旧 inode，已保留的映射不会因为 dev/inode key 相同而自动失效。prepare_download_task 还会先创建没有长度字段的 provisional Task，不能只用“Task metadata 是否存在”识别新文件。

原 create_task 的 exists 检查后调用 File::create，还有竞争时截断已存在文件的窗口。现用 create_new，竞争失败明确返回错误，不截断其它调用创建的 inode。

## 3. Storage 内部协调

TaskFileLifecycle 按普通 Task ID 提供独立 RwLock：

- 创建与删除持写 guard；快照持读 guard，覆盖 Task/Piece metadata 读取和打开 FD。
- 全局索引 Mutex 只用于取得某个 Task 的 gate，随后立即释放；不会覆盖文件 I/O、网络或 native 调用。
- 索引只保存 weak gate，至少积累 64 项后清理已无使用者的旧 key。已排队的 owned guard 保持同一个 gate，不会产生两个并行生命周期锁。
- 快照返回时释放读 guard，后续只持有 opened FD。GC 可以正常删除 metadata、unlink，不等待传输、Region 注册或最终撤权。

创建/删除通过独立拥有 guard 的 Tokio task 执行。调用者取消不会取消已启动的生命周期任务，也不会使已排队的 unlink/open/fallocate 脱离 guard 后误作用于新路径。Storage 的 metadata/content 改为内部 Arc 所有权以支持这个交接，没有改变公共接口返回类型。

这不是所有 Storage 操作的锁：当前写入、完成提交、Persistent 创建/硬链接和直接 Content 调用没有被纳入；这些边界仍是生产 cached 的门禁。

## 4. 普通 Task 创建与 GC

创建时：

1. metadata 不存在，或仍缺 piece_length/content_length 时，视为尚未发布内容的 Task。先清掉残余 Piece metadata 和内存 cache 项，移除 FD cache 中的路径条目，再 unlink 残余文件；unlink 失败终止本次内容发布。
2. 已有已完成 Piece 时，要求 Task 的 Piece/content 几何与本次一致，且已有内容文件是相同长度的普通文件。不能一边保留旧完成记录，一边重建缺失文件或调整已注册 inode 的长度。
3. 文件创建与预分配成功后，才调用原 download_task_started 发布完整几何。prepare_download_task 预先创建的 provisional metadata 在失败后可能仍存在，但不构成可读的完整 Task。

GC 继续删除 metadata、清 FD cache、unlink、清内存 cache，不增加 Fabric 回调。若 Task metadata 删除失败，立即保留其 Piece/file，不继续制造“仍发布 Task 但内容已删除/部分重置”的状态。其它错误继续按原入口记录；后续新内容发布仍需经过上述检查。

旧 FD 以及已建立的 mmap 持有原 inode；新 Task 使用新 inode，旧内容不会因路径复用而被原地 truncate。外部写入、硬链接别名写入以及迟到的 Storage 写入不由本批保证，见下一节。

## 5. 新读取快照入口

read_source_snapshot(task_id, piece_number, max_region_bytes) 仅覆盖普通 Task：

1. 在读 guard 下读取当前 Task 几何，计算请求 Piece 和固定 Region 窗口。
2. 通过 spawn_blocking 打开当前内容文件，fstat 与后续 mmap 使用同一 FD；要求 opened_length 等于 Task content_length。
3. 只读取该窗口的 Piece metadata，每批最多 256 个 ID，不扫描整个数百 GiB/数 TiB Task。窗口算法复用 ReadRegionLayout，避免 Storage 与 cache 选择器产生两套偏移规则。
4. 只接已完成、number/offset/length 与 Task 几何完全一致的 Piece；cache-resident Piece 不作为磁盘已完成证据。预分配不代表完成，缺片不跨过。
5. 返回 FD、请求 Piece（含 digest）、名义 piece_length 和已完成范围；请求 Piece 不可用或发现非法几何则失败。

后续 Parent 必须使用这一次快照的 Piece 元数据构造 accepted transfer，不能混入更早读出的 digest/offset；随后才能查询 URMA cache。max_region_bytes 由后续经过校验和预算约束的内部 policy 提供。

## 6. 验证

新增 7 个无硬件回归，在 P3c 的 300 passed 基础上完整 Storage **307 passed、0 failed、1 ignored**。Client 启用 URMA 与默认 offline check 均无 warning，fmt/diff 通过；未真机，未新增性能结论。

覆盖：普通窗口只包含完成磁盘 Piece、缺片和非法范围拒绝；快照 FD 不阻塞 GC、同 Task 新 inode 和旧字节保留；prepare 后仍正确清理残留 file/Piece metadata；旧完成 metadata 不允许缺文件重建/改几何；unlink 失败不发布新的完整 Task；取消生命周期调用者仍保持独占；取消真实 GC 调用者后，新快照必须等待删除完成并看到 TaskNotFound。

日志：`/tmp/urma-storage-snapshot-tests.log`、`/tmp/urma-storage-snapshot-full.log`、`/tmp/urma-storage-snapshot-client.log`、`/tmp/urma-storage-snapshot-default.log`。Linux 环境验证，未交叉编译 macOS；普通 create_new/reset/校验 helper 在两平台源码保持一致。

## 7. 下一批必须补查

1. 普通写入目前仍按 Task 路径/FD cache 写入，Piece 完成提交未携带文件代次。旧下载可能在 GC/重建后打开新文件，或向旧 FD 写完后把新 Task 的同 ID Piece 标记完成。读取快照不能修复已经错误的完成记录。
2. FD cache 的异步 open 与 GC remove 可交错，迟到 open 可能重新缓存旧 FD。需在写入入口获取已绑定的文件实例，并在提交 metadata 时验证仍属该实例/下载 claim；不能只在提交前 stat 路径。
3. 取消后的 blocking pwrite 可能仍在运行。写入所有权必须覆盖实际 blocking 操作；不能在 future 被取消时就认定该范围可重新写入或注册。
4. Persistent/PersistentCache 存在多步 hardlink/创建/注册 Piece 流程，不能直接套普通 Task 的残留文件清理。要单独确认发布/同 inode 写入的协调契约。
5. 上述写入、硬链接契约完成后，再接 server policy 与 piece/cached 配置。独立磁盘压力治理及真机 stale token 撤权验证仍待完成。

候选方式是让 Storage 写入持有文件实例和本次下载身份，写旧 inode 允许在 unlink 后完成，但不能提交到新实例；范围重用还需等待实际写入排空。协调应保留在 Storage 内部，GC 不等待 native Segment。

## 2026-10-19 后续 P4b 更新

P4a 已随代码 `ab7382b`、文档 `88c8fea` 提交，未 push。后续未提交改动已迁移普通 Task 的 Source/TCP Parent/RM READ 写入到文件实例与下载 claim，实际 blocking writer 持有范围许可；Storage 313 passed/1 ignored。cached 仍关闭，Persistent/hardlink、旧入口与实际 policy 待接。详见 [写入实例与 claim 记录](./urma-piece-write-instance-and-claim.md)；此前未完成项对应当时批次。
