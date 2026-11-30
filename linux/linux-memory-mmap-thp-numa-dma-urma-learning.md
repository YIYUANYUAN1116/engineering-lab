# Linux 内存管理、mmap、THP、NUMA 与 URMA READ 学习笔记

> 学习主线：虚拟地址 → mmap → Page Cache / Anonymous Memory → THP → NUMA → DMA / 设备地址转换 → URMA 注册与 READ → Dragonfly Piece 下载。
>
> 适用背景：openEuler / ARM64、Dragonfly × 灵衢 UnifiedBus（UB）/ URMA RM READ。
>
> 本文将 Linux 通用原理、Dragonfly 项目设计和测试数据分开描述。URMA/UDMA/UMMU 的硬件实现细节不等同于传统 PCIe RDMA NIC，未经驱动或计数器验证的机制不视为事实。

---

## 目录

1. [整体知识地图](#1-整体知识地图)
2. [虚拟内存、页表与 mmap](#2-虚拟内存页表与-mmap)
3. [Page Cache、Anonymous Memory 与 COW](#3-page-cacheanonymous-memory-与-cow)
4. [4 KiB、2 MiB、THP 与 MADV_COLLAPSE](#4-4-kib2-mibthp-与-madv_collapse)
5. [NUMA：CPU 位置不等于物理页位置](#5-numacpu-位置不等于物理页位置)
6. [DMA、IOMMU 与 URMA 内存注册](#6-dmaiommu-与-urma-内存注册)
7. [Dragonfly RM READ 全链路](#7-dragonfly-rm-read-全链路)
8. [性能实验与带宽公式](#8-性能实验与带宽公式)
9. [可复现实验与排查命令](#9-可复现实验与排查命令)
10. [结论、证据等级与待验证事项](#10-结论证据等级与待验证事项)
11. [参考资料](#11-参考资料)

---

# 1. 整体知识地图

首先明确：**用户态看到的连续内存，并不保证物理内存连续；CPU 访问和设备 DMA 访问也不必使用同一套地址转换机制。**

```text
Dragonfly Parent 文件 / Piece
          │
          ▼
File mmap ──→ 文件关联 VMA ──→ Page Cache 物理页
          │
          ├─（可选）memcpy
          ▼
Anonymous mmap ──→ 匿名 VMA ──→ 独立匿名物理页
          │
          ├─ 4 KiB 基础页 / 2 MiB THP
          ├─ NUMA Node 分配位置
          ▼
URMA Source Segment 注册 / 授权
          │
          │ Child import + post READ WR
          ▼
UDMA / UB 设备传输
          │
          ▼
Child 注册目标 Buffer → READ CQE
          │
          ▼
CRC32 → Storage pwrite → Piece 完成
```

需要分清的四种「粒度」：

| 粒度 | 项目示例 | 负责什么 |
|---|---:|---|
| Linux Base Page | 4 KiB | 基础内存页 |
| THP | 2 MiB | 更大粒度的内存映射 |
| Dragonfly Piece | 32 MiB | 调度、校验和存储单位 |
| 注册 Region | 256 MiB | 一次注册并复用的内存范围 |
| READ WR | 例：32 MiB | 一次设备读取请求的数据长度 |

这些粒度**不是一回事**：一个 Region 可以含 8 个 Piece；一个 Piece 可以涉及 16 个 2 MiB 大页；一个 Piece 也可能按设备限制分为多条 READ WR。

---

# 2. 虚拟内存、页表与 mmap

## 2.1 虚拟地址与物理地址

每个进程拥有独立的虚拟地址空间。两个进程都使用虚拟地址 `0x1000`，它们可以映射到不同的物理页面，也可能通过共享映射有意指向同一物理页。

```text
进程 A 虚拟地址 ──→ A 的页表 ──→ 物理页 X
进程 B 虚拟地址 ──→ B 的页表 ──→ 物理页 Y
```

CPU MMU 根据页表进行地址转换；TLB 缓存转换结果。CPU 访问虚拟地址时，TLB 命中可减少页表遍历。

- **VMA（`vm_area_struct`）**：描述一段虚拟地址区域，包括范围、权限和文件映射属性。
- **页表**：记录虚拟地址与物理页之间的实际映射，或记录尚未驻留等状态。
- **Page Fault**：访问地址需要内核补充映射、分配或加载页等处理时触发；不一定代表磁盘 I/O。

## 2.2 mmap 到底做了什么

```c
void *addr = mmap(
    NULL,
    256UL * 1024 * 1024,
    PROT_READ | PROT_WRITE,
    MAP_PRIVATE | MAP_ANONYMOUS,
    -1,
    0
);
if (addr == MAP_FAILED) {
    perror("mmap");
}
```

参数：

| 参数 | 含义 |
|---|---|
| `addr=NULL` | 由内核选择映射起始虚拟地址 |
| `length` | 映射长度（示例为 256 MiB） |
| `PROT_READ/WRITE` | CPU 映射访问权限 |
| `MAP_PRIVATE` | 私有映射；文件私有映射写入通常采用 COW |
| `MAP_ANONYMOUS` | 不关联文件 |
| `fd=-1` | 匿名映射无文件描述符 |
| `offset=0` | 匿名映射偏移无需使用 |

**调用 `mmap` 成功主要意味着虚拟映射建立，不意味着立刻分配了全部物理页。**

例如 1 GiB 匿名映射首次建立后，`VmSize` 通常明显增加；在尚未触页时，`VmRSS` 不一定增加 1 GiB。写入页面后，才可能按需分配物理页。

## 2.3 Minor 与 Major Page Fault

- **Minor fault**：例如文件页已在 Page Cache 中，但当前进程还没有对应的有效页表映射。
- **Major fault**：处理过程中需要等待从后备存储取得页数据等 I/O。

**文件已经全在 Page Cache ≠ 访问时绝不会出现 Page Fault。**

---

# 3. Page Cache、Anonymous Memory 与 COW

## 3.1 File-backed mmap

```c
int fd = open("input.bin", O_RDONLY);
void *file_addr = mmap(NULL, size, PROT_READ, MAP_SHARED, fd, 0);
```

普通文件的 mmap 可以把进程虚拟地址映射到该文件的 Page Cache 页面。若页已驻留，可以直接复用；若未驻留，后续访问可能触发页加载。

```text
磁盘 input.bin
      │（按需读取）
      ▼
Linux Page Cache（文件数据的物理页）
      ▲
      │ 页表映射，无须在应用层另复制整份
      │
进程 file_addr
```

Page Cache 是内核管理的文件缓存，不是调用该文件的某个进程独有的匿名内存。

## 3.2 Anonymous mmap

```c
void *anon_addr = mmap(
    NULL, size, PROT_READ | PROT_WRITE,
    MAP_PRIVATE | MAP_ANONYMOUS, -1, 0
);
```

匿名映射不关联普通文件。首次写入通常触发物理页分配。**它本身不会把文件数据自动搬到匿名内存中。**

如果要复制文件内容，须显式执行：

```c
memcpy(anon_addr, file_addr, size);
```

此时通常存在两份数据：

```text
Page Cache（原文件数据） ── memcpy ──→ Anonymous Memory（独立副本）
```

在 Dragonfly 的实验性 Anonymous backing 中，对应 Rust 概念代码：

```rust
let mut anon = MmapMut::map_anon(size)?;
anon.copy_from_slice(file_data);
let readonly = anon.make_read_only()?;
```

这里的拷贝阶段可能包含首次触页、物理页分配和内存带宽消耗。**`map_anon` 负责映射，`copy_from_slice` 才是真正搬运数据。**

## 3.3 MAP_SHARED、MAP_PRIVATE、COW

| 映射 | 读取来源 | 写入语义 |
|---|---|---|
| 文件 + `MAP_SHARED` | 文件 Page Cache | 修改共享的文件关联页面，后续依文件系统机制写回 |
| 文件 + `MAP_PRIVATE` | 初始可复用 Page Cache | 写入通常触发 COW，形成私有匿名页，不回写原文件 |
| 匿名 + `MAP_PRIVATE` | 匿名页 | 写入私有内存，`fork` 后还可涉及 COW |

**`MAP_PRIVATE` 不等于 `MAP_ANONYMOUS`。** 文件也能使用私有映射。

---

# 4. 4 KiB、2 MiB、THP 与 MADV_COLLAPSE

## 4.1 页面粒度影响什么

以 32 MiB Piece 为例：

```text
4 KiB Page : 32 MiB / 4 KiB = 8192 页
2 MiB THP  : 32 MiB / 2 MiB =   16 页
```

使用大页不会让 32 MiB 数据变小。收益来自更少的页面映射项、潜在更大的 TLB 覆盖范围，以及某些设备映射实现可能获得更大粒度的地址转换。

在常见 4 KiB 基础页体系中，2 MiB THP 可对应 PMD 级别大页映射；具体页表层级还与 ARM64 内核配置有关。

## 4.2 THP 与 HugeTLB

- **THP（Transparent Huge Pages）**：Linux 自动或应应用建议管理的大页，应用仍可以使用普通 `mmap`。
- **HugeTLB**：通过专用机制管理/预留的大页，不能和 THP 混为一谈。

匿名映射首次写入时，内核可能直接分配 THP；文件映射也可能在受支持的条件下使用大页。

## 4.3 三种 madvise

```c
madvise(addr, len, MADV_HUGEPAGE);    // 建议使用 THP
madvise(addr, len, MADV_NOHUGEPAGE);  // 不希望使用 THP
madvise(addr, len, MADV_COLLAPSE);    // 同步尝试折叠为 THP
```

`MADV_HUGEPAGE` 主要表达偏好，不保证立刻折叠；`MADV_COLLAPSE` 主动同步尝试折叠已有页面，但仍是 best-effort，受内核、文件系统、对齐、页面状态及内存压力限制。

折叠可能需要新大页分配、数据复制和页表更新。**`MADV_COLLAPSE` 不等于零成本，也不保证永远保持 THP。**

对于普通 ext4 文件映射，不能照搬 tmpfs 的 `huge=` 挂载选项来解释 THP 行为；应以实际内核与文件系统支持及 VMA 观测为准。

## 4.4 如何确认实际使用了大页

```bash
grep -A40 -B1 '<目标VMA起始地址>' /proc/$PID/smaps
```

重点关注：

| smaps 字段 | 含义 |
|---|---|
| `AnonHugePages` | 匿名 THP 映射量 |
| `FilePmdMapped` | PMD 级文件大页映射量 |
| `Rss` | 已驻留内存量 |
| `KernelPageSize` / `MMUPageSize` | 内核/MMU 页面大小信息 |
| `THPeligible` | THP 适用资格，不代表大页已成功映射 |

**只看到 `THPeligible: 1` 不足以证明实际使用了 THP。**

---

# 5. NUMA：CPU 位置不等于物理页位置

NUMA（Non-Uniform Memory Access）表示不同 CPU/设备访问不同节点内存的距离、带宽或延迟可能不一样。

```text
NUMA Node 0                     NUMA Node 1
CPU 0 ── 本地 ── DRAM 0        CPU 1 ── 本地 ── DRAM 1
       └──────── 节点互联 ─────────┘
```

默认内存策略通常倾向于在首次实际分配页面的 CPU 所属节点分配（常称 First Touch），但会受到内存策略、cpuset、可用容量等因素影响。

```bash
lscpu -e=CPU,NODE,SOCKET,CORE
numactl --hardware
numastat -p $PID
cat /proc/$PID/numa_maps
```

要特别区分：

- `taskset -c 192-223`：限制 CPU 运行范围。
- `numactl --cpunodebind=N`：限制 CPU 所属 NUMA 节点。
- `numactl --membind=N`：设置内存分配策略。

**CPU 绑核不等于已存在的物理页会自动搬到该 NUMA Node。**

File backing 使用的 Page Cache 页面可能在程序 mmap 之前就已被别的线程或进程分配。单纯给 Parent 进程设置 `--membind`，不保证这些旧缓存页迁移。

对于 URMA READ，至少要考察：

1. Parent 源页面与 Parent 设备的拓扑关系；
2. Child 目标页面与 Child 设备的拓扑关系；
3. CPU Owner/Poll 线程所在节点；
4. THP 状态是否一致。

NUMA 是需要控制的实验变量，**不能直接拿本节 NUMA 原理当作本项目 252→403 Gbps 的已证实根因**。

---

# 6. DMA、IOMMU 与 URMA 内存注册

## 6.1 CPU 与设备访问内存的区别

```text
CPU 访问：
进程 VA → CPU MMU / TLB / 页表 → 物理内存

通用 DMA 场景：
设备 DMA 地址（IOVA） → IOMMU/设备映射机制 → 物理内存
```

DMA（Direct Memory Access）使设备能在适当授权和映射下直接读写内存，无须 CPU 对每个字节执行 `memcpy`。CPU 仍负责提交操作、管理队列和完成通知。

VA、PA、DMA Address / IOVA 是不同的地址概念，不能认为普通进程指针天然就是设备可使用的远端地址。

**灵衢 UB 的 UDMA/UMMU 不应直接等同于传统 PCIe NIC + IOMMU。** 具体地址转换、权限及设备页表粒度须依据部署的 UMDK/UDMA/UMMU 源码和设备证据确认。

## 6.2 为什么要注册内存

Parent 不可能只把本进程 `mmap` 返回的数字地址发给 Child，Child 就能直接读取。首先需要注册并授权设备可访问的内存对象：

```text
Parent mmap backing
    ↓
URMA Register Segment
    ↓
建立设备可访问范围和授权描述
    ↓
Parent 通过控制面提供 Segment Offer
    ↓
Child Import Segment
    ↓
Child Post READ WR
```

注册可能涉及页驻留/固定、设备可访问映射及权限管理；具体 provider 行为需要源码确认。注册后也必须维护 backing 生命周期，不能在远端可能仍在读取时 `munmap` 或回收。

## 6.3 URMA 名词速查

| 名词 | 理解 |
|---|---|
| Segment | 已注册、按权限访问的内存对象 |
| Token | 访问授权机制的一部分 |
| Import | 在 Child 端建立对远端 Segment 的访问引用，不直接复制数据 |
| WR（Work Request） | 一次设备操作请求 |
| READ WR | Child 主动读取 Parent 授权的源数据 |
| JFS / Jetty | 设备队列 / 端点资源 |
| JFC / CQE | 完成队列资源 / 完成事件 |
| Owner / Poll Loop | 应用侧管理提交、查询完成和资源状态 |

---

# 7. Dragonfly RM READ 全链路

以「Parent 已有 1 GiB 文件、Piece=32 MiB、Region=256 MiB」为例。

```text
                  Child                               Parent
                    │                                    │
                    ├──── 请求 Piece ───────────────────→│
                    │                                    │
                    │←── PieceMetadata ──────────────────┤
                    │                                    │
           准备本地 registered buffer                    │
                    │──── BufferReady ──────────────────→│
                    │                                    │
                    │                             mmap 已完成文件范围
                    │                             保留 backing 生命周期
                    │                             注册 READ-only Segment
                    │                                    │
                    │←── SegmentOffer / descriptor ──────┤
                    │                                    │
             import remote Segment                       │
             post READ WR                                │
                    ├ · · · 设备 READ 请求 · · · · · · · →│
                    │←══════ Parent 源内存数据 ══════════┤
                    │                                    │
              poll READ CQE                              │
             核对所有 READ 完成                          │
                    │──── ReadDone ─────────────────────→│
                    │                           完成租约/撤权等协议
                    │←── Done ───────────────────────────┤
                    │                                    │
            CRC32 / pwrite / Piece 完成                   │
```

此图为项目中采用的控制与数据阶段的**概念流程**。不同基线版本（逐 Piece vs cached Region、TCP 控制 vs SEND/RECV 控制）存在协议和生命周期差异，应以正在运行的代码版本为准。

## 7.1 四种粒度不混淆

```text
1 GiB 文件
  ├── Region 0：256 MiB → Piece 0..7
  ├── Region 1：256 MiB → Piece 8..15
  ├── Region 2：256 MiB → Piece 16..23
  └── Region 3：256 MiB → Piece 24..31
```

概念上每个 Region 可以对应一个已注册 Segment；Child READ 时使用 Segment 内偏移获取某个 Piece。单次 WR 长度还受实际 provider 和 `max_read_size` 约束。

## 7.2 资源生命周期比表面上的 READ 更长

```text
Backing mmap
  └── URMA Segment 注册 / 授权
        ├── Transfer lease 1 → READ → CQE → 完成
        ├── Transfer lease 2 → READ → CQE → 完成
        └── 缓存命中后的重复读取
              ↓
        关闭新租约准入
              ↓
        排空在途远端操作
              ↓
        注销并证明授权撤销
              ↓
        释放 backing / 预算
              ↓
        Storage GC 可继续清理
```

**READ CQE 不等于文件已经落盘；本地完成也不自动证明远端授权已经撤销。**

对于 cached Region，完成某个 Piece 只释放本次 transfer lease，不意味着整块 Segment 必须立即注销。项目中的共享注册缓存、撤权证明和 GC 延期均围绕这一边界设计。

---

# 8. 性能实验与带宽公式

## 8.1 已提供的真实测试结果

测试配置：Mode B、fixed、contiguous、depth=16、Piece/READ WR=32 MiB、约 10 秒。下列数据来自本项目交流中用户提供的测试，不是重新运行的结果。

| 指标 | File mmap（4 KiB） | Anonymous（2 MiB THP） |
|---|---:|---:|
| 吞吐 | 232.72 Gbps | 403.28 Gbps |
| 吞吐 | 27.09 GiB/s | 46.95 GiB/s |
| WR 数（10s） | 8685 | 15039 |
| post→CQE mean | 18.44 ms | 10.64 ms |
| post→CQE min | 1.18 ms | 0.69 ms |
| post→CQE max | 19.26 ms | 10.81 ms |
| post_call mean | 0.582 μs | 0.580 μs |
| refill mean | 0.134 μs | 0.130 μs |
| avg_unretired | 15.986 | 15.992 |

预热 Page Cache 后，File 仍测得约 25.19 GiB/s，未达到 Anonymous 46.95 GiB/s。说明**文件是否已驻留在 Page Cache 不能充分解释两者的稳态差异**。

VMA 观测：

- Anonymous 源区域：`AnonHugePages: 262144 kB`（256 MiB VMA 全部使用匿名 THP）。
- File 源区域：`AnonHugePages: 0`、`FilePmdMapped: 0`，未看到 PMD 文件 THP 映射。

后续另一轮测试：File mmap 加 `MADV_COLLAPSE`，带宽由约 **252 Gbps 升至约 403 Gbps**，报告的 File 与 Anonymous 吞吐均为 **46.9478 GiB/s**。

**注意**：252 Gbps 与表中的 232.72 Gbps 来自不同测试批次，不应在同一批次对比表中混为一个精确基线。

## 8.2 为什么延迟和吞吐近似成反比

在稳态、固定平均在途量、每条 WR 字节数恒定且完成后及时补充的条件下，可由 Little's Law 得到：

```text
吞吐 ≈ 平均在途 WR 数 × 每条 WR 字节数 / 平均 WR 在途时间
```

测试中 `avg_unretired ≈ 16`，`WR = 32 MiB`：

```text
Anonymous: 16 × 32 MiB / 0.01064 s ≈ 46.99 GiB/s
File:      16 × 32 MiB / 0.01844 s ≈ 27.11 GiB/s
```

与实际约 46.95 和 27.09 GiB/s 十分接近。

因此这组稳态测试主要差异在 **post 返回 → CQE 被 poll 观察到** 的时间段，而不是 `post_call` 或 `refill` 的 CPU 软件调用时间。

**但 `post_to_cqe` 不是纯 DMA 硬件耗时**：可能包含设备排队、访问远端内存、互联传输、CQE 产生、软件 poll 观察等阶段。

## 8.3 这是否已经证明 IOMMU 翻译次数相差 512 倍？

没有。

```text
32 MiB / 4 KiB = 8192 个基础页
32 MiB / 2 MiB = 16 个大页
```

这证明的是**页面数量比为 512**，而不是设备实际 IOTLB Miss 数量或 UMMU 翻译次数比为 512。

File + `MADV_COLLAPSE` 达到 Anonymous 水平，强烈支持**页粒度/内存映射形态是关键原因方向**；但具体是设备页表粒度、设备缓存、物理布局、NUMA 变化或它们的组合，还需要受控实验和 provider 源码分析。

## 8.4 为什么 Native READ 403 Gbps ≠ Dragonfly E2E 403 Gbps

原生测试通常把准备与注册开销排除在计时区间之外，而完整下载还包含：

```text
请求/调度
 + backing 准备 / THP collapse
 + Segment 注册/复用
 + 控制协议往返
 + READ 设备数据路径
 + CRC32
 + pwrite / Storage 更新
 + 生命周期处理
```

这些阶段可能并发重叠，不能简单把平均耗时全部相加。

此前 256 MiB Anonymous backing 的准备日志约 33.5 ms，包括触页、内存分配、复制等，不是纯 memcpy 的独立计时。File + THP 方案是否优于 Anonymous，最终还须比较 `MADV_COLLAPSE` 的成本、命中率和完整 E2E 下载表现。

---

# 9. 可复现实验与排查命令

## 9.1 观察 mmap 建立后是否立即有 RSS

```c
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <sys/mman.h>
#include <unistd.h>

int main(void) {
    const size_t len = 64UL * 1024 * 1024;
    const long page = sysconf(_SC_PAGESIZE);
    char *p = mmap(NULL, len, PROT_READ | PROT_WRITE,
                   MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (p == MAP_FAILED) { perror("mmap"); return 1; }

    printf("PID=%d ADDR=%p LEN=%zu PAGE=%ld\n", getpid(), p, len, page);
    puts("After mmap: press Enter...");
    getchar();

    for (size_t i = 0; i < len; i += (size_t)page)
        p[i] = 1;

    puts("After touching pages: press Enter...");
    getchar();
    munmap(p, len);
    return 0;
}
```

```bash
gcc -O0 mmap_demo.c -o mmap_demo
./mmap_demo
# 另一个终端：
grep -E 'VmSize|VmRSS' /proc/<PID>/status
cat /proc/<PID>/smaps
```

预期：第一次暂停时增加虚拟映射，但未必有约 64 MiB RSS；逐页写入后，RSS 通常增加。实际结果可能受 THP、内核统计和进程其他映射影响。

## 9.2 检查文件 Page Cache 驻留

```bash
dd if=/dev/urandom of=/tmp/pagecache-demo.bin bs=1M count=256 status=progress
fincore /tmp/pagecache-demo.bin
cat /tmp/pagecache-demo.bin > /dev/null
fincore /tmp/pagecache-demo.bin
```

此测试可能受到文件创建时 Page Cache 已被填充的影响，因此不能假设第一次 `fincore` 一定为 0。**也不要在共享的性能环境中随意全局 drop_caches。**

## 9.3 THP 观测

```bash
cat /sys/kernel/mm/transparent_hugepage/enabled
cat /sys/kernel/mm/transparent_hugepage/shmem_enabled
grep -E 'CONFIG_TRANSPARENT_HUGEPAGE|CONFIG_READ_ONLY_THP_FOR_FS' /boot/config-$(uname -r)

# 在目标进程的 /proc/$PID/smaps 中定位源 VMA 后检查：
grep -E 'Size:|Rss:|AnonHugePages:|FilePmdMapped:|THPeligible:|VmFlags:' /proc/$PID/smaps
```

聚合 grep 只能初筛，**应按 VMA 起始/终止地址定位指定映射**；进程级汇总不能替代 Region 级观测。

进行 `MADV_COLLAPSE` 测试前确认内核支持、目标地址/长度符合对齐要求、文件范围稳定，并检查系统调用返回值及目标 VMA 折叠结果。

## 9.4 NUMA 与设备拓扑

```bash
lscpu -e=CPU,NODE,SOCKET,CORE
numactl --hardware
numastat -p <PID>
cat /proc/<PID>/numa_maps

# 若已确认 URMA 设备关联某个 PCI BDF，再查询：
cat /sys/bus/pci/devices/<BDF>/numa_node
```

`udmac0d1e2` 是本项目的设备名称，不能未经确认就假设它对应某个标准 PCI BDF。

**实验控制建议：**同一设备、相同 CPU / memory 绑定位、相同 32 MiB WR、depth=16、源文件和预热状态；分别记录 Page Cache NUMA 分布、匿名页 NUMA 分布、FilePmdMapped、post→CQE、吞吐和完整性。

---

# 10. 结论、证据等级与待验证事项

| 结论 | 证据等级 |
|---|---|
| `mmap` 创建虚拟映射，不保证立即分配完整物理内存 | Linux 通用机制，官方文档 |
| File mmap 通过文件 Page Cache 提供数据；Anonymous mmap 经显式复制形成独立匿名页 | Linux 通用机制；与项目设计一致 |
| 该实验中的 File 源 VMA 未使用 PMD 文件 THP，Anonymous 源 VMA 使用 2 MiB THP | 用户提供的 `smaps` 实验观测 |
| 原始 File / Anonymous 稳态 READ 分别约 232.72 / 403.28 Gbps | 用户提供的实验数据 |
| File `MADV_COLLAPSE` 后约 403 Gbps，与 Anonymous 基本一致 | 用户提供的后续实验 |
| File 小页导致的性能差异与页面粒度/映射形态高度相关 | 基于受控实验的强支持结论 |
| UDMA/UMMU 的实际翻译次数从 8192 降为 16，且独立解释全部吞吐差异 | **尚待源码与设备指标确认，不能当作已证实事实** |
| File + THP 可改善 Dragonfly 完整 E2E 吞吐 | **尚待包括 collapse、注册、控制和 Storage 的端到端验证** |

后续最有价值的三项实验：

1. **Anonymous 4 KiB 对照**：在匿名页首次触页前使用 `MADV_NOHUGEPAGE`，确认无 THP，再以相同配置测稳态 READ，以隔离页粒度效应。
2. **File + COLLAPSE 成本**：测量每 256 MiB 的折叠耗时、`FilePmdMapped`、NUMA 页面分布及失败率；注意折叠前后若已注册内存，需先确认目标 provider 对页面迁移/重映射的契约，优先在注册前折叠。
3. **完整 Dragonfly E2E**：比较 File 4 KiB、Anonymous THP、File + COLLAPSE 的首次 Piece、缓存命中、注册/折叠时间、post→CQE、CRC/pwrite、总吞吐与 RSS/内存预算；确认数据完整性和撤权安全。

---

# 11. 参考资料

## Linux 官方资料

- [mmap(2) — Linux manual](https://man7.org/linux/man-pages/man2/mmap.2.html)
- [madvise(2) — MADV_HUGEPAGE / MADV_COLLAPSE](https://man7.org/linux/man-pages/man2/madvise.2.html)
- [Linux Kernel — Page Tables](https://docs.kernel.org/mm/page_tables.html)
- [Linux Kernel — Transparent Hugepage Support](https://docs.kernel.org/admin-guide/mm/transhuge.html)
- [Linux Kernel — NUMA Memory Policy](https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html)
- [Linux Kernel — Dynamic DMA Mapping Guide](https://docs.kernel.org/core-api/dma-api-howto.html)
- [Linux Kernel — pin_user_pages() and related calls](https://docs.kernel.org/core-api/pin_user_pages.html)
- [proc_pid_smaps(5)](https://man7.org/linux/man-pages/man5/proc_pid_smaps.5.html)
- [proc_pid_numa_maps(5)](https://man7.org/linux/man-pages/man5/proc_pid_numa_maps.5.html)

## 本仓库关联研究

- [Dragonfly URMA Piece Region 原型](../dragonfly-urma-adaptation/03-implementation/rm-read/urma-read-piece-region.md)
- [Dragonfly URMA RM READ 设计与路线](../dragonfly-urma-adaptation/02-architecture/dragonfly-urma-rm-read-design-and-roadmap.md)
- [Dragonfly 数据路径](../dragonfly/05-data-path.md)
- [PMEM、NVDIMM 与 DAX 学习笔记](./pmem-nvdimm-virtio-pmem-dax-learning.md)

> 资料说明：本笔记以项目对话中已经提供的实验指标为依据，没有重新执行 B7 真机基准，也没有对当前部署的 UDMA/UMMU 设备映射进行新的源码核实。Linux 通用机制不自动构成某个 URMA Provider 硬件内部机制的证明。
