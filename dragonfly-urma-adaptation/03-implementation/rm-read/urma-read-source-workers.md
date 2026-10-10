# RM READ source 工作线程池原型

更新：2026-10-10。分支：`urma-read-source-workers`，基于 `90660ca`；实现提交 `4b9ad80`。该分支从单 Piece 基线独立实现并发注册，Region 分支保留作实验参考。

## 目标与改动范围

把 Parent source 注册、descriptor 导出、unregister 和撤权后的 backing release 移出 Fabric owner，避免慢 native 调用阻塞 READ post、CQE poll 和控制命令。Piece 保持独立 Segment/token/backing，继续使用 DFUR READ v5 与原有完成协议。

改动集中于 `urma/fabric`、`runtime`、`read_owners`、source adapter、C shim 和 READ 配置。Storage GC、task 删除、内容映射及调度器接口沿用基线；本次不引入跨传输注册缓存、GC 回调或 Region 授权。

## 配置与部署前提

```yaml
storage:
  server:
    urma:
      read:
        providerRevocationValidated: true
        sourceWorkers: 2
```

- `sourceWorkers` 默认 0，完全走原有 owner 内同步注册/清理；范围 0–16。
- 1 表示把慢 source 调用移出 owner；2/4 可用于并发对照。尚无测得的最佳值。
- 注册与清理可同时作用于不同 source；同一个 source 只允许一个在途操作。
- 开启前须确认目标 provider 允许同 context/token 上不同 Segment 的并发操作，包括与 owner 上的 Child 注册/import 等操作并发。`providerRevocationValidated` 仍仅代表原有撤权门禁，不能代替线程安全验证。
- UMDK core 的 context/token 引用计数为原子，所读 UDMA 路径按 Segment 创建对象；这支持候选实现，不证明部署驱动/ummu 的线程安全或吞吐扩展。

## 所有权

```text
Fabric owner：peer/代次、source 预算、退休/隔离状态、READ post/poll
       | 任务：backing + token + owner identity / 清理 permit 与 proof
       v
source worker：所属 source 的 native handle、backing、清理进度
       | 完成：descriptor、耗时、错误或 identity-bound retirement proof
       v
Fabric owner：接收结果、发布或隔离、归还预算、通知调用方
```

`NativeRuntime`、Jetty、CQ 和 `ReadSource` 仍为 `!Send/!Sync`。跨线程的 `SourceContext` 只提供 source 注册能力：owner 在启动 worker 前初始化共享 token，并为每个 worker 获取 context 存活引用。每个 worker 内创建 native source，并在该 worker 上执行后续清理。owner registry 保留 worker 索引与身份，不持有该 source 的 native handle。

C shim 的 `segment_count`、`read_token_id_refs` 和新增 `source_worker_refs` 使用原子操作。context close 在 worker 引用存在时返回 busy；token 初始化/最终释放仍由 owner 负责。慢注册和撤权不持有全局锁。

## 准入、取消与失败

1. owner 在派发前预留 source/total/per-peer 字节与条目预算；排队及执行中的任务也计入预算。线程数有上限，任务通道的在途数量由预算和每 source 一个在途操作限制。
2. 完成结果按 registry/sequence/peer generation 匹配。peer 退休、Fabric 出错或 shutdown 后，晚到成功注册只能进入退休状态，不能重新发布 offer。
3. 原生调用前拒绝或已证明没有资源的拒绝可归还 reservation；注册结果不确定保留 native source、backing 与预算。
4. 调用方丢弃回复不能撤销 native 调用。若成功结果未交给调用方，offer 没有被发布，owner 将该 source 退休并异步执行撤权清理；清理失败仍保留资源。若回复已交付，沿用原有 published source 的完成/异常门禁。
5. 清理在所属 worker 上执行，保留 unregister 与独立撤权 proof 两个阶段。owner 只有收到匹配的 retirement proof 才移除预算记录。
6. worker 意外退出时，等待结果转为 lost，预算隔离保留；该 worker 不再接新任务。不会把线程退出当作撤权证明。

本方案沿用基线对不可变 backing、失败 lane 清理和 provider 撤权的要求。并发不证明 Parent 本地 target 退休能阻止 Child 已持有 capability 的访问，这项证据仍须独立验证。

## shutdown

先停止新准入并退休 registry，继续处理在途 worker 结果，同时轮询 CQE；之后停止 worker 并确认线程结束，再尝试 native runtime shutdown。source 阶段最多等待约 5 秒，未结束时报告失败并保留整个 Runtime，不无限阻塞 join。

已经发布、未证明 drain/revoke 的 source，以及不确定注册，不在 shutdown 中自动释放。既有 listener 强制 abort 连接的退出方式仍可能使这些资源保留至进程退出；这不是完整故障/shutdown 门禁已经通过的声明。

## 观测

每次 worker 操作产生一条 debug 事件：`source_worker_index`、`source_worker_operation`（register/unregister/release）、`source_worker_queue_ns`、`source_worker_execution_ns`。原有注册子阶段、Parent source E2E、Child post/query/CQE 与 Storage 字段继续使用；不增加逐 WR 日志。外部工具汇总尚未更新。

## 验证与下一步

离线验证使用同一个工作线程执行循环注入阻塞/失败：不同 worker 的注册重叠、回复丢弃、同 source 重复清理、清理失败/无 proof 的保留、注册不确定/已知拒绝、worker 退出、阻塞任务遇到 stop；registry 验证预算准入、peer drain 与 shutdown 期间晚到结果不能重新发布。

本次离线结果：Storage 全库 **334 passed、0 failed、1 ignored**（真机测试）；配置解析/范围测试 **1 passed**；Client 启用/禁用 URMA 的编译、格式与 diff 检查均通过。使用本地 UMDK core include 和 build-perftest 库编译；没有接入硬件。临时输出：`/tmp/source-workers-storage-tests.log`、`/tmp/source-workers-config-tests.log`、`/tmp/source-workers-client-check.log`、`/tmp/source-workers-default-check.log`。

真机先运行 `read_register_probe --file <file> --remap --threads 1,2,4,8`，记录目标栈及注册 API 重叠/吞吐。该探针没有远端 READ，不能证明完整生命周期。随后产品对照 `sourceWorkers=0/1/2/4`：同文件、Piece/CC、预算、拓扑、绑核和预热；同时报告 source queue/register/unregister、owner post/CQE 观测、首片延迟、完整下载、CRC/fallback 和 retained owners。覆盖 source 注册与已有 READ 并行、取消、断连、worker 失败和 shutdown。

没有真机并发、撤权或性能数据；并发数不会自动换成同比例吞吐收益。注册驱动即使内部串行，offload 是否改善 owner 响应也需通过上述对照衡量。
