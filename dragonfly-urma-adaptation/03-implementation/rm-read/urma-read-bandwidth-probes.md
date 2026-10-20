# 热 Cached READ 带宽验证：B/C

日期：2026-10-20。状态：入口及离线验证已完成并提交，未真机。代码 `94c4254`，工具 `0c4a7dc`。

## 要回答的问题

排除 Child Storage 反压后，Cached URMA READ 的传输核心能否接近同设备 perftest？先比较三个层次，不修改正式下载的 Storage 完成语义：

| 层次 | 测量内容 | 主要差异 |
|---|---|---|
| A：perftest | READ RM/CTP，32 MiB、单 Jetty、depth16、post-list1、每 WR 完成 | 对照原生工具 |
| B：native READ | 生产 native wrappers；预注册 file-backed Region 和独立目的 Segment，预先 import；持续 post/poll | 不经过 Fabric、逐片控制和 Storage；busy-poll |
| C：Cached Piece | 生产 Fabric、SEND/RECV、每片当前 FD 打开/身份检查、cache hit、租约、Child import/unimport、READ、Done、目的 Buffer 回收 | 不做 Child Storage、计时内 CRC、Task 元数据提交 |

C 的 Piece/digest 元数据来自固定完成文件 fixture；不启动 scheduler、RocksDB 查询或完整 dfdaemon 日志配置。因此它是传输核心基线，并非正式下载仅删除 pwrite 的精确 A/B。B/C 都快，只能将剩余差距定位至更高层集成（包括 Storage），不能认定全部都是 Storage。

## 最小实现范围

- Storage 新增 test-only `read_bandwidth_probe.rs`，两个显式 ignored 双机入口；`mod.rs` 仅注册测试模块。不新增生产配置、公开接口或依赖，不改普通 Task/GC。
- B：全部源 Region 与目的窗口先注册/import；每个匹配 CQE 才计完成，计时截止停止补投并排空。Native context、方向、队列和状态校验保留。
- C：先将整个文件的固定 Region 注册完，每片仍执行 lookup-only cache 命令，miss 或 Source ID 改变直接失败；不在计时内补做注册。保留真实 Parent/Child 状态机和租约释放，不把缓存命中当作完成。
- 两组默认 1 GiB 已填充不可变文件、256 MiB Region、32 MiB Piece、depth16、预热1s、测量10s；C 默认32个 Tokio worker。目的窗口在测量前全部热好。
- 两组在计时前后分别覆盖全部 Piece 并验证 CRC32；计时包含最后在途排空，C 还包含 Done 和 Buffer 回收。仅 Child 在校验及双方 shutdown 成功后输出带宽；错误不输出成功结果。
- 不确定 native 操作沿用生产资源保留语义；失败、超时、EOF 或杀进程不是安全排空证明。

## 执行及产物

工具入口：`/home/yuan/workspace/dev/dragonfly-urma-tools/urma-b7/read_bandwidth_probe.py`。
双端完整命令见同目录 README 的“B/C：热 Cached READ 带宽验证”。先同步两端代码并 `--build-only --execute`，再先 Parent 后 Child；两台节点分别本地运行。默认 CPU192-223，设备 udmac0d1e2/eid0。

脚本默认 dry-run；执行时构建 release Storage lib-test，通过 Cargo JSON 定位实际测试可执行文件，直接运行唯一匹配入口。旧 binary 没入口即使退出0也不认可。独立日志及 `.log.json` 记录参数、git HEAD/dirty、实际 binary SHA256 和结果；不生成正式 B7 下载成功 manifest。重复运行换新日志路径。

`URMA_BW_RESULT` 中 GiBps 与十进制 Gbps 来自完成字节/实际测量时间，不含 setup、预热或校验，不是提交速率。两端均须有 `URMA_BW_PASS ... integrity=all-pieces-before-and-after shutdown=both-sides` 且退出0。

## 判读与边界

- B 明显低于 A：检查 file-backed/页布局、NUMA、shim、post/poll 差异，不能只归因于 wrappers。
- C 明显低于 B：重点检查控制串行、owner 排队及逐片生命周期。
- C 接近 A，正式下载明显较低：继续对照 Storage 和更高层集成；不直接改写生产下载完成路径。
- 同设备/EID/CPU/内存落点、READ 大小、Jetty、深度和 CQ 模式一致；taskset 不保证内存 NUMA 落点。各组独立运行，至少重复三轮。
- B busy-poll 与 C 当前 owner 调度成本不同；热缓存结果不能替代每个新 Task 首次冷注册成本。
- owner 调度小改动独立提交为 `49521cc`；脚本记录 dirty 和 binary 身份，不能据 B/C 结果单独证明该改动的收益。

## 离线验证

Storage `cargo test -p dragonfly-client-storage --features urma --lib --offline -- --test-threads=1`：315 passed，3 ignored（含两个新增真机入口）。新增三项覆盖参数/计时边界、带宽单位和 native CQE 身份检查。工具 `test_b7` + `test_read_bandwidth_probe`：151 passed；含五项 launcher 参数、dry-run、Cargo artifact、成功证据及 build-only 回归。fmt/diff 检查通过。没有真实 provider 带宽结果。
