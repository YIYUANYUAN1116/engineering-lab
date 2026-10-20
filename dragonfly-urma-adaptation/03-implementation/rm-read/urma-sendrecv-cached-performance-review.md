# SEND/RECV + Cached 性能源码审查

日期：2026-10-20。范围：当前 Dragonfly `urma-cached-source` 分支、B7 汇总源码，以及用户提供的 Piece/TCP、File/TCP、Region/TCP、Piece/SENDRECV、Region/SENDRECV 摘要。

代码基线：`a1fb4a7`。工作区另有上一轮未提交的三个文件调度修改（fabric/runtime/native_control），仅涉及控制 CQE 计数与可唤醒等待。用户本次数据不包含该修改的性能验证。本轮不增加、不回退代码；只做源码分析和文档记录。没有获取远端完整 manifest/逐片日志/环境快照，没有运行真机；文中的时间来自用户摘要，因果关系按确定程度区分。

## P0 汇总口径实施进度（2026-10-20）

提交状态更新：P0及B/C launcher已提交工具 `0c4a7dc`，B/C test-only入口代码 `94c4254`，owner调度改动单独提交 `49521cc`。下文保留各阶段审查快照；未真机，未确认性能收益。

用户选择先改1，已仅修改B7工具的字段解析、显示名称和旧结果重算，不改产品代码。`readDriver`从每片data-completion日志解析native/post/通知字段，避免重复消费后续transfer汇总；新增软件区间语义标记，保留原始JSON数值/历史key。人读表改用rdDrv/drvEnv/avgDrv/peakDrv/active%，发送改称doneEnq，Source表明确cacheAdm/leaseEnq和Child dstRet。

新增native归因表包含driver/sub/admQ/ownerQ/postCmd/postAPI/nativeEnv/cqeObs/wake及timedWRs，时长为各字段p50且不相加；--json另保留post→CQE sum/max、progressWait和逐字段count。缺字段为“-”，真实零值保留；native_timed_wr_count=0时不把零native时长当有效测量。原manifest完整统计不因本地只剩部分sample日志而被覆盖，warmup不混入。工具**146 tests passed**，未真机、未提交。原结果可用新脚本直接重算，无需更新dfdaemon。以下为本次实现前的审查快照；P1/P2候选未实施，上一轮产品三文件调度补丁仍未提交。

## 1. 结论

1. **不能以100µs等待解释当前毫秒级性能。** 上轮修改消除的是确实存在的额外等待，尚无它是主瓶颈的证据；一次等待的长度也不能直接乘以消息数，当作端到端可回收时间。
2. **Parent Segment 缓存确实复用成功，但未消除整个 Piece 的固定工作。** 每个新Task的冷注册覆盖仍为1GiB；后续每Piece仍经过当前文件打开、业务租约、Offer、Child import、READ、unimport、ReadDone/Done和Storage写入。Cached不是端到端零成本路径。
3. **最明确的控制层结构问题是阻塞与串行的组合。** workers0时，较大的Region mmap/注册同步执行在唯一Fabric owner；同一owner又负责控制SEND/RECV post/poll。控制发送还限制为每lane每方向一个包在途，下一包等上一包本地CQE及async回复；不同Piece共享该发送次序。
4. **数据阶段仍受Storage及全流程CC16影响。** 每Piece等Done后才开始pwrite/CRC；写入与CRC并行，但Piece许可直到Storage提交之后才释放。提高READ供给速度不等于能突破这个完成节奏。
5. **目前不能给出各原因占用多少毫秒，更不能承诺优化倍数。** 特别是现有avgRd/peakRd不是硬件WR计数，单Piece READ不是纯DMA时间。应先用已有native计时拆分软件等待，再验证具体结构变化。

## 2. 数据对照：哪些变化已经发生

表中时长为ms，阶段为各自p50；历史TCP与新SENDRECV不是同轮A/B，不直接判定回退。

| 路径 | agg MiB/s | toREAD | Offer | READ driver | DoneWait | pwrite | READenv | pwriteEnv | 末READ完成日志→末pwrite结束 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Piece / TCP | 5452.7 | 72.56 | 2.62 | 1.98 | 3.81 | 27.48 | 64.20 | 85.52 | 36.83 |
| Region256 / TCP | 5922.4 | 61.57 | 9.02 | 7.35 | 0.21 | 19.09 | 56.96 | 86.61 | 37.31 |
| Piece / SENDRECV | 5370.9 | 95.11 | 4.61 | 8.74 | 3.96 | 20.03 | 71.06 | 84.91 | 35.32 |
| Region256 / SENDRECV | 5796.1 | 56.95 | 9.55 | 6.78 | 0.79 | 23.24 | 61.89 | 91.69 | 35.55 |

新两组均128/128、fallback0。Region measured为96Piece/12Source/84次额外复用、noID0、96lease；warmup32/4/28/0/32，符合每个新Task四个Region的正常共享路径。

### 可以得出的结论

- Cached避免了逐Piece物理注销；TCP数据中DoneWait3.81→0.21ms，以及SENDRECV中3.96→0.79ms，与该结构收益方向相符。不同样本的p50不能相减，作为每片精确节省时间。
- Region/SENDRECV的Storage实际pwrite为23.24ms，pwrite envelope91.69ms，末READ完成日志之后仍有35.55ms的pwrite尾部；Store阶段确实是批次关键路径的一部分。
- Piece与Region的首片→末片区间分别81.15/88.07ms；Cached没有明显改善这个区间。本次Cached的端到端吞吐优势也混有toREAD95.11/56.95ms差异。
- 单Piece READ6.78/8.74ms不能用来判定链路变慢。Driver区间包含多个命令/调度阶段，当前摘要没有给出native与通知等待的分解。

### 不能得出的结论

- 没有证明SENDRECV本身提高吞吐；也不能用跨轮-1.5%/-2.1%认定回退。
- 没有证明网卡有15条READ WR真正同时在途，或网卡80.8%忙。
- 没有证明内存预算、CRC、磁盘介质、NUMA中的任何一个是唯一瓶颈。
- 没有证明Cached命中的整个准备过程只花0.12ms；该字段没有覆盖全部准备步骤。

## 3. 必须先纠正的计时解释

### 3.1 avgRd / peakRd / busy%是软件READ driver活跃区间

B7 `b7.py:2555` 的 `urma_read_batch_timeline` 从 `urma READ child completed data transfer` 的日志时间减 `read_completion_ns` 反推出起点（2574–2578），再求区间的并集、面积与峰值（2635–2668）。

Rust `read_transfer/child.rs:343` 的 `read_completion_ns` 包住整个 `drive_reads()`；后者先通过Fabric订阅进度，再post，最后等待异步通知（578–601、624–701）。因此这些指标包括：

- 订阅命令等待、post admission/owner queue；
- native post与DMA/provider工作；
- owner轮询、完成路由、watch通知及Tokio再次调度。

**它们是尚未结束drive_reads的Piece数量，不能当作已post且未CQE的硬件WR数量。** `CQEspan` 也取业务完成日志时间，并非直接采集的硬件CQE时间。前面的“peakRd=15说明硬件并发提高”应撤回，保留“软件driver重叠提高”这一较弱结论。

已有日志足够进一步分析：`native_post_call_ns`、`native_read_envelope_ns`、`native_post_to_cqe_sum_ns`、`post_admission_wait_ns`、`post_queue_wait_ns`、`progress_subscribe_ns`、`post_command_ns`、`completion_notification_delay_ns`、`cqe_to_observed_ns`。在本次一片一WR条件下，native envelope能帮助排除订阅/post前队列与CQE后的通知等待；它仍包括provider/DMA/网络和owner轮询延迟，不能称纯线速。

### 3.2 toREAD与READspan不是硬件起止

B7 `b7.py:1590–1629` 用的是 `starting dragonfly urma READ piece attempt`（`resource/piece.rs:562`）日志：它位于下载adapter、lane获取、BufferReady、Source准备和实际post之前。

- toREAD：dfget启动→首个URMA Piece attempt开始，主要是任务与调度准备；不是native注册/实际READ开始。
- 顶部READspan：首个attempt开始→末Piece成功，包括控制、READ、Storage；不是纯READ envelope。
- `rate`：整文件字节数/首Piece完成→末Piece完成（`read_attribution_summary.py:331–333`），分母遗漏首片前工作，不能当作实际端到端或链路吞吐。
- agg为跨样本聚合吞吐，其它多为中位数；不能拿1024/dfget中位数强行核对agg。

### 3.3 cache admission、lease ms和发送计时的盲区

- `server/urma.rs:548–570` 先执行 `storage.read_cache_source()`，之后才开始register/cache admission计时。前面的Piece/Task元数据、当前FD打开和blocking任务交接不在adm内。
- Cached分支的 `source_open_ns/source_copy_ns` 直接返回0（863–879），不代表Cached没有打开文件。它实际每片执行 `open_task_read_source()`（`content_linux.rs:398–405`）。
- `ReadTransferControl::send()`（`read_control.rs:260–267`）只await有界writer channel入队，不等native post/CQE。doneTx接近0不能证明控制发送延迟为0。
- Parent cached `lease ms` 包括释放租约与Done入队，但不等Done真正发送完成（`read_transfer/parent.rs:631–665`）。不是native unreg耗时，也不是控制网络RTT。
- Child DoneWait包括ReadDone入队后的writer、bridge、owner、网络、Parent处理/租约释放、Done回程及通知调度。
- Parent wait_read_done从Offer入队之后计时，包含Offer队列、Child admission/READ/drain及ReadDone回程；Piece路径还在取elapsed前await一次retire_read_source（`read_transfer/parent.rs:537–559`）。同样不能当作纯READ或纯控制延迟。
- `pkRet512MiB` 来自Child destination pool（`read_attribution_summary.py:494–495`），不是Parent Source cache占用。当前96/0/0表示destination命中；不能由此声称Parent只注册512MiB。

## 4. 实际全链路与逐Piece剩余成本

```text
Child：取得全流程Piece许可（CC16）
  → BufferReady入writer队列
  → frame编码 → Duplex → SEND桥 → Fabric → native SEND
Parent：RECV CQE → 有界channel → 重排/Duplex → 帧解码/分发
  → 完成Piece/Task检查 → spawn_blocking打开当前文件、fstat
  → Fabric查Region
      命中：复用物理Segment
      miss：全文件完成检查 → claim合并 → mmap/注册 → Ready
  → acquire lease → expose lease → SegmentOffer入writer队列
  → 相同SEND桥/owner路径
Child：Offer接收
  → Fabric创建Child：destination pool取Buffer + import远端Segment
  → Fabric订阅 → Fabric post READ → 等CQE和watch通知
  → Fabric drain/unimport → Fabric publish本地lease
  → ReadDone → Parent释放本片lease → Done
  → Storage pwrite 与 CRC并行 → 等两者完成 → writeback触发
  → recycle destination → 提交Piece元数据/通知
  → 原任务继续处理进度等工作，最后释放全流程许可
```

关键源码：`resource/piece.rs:570–590`、`read_transfer/child.rs:287–455`、`server/urma.rs:534–599`、`read_transfer/parent.rs:350–456`、`content_linux.rs:596–735`、`resource/task.rs:1513–1517`。

### 缓存真正消掉的内容

相同文件实例、相同固定Region命中时，不重新mmap/注册Parent物理Segment。每Piece完成仅释放业务租约，不撤销物理Segment；实际注销延后到缓存安全退休。并发claim合并防止同范围重复注册，不能把统计reuse等同于严格lookup-hit。

### 缓存没有消掉的内容

- 每片当前文件实例核对与打开，避免GC后重建路径命中旧inode；不应直接改成只按TaskID查缓存。
- 每片完整身份/范围核对、peer预算、lease acquire/expose/release。
- 每片业务控制帧。正常路径每片四帧，两方向各两帧；bridge可把多帧装进一包或分包，不能把帧数当SEND WR数。
- Child每片import/unimport，以及全部READ、CRC、pwrite与完成提交。

## 5. 候选瓶颈逐项审查

### A. 冷Region注册阻塞控制owner：已确认存在，优先验证影响

`runtime.rs:1261–1306`：workers0在owner执行 `file.map_range` 和 `owners.register_cached_source`。映射包含fstat/mmap/Sequential/WillNeed（`read_source_file.rs:71–90`）；native注册为同步调用。Piece旧路径的mmap是在blocking池执行（`content_linux.rs:458–471`），Cached workers0连较大范围的映射也放进owner。

同一owner还负责控制post/poll。`fabric.rs:945–965`最多先处理16条命令，才poll一次；这是条数上限，不是耗时上限。一条慢注册已足以阻塞；多条Region任务可连续占owner。

`submit_urgent()`（624–633）只跳过业务Semaphore，仍进入同一FIFO；它不能抢占已经排队/执行的注册。独立控制Jetty/CQ保证队列资源独立，并未保证CPU执行独立。

因此存在明确机制：某Region冷注册可延迟其它已命中Region的Offer、ReadDone/Done处理和SEND CQE观察。**能证明阻塞关系，不能从摘要给出阻塞总时长。** Cached adm0.12ms的p50不能排除少数慢注册，因为命中多数且计时边界较窄。

最小验证：用现有sourceWorkers=1对照0，让mmap/register离开owner，保持native注册串行，先隔离“释放owner”收益；之后1对2才评估并行注册。`read_source_workers.rs:338/435`已有register_file路径，无需抽公共库或重新建线程架构。仍须遵守现有provider并发/生命周期门禁。

### B. SEND每lane每方向单包在途：已确认串行，是否主瓶颈待定

`sendrecv_control.rs:103–112` 每次读最多4080B，await `fabric.send_control()`成功后才取下一包。该reply在发送CQE时发回（`native_control.rs:286–287`）；TX只有一个Slot，拒绝第二个在途SEND（158–176）。

于是不同Piece控制帧共享“post→本地CQE→owner回复→Tokio唤醒→下一post”链路。TCP基线只向socket写入，由socket缓冲异步发送；两者本地发送流水线不同，不能因换成URMA就默认软件成本下降。

当前还保留frame channel→编码→Duplex→分包→Vec复制→Fabric→TX复制，以及接收侧Vec复制→重排→Duplex→帧解码。它复用了状态机，但不是直接SEND结构化消息。额外数据很小，不能仅凭copy次数就声称有数十毫秒损耗；更值得关注的是其调度交接和单包窗口。

建议：先用小型有界TX窗口（例如4或8个独立Slot）允许连续post，CQE到达才回收对应Slot，保持字节预算和不确定post保留。不要直接改业务协议/框架，也不要靠无限队列掩盖背压。窗口扩大与owner冷注册分开验证，否则无法归因。

### C. 缓存hit仍有多次owner往返：确定，有较小范围的优化入口

Parent hit依次lookup（`fabric.rs:258`）、acquire（295）、expose（322）、release（345），分开提交。Child正常路径至少create、subscribe、post、drain、publish、recycle六类命令。命令本身可能便宜，排队及多次Tokio/owner交接才可能放大。

优先候选：把Child首次创建/订阅/初始post放在同一次owner调度内，把drain+publish合成一个保持原检查的操作。Parent可评估Ready hit的lookup+lease acquire合并；expose必须仍先于凭证可能出线，不能为省命令放松取消/退休顺序。具体收益先看现有post_queue_wait、subscribe、post_command、cqe_to_observed，不把命令数直接换成耗时。

Child import还每片调用 `dfurma_runtime_query_device`→`urma_query_device`（`ffi/shim.c:1208`、251–260）。可以优先评估复用Runtime启动时的能力快照并保留校验；这比引入Child import cache小，但其实际成本尚无独立测量。

### D. Child未缓存远端import：确定，但当前不是首要大改

`NativeChild::create`每片 `import_read_segment`（`read_child_owner.rs:287–293`），`drain_for_lease`每片unimport（657–665）。`ffi/shim.c:1223–1231`导入descriptor的整个Region，mapping为NOMAP，不能推断发生256MiB数据复制或本地mmap。

本次dstAdm0.90ms、lease publish0.30ms是包含队列/交接的阶段，不能全算import/unimport，更不能确认其占主要开销。复用import会改变共享target/remote计数、代次和退休边界，不能仅按TaskID/VA复用。当前优先做能力查询复用与命令合并，import cache作为独立后续候选。

### E. Storage与CC16反压：有数据和源码共同支持，影响范围最大但不等于应重写Storage

`resource/piece.rs:571–590`先await整个download_piece_lease（含Done），之后才调用Storage。`content_linux.rs:624–699`为同一不可变Buffer并行启动CRC和pwrite，join后触发writeback；不是先CRC再pwrite。CRC3.50ms不能直接加在pwrite23.24ms上。

`write_all_vectored_at`最终调用普通pwritev；FD未设O_DIRECT（`dragonfly-client-util/src/fs/fd.rs:100–117`）。这包含用户注册Buffer到内核page cache的数据复制及文件系统处理，可能受内存、NUMA、inode/页锁或脏页节流影响，不能直接称纯磁盘落盘。`writeback=0`也不能证明pwrite内没有等待。

队列pwrQ/crcQ约0.01/0.02ms、pwrWait0，主要已观测时间在执行阶段，不支持“blocking线程池不够”或“pwrite许可不足”。调用数1说明已整片一次写，继续合并pwrite syscall的空间很小。

CC16的任务许可（`resource/task.rs:1513–1517`）包住完整download_from_parent；Storage完成前不能让下一片复用该许可。因此即使网络快，队列后半批READ仍受前半批写入完成时间牵制。批次READenv和pwriteEnv重叠53.56ms不是全程串行，但晚35.55ms的pwrite尾部说明控制优化无法直接消除最后这段工作。

优先不改Storage：对照合理pwrite并发上限（例如4/8/16，固定CC16），核对NUMA/实际affinity/内存落点。历史pwrite4测试受异常注册环境影响，不能据那轮单独否决当前上限调节。若已验证Storage限制关键路径，再单独评估READ供给与Storage完成解耦；需要独立限制已读未写字节，保持取消/Buffer寿命、CRC和Piece提交契约。

本次Cached DoneWait仅0.79ms，而pwrite23.24ms；把Storage提前到Done前可能重叠一部分终结等待，但不是足以解释当前性能的大头。它涉及状态机和失败语义，不列为第一步。

### F. 完成检查/文件打开/范围查找：存在重复工作，当前数据未证明是大头

每片调用 `read_cache_source`读取metadata和新开FD/fstat，adm不包含它（见3.3）。不能贸然用原路径FD缓存，因为unlink/recreate必须得到当前inode；应先拆分已有source_e2e逐片对照，而非删除身份检查。

空lookup miss后才做完整性检查并再次claim（`server/urma.rs:574–596`）；第一次claim之前的多个并发请求可能重复扫描所有Piece记录。single-flight只保证native同范围注册唯一，不合并这段全文件验证。可评估同文件实例的有界验证复用/合并，但不借机修改普通Storage GC、create或写入生命周期。

hit还会创建该文件所有已缓存Region范围Vec并线性找cover（`read_source_cache.rs:210–231`）。固定窗口理论上可以用范围树前驱查询减少临时Vec；本次只有四个Region，不足以把它列为当前吞吐主因。大文件扩展另评估，暂不先做。

### G. 内存预算、READ大小与Slot：当前没有证据支持继续加大默认值

本次每batch32个Piece、32个READ WR、32个post batch，说明32MiB Piece实际上每片一条READ；effMaxRead256MiB是上限，不是每次读取256MiB。提高每Piece WR额度不能让现有的一条WR自动变成更多在途。

measured destination96 hit/0 miss、fallback0，不支持把反复分配/注册destination作为当前主要问题。CC16限制的是全流程，不等于有16个本地Buffer正在DMA。硬件JFS和peer额度还可能按provider裁剪，应核对实际post admission/queue和Blocked通知后再判断credit等待；不从软件peakRd推断其未满或已满。当前先不改默认预算、CC或maxReadSize。

## 6. 为什么缓存收益没有直接出现在总吞吐

- 冷启动：32×32MiB与4×256MiB都覆盖1GiB，不能用注册次数8倍减少推导注册时间8倍减少；大Region还把开销前置到首批Offer之前。
- 正常完成：节省的unregister是真实收益，但与其它Piece READ/写入重叠，不能把32个revoke p50累加当作端到端节省。
- 剩余固定成本：四个控制帧、Child import/unimport及多次owner往返未消失；SENDRECV当前还加入单TX窗口和桥接。
- 完成节奏：pwrite和全流程许可反压可能掩盖前端改善。
- 测试形态：B7为每个warmup/sample生成不同Task tag（`b7.py:5624–5641`），Parent预下载后才启动Child，daemon在run内持续存在；它预热的是文件可用性/目的端池/lane，而不是同一Task的Source。重复同一Task的第二个Child才更接近热Source消费，需防Child命中本地文件而未走网络。

以上只能解释收益可能被抵消/隐藏，不能据此证明具体占比。当前Source成功复用证据证明机制工作，不自动证明吞吐收益或全部安全门禁完成。

## 7. 建议的优先级及最小范围

| 优先级 | 工作 | 依据/预期 | 本轮决定 |
|---|---|---|---|
| P0 | 修正B7指标命名/解释，用已有native字段拆分READ与通知 | 避免将软件活跃当硬件在途；无需先加很多埋点 | 建议先做，尚未改 |
| P1 | Cached+SENDRECV workers0→1，同配置隔离owner冷注册阻塞 | 复用现有实现，先证明控制推进不再被mmap/register阻挡 | 建议首个结构验证 |
| P1 | 有界多TX Slot，取消单包CQE回复后再post下一包的串行限制 | SENDRECV特有结构缺口；保持独立队列/预算/安全退休 | 首个控制代码候选，需独立对照 |
| P2 | 复用设备能力快照；合并Child create/subscribe/首次post、drain/publish | 减少重复native查询和owner交接 | 小步修改、分别测 |
| P2 | 固定CC16比较Storage写并发，并检查NUMA/内存 | 数据表明执行与尾部明显；不改Storage架构 | 与控制实验分开 |
| P3 | Ready lookup+lease合并、验证合并/小型缓存查找优化 | 需保留inode/完成证据/取消顺序；当前主因未证实 | 先观测再决定 |
| 暂缓 | Child import cache、独立READ/Storage流水线、公共库、Storage生命周期改造 | 影响安全/生命周期或改动大，不是解释当前摘要所必需 | 不作为前置 |

上轮100µs相关三文件修改可单独保留评审，但不应包装成这次性能问题的解决方案。不要把所有候选一次合入，无法归因也增加验证负担。

## 8. 当前能完成的证据补齐

不要求重跑一轮大矩阵，先使用当前case已有 `evidence/child.sample-001.log` 的32条data-transfer完成记录，按同Task/Piece关联：

1. driver总时长、native envelope、post admission/queue、subscribe、post_command、CQE→observed。先区分native区间变长还是软件排队变长；重叠字段不相加。
2. 用native envelope及CQE→observed重建主机观测的post/CQE区间，标注日志时间近似与单WR前提；不能标硬件时间或精确网卡利用率。
3. 对照同Piece的Parent缓存准备、Offer/Done及Storage时间。当前Parent FD打开/lease发布缺少独立阶段计时，不能用不同Piece的中位数相减补齐。
4. 同轮TCP/SENDRECV保持缓存策略、workers、CC、CPU/存储一致；分开看冷Task与同Task热复用。

拿到这部分已有日志后才能把P1/P2的先后从结构优先级调整为耗时证据优先级；缺失证据不等于必须恢复或扩大原有Storage改造。
