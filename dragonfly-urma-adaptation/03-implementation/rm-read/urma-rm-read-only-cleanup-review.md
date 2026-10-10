# RM READ-only 代码清理评估

日期：2026-10-10。审查分支 `urma-read-source-workers`，代码 HEAD `c9326af`。本轮先提交 source worker 修复，再做静态调用链与逐模块清理评估；尚未执行代码删除或改变协议。

## 结论与目标

当前实现是 RM READ 与 SEND/RECV 共存：有 READ 配置时 runtime 不创建旧窗口池并拒绝旧数据 WR；无 READ 配置时仍启动旧数据面。产品入口、配置、命令、CQE 路由与 Storage 消费因而保留大量双模式代码。

建议本分支最终只保留 **RM READ bulk + TCP 控制/发现 + 正常 TCP 下载 fallback**。SEND/RECV A/B 使用历史提交或独立实验分支。清理可以由产品入口沿依赖链向下推进，无须新增 Storage GC 回调、Region Cache 或 task 级注册缓存。

READ wire 保持 DFUR v5；用于 TCP Piece endpoint 发现的 DFUR v4 envelope/Capability DTO 在第一轮保留。发现版本和数据面版本是两个契约，不一起改号。

## 审查范围

对 `dragonfly-client-storage/src/urma` 全部模块及 native shim 的类型/API、数据 WR 入口、CQE 路由和关闭依赖做了盘点；向上追踪 storage client/server、dfdaemon 下载器与三类 Piece、配置验证、Linux Storage 消费、指标及构建。指定 B7 工具主要是 Python/C，检查了 YAML overlay、实验配置字段、验证 profile 与 C shim 离线测试的关联。URMA 核心加 client/server 约三万行，含大量测试；这个数字不是可删行数，也不是逐行缺陷审查已经完成的声明。

主要证据入口（相对当前代码仓库）：

- `dragonfly-client/src/resource/piece.rs:563`：按 READ 配置选择 lease 或旧窗口流；READ 失败现在直接交回 TCP fallback，旁边“落回 legacy”注释已过期。
- `dragonfly-client/src/resource/piece_downloader.rs:69`：两个客户端缓存、两套下载接口与 Fabric 启动选择。
- `dragonfly-client-storage/src/server/urma.rs:332`：按配置选 runtime；`:771` 根据版本转入 READ/旧 session。
- `dragonfly-client-storage/src/urma/runtime.rs:638`：READ 不创建旧池；`:1537` poll 按模式分支。
- `dragonfly-client-storage/src/urma/fabric.rs:480`：注册量 accessor 按旧 BufferPoolConfig 计算，READ 模式也使用此配置。
- `dragonfly-client-config/src/dfdaemon.rs:1276`：READ 仍受旧 TX/RX slot 预算校验约束。
- `dragonfly-client-storage/src/urma/ffi/shim.c:465`：当前 Jetty 创建要求 send/recv JFC、JFR depth 等原生资源；READ post 本身也使用 send WR 接口。

## 逐模块处置清单

下表“删除”表示 READ-only 产品入口收敛之后可移除的候选，不表示现在无人调用。

| 模块 | 当前作用 | 清理方向 |
|---|---|---|
| `urma/mod.rs` | 模块装配及公共导出 | 移除旧模块/lease 导出，清理整模块 dead_code 抑制和未接生产的过期注释 |
| `urma/read.rs` | READ 范围规划、切片和 accepted WR 记账 | 保留。`ReadRegion` 是地址范围 DTO，不是被放弃的 Region Cache |
| `urma/read_protocol.rs` | v5 frame、身份、双方状态机与 tombstones | 保留身份/代次、长度、终态和取消校验；不借清理升级 wire |
| `urma/read_control.rs` | READ handshake、reader/writer、transfer 路由 | 保留；旧 dispatcher 删除后无需抽象出通用 dispatcher |
| `urma/read_session.rs` | Child READ/发布与 Parent offer/撤权/终态 | 保留；改正历史 gated 注释；保留 drain、publish、recycle 阶段 |
| `urma/read_owner.rs` | source/destination 同一预算与生命周期 registry | 保留；quarantine 和 verified retirement 是安全边界 |
| `urma/read_owners.rs` | bundle、CQE context 路由与 registry/native 适配 | 保留；Source/WorkerSource/Child 三种持有者当前均有效 |
| `urma/read_child_owner.rs` | native destination/import/WR 与 CPU lease 生命周期 | 保留；无引用的 `NativeChild::new` 可删除，测试专用便捷入口可 cfg(test)；不删除 ChildResources 测试注入能力 |
| `urma/read_source_owner.rs` | unregister permit、独立 revoke proof、阶段化清理 | 保留；同步 owner 和 worker 共用清理进度，不能合并成无证明的 Drop 释放 |
| `urma/read_source_workers.rs` | worker 本地 native source、任务和 orphan 清理 | 保留 `sourceWorkers=0` 对照及 1–16 worker；保留新退出竞态/重试修复 |
| `urma/read_wr_credit.rs` | 全局 JFS/per-peer READ credit | 保留。与 `credit.rs` 的旧 RX credit 不是同一资源 |
| `urma/read_buffer_pool.rs` | destination 注册池、闲置注册预算与 close 失败保留 | 保留。删 `buffer.rs` 不等于删 READ destination pool |
| `urma/read_session_harness.rs` | 双进程真机 READ harness，ignore test | 保留并更新构造参数；不能把真机门禁改成离线通过 |
| `urma/session.rs` | SEND/RECV session、transfer 和窗口协议 | 旧 client/server 断开后删除整模块及其专用测试 |
| `urma/control.rs` | 旧 transfer dispatcher | 删除；READ 使用 `read_control.rs` |
| `urma/buffer.rs` | 旧 TX/RX 64KiB slot 池、窗口 lease 与 recycle | 删除主体；READ 当前借用其 slot_size 推导 entry 数，先迁移独立预算粒度常量，数值先保持 64KiB |
| `urma/credit.rs` | shared-JFR RX 静态/借用 credit 与 admission | 删除；READ 保留 `read_wr_credit.rs` |
| `urma/transfer.rs` | SEND_IMM transfer/chunk token 与 RX waiter 表 | 删除；READ context 和 transfer identity 另有实现 |
| `urma/target.rs` | remote source 判别、旧 routing-token 表和 peer retirement | 混合。先解除 completion/runtime 中旧 remote RX 路由依赖，再删 RX registry；保留实际 native target 生命周期，不整文件盲删 |
| `urma/lane.rs` | RM/TpType/descriptor、Jetty、PeerTarget，以及旧 post/credits | 保留类型、descriptor、import、READ target 借用、退休/close；删 WrToken/OperationType/PeerSendCredits、SEND/RECV post 和窗口依赖 |
| `urma/completion.rs` | READ poll 与旧 outstanding/RX router/endpoint flush | 收敛到 READ CQE 和 endpoint lifecycle。删除旧 slot/token、SEND/RECV waiter、RX source classification；保留 flush identity/armed 验证、error/suspend/unknown CQE 处理、整批排空行为 |
| `urma/runtime.rs` | 全部 native 树、可选 READ 状态和旧 buffer pool | READ 成为唯一数据状态，取消 Disabled/Active 模式切换和旧池/recycle/post 分支；保留单 owner、peer 代次、worker 存活、rollback、pool close 与 fail-closed shutdown |
| `urma/fabric.rs` | shared runtime、owner loop、异步命令与 TX/RX admission | 删除旧窗口命令/operation handle、RX/TX permit、required waiter、旧启动构造器；保留 bounded command、READ 命令、oneshot/watch、readiness 和 shutdown；PeerTargetConfig 按实际 READ caller 收敛 |
| `urma/rendezvous.rs` | 旧数据 frame + TCP capability discovery | 保留 MAGIC、发现 wire/advertisement、CapabilityRegistry、RM/TP 能力；迁移/保留 discovery 后删旧 Connect/Request/RecvPosted/Done 等数据 frame |
| `urma/error.rs` | 公共/native 错误、详细 import 诊断 | 保留；旧调用链删除后按引用缩减旧 sequence/post_call 等字段，不能删除 READ 拒绝/BUSY 和 import errno 信息 |
| `urma/ffi/mod.rs` | raw handle、CQE DTO 和旧 post wrappers | 保留 Runtime/JFC/Segment/Jetty/Target/WR 及 close/data；删 plain SEND/SEND_IMM/RECV 与 post-list wrappers，最后按引用缩减字段 |
| `urma/ffi/read.rs` | READ import、destination 创建和 post | 保留，仍依赖通用 SegmentHandle/JettyHandle；不能删 `urma_post_jetty_send_wr` 的 native 调用 |
| `urma/ffi/read/source.rs` | exact-Piece backing、注册、SourceContext 与显式撤权释放 | 保留 mapped/reader backing、context refs 和两阶段释放；不把 fail-closed Drop 改成自动 free |
| `urma/ffi/shim.c` / `.h` | 共同原生树和 SEND/RECV/READ ABI | 删除 `dfurma_post_send*` / `dfurma_post_recv*` 及专用 list helper；保留 READ 所用 arena/acquire/return/complete、Segment、token、Jetty/JFR/JFC、import 与 close。纯旧 segment_create 导出可删，共享 create_impl 仍用于 READ destination |

### 产品和 Storage 外围

| 文件/范围 | 清理方向 |
|---|---|
| `storage/client/urma.rs` | 先迁出 `discover` 与必要公共错误映射，然后删除 UrmaClient、UrmaStreamReader、旧 receive failpoint/profile 和窗口消费 |
| `storage/client/urma_read.rs` | 保留 READ client、session 缓存、retained children 和 armed lease。不与其他重构一起改 cancellation ownership |
| `storage/server/urma.rs` | 删除 SEND 深度/窗口/required waiter、serve_transfer/handle_piece 和 v4 数据 session；保留 listener/admission、三类 Piece metadata/source、mmap/reader、token 分配、READ parent 与 retained source 清理。source-open helper 可改接 kind/taskId，解除旧 CommonPieceRequest 的 chunk 字段依赖 |
| `client/resource/piece_downloader.rs` | 单一 READ client cache 和 lease API；保留 discovery TTL、parent penalty/BUSY、singleflight、失败 Fabric 退休和 TCP fallback；`Piece::new` 已直接创建 lease downloader，通用工厂中的旧 URMA stream 分支和 trait impl 可移除；保留 TCP/QUIC 的 Downloader trait 本身 |
| `client/resource/piece.rs` | 三类 Piece 都只尝试 READ lease；删除 old stream write 分支及误导注释，保持原 Piece claim/完整范围 TCP fallback |
| `storage/lib.rs` | 删除三类 old registered-window finish 和 transport-only 消费；保留 READ lease finish/CRC metadata commit/notify 和常规 TCP 路径 |
| `storage/content_linux.rs` | 删除 write_*_from_urma_stream 和旧 pipeline；保留 read lease pwrite/CRC、两个 blocking task join、recycle 顺序、pwrite admission、writeback、map_* source；`write_all_vectored_at` 也被 READ 使用，保留其 partial-write 测试 |
| `storage/content.rs` | 保留 MappedPiece，更新 SEND window 注释为 source backing |
| `storage/server/tcp.rs`、`client/bin/dfdaemon/main.rs` | 保留 TCP capability discovery、registry 发布/撤回、可选 URMA startup 与 TCP/QUIC 服务容错；修改 READ 配置缺失的启用语义 |
| `config/dfdaemon.rs` | 消除无 READ 配置即启动 SEND/RECV 的模式选择；保留 device/EID/tag/TP/port/timeout/mmap/concurrent transfer、READ budget/WR/storage-write/worker/provider gate |
| `metric/lib.rs` | 引用归零后删除旧 RX 状态/anomaly/credit 与 TX/RX pressure collector；READ 下停止按旧池配置报告实际注册量，先明确记录 READ 配置预算，新增实时统计另行保证包含 destination pool retained 与 quarantine |
| `storage/build.rs`、Cargo feature | 保留 `urma` Linux build/bindgen/liburma；`urma-test-failpoints` 是否还有 READ 测试用途按删后引用判断，不整体取消 C shim 测试或改编译工具链 |
| `storage/tests/urma_read_shim_test.c` | 保留并更新 ABI；真实 shim + provider doubles 覆盖失败/不确定注册、post、撤权和引用；删 SEND/RECV 导出后仍应编译运行 |
| B7 工具 | READ case 不再依赖旧 TX/RX 参数；旧 transport-only/SEND profile 随实验分支保留，不让清理后的 READ case 继续展示无效 pipeline/postListSize 旋钮 |

## 配置和 wire 收敛原则

1. READ-only 不自动把 `providerRevocationValidated` 设为 true。只有 Parent 发布受其门禁控制；Child READ 配置及 Fabric 就绪条件要分别保留。
2. 建议保持 `read: Option<...>` 的 YAML 兼容入口：没有 READ 配置时不启动 URMA bulk，走 TCP；显式配置 READ 才开启 READ runtime。不要继续隐式进入 SEND/RECV，也不要默默替用户开启注册或 provider 授权。
3. `maxRegisteredBytes`、`txRegisteredBytes`、`maxInflightChunks`、`pipelineDepth`、`peerGuaranteedRxCredits` 属于旧数据面。第一批先断开语义和验证，旧字段可暂时显式接受并提示不再生效，后续再删解析字段/示例/B7 overlay；避免 serde 忽略未知字段后用户误以为它们仍控制 READ。
4. `postListSize` 当前还穿过 READ lane 创建及 runtime 上限。先把 lane config 与 READ batch/JFS 上限分开，确认所有实际使用点后才删除或迁移此字段，不能直接按名字归入旧参数。
5. READ 的 entries 当前由旧 slot_size 间接推导；迁出常量后保持现有粒度和预算结果，不在清理中顺便引入 entry-budget 新策略。
6. v4 discovery 的 `port/read_port` 先保持编码；`read_port=0` 代表该 Parent 没有 READ，Child 直接退回 TCP。将发现协议全面迁移 v5 属于另一个需要双方兼容的改动。

## 建议实施批次

从 `c9326af` 创建独立清理分支，保留此源工作线程池分支作为回归/性能对照。

### 第一批：产品入口与配置只走 READ

- 迁出 discover，保留 v4 发现及 v5 lane/transfer。
- 收敛 downloader 两套缓存/API；Piece 三类下载只用 READ lease。
- server 仅接受 READ lane，明确拒绝旧 bulk version；无 read 配置则禁用 URMA bulk。
- 断开旧配置的 startup/验证/指标语义，保留 provider gate 和 TCP fallback。

此批仍可暂时保留底层旧模块以减小单次删除跨度，但不再从产品进入。

### 第二批：删除旧 session 和窗口消费链

- 删除 session/control/credit/transfer 的旧路径与 client/Storage stream API。
- 删 server 的 SEND 转换/填窗/计时及旧传输字段。
- 保留 mmap/reader source、CRC/pwrite join 与 TCP 内容消费。

### 第三批：收敛 Fabric/runtime/completion/lane

- 删旧命令与 admission，再删 buffer 池及 recycle notifier。
- 把 READ state 设为唯一数据状态；entry 粒度迁出 buffer 模块。
- 精简 target RX registry、WR token、SEND/RECV outstanding 表；保留 native target/import refs、READ context route 和 endpoint flush 验证。
- 保留 `sourceWorkers=0` 同步基线与 worker 模式。取消掉无 SEND 用户的“共享 SEND/READ capacity”历史注释。

### 第四批：native ABI、警告和维护面

- 删除纯 SEND/RECV Rust/C wrappers 和 list structs/fields；重新生成 bindgen。
- JFR/recv JFC 暂时保留：当前 Jetty 创建和 API 有硬依赖，不能把“无 RECV WR”推导为“可删 JFR”。进一步缩减原生深度/资源须单独核对部署栈并真机验证。
- 删除按调用链归零的指标/failpoint；清理整模块 allow(dead_code)、B1/B2/B4/未接入生产等注释。
- 测试专用便捷方法 cfg(test)；真正无引用 API 删除。保留通用测试注入 trait，不把 owner 生命周期压成几个布尔值。

不建议第一轮批量重命名全部 `read_*` 文件、合并 wire/control/native 模块，或调整线程模型；这些会扩大 diff，难以核对删除是否改变安全语义。

## 评估时的验证与风险边界

- 基线为 `c9326af`：Storage **338 passed、1 ignored**；Client URMA/default 编译已通过。当前轮只做评估，没有新增代码测试。
- 每批检查默认构建、URMA 构建；保留 READ wire、预算/late completion、worker/orphan、失败/撤权、destination pool 和 Storage partial-write 测试。删掉旧数据面测试后总数下降合理，不能拿基线用例数量当通过门槛。
- 增补行为测试：无 READ 配置、缺 provider 发布门禁、Parent 不支持 READ、旧 lane version 拒绝、三类 Piece 的 READ 成功/BUSY/失败到 TCP。对失败 fallback 验证 blocking Storage 消费已结束或 backing 被保留。
- native ABI 清理后运行 `urma_read_shim_test.c`；确认未误删 READ post 使用的 send WR 接口和 lifecycle CQE 字段。
- 后续真机继续验证 v5 两端、source worker 与 READ 并行、取消/断连、shutdown；本轮离线清理不证明并发、撤权或吞吐。
- 已知未闭环：oneshot 发送成功后消费前取消的交接窗口、Parent 本地 lane close 对远端 stale capability 的证据、已发布/不确定 source 的故障退出保留。应单独修复或验证；代码删除不能充当这些门禁已经解决。

## 2026-10-10：RM READ-only 清理实施完成

- 从 `c9326af` 建立独立分支 `urma-rm-read-only-cleanup`；清理代码已提交 `dba17f4`，配套文档随本轮提交，未 push。源工作线程池基线保留供比较。
- 生产 bulk 仅走 RM READ：三类 Piece 共用 READ lease 消费；无 READ 配置、Parent 无 READ advertisement 或传输失败走原 TCP fallback，保持 Piece claim 与整段覆盖语义。
- TCP discovery 从旧 `client/urma.rs` 拆到 `client/urma_discovery.rs`。DFUR v4 discovery/Error/Capability 编码保持，旧 advertisement 没有 read_port 时仍识别为无 READ；bulk listener 仅接受 v5 READ。v4 SEND/RECV lane frame 被拒绝。
- 删除旧 client/session/control/credit/buffer/target/transfer、Storage registered-window stream API、SEND server、Fabric 窗口命令和 RX admission、completion 的 SEND/RX ownership 表、lane 的 SEND/RECV WR/token/credit，以及 C/Rust SEND/RECV post/list ABI。共享 framing 中零引用的 Piece/window DTO 同步删除；独立未接入生产的 `read.rs` 原型删除，生产 READ protocol/Child owner 保留。
- Runtime 必须带 ReadRuntimeConfig；READ entry 预算保持 64 KiB 会计粒度，解除对旧窗口 pool/slot 的依赖。保留 sourceWorkers=0 同步基线及 1–16 worker 模式、destination pool、预算、target/import 引用、CQE 原生身份、整批 CQE 排空、endpoint flush 与 shutdown 保留。
- `maxRegisteredBytes`、`txRegisteredBytes`、`maxInflightChunks`、`postListSize`、`pipelineDepth`、`peerGuaranteedRxCredits` 作为弃用配置接受并在 adapter 启动时警告，数值不参与 READ 启动验证或资源分配。READ 配置不缺省开启，providerRevocationValidated 不自动置真；门禁为 false 不发布 Parent，但 Child 可使用 READ。
- 删除只服务旧窗口池的指标、transport-only stream failpoint 与 `urma-test-failpoints` feature；去掉人工模块级 dead_code 屏蔽与过期 gated 注释，测试辅助接口明确 cfg(test)。Parent READ 从未消费的 upload limiter 参数一并移除，不改变基线 READ 限速行为。
- 原生 Jetty/JFR、recv JFC 仍保留；READ 继续通过 `urma_post_jetty_send_wr` 提交 READ opcode。未改变原生 endpoint 深度、线程模型、硬件撤权证明或共享 token 实现。
- 离线 C shim 基线在 source release 释放 token 的旧断言处同样失败。修正测试为 runtime 共享 token 生命周期，增加两个 source 共用 token、引用未清时禁止 runtime close、token free 失败保持 runtime/context 并可重试的测试；12 组通过。实现的共享 token 行为没有修改。

### 最终验证

| 检查 | 结果 |
|---|---|
| Storage：`cargo test -p dragonfly-client-storage --features urma --offline --lib` | **227 passed、1 ignored**；ignored 为真机 memory-to-memory harness |
| Client：`cargo test -p dragonfly-client --features urma --offline --lib resource::piece_downloader::urma::tests` | **8 passed**，覆盖退避、BUSY、恢复与 per-parent 初始化 |
| Config：`cargo test -p dragonfly-client-config --offline urma_config_tests` | **5 passed**，包含弃用参数不再阻塞或隐式开启 READ |
| Client 启用/禁用 URMA 的 offline cargo check | 两种构建通过，无 warning |
| C shim：实际 shim + provider doubles | **12 组通过**，无需打开设备 |
| `cargo fmt --all --check` / `git diff --check` | 通过 |
| 旧 stream/window/credit/post ABI、旧指标/failpoint 引用检查 | 产品仓库零引用 |

测试数量下降来自删除旧 SEND/RECV 和 detached READ 原型用例；READ owner/worker/orphan/lease/pool/protocol、Storage CRC/partial-write 与 TCP 控制面仍运行。增加旧 v4 advertisement 的 no-READ fallback、v4 legacy lane 拒绝和共享 Fabric 的 READ budget/worker 配置不一致拒绝检查，保留并补全 flush native identity/armed/完成关闭门禁测试。

### 后续边界与迁移

- 本轮未访问真机；离线通过不证明 provider 并发、stale capability 撤权、性能收益或所有三类 Piece 的跨节点 fallback 故障门禁。
- oneshot 发送成功后消费前取消的交接窗口继续未闭环；source 注册、撤权不确定与 shutdown 超时继续保留身份和 native backing。没有引入 Region Cache 或 Storage GC 集成。
- B7 工具仍保留历史 SEND/RECV 分支实验配置，本轮未改工具仓库。运行本清理分支时应以 `urma.read` 预算和 maxOutstandingPerPeer 为实际旋钮；旧 postListSize/pipelineDepth/maxInflightChunks 只会生成弃用警告。历史 `--features urma-test-failpoints` 命令须留在原实验分支，本分支使用 `--features urma`；不能将历史 SEND transport-only profile 当作本分支 READ 性能证据。
