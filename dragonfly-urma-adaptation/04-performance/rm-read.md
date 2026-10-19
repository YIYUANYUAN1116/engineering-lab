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
