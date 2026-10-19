# 2026-10-19 RM READ source workers 补测环境（信息待补齐）

状态：用户报告对应的部分环境记录，不是完整可复现快照。登记日期2026-10-19；实际执行时间待manifest/日志确认。适用run仅为下列四轮，不与10月16日旧二进制或注册慢态共用环境标识。

- `read-auto-piece32-cc16-005`
- `read-workers1-piece32-cc16-005`
- `read-workers2-piece32-cc16-005`
- `read-workers4-piece32-cc16-005`

## 已知条件及证据强度

| 项目 | 已知信息 | 限制 |
|---|---|---|
| 拓扑 | B7 dual，1 Parent / 1 Child，RM READ；此前用户明确190服务器为Parent | 本轮两端IP、hostname、角色映射尚未取得manifest，不沿用会话中变化过的inventory地址 |
| 代码 | 目标路线 `urma-rm-read-only-cleanup`；此前已修正旧binary/checkout不一致问题 | 本轮实际Git SHA、运行binary hash、dirty状态待补，不能把本地d79c69c直接当作远端版本证明 |
| 工具 | B7 + read_attribution_summary，四个case使用sourceWorkers=0/1/2/4 | 工具提交与实际生成配置待补；worker数由case意图推断，本轮各进程线程/配置未单独归档 |
| 设备/TP | 此前使用udmac0d1e2、eid0、CTP；本轮effective READ上限均256MiB | 前者需本轮配置再确认；内核、UBSE、liburma、provider/驱动版本及加载路径缺失 |
| 负载 | 按case为1GiB文件、32MiB Piece、CC16；每轮1次warmup与3次measured，对应32+96 Piece | 原文件hash和独立最终内容校验报告未提供 |
| CPU/NUMA | 前文约定两端192–223绑核 | 本轮cpuPlacement与线程实际允许CPU待manifest核对；未证明NUMA内存绑定 |
| 存储 | 按case未启用tmpfs，目标为filesystem路径；此前Parent的/home为ext系列文件系统 | 当前挂载、具体存储设备、Parent/Child页分布、文件驻留和预热状态缺失 |
| 容量配置 | 当前B7目标为total32GiB、source/destination各16GiB、peer各8GiB、共享WR64、Piece窗口8、pwrite1024 | 本轮完整生成配置未提供；汇总pwrCap为“-”，不能据此反推没有限制 |
| 环境变化 | 用户曾报告Parent上virtagent/RMRS与UBSE不匹配并已卸载；后来探针恢复到较低注册耗时 | 卸载时间、已借用内存是否归还、服务重启与本轮的时间关系尚未确认；不能断言卸载就是性能恢复原因 |

## 环境一致性边界

这组source pin约1.02–1.20ms，与此前持续7–11ms的慢态明显不同。无论原因是否为共享环境、动态库、内存状态或代码构建变化，都不应与旧慢态做严格性能A/B。

在本轮四个run内可记录一致的指标趋势，但缺少版本/环境证据且只有3个measured batch，不作为受控因果证明或生产默认参数依据。raw summary保留在[结果目录](../records/2026-10-19-source-workers/)，结果分析见[RM READ模式页](../rm-read.md)。

后续补齐：四份manifest及生成配置、两端运行binary和库hash、内核/驱动版本、CPU/NUMA与文件系统快照、独立内容校验、retained/quarantine和shutdown结果。只补缺失项/勘误，不把未来环境覆盖到本记录。
