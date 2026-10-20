# Dragonfly URMA 注册缓存与控制通道实施计划

## 最新进度：P5 控制通道已接入，真机待验收（2026-10-19）

代码 `ff3814a`、B7 `4f4b405` 于 2026-10-20 提交，配套文档随本批提交，均未 push。用户授权先实现 SEND/RECV、后续统一测试。本轮实现可选 native 控制端点和既有控制帧字节流适配，默认 TCP；DFUR READ v7 要求双端升级。独立控制队列与 Buffer 预算，不改 READ/Storage/注册策略，不抽公共库。离线 Storage 310 passed/1 ignored、Config 48 passed、shim 13 组、B7 141 tests；硬件收发、拥塞、取消/flush、多 Child 与性能 A/B 尚待完成，P5 未验收。详见 [实现说明](./urma-sendrecv-control.md)。以下历史进度以本段及已完成文件 Cache 收敛记录为准。

## 当前范围调整（2026-10-19）

用户确认本轮仅实现普通 Task 完整文件 Cached：复用 Storage 完成判断和文件打开接口，miss 验证全文件，固定 Region/整文件注册，hit 复用 Segment。默认 piece；Persistent/PersistentCache 仍 Piece。普通 create/GC、写入和 Claim 语义恢复，不将原有历史竞态修复作为前置；专用 unlink scanner 撤出，保留 Cache 自身的引用、空闲/容量淘汰和安全注销/shutdown。SEND/RECV、公共库、磁盘压力通知均为后续独立工作。以下 P4a/P4b 内容是历史记录，当前按 [收敛后的实现](./urma-completed-file-cache.md) 执行。

日期：2026-10-19。状态：已在 `urma-cached-source` 分支开始P1a，先接入逐Piece的显式SourceLease；cached/GC和SEND/RECV尚未实现。公共库降为后续可选评估，不作为本轮前置或必交付。

依据：[架构提案](../../02-architecture/dragonfly-agentenv-urma-shared-library-design.md)、[Region旧原型](./urma-read-piece-region.md)、[本轮workers补测](../../04-performance/rm-read.md)。Dragonfly当前本地基线为 `d79c69c`；实际开工时固定三方（Dragonfly、AgentENV、工具）HEAD与dirty状态，不把该hash当作远端运行证明。

## 1. 目标与顺序

- 数据继续使用READ；控制消息逐步从TCP迁入SEND/RECV。
- 注册策略统一piece/cached，小文件整体注册是Region特例，大文件按单范围上限按需注册。
- Storage GC与URMA Cache独立：请求先获取Storage当前文件实例再查缓存，GC不调用Fabric或等待native清理；保留跨Child共享、失败保留与安全撤权。
- 先在Dragonfly落地并验证；待AgentENV明确接入时，再根据两个实际消费者评估共享范围。当前不承诺公共crate/API或跨项目迁移。

顺序：**当前实现必需的生命周期契约 → source及lease → cached范围与GC → SEND/RECV控制**。代码先放在Dragonfly，使用已有配置和错误类型，不提前建立通用后端、多层trait或公共crate。sourceWorkers机制保留，可与缓存组合，当前默认仍为0。P6/P7仅为后续评估素材。

本计划不恢复已回滚的 `urma/read/` 目录搬移，不引入SEND/RECV bulk，不实现跨项目线协议互通，不顺便优化Storage写入或前导，也不将实验日志字段固化为公共API。

## 当前进度（2026-10-19）

P1a已接入实际Parent逐Piece流程：明确SourceLease的身份、暴露、Child排空和guard释放，5个新增回归；Storage248 passed/1 ignored，Client两种构建通过。尚未解除物理source与peer的绑定、加入共享缓存或修改GC。见[首批实现记录](./urma-source-lease-implementation.md)。

P1a代码已提交 `114c96a`，文档 `d8947ab`；后续P1b在注册表及现有Piece准入路径拆分物理/peer记账与退休门禁，Storage256 passed/1 ignored，两种Client构建通过，尚未提交。注册表多peer租约能力已离线验证，远端多transfer到缓存项的挂接、内容身份/范围/GC仍待接入。继续按当前项目实际需求实现，不提前抽公共库。


P2a已将同FD身份/映射和FD保活接入现有mmap路径，实现固定窗口/不重叠范围选择器并新增9个离线回归；Storage265 passed/1 ignored，两种构建通过。选择器尚未接生产缓存，wire仍v5、生产仍逐Piece。GC方案按用户确认改为独立清理，详见[本批记录](./urma-independent-gc-cache.md)。本批与P1b尚未提交。

P2b已实现私有ReadSourceCache owner核心并接ReadOwners worker结果/退休/清理/shutdown：原子占位、watch合并、原注册表预算、完整传输租约、异常保留。新增14回归，Storage279 passed/1 ignored，两种构建通过，尚未提交；cached Fabric命令、新Offer、取消guard及后台扫描仍未接入，当前生产仍逐Piece。见[缓存核心记录](./urma-source-cache-implementation.md)。

## 2. 可独立评审的实施批次

### P0：收敛当前实现必需的生命周期和协议约束

产物：当前调用链上的所有权/退休状态、预算和协议字段约束；不设计跨项目公共API，不迁native线程拓扑。

- 定义BackingIdentity/稳定范围/保活许可；身份从同一打开实例获得，内容generation不同于现有metadata_generation/transfer_id。
- 定义RegisteredSource、TransferLease、RetireResult（完成/延期/失败保留）；列出所有权转移点及回复无人接收时的接管路径。
- 注册对象与peer解耦；lease绑定本地peer代次、session、transfer和内容generation。
- 明确物理注册预算一次计费、peer活跃lease独立准入；控制buffer预算也必须有账，不挤占未预留的容量。
- 在P5迁移时为现有控制消息增加必需的SEND/RECV适配，当前不提前抽象新的通用消息框架。业务状态机与传输保持边界；具体wire版本统一规划，禁止复用已有但不兼容的版本号。
- 控制物理队列方案优先评估专用endpoint/队列；若共用则证明READ不能消耗终结消息保留容量，包含接收补投与多peer额度。该选择在P5编码前完成。

验收：Dragonfly关键调用映射明确，逐项写出正常/取消/EOF/lost reply/native失败/GC/shutdown的资源归属和关闭依据。配置草案明确标为未实现。

### P1：先统一source与lease，保持piece行为

范围：`read_registry`、`read_table`、source owner/workers及Parent/Child transfer资源交接，保持READ WR与线程池行为。

- 先将一次transfer专属source改成显式source+lease模型；piece仍只有一次使用，结束后执行原撤权路径。
- 生命周期与native命令执行分开；禁止持有全局锁等待注册/注销，重复终结必须幂等。
- 取消或丢失回复时确保注册结果由owner接管；不确定结果保留身份、backing和预算。

验收：piece的正常/取消/错误/退休/shutdown现有契约通过；补跨peer身份隔离、结果交接失败与重复退休的必要回归。此批不启用缓存或修改GC。

### P2：实现有界注册缓存机制

范围：Dragonfly内部注册缓存（名称待定），围绕实际Storage backing建立稳定内容约束；native资源层不直接调用Storage GC，不为未来共享预先加通用框架。

- 相同key并发miss合并；hit获取独立lease，旧peer关闭不注销其它peer仍在用的source。
- 缓存状态建议为Registering/Ready/Retiring/Retained/Released；只允许Ready接新lease，退休先关准入再判断引用。
- 字节+条目上限、idle淘汰与重叠范围策略；正常传输完成仅释放lease，不注销cached source。
- LRU淘汰只从安全候选选择；旧descriptor的硬件访问必须靠有效撤权终结，软件引用归零本身不是证明。

验收：single-flight、跨Child共享、预算不重复、活跃项不淘汰、注销失败不提前归还预算、超时/旧generation不能释放新lease；不把Rust Drop作为失败资源强制释放手段。

### P3：范围选择、配置及新Offer

范围：Dragonfly Storage适配、配置、READ编码和transfer；不搬入旧Region分支全部代码。

- 正式引入registration.mode=piece/cached与maxRegionBytes；首版默认piece，1GiB仅为讨论示例，配置默认/范围在此批评审确定。
- ≤上限且完整稳定的小文件作为一个Region；大文件访问到哪个范围才注册哪个，尾Region按实际长度。
- 对不同Piece大小按完整Piece/页边界组成有界范围；未完成邻片不阻塞当前请求，退到可用Piece/更小完整范围。
- 窗口边界固定并对齐本Task的Piece；已有范围不扩展，完成1–5后新增6只注册未覆盖部分。Registering/Retiring同样占位，首版不主动合并，选择与预留原子完成。
- 显式处理不支持直接映射、内存backing、预算不足和单Piece超过单Segment上限；不静默超预算，也不把WR分块当作多Segment支持。
- Offer明确segment长度、请求offset/length、内容generation与权限；双方握手协商版本及能力，Child检查溢出/边界，不能把Region长度当作destination分配长度。
- cached正常完成协议释放本次lease，仍保留业务ACK；不在此批顺便省去全部完成握手。

验收：小/大/尾文件、缺片、可变Piece长度、跨Region边界、非法offset与overflow、大小上限与budget退路、两端版本不兼容。若新协议也用于piece，两端同步升级，旧版本按显式不兼容处理，不冒充wire行为完全不变。

### P4：独立回收与cached生产接入

范围：普通/persistent/persistent-cache的文件实例获取与URMA Cache独立后台回收。此版本替代旧GC退休屏障，见[独立GC/Cache方案](./urma-independent-gc-cache.md)。

- 请求先经Storage获取已完成Piece与当前打开文件，再按文件实例/范围查询缓存；缓存不能绕过Storage按Task ID直接提供旧内容。
- GC保持metadata删除/FD Cache清理/unlink，不等待lease或native清理，不新增GC到Fabric的强制调用链。已有打开实例可以继续传输，旧Source自行持有mmap/FD。
- 缓存独立按idle、字节/条目预算、unlink和磁盘压力退休；先停止该项准入，已有租约排空并经有效撤权后才释放backing。失败保留预算和资源。
- 小Region可能保留整个已删除文件的磁盘占用，注册预算不能替代磁盘保留治理；GC逻辑淘汰量不等于即时释放量。hard link导致nlink检测不覆盖所有业务删除，保留其它淘汰条件。
- 审计Piece metadata与文件实例关联、删除失败/同Task重建及覆盖/truncate约束；需要的修正放在内容获取/创建路径，不让Storage等待native。慢调用不持有Storage或Fabric全局锁。

验收：删除后同Task重建、open后unlink、注册中删除、范围占位/miss/租约竞态、三类Task隔离、hard link、注销失败、磁盘保留及shutdown。上述条件验证前不启用cached生产模式。后续如后台检测回收延迟不足，再单独评估加速通知。

### P5：SEND/RECV控制通道

**2026-10-19 开工判断：** 用户三组补测已支持普通完整文件的正常 Cached 传输和文件内共享，见 [对照台账](../../04-performance/rm-read.md)。允许进入 P5 设计/实现；Cached 的同 Task 双 Child/中断、容量回收与关停、未完成/Range/短尾边界作为独立余测，不扩大 Storage 修改。P5 先明确控制 endpoint/队列与最小 native ABI，复用现有状态机和编码，保留 TCP；不将 9–17 ms Offer 等待视为纯 TCP 开销，不承诺迁移即提升端到端吞吐。控制模式性能比较固定注册策略，先用 256 MiB Region 候选作同条件对照。

范围：最小native SEND/RECV ABI、控制buffer与额度、CQE路由、控制消息适配器；不恢复旧bulk session/pipeline。

- 控制缓冲长期LOCAL_ONLY注册，多RECV预投与补投；SEND缓冲持有到native退役，不因await取消释放。
- WR身份区分READ/SEND/RECV，版本/大小上限明确；并发请求、乱序响应、旧session与错误回复均受控。
- 首次endpoint发现沿现有接口；终结/取消消息保留物理发送和接收推进空间，数据满载仍可完成。
- 迁移期保留TCP适配器和明确协商；活跃会话不静默跨通道切换，shutdown推进控制WR、READ与注册结果收尾。

验收：RECV耗尽、JFS真实容量不足、低credit、多peer、控制拥塞下Done/取消仍能推进、post失败/完成丢失/EOF/超时、buffer释放安全。cached/TCP与cached/SEND-RECV单独对照，避免混淆性能来源。

### P6：公共Rust库可行性复核（延后，可选）

此阶段不属于当前实施交付；先确认AgentENV实际需求与稳定实现交集，再决定是否抽取、抽多少。下列原候选范围仅为复核清单：FFI/native资源、受控执行与完成、消息通道、READ、source/cache/lease/预算；不预定全部抽取，也不预设一定新建crate。

- 公共库不依赖Dragonfly配置/Storage或AgentENV业务类型；适配器负责对象身份、完成范围、GC和错误转换。
- SDK结构布局与绑定统一，明确feature及系统依赖；迁移不改线程安全契约，不承诺所有native handle任意跨线程调用。
- 显式close返回未清理资源状态，库持有其backing/预算直至安全；提供mock后端与确定性故障注入。

验收：Dragonfly启用/禁用URMA构建、原生命周期回归、独立crate最小示例、SDK构建检查；抽取批次本身不改变协议/默认参数，避免大规模命名搬移与行为变更混在一起。

### P7：AgentENV接入（依赖P6后续决定，可选）

- 将context/CQE、catalog消息传输、SegmentRegistry及import在途保护接到公共库；AgentENV保留artifact/P2pTransport/发现接口。
- unpublish先停止发布与获取，再退役/撤权，最后释放backing；注销失败保留资源，不忽略错误释放bounce或import。
- AgentENV整artifact策略映射为同一cached范围管理，加入字节预算；大文件不自动整文件pin。

验收：两个真实消费者共用实现，AgentENV正常/取消/unpublish/LRU/断连/shutdown通过同类资源门禁；两项目分别验证业务兼容性，不自动要求互通。

## 3. 开工与分支建议

- 开工先固定当前基线，记录工作区状态；建议新建后续架构实施分支，当前已验证分支保留便于A/B。此文不执行建分支/切分支。
- P0只收敛当前实现所需约束；P1–P4按资源模型到业务适配分提交，P5独立协议变更。P6/P7在后续另行评估，不阻塞当前工作。每批到明确验收边界再继续，不把所有工作合成一次提交。
- 旧 `c9a7411` 只逐项移植共享lease、范围选择、GC竞态测试；与当前生命周期修复、workers和WR背压重新对齐。
- 当前优先可开展P0及离线实现，不等待独占硬件。硬件契约必须保持待验证标记，不能用mock通过替代撤权/线程安全证明。

## 4. 真机恢复后的门禁

1. 固定两端实际binary、库hash、内核/provider、节点映射、NUMA/绑核、存储与预热；同批保留manifest与原始日志。先恢复piece/TCP基线及低credit/取消/shutdown门禁。
2. piece/cached × workers0/2/4；分开报告首次注册、cache hit、重复Child读取、注册字节峰值/次数、首片、READ区间、Storage区间、GC延期和失败保留。
3. TCP/SEND-RECV控制A/B保持注册策略相同；补控制队列拥塞与业务终结消息活性。
4. 再扩多Child、1→7/7→1和长时间运行。小文件、超大模型、未完整下载的P2P范围分别覆盖，不用1GiB热数据替代全部场景。

本轮数据只支持worker流水线改善趋势，4是候选而非新的默认；不将toREAD下降算作直接线程池收益。性能继续按[性能目录约定](../../04-performance/README.md)登记。

## 5. 本轮交付与未决项

10月19日前半轮已交付计划、四组workers性能记录及部分环境说明；随后按用户授权开始P1a。首批SourceLease只覆盖当前逐Piece传输的暴露/排空/清理guard，尚未实现共享物理source、缓存配置、GC或SEND/RECV；实现记录另见[SourceLease首批](./urma-source-lease-implementation.md)。P1a代码已提交 `114c96a`，配套文档随本轮提交，未push。

需在对应实现批次收敛：范围算法及非法组合、默认Region上限、控制队列拓扑和版本编码、GC延期语义。公共接口签名与crate边界延后。范围语义已明确，剩余事项可在设计评审中给出具体提案，不反复询问是否接受GC或task范围授权。

后续社区PR仍需按[状态页约定](./status.md)提醒清理新增实验日志和性能埋点。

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
