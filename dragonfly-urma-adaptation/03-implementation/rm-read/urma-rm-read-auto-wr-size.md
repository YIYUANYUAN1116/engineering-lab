# RM READ 默认按 Piece 长度提交，受 provider 上限分块

日期：2026-10-14。用户希望 maxReadSize 默认跟随 Piece，超过 provider 限制才拆分。实现代码已提交 `aedd863`，配套文档随本轮提交，未 push。

## 行为

默认省略 maxReadSize 即不另设低于 wire 表示范围的软件上限。每条 READ 长度为：

```text
min(Piece 剩余长度,
    Child 软件配置上限, Child provider READ 上限,
    Parent 软件配置上限, Parent provider READ 上限)
```

- 两端 provider 都支持 64 MiB：16/32/64 MiB Piece 各一条 READ；显式 128 MiB Piece 拆两条；尾片按实际剩余长度。
- 任一端 provider 限制为 16 MiB：64 MiB Piece 拆四条。
- 显式 maxReadSize: 8MiB 仍是软件上限；即使 provider 支持 64 MiB，32 MiB Piece 仍拆四条。
- 旧版本 peer 若广告 1 MiB 或配置保留 1 MiB，本轮继续取较小值，按 1 MiB 拆分。

目的地注册和预算仍按完整 Piece；READ WR 大小不改变 buffer 生命周期、Storage 消费、CRC 或预算。自动 Piece 仍最大 64 MiB，显式指定的较大 Piece 继续有效。

## 实现与边界

- 配置 default_urma_read_max_read_size 从 1 MiB 改为 u32::MAX 字节（4294967295 B），即现有 wire/native WR length 表示范围的上限。这是合法非零容量，不是新增的 wire 自动模式；0 仍非法，大于 u32::MAX 的配置在配置校验即拒绝，避免转换截断。
- Native Runtime 在启动时查询的 max_read_size 经 startup probe 复制到 Fabric facade；只跨线程传递 u32，不共享 native handle。
- Client/Parent/harness 的 ReadCapability 在握手前调用 with_provider_limit，广告软件与本地 provider 的较小上限。双方取最小值后写入 Offer，由现有 notification driver 使用。
- ChildTransfer 的本地 Offer 校验上限也使用 provider 限制后的 capability，避免 driver 依据配置发大 WR、native import 内部却限制更小的缺口。
- 保留原生 import/post 的 hardware/range 检查。maxReadSize 与普通 maxMessageSize 不混用。
- DFUR v5 编码不变，无新增 ABI、线程模型或动态配置模式。既有显式 maxReadSize 保持优先级；希望采用新默认值的配置应省略该字段。

## 验证

- Config URMA tests：6 passed。Default/YAML 缺省使用 wire 上限，显式 16 MiB 保留；0 和 4 GiB 配置被拒绝。
- Storage URMA 相关 tests：124 passed、1 ignored。新增协商到实际 driver 的离线用例覆盖 16/32/64/128 MiB、不同方向 provider 限制、17 MiB 尾余量、显式 8/1 MiB 上限，验证实际 WR 序列、总长度与 CQE 进度。
- Client fallback/cache tests：8 passed。Client URMA offline check 无 warning，fmt/diff 通过。
- 未运行 ignored 真机 harness，未验证大 WR 的真实 provider 性能；只声明离线分块与协商正确性。未改 native shim，无需重复 C shim 回归。

日志：/tmp/urma-auto-read-config.log、/tmp/urma-auto-read-tests.log、/tmp/urma-auto-read-client-tests.log、/tmp/urma-auto-read-client-check.log。
