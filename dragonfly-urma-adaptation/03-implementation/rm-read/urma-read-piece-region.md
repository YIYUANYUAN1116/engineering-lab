# RM READ Piece Region 原型

更新：2026-10-10。分支：`urma-read-piece-region`，实现提交：`c9a7411`，基于 `90660ca`。本原型接受同一 task 的读取权限，按 Piece 调度、校验和写盘，按连续 Piece Region 注册 Parent source。没有注册线程池，也没有 Child import 缓存。

## 启用

`storage.server.urma.read.regionPieces` 默认为 **1**，继续使用单 Piece source 注册与撤权。取值 2–64 开启按需 Region 缓存；`maxRegions` 默认 64。

示例（这些是实验参数，不是测得的最佳配置）：

```yaml
storage:
  server:
    urma:
      read:
        providerRevocationValidated: true
        regionPieces: 8
        maxRegions: 4
        totalBytes: 2GiB
        sourceBytes: 1GiB
        destinationBytes: 1GiB
        perPeerSourceBytes: 512MiB
        perPeerDestinationBytes: 512MiB
        quarantineBytes: 256MiB
        maxReadSize: 32MiB
```

启用 Region 时优先尝试磁盘 mmap；内存 cache-resident Piece、不支持磁盘映射或无法直接注册的非页对齐范围继续单 Piece source。Region 缓存不使用 copy/staging backing，因为那样不会保留 cache key 对应的 inode。部署仍须满足现有 `providerRevocationValidated` 门禁，尤其是 unregister 的同步撤权及错误回滚契约。

**协议版本升到 DFUR 6**，offer 显式区分 Segment 长度、Piece 长度、Segment 内远端偏移。两端需要使用本版本；DFUR 5 不兼容，会在握手/版本检查时拒绝，由已有上层策略处理 fallback。配置为一个 Piece 也使用版本 6。

## Region 选择和复用

- Piece 分组以 `piece_number / regionPieces` 确定。全组必须在磁盘上完成，offset 连续、非零长度且在实际文件范围内。
- task 尾部可形成不足一个完整分组的 Region。
- 邻片未完成或缺失，立即使用当前 Piece 的范围；不等待邻片。
- 候选 Region 大于 sourceBytes 时，改为当前 Piece 范围。
- 注册 key 包含 task kind/ID、实际 mmap 文件的 device/inode/length、范围。身份从映射时同一 fd 的 fstat 获取；替换文件路径不会命中旧 inode 的注册。
- 先向 owner 查询缓存，命中不重新映射整个 Region。未命中才 mmap Region 并提交注册。注册仍在同一个 owner 上执行，并发提交对同一个 key 只注册一次。
- 已有注册只要包含请求的 Piece，就可以复用；不必强行升级到更大的 Region。
- 大 Region 与活跃的小 Region 重叠时不升级；idle 的重叠注册先撤权再替换。没有空间或无法升级时允许走原有 exact-Piece 路径。

持有的映射保留 inode 与内容页。和现有 direct source 一样，已完成范围必须保持内容稳定，不能对已注册范围 truncate、覆盖或跨 task 复用。正常外部 unlink/路径替换不会释放旧映射内容；新请求按新 backing 身份查找。Storage 自身的 GC 先停止该 task 的 Region 新 lease、撤销 idle Region，再尝试取得 task/kind 作用域的独占删除许可；活跃 lease、映射或不确定注册使删除延期。映射从打开到 native backing 释放一直持有共享许可，避免 GC 删除与新注册之间的竞态。GC 只有在删除不被延期时才增加回收空间、删除 scheduler 记录。缓存以注册预算和 LRU 有界保留，不要求几百 GiB task 整体常驻内存。

## 资源与生命周期

native Source owner 使用内部进程作用域（保留 peer ID 0），不绑定第一个 Child 的 peer 生命周期。物理注册计入 source/total byte 与 entry 预算一次。每个传输另建 lease，按 Parent 本地 peer ID/代次 + full session/transfer/metadata identity 记录（不同 Child 进程的 wire session generation 可碰撞）；每 peer 的活跃 lease Piece 字节/entry 与原有 exact source 的占用合并检查 perPeerSource 限额。

正常完成：Child 每 Piece import，READ 完成并 unimport，再发 ReadDone；Parent 释放本次 lease，返回 Done。Region 的 Segment/token 不撤销，供其他传输及后续请求复用。取消的完整 drain 采用相同的 lease 释放路径。

淘汰只选择无 lease 的 Region。先关闭新 lease 准入，再经过现有 retire → unregister → 独立撤权证明 → backing release。任一步失败，缓存项保持禁止准入，native owner、backing 和预算保留，可在后续清理重试。注册本身结果不确定、没有可用 descriptor 的 source 另存 owner ID，并占用注册条目与预算；没有独立的 provider rollback 证明时，shutdown 保留它，不自动归还资源。

超时、任务 abort、丢失 Fabric 回复不隐式释放 lease。失败 session 的 lease 仅在对应 lane target 关闭、现有 provider 门禁成立后清理；按 Parent 本地 peer ID/代次和 session generation 清理，不影响复用同一数字 peer ID 的新 lane。shared source 不进入旧的 per-lane unregister 清单。

shutdown 首先停止发现和连接，尝试回收 idle Region；未确认 drain 的 lease 不被假定完成，Runtime 保留资源并报告失败。当前 listener 使用 abort accepted connections 的既有 shutdown 路径，因此活跃传输被强制中断时仍可能保留资源到进程退出。这是明确的失败保留行为，不代表正常退出已完成安全回收。

## 观测与验证

已有 per-Piece Region 日志增加：

- `region_cache_hit`、`region_generation`、`region_bytes`、`region_offset`。
- `region_cached_bytes`、`region_cached_count`、`region_active_leases`（Region 缓存快照，不含旧路径 source 或无法完成注册的 quarantine）。
- `region_acquire_ns`、`region_register_seg_ns`、`region_register_token_ns`；命中时 register 时间为零。
- `source_e2e_ns`、`source_open_ns`、`wait_read_done_ns`。

owner 另有每 Region 的 register/evict debug 事件，不增加逐 WR 日志。B7 外部工具尚未修改，不能假定其汇总已经读取这些字段。

离线验证覆盖跨 Child 共享、独立完成、丢失回复保留、旧 session 清理、身份和范围校验、LRU/淘汰失败状态、共享 source 预算、native READ 偏移、协议往返、已完成分组/未完成邻片/尾片选择以及路径替换后的 mmap 保留、普通/persistent/persistent-cache 的 GC 延期与映射释放后的删除。

真机待测：固定 workload 对比 regionPieces=1/4/8/16；同时报告冷下载、多个 Child 重复读取、随机读取、首片延迟、注册次数/耗时、缓存命中、注册字节峰值和完整下载吞吐。尚无 Region 的硬件正确性、撤权竞态或性能数据，不能据离线测试宣称吞吐提升。

## 本次离线验证结果

- Storage：`cargo test -p dragonfly-client-storage --features urma --lib --offline`，342 passed、0 failed、1 ignored（真机测试）。
- 配置：`cargo test -p dragonfly-client-config --lib urma_read_region_configuration --offline`，1 passed。
- 编译：`cargo check -p dragonfly-client --features urma --offline` 与 `cargo check -p dragonfly-client --offline` 均通过。
- `cargo fmt --all --check` 与 `git diff --check` 均通过。
- native 编译使用本地 UMDK core include 与 build-perftest 产物；这些离线检查不证明目标硬件的注册、READ 或撤权契约。

实施过程与待测项见 [10 月实现台账](./worklog-2026-10.md)。
