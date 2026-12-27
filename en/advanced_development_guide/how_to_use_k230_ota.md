# K230 OTA v2 User Guide

This document describes the overall architecture, multi-media partition layout, power-loss-safe metadata, automatic rollback state machine, `.kota` v2 signed upgrade package format, security model, kernel driver, and build and packaging process of the **OTA v2 (Over-The-Air)** firmware upgrade system on the K230 platform. It helps developers integrate highly reliable A/B firmware upgrade capabilities into RT-Smart and CanMV projects.

> Related source code locations:
>
> - U-Boot SPL OTA state machine: `src/uboot/uboot/board/kendryte/common/k230_ota.c` / `k230_ota.h`
> - RT-Smart kernel `/dev/ota` driver and storage HAL: `src/rtsmart/rtsmart/kernel/bsp/maix3/components/ota/` (`ota.c`, `ota_uapi.h`, `ota_verify.c`, `ota_bin_ab.c`, `ota_storage_mmc.c`, `ota_storage_nor.c`, `ota_storage_nand.c`)
> - Userspace C HAL (`libk230_ota`): `src/rtsmart/libs/rtsmart_hal/components/k230_ota/` (`k230_ota.h`, `k230_ota.c`, `ota_fs_overlay.c`, `ota_gunzip.c`, `ota_sha256.c`)
> - Local CLI example (`ota.elf`): `src/rtsmart/examples/peripheral/ota/test_ota.c`
> - HTTP(S) resumable download client example (`ota_client.elf`): `src/rtsmart/examples/peripheral/ota_client/ota_client.c`
> - CanMV MicroPython `ota` module: `src/canmv/port/modules/modota.c`
> - Upgrade package packaging and verification tool: `tools/gen_ota_pkg.py`
> - Partition configuration files: `boards/*/genimage-*.cfg`

---

## Overview and Core Features

**K230 OTA v2** is an A/B dual-slot firmware upgrade system that supports power-loss protection and automatic rollback recovery. It targets both RT-Smart C applications and CanMV MicroPython, covering four boot media types: **eMMC**, **SD card**, **SPI NOR**, and **SPI NAND**.

Core capabilities include:

- **True automatic rollback**: Based on the `EMPTY` / `TRIAL` / `GOOD` / `BAD` slot state machine, SPL boot attempt counter (`tries_left`, `3` by default), and hardware watchdog `WDT0` trial-boot protection. New firmware that is not confirmed or crashes abnormally automatically rolls back to the last available version.
- **Authoritative slot handoff (ATAG)**: SPL passes the actual booted slot, slot state, boot reason, remaining attempt count, and `WDT0` status to RT-Smart via `ATAG_K230_OTA` (`0x54410004`), completely preventing the kernel from misidentifying the currently running slot after a rollback.
- **Power-loss-safe ping-pong metadata**: Maintains two erase-block-aligned `ota_meta_v2` copies in a separate `ota_meta` partition (512 bytes, monotonically increasing 64-bit sequence number `seq`, IEEE CRC32), completely isolated from the TOC partition table fixed at `0xe0000`.
- **Pure SPL boot chain**: SPL directly boots OpenSBI + RT-Smart, without relying on the `uboot` or `uboot_env` partitions.
- **Power-loss-safe dual-copy SPL upgrades across all media**: Uses the K230 BootROM primary/backup SPL lookup addresses (`spl_a` / `spl_b`) to rewrite and read back only copies whose SHA-256 checksum differs from that of the upgrade package on eMMC, SD card, SPI NOR, and SPI NAND. It preferentially writes the non-bootable copy (when both copies are valid, `spl_b` comes before `spl_a`). If `spl_a` is corrupted, BootROM automatically boots from `spl_b`, and the next upgrade with `--allow-spl` can heal both copies.
- **Multi-component signed upgrade package (`.kota` v2)**: Fixed 4096-byte manifest header; supports `KOTA_COMP_AB_RAW` (`rtt`/`rtapp`/`bin`, including read-only CROMFS A/B `/bin` on SPI NOR/NAND), `KOTA_COMP_FS_BUNDLE` (`KFS1` filesystem incremental overlay, supporting gzip compression, file deletion, FS-only trial-boot automatic rollback, and low-space in-place write mode), and `KOTA_COMP_SPL` (controlled SPL update). K230 hardware PUFS verifies signatures (`ECDSA-P256`, `RSA-2048-PSS`, `SM2`) and provides chip/board matching and anti-rollback index checks.
- **Complete application-layer ecosystem**: Provides the `/dev/ota` kernel driver, MSH debugging commands (`ota_info` / `ota_confirm` / `ota_rollback`), the `libk230_ota` C HAL, the `ota.elf` CLI, the `ota_client.elf` HTTP(S) client, the CanMV `ota` module, and the `tools/gen_ota_pkg.py` packaging script.

### Layered Architecture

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

## BootROM SPL Addresses and Multi-Media Partition Layout

### BootROM SPL Lookup Table

The K230 BootROM attempts to load the SPL from the following addresses in order until it finds a copy with both a valid firmware header and hash:

```c
/* eMMC / SD card (unit: 512-byte sectors) */
uint32_t boot_address[2] = { 0x800, 0xc00 };                     /* 0x100000 (1.0 MiB), 0x180000 (1.5 MiB) */

/* SPI NOR / SPI NAND (unit: bytes) */
uint32_t boot_address[4] = { 0x0, 0x80000, 0x100000, 0x180000 }; /* 0, 512 KiB, 1.0 MiB, 1.5 MiB */
```

- On eMMC, the BootROM **does not** boot from the eMMC hardware boot partitions (`boot0`/`boot1`), but always loads from `0x100000` in the user data area (User Area), falling back to `0x180000` upon failure; if both copies are invalid, it falls back to USB BROM.
- On SPI NOR / SPI NAND, the OTA partition layout stores two SPL copies only at `0x0` (`spl_a`) and `0x80000` (`spl_b`); the latter two hardware-reserved addresses in the lookup table (`0x100000` and `0x180000`, which actually store `ota_meta` / `rtt_a`) do not contain valid SPL firmware headers and hashes, so the BootROM will properly skip them even if both of the first two SPL copies fail verification.
- At runtime, the offsets and sizes of all partitions are dynamically resolved from the TOC (Table of Contents) fixed at `0xe0000`.

### Partition Layout for Each Boot Medium

#### 1. eMMC / SD Card (`boards/*/genimage-sdcard*.cfg`)

| Partition Name | Offset | Size | Description |
| --- | --- | --- | --- |
| `[MBR]` | `0x0` | `512 B` | FAT partition table |
| `[TOC]` | `0xe0000` | `4 KiB` | Partition table shared by U-Boot SPL and RT-Smart |
| `ota_meta` | `0xf0000` | `8 KiB` | Ping-pong metadata: `meta_0 @ 0xf0000` (4 KiB), `meta_1 @ 0xf1000` (4 KiB) |
| `spl_a` | `0x100000` | `512 KiB` | Primary SPL (`fn_u-boot-spl.bin`, BootROM slot 0) |
| `spl_b` | `0x180000` | `512 KiB` | Backup SPL (`fn_u-boot-spl.bin`, BootROM slot 1) |
| `rtt_a` | `10 MiB` | `20 MiB` | Slot A: OpenSBI + RT-Smart kernel |
| `rtapp_a` | `30 MiB` | `30 MiB` | Slot A: `rtapp.elf.gz` |
| `rtt_b` | `60 MiB` | `20 MiB` | Slot B: OpenSBI + RT-Smart kernel |
| `rtapp_b` | `80 MiB` | `30 MiB` | Slot B: `rtapp.elf.gz` |
| `bin` (or `bin_a`/`bin_b`) | `110 MiB` | `30 MiB` | `/bin` FAT16 (single-partition incremental overwrite or optional A/B) |
| `app` (`/sdcard`) | `140 MiB` | `500 MiB` | `/sdcard` FAT16 |
| `data` (automatically expanded) | `1024 MiB` | Remaining space | `/data` FAT32 (automatically created on first boot) |

> Note: `genimage-sdcard*.cfg` defines only up to the `app` partition (`140 MiB + 500 MiB = 640 MiB`); the `data` partition is created by the automatic expansion logic on first boot (`app_canmv/config.c`), aligned upward according to `CONFIG_RT_AUTO_RESIZE_PARTITION_ALIGN_SIZE` (default `0x40000000`, i.e., `1024 MiB`). Therefore, the `384 MiB` between `640–1024 MiB` is an intentionally reserved alignment gap.
>
> Backward compatibility: `/dev/ota` first looks for `spl_a` + `spl_b`; if the TOC of an older flashed image contains only a single `spl` partition, a warning is printed and it falls back to writing a single SPL copy.

#### 2. SPI NOR (`boards/k230_evb/genimage-spinor.cfg`, 32 MiB W25Q256, 64 KiB erase block)

| Partition Name | Offset | Size | Description |
| --- | --- | --- | --- |
| `spl_a` | `0x0` | `512 KiB` | Primary SPL (`swap_fn_u-boot-spl.bin`) |
| `spl_b` | `0x80000` | `384 KiB` | Backup SPL (located before the `0xe0000` TOC) |
| `[TOC]` | `0xe0000` | `64 KiB` | Dedicated erase sector (never rewritten during the OTA process) |
| `ota_meta` | `0x100000` | `128 KiB` | Ping-pong metadata: `meta_0 @ 0x100000` (64 KiB), `meta_1 @ 0x110000` (64 KiB) |
| `rtt_a` | `0x120000` | `3 MiB` | Slot A: OpenSBI + RT-Smart |
| `rtapp_a` | `0x420000` | `4480 KiB` | Slot A: `rtapp.elf.gz` |
| `rtt_b` | `0x880000` | `3 MiB` | Slot B: OpenSBI + RT-Smart |
| `rtapp_b` | `0xb80000` | `4480 KiB` | Slot B: `rtapp.elf.gz` |
| `bin` | `16 MiB` | `4 MiB` | `/bin` JFFS2 |
| `sdcard` | `20 MiB` | `12 MiB` | `/sdcard` JFFS2 |

#### 3. SPI NAND (`boards/k230_evb/genimage-spinand.cfg`, 128 MiB W25N01G, 128 KiB blocks, 2 KiB pages)

| Partition Name | Offset | Size | Description |
| --- | --- | --- | --- |
| `spl_a` | `0x0` | `512 KiB` | Primary SPL (`swap_fn_u-boot-spl.bin`, with bad-block margin reserved) |
| `spl_b` | `0x80000` | `384 KiB` | Backup SPL (located before the `0xe0000` TOC) |
| `[TOC]` | `0xe0000` | `128 KiB` | Dedicated erase block (never rewritten during the OTA process) |
| `ota_meta` | `0x100000` | `512 KiB` | Ping-pong metadata: `meta_0 @ 0x100000` (256 KiB = 2 blocks), `meta_1 @ 0x140000` (256 KiB = 2 blocks) |
| `rtt_a` | `0x180000` | `5 MiB` | Slot A: OpenSBI + RT-Smart |
| `rtapp_a` | `0x680000` | `14 MiB` | Slot A: `rtapp.elf.gz` |
| `rtt_b` | `0x1480000` | `5 MiB` | Slot B: OpenSBI + RT-Smart |
| `rtapp_b` | `0x1980000` | `14 MiB` | Slot B: `rtapp.elf.gz` |
| `bin` | `40 MiB` | `20 MiB` | `/bin` UFFS (`nand0`, automatically mounted at boot) |
| `sdcard` | `60 MiB` | `60 MiB` | `/sdcard` UFFS (`nand1`, automatically mounted at boot) |

---

## Power-loss-safe metadata (`ota_meta_v2`)

`ota_meta_v2` is defined identically in U-Boot SPL (`k230_ota.h`) and the RT-Smart kernel (`ota_uapi.h`), with a fixed size of **512 bytes**:

```c
#define OTA_META_V1_MAGIC       0x4f544156u /* legacy v1 'OTAV' */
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
    uint8_t  fs_tries_left;           /* remaining FS-only trial-boot attempts */
    uint8_t  fs_slot;                 /* slot bound to the FS-only trial boot */
    uint8_t  fs_manifest_sha256[32];  /* SHA-256 of the FS-only upgrade package header */
    uint8_t  reserved[154];
    uint32_t crc32; /* IEEE CRC32 covering bytes [0..507] */
} __attribute__((packed)); /* 512 B */
```

### Ping-pong commit protocol

1. **Reading and arbitration**: Read `meta_0` (`meta_base`) and `meta_1` (`meta_base + meta_half_size`) simultaneously, and validate `magic == 'OTM2'`, `struct_version == 2`, `struct_size == 512`, and the IEEE CRC32 for each. If both are valid, select the one with the larger `seq`; if both are invalid, fall back to checking the legacy v1 `'OTAV'` metadata; if this is the blank image from the initial flashing, construct the default state: `Slot A = GOOD`, `Slot B = EMPTY`, `seq = 0`, `boot_reason = FACTORY_DEFAULT (4)`.
1. **Atomic write and read-back verification**: Increment `seq`, recalculate the CRC32, and erase and write only the **other, currently inactive** copy (`dst_copy = 1 - cur_copy`), synchronously flush the storage medium, and verify the data by reading it back byte by byte. If power is lost at any point during the write, the old copy remains intact.
1. **Target slot invalidation marker before erase/write**: Before erasing and writing the firmware to the inactive target slot (`target_slot`), `/dev/ota` first sets `slots[target_slot].state` to `EMPTY` and commits `ota_meta_v2`. Therefore, if power is lost midway through the upgrade, the partially rewritten target slot is explicitly in the `EMPTY` state, while the currently running slot remains `GOOD`, allowing the system to recover and boot without loss on the next power-up.

---

## Startup State Machine, ATAG Delivery, and Watchdog Protection

### Slot Lifecycle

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

### SPL Slot Selection and Fallback Logic

U-Boot SPL (`src/uboot/uboot/board/kendryte/common/k230_ota.c`) runs at every power-on:

1. Checks whether `preferred_slot` is bootable (state is `GOOD`, or state is `TRIAL` and `tries_left > 0`, and `rollback_index >= min_rollback_index`).
1. If `preferred_slot` is `TRIAL` and `tries_left == 0`, marks it as `BAD`, switches `preferred_slot` to the opposite slot, and boots the opposite slot with `OTA_BOOT_REASON_FALLBACK_TRIES (3)`.
1. Before booting a `TRIAL` slot, decrements `tries_left` and commits the metadata; if the commit I/O fails, refuses to boot that `TRIAL` slot to prevent an infinite reboot loop.
1. If image loading or verification fails: marks the `TRIAL` slot as `BAD` (retains `GOOD` for a `GOOD` slot to withstand transient read errors), then falls back to booting the opposite slot in a clean context and sets `OTA_BOOT_REASON_FALLBACK_LOAD_ERR (2)`.
1. Passes `booted_slot`, `slot_state`, `boot_reason`, `tries_left`, `wdt0_armed`, `wdt_timeout_sec`, `fw_version`, and `fw_ver_str` to RT-Smart through `ATAG_K230_OTA` (`0x54410004`).

### `WDT0` Trial-Boot Watchdog Protection

1. **SPL stage (CPU0)**: When booting in A/B `TRIAL` mode (or entering FS-only trial boot on `fs_slot` with `wdt_enable == 1`), SPL configures hardware `WDT0` (`0x91106000`) in reset mode before releasing CPU1, with a timeout of `wdt_timeout_sec` (default `30 s`, minimum `10 s`).
1. **RT-Smart kernel stage (`/dev/ota`)**: If `ATAG_K230_OTA` indicates that the current boot is an A/B `TRIAL` or FS-only trial boot (`OTA_ATAG_FS_TRIAL`), `/dev/ota` starts the kernel trial-boot daemon timer and regularly services the watchdog within `CONFIG_OTA_CONFIRM_TIMEOUT_SEC` (default `120 s`, range `30`–`3600 s`):
   - If the kernel hangs or panics, hardware `WDT0` times out and resets the SoC.
   - If userspace does not confirm the boot before the deadline, the daemon timer triggers an SoC reset; SPL decrements `tries_left` (or `fs_tries_left`), and automatically rolls back after exhausting the default 3 attempts.
   - When the application calls the confirmation interface (`OTA_IOC_CONFIRM_BOOT` / `k230_ota_confirm_boot()` / `ota_confirm`), the A/B `TRIAL` slot becomes `GOOD`, `min_rollback_index` is raised to `max(min_rollback_index, slot.rollback_index)`, `OTA_GFLAG_FS_REVERT` and (when `fs_slot == booted_slot`) `OTA_GFLAG_FS_TRIAL` are cleared, and the trial-boot daemon timer is stopped and `WDT0` is disabled.
   - When the current slot is an unconfirmed A/B `TRIAL`, an active FS-only trial boot (`FS_TRIAL_BOOT`), or a manual rollback awaiting reboot, initiating a new OTA session is rejected with `K230_OTA_ERR_NOT_CONFIRMED (-16)`.
1. **Application confirmation and boot recovery policy**:
   - **RT-Smart pure C applications**: The kernel **does not** automatically confirm trial boots. When an overwrite log exists under `/sdcard|/data|/bin/.ota/` or SPL requests a fallback, the kernel automatically runs `CONFIG_OTA_FS_RECOVER_CMD` before `CONFIG_RTT_AUTO_EXEC_CMD` (by default, `/sdcard/app/examples/peripheral/ota.elf fs-recover` when the `ota` example is enabled). The application must proactively call `k230_ota_confirm_boot()` after completing its own health checks (or run `ota.elf confirm`; the MSH `ota_confirm` only updates the metadata, and the FS backup is left for cleanup during the next recovery), otherwise the system automatically rolls back after 3 trial-boot timeouts.
   - **CanMV MicroPython firmware**: `CONFIG_OTA_AUTO_CONFIRM=y` is enabled by default. At startup, `canmv` first executes `k230_ota_fs_recover()` once before the serial/IDE thread and `boot.py`. When in an A/B `TRIAL` or `FS_TRIAL_BOOT` and `boot.py` completes normally (or no `boot.py` exists), it automatically calls `k230_ota_confirm_boot()`. If `boot.py` raises an exception, fails to load, or is skipped or interrupted due to an IDE connection/Ctrl-C, the trial boot remains unconfirmed; an FS-only update installed by `boot.py` during this boot must wait for its own trial boot before confirmation. After disabling this option, a Python script can independently confirm the boot via `ota.confirm()`.
1. **FS-Only trial boot and automatic fallback**: After an FS-only package in rollback mode (without `--fs-low-space`) is committed, `/dev/ota` sets `OTA_GFLAG_FS_TRIAL`, sets `fs_tries_left` and `fs_slot`, and keeps the current firmware slot as `GOOD`. When rebooting into `fs_slot`, SPL decrements `fs_tries_left`, enables `WDT0`, and sets `OTA_ATAG_FS_TRIAL`; if retries are exhausted without confirmation, SPL clears `OTA_GFLAG_FS_TRIAL`, sets `OTA_GFLAG_FS_REVERT` / `OTA_ATAG_FS_REVERT`, and boots the original `GOOD` slot without enabling `WDT0`. `k230_ota_fs_recover()` then restores `.ota/backup/` and clears the flag through `OTA_IOC_FS_REVERT_DONE`. As long as an unconfirmed/unsettled FS-only trial boot exists on any mounted root, any new package containing an overwrite of the **same mounted root** is rejected during the staging phase with `K230_OTA_ERR_BUSY (-2)` (protecting the existing backup from being corrupted by an unverified new package); A/B commits not involving an overwrite of the same root clear `OTA_GFLAG_FS_TRIAL`. Cross-process overwrite operations are serialized through `OTA_IOC_FS_LOCK`.

---

## Upgrade Package Format (`.kota` v2) and Security Model

### `.kota` v2 Container Structure

A `.kota` v2 upgrade package consists of a fixed **4096-byte** `struct kota_hdr` (magic number `'KOTA'`, `format_version = 2`) and component payloads aligned to 4 KiB:

- Bytes `[0..255]`: package-level metadata (`chip_info`, `board_info`, `hw_rev_min/max`, `fw_version`, `rollback_index`, `fw_ver_str`, `flags`, `comp_count`, `total_pkg_size`).
- Bytes `[256..2303]`: up to 16 component entries `comps[16]` (128 bytes each: name, `comp_type`, `payload_offset`, `payload_size`, `uncompressed_size`, `sha256[32]`).
- Bytes `[2304..2567]`: `sig_algo`, `sig_len`, `signature[256]`. The digital signature covers bytes `[0..2311]` (including `sig_algo` and `sig_len`).
- Bytes `[4092..4095]`: `header_crc32` (IEEE CRC32 covering `[0..4091]`).

> Compatibility: `/dev/ota` remains compatible with legacy `.kdimg` image streaming writes, but `.kota` v2 is recommended in production environments for signature verification, rollback prevention, board-type matching, and multi-component support.

### Supported Component Types

| `comp_type` | Target | Write and Restore Mechanism |
| --- | --- | --- |
| `KOTA_COMP_AB_RAW` (`1`) | `rtt`, `rtapp`, `bin` (when the TOC contains `bin_a`/`bin_b`; SPI NOR/NAND supports read-only CROMFS generation via `--bin-dir`/`--mkcromfs`) | Writes to the inactive slot (`<name>_a` or `<name>_b`), and performs SHA-256 verification by reading back from flash before committing metadata. For `bin` on SPI flash, the `"CROMFSMG"` magic number is verified before erasure (`gen_ota_pkg.py` writes the `bin` payload first), and the kernel must have `RT_USING_DFS_CROMFS` enabled. |
| `KOTA_COMP_FS_BUNDLE` (`2`) | `fs:/sdcard/...`, `fs:/data/...`, `fs:/bin/...` (`KFS1` archive, containing `KFS1_FLAG_DELETE` and `KFS1_FLAG_GZIP`) | Unpacks in user space (`libk230_ota`) and verifies the SHA-256 of each file, supporting streaming RFC 1951/1952 gunzip and skipping unchanged files. Rollback mode performs `statfs()` preflight checks and `.ota/.reserve` reservations: A/B+FS overwrites remain `STAGED` until the target slot is first booted (`K230_OTA_RESULT_FLAG_FS_STAGED` is set), while FS-only overwrites take effect immediately and enable the FS trial boot. The optional `--fs-low-space` stages data in memory (up to 32 MiB) and writes it in place without retaining `.ota/backup`. |
| `KOTA_COMP_SPL` (`3`) | `spl_a` + `spl_b` (or legacy single `spl`) | Requires the `ALLOW_SPL` flag to be explicitly enabled. The data is first staged in RAM and the target media magic number is verified (plaintext `K230` for eMMC/SD, byte-swapped `032K` for SPI NOR/NAND), with a **simultaneous** comparison against `spl_a` and `spl_b` (skip only if both match; if either is corrupted or differs, perform repair/upgrade), rewriting only inconsistent copies and verifying SHA-256 by reading back, with priority given to writing the non-bootable copy (when both copies are valid, write `spl_b` first, followed by `spl_a`). |

### Two-Layer Security Verification Model

1. **OTA upgrade-stage verification (`ota_verify.c`)**:
   - Verifies the manifest CRC32, chip/board identifiers (`chip_info`, `board_info`), and rollback-prevention constraints (`rollback_index >= min_rollback_index`).
   - Verifies asymmetric signatures using the K230 hardware PUFS engine:
     - `ECDSA-P256`: 64-byte public key (`x[32] || y[32]`), 64-byte signature (`r[32] || s[32]`).
     - `RSA-2048-PSS`: 260-byte public key (`n[256] || e_le32`), 256-byte signature.
     - `SM2`: 64-byte public key (`x[32] || y[32]`), 64-byte signature (`r[32] || s[32]`). `tools/gen_ota_pkg.py` and the device-side PUFS signature verification both use the fixed 16-byte SM2 user ID `1234567812345678`; external SM2 signing tools must use the same ID, or signature verification will fail.
   - **Public key source and one-shot latch**: Supports build-time embedding (`CONFIG_OTA_PUBKEY_FILE` + `CONFIG_OTA_PUBKEY_ALGO_*`) or runtime injection via `OTA_IOC_SET_PUBKEY`. The public key can be latched only once within a single boot cycle and cannot be cleared or replaced (repeated configuration returns `K230_OTA_ERR_BUSY`); once a public key is installed, the system unconditionally rejects unsigned upgrade packages even if the caller does not pass `REQUIRE_SIG`.
   - All regions written to Flash/MMC undergo read-back SHA-256 verification before `ota_meta_v2` is committed.
1. **Boot-stage verification (SPL)**: The existing K230 OTP Secure Boot (`AES-GCM + RSA2048` / `SM4 + SM2`) continues to operate independently on every boot.

---

## Build Configuration and Upgrade Package Creation

### Kconfig Options

Run `make menuconfig` in the SDK root directory and enter the `OTA v2 (A/B update) Configuration` menu:

| Kconfig Option | Default Value | Description |
| --- | --- | --- |
| `CONFIG_OTA_CONFIRM_TIMEOUT_SEC` | `120` (range `30..3600`) | Trial-boot confirmation timeout (seconds); failure to confirm before the timeout triggers reboot counting and automatic rollback |
| `CONFIG_OTA_AUTO_CONFIRM` | `y` for CanMV, `n` for RT-Smart only | Automatically confirms A/B and FS-only trial boots after CanMV MicroPython starts and `boot.py` raises no exceptions |
| `CONFIG_OTA_FS_RECOVER_CMD` | `/sdcard/app/examples/peripheral/ota.elf fs-recover` for RT-Smart only when it includes the `ota` example; otherwise `""` | Startup recovery command executed before `CONFIG_RTT_AUTO_EXEC_CMD` when an overwrite log or FS rollback request exists |
| `CONFIG_OTA_REQUIRE_SIGNATURE` | `n` | Mandatory rejection of unsigned OTA upgrade packages |
| `CONFIG_OTA_PUBKEY_FILE` | `""` | Path to the raw binary public key file built into the kernel (exported by `gen_ota_pkg.py --export-pubkey-bin`) |
| `CONFIG_OTA_PUBKEY_ALGO_*` | `ECDSA_P256` | Public key and package signing algorithm: `ECDSA_P256` / `RSA2048_PSS` / `SM2` |
| `CONFIG_OTA_PKG_INCLUDE_SPL` | `n` | Whether to include the SPL image when automatically packaging `.kota` |
| `CONFIG_OTA_PKG_ROLLBACK_INDEX` | `0` | Anti-rollback version number for automatically packaged `.kota` |
| `CONFIG_OTA_PKG_SIGN_KEY` | `""` | Path to the PEM private key used when automatically packaging `.kota` (supports `ECDSA-P256`, `RSA-2048-PSS`, and `SM2`) |

After the SDK completes the full build, the build script `tools/gen_image.sh` automatically generates the OTA v2 upgrade package for the corresponding board at `output/<defconfig>/<image_name>_ota.kota`. The default version number is generated in UTC as `YYMMDDHHMM` and can be overridden through the `OTA_FW_VERSION` environment variable.

> **Production signing policy and private key storage**: Production OTA releases must configure `CONFIG_OTA_PKG_SIGN_KEY` along with matching `CONFIG_OTA_PUBKEY_FILE` and `CONFIG_OTA_PUBKEY_ALGO_*`; explicitly enabling `CONFIG_OTA_REQUIRE_SIGNATURE=y` is recommended. The default configuration produces an **unsigned** `.kota` for development and debugging. The PEM private key must be stored outside the SDK workspace (in CI environments, it should be injected through a secret); when `CONFIG_OTA_PKG_SIGN_KEY` resolves to a location inside the SDK workspace, `tools/gen_image.sh` outputs a warning. The public key built into the kernel must be in the raw binary format exported by `--export-pubkey-bin` (ECDSA-P256 / SM2: 64-byte `x||y`; RSA-2048-PSS: 260-byte `n||e_le32`). The tag release process uploads the `.img.gz` image rather than the `.kota`, so the signing policy should be confirmed separately before distributing OTA upgrade packages.

### Manual Packaging and Signature Verification with `tools/gen_ota_pkg.py`

#### 1. Generate a Key Pair Outside the SDK Workspace (Examples: ECDSA-P256, RSA-2048-PSS, and SM2)

```shell
umask 077
mkdir -p "$HOME/ota-keys"

# ECDSA-P256
openssl ecparam -name prime256v1 -genkey -noout -out "$HOME/ota-keys/ota_ec.pem"

# Or RSA-2048
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out "$HOME/ota-keys/ota_rsa.pem"

# Or SM2
openssl genpkey -algorithm SM2 -out "$HOME/ota-keys/ota_sm2.pem"
```

#### 2. Generate a Signed Upgrade Package and Export the Raw PUFS Public Key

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

> When using the Chinese national cryptographic standard SM2 signature (`--sign-algo sm2`), the packaging tool and device-side PUFS signature verification both use the fixed 16-byte user ID `1234567812345678`. External SM2 signing tools must use the same ID.

Common parameter descriptions:

- `--spl <path>`: Optional; packages the SPL image (`fn_u-boot-spl.bin` for eMMC/SD; `swap_fn_u-boot-spl.bin` for SPI NOR/NAND).
- `--bin-image <path>`: Optional; packages an image for the A/B `bin_a`/`bin_b` partitions (FAT or CROMFS).
- `--bin-dir <dir>` / `--mkcromfs <dir>`: Packages a directory as a read-only RT-Smart CROMFS image for A/B `/bin` (applicable to SPI NOR/NAND; eMMC/SD is supported only when the kernel enables `RT_USING_DFS_CROMFS`).
- `--fs-overlay <MOUNT=LOCAL_DIR>`: May be specified repeatedly; packages a local directory as a `KFS1` filesystem overlay, supporting `/sdcard`, `/data`, `/bin`, and their subdirectories.
- `--fs-delete <MOUNT:REL_PATH>`: May be specified repeatedly; adds a file deletion entry (`KFS1_FLAG_DELETE`). During an upgrade, deletion occurs before writing; during rollback, writes are restored before deletions.
- `--fs-compress`: Enables gzip compression for compressible `KFS1` overlay entries (`KFS1_FLAG_GZIP`).
- `--require-ab-pair`: Requires the upgrade package to contain both `rtt` and `rtapp` (takes effect when the device does not pass `--allow-partial`).

#### 3. Verify Upgrade Package Integrity and Signatures

```shell
# Supports passing either a PEM public key or an exported .pub.bin public key
python3 tools/gen_ota_pkg.py --inspect release_v2.kota --pubkey ota_ec.pub.bin
```

---

## Kernel `/dev/ota` Driver, Storage Backends, and MSH Commands

### Storage Backends

| Media | Backend Implementation | Key Features |
| --- | --- | --- |
| eMMC / SD Card | `ota_storage_mmc.c` | Based on the `sd0` block device, supports unaligned RMW and `RT_DEVICE_CTRL_BLK_SYNC`, and is strictly limited to the `part_limit` boundaries |
| SPI NOR | `ota_storage_nor.c` | Supports programming and readback verification after 4 KiB / 64 KiB erasure |
| SPI NAND | `ota_storage_nand.c` | Bad-block skipping consistent with SPL semantics (erase/write/read), combined with segmented programming/reading to avoid controller FIFO anomalies; each `ota_meta` occupies 2 erase blocks to tolerate bad blocks |

### `/dev/ota` IOCTL Commands

| Command | Number | Function |
| --- | --- | --- |
| `OTA_IOC_GET_INFO` | `0x4F01` | Queries slot status, version number, `meta_seq`, ATAG/`WDT0` status, and boot medium |
| `OTA_IOC_BEGIN` | `0x4F02` | Starts an exclusive OTA session (passing in flags, `max_tries`, `wdt_timeout_sec`, and `total_size`) |
| `OTA_IOC_ABORT` | `0x4F03` | Aborts the active session without modifying `ota_meta_v2` |
| `OTA_IOC_VERIFY_COMMIT` | `0x4F04` | Verifies the written length and readback SHA-256, synchronizes storage, upgrades SPL as needed, and commits `ota_meta_v2` |
| `OTA_IOC_CONFIRM_BOOT` | `0x4F05` | Changes `TRIAL` to `GOOD`, increments `min_rollback_index`, and stops the `WDT0` watchdog |
| `OTA_IOC_ROLLBACK` | `0x4F06` | Marks the current slot as `BAD` and switches `preferred_slot` to the peer `GOOD` slot |
| `OTA_IOC_GET_PROGRESS` | `0x4F07` | Queries the current stage, number of bytes written, component progress, and `last_error` |
| `OTA_IOC_SET_PUBKEY` | `0x4F08` | Latches the signature-verification public key for the current boot |
| `OTA_IOC_REBOOT` | `0x4F09` | Flushes OTA storage and resets the SoC |
| `OTA_IOC_FS_LOCK` | `0x4F0A` | Acquires a PID-owned cross-process FS overlay lock (nonblocking `EBUSY`; automatically takes over stale locks left by exited processes) |
| `OTA_IOC_FS_UNLOCK` | `0x4F0B` | Releases the cross-process FS overlay lock (`EPERM` is returned to non-holders) |
| `OTA_IOC_FS_REVERT_DONE` | `0x4F0C` | Clears `OTA_GFLAG_FS_REVERT` and the ATAG rollback request after the backup is restored in user space |

> If an application closes `/dev/ota` without calling `OTA_IOC_VERIFY_COMMIT`, the driver automatically aborts the session and leaves `ota_meta_v2` unchanged.

### Built-in MSH Debug Commands

When `CONFIG_ENABLE_OTA=y` is enabled in the SDK, the RT-Smart serial console provides the following MSH commands (taking no extra arguments), controlled under `make rtsmart-menuconfig → K230 MSH commands → OTA and developer tests`:

- `ota_info` (`MSH_CMD_OTA_INFO`, enabled by default): Displays the current boot slot, ATAG/WDT0 status, metadata sequence number, and A/B slot status.
- `ota_confirm` (`MSH_CMD_OTA_CONFIRM`, disabled by default): Manually confirms the current `TRIAL` slot as `GOOD` and stops the trial-boot watchdog.
- `ota_rollback` (`MSH_CMD_OTA_ROLLBACK`, disabled by default): Manually marks the current slot as `BAD` and switches back to the peer `GOOD` slot (`reboot` takes effect afterward).

> When `MSH_CMD_OTA_CONFIRM` / `MSH_CMD_OTA_ROLLBACK` are not enabled, use the userspace CLI (`ota.elf confirm` / `ota.elf rollback`) or call `k230_ota_confirm_boot()` / `k230_ota_rollback()`. See the [MSH Built-In Command Guide](how_to_use_msh.md) for command selection details.

---

## Failure and Power-loss Recovery Guarantees

| Abnormal Scenario | System Recovery Behavior |
| --- | --- |
| HTTP(S) download interruption or power loss | `ota_client.elf` retains `.part`/`.state` (URL + `ETag`/`Last-Modified`) and resumes the download via `HTTP Range`; direct-to-stream mode with `--stream` also supports reconnection and resumption |
| Power loss during FS overlay activation or cleanup | Idempotently completes or rolls back based on `.ota/journal` + `.ota/stage` + `.ota/backup`; during cleanup, `.ota/journal` is first rewritten to `files=0`, and an interruption is automatically finalized during the next `k230_ota_fs_recover()` |
| Power loss while writing the non-active slot `rtt`/`rtapp` | Before erasing or writing, the target slot has already been marked as `EMPTY`; after reboot, SPL normally boots the original `GOOD` slot |
| Power loss while erasing or writing `ota_meta` | The ping-pong protocol writes only to the non-active copy, while the previous `seq - 1` copy remains complete and valid |
| Power loss during an SPL upgrade (`spl_a` + `spl_b`) | Only one copy is rewritten at any time, while the other remains bootable (the non-bootable copy is written first); BootROM automatically boots from the intact copy, and the next `--allow-spl` automatically repairs both copies |
| Truncated, tampered, or board-model-mismatched upgrade package, signature verification failure, or downgrade | Rejected before commit metadata is written, with no impact on the current slot |
| A/B `TRIAL` or FS-only trial boot hangs, crashes, or is not confirmed on time | `WDT0` or the trial-boot watchdog resets the SoC, and SPL decrements the attempt count; once exhausted, it rolls back to the `GOOD` slot (or sets `OTA_GFLAG_FS_REVERT`, and `k230_ota_fs_recover()` restores `.ota/backup/` before application startup) |
| Concurrent `/dev/ota` session opens or concurrent overlay operations | The second `OTA_IOC_BEGIN` returns `K230_OTA_ERR_BUSY (-2)`; cross-process overlay operations are serialized through `OTA_IOC_FS_LOCK` (returning `BUSY` on a 120 s timeout) |
| Bad blocks in the SPI NAND `ota_meta` or A/B partition | The driver automatically skips bad blocks according to partition boundaries; each half-region of `ota_meta` spans 2 erase blocks |

---

## Integration Recommendations and Related Documentation

1. **Boot Recovery and Health Confirmation**: After the RT-Smart application starts, it should first call `k230_ota_fs_recover()` to complete or roll back any pending filesystem overlay transactions; call `k230_ota_confirm_boot()` after the network and core business self-tests pass.
1. **Mandatory Signature Verification in Production**: When releasing firmware, compile the public key into the kernel using `CONFIG_OTA_PUBKEY_FILE` and enable `CONFIG_OTA_REQUIRE_SIGNATURE=y`; also use `CONFIG_OTA_PKG_ROLLBACK_INDEX` to prevent downgrades to versions with known security vulnerabilities.
1. **Use `--allow-spl` with Caution**: Include SPL in the upgrade package and enable `K230_OTA_FLAG_ALLOW_SPL` (`--allow-spl`) only when an SPL upgrade is genuinely required.
1. **Further References**:
   - C HAL API reference: [Firmware Upgrade (OTA) API Reference](../api_reference/peripheral/ota.md)
   - Local and HTTP(S) upgrade examples: [OTA Usage Examples](../app_develop_guide/peripheral/ota.md)
