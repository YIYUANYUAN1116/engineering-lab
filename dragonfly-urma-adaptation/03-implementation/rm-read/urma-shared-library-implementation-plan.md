# Dragonfly URMA 注册缓存与控制通道实施计划

日期：2026-10-19。状态：已在 `urma-cached-source` 分支开始P1a，先接入逐Piece的显式SourceLease；cached/GC和SEND/RECV尚未实现。公共库降为后续可选评估，不作为本轮前置或必交付。

依据：[架构提案](../../02-architecture/dragonfly-agentenv-urma-shared-library-design.md)、[Region旧原型](./urma-read-piece-region.md)、[本轮workers补测](../../04-performance/rm-read.md)。Dragonfly当前本地基线为 `d79c69c`；实际开工时固定三方（Dragonfly、AgentENV、工具）HEAD与dirty状态，不把该hash当作远端运行证明。

## 1. 目标与顺序

- 数据继续使用READ；控制消息逐步从TCP迁入SEND/RECV。
- 注册策略统一piece/cached，小文件整体注册是Region特例，大文件按单范围上限按需注册。
- 接受Storage GC集成，保留跨Child共享、失败保留与安全撤权。
- 先在Dragonfly落地并验证；待AgentENV明确接入时，再根据两个实际消费者评估共享范围。当前不承诺公共crate/API或跨项目迁移。

顺序：**当前实现必需的生命周期契约 → source及lease → cached范围与GC → SEND/RECV控制**。代码先放在Dragonfly，使用已有配置和错误类型，不提前建立通用后端、多层trait或公共crate。sourceWorkers机制保留，可与缓存组合，当前默认仍为0。P6/P7仅为后续评估素材。

本计划不恢复已回滚的 `urma/read/` 目录搬移，不引入SEND/RECV bulk，不实现跨项目线协议互通，不顺便优化Storage写入或前导，也不将实验日志字段固化为公共API。

## 当前进度（2026-10-19）

P1a已接入实际Parent逐Piece流程：明确SourceLease的身份、暴露、Child排空和guard释放，5个新增回归；Storage248 passed/1 ignored，Client两种构建通过。尚未解除物理source与peer的绑定、加入共享缓存或修改GC。见[首批实现记录](./urma-source-lease-implementation.md)。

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
- 显式处理不支持直接映射、内存backing、预算不足和单Piece超过单Segment上限；不静默超预算，也不把WR分块当作多Segment支持。
- Offer明确segment长度、请求offset/length、内容generation与权限；双方握手协商版本及能力，Child检查溢出/边界，不能把Region长度当作destination分配长度。
- cached正常完成协议释放本次lease，仍保留业务ACK；不在此批顺便省去全部完成握手。

验收：小/大/尾文件、缺片、可变Piece长度、跨Region边界、非法offset与overflow、大小上限与budget退路、两端版本不兼容。若新协议也用于piece，两端同步升级，旧版本按显式不兼容处理，不冒充wire行为完全不变。

### P4：接通GC退休屏障，完成cached生产接入

范围：普通/persistent/persistent-cache内容生命周期与注册缓存协调接口。

- Storage提供稳定backing许可；新获取与退休建立共同屏障，防止GC检查后又发布新Region。
- GC停止该内容实例新lease，驱动缓存退休；活跃/不确定远端读取导致延期，安全撤权后才释放backing。
- 删除完成前不将字节算成已回收空间；路径替换不能复用旧映射身份，覆盖/truncate须由稳定内容契约禁止或协调。
- 对预算、lease、退休、延期原因有可观测状态，慢调用不持有Storage或Fabric全局锁。

验收：GC与miss/发布/lease完成竞态、不同task kind隔离、路径替换、GC重复重试、注销失败和shutdown。P2/P3可先离线测试，但P4完成前不发布cached为可用生产模式；不存在“先注册缓存、以后再补GC”的中间部署状态。

### P5：SEND/RECV控制通道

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
