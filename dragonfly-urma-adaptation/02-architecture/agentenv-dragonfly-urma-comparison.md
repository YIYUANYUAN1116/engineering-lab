# AgentENV 与 Dragonfly 的 URMA 实现对比及方案建议

面向：方案评审与管理层讨论  
日期：2026 年 10 月 13 日

## 一 评审结论

**两边采用的底层路线相同，都是 URMA RM 传输模式加单边 READ。主要区别是业务对象、控制协议、内存所有权和异常回收机制，而不是 RM 与 RC 的选择。**

AgentENV 将 URMA 放在通用 P2P artifact 传输层，向上提供发布、查询、整文件读取和任意字节范围读取，服务 OverlayBD 镜像层及快照文件。Dragonfly 将 URMA 放在 piece 下载链路，围绕一次 piece 传输建立完整的请求、授权、读取、完成、撤销和落盘流程。前者更贴合沙箱按需读取，后者在传输生命周期、资源预算和故障处理上有更多显式机制。[A1–A5][D1–D7]

**建议：保留 AgentENV 的 artifact 与范围读取接口，分阶段吸收 Dragonfly 的资源管理机制；暂不直接移植整套 piece 协议。** 优先补齐内存回收与在途 DMA 的关系、真实后端间的回退，以及按字节计量的资源预算，再开展流水线 READ 和注册缓冲池优化。

本次建议讨论并确认三项决定：

1. **架构边界**：AgentENV 继续以 `P2pTransport` 为业务边界，URMA 负责加速；镜像源和快照仓库仍是持久数据来源。
2. **投入顺序**：先修正生命周期和回退问题，再优化并发与拷贝；不能用吞吐收益代替对回收正确性的验证。
3. **上线依据**：在明确的 UMDK、provider、驱动及硬件组合上验证撤权、取消和迟到 CQE，再决定灰度范围。Dragonfly 的配置开关也不能替代这项验证。

## 二 对比版本

| 项目 | 对比基准 | 说明 |
| --- | --- | --- |
| AgentENV | `p2p` 分支，`a066e1652d3d4a40cf02865342b439a27a4d8821` | URMA 源码按当前检出的提交分析；工作区仅发现 `Cargo.lock` 未提交修改 |
| Dragonfly | `urma-rm-read-only-cleanup` 分支，`a324d2c41358888bb55e7b0f48115ce66a31adac` | 对应指定目录中的实际分支名称；以该提交为准 |

Dragonfly 仓库位置：`/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read`。

该工作区的 `dragonfly-client-storage/src/client/urma_read.rs` 有一处未提交修改：`metadata_generation` 从 `transfer_id + 100` 改为 `transfer_id`，并澄清它不验证 Storage 元数据的新鲜度。本文按提交中的 `+ 100` 版本分析；两种写法均未建立独立的元数据版本机制，不改变主要对比结论。[D1]

## 三 实现对比总览

| 维度 | AgentENV | Dragonfly 指定分支 | 对方案的影响 |
| --- | --- | --- | --- |
| 业务对象 | artifact key、descriptor、字节范围 | task、piece kind、piece number、piece length | 接口不直接兼容；应复用底层机制 |
| 传输模式 | RM，READ 拉取 | RM，READ 拉取 | 没有 RM 对 RC 的路线分歧 |
| TP 类型 | 实际 import 使用 RTP | 支持配置 RTP 或 CTP，shim 有不同处理 | RM/RC 与 RTP/CTP 是不同维度 |
| 查询与控制 | URMA SEND/RECV，4 KiB JSON catalog | TCP rendezvous 与持久 READ lane，DFUR v5 | AgentENV 控制面也依赖 UB；Dragonfly 控制与 bulk 数据分开 |
| 发布时机 | 文件或字节按 artifact 发布，缓存可重复服务 | 按请求打开 piece 并注册源，传输后撤销 | 前者摊薄注册成本；后者缩小单次授权范围 |
| 源端内存 | 文件只读 mmap；失败后复制到对齐缓冲 | 可选 mmap；否则读取并形成注册源 | 两边均有源端直接注册路径，均不是所有情况零拷贝 |
| 接收路径 | READ 到 bounce buffer，再复制成 `Bytes` 流 | READ 到注册 destination，lease 交给 Storage | Dragonfly 减少一次中间堆内存拷贝 |
| READ 并发 | 单次范围内逐 WR 提交并等待 CQE | 可同时保有多个在途 WR，按 progress 补充提交 | Dragonfly 有流水线能力；实际收益需测量 |
| 注册资源复用 | 源 segment 与远端 import 缓存；每条远端流注册一个 bounce buffer | 持久 lane 与按分配长度复用的 destination pool | 两者复用的资源层次不同 |
| 容量控制 | 发布和 import 的条目数上限，16 MiB bounce window | 总量、source、destination、per-peer、quarantine 字节预算 | AgentENV 当前条目上限不足以推导内存上限 |
| 完成与回收 | CQE 等待、错误后连接失效、注销资源 | transfer 身份、完成计数、drain、撤权、lease recycle | Dragonfly 对异常资源的归属表达更明确 |
| 失败路径 | composite 设计为 URMA 加 iroh；上层另有源站或 OSS 回退 | piece 下载失败回到 TCP 下载 | 两边都需区分业务回退与 native 资源回收 |
| SDK 对接 | 手写 Rust FFI 与 `RealUrmaOps` | C shim 对接 SDK，bindgen 生成 Rust 接口 | Dragonfly 的 SDK 布局适配更集中于 C 编译边界 |

依据：[A1–A10][D1–D10]。表中“支持”指代码具有该机制，不代表已经在目标环境通过验证。

## 四 请求路径与性能成本

### AgentENV 的范围读取

```text
发布端文件或字节
    → mmap 或对齐复制
    → 注册 artifact segment
    → catalog 暴露 descriptor 和 locator

读取端 artifact key
    → peer discovery 和 catalog 查询
    → 缓存 remote jetty 与 imported segment
    → READ 到本地 bounce buffer
    → 复制为 Bytes
    → 字节流交给 HTTP facade 或文件消费者
```

该路径能够读取 artifact 中任意合法范围，适合 OverlayBD 按需拉取镜像层。scheduler 提供节点及 key 到节点的提示，descriptor 和远端内存定位信息由 peer catalog 提供。[A2–A5]

`RmReader::read_range` 按配置分块，每块提交后等待 CQE，再提交下一块。默认 READ chunk 为 4 MiB；流内部的 bounce window 最大为 16 MiB，同一条流复用该注册缓冲，channel 容量为 4。多个独立请求可以并发，但一个范围读取内部尚未采用多 WR 流水线。[A2][A3][A6]

**源端 mmap 路径避免了发布时读取整个文件到堆内存；接收端仍有 `Bytes::copy_from_slice`。** 普通文件落盘也继续经过该字节流，不能将当前实现描述成端到端零拷贝。

### Dragonfly 的 piece 读取

```text
Child 与 Parent 建立并复用 TCP READ lane
    → BufferReady 携带 piece 请求
    → Parent 打开 piece 并注册 source
    → SegmentOffer 返回 descriptor、token、offset 和 digest
    → Child 导入 source 并流水线提交 READ
    → 所有 READ WR 完成并关闭 import
    → ReadDone
    → Parent 按已验证 provider 契约注销并释放 source
    → Done
    → destination lease 交给 Storage
    → CRC32 与位置写入
    → recycle lease，destination 回池或关闭
```

控制面采用 DFUR v5，按 session generation 和 transfer identity 分派消息。同一个 Parent 的 lane 可以由多个 piece 传输复用；Child 侧空闲会话期限为 420 秒，服务端额外保留一段 control timeout 宽限。[D1–D3]

Child 使用 `max_outstanding` 与完成进度维持 READ 窗口，而不是逐 WR 同步等待。默认 `maxOutstandingPerPeer` 为 8，配置注释明确其范围是一个 piece transfer；不能把这个名字理解为所有并发 piece 共享一个全局 8 WR 上限。默认单 WR 上限为 1 MiB，另有能力兼容检查及有效 READ 大小协商。[D3][D6]

destination lease 在所有 WR 退役、import 关闭后才交给 Storage。Linux Storage 从同一不可变 lease 计算 CRC32 并执行位置写入，等待消费完成后 recycle；注册缓冲池按分配长度复用。该路径减少从 READ destination 到普通 `Bytes` 的中间拷贝，但仍有校验、系统调用及普通存储写入的成本。[D1][D4][D7][D8]

**性能判断**：AgentENV 的持久 artifact 发布有利于同一镜像层多次范围读取；Dragonfly 的流水线和 destination pool 有利于持续 piece 下载。这是从实现推导的预期，不构成性能排名。双方必须在同样硬件、缓存状态和业务粒度下测量。

## 五 生命周期和异常处理差异

### 两类完成证明必须分开

READ CQE 表示本地 WR 的完成状态；`ReadDone` 表示协作对端报告读取结束；撤权则要求旧 descriptor 与 token 不再能继续访问源内存。三者不能互相替代。

Dragonfly 将 source 注销与 backing memory 释放拆成两个阶段。`revoke_and_finish` 和 `SourceRevoked` 的契约要求外部 provider 保证撤权；C shim 明确说明，`urma_unregister_seg` 成功并不自行证明 `ummu_ungrant` 成功。服务端仅在 `providerRevocationValidated` 为 true 时允许发布 READ 服务，默认值为 false。[D5][D6][D9]

**该开关是部署方声明已经完成验证的入口，不是代码自动检测硬件撤权成功的功能。** 不能仅设置为 true，就把相关安全前提视为成立。

### 在途 destination 的所有权

Dragonfly 对已提交、明确拒绝和提交结果不确定的 WR 分开处理，维护 pending WR 和完整完成计数。未证明退役的资源继续留在 owner registry，必要时进入 quarantine，且保持预算占用。已交给 Storage 的 lease 也不会因为普通 Drop 就被回收，必须等消费者完成后 recycle。[D4][D5][D7]

AgentENV 的 `read_range` 遇到超时、完成错误或通道关闭时返回错误并使 peer connection 失效；外层流随后注销 bounce segment 并释放缓冲。当前该链路没有 Dragonfly 那样的 retained owner 和 drain 证明，且忽略注销错误。因此需要在目标 provider 上验证：错误返回时是否仍可能存在 DMA，以及注销失败时释放 backing memory 的行为是否满足契约。[A2][A3]

### 发布和 import 缓存的代价

AgentENV 的源 segment 缓存默认最多 256 条、远端 import 缓存默认最多 1024 条，按 LRU 淘汰。这减少重复注册和导入，但当前没有传输租约或在途引用保护，也没有按文件大小计算 source 总预算；被淘汰 segment 对应的 `local_artifacts` backing 仍可能保留。[A4][A6]

Dragonfly 对 active、retained、quarantine 资源明确记账；destination pool 中空闲注册内存也受预算限制。默认总预算为 16 MiB，source 和 destination 各 8 MiB，每 peer 两方向各 4 MiB，quarantine 上限为 2 MiB。这些是准入上限，quarantine 并非额外可加到总预算之外的免费空间；实际部署须结合 piece 大小与并发调整。[D6][D7]

### 权限和凭证

AgentENV 当前通用 `register_seg` 使用 READ、WRITE、ATOMIC 权限组合，token value 为 0；locator 携带 token id。Dragonfly source 注册仅授权 READ，destination 仅本地访问，source token 采用进程内不重复的带密钥置换分配，且在 Debug 中隐藏 token。[A7][D3][D9][D10]

这体现了授权粒度与凭证管理的差异。Dragonfly token 仍受 provider 的 32 位字段约束，代码中的能力与 fabric tag 校验也不应被等同于完整身份认证或传输加密。AgentENV 是否需要同等粒度，应结合节点信任边界决定。

## 六 AgentENV 当前需要优先处理的问题

以下是静态代码中可以定位的路径或机制缺口。严重程度为本次工程判断，不表示已在硬件上复现故障。

| 优先级 | 发现 | 代码依据与建议 |
| --- | --- | --- |
| P0 | `unpublish` 先删除 backing，再注销 segment | mmap 或缓冲先析构，注册可能仍有效。应先停止新读取、保留 backing，完成撤权与注销后释放；失败则保留所有权。[A3] |
| P0 | 同 key 重复发布可能让 locator 指向旧 backing | registry 对已有 key 返回旧 locator，transport 随后替换 backing。应做到幂等保留原对象，或按 generation 原子替换并延迟回收旧对象。[A3][A4] |
| P0 | 超时和注销失败缺少 destination 退役证明 | 外层忽略 unregister 结果后释放 bounce 内存。应引入 owner、在途 WR 计数、drain 与失败保留；不能把 timeout 当作 DMA 已结束。[A2][A3] |
| P1 | 远端 import 的 LRU 淘汰缺少在途引用保护 | 读请求取得的是复制出来的 handle；其他请求可淘汰相同注册。应使用受 lease 或引用计数保护的 import 对象。[A2][A4] |
| P1 | composite 没有真正转换回退 descriptor | URMA fetch 失败后，直接把原 descriptor 交给 iroh；真实 iroh 要解析 blob hash，无法使用 `urma1:` locator。应按 key 在 fallback 后端重新 lookup。[A8][A9] |
| P1 | 范围流的中途错误无法透明回退 | composite 在拿到 `Ok(stream)` 后就返回；后续 READ 错误经流传出。HTTP facade 也已有测试确认中途错误不回源。需要约定请求级重试或明确的流内续读机制。[A3][A8][A10] |
| P1 | 条目上限不能限制注册字节总量 | 应计量 source、destination、pool、retained 和 quarantine 的字节数，并将 backing 与 segment 淘汰生命周期统一。[A4][A6] |
| P2 | peer 缓存只以 EID 为 key，空闲回收未接入生产调用 | 同 EID 的 uasid 或 jetty 变化应被识别；`reap_idle` 目前仅见测试调用。建议完整 endpoint 加 generation 作为身份，并接入周期回收。[A11] |

此外，context 记录所有创建过的 jetty，connection manager 又负责主动删除 jetty，需要统一回收责任，防止 shutdown 再处理已关闭 handle。[A11][A12]

这些问题不要求将业务接口改成 piece 下载协议。可以在现有 `P2pTransport` 下补齐资源模型。

## 七 建议采用的方案

### 第一阶段 建立可验证的资源和回退边界

保留 artifact key、descriptor 和 `fetch_byte_range`，增加 source generation、传输 lease 与统一 owner registry。注销前阻止新请求；旧 backing 只在撤权成立、在途访问满足 provider 契约后释放。destination 以 CQE 退役为回收依据，处理 uncertain post 和注销失败时保留资源与预算。

修正同 key 重复发布、unpublish 顺序、import 淘汰和 jetty 重复回收责任。真实 URMA 到 iroh 回退应重新解析同 key，并明确范围流失败由谁重试、是否已向消费者交付部分数据。

**完成条件**：取消、迟到 CQE、重复发布、并发淘汰、注销失败、节点重启及真实双后端回退都有可重复验证结果；无法证明已退役的资源保持所有权并可观测。

### 第二阶段 控制并发和注册成本

引入按字节计量的 source、destination、per-peer 和 quarantine 准入；缓存同时约束条目和字节。对 READ 增加硬件能力协商与 WR 窗口，按完成进度补充提交。建立按长度分组的注册 destination pool，池内空闲资源也记账。

AgentENV 的范围大小可能差异很大，需要按范围负载设计池化策略，不能直接采用 Dragonfly 的 piece 大小假设。文件源继续保留 mmap 路径；是否长期保持整 artifact 注册，要用注册成本、pin 内存成本与命中率共同决定。

**完成条件**：在固定内存预算下，吞吐或范围延迟相对当前版本有可重复改善，且不会以无界注册内存换性能。

### 第三阶段 决定控制协议是否复用

先确定是否继续使用 URMA catalog，或将 catalog 放到 TCP/HTTP，同时由 URMA 承载 bulk READ。前者控制依赖较少且与现有实现连续；后者便于在 UB 不可用时做能力发现和错误诊断，但增加服务和协议管理。

若希望共享两项目底层代码，建议提炼 opaque native handle、owner registry、预算、CQE 分派、destination pool 和 provider 契约层。Dragonfly 的 task/piece 路由、Storage 提交和 DFUR 消息不直接进入 AgentENV 上层。

SDK 对接可参考 Dragonfly 的 C shim 加 bindgen 模式，避免手工维护 SDK 位域与结构体布局。AgentENV 当前手写 FFI 注释绑定特定 SDK 头文件版本，升级时必须核验 ABI。[A7][D10]

## 八 验证计划和需要领导确认的事项

| 验证主题 | 测试方式 | 决策依据 |
| --- | --- | --- |
| 业务收益 | AgentENV 测冷启动、热启动、范围首字节及 P95/P99；Dragonfly 测完整文件与 piece 下载 | 选择与目标业务一致的指标，不仅看 READ 微基准 |
| 数据路径成本 | 分别记录 mmap/page fault、register、import、READ、拷贝、CRC 和落盘时间 | 判断是否值得优化注册池、WR 窗口或中间拷贝 |
| 内存预算 | 单请求、多 peer、多范围及不同文件大小，记录注册和 retained 字节峰值 | 验证预算、拒绝准入与回退行为 |
| 撤权与重用 | 使用旧 descriptor/token 尝试读取，覆盖地址复用、注销失败和注册结果不确定 | 证明 backing 释放的硬件前提 |
| 取消与迟到完成 | READ 超时、客户端退出、peer 断开、重复和迟到 CQE | 确认无在途资源被提前释放，失败资源持续可追踪 |
| 兼容与回退 | 无 UB、能力不匹配、真实 URMA 失败后 iroh/TCP、流中途失败 | 验证加速失败不破坏业务完成路径 |

测试需固定并记录硬件、provider、UMDK、内核与驱动版本；区分冷热页缓存、源端 mmap 和复制路径，并使用相同业务数据及并发参数。当前代码的默认预算和分块大小不同，直接比较默认配置会混入配置差异。

建议会议确认：是否接受“保留 AgentENV 上层接口、共享底层资源机制”的边界；是否先安排第一阶段的正确性修复；由谁提供目标硬件环境和 provider 撤权验证结论；性能收益以沙箱启动还是批量镜像分发为首要目标。此时再确定投入和里程碑，比直接选择哪一套实现更有依据。

## 附录 代码依据

以下路径和定位对应第二节的提交。A 为 AgentENV；D 为指定 Dragonfly 分支。结论来自代码审查，性能收益与目标硬件行为需按第八节验证。

### AgentENV

- **A1** [传输接口与后端装配](/home/yuan/workspace/dev/AgentENV/src/p2p/mod.rs:30)：`P2pTransport` 后端选择、`p2p-urma` feature 和 composite 装配；[URMA 模块](/home/yuan/workspace/dev/AgentENV/src/p2p/urma/mod.rs:1) 明确 RM 与 READ。
- **A2** [READ 路径](/home/yuan/workspace/dev/AgentENV/src/p2p/urma/rm.rs:44)：范围校验、remote import、逐块 WR/CQE 等待及错误失效。
- **A3** [发布与流式读取](/home/yuan/workspace/dev/AgentENV/src/p2p/urma/transport.rs:435)：`remote_chunk_stream`；同文件 `publish`、`unpublish`、`shutdown` 分别从约 690、744、759 行开始。
- **A4** [segment 缓存](/home/yuan/workspace/dev/AgentENV/src/p2p/urma/segment.rs:114)：重复 key 发布、LRU 淘汰、unregister、`RemoteSegmentCache::get_or_import`。
- **A5** [catalog](/home/yuan/workspace/dev/AgentENV/src/p2p/urma/catalog.rs:1)：SEND/RECV、4 KiB JSON 控制缓冲；`transport.rs::lookup_with_hints_inner` 查询 peer catalog。
- **A6** [默认配置](/home/yuan/workspace/dev/AgentENV/src/p2p/config.rs:54)：256 个 source segment、1024 个 import、4 MiB READ chunk 和 idle TTL。
- **A7** [native 操作](/home/yuan/workspace/dev/AgentENV/src/p2p/urma/ops.rs:337)：注册权限与 token；约 489、565、593、616 行分别定位 RM jetty 创建、RTP import、空 bind 和 NOMAP segment import；[手写 FFI](/home/yuan/workspace/dev/AgentENV/src/p2p/urma/ffi.rs:1) 标明 SDK 对接版本。
- **A8** [composite 回退](/home/yuan/workspace/dev/AgentENV/src/p2p/composite.rs:77)：fetch 直接传递 descriptor；约 110 行 `fetch_byte_range` 返回流后的边界。
- **A9** [真实 iroh descriptor 解析](/home/yuan/workspace/dev/AgentENV/src/p2p/iroh/transport.rs:411)：`resolve_fetch_source`；约 709 行 `blob_hash_from_descriptor` 要求 iroh blob hash。
- **A10** [OverlayBD facade](/home/yuan/workspace/dev/AgentENV/src/overlaybd/p2p/facade.rs:262)：源站回退、范围流；约 1144 行测试 `p2p_mid_stream_error_does_not_fallback_to_origin`；[OSS resolver](/home/yuan/workspace/dev/AgentENV/src/snapshot/repository/backends/oss/resolver.rs:108) 实现固定快照文件 P2P 优先和仓库回退。
- **A11** [peer 缓存](/home/yuan/workspace/dev/AgentENV/src/p2p/urma/ctp.rs:69)：以 EID 为 key、连接创建、invalidate 和 `reap_idle`。文件名 `ctp.rs` 不代表实际使用 CTP；真实 import 在 `ops.rs` 使用 RTP。
- **A12** [context 与 CQE driver](/home/yuan/workspace/dev/AgentENV/src/p2p/urma/context.rs:115)：jetty 登记、shutdown、专用 completion reactor。

### Dragonfly

- **D1** [READ client](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/client/urma_read.rs:18)：持久 lane、lease、deadline、transfer identity；提交版约 246 行的 `metadata_generation` 为 `transfer_id + 100`。
- **D2** [控制握手和分派](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/urma/read_control.rs:1)：READ capability 与 session identity；[会话期限](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/urma/mod.rs:30)。
- **D3** [协议与状态机](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/urma/read_protocol.rs:25)：DFUR v5、generation、offer、ReadDone、CancelDrained、Done；[Child transfer](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/urma/read_transfer/child.rs:590) 实现窗口补充提交。
- **D4** [Child owner](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/urma/read_child_owner.rs:1)：pending WR、uncertain post、CQE 校验、lease 发布与 recycle。
- **D5** [Source owner](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/urma/read_source_owner.rs:19)：`UnregisterPermit` 与 `SourceRevoked`；[Parent 撤权](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/urma/read_transfer/parent.rs:410) 拆分注销和释放。
- **D6** [配置与默认值](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-config/src/dfdaemon.rs:1066)：provider 验证开关、预算、source workers、WR 窗口与存储写并发；约 1153 行起为默认预算。
- **D7** [owner registry](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/urma/read_registry.rs:1)、[destination pool](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/urma/destination_pool.rs:1)：预算、保留状态和按长度复用注册资源。
- **D8** [Storage lease 消费](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/lib.rs:922)：消费、recycle、metadata 提交；[Linux 存储路径](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/content_linux.rs:594)：CRC32 与 pwritev。
- **D9** [Parent 服务](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/server/urma.rs:181)：发布 gate；约 370 行 token 分配，约 730 行源端 mmap/复制，约 807 行 provider 契约和清理。
- **D10** [构建脚本](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/build.rs:18)：C shim 编译与 bindgen；[native shim](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client-storage/src/urma/ffi/shim.c:497)：RM 与 TP 类型处理，约 1029 行 READ 权限，约 1126 行注销和释放边界。
- **D11** [piece 业务回退](/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read/dragonfly-client/src/resource/piece.rs:426)：URMA 尝试失败回 TCP；普通、persistent、persistent-cache 三种 piece 都有该路径。

注意：两边部分模块注释保留了旧阶段描述。本文以实际执行代码为准，例如 AgentENV `transport.rs` 顶部称远端 catalog 是后续工作，但当前已创建并调用 catalog；Dragonfly source owner 顶部称未接生产 dispatch，但 server 已调用 source 注册与回收流程。
