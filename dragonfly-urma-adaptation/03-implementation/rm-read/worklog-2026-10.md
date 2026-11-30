# RM READ 10 月实现台账

## 2026-10-10：Piece Region 按需注册与共享租约原型

### 版本与决策

- 代码库：`/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read`。
- 分支：`urma-read-piece-region`；实现提交：`c9a7411`（`feat(urma): 按需缓存 Piece Region 与共享读取租约`）。
- 基线：`90660ca`（READ 完成通知与主机侧耗时观测）。
- 用户已接受同一 task 的读取授权；Piece 继续作为调度、校验和写盘单位。此前因 exact-Piece 硬件权限边界暂停多 Piece 注册的决定，在此候选分支按上述授权前提调整。原生 token 确实可访问整个 Region，软件 offset 校验不缩小硬件能力。
- AgentENV 的 parent 整体文件 mmap/注册与 Region 复用方向相近；本实现选择有预算的按需连续 Piece Region，避免几百 GiB 文件整体注册。没有加入注册线程池，也没有 Child import 缓存。

### 实现范围

- `regionPieces` 默认 1；2–64 启用 Region 缓存，`maxRegions` 默认 64。
- 已完成且连续的磁盘 Piece 分组；邻片不可用立即退回当前 Piece，不等待全 task 完成。
- 缓存按 task kind/ID、device/inode/file length、范围定位；命中复用注册，空闲 Region 可按 LRU 淘汰。
- 多 Child 共用 source，传输租约按 Parent 本地 peer/代次与 wire identity 隔离；source 实际注册预算计一次，peer 活跃租约另行限额。
- DFUR READ 升至 v6，offer 区分 Segment 长度、Piece 长度与 remote offset；两端须同时升级。
- 正常完成释放 lease；idle 淘汰才撤权。异常注册、撤权、丢失回复或未证实 drain 保留 backing 和预算。
- Storage 映射持有 task/kind 共享 GC 许可；GC 先关闭 Region 准入并撤销 idle 注册，活跃或不确定 source 使删除延期。延期时不计回收字节、不删除 scheduler 记录。
- 新增 Region 命中、注册次数相关事件、注册耗时与缓存快照字段；外部 B7 汇总未更新。

配置、生命周期与限制见 [Piece Region 原型说明](./urma-read-piece-region.md)。

### 验证与证据边界

| 检查 | 结果 |
|---|---|
| Storage 全库、URMA feature、offline | 342 passed、0 failed、1 ignored |
| Region 配置默认值、解析与边界 | 1 passed |
| Client 启用 URMA / 未启用 URMA 编译 | 均通过 |
| 格式与 diff 空白检查 | 均通过 |

覆盖共享 lease、跨 Child identity 碰撞、旧 session 清理、丢失回复保留、预算、LRU 与淘汰状态、READ 偏移、协议往返、连续范围选择、inode 替换，以及三种 task 的 GC 延期/释放后删除。

本次没有真机 run ID、节点拓扑、完整下载吞吐或硬件撤权结果。测试证明离线状态机与集成编译，不证明 Provider 契约或性能收益。测试输出当时位于 `/tmp/region-tests-final.log`、`/tmp/region-config-tests.log`、`/tmp/region-client-check.log`、`/tmp/region-default-check.log`；临时路径不作为永久实验归档。

### 下一步

1. 真机验证 v6 两端、非零偏移 READ、多个 Child 共享、取消/断连、淘汰撤权、GC 和 shutdown。强制 abort 的活跃 lease 仍可能保留资源到进程退出。
2. 同一环境/workload 对照 `regionPieces=1/4/8/16`，分别采集冷下载、重复读取、随机读取、首片延迟、注册次数/耗时、命中率、注册字节峰值与完整下载吞吐。
3. 按 [性能文档约定](../../04-performance/README.md)先建立环境快照，再登记 [RM READ 模式页](../../04-performance/rm-read.md)。不将本次离线实现登记为真机性能结果。

## 2026-10-10：从基线实现 source 工作线程池

- 用户在 Region 生命周期审查后优先选择较少侵入 Dragonfly 的并发方案。
- 新分支 `urma-read-source-workers`，基于 `90660ca`，实现提交 `4b9ad80`；没有合入 `c9a7411` 的 Region/GC 改动。
- Parent source 注册、导出、unregister/release 转到所属 worker，owner 保留预算、peer 生命周期和 READ post/poll；默认 `sourceWorkers: 0`，1–16 显式开启。
- native source 留在 worker，使用受限 context 存活引用和原子计数；不把整个 Runtime 声明为 Send/Sync。
- 加入排队预算、晚到注册结果、丢失回复、重复清理、worker 退出与有界 shutdown 的处理；Fabric 出错后禁止晚到 source 重新发布。
- 详细设计、配置、观测字段、基线仍需验证的撤权前提及真机对照见 [source 工作线程池原型](./urma-read-source-workers.md)。本条是离线实现记录，没有真机 run/吞吐结论。

- 本次离线验证：Storage 334 passed、1 ignored；配置 1 passed；Client 启用/禁用 URMA 编译及格式/diff 检查通过。

## 2026-10-10：source 工作线程池 review 修复

- 基于代码提交 `4b9ad80`；修复提交 `c9326af`。
- 修复 worker 退出与完成队列排空的竞态，防止真实完成或准确退休凭证被误判 lost。
- owner 接管发送失败的注册结果，内部清理结果明确回传；确定未发布的 source 最多尝试三次清理，100/500 ms 退避。重试耗尽、worker 丢失和注册不确定保留资源与身份。
- 内部清理及重试计入 owner/shutdown 推进条件，不增加 Storage GC 或 Piece 协议耦合。
- 新增四项回归；Storage 338 passed、1 ignored，Client 启用/禁用 URMA 编译与格式/diff 检查通过。无真机结果。
- 发送成功后接收者消费前取消的交接窗口尚待单独设计；详见 [source 工作线程池原型](./urma-read-source-workers.md)。

## 2026-10-10：提交 worker 修复，评估 RM READ-only 清理

- 用户要求先提交修复，再过一遍 URMA 相关代码并评估清理；代码已提交 `c9326af`，配套文档提交 `e775562`，未 push。
- 本轮仅进行静态调用链/模块盘点，代码保持已提交状态；评估文档尚未提交。
- 当前仍有双模式产品入口及 SEND/RECV session、窗口池、RX credit、旧 Storage stream 路径。建议按产品入口/配置 → 旧 session/Storage → Fabric/runtime/CQE → native ABI/维护面分四批清理，在独立分支实施。
- READ 使用的 mmap/reader source、destination pool、READ WR credit、target/import refs、Jetty/JFR/JFC、endpoint flush、独立撤权证明和失败保留不能按旧路径一并删除。v4 TCP discovery 与 v5 READ lane 分开保留契约。
- 查到 READ 仍受旧 TX/RX 预算验证约束，注册量 accessor/指标仍来自未创建的旧窗口池配置；列入首批语义收敛。
- 完整模块/外围/API 清单、配置迁移、测试和真机边界见 [RM READ-only 清理评估](./urma-rm-read-only-cleanup-review.md)。本轮没有新增测试或性能结论，沿用修复提交的 338 passed、1 ignored 验证基线。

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

## 2026-10-10：清理提交后的 RM READ 整体 Review

- 代码清理提交 `dba17f4`；清理说明/状态/台账提交 `f23198b`，均未 push。
- 复核产品入口、fallback、Parent/Child 生命周期、worker、pool、native 和 shutdown，记录 4 项问题：P1 destination close 失败丢失 handle/预算提前退休，P1 Child 握手/Offer/Done 无 deadline；P2 Parent 撤权失败未登记 retained source，P2 取消后的 source/lease 结果交接缺口。均已确认存在于 `c9326af` 基线，未确认本次清理新增回归。
- 通过临时失败注入复现 destination lease close 返回 Err 后普通 reap 仍错误返回 `Ok(true)`；日志 `/tmp/urma-review-lease-close.log`，临时测试代码已还原。其余项依据静态控制流，不要求先拿到真机才能修复。
- 本轮只 review，没有修改生产代码；细节和修复顺序见 [整体代码 Review](./urma-rm-read-only-code-review.md)。

## 2026-10-10：修复整体 Review 的 R1–R4

- 根据用户“修吧”落实四项修复：destination close 失败归还 handle；资源回复/transfer/lane 的取消 guard；Parent 注册即登记、失败保留与撤权阶段重试；Child 从 lane acquisition 到 terminal 的绝对 deadline，Parent 发布前错误/超时主动 abort lane。
- cleanup batch 取消恢复未释放 source，shutdown 继续处理生命周期命令，精确 owner generation 完成退休后可重复 cleanup。sourceWorkers=0 和 worker 模式共用交接处理；不确定 source 和 Storage 消费中的 lease 继续 fail closed。未侵入 Storage GC/引入 Region。
- 新增 7 个回归测试；Storage 完整套件 234 passed、1 ignored，最后修改后 URMA 用例复核 123 passed、1 ignored；Client 策略 8 passed，两种构建无 warning，fmt/diff 通过。首次受限运行的 TCP bind 失败已通过允许本地监听的重跑解决。
- 修复代码已提交 `7613714`，配套文档随本轮提交，未 push；修复设计、验证和真机边界见 [生命周期修复](./urma-rm-read-lifecycle-fixes.md)。

## 2026-10-10：提交生命周期修复并 Review 文件结构

- 修复代码提交 `7613714`，实施文档提交 `25b25ca`，均未 push。
- 审查 URMA 全部 Rust 模块、native shim 职责和 Storage client/server/downloader 接入。识别 owner 单复数与 session/transfer 命名歧义、wire/FSM/dispatcher 混合、destination policy/native 混合，以及 source 文件内共用 Child orphan retry 的位置问题。
- 建议第一批命名/helper 和明确职责拆分，第二批收敛 Parent source tracker、Fabric owner loop 与 Runtime 编排；共用 retry 调度不等于统一授权证明，Storage 消费中的 lease 不能进入自动回收。
- 本轮只新增结构评估与状态/台账，没有修改生产代码，没有重复完整测试。全文件命名表、证据与实施顺序见 [结构 Review](./urma-rm-read-structure-review.md)。

## 2026-10-10：按限定两批实施 READ-only 结构整理

- 第一批完成四个模块重命名：read_owner → read_registry，read_owners → read_table，read_buffer_pool → destination_pool，read_wr_credit → wr_admission；原有类型和算法保留。
- 第二批 read_session 拆为 read_transfer/child、parent，单 Piece 类型改为 ChildTransfer、ParentTransfer；共用小 helper 在 mod.rs，测试随职责搬移，harness 名称/入口不变。同步 client/server/native 内部路径引用。
- 没有执行其它结构建议，未改变协议、provider gate、预算、native 线程归属、Storage 消费/回收或日志字段。逐段 token 比对确认核心实现无变化，原有测试/helper 未减少。
- Storage 234 passed、1 ignored，Client 策略 8 passed，Client 两种 feature check 无 warning，最终 Storage lib tests 编译和 fmt/diff 通过；未访问真机。代码已提交 `442a057`，配套文档随本轮提交，未 push。详见 [结构 Review 实施记录](./urma-rm-read-structure-review.md)。

## 2026-10-10：按确认目录布局归组 RM READ（历史试作，已回滚）

- 基于 `442a057`，将 registry/table/source/source_workers/destination/pool/wr_admission/protocol/control/transfer 统一归入 urma/read；根目录资源结果交接改为 resource_handoff，ffi/read.rs 改为 ffi/read/mod.rs。其它根模块保留，没有进一步职责或语义重构。
- 移动真机 harness 到 read/transfer，同步完整 test name、自启动 --exact 入口和文件内命令；保留测试函数名及 ignored 门禁。
- 必要模块路径/可见性调整，14 个搬移文件逐个比对仅路径/注释/入口差异；预算、native 线程归属、授权及 Storage 消费边界不变。
- Storage 234 passed、1 ignored，Client 策略 8 passed，两种 Client feature check 无 warning，fmt/diff 通过。该目录搬移当时未提交；用户于 2026-10-12 确认已回滚、暂不执行，当前使用原平铺布局及 harness 入口。见 [结构 Review](./urma-rm-read-structure-review.md)。

## 2026-10-12：过时注释复核与修正

- 按实际代码 `442a057` 检查 URMA/FFI/client/server 相关注释；上轮未提交的 read 目录搬移已由用户自行回滚并明确暂不执行，本轮不恢复搬移。
- 修正 idle registered pool、owner charge 与 pool charge、Source token reference/runtime token 生命周期、Rejected rollback、lease recycle 返回错误/CPU 不可变借用、retained Child await 一秒 deadline 等说明；移除缺少样本范围的固定 token allocation 成本断言。
- 10 个文件仅注释变化，非注释 token 与 HEAD 一致，fmt/diff 通过；不重复执行纯注释无需的回归。注释修正代码已提交 `a324d2c`，配套文档随本轮提交，未 push。详见 [结构 Review](./urma-rm-read-structure-review.md)。

## 2026-10-12：记录社区 PR 前的埋点清理提醒

- 用户明确要求：后续提出向社区/上游提交 PR 时，助手必须主动提醒删除我们额外加入的日志与数据埋点。
- 在 status.md 开头记录此约定及 Rust/native shim 的阶段计时、统计字段、实验日志和辅助采集代码范围；当前仅记录提醒，没有删除埋点或修改代码。

## 2026-10-12：移除 metadata_generation 的测试式偏移

- UrmaReadClient::download_piece 将 metadata_generation 从 u64::from(transfer_id) + 100 改为 u64::from(transfer_id)，并明确注释：当前没有独立元数据版本，该字段跟随 transfer ID，不校验 Storage 元数据新鲜度。
- 保留 DFUR v5 字段及完整 identity 校验；Parent 仍沿用 Child identity，不要求值与 transfer_id 的算术关系。测试中的任意非零 generation 样本保留，以覆盖协议接受不同非零值。未引入元数据版本状态机、独立计数器或目录搬移。
- 现有 READ protocol 11 passed、control 4 passed；fmt/diff 通过。日志 /tmp/urma-metadata-generation-tests.log 与 /tmp/urma-metadata-generation-control-tests.log。未访问真机；代码已提交 `5698e5b`，配套文档随本轮提交，未 push。

## 2026-10-14：将默认预算落为 32 GiB

- 用户确认每台 ≥128 GiB，要求按每任务 16 个 Piece 并发估算，并将 16/8/8/4/4 GiB、512 MiB 的建议翻倍。代码原先仍是 16/8/8/4/4/2 MiB，本轮默认改为 total 32 GiB、source/destination 各 16 GiB、per-peer 各 8 GiB、quarantine 1 GiB。
- 仅改六个默认预算函数，修正 64 KiB 会计粒度注释；在原默认配置测试覆盖 Rust Default/YAML 缺省两条路径。保持 download.concurrentPieceCount=8 与其它传输参数、门禁不变。
- Config URMA 测试 5 passed，Storage Runtime 测试 5 passed，Client URMA offline check 无 warning，fmt/diff 通过；未真机或满容量验证。预算代码提交 `f4453bf`，此前 metadata_generation 修正单独提交 `5698e5b`；配套文档与此前 PR 提醒随本轮提交，未 push。未跟踪的 AgentEnv 对比文档不纳入本轮提交。见 [默认预算调整](./urma-rm-read-budget-defaults.md)。

## 2026-10-14：默认整 Piece READ，provider 受限时分块

- maxReadSize 默认改为 u32::MAX B，保留非零和 wire 可表示范围；显式较小配置仍生效。配置层拒绝 0/超过 u32 的容量，不增加 0/auto wire 语义。
- Runtime provider READ 上限通过 startup probe 复制到 Fabric；Client/Parent/harness 广告前 clamp，现有协商/Offer/driver 统一使用软件和两端 provider 上限。Child 本地校验也使用实际广告上限；无 native handle 跨线程、ABI 或 DFUR v5 变化。
- 新增离线 driver 用例覆盖 16/32/64/128 MiB、非对称 provider、尾余量和显式配置，验证实际 WR 分块与完成计数。Config 6 passed，URMA 相关 124 passed/1 ignored，Client 策略 8 passed，URMA Client check 无 warning，fmt/diff 通过。
- 未真机或性能验证；实现代码已提交 `aedd863`，配套文档随本轮提交，未 push。未跟踪的 AgentEnv 对比文档保留。见 [自动 READ WR 大小](./urma-rm-read-auto-wr-size.md)。

## 2026-10-14：补 Storage 排队观测并审查多节点并发

- 用户接受先补观测：新增 digest_blocking_queue_ns / pwrite_blocking_queue_ns，分别从 blocking 提交到 worker 开始；pwrite_admission_ns保持独立，pwrite_calls使用实际helper次数。无新逐WR日志或生命周期变化，B7汇总字段未扩展。
- 审查1→7/7→1：支持多lane，进程共享owner/endpoint/JFS/CQ、预算和Storage；连接与每lane transfer默认分别受64限制。发现per-peer共享WR默认8，耗尽按Rejected→Piece失败/隔离→fallback处理，不是可等待背压；CC16或分块Piece存在触发条件。仅校正配置注释，未改行为。
- content_linux 25 passed，Client URMA check无warning，fmt/diff通过；未真机。观测代码于 2026-10-15 提交 `4d77738`，配套文档随本轮提交，未 push。用户要求社区PR前移除实验埋点仍适用。见 [多节点与Storage观测](./urma-rm-read-multi-peer-review.md)。

## 2026-10-14：修复共享WR额度背压，拆分Piece窗口

- 用户授权修额度不足失败，并指出默认8保守：共享额度改64，新增每Piece窗口默认8；Runtime使用独立窗口校验Child，JFS实际容量裁剪peer额度。
- 本地容量不足返回Blocked，0/partial batch不隔离，不消耗已知阻塞时的WR身份；匹配CQE归还permit后通知等待Piece，包括跨peer全局额度。driver按accepted_bytes续传，0提交不自通知/忙循环，deadline与生命周期仍有效。
- 新增8个Storage回归覆盖16Piece/8credits、跨peer唤醒、partial/zero post、取消/drain/shutdown、低JFS深度；配置测试覆盖两个窗口独立和范围。最终Storage243 passed/1 ignored，Config7 passed，Client策略8 passed，两种check无warning，fmt/diff通过。早期fixture中JFC深度与模拟设备不一致已修正，未改变真实JFC校验。
- 此前Storage观测修改保留并经过完整回归；未改DFUR/nativeABI/GC/注册线程默认，未真机验证。B7仍覆盖peer256/read1MiB，新Piece窗口overlay未同步。代码于 2026-10-15 提交 `d79c69c`，配套文档随本轮提交，未 push。详见 [WR credit背压](./urma-rm-read-wr-backpressure.md)。

## 2026-10-15：同步 B7 READ-only 配置及真机用例（尚未提交）

- 工具仓库 `dragonfly-urma-tools/urma-b7` 的 read profile 改为 `urma-rm-read-only-cleanup`；READ 用例误用其它 profile 时明确报错。历史 RM/RC checkout 保留。
- READ overlay 对齐代码 `d79c69c`：total/source/destination 32/16/16 GiB、per-peer 各8 GiB、quarantine 1 GiB、共享WR64、Piece窗口8、sourceWorkers=0、maxReadSize软件上限4294967295B。显式覆盖源 YAML 旧值，不再注入 SEND/RECV 弃用参数；旧64MiB/CC16小预算 case 补 per-peer 各2 GiB。
- 新增9个case：32/64MiB Piece × CC1/16自动READ大小；32MiB/CC16/read4MiB下共享credit1/8背压；相同默认基线下sourceWorkers1/2/4。workers0复用自动32MiB/CC16基线。均为1GiB、预热1次、测量3次，历史case保留。
- B7阶段汇总与归因表加入CRC/pwrite blocking线程池排队字段，旧日志缺字段不算零耗时样本；README记录执行顺序和参数。用例不自动注入取消/断连/shutdown，尚不覆盖长时间大文件或8节点稳定性。
- 本地工具测试128 passed，diff检查通过；未连接真机、未修改历史provider PASS记录、未提交或push。真机执行前仍需核对目标栈、inventory和二进制；注册探针后再开启产品线程池对照。

## 2026-10-16：SEND/RECV控制、统一注册缓存与公共库架构提案

- 用户暂停真机测试，与SE沟通后提出控制消息采用SEND/RECV、注册粒度可配置、接受Storage GC集成，并评估Dragonfly/AgentENV共用Rust库。
- 根据后续确认，将file视为Region覆盖整个文件的特例，用户配置收敛为piece/cached和单注册范围上限；小文件完整稳定时整体注册，大文件按需有界Region，未完成范围退到可用Piece。配置和API尚为草案。
- 文档放在02-architecture，记录控制RECV/队列额度、共享lease、预算、GC退休/撤权、公共库与项目适配器边界、分步实施及验证门禁；补入口和旧架构顶部的后续方向提示，历史源码比较保留。
- 本轮仅文档，未修改业务代码或开展测试、未提交或push。见[公共库与注册缓存方案](../../02-architecture/dragonfly-agentenv-urma-shared-library-design.md)。

## 2026-10-19：登记workers补测并规划后续架构实施

- 按用户要求记录005轮workers0/1/2/4。source pin恢复到约1ms；吞吐5495.9/5272.1/5842.9/6813.9MiB/s，READenv67.37/65.48/58.49/55.26ms；成功128/128包含warmup32、measured96，fallback0。worker1接近0，2/4改善供给和控制推进；当前仍保留workers默认0。
- 明确toREAD是首次Piece尝试之前，发现/lane/本片注册在其后，前导波动不能直接算为worker收益；driver耗时不是纯硬件READ，first-to-last rate不是链路吞吐。
- 新建部分环境记录并逐行关联模式台账；保存用户粘贴汇总，不杜撰远端SHA、设备栈、实际绑核或独立内容校验。旧binary/环境慢态不与005合并作严格A/B。见[RM READ数据](../../04-performance/rm-read.md)。
- 根据10月16日提案制定P0–P7计划：接口→source/lease→cache→范围与Offer→GC→控制SEND/RECV→公共库→AgentENV。实现前收敛协议/队列/预算契约，cached需GC门禁后才生产启用，保留piece及线程池基线。见[实施计划](./urma-shared-library-implementation-plan.md)。
- 本轮仅文档和证据归档；未改业务代码、未创建实施分支、未运行真机、未提交或push。

## 2026-10-19：收窄抽库范围并开始P1a

- 用户明确不希望为了公共库预先抽很多公共东西，授权开始在Dragonfly实施。修订提案/计划：当前只做必要内部职责边界，不提前设计公共API/通用后端/crate，P6/P7延后为可选评估。
- 创建 `urma-cached-source`，基于d79c69c；新增具体SourceLease并接入Parent现有Piece路径。合并guard/身份/暴露状态，注册不确定不允许发布，发送Offer前切换保留策略，验证Child排空后才允许撤权，完整source/session/transfer/metadata/generation绑定，native释放后再解除guard。
- 仍为逐Piece/TCP/DFURv5，物理source由原owner/worker持有；未实现共享注册、cached配置、GC新接口或SEND/RECV。下一步继续P1/P2，不把租约首批描述成完整缓存方案。
- Storage248 passed/1 ignored，5个新增资源生命周期回归；Client两种构建无warning，fmt/diff通过。首次沙箱4个TCP测试被socket权限阻挡，允许本地socket后重跑完整通过。无真机；代码已提交 `114c96a`，配套文档随本轮提交，未push。详见[SourceLease首批](./urma-source-lease-implementation.md)。

## 2026-10-19：提交P1a后继续P1b

- 按用户要求提交首批SourceLease：代码 `114c96a`，文档/计划/性能台账 `d8947ab`，未push。粘贴summary的CRLF规范为LF后通过提交检查，正文数据不变。
- 后续在ReadOwnerRegistry拆分Source物理预算与peer租约：物理ID使用内部id0作用域，租约以source+序号标识并记录peer代次和使用字节；现有同步/worker的逐Piece准入自动创建初始租约，失败在native前回滚物理预留。
- 单peer drain不退休其它活跃peer持有的source，peer代次复用按租约而非物理ID判断；释放lease不归还物理字节。额外lease存在时同步reap/worker派发均在native调用前拒绝，原Piece初始租约只随已证明的native安全释放结束。
- 新增8个回归，Storage256 passed/1 ignored、Client两种构建无warning、fmt/diff通过。修复完整回归发现的quarantine错误优先级变化并重跑。未真机。
- 本批尚未提交；生产仍逐Piece，缓存key、内容generation、跨transfer共享、GC与SEND/RECV继续待做。详见[SourceLease后续记账](./urma-source-lease-implementation.md)。

## 2026-10-19：独立GC/Cache方案与P2a基础（尚未提交）

- 按用户确认调整方案：Storage正常删除，URMA独立保活/异步退休；请求先取得当前文件实例再查缓存，GC不调用Fabric、不等待native。旧同步GC屏障被替代，保留同inode不可覆盖和磁盘回收延迟约束。
- 已将同FD取得dev/inode并创建mmap、FD保活、offset携带接入现有Parent mmap路径；三类Task删除后重建的旧映射保活与新身份隔离已离线验证。
- 实现固定Piece对齐窗口和不重叠范围选择器：1–5后只新增6，未完成范围不注册，Registering/Retiring作为占位输入；选择器尚未接生产single-flight/缓存。
- 新增9个回归，Storage265 passed/0 failed/1 ignored，两种Client构建无warning，fmt/diff通过。初次4个既有TCP测试因沙箱socket权限失败，放开本地socket后完整重跑通过。未真机、未提交、未push。
- 当前生产仍逐Piece/TCP/DFUR v5；后台unlink检测、缓存共享租约、新Offer/配置和范围算法生产接入待下一批完成。详见[独立GC/Cache方案与本批实现](./urma-independent-gc-cache.md)。

## 2026-10-19：P2b注册缓存owner核心与worker交接（尚未提交）

- 实现私有ReadSourceCache：固定范围原子预留、同范围watch合并、所有中间/失败状态占位，首请求消失不取消注册。物理/peer预算继续复用原注册表，绑定注册表identity防止错表释放。
- 共享lease绑定peer代次和完整传输identity，发布前取消释放本lease，发布后保留并关闭新准入；最后peer drain不自动退休共享Source。已有其它peer仍可完成，native调用前检查所有租约。
- 接ReadOwners worker attach/reject/退休/清理及shutdown；失败/Pending/错证明保留范围和FD，晚到成功不重新Ready。owner规划使用打开时的长度快照，不执行文件系统调用。
- 新增14个无硬件回归，Storage279 passed/0 failed/1 ignored，两种Client offline构建无warning，fmt/diff通过。未真机、未提交、未push。
- 本批没有接生产cached Fabric命令、descriptor/token结果扇出、新Offer、取消guard、缓存配置或后台扫描；当前仍逐Piece/TCP/DFUR v5。详见[缓存核心实施记录](./urma-source-cache-implementation.md)。

## 2026-10-19：提交缓存基础并继续接入

按用户要求提交P1b/P2a/P2b代码 `e9bdc2d`：物理/peer记账、文件实例保活、范围选择、缓存owner核心和worker交接。Storage279 passed/1 ignored，两种构建通过；未push。配套文档随本次提交。下一批继续Fabric命令、Region Offer与取消guard，当前仍逐Piece/TCP/DFUR v5，未启用生产cached。

## 2026-10-19：提交基础后继续P3a（后续改动尚未提交）

- 已按用户要求提交基础代码 `e9bdc2d`、文档 `521fbc7`，均未push。
- 后续READ升级v6：Offer新增Segment相对source_offset与piece_length，Child导入Region但按Piece分配/完成；补范围/溢出检查，明确拒绝v5。Discovery仍v4，TCP控制保持。
- 新增Fabric/Runtime cached lease acquire/expose/release命令和ResourceReply/guard交接；发布前丢失只释放本租约，暴露后保留；释放回复丢失的旧guard不能影响新lease。新命令尚未被Parent调用。
- 新增7个无硬件回归，Storage286 passed/0 failed/1 ignored，两种Client构建无warning、fmt/diff通过；未真机。后续改动尚未提交。
- 尚未接cached注册、descriptor/token保存/扇出、Parent缓存发布与后台淘汰，生产仍逐Piece，未开放cached配置。详见[Region Offer与租约命令](./urma-region-offer-and-lease-commands.md)。

## 2026-10-19：P3b cached 注册与 Parent 适配（尚未提交）

- 接通缓存持有的同步/worker 注册任务、同 FD 映射、descriptor/token 保存后发布 Ready；首请求丢失不取消共享注册，结果丢失保留 ownerless reservation。
- Parent 内部可发布 Region 中的单 Piece，正常/取消完成仅释放本次租约；不进入某条 lane 的独占物理 Source 清理台账。补注册等待前 peer generation 快照，防止 lane ID 复用误绑定。
- 私有完成状态改用 FinishSource/PendingSourceCompletion；READ 仍 v6，TCP 保持。Storage **293 passed/0 failed/1 ignored**，两种 Client offline check 无 warning，fmt/diff 通过；无真机或性能结论。
- 生产仍逐 Piece，未开放 cached 配置。下一批先做独立回收和 shutdown 在停止 worker 前清理，再审计 Storage 文件实例/完成范围，最后接配置与实际 server policy。
- 代码基线 `e9bdc2d`、文档 `521fbc7`；P3a/P3b 尚未提交、未 push。详见 [cached 注册与 Parent 记录](./urma-cached-registration-and-parent.md)。

## 2026-10-19：独立缓存回收与 shutdown（P3c，尚未提交）

- 增加独立有界 FD scanner、空闲/已 unlink Region 退休、预算压力下单项 LRU 退休；Storage GC 无回调、无等待。缓存非空且空闲时定时 park，新命令立即 unpark，避免固定等待延迟。
- 自动清理只接明确成功注册、已退休且全部租约/操作排空的 Source，并校验 providerRevocationValidated。不确定注册保留；普通清理失败有界重试，预算直到 native 安全释放才返回。
- shutdown 改为清理缓存与晚到注册后才停止/join workers，未清空 owner/lifecycle 不报成功。内部 idle 420s、扫描 1s，暂未开放配置。
- Storage **300 passed/0 failed/1 ignored**，两种 Client 构建无 warning，fmt/diff 通过，无真机。下一步是 Storage 文件实例/完成范围与 server policy；磁盘压力检测及占盘治理仍待接入。
- 基线代码 `e9bdc2d`、文档 `521fbc7`；P3a/P3b/P3c 尚未提交、未 push。详见 [回收与 shutdown 实施记录](./urma-cache-maintenance-and-shutdown.md)。

## 2026-10-19：普通 Task 文件生命周期与读取快照（P4a，尚未提交）

- 增加普通 Task 创建/删除/快照的 per-Task gate 和取消安全交接；快照返回即解除 guard，GC 不等待 Fabric/native。metadata/content 用内部 Arc 支持后台生命周期操作。
- 新内容发布清理残余 file/Piece/cache，包含 prepare 的 provisional metadata；完成内容缺失/几何变化拒绝重建，普通 create 改 create_new，Task metadata 删除失败保留内容。
- 新内部快照返回同一打开实例的 FD、Piece 与目标固定窗口完成范围，每批最多 256 个 Piece ID，不按大 Task 全量扫描。Persistent/hardlink 尚未接入。
- 新增 7 个无硬件回归，Storage **307 passed/0 failed/1 ignored**；两种 Client 构建无 warning、fmt/diff 通过。没有真机，P3a–P4a 未提交、未 push。
- 生产 cached 仍关闭。下一步先补写入 FD/文件代次和完成 claim 校验、blocking pwrite 取消后排空，再接 server policy；详见 [Storage 快照记录](./urma-storage-file-snapshot.md)。

## 2026-10-19：提交 P3a–P4a 后继续写入侧

按用户要求提交代码 `ab7382b`：READ v6 Region Offer、cached 注册与 Parent 内部适配、独立回收/shutdown、普通 Task 文件生命周期与读取快照。Storage 307 passed/1 ignored，两种 Client 构建无 warning，fmt/diff 通过。配套文档随本批提交，均未 push。生产 cached 仍未启用；下一批处理写入实例/下载身份与完成提交，以及取消后的 blocking pwrite 排空。此前“未提交”为当时批次记录。

## 2026-10-19：提交后继续普通 Task 写入实例与 claim（P4b，尚未提交）

- 已按要求提交 P3a–P4a：代码 `ab7382b`、文档 `88c8fea`，均未 push。
- 后续将普通 Source/TCP Parent/RM READ 迁到 PieceWriteTicket：开始时捕获 FD/claim，完成时比较当前 inode、原子校验 claim；GC 清理旧 claim，迟到旧提交/Drop 不影响新 Task。
- stream/RM pwrite 实际 closure 持有文件范围许可，取消不提前允许重试；补 pending capture 和 Ticket Drop 所有权，保留既有观测字段。普通等待者超时只结束等待，孤立 metadata 清理与 claim 选举/完成原子协调。
- 新增 6 个无硬件回归，Storage **313 passed/0 failed/1 ignored**，两种 Client 构建无 warning，fmt/diff 通过。未真机，后续改动尚未提交。
- cached 配置仍关闭；Persistent/hardlink、旧入口约束、实际 Parent policy 与磁盘压力治理待接。详见 [写入实例与 claim 记录](./urma-piece-write-instance-and-claim.md)。

## 2026-10-19：按最小范围审查收敛并接通完整文件 Cached

- 用户确认原 Dragonfly 可能存在的 Storage 问题本轮不修；撤出未提交 PieceWriteTicket/Claim/写入许可，以及已提交的 TaskFileLifecycle、create/GC 行为改造。保留已有接口语义，不扩展 Persistent 或公共库。
- Parent 生产路径接 `read.registration.mode: piece/cached`，默认 piece、maxRegionBytes 默认 1 GiB。普通文件 miss 要求全文件 Piece 编号/范围齐全、完成且在磁盘；Range 请求的 finished_at 不等于全文件完成。未完成文件继续原 Piece 路径。
- 小文件整体注册，大文件固定 Piece 对齐窗口。lookup-only miss 不占位、不注册；命中复用 Segment 和单传输租约，不再次全量检查 Piece。首次请求其它未缓存窗口仍检查全文件。
- 移除专用 unlink/fstat scanner，保留 idle 420s、预算压力 LRU、注销失败保留和 shutdown。GC 不调用 Fabric；被缓存 FD 持有的 inode 磁盘空间可能延迟释放。
- Storage **305 passed/0 failed/1 ignored**，Config **47 passed**；Client 启用/禁用 URMA offline check 无 warning，fmt/diff 通过。没有真机/吞吐结论。本轮尚未提交，未 push。
- 详见 [完整文件 Cached 记录](./urma-completed-file-cache.md)。P4a/P4b 旧通过数对应当时实现，不作为本轮必要性证据。

## 2026-10-19：B7 完整文件 Cached 测试支持

- 按用户要求支持 `urmaRead.registration.mode/maxRegionBytes` 的校验和 YAML leaf overlay，原 READ case 强制 piece 防止旧 YAML 污染。READ profile 默认 expectedBranch 更新为 `urma-cached-source`。
- 新增 Piece/整文件/256 MiB Region 三组 1 GiB、Piece32 MiB、cc16 对照。Parent 先完整下载，warmup/sample 各为独立 Task，测试文件内共享，不冒充跨批次热缓存。
- Parent 完成日志附 Source 身份（无 token）；Cached case 逐 Task 验证 32 Piece 使用 1/4 个 Source。身份缺失或仍走 Piece 路径直接报验证失败。B7/monitor/attribution 支持 Cached 完成日志和不同 Source/额外共享 Piece 计数，缓存租约完成不算物理注销。
- 保留工具目录原有未提交的 READ lane 与 fanout attribution 修正。工具 **137 个离线回归通过**，prepare dry-run、JSON、diff 检查通过。未连接真机、未跑性能，本批未提交。详见 [完整文件 Cached 记录](./urma-completed-file-cache.md)。

## 2026-10-19：提交完整普通文件 Cached 与 B7 配套

按用户要求创建本地提交：Dragonfly `ab28840`、工具 `596640b`，本轮文档随本次提交；均未 push。Storage 305 passed/1 ignored、Config 47 passed，B7 137 tests passed，URMA/默认构建检查通过。此前“未提交”是当时批次状态。

确认 B7 queue 流程：每个 run 只启动一组 Parent/Child dfdaemon；Parent 先预热所有批次的完整文件，之后启动 Child，依次运行 1 warmup + 3 sample，每次 dfget 独立但 daemon 不重启；结束使用本轮 PID/config 身份校验后 SIGTERM 停止。每批使用不同 TaskID，Cached 复用发生在同文件跨 Piece，而不是跨批次纯热缓存。

## 2026-10-19：首次 Cached 真机运行后的接线修复（代码 `5d443c3` / B7 `098b77d`）

用户回报整文件 Cached warmup 失败：B7 按 Task 校验 cachedPieces=0，原始日志汇总实际出现 1 条 Cached READ 完成、0 条租约完成，以及 32 次 TCP fallback；未进入 measured samples。源码确认两个接线遗漏，不以此结果推断性能：

- 生产 serve_read_transfer 调用 Piece 专用 revoke_and_finish，Cached 没有 source_lease，必然返回 Parent source lease missing，未正常发送 Done。改用统一 ParentTransfer.finish，按实际 cached_lease 分派完成；两个具体完成方法改为私有，Cached 模拟正常/取消回归和已有专用 harness 都使用统一入口。
- Parent 完成日志没有显式 task_id，B7 的 filter_task_scoped_log 仅按 task_id 过滤，导致原始 Cached 完成记录未进入复用证据。补齐完成/租约完成日志的 task_id，保留严格 Source 复用校验。
- attribution 在没有 sample 日志时将 warmup 当作 legacy sample，现排除显式 warmup/sample 后再选择 legacy。B7 repo 校验已由工具提交 a96a5c4 加入 urma-cached-source，本轮补对应别名回归，不覆盖库存路径。

验证：Cached 模拟回归通过；Storage 串行 **305 passed/1 ignored**；Client URMA check 通过；B7 **138 tests passed**。首次并行全量有一个未修改的 owner wake 时延断言失败，串行原断言通过，未放宽阈值。修复已提交：代码 `5d443c3`、B7 `098b77d`，均未 push，未再次真机验证。需两端同步重新构建，并使用新 run-id 重新 prepare/run；旧 warmup 失败不能作为吞吐数据，也不能仅修改 manifest 判通过。

## 2026-10-19：登记三组注册策略真机结果与 SEND/RECV 开工边界

- 按用户要求转录 Piece `read-registration-piece32-cc16-001`、整文件 `read-cached-file-piece32-cc16-002`、256 MiB Region `read-cached-region256-piece32-cc16-001`；完整表格见 [性能台账](../../04-performance/rm-read.md)。这是用户摘要，不是助手真机执行；实际部署 hash、manifest/evidence 尚未归档。
- 三组 128/128、fallback 0；measured 96 Piece 的整文件/Region 分别用 3/12 个 Source、租约结束均 96。aggregate 5452.7/5442.7/5922.4 MiB/s；首片后区间均约 82 ms、pwrite envelope 约 86 ms。256 MiB headline 较 Piece +8.6%，但前导和分布有变化，不认定稳定吞吐收益，不改默认 Piece。
- 确认现有 B7 fanout 为各 Child 生成不同 Task tag，不能作为同文件跨 Child Source 共享证据。待补同 Task 双 Child及中断、容量淘汰/关停、未完成/Range/短尾边界；仅验证 Cache 新职责。
- 建议允许进入 SEND/RECV 控制设计与实现，保留 TCP 基线、固定注册策略做 A/B；不把旧 Storage 问题、公共库或更多性能 sweep 作为开工前置。此轮仅登记文档与计划，未修改代码、未新增远端测试、未开始 SEND/RECV 编码。文档尚未提交。


## 2026-10-19：先实现 SEND/RECV 控制通道（尚未提交）

- 用户授权“先改控制层 SEND/RECV，后面一起测”。新增可选 `controlTransport: sendrecv` / `controlBytes: 16MiB`，默认 TCP；独立 Jetty/收发 CQ 与 132 KiB 注册 Buffer，全部 native 操作继续在 Fabric owner。
- 复用既有 READ 帧/分发/状态机，4 KiB 分包、代次/序号及有限重排、有界接收和单 SEND 在途；TCP 仅握手与 EOF watchdog。独立控制端点 ID 防止迟到 guard 影响 lane ID 复用；CQE/flush 前持有 WR/Buffer，不确定结果保留。
- DFUR READ 升为 v7，拒绝 v6，两端含 TCP 模式均须升级；bulk READ、注册 Cache、Storage/GC 及公共库范围不变。
- B7 新增 Piece/Cached Region SEND/RECV 两个 case，核对两端实际 `control_transport=Sendrecv`，保留内容/零 fallback/生命周期/复用门禁。无需改基础模板，旧 case 显式 TCP；工具 inventory 未改。
- 离线 Storage **310 passed/0 failed/1 ignored**（串行，既有 socket 测试需放开本地 socket）、Config **48 passed**，Client 两种构建通过；C shim **13 组**；B7 **141 tests**。补分包、重排、版本/模式拒绝、错代次及迟到取消回归。尚未真机、未提交、未 push，不宣称性能收益。
- 后续先双端冒烟/安全关闭，再做相同注册策略 A/B、低 credit/接收拥塞、取消/flush、多 Child 与 Cache 压力边界。详见 [控制通道实施说明](./urma-sendrecv-control.md)。


## 2026-10-20：提交 SEND/RECV 控制与配套验证

按用户要求提交代码 `ff3814a`、B7 `4f4b405`；配套文档及此前尚未提交的 Piece/整文件/256 MiB Region 三组真机性能台账随本批提交。提交前核对三仓范围及 diff 检查，未混入 inventory 改动，未重复执行真机测试。此前离线验证结果保持；默认 TCP、DFUR READ v7 双端升级要求不变。均未 push，真实 provider SEND/RECV/flush/拥塞及性能 A/B 待后续统一验收。


## 2026-10-20：首次 SEND/RECV 真机失败与 CQE opcode 修正（已提交）

用户运行 `read-sendrecv-piece32-cc16`，内容匹配但 B7 不认可 URMA Piece 证据；汇总无成功 Parent/Child URMA 阶段，samples fallback=96、warmup fallback=32。4114.7 MiB/s 不能作为 SEND/RECV 成功吞吐，实际两端原始错误日志尚待补充。

源码确认一个必然误判正常 udma CQE 的缺陷：`native_control::complete` 把 WR 提交 opcode `URMA_OPC_SEND=0x40` 当作完成 opcode。UMDK `urma_opcode.h` 定义接收完成为 `URMA_CR_OPC_SEND=0x00`，`udma_u_parse_opcode_for_res` 按此填接收 opcode；`udma_u_parse_cqe_for_send` 不填发送 opcode，shim 零初始化其值。旧条件会拒绝正常的首个完成并关闭控制通道，与全量 fallback 现象一致；尚未用本次原始日志确认是否有更早错误。

修正只在成功 RECV 校验 `URMA_CR_OPC_SEND`，SEND 继续用原有 context、方向、队列与端点路由核对；event/context/失败状态及 CQE/flush 前资源保留不放宽。常量通过 shim 对实际 UMDK 枚举做 static assert。新增两个回归覆盖真实零值 SEND/RECV、错误 WR opcode、无效 context、错队列及非普通完成；2 passed，C shim 13 组通过。原测试只验证 post/所有权与模拟桥接，未覆盖真实 CQE opcode，属于此前验证遗漏。

双端更新并重编译后，用新 run-id 重跑同一 case，先要求完整 URMA 成功、fallback=0、实际模式与安全关闭，再做吞吐比较。本次修正已提交代码 `a1fb4a7`，配套台账随本批提交，均未 push；未真机复验，不改 B7 成功门禁。


## 2026-10-20：先减少控制与 Cached 命令的调度等待（未提交）

用户要求先优化缓存路径。检查确认 hit 已复用 native Segment，未重复 mmap/register；Child 导入、Piece 租约及 Storage 仍保留。本轮只修改三个 URMA 文件，不扩缓存边界，不改 GC、协议、默认值或原有撤权条件。

1. `NativeControl::progress` 返回消费 CQ 事件数及端点关闭状态；Runtime 合并控制/READ 事件数。此前 Parent 刚消费控制 CQE 但没有 READ CQE 时，owner 仍会误判空闲并等待100µs。
2. owner 处理过命令或 CQE 后继续推进；真正空闲才等待。将常规及错误分支 `sleep(100µs)` 改为 `park_timeout(100µs)`，复用既有 CommandSender::unpark，缓存命中/租约/完成命令可提前唤醒；没有硬件事件的纯 CQ 到达仍需下一次轮询。
3. 保持每 tick 最多16条命令，避免命令处理无限压住 CQ；不改 RX/TX Slot、WR 退休和安全释放。现有 enqueue-before-park 回归改用实际 timeout 等待原语，保持预存 wake token 检查。

Storage 离线完整 **312 passed/0 failed/1 ignored**（串行，既有 TCP 测试需本地 socket 权限），Client URMA offline check、fmt/diff 通过；未真机验证、未提交。收益预期是减少可避免的 owner 等待，不能据此承诺吞吐提高。正常空闲仍有100µs轮询间隔，不采用无限 busy-poll；处理活跃命令/CQE 时 owner CPU 使用可能增加，复测同时关注。

用户新回报 Piece5370.9 / Region5796.1 MiB/s、均128/128 fallback0，已登记[性能台账](../../04-performance/rm-read.md)。这些是本轮调度修改之前的结果，非同轮 TCP A/B。每 batch 新文件仍需首次注册1 GiB覆盖范围，Region减少调用和注销，不代表首次注册字节为零；后续比较保持绑定CPU、注册策略、线程数和Storage一致，先看 offer、DoneWait、READ envelope/在途和端到端，再判断关键路径改善。


## 2026-10-20：SEND/RECV + Cached 完整源码性能审查

用户指出100µs不能解释当前数据，要求整体源码分析。本轮未继续修改或回退代码，保留上一轮三个文件未提交的局部调度改动。新增[源码审查](./urma-sendrecv-cached-performance-review.md)，按已有数据/确定结构/未验证因果区分结论。

纠正重要口径：B7 avgRd/peakRd/busy%及CQEspan来自软件drive_reads完成区间，包含订阅、post排队与异步通知，不能直接称硬件在途、网卡利用率或硬件CQE时间；此前把peak15解释为硬件并发提高的结论撤回。Cached admission不含前面的Storage元数据/FD打开；Done发送计时只到writer入队，lease ms不是native unreg或控制RTT，pkRet是Child destination pool。

确认结构：workers0的Region mmap/register占用控制owner；urgent也是同FIFO而非抢占优先级；SEND每lane单TX Slot并等待本地CQE后才发送下一包；每Piece仍有Child import/unimport与多次owner交接；CC16覆盖Storage提交全流程，pwrite/CRC并行且写入执行/尾部明显。每片import还有重复设备能力查询。均未据摘要定量归因为主瓶颈。

建议先修指标解释/使用既有native时序拆分，再以现有workers1隔离冷注册阻塞，并独立评估有界多TX Slot；之后考虑命令合并/能力快照和Storage并发对照。暂不引入Child import cache、公共库或新的Storage生命周期机制。本轮没有运行测试或真机；没有代码变更需要重测，分析和台账未提交。


## 2026-10-20：按用户选择先落实P0指标口径（未提交）

仅修改B7四个文件：b7.py/read_attribution_summary.py/test_b7.py/README.md。新增readDriver分组，单独解析data-completion事件的native post、envelope、post→CQE sum/max、post admission/queue、订阅和CQE/通知→观察字段；不重复计数transfer汇总。输出明确标软件driver及其区间覆盖，发送耗时标入队，缓存计时说明FD准备盲区，destination保留与Parent Source分开。

旧JSON数字和key保持兼容，新增语义标记；原manifest不重写。可直接从现有measured日志补齐，保留完整manifest聚合、展示归因覆盖数，排除warmup；缺失计时不伪造零。新增五项回归，工具完整**146 tests passed**。未改cases/inventory、未更新产品实现、未跑真机、未提交；前一轮三个产品文件的局部调度改动仍保留。命令与列定义见工具README新章节，用户无需重跑现有run。详见[源码审查与P0进度](./urma-sendrecv-cached-performance-review.md)。


## 2026-10-20：补充 B/C 热 READ 带宽验证入口（未提交）

按用户要求补充独立 B/C：B 走生产 native wrappers 的预注册持续 READ post/poll；C 走热 Cached Source + Fabric/SENDRECV/Parent-Child 单 Piece 状态机，保留每片 FD 打开/cache 查询/租约/import/Done/Buffer 回收，排除 Child Storage 和计时内 CRC/Task 提交。前后完整文件 CRC、所有已提交工作排空、双方 shutdown 都通过后才输出完成字节带宽。无新生产配置、Storage GC 或公共库改动。

新增 test-only Rust 模块和工具 launcher/五项离线回归，双端 release 构建、绑核命令及实际 binary 身份记录见工具 README；测量范围和判读见[带宽验证说明](./urma-read-bandwidth-probes.md)。C 使用固定完成文件元数据，不含完整 scheduler/RocksDB/dfdaemon 日志，因此不能把正式下载全部差距直接归因 Storage。此前三个 owner 调度文件及 P0 指标修改保留，均未提交。

完整 Storage 串行315 passed/3 ignored，工具151 passed，fmt/diff通过；新增真机入口仍 ignored，没有远端执行或带宽结论。


## 2026-10-20：提交调度修正、P0指标和B/C验证入口

按用户要求提交：代码 `49521cc`（owner可唤醒等待/控制CQE活跃计数）、`94c4254`（B/C test-only带宽入口）；工具 `0c4a7dc`（P0指标及B/C launcher/README）。配套源码审查、测量说明及此前用户SENDRECV结果台账随本次文档提交。上文“未提交”保留为阶段记录，以本节为当前提交状态。

提交前核对三仓范围及diff检查；沿用已完成的Storage315 passed/3 ignored、工具151 passed结果，没有新增真机或性能收益结论。均未push。


## 2026-10-20：C 探针控制 RECV 关闭失败修正（未提交）

用户 C-003 日志表明 Child 测量后 shutdown 卡住：endpoint WR=0、read_drained=true，独立控制端点仍 rx_wrs=32/tx_wrs=0、closing=true、last_error=None；Parent UnexpectedEof 是 Child 未发送 FINISHED 的后续错误。本地 provider ERROR 转换成功不作为所有预投 RECV 退休证明。

修正专用控制端点的 RECV-only 关闭路径：先停止新投递、确认无 SEND、解除 imported target；shim 再验证 ERROR/no-target/仅控制 RECV 计数，成功同步删除 native Jetty/JFR 后才释放余下 RECV 的软件引用。WR arena/Buffer 始终保留至删除成功；部分删除失败不重试或继续 poll 不确定句柄，仍使 shutdown 失败且不输出成功带宽。普通 READ WR 仍依 CQE/flush，不用超时伪造完成。依据本地 UMDK perftest 删除路径和 udma 删除成功后清理关联 CQ 的实现。

C shim14组通过（新增删除成功、两个删除阶段失败、有target/非RECV工作拒绝及Buffer/WR保留）；Storage全量316 passed/3 ignored，fmt/diff通过。尚未远端复测。两端需同步native_control.rs及ffi/mod.rs、ffi/shim.c、ffi/shim.h后换新日志C-004运行。此前Git元数据兼容修正及探针预算修正不因本次关闭修正失效。


## 2026-10-20：B 固定源工作集对照（未提交）

用户回报B28.1287 GiB/s /241.6238 Gbps、C23.8925 GiB/s /205.2353 Gbps，均integrity/shutdown成功；perftest基线48070.57 MiB/s（源码虽标MB但按2^20换算），单独-K1为48070.50、单独-C16为48070.42，当前样本未显示token/CQ深度能解释A→B差距。非助手真机执行，未归档原始两端日志/binary身份，不宣称统计稳定性。

源码确认当前perftest大消息重复固定32 MiB源/目的地址；B轮转1 GiB源、16个独立目的Buffer共512 MiB。按用户授权补B-only `--source-pattern fixed`：只修改预热和测量的源Piece索引为0，保留1 GiB文件/四Region注册及import、独立目的窗口、全文件前后CRC和关闭门禁。默认sequential；C拒绝fixed，两端签名包含pattern；launcher要求CONFIG证明fixed以拒绝旧binary静默忽略环境变量。README附两端命令。

工具155项回归通过；真机fixed未运行，尚未提交。只改test-only探针及launcher/测试/README，不修改生产传输或Storage。


## 2026-10-20：B 未退休 WR、post/poll 与补投观测（未提交）

用户固定源B回报26.5406 GiB/s /227.9824 Gbps，8508个32 MiB Piece，10.017653750s，integrity/shutdown通过。单次结果没有显示缩小源工作集能解释A→B差距，也不足以认定固定源必然降速。

按用户授权只给test-only B增加汇总：已接受post起点至CQE被poll观察的时间加权未退休深度/峰值/满窗口及零计数时长、空poll调用比例、post调用累计/均值/最大值、post→CQE均值/min/max，以及目的Slot的CQE观察→下一post补投间隔。复用现有post与CQE主机时间戳，空poll不额外读钟；不保存逐WR样本或输出逐WR日志，仅校验及双方关闭通过后输出URMA_BW_NATIVE。计数包含设备已完成但尚未poll的WR，不称硬件队列或链路利用率；空poll比例不代表CPU空闲。

新增离线回归用确定事件时间轴核对深度积分、同批CQE、post时长及补投间隔，并校验各WR post→CQE之和等于未退休深度的时间积分。生产传输、Storage和launcher通过门禁不变。README补字段定义及取日志命令，尚无新增观测真机结果。


## 2026-10-20：独立 perftest 目的范围对照工具（未提交）

用户B-fixed-002回报24.1937 GiB/s /207.8225 Gbps；7757 WR、10.019387130s，avg_unretired15.985/peak16、full_window99.800%、空poll99.991%、post累计4.505ms/均值0.581µs、补投均值0.132µs/max8.280µs、post→CQE均值20646.751µs。用户日志integrity/shutdown通过。软件窗口基本填满、补投快；不能将软件未退休数称硬件在途或把post→CQE全部算纯DMA。

按用户授权新增工具build_read_perftest_slots.py、read_perftest_slots.h及离线测试。复制UMDK perftest源码到新目录后精确patch两个文件、构建独立binary，原源码/安装版本不变。一个binary用URMA_BW_DST_LAYOUT=shared|slots，仅变目的访问范围：共享32 MiB或16×32 MiB独立范围；两者统一544 MiB匿名分配/注册、触页和Slot/CQE身份回收，源固定32 MiB。使用原生post/poll主循环，限制单Jetty/RM/CTP/32MiB/depth16/post-list1/CQmod1/duration；不假设CQE按序。构建manifest存原/修改源码及binary哈希。

先要求新shared仍接近原版，再比较slots；否则扩大注册/触页或环境变化仍是混杂因素。slots是一Segment内独立范围，B是多个Segment，不宣称完全等价；保留perftest原校验语义并输出integrity=not-checked，不伪造B/C式CRC/shutdown证明。

本地用真实UMDK源码编译成功；工具157项通过，包括C Slot耗尽、重复/错context、乱序完成后精确复用、地址不重叠及1万次回收。没有真机或生产代码改动，尚未提交；命令和链接库核对说明见工具README。


## 2026-10-20：参考 transport-lab 的单 Segment 独立范围对照（未提交）

按用户要求只读核对urma-transport-lab源码及历史记录：fixed-TX的389–406 Gbps是64 KiB SEND/RECV、RC/RTP；仅TX别名复用，RX是单Segment内独立Slot。因此不能断言“独立目的范围必然导致半带宽”。lab后续RM/RTP READ记录只验证正确性/生命周期，无400 Gbps READ带宽证明；不拿历史SEND结果替代当前RM/CTP READ。

用户授权后，仅B test-only模块和launcher新增--destination-layout segments|contiguous。默认保留16个32 MiB Segment，对照为1个512 MiB Segment/16个独立范围，总窗口、源、WR/Slot并发、post/poll及前后CRC/双方shutdown不变。分配/注册形态会影响物理页与NUMA，尚不能将将来的差异直接归因Segment数量。共用Slot范围表驱动READ偏移和CRC切片，每个Segment唯一所有者，验证/排空后关闭一次；小文件校验至少覆盖全部目的Slot。

两端签名包含layout，C拒绝contiguous，CONFIG/NATIVE/metadata标layout；launcher核对实际Child单Segment分配和Slot/注册字节一致，旧binary不误判通过。无需节点提供perftest源码；两端预构建和完整命令在工具README。Rust探针4 passed/2 ignored，工具159项通过；测试覆盖1/16/64 Slot独立/连续范围、边界/短buffer拒绝、模式拒绝、签名差异及实际分配证据门禁。没有真机、没有生产代码/Storage改动，未提交。
