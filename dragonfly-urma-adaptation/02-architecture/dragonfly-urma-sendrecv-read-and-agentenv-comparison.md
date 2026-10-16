# Dragonfly URMA 传输方案与 AgentENV 注册策略对比

面向架构评审与方案决策 · 2026 年 10 月 15 日

> 后续方向更新（2026-10-16）：用户接受GC集成，Region与整文件统一为cached注册策略，并提出SEND/RECV控制消息和公共Rust库。见[架构提案](./dragonfly-agentenv-urma-shared-library-design.md)。本文保留2026-10-15的源码对比与三模式取舍，不表示新配置已实现。

## 1 先看结论

**SEND/RECV 与 READ 改变的是数据搬运的发起方和资源回收依据；单 piece、region、整文件改变的是远端授权与注册缓存的范围和寿命。这是两组独立的选择。** READ 不必采用整文件注册，整文件注册也不意味着一个文件只能用一条 READ WR。

Dragonfly SEND/RECV 的 Parent 主动把数据推给 Child；Parent 使用仅本地可访问的 TX pool，完成本地 SEND 后可按 owner 状态复用。Dragonfly READ 的 Child 获得 source descriptor 后主动拉取；Parent 将内存授权给远端，必须管理 descriptor 的寿命、在途读取及撤权，不能把 TX pool 的复用规则直接用于 READ source pool。

**建议保留 Dragonfly 当前单 piece READ 为基线，在重复上传热点上评估受预算约束的不可变 region 注册缓存。** 只有当完整文件已稳定、读取复用足够高且资源预算允许时，才考虑整文件缓存。AgentENV 的 artifact 接口值得参考，但当前回收机制有明确缺口，不能直接作为生产级模板照搬。

本次会议建议确认三件事：

1. 目标负载是持续下载不同 piece，还是多个 Child 反复读取相同已完成范围；这决定长期注册能否摊薄成本。
2. 是否接受同 task 的 region／整文件读取授权；如果只允许指定 piece，就不能简单发放整个 region 的凭证。
3. 是否先补齐撤权、Storage GC、注册预算与故障回收，再以同条件实验决定注册缓存粒度。

## 2 代码基准和阅读方式

| 对象 | 分支 | 固定提交 |
| --- | --- | --- |
| Dragonfly SEND/RECV | `urma-rm-prototype` | `1be5f592049db9db849b4f9033e90c5fd58abb3d` |
| Dragonfly READ | `urma-rm-read-only-cleanup` | `aedd86330339f844b26a151a2b64565e386f53c8` |
| AgentENV READ | `p2p` | `a066e1652d3d4a40cf02865342b439a27a4d8821` |
| UMDK 接口和 UDMA provider | 当前本地检出 | `3bfff198` |

Dragonfly 仓库：`/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read`。UMDK 仓库：`/home/yuan/workspace/cloud-native/umdk`。本次通过固定提交读取 Dragonfly 源码，不纳入工作区未提交修改；不将其他候选分支的能力算入上述基线。

文中“当前实现”指上述源码；“设计原因”是根据实际权限和生命周期推导的工程解释；“建议方案”需要实现和验证。时序图省略首次能力发现、部分并发和失败分支，聚焦单次传输的所有权。图中 Parent 为上传端，Child 为下载端；蓝色表示 bulk 数据操作，深灰表示控制消息或本地动作，红色表示风险。

## 3 Dragonfly SEND/RECV 与 READ 的实际差异

| 维度 | SEND/RECV 基准 | READ 基准 | 原因或影响 |
| --- | --- | --- | --- |
| 传输模式 | URMA RM | URMA RM | 差异不是 RC 与 RM |
| bulk 发起方 | Parent 提交 SEND_IMM | Child 提交 READ | 推送变为拉取 |
| 控制面 | TCP，DFUR v4 | TCP，DFUR READ v5 | 两边都不把业务控制消息完全放进 bulk 路径 |
| 核心消息 | Request、Ready、RecvPosted、Done | BufferReady、SegmentOffer、ReadDone、Done；另有取消 drain | READ 新增内存授权与完成回报 |
| Parent 数据准备 | mmap／reader 填入长期注册的 TX pool | 每次请求注册 piece source；页对齐 mmap 可直接注册，否则复制到对齐 backing | READ 直接映射路径可省去 mmap 到 TX pool 的显式拷贝 |
| Parent source 权限 | pool segment 为 LOCAL_ONLY，不向对端发布 source 地址和 token | source 为远端 READ 权限，offer 分发地址和 token | 生命周期风险边界不同 |
| Child 缓冲 | 预投 RECV，按窗口形成 RX lease | piece-sized destination，全部 WR 完成后形成完整 piece lease | SEND 可窗口流式消费，READ 基准按整 piece 消费 |
| 注册复用 | TX／RX 注册池跨传输复用 | source 按传输注册；destination 按分配长度入池 | READ 并非没有 buffer pool |
| 流控 | RecvPosted credit、物理 RECV／SEND 配额、窗口和 pipeline | destination/source 字节准入、在途 READ 窗口、Storage 写并发 | 约束从接收槽位变为读取窗口和注册资源 |
| 完成依据 | 本地 SEND CQE 回收 TX；RECV CQE 加 Storage 消费完成回收 RX | Child CQE 与 import 关闭；Parent 还需撤权契约才能释放 source | 远端单边访问不能只依靠 Parent 本地 CQE |
| 取消影响范围 | 该基准缺少 transfer-scoped Cancel，失败可能 abort 共享 lane，影响 sibling transfers | 有 transfer identity 和 cancel/drain 状态；严重失败仍可能关闭 lane 并保留资源 | READ 的独立状态更多，也不能保证所有失败只影响单 piece |

依据：[S1–S5][R1–R8]。

### 3.1 SEND/RECV 时序

![图 1 Dragonfly SEND RECV 时序](assets-urma-comparison/01-sendrecv-sequence.svg)

Parent 的 `PieceSource::fill` 即使读取 mmap，也会将内容复制到 TX lease；reader 路径则直接读入 TX lease。Child 先实际投递 RECV，再发送 `RecvPosted`，Parent 获得 credit 后提交 SEND_IMM；immediate data 由 transfer id 与 chunk id 组成，用于接收完成的逻辑路由。[S1–S4]

**TX SEND 完成与 Child 落盘是不同事件。** 本地 SEND 完成使源槽位满足相应的复用条件，无需等待 Child 的 CRC／pwrite；Child RX 槽位必须等消费者完成并 recycle 才能重新投递。最后一个 RX window 会等 `Done` 验证后才交给 Storage，避免业务仅按长度判断成功而掩盖 terminal 协议失败。[S2–S5]

图 1 的池复用以 owner 对 CQE、lease 和错误状态的校验为前提；不是超时后直接覆盖槽位。

### 3.2 READ 时序

![图 2 Dragonfly READ 时序](assets-urma-comparison/02-read-sequence.svg)

Parent 按请求等待 piece 完成并取得内容，注册 source 后返回 `SegmentOffer`，其中包括段地址、长度、TokenID、TokenValue、generation、piece offset 和 digest。Child 通过 import 获得远端访问描述，按能力协商结果提交 READ。[R1–R4]

当前提交把软件单 WR 默认上限设为 `u32::MAX`，并与双方 provider 的 READ 上限取约束。piece 小于等于有效上限时可用一条 WR；更大时切分 WR，并按在途窗口补充提交。**切分 WR 不等于切分 source segment**；仍是整 piece source 和 destination。此前版本的固定 1 MiB 默认值不适用于本次基准。[R2][R3][R9]

全部 READ WR 退役后，Child 停止 posting、关闭 import，并在 native owner 内提取不可变 destination lease；完成 `ReadDone`／`Done` 交换后才将它返回给 Storage。Parent 在 `Done` 前注销并释放本次 source；Storage 消费目的缓冲时，不再依赖 Parent source。[R3][R5]

**READ 省去了 Parent 为每块数据提交 SEND、管理 bulk credit 的工作，但没有消除 CPU 工作。** Parent 仍处理请求、打开文件、注册、offer、完成消息与撤权；Child 承担 READ 提交和完成调度。是否更快取决于注册、拷贝、CPU 和存储成本的相对大小。

### 3.3 两边都不能笼统称为端到端零拷贝

SEND mmap 路径存在 mmap 到 TX pool 的复制；RX 的生产消费路径可直接借用注册窗口做 CRC 和位置写入。READ 的页对齐 source mmap 可直接注册，destination lease 也避免复制成普通 `Bytes`；reader 或不满足直接注册条件的路径仍有复制。两者普通文件写入均有存储系统调用与缓存成本。[S1][S5][R4][R5]

## 4 READ 为什么没有直接采用长期 source pool

这里的“没有 source pool”特指：**没有把同一批远端可读 segment 永久注册，然后不断覆盖成不同 piece。** 它不表示不能池化内存，也不表示所有 READ 设计都必须逐 piece 注册。

### 4.1 TX pool 和 READ source pool 的关键边界

SEND TX segment 是 `LOCAL_ONLY`。Child 没有 Parent TX 的远端 source 凭证；Parent 不再主动 SEND 后，Child 不能用旧 source descriptor 自行拉取新内容。槽位在本地 WR 退役后复用，主要依靠本地 owner 和 CQE 管理。

READ source 则把访问能力交给 Child。即使 TCP 消息的 generation 已更新，持有旧地址和 token 的 Child 仍可能直接提交硬件 READ，绕过业务状态机。如果槽位注册和 token 不变，覆盖内容就可能暴露下一片数据。

![图 3 长期 source pool 的旧凭证风险](assets-urma-comparison/03-source-pool-risk.svg)

**图 3 是不正确的池复用方式示意，不是说当前 Dragonfly 已这样实现。** 更换软件变量、transfer id 或 catalog 条目，不会自动改变硬件授权；token 轮换也不能自动撤回已通过权限检查的在途 READ。

### 4.2 当前 UMDK 的约束

检查的 URMA API 和 provider 操作表没有公开的 `modify_seg`／`update_token`。UDMA 注册通过 `ummu_grant` 安装地址范围与 token，注销通过 `ummu_ungrant` 撤销。`SEND_INVALIDATE` 接收路径调用 `ummu_free_tid`，不是保留多 segment source pool 并逐槽位更新 TokenValue 的接口。[U1–U3]

TokenID 不是必然一个 segment 独占：UDMA 支持 table mode，多 segment 可共享 TokenID；TokenValue 随各范围授权。共享 TokenID 不能通过随意释放整个 TID 来完成某个槽位的独立轮换。

当前实现还存在一个关键限制：UDMA 的 `ummu_ungrant` 失败仅记录日志，外层 unregister 在该路径仍可返回成功。Dragonfly 因此要求部署方验证 provider 撤权契约，并用默认关闭的 `providerRevocationValidated` 限制 Parent 服务发布。**开关是外部验证前提的声明，不是自动完成撤权检测。** [R4][R6][U2]

上述结论限定于所检查的接口和实现；底层 libummu 属于外部依赖，不据此断言所有硬件或未来 SDK 都无法原地换 token。

### 4.3 可以做哪种 pool

| 方案 | 能省什么 | 必须承担什么 | 本次判断 |
| --- | --- | --- | --- |
| 只复用普通 buffer，每次重建 source 授权 | 减少分配成本 | 仍有注销／注册、撤权和 drain；可能增加 staging copy | 可独立评估，不等同于持久注册池 |
| 长期注册 destination pool | 减少接收缓冲注册成本 | 只在本地 WR 与 CPU 消费完成后复用 | READ 基准已经实现 |
| 长期注册 source，固定 token，槽位换 piece | 省注册成本 | 旧凭证可继续访问新内容 | 不采用 |
| 长期注册不可变 piece／region 缓存 | 命中时省注册与源准备 | 地址身份、授权范围、共享 lease、GC、预算、撤权淘汰 | 适合热点复用的候选方向 |
| provider 原地轮换 source token | 有机会保留注册、更新授权 | 需要 SDK 支持、缓存失效和在途 drain 的可靠完成语义 | 本次代码未提供完整机制 |

单 piece 方案将 source 资源寿命限定在一次传输，缩小授权范围，也便于先验证协议与异常路径；代价是同一 piece 的多次上传可能反复注册。选择它是可验证性和性能成本之间的取舍，不能解释成 READ 天然不支持池化。

## 5 AgentENV READ 与 Dragonfly READ 的差异

AgentENV 以 `P2pTransport` 暴露 artifact 发布、查询、完整读取及任意字节范围读取。文件路径发布时，优先将整个文件 mmap 并注册为一个 source segment；发布存活期间可被多个请求复用。Dragonfly READ v5 以一次 piece 传输为对象，source 按请求注册，完成后撤销。[A1–A4][R1–R4]

| 维度 | Dragonfly READ | AgentENV READ |
| --- | --- | --- |
| 业务对象 | task、piece kind、piece number | artifact key、descriptor、字节范围 |
| source 注册寿命 | 单次 piece transfer | artifact 发布缓存寿命 |
| 查询与控制 | TCP lane、DFUR v5，含完成和撤权阶段 | URMA SEND/RECV JSON catalog；READ 路径没有逐次 ReadDone／Done 握手 |
| 权限范围 | 本次 source 为 piece 范围、READ-only、独立 TokenValue | 整 artifact 段；当前注册为 RW/ATOMIC 组合，未启用 TokenValue 校验 |
| source 复用 | 同一 piece 重复上传会重新注册 | 多个范围请求可复用同一注册 |
| destination | piece-sized 注册缓冲，安全 recycle 后入池 | 每条流独立注册最大 16 MiB bounce window，复制成 Bytes 输出 |
| 单次 READ 调度 | 根据 piece 和双方 provider 上限决定大小，可窗口化多 WR | 默认 4 MiB chunk，单范围内逐 WR 等待 CQE |
| 准入 | source/destination/per-peer/quarantine 等字节预算 | segment 和 import 条目上限；没有发布总字节与单文件大小预算 |
| 回收模型 | owner、pending WR、retained/quarantine、外部撤权契约 | LRU、unpublish、shutdown 调用注销；缺少完整在途保护和失败保留 |
| Storage 集成 | mmap 或复制 source；目的 lease 直接交给 Storage 消费 | 对上层只暴露 Path/Bytes/流；但隐式依赖源文件不变和缓存生命周期 |

AgentENV 的通用接口更独立，但不意味着 GC、撤权与回收问题已经解决。其 `unpublish` 当前先删 backing 再 unregister；LRU 注销后仍保留 backing；读取错误后外层会忽略注销结果并释放 bounce；import 淘汰没有在途引用保护。当前实现更轻，部分原因是这些机制尚未完整建立。[A2–A5]

## 6 单 piece 与 region 及整文件注册的取舍

![图 4 注册和授权粒度](assets-urma-comparison/04-registration-granularity.svg)

图 4 的 16 个 piece 仅说明范围关系，不代表测得的最佳分组大小。注册范围也不等于一条 WR 的传输大小。

| 维度 | 单 piece 按请求注册 | 按需不可变 region 缓存 | 整文件长期注册 |
| --- | --- | --- | --- |
| 注册成本 | 每次传输支付，热门 piece 重复付费 | region 命中复用，多片共享 | 文件内所有读取可摊薄一次注册 |
| 保留资源 | 主要跟当前传输并发相关 | 跟热点 region 集合相关，可按字节约束 | 跟所有缓存文件总大小相关，单文件可能很大 |
| 读取授权 | 本次 piece 范围 | 整 region；不能只靠协议限制为一片 | 整文件；不能只靠 piece 请求限制权限 |
| 文件未全部下载完成 | 等当前 piece 完成即可 | 需已完成、稳定的范围；邻片未完成应退回单片 | 注册整个文件不证明每个范围已完成，必须限制发布范围或等待完成 |
| GC 影响 | 短期 owner；仍需保活与撤权 | task 与多 region、共享 lease 协调 | 一个活跃请求可能使整个注册与映射继续保留 |
| 源端直接映射 | 可行，受页对齐等条件限制 | 可行，范围需稳定且支持直接注册 | 可行，文件需稳定；不是获得内容快照 |
| 实现复杂度 | transfer 状态较多，缓存状态较少 | transfer 加共享注册缓存、版本、淘汰 | 缓存对象较少，但大范围授权与容量风险突出 |
| 合适负载 | 低复用、不断变化的下载任务 | 多 Child 反复读取热点片段 | 稳定不可变文件、多次随机／完整读取 |

**整文件注册不等于所有内存成本都能被 mmap 延迟。** mmap 本身不代表全文件立即驻留；所检查 READ source 注册 `non_pin=0`，会进入 provider 的 pin 路径。实际物理驻留、锁页、注册上限和失败行为必须在目标环境验证。AgentENV 当前不根据 512 GiB 等主机容量自动计算安全预算，默认 256 个 segment 也不是字节上限。[A3][R4][U2]

性能可以用下面的成本分解讨论，而不是先下结论：

```text
一次服务成本 ≈ source 准备 + 注册/import + 数据传输
             + 控制/撤权 + CRC/落盘

单 piece：注册成本随传输次数重复发生
注册缓存：注册与淘汰成本可被命中次数摊薄，但增加长期保留成本
```

这不是耗时简单相加的实测模型，流水线会产生重叠。实际选择要同时看注册时间占比、缓存命中率、每注册字节服务的数据量、注册字节峰值和 GC 回收滞后。

## 7 Dragonfly 改成 AgentENV 式方案需要解决什么

**不是只将 `piece.length` 替换成 `file.length`。** 长期共享 source 将资源所有权从某条 lane／某次传输提升到 task 文件或 region 缓存，需要新增下面的边界。

### 7.1 先决定授权范围和内容稳定性

持有整文件或 region 凭证的 Child 可能读取整个授权范围；业务约定的 piece offset 不构成硬件隔离。应明确接受同 task 范围授权，或继续 exact-piece 授权。

当前 task 文件由 piece 在各自 offset 写入；完成一片不代表整个文件已完成。region 应只覆盖已完成且连续的范围，不能把未完成、正在写入的内容一并开放。mmap 保活不等于内容不可变：覆盖／truncate 仍需禁止或协调；路径 unlink 与旧映射保留又是另一种情况。[R10]

### 7.2 建立共享 source 和独立传输 lease

当前 source 归属一次传输和 peer 清理路径。共享后，A 读取完成只能释放 A 的 lease，不能注销仍被 B 读取的 segment。某条 lane 关闭也不能把同一 region 的其他 lease 一起清掉。

缓存应以 task kind、task identity、实际文件实例／generation、范围和权限等作为 key，身份从打开映射的同一个 fd 获取，避免只按路径查询再打开文件的竞态。同 key 并发 miss 要合并注册；淘汰必须先拒绝新 lease，不能仅检查一次引用数后立即注销。

共享注册的物理 source 字节只计一次，各 peer 的活跃 lease 另做准入；否则会重复计算物理内存或失去 per-peer 控制。region 重叠、从单片升级为大 region、idle pool 与 quarantine 都要纳入同一预算。[建议方案]

### 7.3 调整协议与 Child READ 偏移

现有 READ v5 以 piece-sized source 为基础。region 模式必须区分 segment length、piece length、piece 在 segment 内的 remote offset，以及 segment generation 与 transfer identity；校验所有边界和整数溢出，避免读到相邻内容。

`ReadDone` 应结束本次传输 lease，而不是每次都撤销共享 source。注册缓存的淘汰单独执行撤权。协议版本和能力协商要明确，不能让 v5 对端把 region 长度当成 piece 长度。[建议方案；参见已有候选实现]

### 7.4 Storage GC 必须知道映射和注册何时真正结束

当前 `Storage::delete_task` 会删元数据、piece 元数据、文件和 cache；`map_upload_piece` 中上传计数在映射返回时就结束，不能代表远端授权整个存活期。单纯把 mmap 放进长期 HashMap，会绕开原有短期上传计数。[R10]

Linux unlink 后，已有映射通常仍引用旧文件，所以“路径删除成功”不等于磁盘空间和注册内存已经回收。GC 若按逻辑删除量判断空间充足，就可能持续偏离实际容量；同路径重建还要区分新旧 inode/generation。

![图 5 长期注册缓存需要的 GC 协调](assets-urma-comparison/05-gc-sequence.svg)

图 5 是建议流程，不是两个基准当前都已实现的能力。GC 与获取新 lease 必须通过同一删除／保活协议协调，防止 retiring 与新映射并发穿透。任务可先逻辑删除、物理回收延期，但 scheduler 状态、磁盘回收统计和重试语义需要一致。

### 7.5 不确定撤权必须保留资源并限制新准入

当 active lease 未 drain、注册结果不确定或撤权失败时，缓存项必须保持禁止新访问，并保留 native owner、backing 与预算；不能为了完成 GC 而提前归还池槽位。需有重试、quarantine 水位、拒绝准入与业务 fallback，避免等待资源无限扩张。

还应明确 shutdown 是否等待传输结束、何时返回未完成回收，以及进程异常退出的清理责任。现有 `providerRevocationValidated` 前提仍然有效；采用长期缓存不会消除它。

### 7.6 保持 Storage 边界清楚

建议由注册管理层统一持有 segment、mmap、generation、lease 与预算；Storage 提供不可变范围保活和 retire 协议，业务层继续按 piece 调度、校验和提交。这样可以避免让 Storage 到处调用 URMA native API，但生命周期协调不能省略。

## 8 方案选择和实施顺序

| 选择 | 收益预期 | 前提与成本 | 建议 |
| --- | --- | --- | --- |
| 保留 SEND/RECV | 复用成熟 TX/RX 注册池、窗口流式消费 | Parent 搬运和每窗口 credit 开销；仍需完整 CQE 与池回收 | 作为同负载 A/B 参照，不预判输赢 |
| 保留单 piece READ | 授权范围小、预算与传输归属明确；mmap 可省 source staging copy | 重复上传反复注册；整 piece destination 占用 | 保持基线并完成目标 provider 验证 |
| 增加热点 region 注册缓存 | 多片／多 Child 复用注册，控制保留范围 | 第 7 节的共享资源、GC、协议和授权改造 | 优先评估的优化方向 |
| 整文件长期注册 | 完整文件内注册复用最大 | 容量、pin、未完成范围、授权和 GC 粒度最粗 | 仅用于稳定且高复用的文件，作为特定策略 |
| 固定授权 source pool 换内容 | 避免重新注册 | 旧凭证与在途读取可访问新内容 | 不作为当前设计 |

建议顺序：

1. 固定软件、provider 和硬件组合，验证注册、READ、取消、旧 token、地址重用和撤权契约；分别观测 SEND TX/RX 回收与 READ source/destination 回收。
2. 在相同 piece size、并发、缓存温度、mmap 和预算下对比 SEND/RECV 与单 piece READ。报告端到端下载和 Storage 提交耗时，单独拆出注册、拷贝、credit、READ/SEND CQE 和落盘成本。
3. 若重复注册是主瓶颈且存在热点复用，再评估 region；与单片比较注册次数、命中率、P95/P99、source 字节峰值、retained/quarantine 和 GC 延期。
4. 仅在完整文件稳定、高命中且预算有余量时评估整文件；不要直接把两边默认参数当作公平测试条件。

READ 基准当前默认总字节预算为 32 GiB，source/destination 各 16 GiB，per-peer 两方向各 8 GiB，quarantine 为 1 GiB；这些是配置上限，不是已测得的最优值。单 WR 软件上限为 `u32::MAX`，实际还受双方 provider 和 piece 大小约束。AgentENV 默认发布 256 个 segment、导入 1024 个，缺少等价字节预算。[R9][A3]

**管理层决策口径：先按业务复用率选择注册策略，再统一安全回收和预算机制。不能用 AgentENV 当前代码更少，证明长期整文件注册更容易做到正确；也不能仅因 READ 是单边访问，就认定它一定比 SEND/RECV 更快。**

## 9 已有 Region 候选方案的定位

目录中已有 [RM READ Piece Region 原型](../03-implementation/rm-read/urma-read-piece-region.md)，描述独立分支 `urma-read-piece-region` 的 DFUR v6、共享 lease、按需连续 piece region 和 GC 延期机制。

它与本文建议的问题清单相关，可以作为下一阶段候选方案参考；**不属于本次 `urma-rm-read-only-cleanup` 基准**。该说明自身标明尚缺 Region 真机正确性、撤权竞态和性能验证，本次不将其离线测试结果当作本基准或目标硬件的验证结论。

## 附录 代码证据与复核入口

以下为仓库内路径及函数名，定位以第 2 节固定提交为准。Dragonfly 两分支有同名文件，不能用当前工作区文件替代 SEND 基准；可执行 `git show <commit>:<path>` 复核。

### Dragonfly SEND/RECV

- **S1** `dragonfly-client-storage/src/server/urma.rs`：`PieceSource::fill`、`handle_piece`、`open_piece_source`；mmap 到 TX lease 的复制与窗口发送。
- **S2** `dragonfly-client-storage/src/urma/session.rs`：`receive_next_window_registered`、`send_next_registered_window`、`finish_piece`；RECV 预投、RecvPosted、credit、SEND CQE 和 Done。
- **S3** `dragonfly-client-storage/src/urma/ffi/shim.c`：`dfurma_segment_create` 的 `URMA_ACCESS_LOCAL_ONLY` 和 token policy。
- **S4** `dragonfly-client-storage/src/urma/{rendezvous,transfer,buffer}.rs`：DFUR `VERSION=4`、`RoutingToken`、`TxWindowLease`、`RegisteredRxWindowLease` 和池内状态。
- **S5** `dragonfly-client-storage/src/client/urma.rs`：`UrmaStreamReader`、`handle_download`、最后窗口 Done gate、消费者退出后 abort；`src/content_linux.rs` 中注册窗口消费、CRC/pwritev 与 recycle。

### Dragonfly READ

- **R1** `dragonfly-client-storage/src/client/urma_read.rs`：persistent lane、`UrmaReadPieceLease`、单传输 deadline、transfer identity；当前 `metadata_generation` 跟随 transfer id，不是 Storage 独立内容版本。
- **R2** `dragonfly-client-storage/src/urma/read_protocol.rs`：`READ_DFUR_VERSION=5`、`ReadCapability::with_provider_limit`、`ReadSegmentOffer` 及 Parent/Child 状态机。
- **R3** `dragonfly-client-storage/src/urma/read_transfer/child.rs`：`drive_reads_with`、`drain_read_child_for_lease`、`publish_read_child_lease`、ReadDone/Done。
- **R4** `dragonfly-client-storage/src/server/urma.rs`、`src/urma/ffi/read/source.rs`、`src/urma/ffi/shim.c`：piece source、页对齐直接注册、reader 对齐复制、READ-only/PLAIN_TEXT、provider gate 和 unregister/release 分界。
- **R5** `dragonfly-client-storage/src/{lib,content_linux}.rs`：`download_piece_from_parent_finished_urma_read_lease`、`write_read_lease_to_path`，消费后 recycle 和 metadata 提交。
- **R6** `dragonfly-client-storage/src/urma/read_transfer/parent.rs`：`publish_and_wait_read_done`、`revoke_and_finish`；ReadDone 不自动等于外部撤权证明。
- **R7** `dragonfly-client-storage/src/urma/{read_registry,read_child_owner,read_source_owner}.rs`：预算、uncertain post、pending WR、retained/quarantine、UnregisterPermit、SourceRevoked。
- **R8** `dragonfly-client-storage/src/urma/destination_pool.rs`：`ReadBufferPool::take`、`put`、`shrink_to`；空闲注册池的预算与失败保留。
- **R9** `dragonfly-client-config/src/dfdaemon.rs`：`UrmaReadServer` 和 `default_urma_read_*`；软件 maxReadSize、预算、在途上限、source workers 和 Storage 并发。
- **R10** `dragonfly-client-storage/src/{lib,content_linux,content}.rs`：`map_upload_piece`、`delete_task`、`map_path_range`、`MappedPiece`；上传计数结束点、按 offset 写 piece 和文件删除。

### AgentENV

- **A1** `src/p2p/{transport,types,mod}.rs`：artifact 抽象、发布源和后端装配。
- **A2** `src/p2p/urma/transport.rs`：文件整段 mmap 发布、`remote_chunk_stream`、Bytes 复制、`unpublish` 与 shutdown 顺序。
- **A3** `src/p2p/{config.rs,urma/segment.rs}`：256/1024 默认条目数、无单段和发布总字节预算、LRU 与 backing 分离。
- **A4** `src/p2p/urma/{catalog,rm,ops}.rs`：SEND/RECV catalog、逐 WR 等待、RW/ATOMIC 注册、TokenValue=0 且未启用其校验。
- **A5** `src/p2p/urma/segment.rs`：`RemoteSegmentCache::get_or_import` 返回复制 handle；LRU/unregister 忽略错误，缺少在途 lease。

### UMDK

- **U1** `src/urma/lib/urma/core/include/{urma_api,urma_provider}.h`：segment/token API 和 provider 操作表；未提供 segment TokenValue 原地更新入口。
- **U2** `src/urma/hw/udma/{udma_u_segment,udma_u_tid}.c`：grant、pin、ungrant、注销错误语义、TokenID table mode。
- **U3** `src/urma/hw/udma/{udma_u_jfs,udma_u_jfc}.c`：SEND_INVALIDATE 与 `ummu_free_tid` 路径；不等于独立池槽位 token 轮换。

本文未新增目标硬件性能或撤权实验结论；性能取舍属于待验证的方案判断。SVG 图可离线展示，配套 HTML 内嵌全部图形，可直接浏览或打印；Markdown 用于后续评审修订。
