# Dragonfly URMA READ 吞吐对照

记录日期：2026-10-24。数据来自此前用户回报及性能台账，本次未重新进行真机测试。

## 1. 三种口径

| 口径 | 计算/来源 | 包含内容 |
|---|---|---|
| 端到端 | B7 原始 aggregate MiB/s | dfget 完整下载过程，包含前导、URMA 传输、CRC、pwrite、收尾 |
| 去掉前导 | 1024 MiB ÷ READspan（秒） | 首次 Piece 尝试至末片完成，包含首片准备、注册/控制、READ、CRC/pwrite；不含末片后 dfget 收尾 |
| 排除 CRC/pwrite | C 模式独立实测 | Cached + SEND/RECV + Fabric owner 的持续 READ 流水线；不执行计时内 Child Storage/CRC，输入准备与完整性校验在计时外 |

“去掉前导”列由历史 batch READspan 中位数换算，属于窗口吞吐，不是重新计算的 aggregate。端到端列保留脚本 aggregate，两列统计方式不同，不用两者之差做精确成本分解。1 GiB = 1024 MiB；Gbps = GiB/s × 8.589934592。

## 2. 注册策略与控制层对照

共同条件：1 GiB 文件、32 MiB Piece、Piece 并发16；每组 warmup1 + measured3。128/128 成功、fallback0，包含 warmup32片与 measured96片。各批为新 Task/文件，Cached 仍包含首次注册，不是跨批次纯热缓存。

| 控制层 / 注册策略 | run ID | 端到端 MiB/s | 去掉前导 MiB/s | READspan ms |
|---|---|---:|---:|---:|
| TCP / Piece | read-registration-piece32-cc16-001 | 5452.7 | 9716.3 | 105.39 |
| TCP / 整文件 Cached | read-cached-file-piece32-cc16-002 | 5442.7 | 7955.9 | 128.71 |
| TCP / 256 MiB Region Cached | read-cached-region256-piece32-cc16-001 | 5922.4 | 9710.8 | 105.45 |
| SEND/RECV / Piece | read-sendrecv-piece32-cc16-002 | 5370.9 | 9432.6 | 108.56 |
| SEND/RECV / 256 MiB Region Cached | read-cached-region256-sendrecv-piece32-cc16 | 5796.1 | 8920.6 | 114.79 |

历史表格中的 `rate` 约11600–12600 MiB/s，采用“首片完成→末片完成”，已经排除了首片完成前传输/处理工作。本表没有使用该值，以免把它当作完整1 GiB传输窗口的吞吐。

### READ 活动窗口参考：不是关闭 Storage 后的实测

| 控制层 / 注册策略 | READenv ms | 1 GiB / READenv，GiB/s |
|---|---:|---:|
| TCP / Piece | 64.20 | 15.576 |
| TCP / 整文件 Cached | 55.68 | 17.960 |
| TCP / 256 MiB Region Cached | 56.96 | 17.556 |
| SEND/RECV / Piece | 71.06 | 14.073 |
| SEND/RECV / 256 MiB Region Cached | 61.89 | 16.158 |

READenv 覆盖批次首个 READ driver 开始至最后一个完成，来自软件日志；不等于纯硬件传输时间。CRC/pwrite 虽不在每个 READ driver 区间内，但仍影响后续 Piece 准入、Buffer 周转及流水线节奏。因此，不能把这一列称为“去掉 CRC/pwrite 的真实吞吐”，也不保证它是关闭 Storage 后的上限或下限。

## 3. 实际排除 CRC/pwrite 后的数据

| 层级 | 条件 | GiB/s | MiB/s | Gbps |
|---|---|---:|---:|---:|
| C：Cached URMA READ | Cached + SEND/RECV + Fabric owner，depth16 | 23.8925 | 24465.9 | 205.2353 |
| B：原生 READ | 顺序源、busy poll、绕过 Fabric/业务控制层 | 28.1287 | 28803.8 | 241.6238 |
| B：原生 READ | fixed 源 | 26.5406 | 27177.6 | 227.9824 |
| B：原生 READ | fixed 源、增加 native 观测 | 24.1937 | 24774.3 | 207.8225 |
| A：urma_perftest | RM/CTP，32 MiB，单 Jetty，depth16 | 46.9439 | 48070.57 | 403.2452 |

B/C：warmup1秒、measure10秒、Piece32 MiB、depth16；计时包含排空。C 输出 completedBytes=257026949120、completedPieces=7660、elapsedNs=10018819480；完整性与双方 shutdown 通过。

C 是目前最直接回答“排除 Child CRC/pwrite 后，Cached URMA READ 本身有多快”的实测：约23.89 GiB/s / 205.24 Gbps。它仍包含 per-Piece Cache/租约、导入、READ 提交完成、控制消息和回收；不含完整 Scheduler/RocksDB 下载业务链。B/C 的数据准备在计时外，且持续循环复用 Source，与 B7 每批新文件首次注册并不相同。不能把 C 当作上述每个 B7 run 关闭 Storage 后必然得到的数值。

perftest 输出虽标 MB/sec，按此前本地源码核对的 MiB/s 换算。各次环境和实现版本并非严格同轮 A/B；fixed 源两次结果也有波动，不能把差值全部归因于观测开销。

## 4. 注册线程补测对照

以下为另一组历史测试，均 TCP / Piece，不能与 Cached/SEND/RECV 组混作同轮 A/B。

| sourceWorkers | run ID | 端到端 MiB/s | 去掉前导 MiB/s | READspan ms |
|---:|---|---:|---:|---:|
| 0 | read-auto-piece32-cc16-005 | 5495.9 | 9540.7 | 107.33 |
| 1 | read-workers1-piece32-cc16-005 | 5272.1 | 9694.2 | 105.63 |
| 2 | read-workers2-piece32-cc16-005 | 5842.9 | 10440.5 | 98.08 |
| 4 | read-workers4-piece32-cc16-005 | 6813.9 | 10777.8 | 95.01 |

去掉前导后，workers4 相比 workers0 的窗口吞吐约提高13.0%；端到端 aggregate 约提高24.0%。这说明 headline 改善不能全部算为注册线程收益，且样本量不足以认定默认最优线程数。

## 5. 如何解读

- 生产下载：端到端约5.2–5.8 GiB/s；去掉前导后完整 Piece 处理窗口约7.8–9.5 GiB/s，仍包含 Storage。
- 持续 Cached 传输诊断：关闭计时内 CRC/pwrite 后实测23.89 GiB/s；约为 SEND/RECV + Region 下载窗口8.71 GiB/s的2.74倍，但两者测试负载、预热和业务链不同，不能据此宣称关闭 Storage 必然提升2.74倍。
- 原生 B 与 perftest 仍有差距，说明排除 Storage 后还不能接近当前 perftest 约46.94 GiB/s。尚需在相同内存布局、NUMA、Segment/地址复用方式和环境下验证，不能只归因于业务控制层。
- 无法通过“READspan − CRC p50 − pwrite p50”获得无 Storage 吞吐。CRC 与 pwrite 并发，跨 Piece 也重叠，且去掉它们会改变反压和 READ 并发。

## 6. 数据来源

- [RM READ 性能台账](../dragonfly-urma-adaptation/04-performance/rm-read.md)：注册线程、Piece/整文件/Region、SEND/RECV 生产下载摘要。
- [READ 带宽诊断方案](../dragonfly-urma-adaptation/03-implementation/rm-read/urma-read-bandwidth-probes.md)：A/B/C 方法与计时边界。
- [完整技术方案](./dragonfly-urma-cached-source-technical-design.md)：第12节收录此前用户回报的 A/B/C 数据及限制。

完整远端 manifest/evidence 未全部归档到本地。本表以历史摘要和会话结果为依据，保留其精度，不将窗口换算替代原始实验重算。
