# RM READ-only 整体代码 Review（2026-10-10）

## 范围和结论

- 清理代码：`dba17f4`，分支 `urma-rm-read-only-cleanup`；比较基线 `c9326af`。
- 清理说明/台账已提交：`f23198b`（文档仓库）。未 push。
- 检查产品 Piece 入口、discovery/cache/fallback、v5 lane、Parent source 注册与撤权、source worker、Child READ/CQE、destination pool/lease、Storage 消费及 native shutdown。
- 发现 4 项需要修复的问题，均在清理前基线已存在。本次未确认清理引入的新回归。清理的离线构建/测试通过不能替代失败路径审查。
- 本轮只审查并进行一次临时失败注入；没有修改生产代码，也未访问真机。

下列路径相对于 `/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read`，行号以 `dba17f4` 为准。

## R1 — P1：destination 关闭失败会丢失句柄，并提前释放预算

位置：`dragonfly-client-storage/src/urma/read_child_owner.rs:182`、`:347`、`:648`；`urma/ffi/mod.rs:308`、`:337`。

`release_local` 按值消费 SegmentHandle，pool 无法容纳或 buffer 状态不确定时调用 `buffer.close()`。native unregister 失败后返回错误，局部 SegmentHandle 随即 Drop；Drop 再次 close 仍失败时，C 层保留注册内存，但 Rust 已没有可重试的句柄。

两条入口都有相同缺口：普通 close_buffer 先 `self.local.take()`；已发布 lease 的 recycle_lease 先 `self.published.take()`。失败之后，下一轮 ordinary reap 看到 local/published 已空，会生成 VerifiedRetirement 并释放预算，即使 native Segment 仍活着。持续失败会导致未计入预算的注册内存累积，并阻止 runtime 完整关闭。

离线复现：临时令现有 Mock 的 close_lease 返回一次错误；完成两个 READ、publish lease、retire owner 后调用 recycle_lease，第一次确实返回 Err；随后 ordinary reap 应保持 Pending，实际返回 `Ok(true)`。单测 `review_failed_lease_close_must_preserve_owner` 失败，日志 `/tmp/urma-review-lease-close.log`。临时改动已完全还原。该测试直接证明失败后保护状态丢失；持续 native 失败的内存保留依据 C shim 的 `dfurma_segment_delete` 实现，未声称真机复现。

建议：关闭 API 在失败时归还 handle；关闭成功或转交 pool 之前，owner 始终持有 local/lease。只在最终成功时移除字段及释放预算。普通 destination、published lease 两条路径都要覆盖。

## R2 — P1：Child 的握手和控制等待没有 deadline，TCP fallback 可能无法触发

位置：`dragonfly-client-storage/src/client/urma_read.rs:403`、`:438`；`dragonfly-client-storage/src/urma/read_session.rs:333`、`:460`；`dragonfly-client-storage/src/server/urma.rs:642`、`:753`。

transferTimeout 只实际约束部分 READ 驱动和 cancel 等待；lane connect/handshake、Child 等待 SegmentOffer、等待 Done 都直接 await。lane 初始化还持有同一 parent 的 session mutex。

具体触发不需要恶意 peer：Parent 在 Piece metadata/source open/注册失败时直接返回，ReadTransferControl Drop 只删除本地 route/tombstone，没有通知 Child；Child 会停在等待 SegmentOffer。Parent 撤权失败后同样没有 Done 或 lane abort，Child 会停在等待 Done。只要控制 lane 仍活着，这些等待没有 transferTimeout deadline；握手卡住还会阻塞同 parent 的其他 Piece。产品入口等待 READ attempt 返回之后才执行 TCP fallback，因此无法按配置及时回退。

建议：从 lane 初始化到 transfer terminal 使用明确的绝对 deadline；timeout 必须进入有 owner/stage 信息的 cleanup 路径。Parent 发布前失败要有明确的 transfer 终止通知或 lane abort，不能只丢弃 route。不要给整个 future 简单套 timeout 后直接丢弃，否则会扩大 R4 的资源交接问题。

## R3 — P2：Parent 正常终结阶段撤权失败，没有进入 retained source 重试台账

位置：`dragonfly-client-storage/src/server/urma.rs:753`，对比 `:713`、`:766`；`dragonfly-client-storage/src/urma/read_session.rs:1037`。

publish_and_wait_read_done 的失败分支会登记 retained_source 并 abort lane；后续 revoke_and_finish 则消费 parent 和 PendingSourceRevoke，任何 unregister/release 错误只返回 Error。调用方直接 `?`，没有保存 source_id，也没有 abort lane。外层只记录 Piece-local error 后继续处理其他 transfer。

native owner 和预算虽然保留，但 cleanup_retained_read_sources 只遍历外部台账，该 source 不在其中；worker orphan tracker 也只处理未交付的注册结果，不覆盖已发布 source 的撤权失败。因此一次瞬时 unregister 错误可能永久占用 source budget/peer，且 shutdown 无法满足完整退休门禁。R2 还会使当前 Child 等待 Done。

建议：终结阶段返回带 source_id 和撤权阶段的失败结果，或使用统一 source lifecycle guard；仅在 source 完全释放后解除保留。失败登记重试并终止对应 lane；区分 unregister 未成功与已 unregister、尚未 release 的阶段，避免重复无依据的操作。

## R4 — P2：取消后的资源结果交接仍有缺口，默认同步 source 路径也没有 orphan 处理

位置：`dragonfly-client-storage/src/urma/runtime.rs:832`；`dragonfly-client-storage/src/urma/fabric.rs:686`、`:732`；`dragonfly-client-storage/src/urma/read_child_owner.rs:590`。

sourceWorkers=0 时注册完成后直接忽略 reply.send 结果；接收 future 已取消时，注册成功的 source 留在 registry，但调用方拿不到 ID，且没有进入 worker 模式的 orphan cleanup。

Child publish lease 也忽略 reply.send 结果。owner 已将 buffer 放入 published，接收端取消后无人获得 span/owner 交接；ordinary reap 明确因 published 非空保持 Pending，正常 lane close/shutdown 无法自动回收这个未消费的 lease。CreateLane/CreateReadChild 的资源返回也缺少统一取消交接处理。worker 模式已有 send 失败处理，但 send 成功后接收 future 丢弃、调用方尚未记录 ID 的窗口仍未闭合。

建议：对确定没有交付的结果立即按资源类型退休或回收；对成功发送但未确认消费采用明确 claim/ack 或带清理能力的交接 guard。已交付给 Storage 的 lease 必须继续保留到消费者退出，不能以超时推断安全回收。同步和 worker source 应共用交接策略。

## 已核对的生命周期边界

- 正常已交付的 destination lease 会阻止 ordinary reap；Storage 使用中的 lease 不会仅因 shutdown 就被回收。
- pending/uncertain READ WR 保留路由和资源，直到 CQE/独立证据满足退休；删除旧 SEND completion 表没有取消 READ 的 gate。
- pool.close_all 在 native close 失败时保留 handle；R1 出现在 owner 的 pool bypass 路径，需要沿用这种保留语义。
- source worker 原生对象留在各自 worker；跨线程传递的是 backing、身份和结果；完成快照和 orphan 重试基线修复保留。
- providerRevocationValidated 仍是外部部署证明，未自动开启；共享 token/native refcounts 语义未修改。
- discovery 有 timeout；无 READ capability/config 的普通 TCP fallback 仍可用。R2 是已进入 READ 后的等待缺口。

## 修复顺序与验证边界

先 R1，再完成 R3/R4 的 owner 交接和阶段保留，随后补 R2 的完整 deadline 与发布前错误终结；deadline 修复可以同时推进，但不得绕过资源保留。

清理提交已有验证：Storage 227 passed/1 ignored、Client 策略 8 passed、配置 5 passed、C shim 12 组、两种 Client 构建及 fmt/diff 通过。本轮没有重复全部测试；只针对 R1 做预期失败复现，已还原工作区。R2–R4 是可从控制流确定的缺口，硬件不是修复的前提；provider 并发、安全撤权、性能和跨节点故障测试仍需真机。

## 后续修复状态（2026-10-10）

用户授权修复后，R1–R4 已在 `urma-rm-read-only-cleanup` 落实并提交 `7613714`。新增 7 个故障/取消回归用例，Storage 234 passed、1 ignored，Client 策略 8 passed，两种构建通过。实施说明与具体边界见 [生命周期修复](./urma-rm-read-lifecycle-fixes.md)。上文行号和问题描述保留为 `dba17f4` 的历史审查记录。
