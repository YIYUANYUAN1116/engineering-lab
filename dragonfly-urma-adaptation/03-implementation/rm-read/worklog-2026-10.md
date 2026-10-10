# RM READ 10 月实现台账

## 2026-10-10：Piece Region 按需注册与共享租约原型

### 版本与决策

- 代码库：`/home/yuan/workspace/dev/dragonfly/dragonfly-client-urma-read`。
- 分支：`urma-read-piece-region`；实现提交：`c9a7411`（`feat(urma): 按需缓存 Piece Region 与共享读取租约`）。
- 基线：`90660ca`（READ 完成通知与主机侧耗时观测）。
- 用户已接受同一 task 的读取授权；Piece 继续作为调度、校验和写盘单位。此前因 exact-Piece 硬件权限边界暂停多 Piece 注册的决定，在此候选分支按上述授权前提调整。原生 token 确实可访问整个 Region，软件 offset 校验不缩小硬件能力。
- AgentENV 的 parent 整体文件 mmap/注册与 Region 复用方向相近；本实现选择有预算的按需连续 Piece Region，避免几百 GiB 文件整体注册。没有加入注册线程池，也没有 Child import 缓存。

### 实现范围

- `regionPieces` 默认 1；2–64 启用 Region 缓存，`maxRegions` 默认 64。
- 已完成且连续的磁盘 Piece 分组；邻片不可用立即退回当前 Piece，不等待全 task 完成。
- 缓存按 task kind/ID、device/inode/file length、范围定位；命中复用注册，空闲 Region 可按 LRU 淘汰。
- 多 Child 共用 source，传输租约按 Parent 本地 peer/代次与 wire identity 隔离；source 实际注册预算计一次，peer 活跃租约另行限额。
- DFUR READ 升至 v6，offer 区分 Segment 长度、Piece 长度与 remote offset；两端须同时升级。
- 正常完成释放 lease；idle 淘汰才撤权。异常注册、撤权、丢失回复或未证实 drain 保留 backing 和预算。
- Storage 映射持有 task/kind 共享 GC 许可；GC 先关闭 Region 准入并撤销 idle 注册，活跃或不确定 source 使删除延期。延期时不计回收字节、不删除 scheduler 记录。
- 新增 Region 命中、注册次数相关事件、注册耗时与缓存快照字段；外部 B7 汇总未更新。

配置、生命周期与限制见 [Piece Region 原型说明](./urma-read-piece-region.md)。

### 验证与证据边界

| 检查 | 结果 |
|---|---|
| Storage 全库、URMA feature、offline | 342 passed、0 failed、1 ignored |
| Region 配置默认值、解析与边界 | 1 passed |
| Client 启用 URMA / 未启用 URMA 编译 | 均通过 |
| 格式与 diff 空白检查 | 均通过 |

覆盖共享 lease、跨 Child identity 碰撞、旧 session 清理、丢失回复保留、预算、LRU 与淘汰状态、READ 偏移、协议往返、连续范围选择、inode 替换，以及三种 task 的 GC 延期/释放后删除。

本次没有真机 run ID、节点拓扑、完整下载吞吐或硬件撤权结果。测试证明离线状态机与集成编译，不证明 Provider 契约或性能收益。测试输出当时位于 `/tmp/region-tests-final.log`、`/tmp/region-config-tests.log`、`/tmp/region-client-check.log`、`/tmp/region-default-check.log`；临时路径不作为永久实验归档。

### 下一步

1. 真机验证 v6 两端、非零偏移 READ、多个 Child 共享、取消/断连、淘汰撤权、GC 和 shutdown。强制 abort 的活跃 lease 仍可能保留资源到进程退出。
2. 同一环境/workload 对照 `regionPieces=1/4/8/16`，分别采集冷下载、重复读取、随机读取、首片延迟、注册次数/耗时、命中率、注册字节峰值与完整下载吞吐。
3. 按 [性能文档约定](../../04-performance/README.md)先建立环境快照，再登记 [RM READ 模式页](../../04-performance/rm-read.md)。不将本次离线实现登记为真机性能结果。
