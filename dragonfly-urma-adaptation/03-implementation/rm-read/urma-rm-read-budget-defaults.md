# RM READ 默认预算调整

日期：2026-10-14。用户场景为 8 台机器组成超节点、每台至少 128 GiB 内存，承载 Nydus 镜像和 AI 模型文件。按每任务 16 个 Piece 并发、自动 Piece 最大 64 MiB 估算。用户要求将上一版建议再翻倍并修改代码默认预算。预算代码已提交 `f4453bf`，配套文档随本轮提交，未 push。

## 新默认值

位置：dragonfly-client-config/src/dfdaemon.rs 的六个 default_urma_read_*_bytes 函数。Rust Default 和 YAML 缺省配置共用这些函数。

| 参数 | 修改前代码默认 | 新默认 |
|---|---:|---:|
| totalBytes | 16 MiB | 32 GiB |
| sourceBytes | 8 MiB | 16 GiB |
| destinationBytes | 8 MiB | 16 GiB |
| perPeerSourceBytes | 4 MiB | 8 GiB |
| perPeerDestinationBytes | 4 MiB | 8 GiB |
| quarantineBytes | 2 MiB | 1 GiB |

之前讨论的 16/8/8/4/4 GiB、512 MiB 是建议，没有落入代码；本轮对该建议翻倍，不是对旧 MiB 默认值做简单乘二。

```yaml
storage:
  server:
    urma:
      read:
        totalBytes: 32GiB
        sourceBytes: 16GiB
        destinationBytes: 16GiB
        perPeerSourceBytes: 8GiB
        perPeerDestinationBytes: 8GiB
        quarantineBytes: 1GiB
```

此片段只展示预算；现有 enable、设备和 providerRevocationValidated 门禁仍需按部署配置。显式配置预算继续优先于默认值。

## 估算与范围

- 每任务 16 × 64 MiB = 1 GiB。7 个远端各同时下载两个任务的最大 Piece 数据约 14 GiB，source 16 GiB 留 2 GiB 余量。
- source/destination 各可容纳最多 256 个 64 MiB owner 的数据；每 lane 的 8 GiB 容量相当于 128 个最大 Piece。这里是字节容量，不改变控制面的默认 64 transfer、WR 并发或 Storage 限制，也不保证这些 owner 都同时执行 READ。
- destination 包含未完成 READ、等待/执行 Storage 消费、失败保留的 buffer 和空闲 registered pool。缓存仍按精确长度匹配，预算扩大会减少淘汰，但不改变匹配或淘汰策略。
- per-peer 实际按 ReadPeer/lane 计账，多连接由全局预算约束。source/destination 不互借分区。
- quarantine 是包含在预算中的失败保留触发阈值，不是额外申请的 1 GiB；到达阈值会拒绝新准入，已接纳工作继续可能转为 quarantine，不能为满足阈值提前释放不确定资源。
- 预算为每进程按需使用的注册数据上限，不在启动时预分配 32 GiB，也不等于进程 RSS 上限或硬件性能保证。128 GiB 机器上该上限相当于 25% 的物理内存。

**本轮只改预算。** download.concurrentPieceCount 的代码默认仍是 8；16 是此轮容量估算前提。sourceWorkers、maxReadSize、maxOutstandingPerPeer、maxConcurrentStorageWrites、provider 门禁、线程与协议没有修改。配置入口中原有“64 KiB registered slot”注释修正为实际的 64 KiB 会计粒度。

## 验证

- 现有 urma_config_tests：5 passed；扩展原 default 测试同时验证 Rust Default/YAML 空配置的六项预算、校验通过，以及默认 provider 门禁和 worker 设置。
- Storage runtime 配置/endpoint/peer ID 测试：5 passed，覆盖默认预算转换。
- Client 启用 URMA 的 offline cargo check 通过，无 warning；fmt/diff 通过。
- 未运行真机、性能或满预算分配测试；本轮不改生命周期，无需重复完整 Storage 或 C shim 回归。

日志：/tmp/urma-budget-config-tests.log、/tmp/urma-budget-runtime-tests.log、/tmp/urma-budget-client-check.log。
