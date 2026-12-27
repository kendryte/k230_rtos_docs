# Memory Layout and Configuration Guide

This document is based on the Kconfig, linker scripts, and board-level implementations in the SDK source code, and explains the memory layout, configuration entry points, and tuning methods for K230/K230D RT-Smart.

## Overall Memory Model

In the current SDK, DDR is mainly divided into two parts:

1. RT-Smart system area (kernel + user space page pool + dynamic heap)
1. MMZ area (media-related large blocks of memory)

The core configuration items are located in Board Configuration's Memory Layout:

- `CONFIG_MEM_RTSMART_BASE`: RT-Smart base address (default `0x0`)
- `CONFIG_RTSMART_OPENSIB_MEMORY_SIZE`: OpenSBI reserved area size (default `0x20000`)
- `CONFIG_MEM_RTSMART_SIZE`: Total RT-Smart memory size
- `CONFIG_MEM_RTSMART_HEAP_SIZE`: RT-Smart heap size
- `CONFIG_MEM_MMZ_BASE`: MMZ base address
- `CONFIG_MEM_MMZ_SIZE`: MMZ size
- `CONFIG_MEM_TOTAL_SIZE`: Total DDR size (configured in static mode)

Source references:

- `boards/Kconfig`
- `boards/Kconfig.memory_static`
- `boards/Kconfig.memory_auto`
- `src/rtsmart/rtsmart/kernel/bsp/maix3/board/board.c`
- `src/rtsmart/rtsmart/kernel/bsp/maix3/board/board.h`
- `src/rtsmart/rtsmart/kernel/bsp/maix3/link.lds.in`

## Two Configuration Modes

## Static Configuration Mode

When `CONFIG_AUTO_DETECT_DDR_SIZE=n`, a fixed set of values in `Kconfig.memory_static` is used:

- `MEM_TOTAL_SIZE`
- `MEM_RTSMART_SIZE`
- `MEM_RTSMART_HEAP_SIZE`
- `MEM_MMZ_BASE`
- `MEM_MMZ_SIZE`

This set of values directly participates in linking and runtime initialization as build configuration.

Suitable scenarios:

- Fixed board DDR (e.g., fixed capacity SiP)
- Need precise control over the size of each region

## Automatic DDR Detection Mode

When `CONFIG_AUTO_DETECT_DDR_SIZE=y`, the tiered configuration in `Kconfig.memory_auto` is used:

- 512M tier: `*_512`
- 1024M tier: `*_1024`
- 2048M tier: `*_2048`

Runtime flow (see `board.c`):

1. Obtain the DDR capacity via `k230_atag_get_ddr_size()`
1. If retrieval fails, fall back to `0x20000000` (512M)
1. Select the RT-Smart size, heap size, MMZ base address, and MMZ size corresponding to the capacity tier

Note: In automatic mode, `board.h` redirects the `CONFIG_MEM_*` macros to the return values of the `get_*()` functions, enabling switching based on the actual DDR size.

## Key Address Calculation Formulas

The following formulas come from `board.c` and `link.lds.in`:

1. System base address

$$
RTT\_SYS\_BASE = MEM\_RTSMART\_BASE + RTSMART\_OPENSIB\_MEMORY\_SIZE
$$

1. Total usable system region (aligned to KB with 1KB reserved)

$$
RTT\_SYS\_SIZE = \left(\left\lfloor\frac{MEM\_RTSMART\_SIZE - RTSMART\_OPENSIB\_MEMORY\_SIZE}{1024}\right\rfloor - 1\right) \times 1024
$$

1. RAM_END (another 4KB reserved at the end)

$$
RAM\_END = RTT\_SYS\_BASE + RTT\_SYS\_SIZE - 4096
$$

1. Heap region

- `RT_HW_HEAP_BEGIN = &__bss_end`
- `RT_HW_HEAP_END = RT_HW_HEAP_BEGIN + CONFIG_MEM_RTSMART_HEAP_SIZE`

1. MMZ region

- `MEM_MMZ_BASE = CONFIG_MEM_MMZ_BASE`
- `MEM_MMZ_SIZE = CONFIG_MEM_MMZ_SIZE - 4096` (see `board.h`)

## Default Tiers (Automatic Mode)

From `boards/Kconfig.memory_auto`:

1. 512M tier

- `MEM_RTSMART_SIZE_512 = 0x10000000` (256MB)
- `MEM_RTSMART_HEAP_SIZE_512 = 0x02000000` (32MB)
- `MEM_MMZ_BASE_512 = 0x10000000`
- `MEM_MMZ_SIZE_512 = 0x10000000` (256MB)

1. 1024M tier

- `MEM_RTSMART_SIZE_1024 = 0x20000000` (512MB)
- `MEM_RTSMART_HEAP_SIZE_1024 = 0x04000000` (64MB)
- `MEM_MMZ_BASE_1024 = 0x20000000`
- `MEM_MMZ_SIZE_1024 = 0x20000000` (512MB)

1. 2048M tier

- `MEM_RTSMART_SIZE_2048 = 0x20000000` (512MB)
- `MEM_RTSMART_HEAP_SIZE_2048 = 0x04000000` (64MB)
- `MEM_MMZ_BASE_2048 = 0x20000000`
- `MEM_MMZ_SIZE_2048 = 0x60000000` (1536MB)

## Typical Configuration Entry Point

Run in the SDK root directory:

```bash
make menuconfig
```

Path:

```text
Board Configuration
  -> Memory Layout
```

You can:

1. Enable/disable `Auto Detect DRAM Size`
1. Configure the parameters for the 512/1024/2048 tiers in automatic mode
1. Directly configure `MEM_TOTAL_SIZE`, `MEM_RTSMART_SIZE`, `MEM_RTSMART_HEAP_SIZE`, `MEM_MMZ_BASE`, `MEM_MMZ_SIZE` in static mode

## Configuration Recommendations and Constraints

It is recommended to follow the following rules:

1. **Total size constraint**

- `MEM_RTSMART_SIZE + MEM_MMZ_SIZE` should not exceed `MEM_TOTAL_SIZE`

1. **Contiguous layout constraint (recommended)**

- It is recommended to set `MEM_MMZ_BASE = MEM_RTSMART_SIZE` (under the default layout where `MEM_RTSMART_BASE=0`)

1. **Heap size constraint**

- `MEM_RTSMART_HEAP_SIZE` must be smaller than the actually available space in the system area (after deducting the kernel image, BSS, and page management overhead)

1. **Media-load-priority scenarios**

- Increase `MEM_MMZ_SIZE`
- At the same time, confirm that the RT-Smart heap still meets application requirements

1. **Application-load-priority scenarios**

- Increase `MEM_RTSMART_HEAP_SIZE`
- Avoid squeezing MMZ, which causes media module allocation failures

## Verification Steps After Changes

1. Rebuild the image:

```bash
time make log
```

1. Check whether the target items take effect in `.config` (e.g., `CONFIG_MEM_RTSMART_SIZE`, `CONFIG_MEM_MMZ_SIZE`)
1. Run typical business scenarios on the board (media, AI, networking) to observe whether out-of-memory or allocation failures occur

## K230D Example (Static Configuration)

In `configs/k230d_rtos_evb_defconfig` the following can be seen:

- `CONFIG_MEM_RTSMART_SIZE=0x4400000`
- `CONFIG_MEM_RTSMART_HEAP_SIZE=0x1000000`
- `CONFIG_MEM_MMZ_BASE=0x4400000`
- `CONFIG_MEM_MMZ_SIZE=0x3C00000`

This is a typical contiguous partitioning scheme of "system area + MMZ area".

## Runtime Memory Diagnostics and Allocator Tuning

The RT-Smart kernel includes a set of memory diagnostic commands targeting the heap and buddy page pool (`free`, `list_heap`, and `list_page` are all enabled by default in `Kconfig.msh`), which can be used to troubleshoot memory usage, fragmentation, and leaks.

### Comparing Heap and Buddy Page Pool: `free` / `list_page`

Execute `free` (bytes) or `free -h` (automatically converted to KiB/MiB/GiB) on the board's serial console to compare each memheap with the buddy page pool (`pages`) side by side:

- `Total` / `Used` / `Free` / `Peak`: total, currently used, currently available, and historical peak (`Used` and `Peak` include allocator header overhead).
- `Largest`: size of the current **largest contiguous free block** (not the sum of all free blocks).
- `Blocks`: number of free blocks; `Use%`: current utilization rate.

Executing `list_page` shows the 4 KiB page pool statistics summarized in decimal (`total`, `used`, `free`, `peak`, `Free blocks`, `Largest`) as well as a free block table distributed by order (`Order`); executing `list_page -a` additionally prints up to 64 free block addresses.

### Fragmentation and Pinned Block Analysis: `list_heap`

`list_heap` reports the bucket distribution of each memheap by **effective block payload capacity** (rather than request size) (from `<= 64` up to `> 131072` B), and computes the fragmentation rate `100 * (free - largest) / free` (`0%` when the heap is full) as well as the number of live block regions sandwiched between free regions (`Pinned regions`):

```shell
list_heap            # View bucket distribution and fragmentation rate
list_heap -p [offset] # View live blocks sandwiched between two free regions (pinned blocks)
list_heap -a [offset] # View all allocated and free blocks in address order
```

- Each detailed query displays at most 16 record lines per heap and prints the totals; offset parameters such as `list_heap -p 16` can be used to page through subsequent entries.
- Each invocation samples independently; if a heap is currently being occupied, `busy` is printed — simply retry.
- Pinned blocks may be normal long-lived objects and need to be judged together with the business lifecycle.

### Real-Time Allocation Tracing (`RT_USING_MEMHEAP_TRACE`)

Enable `RT_USING_MEMHEAP_TRACE` in `make rtsmart-menuconfig → RT-Thread Kernel → Memory Management` (disabled by default; recommended only for debug images), and the kernel records the caller PC, thread name, and allocation tick in each heap block header (which increases block header overhead):

1. After warming up the business load, execute `list_heap -s` to save a baseline snapshot.
1. Run the load to be investigated and wait for worker threads and deferred cleanup to complete.
1. Execute `list_heap -d [offset]` to view blocks newly allocated since the baseline that are still alive (repeated executions do not move the baseline; in-place `realloc` keeps the original allocation marker).
1. Compare the same caller over multiple rounds at the same free-point count to check whether it keeps growing, and use the unstripped `rtthread.elf` to resolve call addresses:

```shell
riscv64-unknown-linux-musl-addr2line -f -e src/rtsmart/rtsmart/kernel/bsp/maix3/rtthread.elf 0xADDRESS
```

> Note: The trace records the **function address that directly calls the low-level allocator**; blocks allocated through `rt_malloc_align`, `rt_strdup`, `rt_object_allocate`, or the C library `malloc`/`calloc`/`realloc` will show that wrapper function, and the source can be distinguished by combining block size, thread name, and `tick`.

### Dedicated Pools for Small Blocks (`RT_USING_MEMHEAP_SMALL_POOLS`)

If small long-lived objects cause fragmentation in the main system heap, you can independently enable `RT_USING_MEMHEAP_SMALL_POOLS` in `make rtsmart-menuconfig → RT-Thread Kernel → Memory Management` (disabled by default):

- `RT_MEMHEAP_POOL64_KB`: size of the dedicated pool reserved from the system heap for requests `<= 64` bytes, default `128` KiB.
- `RT_MEMHEAP_POOL256_KB`: size of the dedicated pool reserved from the system heap for `65..256` byte requests, default `256` KiB.

When a dedicated pool is full, allocations overflow back to the main system heap, while regular allocations larger than 256 bytes do not occupy the dedicated pools; if the remaining system heap capacity is insufficient for both reserved areas, it automatically falls back to the original single heap. The pool sizes can be adjusted according to the `Peak` column in `free`.

### Large Thread Stacks, LWP Thread Count, and Heap Lifetime Constraints

- **Large kernel stacks are allocated from the buddy page pool instead**: when `RT_USING_USERSPACE` is enabled, kernel thread stacks whose size is a power of 2 and `>= 64 KiB` (including the 128 KiB LWP kernel stack) are preferentially allocated via `rt_pages_alloc()` from the buddy page pool (falling back to `RT_KERNEL_MALLOC()` only when the page pool is exhausted), avoiding small heap allocations fragmenting the large stack space. This stack memory is counted in the `pages` row rather than the `heap` row of `free` / `list_page`.
- **LWP thread slot limit raised**: the default value of `LWP_TID_MAX_NR` has been raised from `64` to `128` (`RT-Thread Components → Light-Weight Process (LWP)`), and empty futex objects with no waiters are automatically cleaned up when waking up/timing out/exiting the wait, avoiding leaks or limited thread creation during long-running multi-threaded operation.
- **Kernel/module heap fallback and detach semantics**:
  - When the system heap is insufficient, `rt_malloc` tries other globally registered memheaps in a non-blocking manner; if the only suitable fallback heap is busy, it may return `RT_NULL`.
  - When there are unreleased fallback allocation blocks, `rt_memheap_detach()` returns `-RT_EBUSY`; the caller or unloadable module must keep that heap and its underlying memory valid until the detach succeeds.
  - `rt_memheap_init()` rejects pool sizes that are too small or exceed `UINT32_MAX`; `rt_malloc_align()` rejects `0` or non-power-of-2 alignment values.

## FAQ

### Why does the actual behavior differ from expectations under automatic DDR detection?

First confirm:

1. `CONFIG_AUTO_DETECT_DDR_SIZE=y`
1. Whether the corresponding tier options exist (512/1024/2048)
1. Whether the board can correctly obtain the ATAG DDR size (otherwise, it falls back to the 512M tier)

### The build succeeds after modifying the memory configuration, but it crashes at runtime?

Prioritize troubleshooting:

1. Whether `MEM_RTSMART_HEAP_SIZE` is too large and encroaches on subsequent page space
1. Whether `MEM_MMZ_BASE/MEM_MMZ_SIZE` is out of bounds or overlaps with the system region
1. Whether the board's actual DDR capacity matches the configuration
