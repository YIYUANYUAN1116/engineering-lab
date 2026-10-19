# Storage GC 独立与 URMA 注册缓存

> **2026-10-19 范围调整：** 本文为此前设计/实现记录。当前仅完整普通文件使用 Cached；TaskFileLifecycle、写入 Ticket/Claim、普通 create/GC 行为改造及专用 unlink 扫描已撤出。原 Storage 历史问题不作为 Cached 前置修复，Persistent Cached 和公共库暂缓。以 [收敛后的实现](./urma-completed-file-cache.md) 为准。

> 提交更新：P1b/P2a/P2b代码已合并提交 `e9bdc2d`，未push；下文“尚未提交”为实施当时记录。生产cached仍未启用。

日期：2026-10-19。分支：`urma-cached-source`。本文记录用户确认后的方案，替代旧的“Segment安全释放后才允许Storage删除”顺序。文件实例保活已接入现有mmap路径；范围算法已实现并离线验证，缓存运行时尚未接入。当前仍为piece/TCP/DFUR v5，没有启用cached配置。

## 1. 职责与请求入口

Storage决定Task/Piece是否存在、是否完成，并打开当前内容文件。Parent取得实际文件实例后，再查询URMA Cache；缓存不是绕过Storage的独立内容服务入口。Scheduler选Parent的流程保持。

Storage GC继续删除metadata、清理FD Cache、unlink文件，不调用Fabric，不等待READ、native注销或后台缓存清理。URMA Cache管理注册、租约、占位、预算、淘汰、异步退休；native owner/source workers负责安全撤权、注销和backing最终释放。

新请求不能仅按Task ID直接命中旧Region。在途请求已经取得旧文件实例时，可以在unlink之后继续处理；文件路径被删除并不主动取消这些请求。缓存退休与租约获取在缓存内部协调，不能一边注销一边发放新租约。

## 2. 文件实例与Key

目标Key为 `(kind, task_id, dev, inode, registered_offset, registered_length)`，权限参数有变化时也应隔离。身份、长度检查与mmap来自同一打开的文件句柄；不能stat路径后再次打开，也不能以路径、Task ID或transfer metadata_generation代替文件实例。

Source/缓存在整个注册、使用、退休过程中持有文件和mmap。旧inode仍被持有时不能被回收复用；同一路径删除重建的新文件使用不同实例Key。hard link共享inode，不是内容新版本；保留kind/Task作为业务隔离。

`dev+inode`识别实例，不检测同inode内容变化。注册范围必须已完成，不能因fallocate/文件长度足够就认为内容已完成；overwrite/truncate仍须禁止或有明确的写入协调。文件已打开也不证明之前读取的Piece metadata属于该实例；cached接入时须审计metadata获取、打开与同Task重建的关联，不能把本轮身份改动当作已解决该竞态。若现有上层不能保证这一点，局部修正内容获取路径，不让GC等待native清理。

## 3. 固定窗口与不重叠范围

每个Task有固定Piece长度。大文件窗口长度为 `floor(maxRegionBytes / pieceLength) * pieceLength`，避免Piece跨窗口；最后一个窗口按文件实际长度截断。小文件不超过上限时只有一个窗口。Piece本身超过上限且不能整个小文件注册时，明确报不支持，不绕过上限或悄悄拆成多个Offer。

选择请求Piece所在窗口内、包含该Piece的最大已完成连续范围，再裁掉已有占位；已完成区间可以合并相邻项，但不能跨缺片。已有Segment范围不随着完成进度扩展，首版不做主动合并。

| 时刻 | 完成情况 | 操作 |
|---|---|---|
| 首次 | Piece 1–5完成 | 注册1–5 |
| 随后 | Piece 6也完成 | 保留1–5，只注册6，不注册1–6 |
| 重读3 | 1–6完成 | 复用覆盖3的1–5 |
| 再后 | 7–8完成 | 只注册7–8 |

范围查询需要“包含Piece”，不能只对完整范围Key做精确匹配。Registering、Ready、Retiring和失败保留的物理范围都占位；只有Ready可以发放租约，其它状态等待/拒绝，不另建重叠注册。选择与插入占位必须在同一缓存临界区完成，native调用在锁外执行。占位只能在确认没有启动native或完成安全清理后撤销。

范围算法只是选择器，不是single-flight实现，不执行预算准入，不判断远端排空，也不拥有Segment。Provider单Segment限制与实际预算须由调用方继续约束。

## 4. 独立清理与磁盘压力

缓存按字节/条目、空闲超时、unlink检测、磁盘压力和shutdown发起退休；停止该项新租约，等待已有引用/在途操作，经过provider有效撤权和注销，才释放mmap/FD/预算。失败或不确定继续保活和计费，Rust引用归零、ACK、EOF、timeout均不是独立的撤权证明。

保留FD可以用fstat的nlink检查旧inode是否已无链接。若还有hard link，即使Storage路径已删除，nlink也不是0；不能承诺只靠unlink检测立即发现所有业务删除，仍需空闲超时/预算/磁盘压力淘汰。后台检测尚未实现。

小Region可能保留整个已unlink大文件的磁盘占用，注册字节预算不等于磁盘保留预算。后续按文件实例去重统计已unlink文件的逻辑大小估算与数量，不把逻辑长度当作实际allocated bytes。原GC按Task长度累计淘汰量也不等于实际释放量；不能声称GC返回后立即腾出磁盘空间。首版不引入GC回调；后台回收延迟影响实际磁盘水位时再评估加速通知。

## 5. 本轮实现：P2a文件实例与范围选择基础（尚未提交）

- `read_source_file.rs`：ReadSourceFile从同一FD取得dev/inode，提供文件长度和unlink状态；MappedPiece持有Arc文件实例、offset和mmap。接入普通/persistent/persistent-cache现有map_path_range，Source沿原路径持有MappedPiece至安全释放。
- `read_region.rs`：固定Piece对齐窗口、已完成范围合并、包含命中、未覆盖范围选择、注册中/退休中范围占位输入、非法范围与溢出检查。经content导出供后续Storage/缓存接入，当前生产不调用选择器。
- Parent检查返回的映射offset和length与本次Piece一致。没有改变wire、当前逐Piece注销、workers、预算默认值、GC删除代码或控制通道。
- 没有公共crate、通用后端trait，没有恢复urma/read目录搬移。

离线新增9个回归：文件unlink/同路径重建、open后替换路径、hard link身份与检测、mmap非法范围、三类Storage内容删除重建，以及4个范围算法回归。Storage完整265 passed/0 failed/1 ignored；Client两种offline构建无warning，fmt/diff通过。首次完整测试4个既有TCP测试被沙箱socket权限阻挡，允许本地socket后重跑通过，未修改测试预期。未访问provider。

日志：`/tmp/urma-region-foundation-full.log`、`/tmp/urma-region-foundation-client-check.log`、`/tmp/urma-region-foundation-default-check.log`。

## 6. 下一批接入与验收

1. 接入单owner缓存表：按文件实例组织范围、原子占位、同范围miss合并、注册结果交接、Ready租约和退休门禁；接入实际native预算和不确定注册保留。
2. Storage从已完成Piece元数据构建同实例的连续范围；不做每次请求都全文件扫描。补文件获取与metadata关联、删除失败/并发重建的必要保护。
3. 新Offer明确Region长度、Piece相对位置与实际长度，更新双方版本/边界校验。当前v5只接受Segment长度等于Piece长度，不能直接打开Region。
4. cached完成仅释放本次租约；取消/断连要保证其它peer租约不被注销影响，不确定远端访问仍走provider安全规则。
5. 接后台idle/unlink/磁盘压力清理，补并发删除重建、注册取消/结果丢失、跨Child共享、失败保留、shutdown回归，再启用cached配置。

本轮算法和FD保活是基础能力，不代表以上single-flight、共享Region、GC后台检测或新协议已经生产可用。

## 7. 后续P2b进展

owner侧原子占位/miss合并、共享租约与worker交接已离线实现；Storage279 passed/1 ignored，详见[注册缓存核心记录](./urma-source-cache-implementation.md)。生产Fabric/Offer/配置和自主清理尚未接通，不能据此宣称本方案已经全部上线。

## 2026-10-19 后续P3a

基础已提交代码 `e9bdc2d`、文档 `521fbc7`。后续未提交代码已升级READ wire v6并接Child偏移读取、Fabric租约命令和取消guard；生产cached注册/Parent发布/后台回收尚未实现。Storage286 passed/1 ignored。详见[新Offer与命令记录](./urma-region-offer-and-lease-commands.md)。

## 2026-10-19 后续 P3b 更新

cached 注册生产任务、descriptor/token 保存及 Parent 内部发布/租约完成适配已接通；补 peer generation 快照，防止注册等待后绑定复用的 lane ID。Storage 293 passed/1 ignored，两种 Client 构建通过。生产 cached 配置尚未开放，必须先完成独立回收、shutdown 在停止 worker 前清理和 Storage 文件实例/完成范围关联。详见 [P3b 实施记录](./urma-cached-registration-and-parent.md)；本文件此前“尚未实现”与计数为对应批次的历史记录。

## 2026-10-19 后续 P3c 更新

独立 idle/unlink/注册预算压力回收与 shutdown 顺序已接通；Storage GC 无 Fabric 回调或等待。Storage 300 passed/1 ignored。生产 cached 配置仍未启用，Storage 实例/完成范围与实际 server policy、磁盘压力治理尚待接入。详见 [回收与 shutdown 实施记录](./urma-cache-maintenance-and-shutdown.md)；本文件此前的未完成项为当时批次记录。

## 2026-10-19 后续 P4a 更新

普通 Task 创建/删除/打开快照的内部协调已接，快照返回 FD 与固定窗口内完成 Piece，GC 不等待 native；Storage 307 passed/1 ignored。写入 FD/文件代次与完成 claim、blocking pwrite 取消排空及 Persistent 硬链接尚未接入，生产 cached 仍关闭。详见 [Storage 文件快照记录](./urma-storage-file-snapshot.md)；此前未完成项为对应批次记录。

## 2026-10-19 后续 P4b 更新

P4a 已随代码 `ab7382b`、文档 `88c8fea` 提交，未 push。后续未提交改动已迁移普通 Task 的 Source/TCP Parent/RM READ 写入到文件实例与下载 claim，实际 blocking writer 持有范围许可；Storage 313 passed/1 ignored。cached 仍关闭，Persistent/hardlink、旧入口与实际 policy 待接。详见 [写入实例与 claim 记录](./urma-piece-write-instance-and-claim.md)；此前未完成项对应当时批次。
