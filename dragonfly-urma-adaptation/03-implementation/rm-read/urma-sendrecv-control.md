# RM READ：可选 SEND/RECV 控制通道

日期：2026-10-19。分支：`urma-cached-source`。2026-10-20 已提交代码 `ff3814a`、B7 `4f4b405`，配套文档随本批提交，均未 push；没有真机验收或性能结论。

## 范围

Parent/Child 的 BufferReady、SegmentOffer、ReadDone、Done 等现有 READ 控制帧可选择通过 URMA SEND/RECV 传输。复用现有帧编码、身份检查和传输状态机；bulk 数据仍使用 READ。注册策略 piece/cached、Storage 写入及普通 GC 保持原逻辑。没有抽公共 Rust 库，也没有重构 Storage 生命周期。

默认 `controlTransport: tcp`，显式开启才走 SEND/RECV。TCP 仍用于初始握手交换 descriptor，并保留为连接断开检测；握手后不承载 SEND/RECV 会话的控制帧，不在活动会话内静默切回 TCP。原有外层下载失败回退策略仍然存在，B7 要求 fallback=0。

## 配置与兼容性

两端相同配置，例如：

```yaml
storage:
  server:
    urma:
      read:
        controlTransport: sendrecv
        controlBytes: 16MiB
```

其它 URMA 必需配置沿用当前模板。`controlBytes` 默认 16 MiB，是每进程独立控制 Buffer 预算，不从 sourceBytes/destinationBytes 扣除。每个控制端点预投 32 个 4 KiB RECV Slot，加 1 个 4 KiB SEND Slot，物理注册共 132 KiB；预算不足拒绝创建。预算只覆盖控制注册 Buffer，不代表进程全部堆内存、CQ 或 provider 元数据。

DFUR READ **v7** 新增控制传输能力协商，两端模式必须一致；descriptor 格式版本仍 1，discovery 仍 4。**TCP 模式也要求两端同时升级，拒绝 v6 及更早版本。** 不通过复用版本号兼容不同 wire。

## 调用与队列

1. TCP Connect/Connected 交换 READ descriptor 和独立控制 descriptor；先预投 RECV，再发布端点。
2. 每条 lane 独立控制 Jetty、SEND CQ、RECV CQ，与 READ endpoint/WR credit 分离。
3. `sendrecv_control.rs` 把现有字节流分为不超过 4096 B 的 SEND 包，16 B 头携带 session generation 和单向递增序号，数据最多 4080 B。有限重排窗口 32，拒绝错代次、重复和越界包。
4. `native_control.rs` 管理 Slot、WR、CQE 和关闭。单 lane 仅一个 SEND 在途，CQE 到达后才允许复用 TX Slot；接收通道有界，消费跟不上时保留已完成 RX Slot，等消费后补投。
5. `ReadLaneControl` 仍负责业务帧分发、每 Piece 路由及超时；新的适配器只替换传输。

所有 native 创建、post、poll 和关闭仍由现有 Fabric owner 执行，原生句柄不跨线程共享；sourceWorkers 只负责原有注册/注销。控制 CQ 加入 owner 推进循环，不因 READ 暂无 WR 而停止轮询。尚未把 poll 拆成独立线程。

端点有独立的进程内递增 ID，命令/取消 guard 同时核对 lane ID 和控制端点 ID，防止 lane ID 复用后的迟到取消关闭新端点。

## 资源关闭

- 正常桥接 EOF、TCP 断连、协议错误或取消会停止新 SEND，并将控制 Jetty/JFR 转 ERROR，继续 poll。
- 对明确拒绝的 native post 不保留 WR；成功或结果不确定的 post 都继续持有 WR 和 Buffer。
- 仅对应 CQE 或匹配端点/CQ 的终结 flush 证据允许回收已提交 WR。完成前不注销 Buffer，不提前关闭 target/Jetty/CQ。
- 无法确认注册或 flush/关闭失败时继续保留资源和预算，参与 Runtime 关停判定。超时不是 DMA 已停止的证明。
- 控制失败通过字节流 EOF/错误触发原有 lane 失败处理，不修改 cached Source 的共享租约规则。

普通关停不伪造协议错误日志；实际错误保留诊断。社区 PR 前仍须执行[实验日志清理提醒](./status.md#社区-pr-前必须提醒删除实验日志与数据埋点)。

## 已完成的离线验证

- Storage：310 passed / 0 failed / 1 ignored（包含原有本地 TCP 测试，串行运行）。
- Config：48 passed；Client 启用与禁用 URMA 的 offline check 通过。
- C shim：13 组通过，覆盖 SEND/RECV 成功、明确拒绝、不确定提交、边界及 WR 存活期间禁止释放 Buffer。
- 新增握手模式/版本拒绝、有限重排、descriptor 截断、20 KiB 字节流跨包传输、错误代次及迟到 guard 不关闭替换端点的回归。
- B7：141 tests passed，新增实际协商校验，不接受仅配置开启的证据。

这些测试使用现有无硬件 Runtime 测试、模拟 owner 命令和 native API 替身，不能证明真实 provider 的 SEND/RECV、flush 或拥塞行为。

## B7 与后续真机门禁

工具仓库 `urma-b7` 增加：

| SEND/RECV case | TCP 对照 |
|---|---|
| `read-sendrecv-piece32-cc16` | `read-registration-piece32-cc16` |
| `read-cached-region256-sendrecv-piece32-cc16` | `read-cached-region256-piece32-cc16` |

均为 1 GiB 文件、32 MiB Piece、CC16、workers0，warmup1 + sample3。默认模板无需修改；case overlay 设置模式和预算，旧 READ case 显式恢复 TCP，避免基础 YAML 遗留配置污染。B7 从两端完整日志核对 `control_transport=Sendrecv`，写入 `result.controlEvidence`，继续校验内容、零 fallback、生命周期及 Cached 复用。命令见工具 README 的 SEND/RECV 章节，绑定 `192-223`。

真机按以下顺序执行，失败先定位，不放宽门禁：

1. 双端同版本，Piece + SEND/RECV 冒烟，确认内容、两端实际模式、零 fallback 和进程安全关闭。
2. 相同注册策略做 TCP/SENDRECV A/B，再测 Cached Region。保留原始日志、manifest 和环境版本；先看正确性，再比较 READ/控制等待、Storage 及端到端时间。
3. 低 READ credit、接收消费拥塞、取消/断连/flush/重连；验证终结消息和关闭能推进，旧 guard 不影响新连接。
4. 同 Task 多 Child（中断其中一个）、预算压力/淘汰/shutdown、未完整文件和短尾 Piece；之后扩展 1→7/7→1。

当前 Cached 数据不能证明控制面是主瓶颈；本轮不承诺 SEND/RECV 吞吐提升，不改变默认注册策略或线程数。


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
