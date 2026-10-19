# cached 注册与 Parent 单 Piece 适配（P3b）

日期：2026-10-19。分支：`urma-cached-source`。基于代码 `e9bdc2d`、文档 `521fbc7`；P3a/P3b 后续改动尚未提交，未 push。接续 [Region Offer 与租约命令](./urma-region-offer-and-lease-commands.md)。

## 1. 本批完成边界

接通缓存持有的物理 Source 注册、descriptor/token 保存、注册结果等待，以及 Parent 内部 cached 发布和完成适配。生产 `serve_read_transfer` 仍选择逐 Piece 路径，没有开放 cached YAML 配置；Storage 文件实例与完成范围获取、独立回收和 shutdown 清理顺序尚待接入。不能据此宣称完整 cached 下载已可用。

READ 保持 P3a 的 DFUR v6，Parent/Child 需一起升级；discovery 仍 v4，控制仍 TCP。没有新增公共 crate、修改默认预算或开启注册线程池。

## 2. 注册生产任务由缓存持有

`RegisterCachedSource` 使用普通 oneshot 回复返回 Source 身份、范围、peer generation 快照和状态 watch。物理注册的所有权不放进首请求的 ResourceReply：首请求超时、丢弃 future 或丢失回复都不取消其它请求可能共享的注册。

- owner 先原子 claim 范围并预留原注册表的物理预算，重复请求等待同一个 Source。
- `sourceWorkers=0`：用已持有的 FD 映射，向已有 reservation 注册，不能重复计费。
- `sourceWorkers>0`：派发 RegisterFile，worker 在自己的线程映射同一 FD 后调用 native。映射失败属于确定未注册，释放 reservation；不会进入 native backend。
- worker 保存 native owner；owner 保存 descriptor/token 后才发布 Ready。注册不确定、结果丢失或身份错误进入保留状态，不释放 backing/预算。
- worker 结果丢失时保留 ownerless reservation，不能伪造一个 worker owner 并继续派发清理，也不能走“确定未注册”的快捷释放。

持有 FD 后 unlink 并重建同路径，排队的映射仍读取原 inode。这个性质不证明上层 Piece metadata 属于该实例；该关联仍是后续 Storage 接入门禁。

## 3. 凭证和连接代次

ReadOwners 按物理 Source 保存 descriptor/token，校验长度与 claim 范围一致。获取 lease 时返回本次完整传输身份、Segment 相对偏移及凭证；只复制描述符/授权值，不跨线程复制 native handle。token 不进入 Debug/log。

每次 cached lease 的 register_stages 清零，避免把同一次 native pin 耗时重复记为每个 Piece 的注册。首次注册耗时观测应单独记录，不把 cache hit 解释为重新注册。

Runtime 在注册/查询命令开始时保存 peer generation，等待完成后 Acquire 必须匹配这个快照。旧连接关闭、lane ID 被新连接复用时，旧等待请求不能自动绑定新连接。Expose 继续核对活跃 peer 和租约身份。

## 4. Parent 发布与完成

内部 `publish_cached_and_wait_read_done` 校验 lane、kind/task、Piece offset、实际长度与文件几何，随后等待缓存 Ready、获取独立 lease、在发送 Offer 前完成 Expose。缓存和独占 Piece 复用同一套 Offer 发布、READ 完成和取消等待逻辑。

Offer 描述完整 Region，source_offset 指向其中本次 Piece；Child 仍只分配和完成本 Piece。cached 路径不把物理 Source 写入某条 lane 的独占 Source 清理台账，避免关闭一个连接就注销其它 peer 使用的 Region。

`finish_cached` 只在精确传输已排空后结束该 lease，再发送终结 ACK；没有每 Piece 注销。共享 Segment 的最终退休、provider 撤权与注销交给缓存维护。发布前取消仅丢弃本 lease，发布后无法确认排空则保留，不以 EOF/超时替代证明。

私有状态机的 RevokeSource 改名 FinishSource，PendingSourceRevoke 改为 PendingSourceCompletion；状态和方法使用 releasing/source_lease_released，区分独占 Source 的撤权与共享 Source 的租约结束。wire 消息未因此再升级。

## 5. 验证

在 P3a 的 286 passed 基础上新增 7 个无硬件回归，完整 Storage：**293 passed、0 failed、1 ignored**。Client 启用 URMA 与默认 offline check 均无 warning，fmt/diff 检查通过。

覆盖：同步注册前置拒绝释放原 reservation；凭证/Ready 顺序与清理；peer generation 复用拒绝；排队 worker 在 unlink/同路径重建后映射旧 inode；映射失败不进入 native；首请求回复丢失不取消生产任务；两个 peer 依次复用同一 Region，正常/取消仅释放各自租约；worker 结果丢失时保留并禁止错误清理。

Parent 回归使用真实协议/control/Fabric 命令和注册表，native owner 用 mock 资源替代；未访问真机，忽略项为 provider harness。这些结果不证明 provider 并发、撤权语义或性能收益。

日志：`/tmp/urma-cached-final-tests.log`、`/tmp/urma-cached-final-urma.log`、`/tmp/urma-cached-final-default.log`。

## 6. 下一批与启用门禁

1. 独立 idle/unlink/磁盘压力及预算压力回收，扫描不得持全局锁执行慢 native 调用；只在租约与操作排空后推进 provider 安全撤权/注销。
2. shutdown 必须先推进缓存 Source 清理，再停止/join source workers。现有顺序尚不适合持久空闲缓存；不能靠 worker Drop 释放不确定 native 资源，也不能强行制造 drain 证明。
3. Storage 返回当前打开文件实例及属于它的完成范围；审计 GC/同 Task 重建、unlink 失败、同 inode overwrite/truncate。保持 GC 不调用 Fabric、不等待 Segment。
4. 接实际 server policy 和 piece/cached 配置；补活跃 lease、注册中 shutdown、回收失败保留等回归，再开放用户选择。

不确定远端授权持续保留，仍计入预算与 quarantine。后续维护不能为清空缓存而注销其它 peer 正在访问的共享 Source。

## 2026-10-19 后续 P3c 更新

独立 idle/unlink/注册预算压力回收与 shutdown 顺序已接通；Storage GC 无 Fabric 回调或等待。Storage 300 passed/1 ignored。生产 cached 配置仍未启用，Storage 实例/完成范围与实际 server policy、磁盘压力治理尚待接入。详见 [回收与 shutdown 实施记录](./urma-cache-maintenance-and-shutdown.md)；本文件此前的未完成项为当时批次记录。
