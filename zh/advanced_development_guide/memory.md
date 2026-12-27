# 内存布局与配置指南

本文基于 SDK 源码中的 Kconfig、链接脚本和板级实现，说明 K230/K230D RT-Smart 的内存布局方式、配置入口和调优方法。

## 总体内存模型

在当前 SDK 中，DDR 主要划分为两块：

1. RT-Smart 系统区（内核 + 用户空间页池 + 动态堆）
1. MMZ 区（媒体相关的大块内存）

核心配置项位于 Board Configuration 的 Memory Layout：

- `CONFIG_MEM_RTSMART_BASE`：RT-Smart 起始基址（默认 `0x0`）
- `CONFIG_RTSMART_OPENSIB_MEMORY_SIZE`：OpenSBI 保留区大小（默认 `0x20000`）
- `CONFIG_MEM_RTSMART_SIZE`：RT-Smart 总内存大小
- `CONFIG_MEM_RTSMART_HEAP_SIZE`：RT-Smart 堆大小
- `CONFIG_MEM_MMZ_BASE`：MMZ 基址
- `CONFIG_MEM_MMZ_SIZE`：MMZ 大小
- `CONFIG_MEM_TOTAL_SIZE`：DDR 总大小（静态模式下配置）

源码参考：

- `boards/Kconfig`
- `boards/Kconfig.memory_static`
- `boards/Kconfig.memory_auto`
- `src/rtsmart/rtsmart/kernel/bsp/maix3/board/board.c`
- `src/rtsmart/rtsmart/kernel/bsp/maix3/board/board.h`
- `src/rtsmart/rtsmart/kernel/bsp/maix3/link.lds.in`

## 两种配置模式

## 静态配置模式

当 `CONFIG_AUTO_DETECT_DDR_SIZE=n` 时，使用 `Kconfig.memory_static` 中的一组固定值：

- `MEM_TOTAL_SIZE`
- `MEM_RTSMART_SIZE`
- `MEM_RTSMART_HEAP_SIZE`
- `MEM_MMZ_BASE`
- `MEM_MMZ_SIZE`

这组值会直接作为编译配置参与链接和运行时初始化。

适合场景：

- 板卡 DDR 固定（如 SiP 固定容量）
- 需要精确控制每个区域的大小

## 自动 DDR 检测模式

当 `CONFIG_AUTO_DETECT_DDR_SIZE=y` 时，使用 `Kconfig.memory_auto` 中的档位配置：

- 512M 档：`*_512`
- 1024M 档：`*_1024`
- 2048M 档：`*_2048`

运行时流程（见 `board.c`）：

1. 通过 `k230_atag_get_ddr_size()` 获取 DDR 容量
1. 若获取失败，回退到 `0x20000000`（512M）
1. 按容量选择对应档位的 RT-Smart 大小、堆大小、MMZ 基址和 MMZ 大小

说明：自动模式下，`board.h` 会把 `CONFIG_MEM_*` 宏重定向到 `get_*()` 函数返回值，实现按实际 DDR 大小切换。

## 关键地址计算公式

以下公式来自 `board.c` 与 `link.lds.in`：

1. 系统起始地址

$$
RTT\_SYS\_BASE = MEM\_RTSMART\_BASE + RTSMART\_OPENSIB\_MEMORY\_SIZE
$$

1. 系统可用总区（对齐到 KB 并预留 1KB）

$$
RTT\_SYS\_SIZE = \left(\left\lfloor\frac{MEM\_RTSMART\_SIZE - RTSMART\_OPENSIB\_MEMORY\_SIZE}{1024}\right\rfloor - 1\right) \times 1024
$$

1. RAM_END（末尾再保留 4KB）

$$
RAM\_END = RTT\_SYS\_BASE + RTT\_SYS\_SIZE - 4096
$$

1. 堆区

- `RT_HW_HEAP_BEGIN = &__bss_end`
- `RT_HW_HEAP_END = RT_HW_HEAP_BEGIN + CONFIG_MEM_RTSMART_HEAP_SIZE`

1. MMZ 区

- `MEM_MMZ_BASE = CONFIG_MEM_MMZ_BASE`
- `MEM_MMZ_SIZE = CONFIG_MEM_MMZ_SIZE - 4096`（见 `board.h`）

## 默认档位（自动模式）

来自 `boards/Kconfig.memory_auto`：

1. 512M 档

- `MEM_RTSMART_SIZE_512 = 0x10000000`（256MB）
- `MEM_RTSMART_HEAP_SIZE_512 = 0x02000000`（32MB）
- `MEM_MMZ_BASE_512 = 0x10000000`
- `MEM_MMZ_SIZE_512 = 0x10000000`（256MB）

1. 1024M 档

- `MEM_RTSMART_SIZE_1024 = 0x20000000`（512MB）
- `MEM_RTSMART_HEAP_SIZE_1024 = 0x04000000`（64MB）
- `MEM_MMZ_BASE_1024 = 0x20000000`
- `MEM_MMZ_SIZE_1024 = 0x20000000`（512MB）

1. 2048M 档

- `MEM_RTSMART_SIZE_2048 = 0x20000000`（512MB）
- `MEM_RTSMART_HEAP_SIZE_2048 = 0x04000000`（64MB）
- `MEM_MMZ_BASE_2048 = 0x20000000`
- `MEM_MMZ_SIZE_2048 = 0x60000000`（1536MB）

## 典型配置入口

在 SDK 根目录执行：

```bash
make menuconfig
```

路径：

```text
Board Configuration
  -> Memory Layout
```

你可以：

1. 打开/关闭 `Auto Detect DRAM Size`
1. 自动模式下配置 512/1024/2048 各档参数
1. 静态模式下直接配置 `MEM_TOTAL_SIZE`、`MEM_RTSMART_SIZE`、`MEM_RTSMART_HEAP_SIZE`、`MEM_MMZ_BASE`、`MEM_MMZ_SIZE`

## 配置建议与约束

推荐遵循以下规则：

1. **总量约束**

- `MEM_RTSMART_SIZE + MEM_MMZ_SIZE` 不应超过 `MEM_TOTAL_SIZE`

1. **连续布局约束（推荐）**

- 建议令 `MEM_MMZ_BASE = MEM_RTSMART_SIZE`（在 `MEM_RTSMART_BASE=0` 的默认布局下）

1. **堆大小约束**

- `MEM_RTSMART_HEAP_SIZE` 需小于系统区实际可用空间（扣除内核镜像、BSS、页管理开销）

1. **媒体负载优先场景**

- 增大 `MEM_MMZ_SIZE`
- 同时确认 RT-Smart 堆仍满足应用需求

1. **应用负载优先场景**

- 增大 `MEM_RTSMART_HEAP_SIZE`
- 避免挤压 MMZ 导致媒体模块分配失败

## 变更后的验证步骤

1. 重新编译镜像：

```bash
time make log
```

1. 检查 `.config` 中目标项是否生效（例如 `CONFIG_MEM_RTSMART_SIZE`、`CONFIG_MEM_MMZ_SIZE`）
1. 板端执行典型业务场景（媒体、AI、网络）观察是否出现内存不足或分配失败

## K230D 示例（静态配置）

`configs/k230d_rtos_evb_defconfig` 中可见：

- `CONFIG_MEM_RTSMART_SIZE=0x4400000`
- `CONFIG_MEM_RTSMART_HEAP_SIZE=0x1000000`
- `CONFIG_MEM_MMZ_BASE=0x4400000`
- `CONFIG_MEM_MMZ_SIZE=0x3C00000`

这是一种典型“系统区 + MMZ 区”连续切分方案。

## 运行时内存诊断与分配器调优

RT-Smart 内核内置了一组面向堆与伙伴页池的内存诊断命令（`free`、`list_heap`、`list_page` 均在 `Kconfig.msh` 中默认启用），可用于排查内存占用、碎片化与泄漏问题。

### 对比堆与伙伴页池：`free` / `list_page`

在板端串口执行 `free`（字节）或 `free -h`（自动换算为 KiB/MiB/GiB），可同表对比各个 memheap 与伙伴页池（`pages`）：

- `Total` / `Used` / `Free` / `Peak`：总量、当前已用、当前可用与历史峰值（`Used` 和 `Peak` 包含分配器头部开销）。
- `Largest`：当前**最大连续空闲块**大小（而非所有空闲块总和）。
- `Blocks`：空闲块数量；`Use%`：当前使用率。

执行 `list_page` 可查看按十进制汇总的 4 KiB 页池统计（`total`、`used`、`free`、`peak`、`Free blocks`、`Largest`）以及按阶（`Order`）分布的空闲块表；执行 `list_page -a` 还会额外打印最多 64 个空闲块地址。

### 碎片化与钉住块分析：`list_heap`

`list_heap` 按**块有效负载容量**（而非请求大小）统计各 memheap 的分桶分布（`<= 64` 至 `> 131072` B），并计算碎片率 `100 * (free - largest) / free`（堆满时为 `0%`）及被夹在空闲区之间的存活块区域数（`Pinned regions`）：

```shell
list_heap            # 查看分桶分布与碎片率
list_heap -p [offset] # 查看夹在两个空闲区之间的存活块（钉住块）
list_heap -a [offset] # 按地址顺序查看全部已分配与空闲块
```

- 每次明细查询最多显示每个堆的 16 行记录并打印总计；可用 `list_heap -p 16` 等偏移参数翻页查看后续条目。
- 每次调用独立采样；若某个堆正在被占用，会打印 `busy`，重试即可。
- 钉住块可能是正常的长期对象，需要结合业务生命周期判断。

### 实时分配追踪（`RT_USING_MEMHEAP_TRACE`）

在 `make rtsmart-menuconfig → RT-Thread Kernel → Memory Management` 中启用 `RT_USING_MEMHEAP_TRACE`（默认关闭，仅建议用于调试镜像），内核会在每个堆块头部记录调用方 PC、线程名与分配 tick（会增加块头开销）：

1. 预热业务负载后，执行 `list_heap -s` 保存基线快照。
1. 运行待排查负载，等待工作线程与延迟清理完成。
1. 执行 `list_heap -d [offset]` 查看自基线以来新分配且仍存活的块（重复执行不会移动基线；原地 `realloc` 保持原分配标记）。
1. 在相同空闲点多轮对比同一调用方是否持续增长，并使用未裁剪的 `rtthread.elf` 解析调用地址：

```shell
riscv64-unknown-linux-musl-addr2line -f -e src/rtsmart/rtsmart/kernel/bsp/maix3/rtthread.elf 0xADDRESS
```

> 说明：追踪记录的是**直接调用底层分配器的函数地址**；通过 `rt_malloc_align`、`rt_strdup`、`rt_object_allocate` 或 C 库 `malloc`/`calloc`/`realloc` 分配的块会显示该包装函数，可结合块大小、线程名和 `tick` 区分来源。

### 小块专用隔离池（`RT_USING_MEMHEAP_SMALL_POOLS`）

若小块长期对象导致主系统堆产生碎片，可在 `make rtsmart-menuconfig → RT-Thread Kernel → Memory Management` 中独立启用 `RT_USING_MEMHEAP_SMALL_POOLS`（默认关闭）：

- `RT_MEMHEAP_POOL64_KB`：从系统堆预留给 `<= 64` 字节请求的专用池大小，默认 `128` KiB。
- `RT_MEMHEAP_POOL256_KB`：从系统堆预留给 `65..256` 字节请求的专用池大小，默认 `256` KiB。

专用池满时会溢出回主系统堆，而大于 256 字节的常规分配不会占用专用池；若系统堆剩余容量不足以容纳两个预留区，则自动回退到原始单堆。可根据 `free` 中的 `Peak` 列调整池大小。

### 大线程栈、LWP 线程数与堆生命周期约束

- **大内核栈改由伙伴页池分配**：在启用 `RT_USING_USERSPACE` 时，大小为 2 的幂且 `>= 64 KiB` 的内核线程栈（包含 128 KiB LWP 内核栈）优先通过 `rt_pages_alloc()` 从伙伴页池分配（页池耗尽时才回退到 `RT_KERNEL_MALLOC()`），避免小块堆分配切碎大栈空间。这部分栈内存会统计在 `free` / `list_page` 的 `pages` 行而非 `heap` 行中。
- **LWP 线程槽位上限提升**：`LWP_TID_MAX_NR` 默认值已由 `64` 提升至 `128`（`RT-Thread Components → Light-Weight Process (LWP)`），且无等待者的空 futex 对象会在唤醒/超时/退出等待时自动清理，避免长时间多线程运行出现泄漏或线程创建受限。
- **内核/模块堆回退与卸载语义**：
  - 当系统堆不足时，`rt_malloc` 以非阻塞方式尝试其他全局注册的 memheap；若唯一合适的回退堆正忙，可能返回 `RT_NULL`。
  - 存在未释放的回退分配块时，`rt_memheap_detach()` 会返回 `-RT_EBUSY`；调用方或可卸载模块须在 detach 成功前保持该堆及其底层内存有效。
  - `rt_memheap_init()` 会拒绝过小或超过 `UINT32_MAX` 的池大小；`rt_malloc_align()` 会拒绝 `0` 或非 2 的幂对齐值。

## 常见问题

### 自动 DDR 检测下为何实际行为和预期不一致？

先确认：

1. `CONFIG_AUTO_DETECT_DDR_SIZE=y`
1. 对应档位选项是否存在（512/1024/2048）
1. 板端是否能正确拿到 ATAG DDR 大小（否则会回退 512M 档）

### 修改内存配置后，编译通过但运行崩溃？

优先排查：

1. `MEM_RTSMART_HEAP_SIZE` 是否过大，侵占了后续页空间
1. `MEM_MMZ_BASE/MEM_MMZ_SIZE` 是否越界或与系统区重叠
1. 板卡实际 DDR 容量与配置是否一致
