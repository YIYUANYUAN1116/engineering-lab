# Parent 注册缓存：owner侧状态机与worker交接

> 提交更新：P1b/P2a/P2b代码已合并提交 `e9bdc2d`，未push；下文“尚未提交”为实施当时记录。生产cached仍未启用。

日期：2026-10-19。分支：`urma-cached-source`。本批P2b尚未提交，接续[文件实例与独立GC方案](./urma-independent-gc-cache.md)。不抽公共crate，不恢复目录搬移。

## 1. 当前完成边界

实现私有ReadSourceCache，并接入ReadOwners的worker注册结果、拒绝、退休、清理与shutdown。缓存索引/状态在owner侧串行操作，native资源仍由原SourceOwner或source worker持有，物理及peer预算继续使用同一个ReadOwnerRegistry，不另设独立预算池。

**尚未接Fabric cached命令、Parent/Child新Region Offer或生产缓存配置。当前生产路径不会创建cached项，仍是逐Piece/TCP/DFUR v5。** 本批是可以离线验证的owner核心，不是已具备可运行的cached模式。同步native缓存注册、descriptor/token的缓存及结果扇出、传输取消guard、后台扫描仍待下一批。

私有模块及尚未使用的claim_cached_worker_source入口用限定的expect(dead_code)注明分批接入原因；不是公共API或通用后端框架。新命令/Offer接通后移除临时expect。泛型只复用现有注册表的ownership bundle类型，不新增native backend trait。

## 2. 原子占位与miss合并

- 文件Key为kind、Task ID、dev/inode；同实例的文件长度快照、Piece长度和Region上限保持一致。范围由P2a选择器决定。
- claim在单次owner操作内完成范围选择、原注册表物理预算准入和索引插入，无await/native调用。文件身份和长度快照来自Storage打开阶段，owner规划不执行fstat。
- 只有首次claim返回register=true，随后显式start_registration才可交给native；重复start拒绝。其它请求取得相同Source ID、范围和watch，不重复计物理预算。
- 所有物理范围持续占位，包含Reserved、Registering、Ready、Retiring、Retained；1–5之后新增6只注册未覆盖部分，不另注册1–6。
- watch只传状态，丢弃watch/首请求不取消注册，不释放物理预算。未派发Reserved可安全撤销；Registering即使无人等待，也必须接回已知成功/拒绝/不确定结果。
- Ready只是owner侧native资源已成功接管的状态；生产接入还必须保存并验证descriptor/token等可发布数据，不得只看watch就发送Offer。

## 3. 共享租约与peer记账

- cached物理Source没有专用Piece primary lease。Ready后每次acquire向原注册表申请独立lease，按本Piece使用长度记peer字节，物理Region只计一次。
- opaque CacheLease绑定Source ID、注册表lease ID、peer代次和完整session/transfer/metadata identity。同peer同传输身份不能同时绑定第二个Region。
- 发送Offer之前必须expose并记录segment generation。重复暴露或零generation拒绝。
- 未暴露租约因取消/结果丢失可释放本次peer额度，缓存Source继续存在；暴露后abandon保留租约并退休缓存项，停止新准入，已有其它peer租约仍可完成，不提前注销。
- release_drained核对完整transfer identity和segment generation，只释放本次lease；其unsafe契约要求该传输实际排空/不能恢复。ACK/EOF/timeout和watch状态本身不是证明。
- cached capability仍可在缓存存续期间授权其它传输，这不等于本次传输未结束；最终backing释放仍须provider有效撤权。不能将lease账面归零解释成旧token已失效。
- 修正drain_peer：最后一个peer进入drain也不自动退休无primary lease的共享缓存；缓存自己决定退休。peer旧代次的租约未归零时仍阻止ID复用，专用Piece原有退休规则保留。

## 4. 退休、异常与worker交接

| 情况 | owner处理 |
|---|---|
| Reserved未派发即退休 | 原注册表撤销未启动预留，移除范围，watch变Released |
| 注册期间退休/shutdown | 保留范围/预算，晚到成功只进入Retiring，不重新Ready |
| 确定拒绝且grant已回滚 | 撤销物理预留，通知Released；必须有精确的native拒绝依据 |
| 注册不确定 | attach原ownership bundle，注册表quarantine，Cache为Retained |
| worker/result丢失 | 保留占位和预算，未接管结果前禁止清理；晚到资源继续接管，不能改成已拒绝 |
| 仍有租约 | native清理派发前由cache及原注册表拒绝 |
| 注销失败/Pending/错误证明 | 继续占位和计费，不释放FD或允许重叠重注册 |
| 验证的native最终释放 | 原注册表先安全释放，Cache再观察其移除，释放索引/FD并通知Released |

Cache绑定原注册表identity；不能把“在另一个注册表找不到ID”当成释放证明。清理仍沿现有UnregisterPermit/SourceRevoked/VerifiedRetirement规则。没有按路径清理新文件，也没有把Storage GC变成native清理调用者。

ReadOwners的worker attach/reject、retire、worker_source派发门禁、complete_worker_cleanup、同步reap和begin_shutdown已对缓存项维护状态；普通Piece项仍走原分支。worker编号只是metadata，native backing仍保留在原线程。

idle_candidates提供按最后一次租约使用时间排序的空闲候选，活跃租约不进入候选；它不执行注销，也没有启动后台定时任务。unlink/磁盘压力检测和被删除大文件的占用治理仍待实现。

## 5. 验证

新增14个无硬件回归：缓存核心12个、ReadOwners worker交接2个。覆盖miss占位/首请求消失、1–5/6、共享物理/peer记账、最后peer drain、发布前后取消、完整身份/重复transfer/generation、晚到结果、确定拒绝/丢失/不确定、失败/Pending/错证明、错注册表、geometry变动、缺片命中、新旧inode/Task kind、预算失败回滚、idle排序、shutdown及worker交接。

Storage完整279 passed、0 failed、1 ignored；Client启用URMA及默认offline check无warning，fmt/diff通过。未访问provider，未新增性能结论，未提交/push。

日志：`/tmp/urma-source-cache-tests.log`、`/tmp/urma-source-cache-owner-tests.log`、`/tmp/urma-source-cache-full.log`、`/tmp/urma-source-cache-client-check.log`、`/tmp/urma-source-cache-default-check.log`。

## 6. 下一批

1. 新cached Fabric/Runtime命令保存descriptor/token，接worker与同步native注册，按watch结果为每个请求分配完整身份租约；缓存持有物理Source，不能把首请求ResourceReply丢失当作整个Source被遗弃。
2. 每次租约的ResourceReply/guard处理发布前取消、expose命令取消和发布后保留；接现有Parent retained cleanup，避免关一个lane就注销其它peer共享Source。
3. 新Region Offer与Child地址/范围检查及完成路径；同步升级版本并补兼容拒绝。完成后先接自主idle/unlink/磁盘压力清理和shutdown顺序，再启用piece/cached配置。

上述生产调用链接通前，不能使用本批核心的离线测试结果宣称cached传输、多Child共享或GC后台清理已生产可用。

## 2026-10-19 后续P3a

基础已提交代码 `e9bdc2d`、文档 `521fbc7`。后续未提交代码已升级READ wire v6并接Child偏移读取、Fabric租约命令和取消guard；生产cached注册/Parent发布/后台回收尚未实现。Storage286 passed/1 ignored。详见[新Offer与命令记录](./urma-region-offer-and-lease-commands.md)。

## 2026-10-19 后续 P3b 更新

cached 注册生产任务、descriptor/token 保存及 Parent 内部发布/租约完成适配已接通；补 peer generation 快照，防止注册等待后绑定复用的 lane ID。Storage 293 passed/1 ignored，两种 Client 构建通过。生产 cached 配置尚未开放，必须先完成独立回收、shutdown 在停止 worker 前清理和 Storage 文件实例/完成范围关联。详见 [P3b 实施记录](./urma-cached-registration-and-parent.md)；本文件此前“尚未实现”与计数为对应批次的历史记录。

## 2026-10-19 后续 P3c 更新

独立 idle/unlink/注册预算压力回收与 shutdown 顺序已接通；Storage GC 无 Fabric 回调或等待。Storage 300 passed/1 ignored。生产 cached 配置仍未启用，Storage 实例/完成范围与实际 server policy、磁盘压力治理尚待接入。详见 [回收与 shutdown 实施记录](./urma-cache-maintenance-and-shutdown.md)；本文件此前的未完成项为当时批次记录。
