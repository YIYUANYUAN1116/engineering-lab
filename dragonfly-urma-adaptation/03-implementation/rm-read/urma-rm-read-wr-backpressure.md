# RM READ WR credit 背压与窗口拆分

日期：2026-10-14。用户要求修复 [多节点 Review](./urma-rm-read-multi-peer-review.md) 中共享 credit 耗尽导致 Piece 失败的问题，并重新评估默认 8。代码已于 2026-10-15 提交 `d79c69c`；此前 Storage 观测提交为 `4d77738`，配套文档随本轮提交，未 push。

## 默认配置

```yaml
storage:
  server:
    urma:
      read:
        maxOutstandingPerPeer: 64
        maxOutstandingPerPiece: 8
```

- maxOutstandingPerPeer：一个 ReadPeer/lane 下所有 Piece 共享的在途 READ WR 上限，从默认8改为64。
- maxOutstandingPerPiece：新增的每 Piece driver/ChildOwner 窗口，默认8，独立于共享额度。两项配置均允许1–1024；不要求 per-Piece ≤ per-peer，较小共享额度通过背压处理。
- 全局额度仍等于共享 endpoint 的有效 JFS send_depth，受配置和 provider 限制；实际 per-peer 上限取配置值与全局容量的最小值。设备 JFS 比64小时不会仅因配置64而失败启动；真实无READ能力、无有效JFS及其它无效配置仍拒绝。
- 64为CC16的起始软件配置，不是真机测得的最佳值。默认整Piece READ时每Piece通常只需1个WR；16Piece各4条在途WR也能容纳在64额度内。更多分块或任务叠加仍需等待，不改变网络、CPU或Storage容量。
- download.concurrentPieceCount仍默认8，本轮没有把下载并发改为16。已有显式maxOutstandingPerPeer值保持；省略maxOutstandingPerPiece使用8。

## 修复路径

1. CreditedChild明确返回Blocked，表示没有native post。ChildOwner既不停止Piece，也不将它标为失败；已知本地额度不足时在分配WR context之前返回，避免等待重试耗尽身份空间。
2. ReadOwners记录blocked Child ID，不转移native资源。post_batch返回已提交的前缀数量，可为0；真正native拒绝/不确定和错误CQE仍沿用原失败、路由与保留策略。
3. driver接受0/部分提交，下一轮从owner的accepted_bytes继续分块。0提交不产生自唤醒，只等待现有watch通知，保留绝对deadline；没有sleep轮询或持续submit忙循环。
4. 匹配CQE完成之后才归还WR permit。table向等待额度的Piece发布进度快照；任何peer的CQE都可能释放全局容量，因此也唤醒其它peer的等待者。watch保留更新，完成先于await也不丢通知。
5. retire、peer drain、poison/shutdown移除等待ID并中断已有watch；已退休owner从等待集合删除。partial batch中的已接受WR仍路由、持有资源直到准确退休，取消/超时不构成DMA完成证明。

当前唤醒是通知等待者重新竞争容量，没有宣称严格FIFO或硬件级公平性。全局预算、连接/transfer admission耗尽的策略仍属于各自层级，本轮只修WR额度背压。

## 验证

新增8个Storage回归覆盖：

- 16个Piece共享8个额度：后8个等待，无quarantine；前一组CQE唤醒后继续并完整退休。
- 全局1个额度：peer A完成唤醒peer B。
- partial batch保留已提交前缀，不重复READ偏移；driver支持0/部分回复和先于await的唤醒。
- 0提交无通知时只提交一次，deadline仍终结等待；不产生忙循环。
- retire、peer drain、shutdown中断并移除blocked ID，CQE不复活已退休owner。
- 配置64、实际JFS深度更小的初始化/permit裁剪，credit仅在准确退休后复用。

更新原额度耗尽测试为Blocked，保留native拒绝、不确定和lost-handle fail-closed测试。Config新增窗口独立性与边界校验，默认测试验证Rust/YAML两条路径。

最终结果：Storage完整 **243 passed、1 ignored**，Config URMA **7 passed**，Client fallback/cache **8 passed**；Client启用/禁用URMA的offline check、fmt/diff通过，无warning。ignored为真机harness，未访问provider或验证多节点性能；既有Storage排队观测修改一并通过完整回归。日志：/tmp/urma-credit-storage-full.log、/tmp/urma-credit-config-tests.log、/tmp/urma-credit-client-tests.log、/tmp/urma-credit-client-check.log、/tmp/urma-credit-default-check.log。

## 实验配置提醒

B7当前preset仍会显式覆盖maxOutstandingPerPeer=256和maxReadSize=1MiB，不能把其结果标成新默认64/自动WR大小；B7 case键/overlay尚未加入maxOutstandingPerPiece。工具仓库本轮未修改。准备新性能对照时固定并记录生成配置中的共享额度、每Piece窗口与软件/provider READ上限。

本轮未改DFUR v5、C ABI、线程归属、source撤权、Storage GC、字节预算或注册工作线程默认值。社区PR前仍按用户约定清理实验日志与数据埋点。
