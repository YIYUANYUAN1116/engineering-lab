# Parent SourceLease 首批实现

> 提交更新：P1b/P2a/P2b代码已合并提交 `e9bdc2d`，未push；下文“尚未提交”为实施当时记录。生产cached仍未启用。

日期：2026-10-19。分支：`urma-cached-source`，基于 `d79c69c`。状态：首批P1a代码已提交 `114c96a`，配套文档随本轮提交；本轮没有真机验证。

> 后续P1b已在同分支继续实现，尚未提交，详见文末。以下P1a范围描述对应提交 `114c96a`，不将其后的能力追溯算入该提交。

## 范围

用户明确不希望为公共Rust库提前抽象。当前先在Dragonfly内部实现实际需要的资源生命周期，公共crate和AgentENV迁移延后；完整顺序见[修订实施计划](./urma-shared-library-implementation-plan.md)。

第一批将ParentTransfer中分散的published_source和source_guard收拢为具体的SourceLease，由现有逐Piece生产路径实际使用。没有引入通用trait、crate或占位配置。

- native Source、backing与物理预算继续由现有Fabric owner/source workers持有。
- SourceLease只记录当前传输的source身份、完整transfer identity、暴露/排空状态和清理guard；不拥有或释放Segment，不凭Drop推断DMA或撤权已完成。
- 本批不是完整共享source注册模型：物理source仍与原peer/owner路径关联，尚未实现缓存、跨Child共享或GC新接口。
- TCP控制、DFUR v5 wire、逐Piece注册、workers默认0、WR背压、预算和Storage消费保持当前行为。

## 生命周期

| 状态 | 进入条件 | Drop/取消行为 |
|---|---|---|
| RegistrationUncertain | 注册结果不确定，保留资源身份 | 沿现有retained路径保留；不允许发布/排空 |
| Unpublished | 确定注册成功，尚未发送Offer | 现有未发布source清理策略 |
| Exposed(generation) | 在发送Offer之前设置；消息可能已对远端可见 | 禁止使用未发布快速清理，沿retained路径 |
| ChildDrained(generation) | ParentReadState验证ReadDone或完整CancelDrained后 | 仍保持清理guard；不是撤权证明 |
| Released | native unregister及独立撤权契约下的backing release成功 | 解除guard，不再发起重复清理 |

发送Offer之前先切换guard；不能等send返回后才认为远端可能持有descriptor。注册失败、wire编码失败、发送取消、控制超时、retire失败及native清理错误均不能在租约层绕过原保留规则。

PendingSourceRevoke增加本次完整transfer identity。进入撤权和解除guard均核对source ID、session/transfer/metadata identity与segment generation；旧会话、其它source或尚未排空的租约不被接受。资源层的排空记录由已验证的协议动作触发，不另行解析或代替READ协议状态机。

source释放仍要求调用方声明的部署provider契约，普通ACK、EOF、timeout或unregister成功本身都不被升级为撤权证明。成功后先解除已释放资源的guard，再通知SourceState::Released，最后发送原Done/Cancelled。

## 改动文件

- `urma/read_source_lease.rs`：具体资源租约状态与5个无硬件回归。
- `urma/read_transfer/parent.rs`：接入注册、Offer暴露、Child排空、撤权和完成流程。
- `urma/mod.rs`：模块声明。
- `urma/read_source_owner.rs`：修正“未接生产”的过时头注释；实际仍由owner/worker使用。

同时修正register_ns注释：它包含owner/worker准入与排队，native子阶段单列；没有新增日志或计时字段。

## 验证

- Storage完整：248 passed、0 failed、1 ignored（provider真机harness）。
- 新增5个回归：各阶段取消保留、发送前guard切换、不确定/重复发布拒绝、错误source/session/transfer/metadata/generation拒绝、成功释放只解除一次guard。
- Client启用URMA与默认构建的offline check均通过，无warning；fmt与diff检查通过。
- 首次沙箱运行有4个既有TCP sendfile测试因本地socket创建被禁止而失败；允许本地socket后完整重跑通过。没有修改测试以掩盖环境限制。
- 使用本地UMDK头与build-perftest liburma离线构建，没有访问provider。日志在 `/tmp/urma-source-lease-tests.log`、`/tmp/urma-source-lease-client-check.log`、`/tmp/urma-source-lease-default-check.log`。

## 接下来

继续完成P1剩余工作与P2：物理注册owner与传输lease的多对一关系、独立预算和关闭规则，再接入有界缓存、范围与GC。当前SourceLease是逐Piece路径的实际起点，不应据此宣称cached模式、共享Region或公共库已经实现。

## 2026-10-19 P1b：物理注册与peer使用记账分离（尚未提交）

P1a代码已提交 `114c96a`；配套方案、台账与性能归档已提交文档仓库 `d8947ab`，均未push。本节记录后续工作，不属于上述代码提交。

### 已接入的变化

- ReadOwnerRegistry中的物理Source使用内部id-zero作用域，不再使用首个Child的peer身份作为物理owner作用域。id0不能作为网络peer激活；wire descriptor、DFUR v5及lane ID不变。
- Source entry维护独立的opaque租约ID、peer代次和使用字节。全局usage计物理注册一次，peer_usage计各自租约字节/条目；两者不要求求和相等。
- 现有同步注册与worker注册通过原reserve入口自动完成“物理预算+初始专用Piece租约”的双重准入；peer租约不满足时，在native开始前撤销物理预留。现有逐Piece行为仍保留整Piece的peer charge，直到最终安全释放。
- 注册表具备单物理Source、多peer lease的记账和退休规则。某个peer进入drain不会退休另一个活跃peer仍在使用的注册；旧lease不能释放新lease，peer ID仅在其旧租约归零后允许新代次。
- 释放租约不释放native/backing/物理预算。idle注册可继续存在，GC/显式退休或shutdown后仍需经过既有provider证明才能真正reap。
- 独立Piece路径的初始租约由原native释放证明一并收尾；其它租约未释放时，同步reap闭包执行前、worker清理派发前都返回SourceBusy，不能只在注销完成后检查。

### 完成边界

这是注册表和实际Piece准入路径的基础改动。尚未在生产中将多个远端transfer挂接到一个注册、未建立缓存key/内容generation/single-flight，也未提供cached配置、GC新接口或SEND/RECV。当前默认仍逐Piece注册。后续cached需要显式关联传输identity与opaque lease ID，并由缓存对象接管物理Source生命周期，不能把原Piece的退休动作直接当作共享lease释放。

### 验证

- 新增8个回归：物理与peer额度独立、共享时的peer drain/代次隔离、额外lease在native前阻止清理及失败保留、不同source/registry的lease身份隔离、租约准入失败回滚、idle保留与shutdown、lease序号不回绕、worker派发前检查。
- Storage完整256 passed、0 failed、1 ignored；Client启用URMA/默认offline check通过，无warning；fmt/diff通过。未访问provider。
- 完整回归发现拆分准入后destination可能先报Capacity再报QuarantineLimit，已恢复quarantine作为全局停止原因的原优先级，重跑完整通过，未改旧测试预期。
- 日志：`/tmp/urma-source-accounting-full.log`、`/tmp/urma-source-accounting-client-check.log`、`/tmp/urma-source-accounting-default-check.log`。
