# URMA 文件与代码结构 Review

日期：2026-10-10。代码基线：`7613714`，分支 `urma-rm-read-only-cleanup`。

本轮提交前一轮生命周期修复，随后静态审查 URMA 模块、Storage client/server 和 downloader 接入。没有进行结构重构，也没有改变协议、预算、线程或 Storage GC。以下优先级表示整理顺序，不是运行时缺陷等级。

## 结论

当前主要问题是命名不能准确表达职责，以及几个文件混合了协议、异步流程和 native 资源操作。没有理由将全部 owner 或清理入口合成一个大模块。

建议先做命名和边界整理，再拆三处：单 Piece 的 Parent/Child 传输、wire codec/协议状态机、destination 状态/native 实现。共用清理重试调度可以提取，但授权证明与回收条件必须保留在各自调用方。Runtime/Fabric 的进一步拆分放在第二批，避免同时搬动整个 shutdown 链。

## 1. 实际分层

```text
Dragonfly downloader / Storage
    │ Piece 元数据、fallback、内容消费
    ▼
client/urma_read.rs            server/urma.rs
    │ 持久 peer 缓存 / 监听接入、provider 门禁、source 跟踪
    ▼
read_session.rs                单 Piece 的 Child / Parent 异步传输
    ├── read_control.rs        TCP 握手、持久 lane、多 transfer 分发
    ├── read_protocol.rs       wire 编解码、协议状态机、终态墓碑
    └── fabric.rs              可跨线程的异步命令接口
            │ owner 命令队列 / 取消交接
            ▼
        runtime.rs             native owner 上的资源与推进顺序
            ├── completion.rs → read_owners.rs → read_child_owner.rs
            │   CQE poll         owner 路由       单 WR / destination 生命周期
            ├── read_owner.rs  共享身份、预算、退休/隔离账本
            ├── read_source_owner.rs / read_source_workers.rs
            │   source 撤权策略 / worker-local 注册清理
            ├── read_buffer_pool.rs / read_wr_credit.rs
            └── lane.rs / ffi/  endpoint、peer target、原生调用
```

箭头表示主要调用关系，不是完整依赖图。`rendezvous.rs` 是 v4 discovery 的能力公告和 framing；它与 v5 READ 握手/transfer 不同。`SourceContext` 是可以移动到 worker 的窄 context lease；`UrmaRuntime`、endpoint 和 native source owner 仍保持线程归属。

## 2. 优先整理项

### A. owner 名称与职责边界：第一批

证据：`read_owner.rs:170` 的 `ReadOwnerRegistry<T>` 是通用预算/退休注册表；`read_owners.rs:106` 的 `ReadOwners<K,R>` 是具体资源表，包含 source/worker source/Child、CQE route 和 progress watch。单复数无法表达这两个层次。

- 改为 `resources/registry.rs` 与 `resources/table.rs`，类型可分别保留 `ReadOwnerRegistry`、改为 `ReadResourceTable`。
- 不合并两层：前者应保持资源无关的身份和预算策略；后者协调具体资源和 CQE。
- `read_source_owner.rs:153` 直接扩展 `ReadOwnerRegistry<T>` 并执行 native 注册，令通用 registry 的实现分散。把该 source admission/native orchestration 的扩展逐步归入 table；source 模块只保留 `SourceOwner` 和 unregister/revocation 的阶段策略。保留 byte admission 在 native 调用之前的顺序。
- `read_owners.rs:1111` 在测试模块之后还有 production native Child factory。至少移到测试之前；拆 native destination 时将资源创建/包装留在 native adapter，table 仍负责 admission 和 attach。

### B. session 实际是 transfer：第一批

证据：`read_session.rs:220` 的 `ChildTransportSession` 与 `:777` 的 `ParentSourceSession` 处理一次 Piece；真正持久的连接和 multiplexing 位于 `ReadLaneControl` 和 client 的 `ReadLaneSession`。

- 拆为 `transfer/child.rs` 与 `transfer/parent.rs`，类型候选 `ChildTransfer` / `ParentTransfer`。
- `drive_read_notifications` 与 Child post/CQE 等待一起留在 child 文件；暂不为约百行的辅助 driver 再建独立文件。
- 将 source-state 通知、pending revoke 和 Parent terminal 结果留在 parent。Child 的 timing、published lease、retained cleanup stage 留在 child。
- 只有两端确实共用的 descriptor 转换放 `transfer/mod.rs`；不新建一个包揽所有 DTO 的 `types.rs`。
- 真机 harness 改为 `transfer_harness.rs`，仍是单独 `#[cfg(test)]`/ignored 测试模块。重命名会改变完整测试路径，需要同步源码中的 `EXACT_TEST_NAME`、运行说明及依赖该路径的工具；可保留测试函数名。

### C. wire 与状态机、握手与分发：第一批

证据：`read_protocol.rs` 同时包含帧编解码（`:268` / `:448`）、Parent/Child 状态机（`:531` / `:715`）和墓碑（`:871`）；`read_control.rs` 同时包含握手（`:95`）与持久 lane 分发（`:293`）。

- `control/frames.rs`：v5 transfer 帧、descriptor/capability wire 表示、编码和输入边界校验。
- `control/transfer_state.rs`：纯 Parent/Child 协议状态机与 sequencing 校验，继续共处一个文件，便于检查两端对称性。
- `control/handshake.rs`：Connect/Connected、lane capability、generation 分配和协商校验。
- `control/lane.rs`：多 transfer 路由、writer/reader task、admission、terminal generation 和墓碑。墓碑职责属于 dispatcher 的迟到消息隔离。
- `control/discovery.rs`：现有 v4 discovery；保留与 v5 的版本边界和旧 peer fallback。

帧的合法字段校验与状态机的合法消息顺序校验不能互相替代。native 的 descriptor/范围检查也应继续保留。

### D. destination 状态与 native adapter：第一批

证据：`read_child_owner.rs:165` 的 `NativeChild<K>` 操作 native Segment/import/pool；`:398` 的 `ChildOwner<R>` 根据 post 和 CQE 管理生命周期，并可使用 fake resources 测试。

- 拆为 `resources/destination.rs`（trait、ChildOwner、WR 退休、进度与 lease 状态）和 `resources/native_destination.rs`（NativeChild 的创建、import、post、close、pool 归还）。
- 保留 `ChildResources` 的可测试边界，特别是 close 失败必须归还 handle 的约定。
- source 与 destination 的安全证明不同，不能因都有 retire/reap 方法而统一成一个 owner 状态机。

### E. 共用清理调度的名字和位置：第一批提取，策略合并另议

证据：`read_source_workers.rs:148` 的 `OrphanSources` 已被 `runtime.rs:425–426` 同时用于 `orphan_sources` 和 `orphan_children`，实际只维护 owner ID、次数、退避、in-flight 和终止状态。

- 提取为 `resources/cleanup_retry.rs`，类型候选 `CleanupRetries`，供两类 Runtime orphan 复用。
- 共用的是调度 bookkeeping。source 是否未发布、Child 是否退出消费、worker 是否丢失等判定仍由调用方提供；不要让 scheduler 生成撤权证明。
- server 的 source 清理和 Runtime orphan 清理重复了三次/100–500 ms 的参数。可共用一个小的 retry policy；不把异步等待、native job 和授权条件一起抽象为通用 executor。
- Client 的 retained Child 列表与 Runtime 的 orphan Child 队列有部分重试重叠，但回收阶段有区别。第二批可明确 owner-thread scheduler 负责自动推进、Client 负责阶段记录/结果查询，前提是显式传递消费结束事实。不能将 Storage 仍持有 span 的 lease Drop 纳入自动回收。

### F. Runtime/Fabric 和 server 接入：第二批

- `fabric.rs` 约 944 行测试前代码，兼有共享实例注册、public handle、commands、owner loop 和 shutdown。优先拆 `fabric_owner.rs` 放 `run_owner`/command dispatch/停止推进；命令 DTO 和队列 admission 作为窄的共享接口，保持 urgent cleanup 不被普通命令阻塞。
- `runtime.rs` 约 1761 总行，配置/请求 DTO 后是一整个 inline `native` 模块。当前只有这一实现，可改成 `runtime/mod.rs` + `runtime/config.rs`，再按需要拆 worker job completion/orphan 推进。不要为源码搬家放宽 `Send`/`Sync`。
- Runtime 的 shutdown 仍由一个入口协调 endpoint error/flush、CQE、source worker、source/destination/pool、context/token 的顺序；若搬入子模块，通过私有实现共享状态，不分裂出各自宣称 shutdown 完成的 manager。
- `server/urma.rs` 包含监听/能力发布、连接处理、Piece 获取、provider 门禁、token space 和 source ledger。先将注册即跟踪、Released 删除、取消 batch 恢复封装为 `ParentSourceTracker`，并把 `retained_read_sources` 改成 `source_tracker`：该账本现在包含 active source，旧名已不准确。此 tracker 可留在 server 私有子模块，只操作 Fabric ID，不引入 Storage GC hook。
- client 的持久 peer 缓存与 `UrmaReadPieceLease` 都属于 Storage 接入；约 508 总行，暂不只因行数将其拆成更多文件。优先将内部 `ReadLaneSession` 改为 `PeerConnection`，减少 session/transfer 混用。

## 3. 哪些保留分层，哪些可收敛

| 表面相似处 | 判断 | 建议 |
|---|---|---|
| `read_owner` / `read_owners` | 泛型账本 vs 具体资源表 | 改名、集中扩展；保留两层 |
| completion poll / route / Child complete | 原生 CQE 读取、owner 路由、准确 WR 退休 | 保留三层；每层入口写明负责的验证 |
| `ffi/read/source.rs` / `read_source_owner.rs` | native handle/backing 生命周期 vs provider 证明和退休策略 | 保留两层，避免 unsafe 与 policy 混合 |
| source worker / Runtime source job | worker-local native 操作 vs owner 预算/回复/进度推进 | 保留线程边界；只搬移编排代码 |
| source/destination byte budget、WR credit、transfer READ window、TCP admission | 分别限制 pinned memory、JFS outstanding、单 Piece READ、控制并发 | 不合成一个 semaphore；统一注释说明单位与 scope |
| pool retained bytes / registry active bytes | idle registered buffer 与 active/retained owner 两类会计 | 保留 authoritative admission；明确总 destination 占用等于两者之和，避免新增平行预算 |
| Parent source tracker / Runtime orphan source | 发布过的远端授权 vs 未交付的本地注册结果 | 可共用 retry 参数，不能共用释放证明 |
| `LeaseSpan` / `ReadLeaseSpan` / `PublishedChildLease` / `UrmaReadPieceLease` | owner 内 span、跨线程 DTO、交接 guard、Storage 消费 lease | 保留边界；可改名突出线程/消费阶段，不能全部变成 Copy DTO |
| `ResourceReply` / transfer/lane Drop guard | 共用结果交接机制与不同资源生命周期 | 复用现有 guard；改名 `resource_handoff.rs` |
| transport driver outcome / Child overall timing | 部分统计字段重复搬运，但阶段范围不同 | 后续可内嵌 driver statistics 减少字段复制；保持现有日志字段和测量口径 |

`SourceWorkers` 约 974 总行，其中约一半是测试；不应只按总行数拆它。`read_handoff` 生产约 64 行、WR admission 约 134 行，保持小而完整的模块即可。

## 4. 文件命名对照

以下是职责目标，不要求一次迁移完。在 URMA 内只保留确实表达 opcode/协议的 READ 名称，避免每个文件统一加 `read_` 却缺少角色信息。

| 当前 `urma/` 下文件 | 建议位置/名称 | 可直接看出的职责 |
|---|---|---|
| `read_owner.rs` | `resources/registry.rs` | 通用预算、身份、隔离与退休 |
| `read_owners.rs` | `resources/table.rs` | 具体 source/destination 与 CQE 路由 |
| `read_source_owner.rs` | `resources/source.rs` | source unregister/revocation 阶段 |
| `read_child_owner.rs` | `resources/destination.rs` + `native_destination.rs` | destination 状态 / native 实现 |
| `read_source_workers.rs` | `source_workers.rs` | source 注册和清理线程池 |
| 其中 `OrphanSources` | `resources/cleanup_retry.rs` | bounded cleanup 调度 |
| `read_buffer_pool.rs` | `resources/destination_pool.rs` | 已注册 destination buffer 复用 |
| `read_wr_credit.rs` | `resources/wr_admission.rs` | READ WR 的 JFS outstanding 容量 |
| `read_handoff.rs` | `resource_handoff.rs` | 资源回复交接与取消 guard |
| `read_protocol.rs` | `control/frames.rs` + `transfer_state.rs` | wire 帧 / 单 transfer 协议状态机 |
| `read_control.rs` | `control/handshake.rs` + `lane.rs` | 握手 / TCP multiplexing |
| `read_session.rs` | `transfer/child.rs` + `parent.rs` | 单 Piece 两端异步流程 |
| `read_session_harness.rs` | `transfer_harness.rs` | 真机双进程端到端测试 |
| `rendezvous.rs` | `control/discovery.rs` | v4 capability discovery |
| `lane.rs` | `native_endpoint.rs` | native Jetty、descriptor、peer target |
| `fabric.rs` | 保留，第二批抽 `fabric_owner.rs` | 可共享异步接口 / native owner command loop |
| `runtime.rs` | 第二批 `runtime/mod.rs` + `config.rs` | native 资源总协调 / 配置 |
| `completion.rs` | 保留 | JFC poll、READ/flush CQE 处理 |
| `error.rs`、`mod.rs` | 保留 | 错误 / 模块边界与导出 |
| `ffi/read.rs`、`ffi/read/source.rs` | 暂保留，补 module-level 职责说明 | native READ API 与 source handle；此处 READ 确实指 opcode |
| `ffi/mod.rs`、`shim.c`、`shim.h` | 暂保留 | Rust handle / C ABI 与原生实现 |

`client/urma_discovery.rs` 是出站探测适配，和内部 discovery schema 不重复；`client/urma_read.rs` 是 READ 下载接入。`server/urma.rs` 与其它 transport 的 server 命名一致，拆内部职责时不必为了对称再改入口文件名。

C shim 约 1429 行，包含 context/JFC/endpoint/source/READ post/poll/close，但依赖私有计数和 runtime lifetime。本轮不建议仅按函数数量拆多个 C translation unit；优先按资源阶段整理章节/注释并继续保留现有 shim failure tests。需要拆时再设计 private header 与跨单元计数所有权。

## 5. 分批实施与约束

1. **命名和共用 helper**：先改 owner 单复数、source_workers、destination_pool、wr_admission、resource_handoff、native_endpoint；提取 CleanupRetries。同步 imports、模块导出、文档/测试路径和源码注释，不改 native ABI。
2. **三个明确职责拆分**：transfer Parent/Child；wire/state 与 handshake/lane；destination policy/native。移动原有测试到相应文件，保留集成 harness。一次只搬一组，便于 review 生命周期变化。
3. **编排收敛**：集中 registry 的 source 扩展、封装 ParentSourceTracker，再拆 Fabric owner loop、Runtime config/worker jobs。Runtime 预算仍唯一、native handle 仍 thread-local。Child 自动 cleanup 入口统一属于后续语义调整，单独 review，不能混入纯搬家提交。

每批复用现有验证：fmt/diff、Storage `--features urma --offline --lib`、Client fallback 策略用例、Client 两种 feature 构建；仅碰 C shim/ABI 时重跑 shim tests。保留 close 失败、回复取消、source batch 取消、deadline、worker lost、flush identity、pool accounting 等既有测试。纯移动不新增镜像测试，不借目录重构修改协议版本、日志含义、provider gate 或 Storage GC。

本轮没有重复运行完整测试。修复提交验证为 Storage 234 passed/1 ignored，最终 URMA 复核 123 passed/1 ignored，Client 策略 8 passed、两种构建通过；详见 [生命周期修复](./urma-rm-read-lifecycle-fixes.md)。结构建议不构成真机并发和撤权验证。

## 6. 2026-10-10：按用户限定范围实施最小整理

基于 `7613714`，仅实施以下两批；前文完整目标布局仍是建议，不代表本轮全部落地。代码已提交 `442a057`，配套文档随本轮提交，未 push。

第一批仅重命名模块并同步引用：

| 原模块 | 当前模块 |
|---|---|
| `read_owner` | `read_registry` |
| `read_owners` | `read_table` |
| `read_buffer_pool` | `destination_pool` |
| `read_wr_credit` | `wr_admission` |

保留 `ReadOwnerRegistry`、`ReadOwners`、`ReadBufferPool`、`ReadWrCredits` 等现有类型和实现，避免扩展改名范围。

第二批将 `read_session.rs` 拆为：

- `read_transfer/child.rs`：`ChildTransfer`（原 `ChildTransportSession`）、Child driver/progress/timing、destination lease 与取消清理；Child 专用 native descriptor 转换与 deadline helper。
- `read_transfer/parent.rs`：`ParentTransfer`（原 `ParentSourceSession`）、source-state 通知、注册/发布/等待 drain/撤权、pending revoke 与 terminal；Parent 专用 segment generation 与 wire Offer 转换。
- `read_transfer/mod.rs`：模块导出和两端共用的小型 `protocol` 错误 helper。无 omnibus DTO 或兼容 session re-export。

client/server/harness 改为直接引用相应端；单 Piece 局部变量改名 transfer。保留原持久 lane/session 字段、错误字符串、日志字段及测量口径。原有测试随职责搬移；`read_session_harness.rs` 及真机测试完整路径不变。未拆 protocol/control、destination/native、Runtime/Fabric；未提取 CleanupRetries、改变 source tracker 或触碰 C shim。

验证：Storage **234 passed、1 ignored**；Client URMA fallback/cache **8 passed**；Client 启用/禁用 URMA 的 offline check 均通过，无 warning；最后局部变量改名后 Storage 全部 lib tests 再编译通过；fmt/diff 检查通过。逐段 token 比对确认 Parent/Child 生命周期、deadline、descriptor 转换和 driver 除类型名、注释与位置外一致，原有测试/helpers 共 12 项全部保留。未运行 ignored 真机 harness。

日志：`/tmp/urma-structure-storage.log`、`/tmp/urma-structure-storage-build.log`、`/tmp/urma-structure-client-tests.log`、`/tmp/urma-structure-client-check.log`、`/tmp/urma-structure-default-check.log`。运行使用本地 UMDK include 与 build-perftest lib；首次未设置 UMDK 环境的构建在 header 检查退出，设置正确环境后通过；Storage 控制面测试使用本地监听权限。

## 7. 2026-10-10：按确认布局归入 read 目录（历史试作，已回滚）

基于已提交的最小整理 `442a057`，按用户确认布局搬移 RM READ 模块。该目录搬移当时未提交，用户于 2026-10-12 确认已自行回滚、暂不执行。以下目录、入口与验证仅记录历史试作，当前采用 `442a057` 的平铺布局和原 harness 入口。此批未执行进一步职责拆解或清理策略合并。

```text
urma/
├── mod.rs
├── fabric.rs
├── runtime.rs
├── completion.rs
├── lane.rs
├── rendezvous.rs
├── error.rs
├── resource_handoff.rs
├── read/
│   ├── mod.rs
│   ├── registry.rs
│   ├── table.rs
│   ├── source.rs
│   ├── source_workers.rs
│   ├── destination.rs
│   ├── destination_pool.rs
│   ├── wr_admission.rs
│   ├── protocol.rs
│   ├── control.rs
│   └── transfer/
│       ├── mod.rs
│       ├── parent.rs
│       ├── child.rs
│       └── harness.rs
└── ffi/
    ├── mod.rs
    ├── shim.c
    ├── shim.h
    └── read/
        ├── mod.rs
        └── source.rs
```

- `read_registry/read_table/read_source_owner/read_source_workers/read_child_owner/read_protocol/read_control` 分别移为 `read/{registry,table,source,source_workers,destination,protocol,control}`；pool 与 WR admission 同归 `read/`。
- `read_transfer` 移为 `read/transfer`；继续使用 ChildTransfer/ParentTransfer 表达单 Piece 传输。持久控制连接仍在 control，native owner 仍由 Fabric/Runtime 协调。
- 通用结果交接/取消 helper `read_handoff.rs` 改为根目录 `resource_handoff.rs`。`ffi/read.rs` 移为 `ffi/read/mod.rs`，逻辑模块路径 `ffi::read` 不变。
- harness 从根目录移入 transfer，仅在 cfg(test) 注册。新完整入口与双进程自启动的 `EXACT_TEST_NAME` 同步为 `urma::read::transfer::harness::rm_read_memory_to_memory_session`；文件内运行说明同步。工具仓库和本 RM READ 文档没有引用旧完整路径，历史实现记录保留原先时点的文件名。
- 更新 client/server、Fabric/Runtime、FFI 测试的路径和必要可见性；read 内部资源模块用 pub(super) 供 URMA 范围调用，不扩大到 public API。没有更改类型实现、预算/退休算法、provider 证明、线程归属、Storage 消费阶段、协议、日志字段或 native ABI。

验证：搬移的 14 个原有文件逐个按路径转换与 rustfmt 结果比对一致（允许 harness 完整入口和职责注释更新）；Storage **234 passed、1 ignored**，新 harness 路径已被发现并按预期 ignored；Client URMA fallback/cache **8 passed**；Client 两种 feature 的 offline check 无 warning；fmt/diff 通过。没有运行真机 harness，不重复执行未变化的 C shim tests。

日志：`/tmp/urma-directory-storage.log`、`/tmp/urma-directory-client-tests.log`、`/tmp/urma-directory-client-check.log`、`/tmp/urma-directory-default-check.log`。本地 UMDK include/build-perftest lib 用于编译与离线测试。

## 8. 2026-10-12：注释复核

实际代码工作区为 `442a057`，检查前干净；第 7 节记录的未提交 `urma/read/` 目录搬移已由用户自行回滚，并明确暂不执行。本轮按实际平铺文件和 read_transfer 检查，不恢复目录搬移。

仅修正注释：

- destination pool 留存的是 idle、仍注册的 buffer，不是已关闭 buffer；Child reap/recycle 释放 owner charge 后，注册可能继续由 pool 持有并计入 pool budget。同步 registry、Child、Fabric、Runtime 和 Storage lease 描述。
- Source release 只释放当前 source 的 shared-token reference；共享 token ID 由 runtime close 释放。同步 Rust safety 注释和 C header，移除 C 注释中没有限定样本的 ~9 ms/Piece 成本断言。
- SourceRegistration::Rejected 表示依 shim rollback 契约无残留注册，并不保证从未调用注册 API。
- UrmaReadPieceLease::recycle 返回 ClientResult，失败返回错误，不返回 false；as_slice 允许不可变 CPU 借用，DMA 已退休。修正 ChildResources 旧的“不暴露 CPU buffer”描述及一个残留语句。
- retained Child cleanup 被调用方 await，使用共享一秒 deadline，不能描述为“不延迟当前传输”。

10 个文件非注释 token 与 `442a057` 完全一致；fmt/diff 检查通过。纯注释改动，没有增加或重复运行回归测试，没有访问真机。注释修正代码已提交 `a324d2c`，配套文档随本轮提交，未 push。
