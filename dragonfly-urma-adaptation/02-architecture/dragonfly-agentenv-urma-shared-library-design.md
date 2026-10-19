# Dragonfly / AgentENV URMA 公共库与注册缓存方案

日期：2026-10-16。状态：架构提案，尚未实施；配置名、公共 API 和模块名为建议，不是当前可用接口。

2026-10-19补充：[分批实施计划](../03-implementation/rm-read/urma-shared-library-implementation-plan.md)；[workers补测](../04-performance/rm-read.md)。方案仍未实施。

## 2026-10-19 实施范围收窄

用户明确不希望为未来抽库提前抽象。先在Dragonfly实现注册缓存/GC及SEND/RECV控制，代码沿用现有项目类型和错误；仅保持native资源、Storage和传输状态机的必要职责边界。公共Rust库及AgentENV接入改为后续评估项，不是当前前置或必交付。下文第6节和阶段D保留为候选范围，是否抽取以稳定实现与第二消费者需求为准。当前执行范围以[修订实施计划](../03-implementation/rm-read/urma-shared-library-implementation-plan.md)为准。

## 1. 本轮方向与适用范围

用户与 SE 讨论后提出：控制消息参考 AgentENV 改用 URMA SEND/RECV；保留逐 Piece 注册，同时允许共享注册缓存，接受 Storage GC 集成；评估两项目共用 Rust 库。后续进一步收敛：整文件与 Region 不作为两种独立机制，小文件作为一个 Region，大文件按注册范围上限拆分并按需注册。

**建议统一为 SEND/RECV 控制消息 + READ 数据传输 + 可选的注册缓存。** Piece 继续作为 Dragonfly 调度、下载、CRC 和落盘单位；注册粒度、缓存寿命和 READ WR 大小分别定义。

- 配置只暴露 `piece / cached` 两种注册模式，不再要求用户区分 `file / region`。
- `cached` 以 `maxRegionBytes` 为单个注册范围上限。文件不超过上限且内容完整稳定时，整体作为一个 Region；更大文件只注册被访问的 Region。
- 同 task 的范围读取授权已由用户接受；不重新要求 exact-Piece 权限隔离。仍须隔离不同内容实例、处理未完成范围和退休撤权。
- 用户接受 GC 耦合，允许建立 Storage 与注册缓存的正式生命周期接口；GC 不直接操作 native handle。
- 公共库复用 URMA 资源、控制消息通道、READ、注册缓存与 lease。业务调度、内容身份、完成状态和落盘留在两项目适配层。
- 当前环境由多人共享，用户要求暂停真机测试；本文不安排或启动实验，也不宣称性能收益已确认。

本提案补充并更新后续方向，不把候选能力算作已完成。当前 TCP 控制面、逐 Piece source、DFUR v5 的基线见 [RM READ 主文档](./dragonfly-urma-rm-read-design-and-roadmap.md)和[实现状态](../03-implementation/rm-read/status.md)。

## 2. 源码依据与已有原型

| 对象 | 本次评估依据 | 可参考部分及限制 |
|---|---|---|
| Dragonfly | `urma-rm-read-only-cleanup`，`d79c69c` | owner/Fabric、逐 Piece source、destination pool、source workers、WR 背压、失败保留；生产控制面仍为 TCP |
| Piece Region 原型 | `urma-read-piece-region`，`c9a7411`，基于 `90660ca` | 共享 lease、注册预算/LRU、GC 延期和范围 Offer；尚未结合当前线程池与生命周期修复，不宜直接整分支合并 |
| AgentENV | `p2p`，`a066e16` | `UrmaOps`、独立 CQ reactor、SEND/RECV catalog、整 artifact 注册；回收与错误保留尚不能直接作为公共库契约 |

关键代码：Dragonfly 的 `urma/read_control.rs`、`read_protocol.rs`、`read_transfer/`、`read_source_workers.rs`；AgentENV 的 `src/p2p/urma/catalog.rs`、`context.rs`、`segment.rs`、`transport.rs`。本轮没有修改两项目业务代码。

AgentENV catalog 使用固定 4 KiB JSON 控制缓冲，服务循环接收请求、解析、返回 descriptor；它不是 Dragonfly 并发 Piece 控制协议的现成替代品。当前 AgentENV 的 `unpublish` 先移除 backing 再调用注销，部分注销错误被忽略，缓存淘汰缺少完整在途保护。这些行为必须在接入公共库时修正。

历史对照与源码分析见 [Dragonfly / AgentENV 对比](./dragonfly-urma-sendrecv-read-and-agentenv-comparison.md)；历史三模式比较供解释取舍，本轮统一配置以后文为准。

## 3. 控制通道：SEND/RECV，数据通道：READ

### 3.1 迁移边界

首次节点地址、EID/Jetty 和能力发现沿用现有发现接口，或由双方约定的服务发现提供。不能在尚未获得远端 endpoint 时要求先发 URMA 握手。稳定连接后的请求、Offer、ReadDone、Done、取消和错误消息迁入 SEND/RECV。

控制消息传输与业务状态机分开：现有 identity、generation、取消、deadline 和退休规则仍需保留；将 TCP 字节流换成消息通道不应顺便删除这些规则。SEND/RECV CQE 是本地资源退役依据，不自动代表对端业务已经处理消息，更不代表远端 READ 授权已撤销。

### 3.2 必须满足的通道契约

| 项目 | 要求 |
|---|---|
| 控制缓冲 | 有界、长期注册的 LOCAL_ONLY SEND/RECV buffer；接收端预投多个 RECV，解析/复制完成后补投；发送端等 WR 退役后复用 |
| 并发路由 | session generation + transfer ID，支持多 Piece 并发和响应乱序；旧连接消息不能命中新连接 |
| 流控 | 新请求受限，Done/取消等终结消息有保留容量；不能因 READ 占满实际 JFS 而无法发送完成消息 |
| CQE | 明确分辨控制 SEND、RECV 与数据 READ，WR ID 不能碰撞；每个 WR 恰好退役一次 |
| 消息编码 | 明确消息大小上限、版本、长度和校验；重新核对 descriptor/locator 大小，不直接继承 AgentENV 4 KiB 假设 |
| 失败与重连 | SEND/RECV 错误、缺少 RECV credit、断连、旧响应、超时和 shutdown 都进入明确状态；失败缓冲保留至 native 不再使用 |
| 线程 | 慢注册/注销不阻塞控制推进；接收/发送处理不能持有全局锁等待 native 或远端 ACK |

控制额度隔离必须覆盖物理队列容量。可以使用专用控制 endpoint/队列，也可以在共享资源中保留容量；具体拓扑需在接口设计阶段确定。只有独立软件计数、却仍能把实际 JFS 填满，不满足此要求。

保留当前 TCP 实现用于迁移期对照和故障定位；首次升级要有能力/版本协商。不能在有活跃 READ 时静默切换到另一控制通道并遗失原会话资源。新协议的确切版本号在编码方案确定后分配，不直接复用旧 Region 原型的 DFUR v6 编号。

## 4. 统一注册策略：piece / cached

以下仅为配置草案，不应直接复制到当前 dfdaemon：

```yaml
storage:
  server:
    urma:
      read:
        registration:
          mode: cached          # piece / cached
          maxRegionBytes: 1GiB  # 示例：单个注册范围上限，并非建议默认值
```

第一版建议缺省仍为 `piece`，显式启用 `cached`；最终默认需实现及稳定性验证后决定。上限不等于预分配大小，也不保证每次都注册满上限。

### 4.1 范围选择

| 内容状态 | cached 模式行为 |
|---|---|
| 完整稳定文件 ≤ 上限 | 一个 Region 覆盖实际文件，按首次请求注册 |
| 完整稳定文件 > 上限 | 划分有界 Region，请求访问到哪个才注册哪个；尾部按实际长度 |
| 文件仍在下载 | 只选择已完成、内容稳定且连续的 Piece 范围；不能把未完成或正在写入的邻片一并发布 |
| 候选范围有缺片 | 不等待邻片，退到当前可用 Piece/更小完整范围 |
| 非磁盘 backing 或不能直接映射 | 第一版保留原 Piece 路径，不假装具备共享文件 Region 缓存 |
| 候选大范围预算不足 | 尝试更小且完整的范围/单 Piece；仍不足则按 deadline 等待准入或走既有失败/fallback策略 |

Dragonfly 的范围尽量按完整 Piece 和页边界对齐，大小不超过上限；边界选择要确定，避免同一范围产生大量重叠注册。末端按实际有效内容发布，native 对齐处理不能使未完成内容成为有效读取范围。AgentENV 无 Piece 元数据时可按稳定的字节窗口划分。

如果单个 Piece 本身大于配置或 provider 的单 Segment 上限，不能偷偷突破上限。第一版明确返回该范围不支持并交由既有上层处理；若以后支持一次 Piece 对应多个注册对象，需要单独设计多 Offer/lease，不与 READ WR 分块混为一谈。

mmap 只保留文件映射，不代表注册内存没有驻留/pin成本。一个 100 GiB 文件、1 GiB 上限可以对应多个 Region，但不能因首次请求将整个文件全部注册；驻留集合由字节预算和淘汰策略约束。

### 4.2 粒度、缓存寿命与 WR 大小

- `piece` 首版维持当前按传输注册/撤权，作为兼容基线。
- `cached` 的物理注册跨传输存活，每次 Piece/字节范围读取持有自己的 lease；整文件仅是覆盖整个文件的 Region。
- READ 长度按 Piece/请求剩余范围和双方 provider 能力切分；例如 1 GiB Region 不要求一次发出 1 GiB WR。
- 线程池与范围缓存可以组合。线程池提高 miss/淘汰处理并发，缓存通过复用减少操作次数，二者不是二选一。
- 底层注册管理应把范围和寿命分别建模，避免以后支持小范围缓存时再重写资源机制；第一版用户配置不扩展成大量组合开关。

### 4.3 预算与缓存身份

继续使用总/source/destination/quarantine 及 per-peer 预算。共享物理注册只计一次；每 peer 的活跃读取 lease 另做准入，不重复把整个 Region 计为该 peer 的物理内存，也不取消 peer 限额。

缓存 key 包含内容实例/generation、打开同一 fd 得到的 backing 身份、字节范围和权限；不能仅依赖路径或 artifact/task 字符串。相同 key 的并发 miss 合并注册。阻止重叠 Region 无界累积，活跃注册不因范围升级被覆盖。

LRU/条目数只是辅助上限，必须有字节上限。缓存预算满时优先回收无活跃 lease 的项；注销/撤权失败继续占用资源和预算，不能先从账面删除再释放失败的 native backing。

## 5. 生命周期与 Storage GC 契约

统一对象关系：一个注册对象拥有 backing、native Segment、generation 和物理预算；多个 TransferLease 引用它。lease 不是仅靠 Rust Arc 计数就能证明远端无访问，失败会话必须有单独的远端排空/撤权依据。

```mermaid
flowchart TD
    A[Storage提出退休或GC] --> B[禁止该内容实例的新lease]
    B --> C[终结已有传输并处理不确定远端读取]
    C --> D[注销并取得部署栈有效的撤权证明]
    D --> E[释放backing与预算]
    E --> F[Storage完成删除并计入回收空间]
    C --> G[无法证明安全时延期并保留资源]
    D --> G
```

正常完成时，Child 退役本次 READ WR、结束对 import 的使用，再确认读取完成。Parent 释放本次 lease；cached 对象继续注册，不逐 Piece 注销。第一版保留业务完成 ACK；不能因为改用 SEND/RECV 或引入缓存，就直接照搬 AgentENV 省略全部完成协议。

缓存凭证在缓存对象有效期间覆盖整个 Region，包括它作为整文件的情况。关闭新 lease 只关闭软件准入，不能阻止旧 descriptor 的硬件读取；真正释放/复用 backing 前仍须完成有效撤权。取消、超时和EOF不单独构成远端读取结束证明，token/generation的软件更新也不等于撤权。

Storage 与注册管理约定三个方向的接口（名字待定）：

1. 获取稳定 backing：提供内容身份、已完成范围、映射/持有句柄及禁止覆盖/truncate的保活约束。
2. 退休内容实例：阻止新获取，驱动 lease 终结与缓存淘汰，返回完成或延期状态。
3. 确认回收：仅在安全释放后允许 GC 删除并计入回收空间。

具体操作必须解决打开/注册与GC退休之间的竞态；例如由Storage发放共享保活许可，GC先建立退休屏障再取得独占删除许可。GC与native操作之间不持有Storage全局锁。外部unlink不等同于回收完映射和pin资源，内容覆盖/truncate则必须禁止或严格协调。

正常、取消、连接断开、lost reply、注册结果不确定、native注销失败、shutdown都使用同一套资源保留规则。普通 unregister 返回成功是否等价于撤权完成，仍取决于部署provider契约；换控制通道或注册粒度不消除此前的验证前提。

## 6. Rust 公共库的职责

建议先一个 Rust crate，内部按职责分模块；确有构建/发布需要时再拆 `-sys`。初版不以crate数量作为架构目标。

| 公共库负责 | 项目适配层负责 |
|---|---|
| UMDK FFI、native handle和能力查询 | Dragonfly Task/Piece/元数据与调度 |
| Endpoint/Peer、WR ID、CQE路由和有界额度 | AgentENV artifact/catalog/发现策略 |
| SEND/RECV消息通道、READ提交和完成通知 | 两项目各自业务协议与授权决策 |
| 注册对象、TransferLease、退休/撤权、失败保留 | 内容是否完整稳定、允许读取哪些范围 |
| 注册缓存、字节预算、淘汰机制、worker执行机制 | Piece或字节Region的范围选择与配置映射 |
| 通用观测接口与错误分类 | CRC、落盘、scheduler更新、GC实际删除 |

库接收有身份、范围和保活契约的 backing，返回注册对象和读取lease；不直接接收 Dragonfly Storage，也不执行 AgentENV文件删除。业务类型和上层错误可在适配层转换。低层不能向上层随意暴露可释放的裸handle。

运行时不在公共API上承诺“任意native handle可跨线程调用”。先保留owner/CQE协调和受控source worker边界，逐步抽象提交、完成和慢操作执行；借鉴AgentENV独立reactor和Mock UrmaOps，而不同时强制重写全部线程拓扑。FFI采用统一、可核对SDK布局的实现，避免两项目分别维护不同的结构体/bitfield定义。

公共库的显式close/shutdown需要报告未完成资源；Drop不能在失败/仍有WR时无条件释放backing。失败保留、deadline、完成前取消和回复交接必须是契约的一部分。

共用库不自动形成跨项目线协议互通。若以后要求AgentENV和Dragonfly相互读取，还须另定对象身份、发现、消息编码、授权和版本协商；本轮不把互通作为默认交付目标。

## 7. 分步实施建议

| 阶段 | 工作 | 可评审结果 |
|---|---|---|
| A | 定义Backing、注册对象、lease、退休结果、消息通道接口；确定队列/控制保留容量 | 接口草案、资源状态表、预算规则；两项目确认适配边界 |
| B | 在Dragonfly落统一注册管理，兼容piece并加入cached；整文件自然成为小Region特例；接入GC | 当前基线回归、范围选择与并发miss合并、GC/失败回收测试 |
| C | 迁移SEND/RECV控制通道，保留业务状态机与迁移期TCP对照 | 版本/发现、消息背压、CQE路由、取消/断连/shutdown验证 |
| D | 将稳定的公共机制逐步抽库并接入AgentENV，修正其backing与注销顺序和在途保护 | 两个消费者使用同一库、相同生命周期回归和构建检查 |

阶段A先确定抽库方向；B/C可以独立提交与评审，不一次改变控制通道、注册粒度和线程拓扑。旧Region原型提供设计与测试素材，移植时逐项覆盖当前修复；不恢复已被用户回滚的 `urma/read/` 目录搬移。

## 8. 验证边界与待定项

离线至少覆盖：小文件/超大文件/尾Region/缺片/非页对齐/单Piece超限、同key并发miss、跨Child共享、预算与LRU、GC与新lease竞态、路径替换和禁止写入、注册/注销失败保留、取消/lost reply/shutdown；控制通道覆盖RECV耗尽、实际JFS容量耗尽时终结消息仍可推进、乱序与旧generation、native完成前释放缓冲等情况。

环境可用后再验证：piece/cached × workers=0/2/4，同条件注册次数与注册字节、命中率、首片、完整下载、READ和Storage区间、GC延期、retained/quarantine；随后测多Child和长期稳定性。SEND/RECV控制与缓存收益应分别A/B，不能把减少逐片注销的收益全部归因于换控制通道。

本轮仍待确定：正式配置默认值和非法组合处理；跨Piece注册范围算法；控制队列物理拓扑/容量；新协议编码与版本；公共crate名称/发布方式；缓存idle淘汰与GC接口具体签名。这些是实施前的设计任务，不要求当前恢复真机测试。

后续向社区提交PR时，仍须按[状态页约定](../03-implementation/rm-read/status.md)提醒删除本次适配新增的实验日志和性能数据埋点；公共库设计不应把这些实验字段固化为稳定API。
