# K230 OTA v2 使用指南

本文档介绍 K230 平台上 **OTA v2（Over-The-Air）** 固件升级系统的整体架构、多介质分区布局、掉电安全元数据、自动回滚状态机、`.kota` v2 签名升级包格式、安全模型、内核驱动以及构建打包流程，帮助开发者在 RT-Smart 与 CanMV 项目中集成高可靠的 A/B 固件升级能力。

> 相关源码位置：
>
> - U-Boot SPL OTA 状态机：`src/uboot/uboot/board/kendryte/common/k230_ota.c` / `k230_ota.h`
> - RT-Smart 内核 `/dev/ota` 驱动与存储 HAL：`src/rtsmart/rtsmart/kernel/bsp/maix3/components/ota/`（`ota.c`、`ota_uapi.h`、`ota_verify.c`、`ota_bin_ab.c`、`ota_storage_mmc.c`、`ota_storage_nor.c`、`ota_storage_nand.c`）
> - 用户态 C HAL（`libk230_ota`）：`src/rtsmart/libs/rtsmart_hal/components/k230_ota/`（`k230_ota.h`、`k230_ota.c`、`ota_fs_overlay.c`、`ota_gunzip.c`、`ota_sha256.c`）
> - 本地 CLI 示例（`ota.elf`）：`src/rtsmart/examples/peripheral/ota/test_ota.c`
> - HTTP(S) 断点续传客户端示例（`ota_client.elf`）：`src/rtsmart/examples/peripheral/ota_client/ota_client.c`
> - CanMV MicroPython `ota` 模块：`src/canmv/port/modules/modota.c`
> - 升级包打包与校验工具：`tools/gen_ota_pkg.py`
> - 分区配置文件：`boards/*/genimage-*.cfg`

---

## 概述与核心特性

**K230 OTA v2** 是一套支持掉电保护与自动回滚恢复的 A/B 双槽固件升级系统，同时面向 RT-Smart C 应用和 CanMV MicroPython，覆盖 **eMMC**、**SD 卡**、**SPI NOR** 和 **SPI NAND** 四种启动介质。

核心能力包括：

- **真正的自动回滚**：基于 `EMPTY` / `TRIAL` / `GOOD` / `BAD` 槽位状态机、SPL 启动尝试计数（`tries_left`，默认 `3` 次）以及硬件看门狗 `WDT0` 试启动保护，未确认或异常崩溃的新固件会自动回退到上一个可用版本。
- **权威槽位传递（ATAG）**：SPL 通过 `ATAG_K230_OTA`（`0x54410004`）向 RT-Smart 传递实际启动的槽位、槽位状态、启动原因、剩余尝试次数与 `WDT0` 状态，彻底避免回滚后内核对当前运行槽位的误判。
- **掉电安全的乒乓元数据**：在独立的 `ota_meta` 分区中维护两份按擦除块对齐的 `ota_meta_v2` 副本（512 字节、单调递增的 64 位序列号 `seq`、IEEE CRC32），与固定在 `0xe0000` 的 TOC 分区表完全隔离。
- **纯 SPL 启动链**：SPL 直接引导 OpenSBI + RT-Smart，不再依赖 `uboot` 或 `uboot_env` 分区。
- **全介质双副本 SPL 掉电安全升级**：利用 K230 BootROM 主/备 SPL 查找地址（`spl_a` / `spl_b`），在 eMMC、SD 卡、SPI NOR 和 SPI NAND 上仅重写并回读 SHA-256 校验与升级包不一致的副本，且优先写入不可启动副本（双副本均有效时先 `spl_b` 后 `spl_a`）；若 `spl_a` 损坏，BootROM 自动从 `spl_b` 启动，下次带 `--allow-spl` 升级可自愈双副本。
- **多组件签名升级包（`.kota` v2）**：固定 4096 字节清单头，支持 `KOTA_COMP_AB_RAW`（`rtt`/`rtapp`/`bin`，含 SPI NOR/NAND 上的只读 CROMFS A/B `/bin`）、`KOTA_COMP_FS_BUNDLE`（`KFS1` 文件系统增量覆盖，支持 gzip 压缩、文件删除、FS-only 试启动自动回退及低空间就地写入模式）和 `KOTA_COMP_SPL`（受控 SPL 更新），通过 K230 硬件 PUFS 校验签名（`ECDSA-P256`、`RSA-2048-PSS`、`SM2`），并提供芯片/板型匹配与防回滚索引检查。
- **完整的应用层生态**：提供 `/dev/ota` 内核驱动、MSH 调试命令（`ota_info` / `ota_confirm` / `ota_rollback`）、`libk230_ota` C HAL、`ota.elf` CLI、`ota_client.elf` HTTP(S) 客户端、CanMV `ota` 模块以及 `tools/gen_ota_pkg.py` 打包脚本。

### 分层架构

```{mermaid}
flowchart TD
    Server["OTA Server (HTTP/HTTPS + JSON Manifest)"]
    Client["ota_client.elf (HTTP(S), Chunked, Redirect, Range Resume, SHA-256)"]
    CLI["ota.elf / MSH (ota_info, ota_confirm, ota_rollback)"]
    MP["CanMV MicroPython (import ota / modota.c)"]
    HAL["Userspace C HAL (libk230_ota + KFS1 FS Overlay Engine)"]
    Dev["RT-Smart Kernel /dev/ota (ioctl State Machine + WDT0 Trial Guard)"]
    Verify["KOTA v2 Verifier (PUFS ECDSA-P256 / RSA-2048-PSS / SM2 + Anti-Rollback)"]
    SHAL["Storage HAL (ota_storage_ops)"]
    MMC["eMMC / SD Backend (ota_storage_mmc.c)"]
    NOR["SPI NOR Backend (ota_storage_nor.c)"]
    NAND["SPI NAND Backend (ota_storage_nand.c + Bad-Block Skip)"]
    SPL["U-Boot SPL on CPU0 (k230_ota.c: Ping-Pong Meta, Retry, WDT0, ATAG)"]

    Server --> Client
    Client --> HAL
    CLI --> HAL
    MP --> HAL
    HAL --> Dev
    Dev --> Verify
    Dev --> SHAL
    SHAL --> MMC
    SHAL --> NOR
    SHAL --> NAND
    MMC -. "ota_meta + A/B + spl_a/b" .-> SPL
    NOR -. "ota_meta + A/B + spl_a/b" .-> SPL
    NAND -. "ota_meta + A/B + spl_a/b" .-> SPL
    SPL -- "ATAG_K230_OTA + WDT0" --> Dev
```

---

## BootROM SPL 地址与多介质分区布局

### BootROM SPL 查找表

K230 BootROM 会按顺序尝试以下地址加载 SPL，直到找到固件头与哈希均合法的副本：

```c
/* eMMC / SD 卡（单位：512 字节扇区） */
uint32_t boot_address[2] = { 0x800, 0xc00 };                     /* 0x100000 (1.0 MiB), 0x180000 (1.5 MiB) */

/* SPI NOR / SPI NAND（单位：字节） */
uint32_t boot_address[4] = { 0x0, 0x80000, 0x100000, 0x180000 }; /* 0, 512 KiB, 1.0 MiB, 1.5 MiB */
```

- 在 eMMC 上，BootROM **不会**从 eMMC 硬件 boot 分区（`boot0`/`boot1`）引导，而是始终从用户数据区（User Area）的 `0x100000` 加载，失败时回退到 `0x180000`；若两个副本均无效，则回退至 USB BROM。
- 在 SPI NOR / SPI NAND 上，OTA 分区布局仅在 `0x0`（`spl_a`）与 `0x80000`（`spl_b`）存放两份 SPL 副本；查找表中后续两个硬件预留地址（`0x100000` 与 `0x180000`，实际存放 `ota_meta` / `rtt_a`）因不含合法的 SPL 固件头与哈希，即便前两份 SPL 均校验失败，BootROM 也会正常跳过。
- 运行时所有分区的偏移与大小均由固定在 `0xe0000` 的 TOC（Table of Contents）动态解析。

### 各启动介质分区布局

#### 1. eMMC / SD 卡（`boards/*/genimage-sdcard*.cfg`）

| 分区名 | 偏移 | 大小 | 说明 |
| --- | --- | --- | --- |
| `[MBR]` | `0x0` | `512 B` | FAT 分区表 |
| `[TOC]` | `0xe0000` | `4 KiB` | U-Boot SPL 与 RT-Smart 共用的分区表 |
| `ota_meta` | `0xf0000` | `8 KiB` | 乒乓元数据：`meta_0 @ 0xf0000`（4 KiB）、`meta_1 @ 0xf1000`（4 KiB） |
| `spl_a` | `0x100000` | `512 KiB` | 主 SPL（`fn_u-boot-spl.bin`，BootROM 槽位 0） |
| `spl_b` | `0x180000` | `512 KiB` | 备 SPL（`fn_u-boot-spl.bin`，BootROM 槽位 1） |
| `rtt_a` | `10 MiB` | `20 MiB` | 槽位 A：OpenSBI + RT-Smart 内核 |
| `rtapp_a` | `30 MiB` | `30 MiB` | 槽位 A：`rtapp.elf.gz` |
| `rtt_b` | `60 MiB` | `20 MiB` | 槽位 B：OpenSBI + RT-Smart 内核 |
| `rtapp_b` | `80 MiB` | `30 MiB` | 槽位 B：`rtapp.elf.gz` |
| `bin`（或 `bin_a`/`bin_b`） | `110 MiB` | `30 MiB` | `/bin` FAT16（单分区增量覆盖或可选 A/B） |
| `app`（`/sdcard`） | `140 MiB` | `500 MiB` | `/sdcard` FAT16 |
| `data`（自动扩容） | `1024 MiB` | 剩余空间 | `/data` FAT32（首次启动自动创建） |

> 说明：`genimage-sdcard*.cfg` 仅定义到 `app` 分区（`140 MiB + 500 MiB = 640 MiB`）；`data` 分区由首次启动时的自动扩容逻辑（`app_canmv/config.c`）按 `CONFIG_RT_AUTO_RESIZE_PARTITION_ALIGN_SIZE`（默认 `0x40000000`，即 `1024 MiB`）向上对齐创建，因此 `640–1024 MiB` 之间 `384 MiB` 为有意保留的对齐空档。
>
> 向后兼容：`/dev/ota` 优先查找 `spl_a` + `spl_b`；若旧版烧录镜像的 TOC 中仅存在单个 `spl` 分区，则会打印告警并回退为单副本 SPL 写入。

#### 2. SPI NOR（`boards/k230_evb/genimage-spinor.cfg`，32 MiB W25Q256，64 KiB 擦除块）

| 分区名 | 偏移 | 大小 | 说明 |
| --- | --- | --- | --- |
| `spl_a` | `0x0` | `512 KiB` | 主 SPL（`swap_fn_u-boot-spl.bin`） |
| `spl_b` | `0x80000` | `384 KiB` | 备 SPL（位于 `0xe0000` TOC 之前） |
| `[TOC]` | `0xe0000` | `64 KiB` | 独立擦除扇区（OTA 过程绝不改写） |
| `ota_meta` | `0x100000` | `128 KiB` | 乒乓元数据：`meta_0 @ 0x100000`（64 KiB）、`meta_1 @ 0x110000`（64 KiB） |
| `rtt_a` | `0x120000` | `3 MiB` | 槽位 A：OpenSBI + RT-Smart |
| `rtapp_a` | `0x420000` | `4480 KiB` | 槽位 A：`rtapp.elf.gz` |
| `rtt_b` | `0x880000` | `3 MiB` | 槽位 B：OpenSBI + RT-Smart |
| `rtapp_b` | `0xb80000` | `4480 KiB` | 槽位 B：`rtapp.elf.gz` |
| `bin` | `16 MiB` | `4 MiB` | `/bin` JFFS2 |
| `sdcard` | `20 MiB` | `12 MiB` | `/sdcard` JFFS2 |

#### 3. SPI NAND（`boards/k230_evb/genimage-spinand.cfg`，128 MiB W25N01G，128 KiB 块，2 KiB 页）

| 分区名 | 偏移 | 大小 | 说明 |
| --- | --- | --- | --- |
| `spl_a` | `0x0` | `512 KiB` | 主 SPL（`swap_fn_u-boot-spl.bin`，预留坏块余量） |
| `spl_b` | `0x80000` | `384 KiB` | 备 SPL（位于 `0xe0000` TOC 之前） |
| `[TOC]` | `0xe0000` | `128 KiB` | 独立擦除块（OTA 过程绝不改写） |
| `ota_meta` | `0x100000` | `512 KiB` | 乒乓元数据：`meta_0 @ 0x100000`（256 KiB = 2 块）、`meta_1 @ 0x140000`（256 KiB = 2 块） |
| `rtt_a` | `0x180000` | `5 MiB` | 槽位 A：OpenSBI + RT-Smart |
| `rtapp_a` | `0x680000` | `14 MiB` | 槽位 A：`rtapp.elf.gz` |
| `rtt_b` | `0x1480000` | `5 MiB` | 槽位 B：OpenSBI + RT-Smart |
| `rtapp_b` | `0x1980000` | `14 MiB` | 槽位 B：`rtapp.elf.gz` |
| `bin` | `40 MiB` | `20 MiB` | `/bin` UFFS（`nand0`，开机自动挂载） |
| `sdcard` | `60 MiB` | `60 MiB` | `/sdcard` UFFS（`nand1`，开机自动挂载） |

---

## 掉电安全元数据（`ota_meta_v2`）

`ota_meta_v2` 在 U-Boot SPL（`k230_ota.h`）和 RT-Smart 内核（`ota_uapi.h`）中定义完全一致，固定大小 **512 字节**：

```c
#define OTA_META_V1_MAGIC       0x4f544156u /* 旧版 v1 'OTAV' */
#define OTA_META_V2_MAGIC       0x324D544Fu /* v2 'OTM2' */
#define OTA_META_V2_VERSION     2u
#define OTA_META_BLOCK_SIZE     512u
#define OTA_DEFAULT_MAX_TRIES   3u
#define OTA_DEFAULT_WDT_SEC     30u
#define OTA_MIN_WDT_SEC         10u

typedef enum {
    OTA_SLOT_EMPTY = 0,
    OTA_SLOT_TRIAL = 1,
    OTA_SLOT_GOOD  = 2,
    OTA_SLOT_BAD   = 3,
} ota_slot_state_e;

struct ota_slot_info_v2 {
    uint8_t  state;
    uint8_t  tries_left;
    uint16_t flags;
    uint32_t fw_version;
    uint32_t rollback_index;
    uint32_t reserved0;
    char     fw_ver_str[32];
    uint8_t  manifest_sha256[32];
    uint8_t  reserved1[48];
} __attribute__((packed)); /* 128 B */

struct ota_meta_v2 {
    uint32_t magic;
    uint16_t struct_version;
    uint16_t struct_size;
    uint64_t seq;
    uint8_t  preferred_slot;
    uint8_t  last_booted_slot;
    uint8_t  last_boot_reason;
    uint8_t  wdt_enable;
    uint16_t wdt_timeout_sec;
    uint16_t global_flags;
    uint32_t min_rollback_index;
    uint8_t  header_pad[36];
    struct ota_slot_info_v2 slots[2]; /* 256 B */
    uint8_t  fs_tries_left;           /* FS-only 试启动剩余次数 */
    uint8_t  fs_slot;                 /* FS-only 试启动绑定的槽位 */
    uint8_t  fs_manifest_sha256[32];  /* FS-only 升级包头部 SHA-256 */
    uint8_t  reserved[154];
    uint32_t crc32; /* 覆盖字节 [0..507] 的 IEEE CRC32 */
} __attribute__((packed)); /* 512 B */
```

### 乒乓提交协议

1. **读取与仲裁**：同时读取 `meta_0`（`meta_base`）与 `meta_1`（`meta_base + meta_half_size`），分别验证 `magic == 'OTM2'`、`struct_version == 2`、`struct_size == 512` 和 IEEE CRC32。若两份均合法，选择 `seq` 较大的一份；若均无效，则回退检查旧版 v1 `'OTAV'` 元数据；若为首次烧录的空白镜像，则构造默认状态：`Slot A = GOOD`、`Slot B = EMPTY`、`seq = 0`、`boot_reason = FACTORY_DEFAULT (4)`。
1. **原子写入与回读校验**：将 `seq` 加 1，重算 CRC32，仅擦写**非当前生效**的另一半副本（`dst_copy = 1 - cur_copy`），同步刷新存储介质并按字节回读校验。写入期间任意时刻断电，旧副本依然完好。
1. **擦写前目标槽位失效标记**：在向非活动目标槽位（`target_slot`）擦写固件前，`/dev/ota` 会先将 `slots[target_slot].state` 置为 `EMPTY` 并提交 `ota_meta_v2`。因此升级中途断电后，被部分改写的目标槽位显式处于 `EMPTY`，当前运行槽位仍为 `GOOD`，下次上电可无损恢复启动。

---

## 启动状态机、ATAG 传递与看门狗保护

### 槽位生命周期

```{mermaid}
stateDiagram-v2
    [*] --> GOOD : Factory Slot A
    [*] --> EMPTY : Factory Slot B
    EMPTY --> TRIAL : OTA verified & committed (tries_left = N)
    GOOD --> TRIAL : Overwritten as inactive slot & committed
    BAD --> TRIAL : Overwritten as inactive slot & committed
    TRIAL --> TRIAL : SPL trial boot (tries_left > 0 -> decrement & arm WDT0)
    TRIAL --> GOOD : ota_confirm() / CanMV auto-confirm
    TRIAL --> BAD : tries_left == 0 OR SPL load error OR ota_rollback()
```

### SPL 槽位选择与回退逻辑

U-Boot SPL（`src/uboot/uboot/board/kendryte/common/k230_ota.c`）在每次上电时执行：

1. 检查 `preferred_slot` 是否可启动（状态为 `GOOD`，或状态为 `TRIAL` 且 `tries_left > 0`，且 `rollback_index >= min_rollback_index`）。
1. 若 `preferred_slot` 为 `TRIAL` 且 `tries_left == 0`，将其标记为 `BAD`，把 `preferred_slot` 切换为对端槽位，并以 `OTA_BOOT_REASON_FALLBACK_TRIES (3)` 启动对端槽位。
1. 启动 `TRIAL` 槽位前，先递减 `tries_left` 并提交元数据；若提交 I/O 失败，则拒绝启动该 `TRIAL` 槽位以防止无限重启循环。
1. 若镜像加载或校验失败：对 `TRIAL` 槽位标记为 `BAD`（对 `GOOD` 槽位保留 `GOOD` 以抵御瞬时读取错误），随后在干净上下文中回退启动对端槽位，并设置 `OTA_BOOT_REASON_FALLBACK_LOAD_ERR (2)`。
1. 通过 `ATAG_K230_OTA`（`0x54410004`）向 RT-Smart 传递 `booted_slot`、`slot_state`、`boot_reason`、`tries_left`、`wdt0_armed`、`wdt_timeout_sec`、`fw_version` 和 `fw_ver_str`。

### `WDT0` 试启动看门狗保护

1. **SPL 阶段（CPU0）**：当以 A/B `TRIAL` 模式启动（或在 `fs_slot` 上进入 FS-only 试启动且 `wdt_enable == 1`）时，SPL 在释放 CPU1 之前将硬件 `WDT0`（`0x91106000`）配置为复位模式，超时时间为 `wdt_timeout_sec`（默认 `30 s`，最小 `10 s`）。
1. **RT-Smart 内核阶段（`/dev/ota`）**：若 `ATAG_K230_OTA` 指示当前为 A/B `TRIAL` 或 FS-only 试启动（`OTA_ATAG_FS_TRIAL`），`/dev/ota` 启动内核试启动守护定时器，在 `CONFIG_OTA_CONFIRM_TIMEOUT_SEC`（默认 `120 s`，范围 `30`–`3600 s`）内定期喂狗：
   - 若内核挂死或 panic，硬件 `WDT0` 超时复位 SoC。
   - 若用户态未在截止时间内确认启动，守护定时器触发 SoC 复位；SPL 递减 `tries_left`（或 `fs_tries_left`），耗尽默认 3 次尝试后自动回滚。
   - 当应用调用确认接口（`OTA_IOC_CONFIRM_BOOT` / `k230_ota_confirm_boot()` / `ota_confirm`）后，A/B `TRIAL` 槽位变为 `GOOD`，`min_rollback_index` 提升为 `max(min_rollback_index, slot.rollback_index)`，清除 `OTA_GFLAG_FS_REVERT` 与（当 `fs_slot == booted_slot` 时）`OTA_GFLAG_FS_TRIAL`，试启动守护定时器停止并关闭 `WDT0`。
   - 当前槽位处于未确认的 A/B `TRIAL`、活跃的 FS-only 试启动（`FS_TRIAL_BOOT`）或已手动回滚待重启时，发起新的 OTA 会话会被拒绝并返回 `K230_OTA_ERR_NOT_CONFIRMED (-16)`。
1. **应用确认与开机恢复策略**：
   - **RT-Smart 纯 C 应用**：内核**不会**自动确认试启动。当 `/sdcard|/data|/bin/.ota/` 存在覆盖日志或 SPL 请求回退时，内核会在 `CONFIG_RTT_AUTO_EXEC_CMD` 之前自动运行 `CONFIG_OTA_FS_RECOVER_CMD`（启用 `ota` 示例时默认为 `/sdcard/app/examples/peripheral/ota.elf fs-recover`）。应用程序必须在完成自身健康检查后主动调用 `k230_ota_confirm_boot()`（或运行 `ota.elf confirm`；MSH `ota_confirm` 仅更新元数据，FS 备份留待下次恢复清理），否则 3 次试启动超时后将自动回滚。
   - **CanMV MicroPython 固件**：默认开启 `CONFIG_OTA_AUTO_CONFIRM=y`，`canmv` 启动时先在串口/IDE 线程和 `boot.py` 之前执行一次 `k230_ota_fs_recover()`；处于 A/B `TRIAL` 或 `FS_TRIAL_BOOT` 且 `boot.py` 正常结束（或无 `boot.py`）时自动调用 `k230_ota_confirm_boot()`。若 `boot.py` 抛异常、加载失败或因 IDE 连接/Ctrl-C 被跳过或中断，试启动保持未确认；由 `boot.py` 在本次启动安装的 FS-only 更新需等待其自身试启动再确认。关闭该选项后，可由 Python 脚本通过 `ota.confirm()` 自主确认。
1. **FS-Only 试启动与自动回退**：回滚模式的 FS-only 包（不含 `--fs-low-space`）提交后，`/dev/ota` 置位 `OTA_GFLAG_FS_TRIAL`、设置 `fs_tries_left` 与 `fs_slot`，同时保持当前固件槽位为 `GOOD`。重启进入 `fs_slot` 时，SPL 递减 `fs_tries_left`、拉起 `WDT0` 并设置 `OTA_ATAG_FS_TRIAL`；若重试耗尽仍未确认，SPL 清除 `OTA_GFLAG_FS_TRIAL`、置位 `OTA_GFLAG_FS_REVERT` / `OTA_ATAG_FS_REVERT` 并在不启用 `WDT0` 下启动原 `GOOD` 槽位，由 `k230_ota_fs_recover()` 还原 `.ota/backup/` 并通过 `OTA_IOC_FS_REVERT_DONE` 清除标志。只要某挂载根上存在尚未确认/结算的 FS-only 试启动，任何携带**同一挂载根**覆盖的新包在暂存阶段都会被拒绝返回 `K230_OTA_ERR_BUSY (-2)`（保护原有备份不被未校验新包破坏）；不涉及同根覆盖的 A/B 提交会清除 `OTA_GFLAG_FS_TRIAL`。跨进程覆盖操作通过 `OTA_IOC_FS_LOCK` 串行化。

---

## 升级包格式（`.kota` v2）与安全模型

### `.kota` v2 容器结构

`.kota` v2 升级包由固定 **4096 字节** 的 `struct kota_hdr`（魔数 `'KOTA'`，`format_version = 2`）以及按 4 KiB 对齐的组件载荷组成：

- 字节 `[0..255]`：包级元数据（`chip_info`、`board_info`、`hw_rev_min/max`、`fw_version`、`rollback_index`、`fw_ver_str`、`flags`、`comp_count`、`total_pkg_size`）。
- 字节 `[256..2303]`：最多 16 个组件条目 `comps[16]`（每项 128 字节：名称、`comp_type`、`payload_offset`、`payload_size`、`uncompressed_size`、`sha256[32]`）。
- 字节 `[2304..2567]`：`sig_algo`、`sig_len`、`signature[256]`。数字签名覆盖字节 `[0..2311]`（含 `sig_algo` 与 `sig_len`）。
- 字节 `[4092..4095]`：`header_crc32`（覆盖 `[0..4091]` 的 IEEE CRC32）。

> 兼容性：`/dev/ota` 仍兼容旧版 `.kdimg` 镜像流式写入，但生产环境推荐使用 `.kota` v2 以获得签名校验、防回滚、板型匹配及多组件支持。

### 支持的组件类型

| `comp_type` | 目标对象 | 写入与恢复机制 |
| --- | --- | --- |
| `KOTA_COMP_AB_RAW` (`1`) | `rtt`、`rtapp`、`bin`（当 TOC 包含 `bin_a`/`bin_b` 时；SPI NOR/NAND 支持通过 `--bin-dir`/`--mkcromfs` 生成只读 CROMFS） | 写入非活动槽位（`<name>_a` 或 `<name>_b`），提交元数据前对闪存回读执行 SHA-256 校验。对于 SPI 闪存上的 `bin`，擦除前会先校验 `"CROMFSMG"` 魔数（`gen_ota_pkg.py` 优先写入 `bin` 载荷）并要求内核开启 `RT_USING_DFS_CROMFS`。 |
| `KOTA_COMP_FS_BUNDLE` (`2`) | `fs:/sdcard/...`、`fs:/data/...`、`fs:/bin/...`（`KFS1` 归档，含 `KFS1_FLAG_DELETE` 与 `KFS1_FLAG_GZIP`） | 在用户态（`libk230_ota`）解包并逐文件校验 SHA-256，支持流式 RFC 1951/1952 gunzip 与未变更文件跳过。回滚模式执行 `statfs()` 预检与 `.ota/.reserve` 预留：A/B+FS 覆盖保持 `STAGED` 直至目标槽位首次启动（置位 `K230_OTA_RESULT_FLAG_FS_STAGED`），FS-only 覆盖立即生效并布防 FS 试启动。可选 `--fs-low-space` 在内存中暂存（上限 32 MiB）并就地写入、不保留 `.ota/backup`。 |
| `KOTA_COMP_SPL` (`3`) | `spl_a` + `spl_b`（或旧版单 `spl`） | 需显式启用 `ALLOW_SPL` 标志。先暂存至 RAM 并校验目标介质魔数（eMMC/SD 为明文 `K230`，SPI NOR/NAND 为字节序交换 `032K`），与 `spl_a` 和 `spl_b` **同时比对**（仅当两份均一致时跳过；若任一份损坏或不同则执行修复/升级），仅重写不一致的副本并回读校验 SHA-256，优先写入不可启动副本（双副本均有效时先 `spl_b` 后 `spl_a`）。 |

### 双层安全校验模型

1. **OTA 升级阶段校验（`ota_verify.c`）**：
   - 验证清单 CRC32、芯片/板型标识（`chip_info`、`board_info`）、防回滚约束（`rollback_index >= min_rollback_index`）。
   - 通过 K230 硬件 PUFS 引擎验证非对称签名：
     - `ECDSA-P256`：公钥 64 字节（`x[32] || y[32]`），签名 64 字节（`r[32] || s[32]`）。
     - `RSA-2048-PSS`：公钥 260 字节（`n[256] || e_le32`），签名 256 字节。
     - `SM2`：公钥 64 字节（`x[32] || y[32]`），签名 64 字节（`r[32] || s[32]`）。`tools/gen_ota_pkg.py` 与设备端 PUFS 验签统一使用固定的 16 字节 SM2 用户 ID `1234567812345678`；外部 SM2 签名工具必须使用相同 ID，否则验签将失败。
   - **公钥来源与单次锁定（One-Shot Latch）**：支持编译期内置（`CONFIG_OTA_PUBKEY_FILE` + `CONFIG_OTA_PUBKEY_ALGO_*`）或运行时通过 `OTA_IOC_SET_PUBKEY` 注入。公钥在单次启动周期内只能锁存一次，不可清除或替换（重复设置返回 `K230_OTA_ERR_BUSY`）；一旦安装了公钥，即使调用方未传 `REQUIRE_SIG`，系统也会无条件拒绝未签名升级包。
   - 所有写入 Flash/MMC 的区域在提交 `ota_meta_v2` 之前都会执行回读 SHA-256 校验。
1. **启动阶段校验（SPL）**：既有的 K230 OTP Secure Boot（`AES-GCM + RSA2048` / `SM4 + SM2`）在每次启动时继续独立生效。

---

## 编译配置与升级包制作

### Kconfig 配置项

在 SDK 根目录执行 `make menuconfig`，进入 `OTA v2 (A/B update) Configuration` 菜单：

| Kconfig 选项 | 默认值 | 说明 |
| --- | --- | --- |
| `CONFIG_OTA_CONFIRM_TIMEOUT_SEC` | `120`（范围 `30..3600`） | 试启动确认超时时间（秒）；超时未确认将触发复位计数与自动回滚 |
| `CONFIG_OTA_AUTO_CONFIRM` | CanMV 为 `y`，纯 RT-Smart 为 `n` | CanMV MicroPython 启动且 `boot.py` 无异常后自动确认 A/B 与 FS-only 试启动 |
| `CONFIG_OTA_FS_RECOVER_CMD` | 纯 RT-Smart 含 `ota` 示例时为 `/sdcard/app/examples/peripheral/ota.elf fs-recover`，否则 `""` | 存在覆盖日志或 FS 回退请求时，在 `CONFIG_RTT_AUTO_EXEC_CMD` 之前执行的启动恢复命令 |
| `CONFIG_OTA_REQUIRE_SIGNATURE` | `n` | 强制拒绝未签名的 OTA 升级包 |
| `CONFIG_OTA_PUBKEY_FILE` | `""` | 编译进内核的原始二进制公钥文件路径（由 `gen_ota_pkg.py --export-pubkey-bin` 导出） |
| `CONFIG_OTA_PUBKEY_ALGO_*` | `ECDSA_P256` | 公钥与打包签名算法：`ECDSA_P256` / `RSA2048_PSS` / `SM2` |
| `CONFIG_OTA_PKG_INCLUDE_SPL` | `n` | 自动打包 `.kota` 时是否包含 SPL 镜像 |
| `CONFIG_OTA_PKG_ROLLBACK_INDEX` | `0` | 自动打包 `.kota` 的防回滚版本号 |
| `CONFIG_OTA_PKG_SIGN_KEY` | `""` | 自动打包 `.kota` 时使用的 PEM 私钥路径（支持 `ECDSA-P256`、`RSA-2048-PSS` 与 `SM2`） |

SDK 完成全量编译后，构建脚本 `tools/gen_image.sh` 会自动在 `output/<defconfig>/<image_name>_ota.kota` 生成对应板型的 OTA v2 升级包（默认版本号按 UTC `YYMMDDHHMM` 生成，可通过环境变量 `OTA_FW_VERSION` 覆盖）。

> **生产签名策略与私钥存放**：生产 OTA 发布必须配置 `CONFIG_OTA_PKG_SIGN_KEY` 以及匹配的 `CONFIG_OTA_PUBKEY_FILE` 和 `CONFIG_OTA_PUBKEY_ALGO_*`，并建议显式启用 `CONFIG_OTA_REQUIRE_SIGNATURE=y`。默认配置生成的是供开发调试使用的**未签名** `.kota`。PEM 私钥务必存放在 SDK 工作区**之外**（CI 环境应通过 secret 注入）；当 `CONFIG_OTA_PKG_SIGN_KEY` 解析到 SDK 工作区内时，`tools/gen_image.sh` 会输出告警。编译进内核的公钥必须是 `--export-pubkey-bin` 导出的原始二进制格式（ECDSA-P256 / SM2 为 64 字节 `x||y`，RSA-2048-PSS 为 260 字节 `n||e_le32`）。标签发布流程上传的是 `.img.gz` 镜像而非 `.kota`，分发 OTA 升级包前应另行确认签名策略。

### 使用 `tools/gen_ota_pkg.py` 手动打包与验签

#### 1. 在 SDK 工作区外生成密钥对（示例：ECDSA-P256、RSA-2048-PSS 与 SM2）

```shell
umask 077
mkdir -p "$HOME/ota-keys"

# ECDSA-P256
openssl ecparam -name prime256v1 -genkey -noout -out "$HOME/ota-keys/ota_ec.pem"

# 或 RSA-2048
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out "$HOME/ota-keys/ota_rsa.pem"

# 或 SM2
openssl genpkey -algorithm SM2 -out "$HOME/ota-keys/ota_sm2.pem"
```

#### 2. 生成签名升级包并导出 PUFS 原始公钥

```shell
python3 tools/gen_ota_pkg.py \
  --output release_v2.kota \
  --chip k230 \
  --board k230_evb \
  --fw-version 2026120101 \
  --fw-ver-str v2.1.0 \
  --rollback-index 1 \
  --rtt output/k230_rtos_evb_defconfig/images/opensbi/opensbi_rtt_system.bin \
  --rtapp output/k230_rtos_evb_defconfig/images/rtapp/rtapp.elf.gz \
  --fs-overlay /sdcard/models=./local_models \
  --sign-algo ecdsa-p256 \
  --key "$HOME/ota-keys/ota_ec.pem" \
  --export-pubkey-bin ota_ec.pub.bin
```

> 使用国密 SM2 签名（`--sign-algo sm2`）时，打包工具与设备端 PUFS 验签统一使用固定 16 字节用户 ID `1234567812345678`，外部 SM2 签名工具必须使用相同 ID。

常用参数说明：

- `--spl <path>`：可选，打包 SPL 镜像（eMMC/SD 使用 `fn_u-boot-spl.bin`，SPI NOR/NAND 使用 `swap_fn_u-boot-spl.bin`）。
- `--bin-image <path>`：可选，打包用于 A/B `bin_a`/`bin_b` 分区的镜像（FAT 或 CROMFS）。
- `--bin-dir <dir>` / `--mkcromfs <dir>`：将目录打包为只读 RT-Smart CROMFS 镜像，用于 A/B `/bin`（适用于 SPI NOR/NAND；eMMC/SD 仅在内核启用 `RT_USING_DFS_CROMFS` 时支持）。
- `--fs-overlay <MOUNT=LOCAL_DIR>`：可重复指定，将本地目录打包为 `KFS1` 文件系统覆盖包，支持 `/sdcard`、`/data`、`/bin` 及其子目录。
- `--fs-delete <MOUNT:REL_PATH>`：可重复指定，添加文件删除条目（`KFS1_FLAG_DELETE`），升级时先删后写、回退时先还原写入再恢复删除。
- `--fs-compress`：对可压缩的 `KFS1` 覆盖条目启用 gzip 压缩（`KFS1_FLAG_GZIP`）。
- `--require-ab-pair`：要求升级包同时包含 `rtt` 与 `rtapp`（设备端未传 `--allow-partial` 时生效）。

#### 3. 校验升级包完整性与签名

```shell
# 同时支持传入 PEM 或导出的 .pub.bin 公钥
python3 tools/gen_ota_pkg.py --inspect release_v2.kota --pubkey ota_ec.pub.bin
```

---

## 内核 `/dev/ota` 驱动、存储后端与 MSH 命令

### 存储后端

| 介质 | 后端实现 | 关键特性 |
| --- | --- | --- |
| eMMC / SD 卡 | `ota_storage_mmc.c` | 基于 `sd0` 块设备，支持非对齐 RMW 与 `RT_DEVICE_CTRL_BLK_SYNC`，严格限制在 `part_limit` 边界内 |
| SPI NOR | `ota_storage_nor.c` | 支持 4 KiB / 64 KiB 擦除后编程与回读校验 |
| SPI NAND | `ota_storage_nand.c` | 与 SPL 语义一致的坏块跳过（擦/写/读），配合分段编程/读取避免控制器 FIFO 异常；`ota_meta` 每份占 2 个擦除块以容忍坏块 |

### `/dev/ota` IOCTL 命令

| 命令 | 编号 | 功能 |
| --- | --- | --- |
| `OTA_IOC_GET_INFO` | `0x4F01` | 查询槽位状态、版本号、`meta_seq`、ATAG/`WDT0` 状态及启动介质 |
| `OTA_IOC_BEGIN` | `0x4F02` | 开启独占 OTA 会话（传入标志位、`max_tries`、`wdt_timeout_sec`、`total_size`） |
| `OTA_IOC_ABORT` | `0x4F03` | 中止活动会话，不改动 `ota_meta_v2` |
| `OTA_IOC_VERIFY_COMMIT` | `0x4F04` | 校验写入长度与回读 SHA-256、同步存储、按需升级 SPL 并提交 `ota_meta_v2` |
| `OTA_IOC_CONFIRM_BOOT` | `0x4F05` | 将 `TRIAL` 转为 `GOOD`、提升 `min_rollback_index`、停止 `WDT0` 守护 |
| `OTA_IOC_ROLLBACK` | `0x4F06` | 将当前槽位标记为 `BAD` 并切换 `preferred_slot` 至对端 `GOOD` 槽位 |
| `OTA_IOC_GET_PROGRESS` | `0x4F07` | 查询当前阶段、已写入字节数、组件进度与 `last_error` |
| `OTA_IOC_SET_PUBKEY` | `0x4F08` | 单次启动锁存验签公钥 |
| `OTA_IOC_REBOOT` | `0x4F09` | 刷新 OTA 存储并复位 SoC |
| `OTA_IOC_FS_LOCK` | `0x4F0A` | 获取按 PID 归属的跨进程 FS 覆盖锁（非阻塞 `EBUSY`；自动接管已退出进程遗留锁） |
| `OTA_IOC_FS_UNLOCK` | `0x4F0B` | 释放跨进程 FS 覆盖锁（非持有者返回 `EPERM`） |
| `OTA_IOC_FS_REVERT_DONE` | `0x4F0C` | 用户态完成备份还原后清除 `OTA_GFLAG_FS_REVERT` 及 ATAG 回退请求 |

> 若应用在未调用 `OTA_IOC_VERIFY_COMMIT` 的情况下关闭 `/dev/ota`，驱动会自动中止会话并保持 `ota_meta_v2` 不变。

### 内置 MSH 调试命令

在 SDK 启用 `CONFIG_ENABLE_OTA=y` 后，RT-Smart 串口终端提供以下 MSH 命令（均不接受额外参数），由 `make rtsmart-menuconfig → K230 MSH commands → OTA and developer tests` 控制：

- `ota_info`（`MSH_CMD_OTA_INFO`，默认开启）：查看当前启动槽位、ATAG/WDT0 状态、元数据序列号及 A/B 两槽状态。
- `ota_confirm`（`MSH_CMD_OTA_CONFIRM`，默认关闭）：手动确认当前 `TRIAL` 槽位为 `GOOD` 并停止试启动守护。
- `ota_rollback`（`MSH_CMD_OTA_ROLLBACK`，默认关闭）：手动将当前槽位标记为 `BAD` 并切回对端 `GOOD` 槽位（随后执行 `reboot` 生效）。

> 未启用 `MSH_CMD_OTA_CONFIRM` / `MSH_CMD_OTA_ROLLBACK` 时，可直接使用用户态工具 `ota.elf confirm` / `ota.elf rollback` 或调用 `k230_ota_confirm_boot()` / `k230_ota_rollback()`。更多命令开关说明见 [MSH 内置命令配置指南](how_to_use_msh.md)。

---

## 故障与掉电恢复保障

| 异常场景 | 系统保障行为 |
| --- | --- |
| HTTP(S) 下载中断或断电 | `ota_client.elf` 保留 `.part`/`.state`（URL + `ETag`/`Last-Modified`）并通过 `HTTP Range` 断点续传；`--stream` 直写流同样支持断线续传 |
| FS 覆盖激活或清理中途断电 | 基于 `.ota/journal` + `.ota/stage` + `.ota/backup` 幂等完成/回退；清理时先将 `.ota/journal` 改写为 `files=0`，中途断电在下次 `k230_ota_fs_recover()` 中自动收尾 |
| 写入非活动槽位 `rtt`/`rtapp` 时断电 | 擦写前已将目标槽位标记为 `EMPTY`，重启后 SPL 正常引导原 `GOOD` 槽位 |
| 擦写 `ota_meta` 时断电 | 乒乓协议只写非活动副本，上一版 `seq - 1` 副本保持完整有效 |
| SPL 升级期间断电（`spl_a` + `spl_b`） | 任意时刻仅改写单个副本且另一副本保持可启动（优先写不可启动副本）；BootROM 自动从完好副本启动，下次 `--allow-spl` 自动修复双副本 |
| 升级包截断、篡改、板型不匹配、验签失败或降级 | 提交元数据前即被拒绝，当前槽位不受任何影响 |
| A/B `TRIAL` 或 FS-only 试启动卡死、崩溃或未按期确认 | `WDT0` 或试启动守护复位 SoC，SPL 递减尝试次数，耗尽后回滚至 `GOOD` 槽位（或置位 `OTA_GFLAG_FS_REVERT`，由 `k230_ota_fs_recover()` 在应用启动前还原 `.ota/backup/`） |
| 并发打开 `/dev/ota` 会话或并发执行覆盖操作 | 第二个 `OTA_IOC_BEGIN` 返回 `K230_OTA_ERR_BUSY (-2)`；跨进程覆盖操作通过 `OTA_IOC_FS_LOCK` 串行化（120 s 超时返回 `BUSY`） |
| SPI NAND `ota_meta` 或 A/B 分区存在坏块 | 驱动按分区边界自动跳过坏块；`ota_meta` 每半区跨越 2 个擦除块 |

---

## 集成建议与相关文档

1. **开机恢复与健康确认**：RT-Smart 应用启动后应先调用 `k230_ota_fs_recover()` 完成或回退未决的文件系统覆盖事务；在网络/核心业务自检通过后调用 `k230_ota_confirm_boot()`。
1. **生产环境强制验签**：发布固件时通过 `CONFIG_OTA_PUBKEY_FILE` 将公钥编译进内核，并开启 `CONFIG_OTA_REQUIRE_SIGNATURE=y`，同时使用 `CONFIG_OTA_PKG_ROLLBACK_INDEX` 防止安全漏洞版本降级。
1. **慎用 `--allow-spl`**：仅在确需升级 SPL 时才在升级包中包含 SPL 并启用 `K230_OTA_FLAG_ALLOW_SPL`（`--allow-spl`）。
1. **进一步参考**：
   - C HAL 接口参考：[固件升级（OTA）API 参考](../api_reference/peripheral/ota.md)
   - 本地与 HTTP(S) 升级示例：[OTA 使用示例](../app_develop_guide/peripheral/ota.md)
