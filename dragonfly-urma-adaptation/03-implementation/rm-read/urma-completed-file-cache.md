# 普通 Task：仅完整文件启用 URMA Cache

日期：2026-10-19。分支：`urma-cached-source`。本轮代码已提交 `ab28840`，B7 已提交 `596640b`，均未 push。本页取代 P4a/P4b 将通用 Storage 生命周期和写入改造作为 Cached 前置条件的方案；旧文档保留为历史记录。

## 实现边界

```text
Parent 收到 Piece 请求
  → 复用 Storage 等待当前 Piece 完成
  → 打开当前普通 Task 文件，获取文件身份
  → URMA Cache 查询
      命中：复用 Segment，取得本次传输租约
      未命中：检查全文件 Piece 是否齐全、完成且在磁盘
          不完整：原 Piece 注册路径
          完整：按固定窗口 mmap / 注册 / 缓存，取得租约
  → Child 只 READ 当前 Piece
  → 释放本次租约，物理 Segment 保留至淘汰
```

生产准入仅允许普通 Task；Persistent/PersistentCache 继续 Piece 路径。控制仍 TCP，bulk 仍 READ，DFUR v6 不变。没有公共 Rust crate，也未改变默认预算、sourceWorkers 或 WR 准入。

## 配置

```yaml
storage:
  server:
    urma:
      mmapContent: true
      read:
        providerRevocationValidated: true
        registration:
          mode: cached
          maxRegionBytes: 1GiB
```

- `mode` 为 `piece` / `cached`，默认 `piece`。
- `maxRegionBytes` 默认 1 GiB，必须非零；它是小文件整体注册的阈值，也是大文件固定窗口大小上限。
- 文件不大于上限：整个文件注册；更大文件：窗口按完整 Piece 向下对齐，仅注册请求所在窗口。尾窗口截止文件末尾。
- 当普通 Piece 比窗口上限大、文件不适合 mmap 或 `mmapContent: false` 时使用原 Piece 路径。
- 首次实际注册仍受现有 Source/总预算及 provider 能力限制；native 错误、容量和超时仍使用现有错误/传输回退链，不在已暴露 Offer 后切换 Source。

## 如何判断文件完整

`Task.is_finished()` 只表示 `finished_at` 已设置。现有 Range 下载成功也会设置它，因此本轮不修改这个状态的原有语义。

未命中时复用 `get_pieces(task_id)`，要求：

1. Piece 数等于 `ceil(content_length / piece_length)`。
2. 排序后编号从零连续、offset/length 为标准几何，支持短尾片。
3. 所有 Piece 均完成且不属于内存缓存中的 Piece。
4. 打开文件长度等于 Task 的 content_length。

不收集邻近窗口完成区间，不对未完成文件合并注册。生产注册请求仅提供全文件完成证据，所以选择的始终是完整固定窗口。

命中路径只检查当前 Piece 可用性、Task 几何和打开文件身份，不全量扫描 Piece。首次请求另一个尚未缓存的窗口仍会重新检查全文件；暂不新增第二层“文件已验证”缓存。

`read_storage_source.rs` 仅是私有薄适配，无 TaskFileLifecycle、写入 Ticket 或 GC 回调。沿用 `map_upload_piece` 的完成内容不再改写约定，不宣称修复旧下载与显式删除/重建等历史竞态。

## Cache 内部职责

- Key 包含 kind、Task ID、打开 FD 的 dev/inode 和窗口范围。mmap 使用同一个 FD，持有 backing 至 native 安全释放。
- 查询请求的完成范围为空表示 lookup-only：miss 不创建占位、不消耗预算、不调用 native。注册请求才携带完整文件证据；owner 原子占位合并并发 miss。
- 缓存物理 Source 独立于 lane/传输，每次传输持有独立租约。取消、远端排空和注销继续使用既有约束，不能用引用计数代替 provider 撤权保证。
- 保留空闲淘汰（当前内部 420 秒）、预算压力 LRU、安全注销、失败保留及 shutdown。移除专用 fstat/unlink 扫描线程。
- Storage GC 按原顺序删除元数据、清 FD cache、unlink，无 Fabric 调用，不等待 READ 或注销。
- unlink 后 FD/mmap 可能继续占用整个 inode 的磁盘空间，直至缓存淘汰/注销。注册字节预算不等于磁盘占用预算，本轮未新增磁盘压力协调。

## 已撤出的改造

- PieceWriteTicket、PendingPieceClaim、同 Piece 写入许可和后台 pwrite 取消协调。
- Claim 身份、普通等待者超时与孤儿记录清理的改造。
- 普通 TCP/回源/RM READ 写入入口迁移。
- TaskFileLifecycle 和 metadata/content 的 Arc 生命周期封装。
- create_new、重建自动清残留、全局几何限制和 GC 元数据失败后停止删除的行为调整。

上述问题如需修复，分别复现和单独提交，不作为本轮 URMA Cache 的前置条件。

## 验证与限制

- Storage 离线回归：305 passed、0 failed、1 ignored（真实 provider 测试）。
- Config 离线回归：47 passed、0 failed。
- 覆盖 Range 完成标记但文件不完整、短尾片、缺失/未完成/错误几何记录、内存缓存 Piece、文件缺失/大小不匹配、正常 GC 后重建文件身份分离。
- Cache 模型覆盖 lookup-only 不注册、窗口内跨 Piece 复用、其它窗口 miss；既有模拟 Parent/租约/注销/shutdown 测试继续运行。
- 未进行真机 Cached 端到端、并发撤权和性能验证，不据离线结果宣称吞吐收益。
- 原 Piece 的实验日志文本保留。Cached 使用独立的租约完成日志并附 `source_cached` 字段；B7 的旧 revoke 计数文本不能直接解释为 Cached 物理注销次数。

## B7 配套（2026-10-19）

B7 已支持 registration 嵌套配置校验/YAML overlay，原 READ case 显式回到 piece；新增 `read-registration-piece32-cc16`、`read-cached-file-piece32-cc16`、`read-cached-region256-piece32-cc16` 三组，固定 1 GiB 文件、32 MiB Piece、cc16、workers0、1 warmup + 3 samples。READ profile 默认目标分支更新为 `urma-cached-source`，两端需要重新构建并部署。

Parent 完成日志增加已存在的 Source 身份（registry/sequence，不含 token）。Cached case 校验每个 Task 的全部 Piece 走 Cached，并实际使用 1/4 个不同 Source；身份缺失、旧 Piece 路径或每 Piece 独立 Source 均不能通过复用证据校验。其含义是成功使用的 Source 数，不等于 native 注册 API 调用次数。日志统计区分缓存租约完成与物理注销，不用缓存传输的零值 shim pin 字段解释 native 注册性能。

每批仍为不同 TaskID，覆盖文件内并发/跨 Piece 共享，不覆盖跨批次纯热缓存、未完成文件回退或 GC 竞态。B7 **137 个离线测试通过**，三组配置和整文件 prepare dry-run 通过；无远端执行或硬件验证。命令和字段解释见工具目录 README 的“完整普通文件 Cached 注册对照”。工具提交 `596640b`，代码提交 `ab28840`，均未 push。

## 2026-10-19：首次 Cached 真机运行后的接线修复（代码 `5d443c3` / B7 `098b77d`）

用户回报整文件 Cached warmup 失败：B7 按 Task 校验 cachedPieces=0，原始日志汇总实际出现 1 条 Cached READ 完成、0 条租约完成，以及 32 次 TCP fallback；未进入 measured samples。源码确认两个接线遗漏，不以此结果推断性能：

- 生产 serve_read_transfer 调用 Piece 专用 revoke_and_finish，Cached 没有 source_lease，必然返回 Parent source lease missing，未正常发送 Done。改用统一 ParentTransfer.finish，按实际 cached_lease 分派完成；两个具体完成方法改为私有，Cached 模拟正常/取消回归和已有专用 harness 都使用统一入口。
- Parent 完成日志没有显式 task_id，B7 的 filter_task_scoped_log 仅按 task_id 过滤，导致原始 Cached 完成记录未进入复用证据。补齐完成/租约完成日志的 task_id，保留严格 Source 复用校验。
- attribution 在没有 sample 日志时将 warmup 当作 legacy sample，现排除显式 warmup/sample 后再选择 legacy。B7 repo 校验已由工具提交 a96a5c4 加入 urma-cached-source，本轮补对应别名回归，不覆盖库存路径。

验证：Cached 模拟回归通过；Storage 串行 **305 passed/1 ignored**；Client URMA check 通过；B7 **138 tests passed**。首次并行全量有一个未修改的 owner wake 时延断言失败，串行原断言通过，未放宽阈值。修复已提交：代码 `5d443c3`、B7 `098b77d`，均未 push，未再次真机验证。需两端同步重新构建，并使用新 run-id 重新 prepare/run；旧 warmup 失败不能作为吞吐数据，也不能仅修改 manifest 判通过。

## 2026-10-19：正常路径真机摘要与下一阶段

用户回报 Piece、整文件 Cached、256 MiB Region 三组 128/128、fallback 0。Measured 的 96 Piece 分别在 Cached 两组使用 3/12 个 Source，租约完成均 96。吞吐 5452.7/5442.7/5922.4 MiB/s，首片后完成区间 81.73/82.31/82.28 ms，pwrite envelope 85.52/86.21/86.61 ms；不将 aggregate 差异全部归因于缓存，默认仍 Piece。完整转录与口径见 [性能台账](../../04-performance/rm-read.md)。

建议最小余测，仅围绕 Cache 新增职责：

1. **同 Task 双 Child：** 读取同一 Parent 文件实例，实际共用同一组 Source；先正常共享，再中断一个 Child，另一个仍能完成。核对 Source 不因单 Child 退出提前注销；原生状态不确定时可按现有契约保留。现有 B7 fanout 是各 Child 不同 Task tag，需要新增同 Task 用例。
2. **容量/淘汰与关停：** 降低缓存容量制造压力，验证活跃 Source 不提前释放、空闲 Source 可安全淘汰、正常关停清理与不确定状态保留；资源预算不能在 native 清理前归还。刻意压力下允许原有明确拒绝/回退，不要求人为设低预算仍零回退。
3. **准入边界：** 正在下载/仅 Range 完成的文件仍走 Piece；完整文件的短尾 Piece、短尾 Region 正常注册/读取。只验证 Cached 选择和范围，不扩展为 Storage 历史竞态治理。

可以开始 SEND/RECV 控制通道设计和实现，不等待完整性能 sweep 或公共库。TCP 保持功能/性能基线；在切换默认通道或宣称生产验收前完成上述必要回归以及 SEND/RECV 自身的收发/CQE/取消门禁。当前三组不是同 Task 多 Child 或跨批次纯热缓存证据，完整 manifest/日志与部署 hash 尚未归档。
