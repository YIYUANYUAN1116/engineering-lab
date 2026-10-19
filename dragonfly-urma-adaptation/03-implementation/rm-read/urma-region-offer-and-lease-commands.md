# Region Offer v6、Child偏移读取与Fabric租约命令

日期：2026-10-19。分支：`urma-cached-source`。基础代码已提交 `e9bdc2d`、文档 `521fbc7`，均未push；本批后续改动尚未提交。接续[owner缓存核心](./urma-source-cache-implementation.md)。

## 1. 当前完成边界

生产Piece路径的READ wire已从v5升级到v6，旧v5握手/数据帧明确拒绝，Parent与Child需同时重编译升级。Discovery仍为DFUR v4，控制仍使用TCP，没有SEND/RECV改动。

本批使Child能够按完整Region descriptor导入、仅读取其中一个Piece，并新增cached租约的Fabric/Runtime命令及取消guard。**尚未实现cached注册命令、descriptor/token保存及注册结果扇出、Parent缓存Offer发布/完成适配、后台淘汰或cached配置；生产仍逐Piece注册。** 不能据此宣称已经可以运行完整cached下载。

## 2. SegmentOffer v6

| 字段 | 含义 |
|---|---|
| va / length | native Segment的起始VA和完整注册长度；length可能大于Piece |
| source_offset（新增u64） | 当前Piece在Segment内的相对偏移 |
| piece_length（新增u64） | 本次传输实际字节数；Child应分配/读取的范围 |
| piece_offset | Piece在文件中的绝对offset，用于Storage提交，不能当成远端Segment相对offset |
| segment_generation / identity | 继续绑定本次Offer和完整session/transfer/metadata身份 |
| effective_max_read_size | 每个WR上限，继续按两端provider与软件配置协商 |

校验包含：非零长度/generation/READ上限、source_offset与piece_length落在Region中、source_offset不大于文件piece_offset、文件Piece末端及Segment VA末端不溢出、piece_length等于Child请求的accepted length。包括晚到取消Offer，也先验证同样边界。

现有逐Piece Parent发source_offset=0、piece_length=descriptor.length；没有提前让Parent注册更大的范围。v6编码与握手统一使用READ_DFUR_VERSION，native descriptor仍为version1；不把wire版本误当作native descriptor版本。

token仍不进入Debug/log。没有修改访问权限、默认预算、maxReadSize或workers默认值。

## 3. Child数据路径

Child导入完整Region descriptor，ReadChildRequest/ChildSpec携带source_offset。NativeChild检查Piece范围落在descriptor.length内，目标内存预算继续按allocation_bytes/Piece计算。

ChildOwner逐WR提交：

```text
local_offset  = 已提交的Piece字节数
remote_offset = source_offset + 已提交的Piece字节数
length        = 当前WR字节数
```

完成统计、CRC、目标lease及Storage写入仍只处理本Piece。source_offset+piece_length溢出会在准入/构造阶段停止，不能先发WR再补边界检查。Shim已有remote range/READ上限检查继续生效，没有修改C ABI或依靠移动descriptor VA伪装子Segment。

## 4. Fabric租约命令与取消交接

新增AcquireCachedSourceLease、ExposeCachedSourceLease、ReleaseCachedSourceLease，以及Abandoned::CachedSourceLease；lease与物理Source的Abandon事件分开。

- Acquire按已存在的Ready缓存Source分配peer租约；请求piece是绝对文件范围，区别于Offer的source_offset。Runtime取当前PeerTarget代次，缓存验证范围、额度和完整transfer身份。
- ResourceReply在领取前持有guard；领取后立刻构造持guard的ReadCachedSourceLease，中间无await。丢失回复或丢弃对象会将opaque lease交给owner处理，不会注销整个共享Source。
- Expose走生命周期通道，须在发送Offer前完成；Runtime拒绝已停止/代次不匹配/draining peer或shutdown。命令已处理但回复未领取时，guard按已暴露租约保留资源。
- Release是unsafe facade：要求精确传输已经排空，传入完整identity和segment generation。它只结束lease，不能当作整个Segment的硬件撤权。收到owner成功回复才解除guard。
- 若Release已成功但回复丢失，随后旧guard产生的Missing只表示该opaque lease已不存在，不重复释放，不影响新租约。新lease ID不复用旧序号。
- poisoned/shutdown时停止新获取和暴露，仍允许已排空lease释放/abandon；发布后不确定访问仍由缓存退休/失败保留路径约束。

新facade尚未被Parent调用，限定expect(dead_code)明确记录分批接入；它不创建公共库API。下一批把cached注册和Parent生产调用接上后移除相应临时expect。旧逐Piece SourceLease及其撤权路径保留，不能直接把其“完成即注销”用于共享Source。

## 5. 验证

新增7个无硬件回归：Region codec与仅Piece完成、非法Region/Piece/VA/文件边界、远端偏移与本地Piece目标、溢出不post、旧v5握手拒绝、Acquire回复各阶段丢失、Expose取消与Release回复丢失/正常解除guard。Fabric测试使用真实命令队列、ResourceReply/ResourceGuard和缓存注册表，native owner用整数资源替代，没有构建URMA设备。

完整Storage：286 passed、0 failed、1 ignored（provider真机harness）。Client启用URMA及默认offline check无warning；fmt/diff检查通过。未访问真机，没有性能结论。

日志：`/tmp/urma-region-wire-tests.log`、`/tmp/urma-region-lease-tests.log`、`/tmp/urma-region-lease-full.log`、`/tmp/urma-region-lease-client-check.log`、`/tmp/urma-region-lease-default-check.log`。

## 6. 后续接入

1. cached注册命令应由owner接管生产任务；首次请求或其reply丢失不能撤销其它请求共享的注册。补同步/worker注册、同一范围映射、descriptor/token保存和Ready发布顺序。
2. Parent先获取Storage当前文件实例及完成范围，再claim/等待缓存、获取租约、expose后发布正确Region Offer。当前serve_read_transfer仍走独占Piece注册，不能仅改配置绕过。
3. cached完成释放本次租约再ACK；取消/断连清理按租约处理，不能关一个lane就注销其它peer使用的Region。无法确认排空时保留资源，不用EOF代替撤权。
4. 接独立idle/unlink/磁盘压力清理与预算压力淘汰，再启用registration.mode=piece/cached配置。Storage GC不调用Fabric，不等待Segment清理。

## 2026-10-19 后续 P3b 更新

cached 注册生产任务、descriptor/token 保存及 Parent 内部发布/租约完成适配已接通；补 peer generation 快照，防止注册等待后绑定复用的 lane ID。Storage 293 passed/1 ignored，两种 Client 构建通过。生产 cached 配置尚未开放，必须先完成独立回收、shutdown 在停止 worker 前清理和 Storage 文件实例/完成范围关联。详见 [P3b 实施记录](./urma-cached-registration-and-parent.md)；本文件此前“尚未实现”与计数为对应批次的历史记录。
