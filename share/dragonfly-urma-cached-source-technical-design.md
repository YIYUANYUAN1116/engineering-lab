# Dragonfly URMA RM READ 技术方案

## 文档信息

| 项目 | 内容 |
|---|---|
| 版本 | 1.0 |
| 日期 | 2026-10-24 |
| 代码分支 | `urma-cached-source` |
| 本地代码基线 | `7db3643`，`feat: destination-layout`；生成文档时工作区干净 |
| 适用范围 | Dragonfly Rust Client 的 dfdaemon Peer 间 Piece 传输 |
| 核心能力 | URMA RM READ、Piece/Cached Source、可选 SEND/RECV 控制、注册资源生命周期和预算 |
| 文档性质 | 当前分支实现汇总与后续验收方案；历史方案以本页说明的实际范围为准 |

本方案依据当前分支源码整理。文中“已实现”表示代码存在，“用户实测”表示会话中提供的真机摘要，“待验证”表示尚无充分真机证据。已有测试数量与性能均标明具体阶段，不将离线测试或历史 SEND 数据当作当前 READ 硬件验收。

## 目录

1. [方案摘要](#1-方案摘要)
2. [目标、范围与关键决策](#2-目标范围与关键决策)
3. [整体架构](#3-整体架构)
4. [单 Piece 端到端流程](#4-单-piece-端到端流程)
5. [Source 注册策略与 Region Cache](#5-source-注册策略与-region-cache)
6. [协议与控制传输](#6-协议与控制传输)
7. [线程、并发与背压](#7-线程并发与背压)
8. [资源所有权、退休与关闭](#8-资源所有权退休与关闭)
9. [Storage、GC 与文件身份](#9-storagegc-与文件身份)
10. [Child 目的 Buffer 与落盘](#10-child-目的-buffer-与落盘)
11. [配置、预算与部署](#11-配置预算与部署)
12. [性能证据与指标解释](#12-性能证据与指标解释)
13. [验证矩阵与上线步骤](#13-验证矩阵与上线步骤)
14. [实现文件与职责](#14-实现文件与职责)
15. [后续工作与社区提交准备](#15-后续工作与社区提交准备)
16. [参考资料](#16-参考资料)

## 1. 方案摘要

在 Dragonfly 原有 Task/Piece 调度与 Storage 体系内增加 URMA RM READ 数据面。Scheduler 仍返回可用 Parent；Child 仍按 Piece 下载、校验并提交本地元数据。URMA 负责完成 Parent 已有内容到 Child 已注册目的内存的传输。

核心链路为：

```text
Parent 收到 Piece 请求
  → Storage 获取当前已完成 Piece
  → 根据注册策略准备 Source
      Piece：当前 Piece 独立注册
      Cached：当前文件实例查询缓存，命中复用，未命中检查完整文件后注册固定 Region
  → 发布 descriptor 和 Piece 位置
  → Child 发起 READ，消费 CQE 并排空 import
  → 完成 Parent 租约/撤权与终结控制交换
  → Child 从目的注册内存校验、写入 Storage
  → 回收目的 Buffer，提交原有 Piece 完成状态
```

Cached 的复用单位是物理 Source Segment，传输和业务完成单位仍是 Piece。文件小于等于 `maxRegionBytes` 时，一个 Source 可以覆盖整个文件；更大文件按 Piece 对齐的固定 Region 按需注册，不在启动时注册整个大模型文件。

当前生产配置默认仍为 `registration.mode: piece`、`controlTransport: tcp`。Cached 与 SEND/RECV 都已实现，可显式启用。目前正常路径的用户真机结果支持基本传输和 Source 复用，完整多 Child、异常撤权、淘汰和长时间运行验收仍需补充。

## 2. 目标、范围与关键决策

### 2.1 目标场景

- Nydus/容器镜像：不同 Task 的 Piece 长度可能不同，强调按需获取、短尾片、缓存和并发资源上限。
- AI 模型/大文件：完整副本被多个 Child 重复读取，强调注册摊销、固定窗口和有界注册内存。
- 超节点内 P2P：支持一个 Parent 对多个 Child，或一个 Child 从多个 Parent 获取 Piece；共享进程资源需要预算和背压。

URMA 吞吐目标需同时看传输核心与完整下载。完成一次 READ 不等于 Piece 已写入 Storage，传输核心接近 perftest 也不意味着完整下载可以达到同样速率。

### 2.2 当前范围

| 项目 | 本分支实现边界 |
|---|---|
| Bulk 操作 | RM READ；不引入 WRITE/SEND_IMM bulk |
| TP 类型 | 可配置 RTP/CTP，默认 CTP；依部署 provider 实际能力验证 |
| Source 策略 | Piece；普通完整磁盘 Task 可选 Cached |
| Persistent/PersistentCache | 保留 Piece 路径，暂不支持 Cached |
| 控制传输 | 默认 TCP；可选 URMA SEND/RECV，初始描述符交换仍用 TCP |
| Storage GC | 沿用原删除流程；不调用 Fabric、不等待 native 注销 |
| 文件生命周期 | 复用已完成内容不再覆盖的原有约定，FD/mmap 保活与文件实例身份由 URMA 薄适配管理 |
| 公共 Rust 库 | 暂不抽取；不为未来共享库提前扩大当前改动 |
| 性能实验 | B/C 与独立 perftest 对照仅作测试工具，不改变生产下载完成语义 |

### 2.3 关键取舍

1. **完整普通文件才使用 Cached。** 未完成文件继续走 Piece，避免引入部分完成区间的生产注册编排。
2. **File 是单 Region 的特例。** 不另建一套 File 注册和生命周期实现。
3. **单 owner 协调 native READ。** 通过命令与异步回复对接调用者；源注册/清理可由专用 worker 并发承担。
4. **物理 Source 与传输 lease 分离。** 一个 Region 可复用，多条 lease 分别关联 peer 和本次 transfer identity。
5. **GC 与缓存独立。** 文件删除后的旧 backing 可以短期保留，优先降低对普通 Storage 的侵入。
6. **失败不提前释放。** 时间到、EOF、任务被取消、引用计数归零都不是 DMA 停止或远端授权失效的充分证据。

未采用先前讨论的 TaskFileLifecycle、Storage Snapshot 总体封装、PieceWriteTicket/Claim 写入改造和 GC 同步屏障。这些历史设计不能作为本分支的运行前提。

## 3. 整体架构

```mermaid
flowchart TB
    S[Scheduler 返回 Parent] --> D[Child Piece Downloader]
    D --> UC[UrmaReadClient / ChildTransfer]
    UC --> CT[TCP 或 SEND/RECV 控制]
    CT --> PS[Parent URMA Server / ParentTransfer]
    PS --> ST[现有 Storage 完成 Piece 接口]
    ST --> SC[Source Cache / Piece Source]
    SC --> PF[Parent Fabric 与 Runtime]
    UC --> CF[Child Fabric 与 Runtime]
    CF --> RD[URMA one-sided READ]
    RD --> PF
    CF --> DL[已完成 READ 的目的 Lease]
    DL --> CS[Child Storage CRC 与 pwrite]
    CS --> REC[目的 Buffer 回收与 Piece 元数据完成]
```

### 3.1 三层职责

- **接入层**：Downloader、Client、Server 适配原 Piece API，选择通道、处理外层失败和回退。
- **传输层**：ParentTransfer/ChildTransfer、持久 lane、wire codec 和控制路由，负责单 Piece 协议顺序、identity、取消与终结。
- **资源层**：Fabric/Runtime、registry/table、Source Cache、Destination Pool、WR admission 和 FFI，负责 native 资源、预算、完成和关闭。

### 3.2 Parent 与 Child 是本次角色

同一个 dfdaemon 可在不同任务中同时承担 Parent 和 Child。因此 Source 与 Destination 不是两个独立进程专有资源，而是在一个进程内共享 Runtime/预算的两类资源。

当前可存在多个 peer/lane，READ 使用共享本地数据 endpoint。逻辑上没有 1→1 的硬限制，但 shared JFS/CQ、owner、命令准入、内存与 Storage 都是实际并发边界；不能从单链路结果外推七条链路的线性吞吐。

## 4. 单 Piece 端到端流程

### 4.1 建立或复用 lane

Child 的 URMA client 对 Parent 缓存持久会话，多个 Piece 复用同一 lane。初次建立时通过 TCP 协商设备传输类型、TP 类型、fabricTag、READ 能力、控制通道及本地 endpoint descriptor。

READ wire 当前为 **DFUR v7**，描述符版本为 **1**；rendezvous/discovery 的独立版本当前为 **4**。这些是不同协议版本，不能混用。v7 两端必须兼容，即使选择 TCP 控制也要升级两端。

Child 侧空闲会话超时当前为420秒；Parent 在此基础上加控制超时宽限，降低 Child 复用一个已被 Parent 先行关闭的 lane 的机会。此超时不等于 Source 的硬件撤权证明。

### 4.2 正常时序

```mermaid
sequenceDiagram
    participant C as ChildTransfer
    participant P as ParentTransfer
    participant S as Parent Storage/Cache
    participant U as URMA Runtime
    participant L as Child Storage
    C->>P: BufferReady(identity, Piece locator, accepted length)
    P->>S: 获取当前完成 Piece，准备 Source / lease
    S-->>P: Source descriptor、Piece offset/digest
    P->>C: SegmentOffer
    C->>U: 获取目的Buffer、import远端Segment、post READ
    U-->>C: 匹配CQE，排空READ与import
    Note over C,U: 发布只读目的lease，继续保留Buffer及预算
    C->>P: ReadDone(代次、长度、WR数)
    P->>S: Piece撤权/释放，或Cached仅释放本次lease
    P->>C: Done
    C->>L: 交付注册内存span、Piece offset/digest
    L->>L: CRC与pwrite；核对结果
    L->>U: recycle目的lease
    L->>L: 提交原有Piece完成状态
```

`BufferReady` 是 READ 请求和接受长度的协议帧，不表示 Child 注册目的 Buffer 已完成。Child 在收到有效 Offer 后，依据描述符和请求几何创建/import本地 READ owner。

### 4.3 Piece 与 Cached 的完成区别

| 时点 | Piece Source | Cached Source |
|---|---|---|
| Source准备 | 当前Piece独立注册 | lookup复用或固定Region首次注册 |
| Offer范围 | 通常覆盖本Piece | descriptor可覆盖Region，另带本Piece相对offset和长度 |
| ReadDone之后 | 按provider契约执行源注销/释放流程 | 释放本次transfer lease，保留物理Segment |
| Done含义 | 本次Source完成协议终结 | 本次lease完成协议终结，不代表Region已注销 |
| 后续复用 | 不复用本次Piece Source | 后续Piece/Child可复用Ready Source |

Child 收到 Done 后仍需要完成本地 CRC/pwrite。任何统计把 Done 当作文件已落盘或 Piece 已持久化都不准确。

## 5. Source 注册策略与 Region Cache

### 5.1 Piece 策略

`registration.mode: piece` 是默认路径。Parent 取得已完成 Piece：可直接使用符合条件的只读磁盘mmap作为注册 backing；否则通过读取内容建立页对齐的源 backing。Native owner持有 backing 至安全注销与释放。

Piece 策略适合文件仍在下载、Range分发和尚未验证Cached的环境。它仍有逐Piece注册/注销成本，sourceWorkers可以改变执行线程，不消除注册工作本身。

### 5.2 Cached 准入

只有同时满足以下条件才进入生产 Cached：

- 普通 Task/Piece，非 Persistent/PersistentCache。
- `registration.mode: cached`，且 `mmapContent: true`。
- 当前请求 Piece 已完成、位于磁盘，Task/文件几何有效。
- 当前文件可打开、长度与Task content_length一致。
- 缓存miss时，全部Piece记录证明完整磁盘文件已完成。

全文件检查复用现有 `get_pieces`，要求数量恰好等于 `ceil(content_length / piece_length)`，编号连续、offset/length符合标准Piece几何、全部完成且不是仅保存在内存缓存中的Piece。支持短尾片。

**不能只用 `Task.is_finished()` 判断。** 原有Range下载也可能设置finished_at。方案不修改这个历史语义，而是在Cached miss时校验实际Piece覆盖。

### 5.3 命中与未命中

```text
等待当前Piece完成，读取Task几何，打开当前文件实例
  → lookup-only 请求（completed为空）
      → 命中/已注册中：复用或等待同一次注册
      → miss：全文件Piece覆盖检查
          → 不完整/不适合：原Piece路径
          → 完整：携带全文件完成证据，请求固定Region注册
```

命中仍有当前Piece/Task检查和文件打开，不是仅一次HashMap访问。每个新窗口首次miss都会检查完整文件；当前没有额外的“已验证完整文件”二级缓存。

不满足Cached策略条件会使用Piece路径；真正的预算不足、native失败或超时按现有错误链处理，不能概括为“任何Cached失败都自动原地改Piece”。已发布Offer后不静默替换Source。

### 5.4 File/Region 统一几何

设文件长度为 `F`，标准Piece长度为 `P`，配置上限为 `R`，请求Piece起点为 `O`：

```text
F <= R：窗口长度 W = F，整个文件一个Region
F >  R：窗口长度 W = floor(R / P) × P
窗口起点 S = floor(O / W) × W
窗口终点 E = min(S + W, F)
Offer.source_offset = O - S
```

若大文件的 `P > R` 导致窗口不可建立，回到Piece策略。文件小于上限时可以整体注册，不要求文件长度整除Piece长度。

示例：`F=1 GiB`、`P=32 MiB`：

| maxRegionBytes | 固定Region | 同一文件全部请求后的Source数量 |
|---|---|---:|
| 1 GiB | `[0,1 GiB)` | 1 |
| 256 MiB | `[0,256 MiB)`、`[256,512 MiB)`等 | 4 |

例如300 GiB模型、上限1 GiB，不会首次请求就注册300 GiB；只注册请求所处的固定窗口，后续按需建立其它窗口并受预算/淘汰约束。

生产只向Region选择器提供全文件完成证据，因此不会随“前5个Piece完成→前6个Piece完成”反复建立重叠的1–5/1–6注册。内部范围选择器保留更通用的能力，不表示生产启用了部分完成文件Cached。

### 5.5 Cache Key 与并发 miss 合并

逻辑key为：

```text
(Piece kind, Task ID, 当前打开文件的 dev/inode, 固定窗口范围)
```

同一文件的长度、Piece几何和Region上限还会做一致性校验。文件身份来自实际打开FD，mmap也使用同一个FD，不以路径字符串或Task ID单独认定同一内容实例。

owner原子预留范围和物理预算；只有首次claim有注册权限。其它同窗口请求通过watch等待结果。调用者丢弃watch或被取消，不取消已派发native注册，也不释放其它请求仍需要的Source。

### 5.6 Cache 状态

```mermaid
stateDiagram-v2
    [*] --> Reserved: 预留范围和物理预算
    Reserved --> Registering: 派发native注册
    Registering --> Ready: 明确成功且仍可准入
    Reserved --> Retiring: 关闭/取消注册准入
    Registering --> Retiring: 退休后晚到成功
    Ready --> Retiring: 空闲/压力/shutdown
    Retiring --> Released: lease排空且native清理成功
    Registering --> Retained: 注册或结果不确定
    Retiring --> Retained: 无法证明释放
    Released --> [*]
```

这是主要状态迁移摘要；失败处理仍以实现的身份校验和permit/proof为准。Retiring/Retained占位不能被当成新miss绕过，避免重复注册和预算重复使用。

## 6. 协议与控制传输

### 6.1 身份与长度检查

每个transfer携带：

- `session_generation`：会话代次；
- `transfer_id`：本lane中唯一的传输ID；
- `metadata_generation`：当前生产实现跟随transfer_id，并非Storage元数据版本；
- `segment_generation`：本次Offer/授权相关代次。

metadata_generation不能检测Storage内容新鲜度。文件实例隔离依靠当前FD身份与原有不可变内容约定。

SegmentOffer包括pointer-free描述符字段、EID/UASID、VA、Segment长度、token ID及token、本Piece在Segment内的source_offset、本Piece长度、文件内piece_offset、digest与有效READ上限。接收端检查加法溢出、范围包含、版本和身份，不将原生C结构直接当成通用网络协议。

### 6.2 READ大小自动裁剪

单WR有效长度遵循：

```text
min(Piece剩余字节, 显式/默认maxReadSize, 两端provider能力及协商上限)
```

默认 `maxReadSize=4294967295B` 表示软件u32 wire上限，不表示硬件支持4 GiB READ。用户实测provider上限为256 MiB；32/64 MiB Piece可用一个WR。显式较小maxReadSize仍生效，大Piece会拆分，不会因为默认Piece最大64 MiB就把所有显式Piece长度强制改回64 MiB。

Piece长度、注册Region长度、单WR长度是三个独立概念。

### 6.3 TCP模式

握手和READ控制帧均走TCP，bulk字节走URMA READ。该模式是当前默认及功能/性能基线，协议终结和资源证明与SEND/RECV模式相同。

### 6.4 SEND/RECV模式

`controlTransport: sendrecv` 时：

1. TCP交换数据endpoint与控制endpoint descriptor，并协商v7能力。
2. 握手后BufferReady/SegmentOffer/ReadDone/Done等READ控制帧通过URMA SEND/RECV。
3. TCP保留为EOF watchdog，不在正常会话里偷偷继续传READ控制帧。
4. bulk仍为READ，不转成SEND payload。

每lane独立控制Jetty、发送CQ和接收CQ；预投32个4 KiB RECV Slot，加1个4 KiB SEND Slot，控制注册内存132 KiB。独立 `controlBytes` 预算默认16 MiB。

控制桥保留现有READ codec和dispatcher；包头携带session/sequence，4 KiB分包，有界重排窗口32，发送端当前每lane只有一个SEND在途。分包、队列、控制回复与异步桥接均可能产生软件成本，切换SEND/RECV不能保证比TCP控制更快。

没有实现活动lane中的静默控制通道切回TCP；上层Piece失败仍可进入现有下载回退链。

### 6.5 capability范围与安全边界

Cached descriptor授权覆盖整个Region，虽然正常Child只读取当前Piece。Piece长度校验是正常协议行为约束，不是硬件逐Piece隔离。Region token不会因为ReadDone后填充另一Piece而自动失效；实际失效依赖源注册撤销及provider契约。

fabricTag、版本和identity检查用于一致性/路由隔离，不能作为密码学认证或多租户授权证明。部署应沿用集群网络和业务访问控制，按Region可读范围评估信任边界。token不进入常规日志、指标或Debug输出。

## 7. 线程、并发与背压

### 7.1 生产线程模型

```text
Tokio Client/Server、单Piece状态机
  → Fabric命令与异步reply/watch
      → 单Fabric owner
          → READ post、数据/控制CQE poll、owner/cache/预算状态更新
          → 可选source worker线程：注册、注销、源资源清理
  → Storage blocking任务：CRC / pwrite
```

普通Runtime/native handle不作为可任意跨线程共享的公共对象。source worker是显式实现的受限例外：同context的源操作视图和native Source由对应worker管理，Fabric接收结果DTO及状态，不把一个Source句柄任意迁移到不同线程。

`sourceWorkers=0`时mmap/register及清理在owner同步执行；慢注册会影响同owner的READ和控制推进。`1..16`可将不同Source注册/清理并行化，收益依赖provider/驱动、页pin、上下文锁和工作负载，不能保证线程数倍增就线性增速。

### 7.2 owner推进策略

每tick最多处理16条命令，再推进完成队列，避免命令流无限压住CQ。READ CQE和控制CQE均计入本轮活动；有命令或CQ事件时继续推进，空闲时使用可被命令unpark的100 µs park_timeout。纯CQ到达目前没有硬件唤醒事件保证，仍依轮询发现。

普通命令存在准入额度；urgent命令绕过该准入后进入同一FIFO，并非抢占调度或独立优先队列。慢native调用不持有全局Storage锁。

### 7.3 并发额度分层

| 层次 | 当前含义 |
|---|---|
| download.concurrentPieceCount | 每任务下载Piece并发，源码默认8；本文测试配置显式16 |
| maxConcurrentTransfers | 当前同时约束服务端接受连接数和lane内transfer数，默认64 |
| maxOutstandingPerPeer | 同peer/lane所有Piece共享WR额度，默认64，并按有效JFS深度裁剪 |
| maxOutstandingPerPiece | 单Piece WR窗口，默认8 |
| 共享endpoint/JFS | 多peer共同使用的native队列实际容量 |
| Byte/entry预算 | Source、Destination、peer逻辑使用与保留资源准入 |
| maxConcurrentStorageWrites | 执行pwrite的lease并发限制，默认1024；不限制CRC并发 |

暂时WR credit不足进入Blocked/部分post和等待，不把普通额度耗尽当native错误。CQE归还额度后通知等待者，保持deadline、取消与shutdown；native拒绝或不确定状态仍按错误处理。

## 8. 资源所有权、退休与关闭

### 8.1 三种完成必须区分

| 完成层次 | 可以证明什么 | 不能证明什么 |
|---|---|---|
| 匹配READ CQE | 本地已接受WR退休，可进入本次后续处理 | 所有旧远端capability失效、数据已落盘 |
| ReadDone / CancelDrained | 正常Child的本次READ/import排空事实 | provider已撤销旧Source授权 |
| 注销/关闭及部署provider契约 | 对应native资源可按契约释放 | 其它未关联身份的操作也已安全结束 |

### 8.2 预算和owner

- Source物理注册按Region实际字节计一次；共享它的lease不重复注册同一Region。
- per-peer Source使用按租约逻辑使用单独记账，不应误认为硬件授权边界。
- Destination在READ、控制终结和Storage消费期间保持所有权；lease未回收时不能归还全部预算。
- Retiring、隔离和不确定资源继续占用预算。账面释放以native资源实际安全回收为前提。
- `ResourceReply`、guard和明确交接防止“回复发出但接收方被取消”时丢失owner。

### 8.3 失败与取消

协议使用Cancel/CancelDrained等状态处理取消。取消前后阶段不同：未暴露Source的租约可按对应状态释放；已暴露授权且排空不能确定时保留owner、关闭新准入，并退休/中断相关lane，不能先复用底层内存。

Child发布目的lease后发生控制错误，目的owner仍需走published lease的回收路径，不冒充普通未发布Child清理。Storage任务未退出时不允许Buffer回池。

### 8.4 Cache淘汰

当前内部策略包括：Ready且无活跃lease的Source空闲420秒后可退休；内存压力选择无活跃lease的LRU候选；shutdown退休缓存并继续处理晚到注册和清理。维护只改变软件状态，不以idle到期作为撤权证明。

压力准入可能先返回Capacity，同时发起退休；不是阻塞等待直到新注册必然成功。注销失败不能提前返还预算。注册结果不确定或丢失时保留资源，不凭普通失败返回制造rollback证明。

### 8.5 shutdown顺序

```text
停止新准入，停止新增READ/控制提交，退休缓存
  → 继续接收在途注册结果及lease/WR完成
  → 关闭/排空peer、READ import和控制endpoint
  → 必要时数据endpoint ERROR与受验证的flush
  → 安全注销Source，回收Destination/控制Buffer
  → source清理结束后停止并join对应worker
  → 关闭Jetty/JFR、JFC、context/runtime
```

源码包含各阶段有限等待；超时不等于成功。若不能证明释放，则返回Shutdown错误并保留仍被native引用的Runtime/backing，不能依赖Drop强制释放。

### 8.6 专用控制RECV的关闭修正

实测出现过READ已排空、控制TX为0，但32个预投RECV不在置ERROR后返回CQE。当前关闭支持受限替代证明：

1. 停止新控制投递，确认无非RECV工作和远端target引用。
2. shim验证ERROR状态及仅控制RECV的计数。
3. **同步成功销毁专用控制Jetty/JFR**，WR arena和Buffer在此之前保持存活。
4. 成功后退休这些未使用RECV的软件引用，再释放Buffer/CQ等。

部分销毁失败时保留资源，并停止通过不确定句柄poll/重试。这不是给普通READ放宽“必须退休后释放”规则，也不是以超时伪造CQE。

## 9. Storage、GC 与文件身份

### 9.1 接入方式

`read_storage_source.rs` 是薄适配：复用原有等待Piece完成、Task/Piece记录查询、当前文件打开。没有新增通用Storage状态机或持有跨native/网络等待的Storage生命周期锁。

Source Cache查询前，必须取得当前文件实例。仅按Task ID命中可能把删除后重建的文件映射到旧Segment，因此key包含dev/inode；mmap与身份来自同FD，旧FD存活也避免旧inode立即被释放后复用。

### 9.2 GC独立流程

```text
原Storage GC：删除元数据 → 清理FD cache → unlink
URMA：独立持有FD/mmap → 现有lease结束 → idle/压力/shutdown退休 → native注销 → backing释放
```

GC不等待远端READ、不调用Fabric，也不负责遍历URMA Cache。删除后新的普通请求必须先走Storage检查，不能直接凭缓存中的旧Task ID得到旧内容。

取消了专用unlink/fstat扫描线程。删除并不保证立即退休缓存；旧条目在后续维护、压力或shutdown中回收。

### 9.3 明确保留的约束

- 已完成且被注册的同一inode内容应保持不可变，不能在授权存活期间覆盖或truncate。
- FD身份不能检测同inode原地改写；这仍依靠Dragonfly原有完成内容约定。
- 旧FD/mmap可使unlink后的整个inode继续占磁盘，不只是已注册Region的长度。
- 注册字节预算不是磁盘延迟回收预算；没有新增磁盘压力与URMA Cache联合治理。
- 不声称修复所有原有Task删除、重建或写入竞态；相关历史问题如需治理，应独立复现和修复。

## 10. Child 目的 Buffer 与落盘

### 10.1 目的池

生产Destination Pool按实际分配长度精确分类。16/32/64 MiB或短尾Piece可以共存，但不同长度不会自然命中同一尺寸class；新尺寸可能触发注册和空闲Buffer淘汰。

活动Destination加保留池共同受目的容量约束。池中Buffer虽然暂时没有Piece使用，仍是已注册物理内存；相关统计不能误当成Parent Source缓存。

关闭池中Buffer失败时仍保持句柄与保留字节，不能从统计里消失后继续让DMA访问已释放内存。

### 10.2 发布lease

Child先排空所有READ WR、关闭本次远端import，再发布最终内容的CPU span。native句柄继续归owner线程；Storage获得受lease生命周期约束的只读内存视图。

生产路径不先把整个Piece复制到普通Vec再写入。CRC和pwrite可并行读取这个最终Buffer；它们都完成并核对结果后才允许回收。已有文件/页缓存写入成本仍存在，不能因此称为“从网络直接持久化零拷贝”。

### 10.3 Storage背压

下载Piece并发覆盖传输、控制终结、CRC/pwrite和元数据完成，因此Storage慢会间接减少新Piece的READ供给。单独增加READ WR额度不一定提升完整下载吞吐。

`maxConcurrentStorageWrites`控制pwrite执行准入；CRC不受此参数限制。CRC/pwrite是并行任务，计时不能相加；pwrite返回/文件flush也不自动代表持久化介质落盘，需结合原Storage完成策略理解。

## 11. 配置、预算与部署

### 11.1 示例配置

以下为增量示例，省略Scheduler、监听IP、目录等原有配置。`device`、EID、fabricTag按环境填写；revocation开关只在部署验证完成后开启。

```yaml
download:
  protocol: urma
  concurrentPieceCount: 16

storage:
  server:
    urma:
      enable: true
      port: 4008
      device: udmac0d1e2
      eidIndex: 0
      fabricTag: example-fabric
      transportMode: rm
      tpType: ctp
      maxConcurrentTransfers: 64
      transferTimeout: 30s
      mmapContent: true
      read:
        providerRevocationValidated: true
        registration:
          mode: cached
          maxRegionBytes: 256MiB
        controlTransport: sendrecv
        controlBytes: 16MiB
        sourceWorkers: 0
        totalBytes: 32GiB
        sourceBytes: 16GiB
        destinationBytes: 16GiB
        perPeerSourceBytes: 8GiB
        perPeerDestinationBytes: 8GiB
        quarantineBytes: 1GiB
        maxOutstandingPerPeer: 64
        maxOutstandingPerPiece: 8
        maxReadSize: 4294967295B
        maxConcurrentStorageWrites: 1024
        maxJfsSge: 4
```

示例显式启用Cached/SENDRECV及CC16，**不等于这些都是源码默认值**。

### 11.2 主要默认值

| 配置 | 当前默认 | 说明 |
|---|---|---|
| URMA enable | false | 需要显式开启并构建URMA feature |
| read配置 | 缺省为None | 没有READ配置不启用URMA bulk |
| providerRevocationValidated | false | Parent发布门禁；不是自动探测或测试结果 |
| transportMode / tpType | RM / CTP | 必须与对端兼容 |
| registration.mode / maxRegionBytes | piece / 1 GiB | 小文件阈值与大文件固定窗口上限 |
| controlTransport / controlBytes | tcp / 16 MiB | 控制注册内存单独预算 |
| sourceWorkers | 0 | 1–16需验证同context不同Segment并发契约 |
| total/source/destination | 32/16/16 GiB | 每进程上限，不是启动时全部预分配 |
| per-peer source/destination | 各8 GiB | peer使用限制，不是每peer额外预留8 GiB |
| quarantineBytes | 1 GiB | total体系内的不确定资源限额，不另加一份可用总容量 |
| maxOutstandingPerPeer / PerPiece | 64 / 8 | 按设备及共享endpoint实际容量收敛 |
| maxReadSize | 4294967295 B | 软件上限，provider协商仍生效 |
| maxConcurrentStorageWrites | 1024 | 默认保留原高并发行为，适合通过实验显式调整 |
| maxJfsSge | 4 | 配置能力上限；当前READ native post仍是一源/一目的SGE |
| maxConcurrentTransfers | 64 | 服务端连接及lane内transfer准入 |
| transferTimeout | 30秒 | 错误处理边界，不是释放证明 |
| download.concurrentPieceCount | 8 | 测试中显式16，代码默认未改成16 |

Budget entry数按64 KiB记账单位从字节预算派生，与实际Piece大小无关。配置还需满足Source+Destination不超过Total、per-peer不超过对应方向及entry容量一致等关系。

### 11.3 容量估算

按Piece64 MiB、每任务并发16估算，单任务活动目的Buffer约1 GiB；七个独立Parent同时向本机供给且每路均保持该并发时，逻辑需求约7 GiB。实际并发仍受下载器、JFS和其它共享资源约束。

32/16/16 GiB默认来自8节点、每机内存至少128 GiB的场景容量讨论，不代表128 GiB机器会额外立即分配32 GiB；进程还要给普通页缓存、Storage元数据、provider、Tokio和业务留空间。

Cached可以长期占用Source预算。若逐渐触达模型的全部Region而没有及时淘汰，注册/固定页仍会受上限约束。对大模型不能把“maxRegionBytes=1 GiB”误解为整个缓存最多只占1 GiB。

### 11.4 构建与部署核对

- 两端使用同一兼容代码和DFUR v7，不混用旧binary。
- UMDK头文件、liburma/liburma_common及kernel/provider版本保持兼容；设备名相同不能证明栈相同。
- 支持使用已安装头文件/库构建Rust，例如 `UMDK_INCLUDE_DIR=/usr/include/ub/umdk/urma`、`UMDK_LIB_DIR=/usr/lib64`；LIBCLANG_PATH按节点设置。
- 明确CPU affinity、内存NUMA落点、memlock和注册页能力。taskset只约束CPU，不保证文件页或匿名页位于目标NUMA。
- 区分URMA原生provider验证和Dragonfly端到端验证。非目标环境的local loopback结果不替代双机数据。
- 开启sourceWorkers前验证同context并发源注册/清理；开启Parent源发布前验证provider撤权语义。

## 12. 性能证据与指标解释

### 12.1 正式B7下载流程

B7 `prepare`生成本轮配置与manifest，`run`按manifest启动受管理daemon、预热Parent并执行Child下载，收集两端日志/内容及关闭证据。warmup/sample通常在同一轮daemon生命周期内进行，不能假设每个sample都重启daemon。

目前Cached对照每batch使用新的Task/文件：证明单文件内多个Piece共享Source，不等于所有batch使用一个早已注册的热文件。1 GiB/32 MiB Piece，整文件模式每Task期望一个Source，256 MiB模式期望四个。

B7要求内容匹配、实际URMA Piece证据、零fallback（正常性能case）以及对应Cached身份复用。单纯文件下载成功不足以证明走了URMA；失败后通过TCP获得正确内容，不能算URMA成功吞吐。

### 12.2 用户回报的正式下载摘要

以下来自2026-10-19～20用户日志摘要，不是本次重新真机执行；完整manifest、两端binary hash尚未统一归档。

| 模式 | Aggregate MiB/s | 关键证据 |
|---|---:|---|
| Piece + TCP控制 | 5452.7 | 128/128，fallback0 |
| 整文件Cached + TCP控制 | 5442.7 | measured96 Piece，跨3个新Task共3个Source |
| 256 MiB Cached + TCP控制 | 5922.4 | measured96 Piece，跨3个新Task共12个Source |
| Piece + SEND/RECV控制 | 5370.9 | 128/128，fallback0 |
| 256 MiB Cached + SEND/RECV控制 | 5796.1 | 128/128，fallback0，measured96 Piece/12 Source/84次额外复用 |

这些不是严格同轮全变量固定的A/B。不能由aggregate差异认定Cached或SEND/RECV有固定百分比收益。Cached减少重复注册调用与逐Piece注销，但首次覆盖1 GiB仍可能注册1 GiB总字节；Child import、控制、READ和Storage成本不会自动消失。

### 12.3 分层带宽探针

| 层次 | 计时区间 | 不包含/注意事项 |
|---|---|---|
| A：perftest read_bw | 原生工具持续post/poll | 本次原版大消息重复同一源/目的地址，不验证payload |
| B：native READ | 生产shim、预注册源/目的、预先import，持续READ与排空 | 无Fabric、逐Piece控制、Storage、计时内CRC；busy-poll |
| C：Cached READ核心 | 热Source、Fabric、SEND/RECV、逐PieceFD打开/cache lookup/lease/import/READ/Done/recycle | 无Child Storage、计时内CRC、Scheduler/RocksDB元数据及完整dfdaemon日志配置 |

B/C用固定完成文件fixture，前后覆盖所有Piece验证CRC，所有在途排空及双方shutdown通过后才输出成功带宽。C是传输核心基线，并非正式下载仅删除pwrite的精确A/B。

2026-10-20用户回报：

| 测试 | GiB/s | 十进制Gbps | 说明 |
|---|---:|---:|---|
| A：perftest，48070.57 MiB/s | 46.9439 | 403.2452 | RM/CTP、32 MiB、单Jetty、depth16、post-list1、CQmod1 |
| B：顺序源，16个目的Segment | 28.1287 | 241.6238 | CRC及双方shutdown通过 |
| C：Cached + SEND/RECV | 23.8925 | 205.2353 | CRC及双方shutdown通过 |
| B：fixed源首轮 | 26.5406 | 227.9824 | 源只反复读Piece0，仍注册整个文件 |
| B：fixed源，增加观测 | 24.1937 | 207.8225 | 7757 WR，10.019387130秒 |

原perftest虽标MB/sec，本地源码默认除以2^20，应按MiB/s解释。单独增加`-K 1`、`-C 16`后的48070.50/48070.42 MiB/s未显示token策略或CQ深度能解释A→B差距；只有单轮摘要，不作为完整统计验收。

本组B约为A的60%，C约为A的51%；B→C吞吐下降约15%，但后续B存在波动，不将跨轮比例解释成固定软件损耗。C高于正式下载表明更高层集成（含Storage）有较大影响，不等于差距全部来自Storage。

### 12.4 Native观测结果

B fixed后一次：

| 指标 | 值 |
|---|---:|
| avg_unretired / peak_unretired | 15.985 / 16 |
| full_window_pct | 99.800% |
| 空poll | 91,033,130 / 91,040,887，99.991% |
| post调用累计/均值 | 4.505 ms / 0.581 µs |
| post→CQE主机观察均值 | 20.646751 ms |
| CQE观察→同Slot补投均值/max | 0.132 / 8.280 µs |

未退休WR是“已接受post的起点→匹配CQE被poll观察”的计数，包括设备已完成但CQE尚未被poll的情况，不是硬件队列占用。20.65 ms与深度16、约774 WR/s吻合，不能解释成每次传输后额外等20 ms才取得CQE。

每秒约909万次poll、非空poll每次一个CQE、补投很快，暂不支持“软件不能及时填满窗口”是主要瓶颈。仍缺硬件完成时间，无法直接求出CQE发布/观察延迟；空poll比例也不是CPU空闲或链路利用率。

### 12.5 已准备、尚未实测的变量对照

1. B `--source-pattern fixed`已有上述用户结果，未缩小A→B差距。
2. B `--destination-layout contiguous`：一个512 MiB Segment划分16个独立32 MiB Slot，对照默认16个独立Segment；保持总字节和独占范围。已实现、离线通过，尚无真机结果。
3. 独立perftest构建器提供shared/slots目的范围模式，原源码及安装binary不变。新两模式统一544 MiB分配/注册/触页；必须先确认新shared仍接近原版，才能解释slots结果。该工具需要匹配UMDK源码，不是Rust B/C探针的前置条件。

单Segment对照会改变分配与注册形态，物理页/NUMA也可能变化；即便有收益，也不能立即把原因限定为Segment数量。

### 12.6 指标解释规则

- B7历史avgRd/peakRd/busy%与CQEspan来自软件driver区间/业务完成日志，不是硬件WR占用、NIC利用率或精确硬件CQE时间。
- 各阶段p50存在重叠，不能相加；不同字段中位数也不能直接相减求精确剩余时间。
- native envelope含provider、DMA、排队及poll延迟，不是纯wire时间。
- Source cache admission不含前面的Storage当前Piece/Task检查和FD打开；不能用它代表整个命中路径成本。
- 控制send耗时有些仅到writer队列入队；lease释放不等于native unregister。
- Child Destination pool hit/retained与Parent Source cache是不同统计。
- 来源数是成功使用的Source身份数，不是native注册API调用次数。

## 13. 验证矩阵与上线步骤

### 13.1 已有离线证据

| 阶段 | 记录结果 | 能证明的范围 |
|---|---|---|
| 控制RECV关闭修正后Storage完整串行回归 | 316 passed / 3 ignored | 当时软件回归；忽略项含真实provider入口 |
| C shim/provider doubles | 14组通过 | 不确定post、失败保留、Source/import/READ及控制端点销毁顺序 |
| 最新B几何/布局/观测专项 | 4 passed / 2 ignored | 签名、参数、范围、CRC切片边界、深度积分和补投统计等；两个B/C硬件入口跳过 |
| 最新工具测试 | 159项通过 | 参数、实际配置证据、旧binary拒绝、归因及工具流程 |

这些是实现阶段已有记录。本次2026-10-24只生成方案，未重新运行上述套件或远端测试，不声称它们是本次新验收。

### 13.2 必需真机矩阵

| 方向 | 主要用例 | 通过条件 |
|---|---|---|
| 基础 | 双端正确设备/EID、RM/TP及v7兼容；错误版本/模式拒绝 | native数据可达，协商不匹配明确失败 |
| Piece | 标准片、短尾片、不同Task Piece大小、显式小maxReadSize | 长度/digest正确，拆WR正确，资源闭合 |
| Cached | 小文件整注册、大文件固定Region、同窗口并发miss | Source数量/身份与窗口一致，无重复物理注册 |
| Cached准入 | 未完成文件、仅Range完成、内存缓存Piece、Persistent | 保持Piece路径，不发布不完整Region |
| 多Child | 同Task/同文件实例由两个以上Child读取 | 共用Source，单Child退出不使其它活跃lease提前失效 |
| 容量 | 缩小预算、不同尺寸目的Buffer、空闲LRU | 活跃资源不提前释放，清理后额度才能复用 |
| 取消/失败 | post前后取消、Offer后断开、晚到CQE/注册结果、native失败 | 无未知owner释放、无DMA与CPU复用冲突，必要时保留并报错 |
| 控制 | TCP与SEND/RECV、分包重排、接收拥塞、控制预算不足 | 无静默通道回退、正确身份路由和关闭 |
| provider授权 | 旧descriptor/token、注销与远端访问并发 | 部署撤权契约成立；不能只靠ReadDone判断 |
| GC | 先unlink、后新请求/同Task重建；有活跃旧lease | 原GC不等待，新文件不命中旧Source，旧backing安全保留 |
| shutdown | 活跃READ、注册中、空闲Cached、控制RX未消费 | 明确成功关闭或明确失败保留，不伪造drain |
| 长稳/拓扑 | 1→7、7→1、双向角色、反复创建/释放 | 正确性、预算和native资源趋势可解释，性能不以单连接外推 |

当前B7 fanout通常给不同Child生成不同Task tag，不能直接充当同文件跨Child共享Source证据，需要专门的同Task用例。

### 13.3 部署顺序

1. 固定两端代码、UMDK/provider版本，归档配置和binary SHA256；确认原生READ基线。
2. 使用Piece+TCP控制验证端到端、预算和错误回退。
3. 打开Cached，验证整文件/Region和准入边界，再做共享、淘汰、GC与关闭。
4. 固定注册策略切换SEND/RECV，核对实际协商模式与零fallback。
5. 同轮交替测试A/B/C和正式下载，记录CPU/NUMA/Storage，拆分冷注册与热缓存结果。
6. 完成异常门禁和多节点长稳后，再讨论修改默认策略或扩大部署范围。

配置切换建议在重新建立lane/进程后生效，不假设本分支提供完整动态热重配或无损滚动协议升级。

## 14. 实现文件与职责

所有路径相对于Dragonfly Client仓库。当前采用平铺`urma/`目录，未实施此前讨论的`read/transfer`整体目录搬移。

| 路径 | 职责 |
|---|---|
| `dragonfly-client-config/src/dfdaemon.rs` | READ/注册/控制/预算配置与校验 |
| `dragonfly-client/src/resource/piece.rs`、`piece_downloader.rs` | 原Piece下载调度与URMA接入、失败处理 |
| `dragonfly-client-storage/src/client/urma_read.rs` | Parent会话复用、identity、ChildTransfer与目的lease交付 |
| `dragonfly-client-storage/src/server/urma.rs` | lane接入、当前Piece准备、Cached选择、ParentTransfer |
| `dragonfly-client-storage/src/read_storage_source.rs` | 当前磁盘文件和完整覆盖检查薄适配 |
| `dragonfly-client-storage/src/read_source_file.rs` | FD身份、打开长度、只读mmap及保活 |
| `dragonfly-client-storage/src/read_region.rs` | Piece对齐窗口和不重叠范围选择 |
| `dragonfly-client-storage/src/content_linux.rs` | 注册目的lease的CRC/pwrite消费 |
| `urma/fabric.rs`、`runtime.rs` | 跨async门面、owner命令循环、native编排与shutdown |
| `urma/read_registry.rs`、`read_table.rs` | 字节/entry/peer记账、资源ID、Source/Child owner与CQE协调 |
| `urma/read_source_cache.rs`、`read_source_lease.rs` | 缓存范围/状态、共享授权与传输租约 |
| `urma/read_source_owner.rs`、`read_source_workers.rs` | Source native生命周期及可选注册/清理worker |
| `urma/read_child_owner.rs`、`destination_pool.rs` | Child READ/import/目的lease及已注册Buffer复用 |
| `urma/wr_admission.rs`、`completion.rs` | WR背压、完成路由和进度通知 |
| `urma/read_transfer/parent.rs`、`child.rs` | Parent/Child单Piece状态机编排 |
| `urma/read_protocol.rs`、`read_control.rs` | wire状态、编码/校验、握手、lane控制与路由 |
| `urma/native_control.rs`、`sendrecv_control.rs` | 原生控制端点、分包/字节流桥及关闭 |
| `urma/lane.rs`、`rendezvous.rs` | endpoint/peer目标与descriptor、发现兼容 |
| `urma/read_handoff.rs` | reply/guard资源交接与取消保留 |
| `urma/ffi/mod.rs`、`ffi/read.rs`、`ffi/read/source.rs` | 私有Rust native包装、READ/Source所有权 |
| `urma/ffi/shim.c`、`shim.h` | UMDK调用、WR/SGE保活、计数和销毁边界 |
| `urma/read_session_harness.rs` | 专用真实provider生命周期测试入口 |
| `urma/read_bandwidth_probe.rs` | `cfg(test)` B/C热传输诊断，不用于正式下载成功判定 |

## 15. 后续工作与社区提交准备

### 15.1 优先级

| 优先级 | 工作 | 原因 |
|---|---|---|
| P0 | 补同Task多Child、provider撤权、取消/淘汰/shutdown门禁 | Cache共享与远端授权的必要验收 |
| P1 | B单Segment/多Segment相邻对照，再分离匿名/文件源、NUMA与TP实际路径 | 最新B窗口已基本填满，不能直接把差距算成软件调度 |
| P1 | 正式下载冷/热对照及Storage准入/尾部归因 | C与完整下载差距包含Storage和更高层集成 |
| P2 | 依据时序证据评估Child import缓存、控制多TX Slot、能力快照/命令合并 | 可减少C开销，但不解释B的全部差距 |
| 暂缓 | 公共Rust库、Persistent Cached、未完成文件Region、通用Storage生命周期改造 | 当前目标不需要，避免扩大验证面 |

### 15.2 借鉴其它实现的边界

- **urma-transport-lab**：历史fixed-TX SEND证明Rust/FFI、arena和单Segment独立RX Slot能够获得高带宽；不是当前32 MiB RM/CTP READ的等价实验。
- **AgentENV p2p**：发布侧长生命周期整文件mmap/注册、Child远端import cache可参考。当前单fetch内部默认4 MiB串行READ、独立poll线程空闲sleep200 µs、最多16 MiB bounce后复制成Bytes，不能据此认定其数据面比B/C快。
- AgentENV名为ctp的模块实际使用RTP，其“CTP不能READ”注释不能外推到本次已成功的CTP READ部署。

### 15.3 社区PR前的强制提醒

**后续提出向Dragonfly社区提交PR时，必须提醒并清理本项目额外添加的实验日志与性能数据埋点。** 检查范围包括Rust Client/Server/Storage/Fabric及C shim中的逐阶段时间、诊断字段和实验专用输出。

清理时保留必要错误诊断、资源安全检查与真正的回归测试；B/C/perftest诊断入口和工具需按社区范围重新决定保留方式。不能为了复用本页性能表而默认把实验埋点全部带入上游，也不应在尚未要求社区PR时提前删除当前观测能力。

## 16. 参考资料

### 当前方案与实现记录

- [收敛后的普通完整文件Cached准入](../dragonfly-urma-adaptation/03-implementation/rm-read/urma-completed-file-cache.md)
- [SEND/RECV控制实现与修正记录](../dragonfly-urma-adaptation/03-implementation/rm-read/urma-sendrecv-control.md)
- [完整源码性能审查](../dragonfly-urma-adaptation/03-implementation/rm-read/urma-sendrecv-cached-performance-review.md)
- [B/C及目的布局探针说明](../dragonfly-urma-adaptation/03-implementation/rm-read/urma-read-bandwidth-probes.md)
- [默认预算](../dragonfly-urma-adaptation/03-implementation/rm-read/urma-rm-read-budget-defaults.md)
- [WR背压](../dragonfly-urma-adaptation/03-implementation/rm-read/urma-rm-read-wr-backpressure.md)
- [2026年10月实施台账](../dragonfly-urma-adaptation/03-implementation/rm-read/worklog-2026-10.md)
- [RM READ性能台账](../dragonfly-urma-adaptation/04-performance/rm-read.md)

### 代码与外部参照

- Dragonfly Client本地仓库：`/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read`，分支`urma-cached-source`，本页基线`7db3643`。
- B7及探针工具：`/home/yuan/workspace/dev/dragonfly-urma-tools/urma-b7`；完整部署命令和成功证据以该目录README为准。
- UMDK源码：`/home/yuan/workspace/cloud-native/umdk`；本页API/完成/销毁判断以本地源码和目标部署实测为依据，不以其它provider行为替代。
- transport lab：`/home/yuan/workspace/dev/urma-transport-lab`。
- AgentENV对照：`/home/yuan/workspace/dev/AgentENV`，本地p2p分支`a066e16`，只作当前代码对照，不宣称其硬件吞吐已经验证。

历史文档中TaskFileLifecycle、Snapshot、PieceWriteTicket/Claim、unlink扫描以及“生产仍未接Cached”等内容对应当时阶段。引用时应先看其范围调整说明，不能与本页当前实现直接拼接为同一架构。
