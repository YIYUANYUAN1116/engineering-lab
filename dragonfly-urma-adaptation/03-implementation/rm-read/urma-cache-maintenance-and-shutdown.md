# 独立缓存回收与 shutdown（P3c / P4 部分）

> **2026-10-19 范围调整：** 本文为此前设计/实现记录。当前仅完整普通文件使用 Cached；TaskFileLifecycle、写入 Ticket/Claim、普通 create/GC 行为改造及专用 unlink 扫描已撤出。原 Storage 历史问题不作为 Cached 前置修复，Persistent Cached 和公共库暂缓。以 [收敛后的实现](./urma-completed-file-cache.md) 为准。

日期：2026-10-19。分支：`urma-cached-source`。代码基线 `e9bdc2d`、文档基线 `521fbc7`；P3a/P3b/本批尚未提交、未 push。接续 [cached 注册与 Parent](./urma-cached-registration-and-parent.md)。

## 1. 当前交付边界

本批接空闲回收、独立 unlink 检查、注册预算不足时的 LRU 退休，以及先清理共享 Source 再停止 worker 的 shutdown 顺序。Storage GC 没有新增 Fabric 回调、等待或 native 操作。

生产仍走逐 Piece 注册，cached 配置未开放；READ 仍 v6、控制仍 TCP。Storage 当前文件实例与完成范围的关联、实际 server policy、独立磁盘压力策略及配置门禁仍待下一批。

## 2. 维护与文件检查

维护决策在 fabric owner，fstat 放入懒启动的 `urma-cache-fstat` 独立线程，不能阻塞 READ post/CQ owner。没有引入通用执行器或公共库。

| 项目 | 本批内部策略 |
|---|---|
| idle | Ready 且无 lease，最后使用距今 420 秒后退休；这是独立的 Source cache 常量，不绑定 peer/control 生命周期 |
| 文件检查 | 每秒提交一批已打开文件的 weak handle，用同 FD 的 nlink 检查 unlink |
| 热循环 | cache 元数据维护最多每 10 ms 一次；shutdown 不节流 |
| 无 WR/命令但缓存非空 | owner 最长 park 1 秒；新命令通过 unpark 立即唤醒，缓存空时保留 blocking_recv |
| 预算不足 | 返回原 Capacity，同时退休一个最早使用、无活跃 lease 的 Ready Source |

上述为尚未生产启用的内部策略，未新增用户 YAML 参数。不是 provider 性能参数或撤权超时。

检查队列和结果队列均有界，最多一批在途；排队 weak handle 不额外保活文件。检查时临时升级 FD，结果只带不可复用的 Source ID 和错误。旧 Source 已被清理时忽略晚到 ID；同路径重建的文件不受旧结果影响。

unlink 使旧 Region 停止新准入，但不释放活跃租约或 backing；注册中的 Region 继续占位，晚到注册成功只进入退休清理，不重新 Ready。metadata/fstat 错误不当作文件已删。硬链接使 nlink 仍大于 0，因此不能把 Storage 路径消失等同 inode 无链接；idle 仍可回收无 lease 的 Source。

scanner 异常退出会记录错误，继续 idle 回收，后续注册命令可重新创建 scanner。不能因 scanner 丢失而释放 native 资源。

## 3. 安全清理与预算

缓存记录注册是否已明确成功。自动 native 清理必须同时满足：

1. 已知成功注册，注册结果已交接；不包括不确定/丢失的注册。
2. Region 已退休，不能新增租约；所有本次身份对应的租约与操作已排空。
3. 注册表通过 cleanup 检查。
4. Runtime 的 providerRevocationValidated gate 已开启，部署已提供包括旧 capability 不可恢复访问的 provider 撤权契约。

软件条件和配置开关不证明硬件撤权。Runtime 按该部署契约提供 identity-bound permit/proof；SourceOwner 仍先成功注销，之后才释放 backing。EOF、idle 到期、unlink、普通 ACK、单条 lane 的关闭均不能替代这些条件。

sync baseline 在 owner 执行原 staged cleanup；有 source workers 时向原持有者派发 CachedCleanup，native handle 不跨线程移动。没有全局 Storage/Fabric 锁跨 native 调用。

确定注册但普通清理失败沿用最多 3 次的有界重试，间隔约 100/500 ms；worker 丢失或不可用停止重试并保留。注册不确定/结果丢失不自动制造 rollback proof。保留项继续占范围、FD、物理预算和 quarantine，不能为了接纳新请求释放账面额度。

容量失败只发起 LRU 退休，不提前返还预算，也没有把请求伪装为成功。调用者仍收到 Capacity，可在清理后重试或 fallback；实际 server cached policy 接入时需处理这一准入等待/回退。活跃 Source 不进入压力候选。

## 4. shutdown 顺序

旧顺序先等待派发任务，再 stop/join workers，持久空闲缓存可能尚未注销。本批调整为：

```text
停止新准入，退休缓存，停止提交文件扫描
  -> 继续处理晚到注册、已排空 lease 释放和安全清理
  -> 推进 peer drain / READ CQ / 必要的本地 endpoint flush
  -> 所有 READ 物理 owner 和 lifecycle work 都已清空
  -> stop / 有界等待 / join source workers 和文件检查线程
  -> 关闭 endpoint、JFC、destination pool 和 runtime
```

source workers 在最后一个共享 Source 清理之前一直可用。注册中 shutdown 的晚到成功不能发布 Ready，也不能因停止 worker 而丢失清理机会。已有 lease 的不确定远端访问不会因 shutdown 或本地 endpoint flush 自动被认定排空。

超时、native 不确定或仍有 lease/owner 时返回 Shutdown 错误并保留 Runtime/native/backing/预算；不停止仍需承载这些 owner 的 worker，也不以 Drop 强制释放。阻塞的文件检查线程不被无限 join。

## 5. 验证

在 P3b 的 293 passed 基础上新增 7 个无硬件回归：

- scanner 识别打开的旧 inode 与硬链接、同路径替换，并且 queued weak handle 不延长文件保活。
- 自动清理要求明确成功注册和全部 lease 排空；注册不确定/丢失不进入队列，普通清理失败可保留重试。
- 压力退休选择 LRU idle，跳过活跃 Source；注销证明前预算不返回，之后重试可准入。
- 入队发生在 park 前仍保留 wake token，不丢失新命令唤醒。
- 实际 Runtime shutdown 对 Ready/晚到注册均先 cleanup 后停止真实 worker executor，native 资源用 mock backend。
- unlink 扫描可独立驱动 Runtime 清理，不调用 Storage GC，不影响同路径新文件。
- Runtime 维护不会在活跃 lease 或 provider gate 未开时执行 native cleanup。

完整 Storage：**300 passed、0 failed、1 ignored**；Client 启用 URMA 与默认 offline check 均无 warning，fmt/diff 通过。忽略项为 provider 真机 harness；未真机，未新增性能结论。

日志：`/tmp/urma-cache-maintenance-full.log`、`/tmp/urma-cache-maintenance-client.log`、`/tmp/urma-cache-maintenance-default.log`。

## 6. 仍需完成

1. Storage 当前文件实例与完成范围获取：审计 metadata/open/GC/同 Task 重建、unlink 失败及原 inode overwrite/truncate，不能只依赖 dev/inode。
2. 实际 server cached policy、piece/cached 配置及容量失败后的等待/回退；生产配置仍未开放。
3. 独立磁盘压力检测与占用治理尚未实现。映射的 Region 字节预算不能代表整个未链接 inode 的占盘量；本批 unlink 检查可及时触发退休，但活跃/不确定 lease 仍可延迟磁盘释放。下一批结合 Storage 实际空间门禁定义策略，不能自行硬编码磁盘阈值或把风险当作已解决。
4. 真机验证 provider stale token 撤权、并发注册/清理、长时间运行、GC 与多 Child。mock 只证明软件顺序。

## 2026-10-19 后续 P4a 更新

普通 Task 创建/删除/打开快照的内部协调已接，快照返回 FD 与固定窗口内完成 Piece，GC 不等待 native；Storage 307 passed/1 ignored。写入 FD/文件代次与完成 claim、blocking pwrite 取消排空及 Persistent 硬链接尚未接入，生产 cached 仍关闭。详见 [Storage 文件快照记录](./urma-storage-file-snapshot.md)；此前未完成项为对应批次记录。
