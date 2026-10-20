# RM READ 实现状态

## 当前补充：SEND/RECV 控制实现（2026-10-20 已提交）

代码 `ff3814a`、B7 `4f4b405` 已提交，配套文档随本批提交，均未 push。按用户要求先接控制层：可选 `controlTransport: sendrecv`，默认 TCP；独立控制 Jetty/CQ、32 RX + 1 TX Slot，注册 Buffer 独立预算 `controlBytes: 16MiB`。现有 READ 数据路径、piece/cached 和 Storage/GC 保持。DFUR READ 升级 **v7**，包括 TCP 模式在内均要求双端升级；TCP 用于握手及 EOF 检测，活动会话不切回 TCP 控制。Storage **310 passed/1 ignored**、Config **48 passed**、C shim **13 组**、B7 **141 tests**，两种 Client 离线构建通过。已提供 Piece/Cached Region 的 SEND/RECV 对照 case；未做真机，默认及性能结论不变。详见 [实现与测试计划](./urma-sendrecv-control.md)。以下旧版本及“尚未实施”条目为对应历史批次状态。


> **2026-10-19 用户真机补测：** 修复提交为代码 `5d443c3`、B7 `098b77d`。用户回报 Piece / 整文件 Cached / 256 MiB Region 三组均 128/128、fallback 0；measured 整文件 96 Piece/3 Source、Region 96 Piece/12 Source，正常文件内复用符合预期。吞吐 5452.7 / 5442.7 / 5922.4 MiB/s，前导与聚合口径影响尚未隔离，不改默认 Piece。可以进入 SEND/RECV 控制通道设计/实现；同 Task 多 Child、异常租约/淘汰/关停与边界准入仍待补测。详见 [性能台账](../../04-performance/rm-read.md)。

更新：2026-10-19。本页只记录当前判断。基线协议与权限边界见[RM READ 设计主文档](../../02-architecture/dragonfly-urma-rm-read-design-and-roadmap.md)，候选分支的 task 级授权与 Region 生命周期见 [Piece Region 原型](./urma-read-piece-region.md)；既有实验数据与口径见[历史 Provider 台账](../../04-performance/history/real-provider-performance-ledger.md)为准；逐批实现、命令和历史勘误见[9 月工作日志](./worklog-2026-09.md)与 [10 月实现台账](./worklog-2026-10.md)。

## 当前工作区：收敛为完整普通文件 Cached（2026-10-19）

普通完整文件 Cached 与范围收敛已提交代码 `ab28840`，B7 配套已提交 `596640b`，均未 push。按用户确认，撤出 TaskFileLifecycle、通用写入 Ticket/Claim/IO 改造及普通 create/GC 行为修改；不处理原 Dragonfly 历史竞态。生产 Parent 已接可选 `registration.mode: cached`，默认仍 `piece`；仅全文件 Piece 齐全、完成且在磁盘的普通 Task 进入固定 Region/整文件注册。Range 完成标记不能单独授权整文件。命中检查当前 Piece 和打开文件身份，miss 才全量检查文件。Persistent/PersistentCache 仍逐 Piece，不抽公共库。

移除专用 unlink 扫描线程，保留空闲/容量淘汰、安全注销与 shutdown；GC 不调用 Fabric。unlink 后磁盘空间可能延迟释放。Storage **305 passed/1 ignored**，Config **47 passed**，Client 启用/禁用 URMA 的离线构建无 warning；正常路径已有顶部所述用户真机摘要，异常生命周期未据此验收。详见 [本轮实现与范围](./urma-completed-file-cache.md)。下文 P4a/P4b 等段落均为历史批次，不代表当前仍保留其改造或前置要求。

## 历史提交（2026-10-19 P3a–P4a）

P3a–P4a 代码已提交 `ab7382b`，307 passed/1 ignored，未 push。配套文档随本批提交。此处与下面“未提交”均为当时实施记录；当前状态以顶部收敛记录为准。

## 当前工作区补充（2026-10-19 P4a）

缓存基础已提交 `e9bdc2d`（文档 `521fbc7`）。未提交的 P3a–P4a 已接 READ v6 Region Offer、缓存注册/Parent 内部适配、idle/unlink/预算压力回收与 shutdown，以及普通 Task 创建/删除/读取快照的协调。Storage GC 不等待 Fabric/native。生产仍逐 Piece，cached 配置未开放：写入文件代次与完成 claim、取消后的实际 pwrite 排空、Persistent 硬链接、实际 server policy 和磁盘压力治理待接。Storage **307 passed/1 ignored**，两种 Client 构建无 warning，未真机。详见 [最新实施记录](./urma-storage-file-snapshot.md)。下文旧版本和 P3 批次描述为历史记录。

## 社区 PR 前必须提醒：删除实验日志与数据埋点

**用户约定（2026-10-12）：今后用户提出向社区/上游提交 PR 时，助手必须主动提醒：先删除我们为本次 URMA 适配、性能观测和实验额外加入的日志与数据埋点，再准备社区 PR。**

清理范围包括新增的阶段耗时采集、性能统计字段、实验日志输出，以及仅为这些埋点服务的计时/统计代码；核对 Rust 和 native shim 两侧。此要求针对我们新增的实验观测埋点，Dragonfly 原有正常运行日志和必要错误诊断应按各自用途判断。准备 PR 时必须显式提出这项提醒，不能因埋点已有测试或曾用于性能分析而遗漏。

## 2026-10-16 后续架构方向（提案，尚未实施）

用户与SE讨论后接受GC集成：控制消息计划使用SEND/RECV，bulk保持READ；注册配置统一为piece/cached，以maxRegionBytes决定小文件整体注册或大文件按需Region；评估Dragonfly/AgentENV共用Rust库。见[架构提案](../../02-architecture/dragonfly-agentenv-urma-shared-library-design.md)。该方向更新此前“优先并发、暂不扩大Region/GC集成”的后续取舍，当前基线实现不变。环境由多人共享，本轮暂停真机测试；不以环境不一致、旧二进制或单独注册探针的数据宣称产品性能收益。

## 2026-10-19 workers补测与后续计划

已登记用户补测workers0/1/2/4：吞吐5495.9/5272.1/5842.9/6813.9MiB/s，四组128/128（含warmup）、fallback0，native pin约1.02–1.20ms；2/4线程的READ空闲、在途和完成控制呈一致改善。toREAD前导也明显变化，不能全归因于线程池；实际版本/环境证据待补，不修改默认workers0。见[性能台账](../../04-performance/rm-read.md)。后续按[实施计划](./urma-shared-library-implementation-plan.md)推进接口、共享注册/GC、SEND/RECV控制与公共库，当前仅文档，未开工。

## 2026-10-19 注册缓存方向首批实现（P1a，`114c96a`）

新分支 `urma-cached-source` 基于 `d79c69c`。按用户要求先在Dragonfly实现，公共库不作为前置。Parent逐Piece流程已使用显式SourceLease，合并source身份/暴露状态/Child排空与清理guard；完整identity核对后才撤权，native安全释放后才解除guard。Storage248 passed/1 ignored，Client启用/禁用URMA的offline check、fmt/diff通过；未真机验证。物理source仍沿原owner/peer路径，cached/GC/SEND-RECV未实现。见[首批记录](./urma-source-lease-implementation.md)与[修订计划](./urma-shared-library-implementation-plan.md)。

## 2026-10-19 P1b：注册表预算与退休关系（尚未提交）

P1a已提交 `114c96a`，配套文档 `d8947ab`，未push。继续在注册表拆分物理Source预算和peer租约额度：Source为内部id-zero作用域，全局物理字节计一次，peer按独立lease记账；同步/worker逐Piece准入已使用该路径。多peer lease存在时，单peer drain不退休其它peer仍在用的source，native清理前必须通过额外lease检查。Storage256 passed/1 ignored，两种Client构建与fmt/diff通过；无真机。多transfer生产共享、缓存、GC与SEND/RECV尚未接入。详见[实现记录P1b](./urma-source-lease-implementation.md)。

## 已完成项

- `urma-read-prototype` 以 RM + READ 作为 bulk data 路径，TCP 承担控制面；该分支不以 SEND/RECV 作为生产 bulk 路径。
- Child 使用每 Piece 的 registered destination lease，READ CQE 和 terminal gate 完成后交给 Storage，消费完成后回收；destination pool 已在样本中命中。
- Parent 对每 Piece 导出独立 Segment/token；page-aligned Storage 映射可直接注册，并持有映射直至安全撤权。异常路径保留 owner 和预算。
- 32 MiB Piece 默认一条 32 MiB READ WR；owner 命令支持批量提交同一 Piece 的多条 WR，native shim 仍逐条 post，CQE 逐 WR 确认。
- 双机 CTP 正常路径已完成 CRC、写入和内容校验，128/128 Piece 成功，fallback 0。

## Piece Region 候选分支

- `urma-read-piece-region` / `c9a7411` 已实现按需连续 Piece Region、注册缓存、跨 Child 共享租约、预算/LRU 与 Storage GC 协调，基于观测提交 `90660ca`。
- 接受同 task 的读取授权；硬件能力覆盖整个 Region。此前暂停多 Piece 注册的 exact-Piece 决策仍描述基线，候选分支采用此新授权前提。
- 默认 `regionPieces: 1`；2–64 启用，DFUR READ v6 要求两端同时升级。未加入线程池和 Child import 缓存。
- 离线 Storage 342 passed、1 ignored，配置测试与两种 feature 编译通过；硬件正确性、撤权竞态和性能收益尚未验证。详见 [原型说明](./urma-read-piece-region.md)与 [10 月台账](./worklog-2026-10.md)。

## source 并发候选分支

- `urma-read-source-workers` 从 `90660ca` 实现有界 source 工作线程池，注册与清理移出 owner，READ post/poll 仍由原 owner 执行。实现提交 `4b9ad80`。
- 继续单 Piece 能力和 DFUR v5；默认 `sourceWorkers: 0`，显式开启前须确认部署 provider 的并发契约。
- 该路线优先于继续扩大 Region/GC 集成；设计与验证边界见 [source 工作线程池原型](./urma-read-source-workers.md)及 [10 月台账](./worklog-2026-10.md)。

### source 工作线程池 review 修复

基于 `4b9ad80` 的修复已提交为 `c9326af`：完成消息处理前快照退出 worker；owner 跟踪无人接收 source，内部清理最多尝试三次，失败退避 100/500 ms；不确定注册或 worker 丢失保留身份、资源和预算。内部清理纳入 owner/shutdown 推进条件。离线 Storage **338 passed、1 ignored**，Client 启用/禁用 URMA 编译及格式/diff 检查通过。回复发送成功后消费前取消的交接窗口仍待处理，没有真机并发/撤权证据。

### RM READ-only 清理

在独立分支 `urma-rm-read-only-cleanup`（基于 `c9326af`）完成生产 READ-only 收敛，清理代码已提交 `dba17f4`，配套文档随本轮提交。删除旧 SEND/RECV session/窗口池/credit、Storage stream、Fabric/CQE 路由及原生 post/list ABI；v4 TCP discovery、v5 READ、source worker、destination pool、生命周期/撤权保留和 TCP fallback 保持。旧 TX/RX/pipeline/post 参数作为弃用项接受并警告，无 READ 配置时禁用 URMA bulk。离线 Storage **227 passed、1 ignored**，Client URMA 策略 **8 passed**，配置 **5 passed**，C shim **12 组通过**，Client 两种构建无 warning，格式/diff 通过。实施详情、B7 历史配置迁移与未验证边界见 [清理说明](./urma-rm-read-only-cleanup-review.md)。

## 未完成项

- 失败、撤权竞态和不同部署栈组合的完整门禁尚未完成；控制超时、TCP EOF 或普通 unregister 返回值不能单独作为撤权证明。
- READ 与 SEND/RECV 尚无相同机器、拓扑、Piece/CC、文件系统、绑核和预热条件下的严格 A/B。
- 新增的低频时间字段尚无真机结果；B7 汇总脚本尚未展示这些字段。

## 阻塞与前置条件

- 目标部署的内核、uburma/ubcore、liburma 构建及 source backing 行为尚需确定。196 与 198 的 file-backed 注册表现不同，198 作为 Parent 的产品路径和同会话 file/anon 对照尚未闭环，因此尚不能确定跨栈默认 source backing。

## 下一步

READ-only 清理已完成，下一步审查该独立分支并开展目标栈的 READ 并发/生命周期验证；Region 分支保留为实验参考。以下为基线尚待完成的工作。

1. 在目标栈核对模块与 liburma 构建，完成 198 Parent 的 exact-Piece file-backed 与 anonymous staging 对照；保持独立 token/generation 和撤权边界。
2. 用已有低频字段拆分 READ owner 查询/post/轮询、source register/offer、READ、Storage pwrite/CRC/writeback/回收，再选择优化点。
3. 在相同 workload 下用独立 SEND/RECV 分支与 READ 分支做 A/B；区分完整 dfget、Piece 稳态和 transport-only 口径。

## 关键实验结果

| 实验 | 已成立的结论与边界 |
|---|---|
| read-src-013 → 014，同轮绑核、相同 case | direct mmap source 的 aggregate 从 3965.9 增至 5391.5 MiB/s；Parent source register p50 从 24.42 降至 1.29 ms。只支持这次 source 路径优化。 |
| read-src-016，双机 CTP、32 MiB Piece、CC16 | aggregate 5766.8 MiB/s；READ CQE p50 约 2.60 ms/片，pwrite p50 约 32.93 ms/片。READ 与 pwrite 存在重叠，不能将阶段时间相加当作批次墙钟。 |
| 196/198 file-backed 探针 | 196 的 32×32 MiB 与 1×1 GiB 注册约 45.46/46.24 ms；198 约有 17.7 ms/次固定等待。两者栈与 backing 条件不同，不支持 task 级 Segment 决策。 |

完整 run、样本、限制和后续勘误见[历史 Provider 台账](../../04-performance/history/real-provider-performance-ledger.md)；此表只作状态摘要。

## 2026-10-10：清理后整体 Review

清理代码 `dba17f4`、实施文档 `f23198b` 已提交，未 push。整体审查发现 4 项基线已有缺口（2 P1、2 P2），涉及 destination 关闭失败的 handle 保留、Child 全流程 deadline、Parent 撤权失败登记、取消后的资源结果交接。destination lease 问题已离线失败注入复现并还原临时测试；本轮未修改生产代码。问题说明及修复顺序见 [整体代码 Review](./urma-rm-read-only-code-review.md)。

## 2026-10-10：整体 Review 四项修复完成（`7613714`）

R1–R4 已修复：关闭失败保留 handle/预算，资源结果和 transfer 取消有 guard，Parent source 注册即登记并保留撤权重试，lane/Piece 正常流程共用绝对 deadline，Parent 发布前失败主动终结 lane。未引入 Region/Storage GC 依赖。Storage **234 passed、1 ignored**，最终 URMA 复核 **123 passed、1 ignored**，Client 策略 **8 passed**，两种 Client 构建及 fmt/diff 通过。修复代码已提交 `7613714`，配套文档随本轮提交，未 push；未访问真机。详见 [生命周期修复](./urma-rm-read-lifecycle-fixes.md)。

## 2026-10-10：URMA 文件与职责结构 Review

代码 `7613714`、生命周期文档 `25b25ca` 已提交，未 push。完成 URMA 与 client/server 接入结构审查：第一批明确 registry/table 命名，拆 Parent/Child transfer、wire/state 与 handshake/lane、destination policy/native，并提取 source/Child 共用 cleanup retry 调度；第二批考虑 ParentSourceTracker、Fabric owner loop 与 Runtime 编排。保留预算唯一性、native 线程归属、授权证明及 Storage 消费边界；本轮没有结构改码或重复完整测试。完整命名对照与分批建议见 [文件与代码结构 Review](./urma-rm-read-structure-review.md)。

## 2026-10-10：最小范围结构整理完成（`442a057`）

按用户限定范围，仅重命名 `read_registry`、`read_table`、`destination_pool`、`wr_admission`，将单 Piece session 拆成 `read_transfer/child.rs` / `parent.rs`，类型改为 ChildTransfer / ParentTransfer。其它结构建议暂不执行；原持久 lane、真机 harness 路径、协议/生命周期/日志行为保持。Storage 234 passed、1 ignored，Client 策略 8 passed，两种 Client 构建、最终 Storage test 编译与 fmt/diff 通过。代码已提交 `442a057`，配套文档随本轮提交，未 push。具体边界见 [结构 Review 实施记录](./urma-rm-read-structure-review.md#6-2026-10-10按用户限定范围实施最小整理)。

## 2026-10-10：READ 模块目录归组试作（用户已回滚，暂不执行）

此段记录历史试作：基于 `442a057`，曾按确认布局将 RM READ 资源/协议/控制/transfer 归入 `urma/read/`，root 保留 Fabric/Runtime/CQE/native lane/discovery，资源交接改名 resource_handoff；FFI READ 改用目录 mod.rs。harness 搬入 transfer，新完整路径及双进程自启动入口同步。搬移文件实现比对一致，Storage 234 passed、1 ignored，Client 策略 8 passed，两种构建无 warning，fmt/diff 通过。该搬移未提交，用户于 2026-10-12 确认已回滚、暂不改目录；当前保留平铺布局及原 harness 入口。未访问真机；历史目录和边界见 [结构 Review](./urma-rm-read-structure-review.md)。

## 2026-10-12：按实际工作区复核过时注释

注释复核基于 `442a057`，上轮未提交的 read 目录搬移已由用户回滚、暂不执行；本轮仅按实际代码修正 pool/owner 预算、Source shared token、Rejected rollback、Storage lease 返回值与 retained cleanup 等待语义的注释。10 个文件非注释 token 不变，fmt/diff 通过；未重复运行测试；注释修正已提交 `a324d2c`，配套文档随本轮提交，未 push。见 [结构 Review 注释复核](./urma-rm-read-structure-review.md)。

## 2026-10-12：metadata_generation 语义澄清（`5698e5b`）

生产 Child 的 metadata_generation 直接跟随 transfer_id，删除无意义的 +100；该字段目前仅参与 transfer identity 校验，不代表 Storage 元数据版本，也不检测元数据新鲜度。DFUR v5 字段与 Parent 校验逻辑保持。READ protocol 11 passed、control 4 passed，fmt/diff 通过；代码已提交 `5698e5b`，未 push，未访问真机。

## 2026-10-14：增大 RM READ 默认预算（`f4453bf`）

按 8 节点、每台 ≥128 GiB、每任务并发 16 的容量估算，将上一版建议翻倍并落入默认函数：total 32 GiB，source/destination 各 16 GiB，per-peer 各 8 GiB，quarantine 1 GiB。下载并发的代码默认仍为 8，本轮只改预算。配置测试 5 passed、Runtime 测试 5 passed，URMA Client check 和 fmt/diff 通过；未真机验证，未预分配内存。预算代码已提交 `f4453bf`，配套文档随本轮提交，未 push。详细默认值、缺省/显式配置及生命周期范围见 [默认预算调整](./urma-rm-read-budget-defaults.md)。

## 2026-10-14：默认 READ WR 跟随 Piece/provider（`aedd863`）

maxReadSize 默认从 1 MiB 提到 wire u32 上限，省略字段时按 Piece 剩余长度和两端 provider 上限提交；显式软件上限仍生效。修复 provider 上限仅在 native import 限制、未进入握手/driver 的缺口，Fabric 复制设备 READ 上限，Client/Parent/harness 广告前 clamp。DFUR v5、完整 Piece 注册和预算不变。Config 6 passed、Storage URMA 相关 124 passed/1 ignored、Client 策略 8 passed，URMA Client check、fmt/diff 通过。实现代码已提交 `aedd863`，配套文档随本轮提交，未 push；未真机验证，详见 [自动 READ WR 大小](./urma-rm-read-auto-wr-size.md)。

## 2026-10-14：Storage 观测与多节点限制复核（`4d77738`）

补充 CRC/pwrite blocking 队列时间，pwrite_calls 改为实际 helper 返回次数，保持生命周期和写入并行。content_linux 25 passed，URMA Client check、fmt/diff 通过。1→7/7→1 无一对一硬限制，但每 lane 默认8个 WR credit 由全部 Piece 共享，耗尽走失败/隔离路径而非等待，可能影响CC16；连接/每lane transfer默认各64、endpoint/JFS/owner和内存/Storage进程共享。优先建议修 WR 背压再做多节点性能测试。详见 [多节点与 Storage 观测](./urma-rm-read-multi-peer-review.md)。

## 2026-10-14：WR credit不足改为等待（`d79c69c`）

修复暂时共享WR额度不足导致Piece失败：新增Blocked/partial post、等待ID和跨peer CQE通知，0提交不自唤醒，保留deadline/取消/drain/shutdown。默认maxOutstandingPerPeer升为64，新增maxOutstandingPerPiece=8，实际peer额度按有效JFS裁剪。Native拒绝/不确定继续fail closed。Storage完整243 passed/1 ignored、Config7 passed、Client策略8 passed、两种Client构建及fmt/diff通过。包含此前Storage观测修改，未真机验证。见 [WR credit背压](./urma-rm-read-wr-backpressure.md)。

## 2026-10-15：B7 当前 READ-only 验证准备（尚未提交）

工具 read profile 已对齐 `urma-rm-read-only-cleanup` 及当前预算/WR默认，支持 sourceWorkers 和 maxOutstandingPerPiece，新增9个自动WR/背压/线程池case。Storage blocking排队字段已接入汇总，工具测试128 passed；未运行真机。下一步先以workers0完成冒烟和低额度背压，再做注册探针及workers0/1/2/4产品对照。详见工具仓库 `urma-b7/README.md` 的“当前 READ-only 验证”和[本月台账](./worklog-2026-10.md)。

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
