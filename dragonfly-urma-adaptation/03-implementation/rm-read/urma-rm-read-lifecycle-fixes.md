# RM READ 生命周期 Review 修复（2026-10-10）

## 状态

基于清理提交 `dba17f4`，分支 `urma-rm-read-only-cleanup`，落实 [整体 Review](./urma-rm-read-only-code-review.md) 的 R1–R4。修复代码已提交 `7613714`，配套文档随本轮提交，未 push。没有改动 Dragonfly 的 Storage GC，也没有引入 Region Cache。

## R1：关闭失败保留 handle 和预算

- ChildResources.close_lease 的失败结果归还 `(lease, error)`；ChildOwner.recycle_lease 重新存回 published。
- NativeChild.release_local 关闭失败时归还 SegmentHandle；close_buffer 和创建期间 import rollback 都重新保存 local。
- extract_lease 读取 span 失败时归还 local，避免提前丢弃注册内存。
- 未完成 native close 时不生成 VerifiedRetirement，不释放 READ budget；普通 reap 不再绕过失败的已发布 lease。
- 新回归测试验证 close_lease 失败后 ordinary reap 保持 Pending、预算仍为 8 bytes，再次 recycle 成功才退休。

## R4：取消时的资源交接

- 新增 read_handoff：资源结果携带 ResourceGuard；只有 receiver.claim 才解除结果交接的 guard。接收端在 send 前或 send 后、claim 前取消，都触发清理。
- 覆盖 CreateLane、CreateReadChild、PublishReadChildLease 和 RegisterReadSource；sourceWorkers=0 与 worker 模式共用 ResourceReply。
- claim 后由 transfer guard 接管 Child；guard 跨越 READ、lease publish、ReadDone/Done，最终随 PublishedChildLease 交给 client。client 构造 Storage lease 后解除这段 transfer guard。
- lane 初始化有 guard；缓存 lane 最后一个引用的 Drop 也提交退休请求，覆盖 close 任务被取消的情况。
- 已进入 Storage 消费的 UrmaReadPieceLease 仍保留原有 fail-closed Drop 语义。仅在调用 recycle（消费者已退出）后，才启用失败/取消后的后台回收 guard。
- Runtime 为被放弃的 Child 增加有上限的清理重试；同步 source 的已知成功、未发布结果也进入现有 orphan 重试。重试失败保留 native handle/预算，最多 3 次后停止并记录日志。
- 不确定注册和已经发布、缺少 adapter 撤权证明的 source 不允许自动释放。Parent tracker 覆盖生产发布路径；无 tracker 的 harness 保守保留已发布 source。
- 已经完成退休的精确 owner generation 可重复 cleanup，解决 native release 成功但调用方取消、没有接收到成功回复的情况。
- Fabric shutdown 排空阶段继续处理取消/生命周期命令，并拒绝新业务请求；不会因为进入 shutdown 就回收 Storage 正在读取的 lease。

## R3：Parent source 台账和撤权重试

- ParentSourceSession 认领注册结果时立即记录 source ID；正常撤权和 release 都成功后才从台账移除。
- session/终结阶段失败或取消时，source guard 保留台账并 abort lane；覆盖 unregister、release 和正常 transfer 的取消窗口。
- Parent lane 退出后，通过原有 providerRevocationValidated 门禁进行清理，最多尝试 3 次，失败仍登记 ID。SourceOwner 保存已成功的 unregister 阶段，release 失败后的重试不会重新调用已成功的 native unregister。
- cleanup batch 自身也有 guard：任务取消时恢复尚未完全释放的 ID，并合并新台账条目；已释放的 ID 不被晚到的取消事件重新创建。
- server shutdown 在停止 connection 任务之后处理已登记 source；不把 EOF、timeout、ReadDone 或 lane retirement 请求单独作为撤权证明。

## R2：deadline 和发布前失败终结

- Client 从 lane acquisition 开始建立一个绝对 deadline，覆盖 session mutex、TCP connect、Connect/Connected、native create/connect，以及 Piece READ 的全部正常阶段。
- Child 的 BufferReady、SegmentOffer、destination admission、READ 驱动、lease drain/publish、ReadDone 和 Done 使用同一 deadline；timeout 走已有 owner/stage 清理，或由资源交接 guard 接管未交付结果。
- cooperative cancel/清理使用最多 1 秒的额外 grace；client.close 也有最多 1 秒的等待上限，未完成清理继续由 owner 保留。
- Parent serve_read_transfer 全流程受 transferTimeout 约束，覆盖 source open/注册/等待/撤权；任何发布前错误或超时都会 abort lane，通知 Child 失败，允许 TCP fallback。
- retained source 每次清理尝试有 timeout；异步等待超时不能中断已执行的 native 调用，也不会推导 native 已经关闭。

## 验证

| 检查 | 结果 |
|---|---|
| Storage 完整离线测试，启用 URMA | **234 passed、1 ignored** |
| 最后一次修改后的 Storage URMA 用例复核 | **123 passed、1 ignored** |
| Client URMA cache/fallback 策略 | **8 passed** |
| Client 启用 URMA 的 offline cargo check | 通过，无 warning |
| Client 默认构建的 offline cargo check | 通过，无 warning |
| cargo fmt --all --check / git diff --check | 通过 |

新增 7 个测试，覆盖 lease close 失败保留、send 前/后取消及 claim、不含资源的错误回复、控制等待超时后继续 cancel、握手无回复超时、source 台账失败保留/防止重新创建、cleanup batch 取消恢复未释放 ID。既有 source unregister/release 失败分阶段测试、worker 完成/orphan 重试、READ CQE/flush/lease/pool 及 Storage CRC/写入用例继续通过。

首次受限环境运行中，4 个原有 TCP 测试因禁止本地监听失败；已在允许本机监听的执行环境重跑完整套件并通过。ignored 仍为需要 URMA 设备的 memory-to-memory harness。

日志：`/tmp/urma-fix-storage-final.log`、`/tmp/urma-fix-urma-final.log`、`/tmp/urma-fix-client-tests.log`、`/tmp/urma-fix-client-check.log`、`/tmp/urma-fix-default-check.log`。

## 尚需真机验证

未验证 provider 并发注册、stale token 撤权、400 Gbps 性能或跨节点故障恢复。provider 持续失败/卡住时仍可能保留资源并无法完成 runtime shutdown；当前修复确保不以超时替代退休证据，不提前释放 native 内存或预算。
