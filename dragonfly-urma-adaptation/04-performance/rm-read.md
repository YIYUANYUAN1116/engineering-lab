# RM READ 性能记录

## 2026-10-19 · sourceWorkers=0/1/2/4 补测

记录用户提供的B7汇总，不代表助手在真机执行。实际执行日期待原始证据核对；环境和版本信息未完整归档，见每行链接的环境记录。前次workers0的run缺少manifest被跳过，本次以 `read-auto-piece32-cc16-005` 补齐。

### 完整下载与首片

时间单位ms；吞吐为脚本aggregate MiB/s，其余为batch中位数；不能把不同中位数直接相加。

| run ID | workers | 环境 | 吞吐 | dfget | toREAD | READ→首片 | READspan | 首片→末片 | tail | 成功/尝试；fallback |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---|
| read-auto-piece32-cc16-005 | 0 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 5495.9 | 197.10 | 86.94 | 23.83 | 107.33 | 82.92 | 2.84 | 128/128；0 |
| read-workers1-piece32-cc16-005 | 1 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 5272.1 | 201.60 | 93.09 | 24.51 | 105.63 | 80.74 | 2.82 | 128/128；0 |
| read-workers2-piece32-cc16-005 | 2 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 5842.9 | 180.94 | 77.60 | 16.01 | 98.08 | 82.07 | 3.00 | 128/128；0 |
| read-workers4-piece32-cc16-005 | 4 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 6813.9 | 150.15 | 54.98 | 13.43 | 95.01 | 81.23 | 2.97 | 128/128；0 |

每轮1GiB/32MiB Piece/CC16，1次warmup+3次measured：128包含32个warmup与96个measured Piece，不是128个measured。每批32个READ WR、32次post、WR/post=1，effective上限256MiB；本次每Piece一个WR。原文件hash及独立最终校验报告未提供，不把成功计数替代完整故障门禁。

### READ流水线及Storage区间

时间单位ms，batch中位数；在途为脚本记录的READ活动区间统计，不等同于设备瞬时总WR数。

| workers | 环境 | READenv | idle | busy% | 平均/峰值READ在途 | pwrite区间 | 首CQE→首次pwrite | 最后CQE→写完 | peakPwr |
|---:|---|---:|---:|---:|---|---:|---:|---:|---:|
| 0 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 67.37 | 18.50 | 72.5 | 1.38 / 6 | 86.82 | 16.11 | 37.45 | 15 |
| 1 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 65.48 | 17.89 | 72.7 | 1.37 / 5 | 84.71 | 16.35 | 36.34 | 15 |
| 2 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 58.49 | 10.41 | 82.2 | 3.16 / 11 | 86.05 | 7.50 | 37.08 | 15 |
| 4 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 55.26 | 6.48 | 88.4 | 4.83 / 15 | 84.88 | 2.69 | 36.96 | 15 |

### Piece与Source阶段

时间单位ms，measured Piece p50。register包含排队/请求往返与执行，pin仅包住native urma_register_seg调用，但仍为墙钟时间。

| workers | 环境 | Offer等待 | READ driver | Done等待 | pwrite | CRC | Piece E2E | register | pin | revoke |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 2.38 | 2.00 | 4.23 | 32.70 | 3.53 | 44.15 | 1.94 | 1.02 | 2.07 |
| 1 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 3.20 | 2.02 | 4.41 | 28.07 | 3.39 | 42.27 | 2.62 | 1.03 | 3.51 |
| 2 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 1.96 | 4.78 | 1.40 | 28.73 | 3.60 | 41.72 | 1.60 | 1.19 | 1.23 |
| 4 | [部分环境](./environments/2026-10-19-read-workers-followup.md) | 2.02 | 7.81 | 1.24 | 20.23 | 3.50 | 40.91 | 1.62 | 1.20 | 1.07 |

四组measured direct均96/0，destination hit/miss/evict均96/0/0，pkRet均512MiB；pkRet是脚本资源峰值字段，不能单凭该值判断结束后泄漏。blocking队列p50约0.01–0.02ms；实际pwrite准入等待约0.00ms，pwrite上限的本轮实际值需生成配置核对。

### 结论与口径限制

- 当前pin约1ms，先前持续7–11ms慢态未在本组重现；不认定与卸载某组件有已证实因果关系。
- 2/4线程的READ活动区间、在途并发、空闲和Done等待呈一致改善趋势；1线程接近0线程，暂不改变默认sourceWorkers=0；4仅为后续候选，不按三次样本认定生产最优。
- toREAD实为dfget启动到首次 `starting dragonfly urma READ piece attempt`，不是硬件READ开始。其前主要有进程/客户端连接、任务准备、scheduler、Parent Piece元数据同步、准入/限速；本片URMA发现、lane、source注册在该埋点之后。前导从86.94降至54.98ms不能直接算为source workers收益，后台竞争的间接影响也未证明。
- 完整吞吐变化不能全部归因于线程池。READspan约95–107ms，首片后完成区间约81–83ms、pwrite区间约85–87ms，提示后续完成节奏改善有限。分位数不直接加减作精确分解。
- READ driver单片p50随并发增大（2→7.81ms），但批次READenv缩短；driver包含post/进度/完成通知，不能作为纯链路延迟。无需据此认定性能回退。
- 汇总rate以完整文件大小除以首片到末片完成区间，排除了首片前工作，不作为实际链路吞吐；effMaxRd=256MiB是有效WR上限，不是本次实际WR长度。
- warmup lane→piece负值来自脚本反推Piece开始时间且建lane位于尝试内，不单凭此认定时钟倒退；maxRd/chk/pwrCap缺省展示不代表对应运行限制不存在。
- 本轮未覆盖低credit背压、取消/断连、GC和shutdown长期资源回收，不从正常路径成功推出这些门禁已通过。

### 原始证据位置

- [workers=1/2/4用户粘贴汇总](./records/2026-10-19-source-workers/workers1-2-4-summary.txt)，保留附件正文（CRLF规范为LF），包含最初workers0缺manifest的提示。
- [workers=0用户粘贴汇总](./records/2026-10-19-source-workers/workers0-summary.txt)，从会话正文转录。
- 远端controller原记录为 `urma-b7/results/<run-id>/manifest.json` 与同轮evidence；本轮未将manifest、逐片日志或完整环境快照复制到本仓库，不把摘要称为完整原始实验数据。

下一步研发计划见[公共库与注册缓存实施计划](../03-implementation/rm-read/urma-shared-library-implementation-plan.md)，不依赖现在继续独占真机。

## 2026-10-19 · Piece / 整文件 Cached / 256 MiB Region 真机对照

本节转录用户在会话中提供的三组 `read_attribution_summary.py` 输出，助手未在真机执行。2026-10-19 为记录日期；实际测试时间、机器/CPU/NUMA 状态、二进制 hash 和生成 YAML 尚未随摘要归档。对应修复提交为代码 `5d443c3`、B7 `098b77d`；它们是建议部署版本，未据摘要核实远端实际 HEAD/hash。

### 配置与证据口径

- 三个 case 均声明 1 GiB 文件、32 MiB Piece、Piece 并发 16、sourceWorkers=0；绑定 192–223 是此前命令要求，未附进程实际 affinity 证据。
- 每组 1 次 warmup + 3 次 measured，共 128/128 Piece；measured 为 96 Piece。每批仍为不同 TaskID/文件实例，同一 run 的 daemon 持续运行；跨 run 停止并重新启动。
- Parent 先完整下载各批文件，再启动 Child 下载；测的是新文件首次注册与文件内跨 Piece 共享，不是同文件跨批次纯热缓存或多 Child 共用同一文件。
- 每批 32 个 READ WR、32 次 post，WR/post=1；effective 上限 256 MiB，本次实际每 WR 为 32 MiB。maxRd/chk/pwrCap 的 `?/-` 不表示生成配置中没有限制。
- 吞吐是脚本 aggregate MiB/s，时间表为各脚本统计的中位数/p50，不能把不同分布的中位数相加或由其反推 aggregate 吞吐。
- B7 正常 case 包含内容校验；本节只归档用户摘要，未取得 manifest、SHA256 和逐片日志的独立副本。不将 Source 身份计数称为 native 注册 API 调用总数。

### 完整下载、前导与首片

时间单位 ms。

| run ID | 策略/上限 | aggregate MiB/s | dfget | toREAD | READ→首片 | READspan | 首片→末片 | tail | rate MiB/s | 成功/尝试；fallback |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| read-registration-piece32-cc16-001 | Piece | 5452.7 | 181.11 | 72.56 | 24.00 | 105.39 | 81.73 | 3.16 | 12528.8 | 128/128；0 |
| read-cached-file-piece32-cc16-002 | Cached / 1 GiB | 5442.7 | 182.93 | 53.89 | 46.40 | 128.71 | 82.31 | 3.28 | 12441.4 | 128/128；0 |
| read-cached-region256-piece32-cc16-001 | Cached / 256 MiB | 5922.4 | 176.81 | 61.57 | 23.17 | 105.45 | 82.28 | 3.20 | 12445.2 | 128/128；0 |

`toREAD` 是 dfget 到首次 READ Piece 尝试日志，不是硬件 READ 开始；`rate` 用文件大小除以首片到末片区间，排除首片前工作，不代表链路实测带宽。

### READ / Storage batch envelope

时间单位 ms；在途为脚本活动区间统计。

| 策略 | READenv | CQEspan | startSp | idle | busy% | 平均/峰值 READ 在途 | pwrite envelope | 首 CQE→首次 pwrite | 最后 CQE→写完 | overlap | peakPwr / earlyPwr |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|---|
| Piece | 64.20 | 62.68 | 62.60 | 16.60 | 74.1 | 1.48 / 6 | 85.52 | 15.64 | 36.83 | 46.74 | 15 / 31 |
| 整文件 | 55.68 | 48.36 | 54.26 | 7.20 | 87.1 | 6.01 / 16 | 86.21 | 0.57 | 38.35 | 47.81 | 16 / 31 |
| 256 MiB Region | 56.96 | 52.61 | 54.50 | 6.27 | 89.0 | 4.40 / 13 | 86.61 | 3.25 | 37.31 | 49.37 | 15 / 31 |

三组 batches/complete 均为 3/3；32 WR/postB，WR/post=1。Storage 区间与 READ 重叠，不能相加作为端到端分解。

### Child measured Piece 阶段

时间单位 ms，阶段表 p50。三组 lane/doneTx/pwrWait/fileOpen/writeback 均显示 0.00；每片实际 pwrite 调用 1 次。

| 策略 | Offer | dstAdm | READ driver | lease publish | Done 等待 | pwrite | CRC | pwrite 活跃始/末 | pwrite 队列 | CRC 队列 | recycle | metadata | Piece E2E |
|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|---:|---:|
| Piece | 2.62 | 0.47 | 1.98 | 0.18 | 3.81 | 27.48 | 3.49 | 13 / 12 | 0.02 | 0.01 | 0.07 | 0.05 | 43.79 |
| 整文件 | 16.77 | 0.64 | 11.36 | 0.30 | 0.14 | 25.61 | 3.44 | 10 / 8 | 0.02 | 0.01 | 0.03 | 0.04 | 47.44 |
| 256 MiB Region | 9.02 | 1.42 | 7.35 | 0.30 | 0.21 | 19.09 | 3.56 | 10 / 9 | 0.02 | 0.01 | 0.05 | 0.04 | 42.35 |

READ driver 包含提交、排队和完成通知，在途更高时单片 p50 增加不能单独解释为链路变慢。Offer 等待包含 Source 准备/注册与通知，不是 TCP 控制往返的纯耗时。

### Parent Source 与 Child E2E（measured / warmup 分开）

时间单位 ms，p50/p95 为原始样本汇总，与上方阶段表的聚合口径不完全相同。

| 策略 | use | n | Child E2E p50/p95 | Source E2E p50/p95 | register p50 | pin p50 | 等待 Child 排空 p50 | 物理 revoke p50 |
|---|---|---:|---|---|---:|---:|---:|---:|
| Piece | measured | 96 | 43.68 / 63.31 | 6.84 / 24.75 | 2.28 | 1.00 | 4.51 | 1.62 |
| Piece | warmup | 32 | 47.50 / 251.73 | 16.56 / 211.29 | 1.61 | 1.01 | 15.39 | 0.76 |
| 整文件 | measured | 96 | 47.43 / 84.71 | 18.20 / 60.41 | — | — | 13.59 | — |
| 整文件 | warmup | 32 | 51.62 / 280.46 | 17.56 / 241.84 | — | — | 17.44 | — |
| 256 MiB Region | measured | 96 | 42.05 / 75.82 | 16.70 / 39.69 | — | — | 9.22 | — |
| 256 MiB Region | warmup | 32 | 54.92 / 265.26 | 21.44 / 222.70 | — | — | 12.77 | — |

Piece measured/warmup direct 分别为 96/0、32/0，alloc/copy/token p50 均显示 0.00。Cached 的 register/pin/revoke 为不适用/未单独统计，并不是 native 注册和注销零成本。三组 destination measured hit/miss/evict 均 96/0/0，warmup 为 16/16/0，pkRet 512 MiB；这些是 Child destination 统计，不是 Parent Cache 命中率，也不能证明结束后无泄漏。

### Parent Cache 复用证据

| 策略 | use | Cached Piece | 不同 Source 身份 | 额外共享 Piece | 缺身份 | 租约完成 | admission p50 ms | 租约完成 p50 ms |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Piece | measured / warmup | 0 | 0 | 0 | 0 | 0 | — | — |
| 整文件 | measured | 96 | 3 | 93 | 0 | 96 | 0.04 | 0.02 |
| 整文件 | warmup | 32 | 1 | 31 | 0 | 32 | 0.03 | 0.02 |
| 256 MiB Region | measured | 96 | 12 | 84 | 0 | 96 | 8.26 | 0.02 |
| 256 MiB Region | warmup | 32 | 4 | 28 | 0 | 32 | 8.56 | 0.02 |

每个完整文件整文件模式用 1 个 Source、256 MiB 模式用 4 个，符合预期。额外共享 Piece 包括等待同一次并发注册的请求，不等于严格 lookup-hit 次数。admission 包含未命中注册/排队/等待；不能把 Region 的 8.26 ms 当一次字典查找，也不能把整文件 p50 0.04 ms 当首次 1 GiB 注册延迟。租约完成不表示物理 Segment 已注销。

### 启动链与首片

sample 批次均复用既有 lane；effective WR 上限 256 MiB。

| 策略 | sample-001/002/003 首片 ms | warmup lane 数 | warmup line→lane ms | warmup lane→piece ms | warmup 首片 ms |
|---|---|---:|---:|---:|---:|
| Piece | 23.64 / 23.99 / 23.96 | 1 | 94.34 | -17.38 | 215.11 |
| 整文件 | 46.72 / 45.60 / 46.36 | 1 | 95.22 | -17.35 | 244.45 |
| 256 MiB Region | 23.14 / 29.18 / 21.38 | 1 | 88.45 | -17.35 | 225.73 |

负 lane→piece 沿用脚本反推尝试开始时间的口径，不单凭此认定时钟倒退。

### 当前判断与后续

- 正常传输和文件内 Source 复用已获用户真机摘要支持；三组均 128/128、fallback 0。失败的 cached-file-001 warmup 不混入本节性能对照。
- 整文件与 Piece aggregate 吞吐约持平（-0.18%）；256 MiB Region 比 Piece 高约 8.6%，但 dfget p50 仅降低约 2.4%。首片后区间均约 82 ms，pwrite envelope 均约 86 ms；前导和统计分布变化使 aggregate 差异不能全归因于注册策略。
- Cached 提高 READ 在途并缩短 READ envelope；256 MiB Region 避免了本组整文件的首片增加，是候选值，不据 3 个 measured Task 改默认 piece 或宣称稳定收益。
- 未覆盖同 Task 多 Child 共享、取消/断连下的共享租约、容量淘汰和长期资源状态。现有 B7 fanout 按 lane 使用不同 Task tag，不能直接充当“同文件多 Child 共用 Source”证据。
- 可以进入 SEND/RECV 控制通道设计与实现，TCP 保留作功能和性能对照。Cached 的最小余测单独登记，不把原 Storage 历史竞态、公共库或完整性能扫描作为控制通道开工前置。
- 发送控制消息不是当前已确认的主要吞吐瓶颈；Cached Done 等待 p50 为 0.14–0.21 ms，Offer 的 9–17 ms 混有注册等待。SEND/RECV 收益须固定注册策略另做 A/B。

### 证据位置

用户远端结果目录为 `.../dragonfly-urma-tools/urma-b7/results/<run-id>/`；三组完整 manifest/evidence 尚未复制到本文档仓库。本节为会话摘要转录，不等同于完整原始实验归档。实现与余测边界见 [完整文件 Cached](../03-implementation/rm-read/urma-completed-file-cache.md)。


## 2026-10-20：CQE 修复后 SEND/RECV 正常路径（用户回报）

用户回报以下两组摘要，均 1 GiB / Piece32 MiB / CC16、warmup1 + sample3、effMaxRead256 MiB，128/128、fallback=0。工具 case 声明 workers0；本地修复提交 `a1fb4a7`，但本次远端实际 binary/hash、两端原始日志和完整 result 尚未另行核对。不据摘要宣布 flush/关停/多 Child 门禁完成。

| run | 注册 | agg MiB/s | dfget ms | toREAD ms | READ→首 Piece ms | Piece span ms | READenv ms | avg/peak READ | pwriteEnv ms |
|---|---|---:|---:|---:|---:|---:|---:|---|---:|
| `read-sendrecv-piece32-cc16-002` | piece | 5370.9 | 206.96 | 95.11 | 27.54 | 81.15 | 71.06 | 3.96 / 15 | 84.91 |
| `read-cached-region256-sendrecv-piece32-cc16` | cached / 256 MiB | 5796.1 | 174.87 | 56.95 | 24.83 | 88.07 | 61.89 | 4.61 / 15 | 91.69 |

measured 阶段 p50：

| run | offer ms | READ ms | DoneWait ms | pwrite ms | CRC ms | Piece E2E ms | Parent wait ms |
|---|---:|---:|---:|---:|---:|---:|---:|
| Piece | 4.61 | 8.74 | 3.96 | 20.03 | 3.42 | 42.06 | 16.13 |
| Region256 | 9.55 | 6.78 | 0.79 | 23.24 | 3.50 | 47.14 | 11.07 |

Piece 注册 p50 1.55 ms、pin 1.01 ms、revoke 1.90 ms。Region measured 为 96 Piece / 12 Source / 84 次额外复用 / noID0 / 96 leases，warmup 为 32/4/28/0/32，符合每个新文件四个固定 Region；admission/lease p50 为 0.12/0.15 ms。`sources` 是成功使用的身份数，不是 native API 调用计数。两组 destination measured 均 96 hit/0 miss，pkRet512 MiB。

历史 TCP 基线 Piece5452.7、Region5922.4 MiB/s，对应本次约 -1.5%/-2.1%；不是同轮 A/B，不据此判断回退。两组 SEND/RECV 的 toREAD 相差约38 ms，也不能把端到端差异全部归因于 Cache。

每 batch 使用新 Task/文件，仍包含首次 Region 注册：设计上的总注册覆盖字节仍为1 GiB，调用次数由32降到4，后续同 Region Piece 可复用且不逐 Piece 注销。注册耗时可能随字节数增长；Child 导入、业务租约、READ 和 Storage 成本仍存在。当前不是跨 batch 已预注册热 Source 的测试。原始聚合阶段/分位数不能相加推导关键路径。

后续用户授权先优化：本地先修 owner 对控制 CQE 的空闲误判及不可唤醒的100µs等待，尚未提交/真机验证，不把上述数据算作优化后的结果。


### 2026-10-20：源码复核后的统一指标限定

以[本轮源码审查](../03-implementation/rm-read/urma-sendrecv-cached-performance-review.md)为准：历史表格的avgRd/peakRd/busy%是软件READ driver区间的重叠计数/占比，CQEspan来自业务完成日志；均非直接硬件WR在途/网卡利用率/硬件CQE时间。此前相关“硬件并发提高”解释过强，应改为软件driver重叠提高。数据原值不变。

Cached adm不含其前面的Storage完成Piece/Task检查、当前FD打开；发送send计时只到writer channel入队。Parent Source cache与Child destination pool不同，pkRet512MiB只表示后者。单Piece READ、native envelope、post/notification字段存在包含关系，不能相加；完整批次字段为各自中位数，不能相减推导每片精确耗时。
