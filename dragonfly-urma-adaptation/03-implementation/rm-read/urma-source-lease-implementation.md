# Parent SourceLease 首批实现

日期：2026-10-19。分支：`urma-cached-source`，基于 `d79c69c`。状态：首批P1a代码已提交 `114c96a`，配套文档随本轮提交；本轮没有真机验证。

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
