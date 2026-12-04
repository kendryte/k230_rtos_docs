# Firmware Upgrade (OTA) API Reference

## Overview

K230 OTA v2 provides a user-space C HAL library (`libk230_ota`) that encapsulates the `/dev/ota` kernel driver and the `KFS1` filesystem incremental overlay engine. It supports power-loss-safe A/B dual-slot upgrades on **eMMC / SD card / SPI NOR / SPI NAND**, PUFS hardware signature verification, rollback prevention, dual-copy SPL upgrades, trial-boot confirmation, and automatic/manual rollback.

- User-space HAL header: `src/rtsmart/libs/rtsmart_hal/components/k230_ota/k230_ota.h`
- User-space HAL implementation: `src/rtsmart/libs/rtsmart_hal/components/k230_ota/` (`k230_ota.c`, `ota_fs_overlay.c`, `ota_gunzip.c`, `ota_sha256.c`)
- Kernel UAPI definitions: `src/rtsmart/rtsmart/kernel/bsp/maix3/components/ota/ota_uapi.h`
- Reference examples:
  - Local CLI tool: `src/rtsmart/examples/peripheral/ota/test_ota.c`
  - HTTP(S) resumable-download client: `src/rtsmart/examples/peripheral/ota_client/ota_client.c`

---

## Data Types and Constants

### Error Codes (`k230_ota_err_t`)

| Enumeration | Value | String (`k230_ota_err_str`) | Description |
| --- | --- | --- | --- |
| `K230_OTA_OK` | `0` | `"OK"` | Success |
| `K230_OTA_ERR_INVALID_ARG` | `-1` | `"INVALID_ARG"` | Invalid argument or missing required component |
| `K230_OTA_ERR_BUSY` | `-2` | `"BUSY"` | An active OTA session already exists, an unresolved FS-only trial boot exists at the same mount point, an FS rollback is pending, an unresolved FS overlay transaction exists, or the signature verification public key has already been locked in during this boot cycle |
| `K230_OTA_ERR_IO` | `-3` | `"IO_ERROR"` | Underlying storage or device I/O failure |
| `K230_OTA_ERR_BAD_MAGIC` | `-4` | `"BAD_MAGIC"` | Invalid upgrade package, CROMFS `bin`, or SPL magic value, including a media format mismatch |
| `K230_OTA_ERR_BAD_CRC` | `-5` | `"BAD_CRC"` | Header CRC32 verification failed |
| `K230_OTA_ERR_BAD_SIGNATURE` | `-6` | `"BAD_SIGNATURE"` | Missing signature, public key mismatch, or hardware PUFS verification failure |
| `K230_OTA_ERR_BOARD_MISMATCH` | `-7` | `"BOARD_MISMATCH"` | `chip_info` or `board_info` does not match the current hardware |
| `K230_OTA_ERR_ROLLBACK_DENY` | `-8` | `"ROLLBACK_DENIED"` | The upgrade package `rollback_index` is less than the device `min_rollback_index` |
| `K230_OTA_ERR_NO_SPACE` | `-9` | `"NO_SPACE"` | Insufficient partition capacity, insufficient writable filesystem space, or the low-space mode exceeds the 32 MiB memory limit |
| `K230_OTA_ERR_TRUNCATED` | `-10` | `"TRUNCATED_IMAGE"` | Upgrade package data is truncated or incomplete |
| `K230_OTA_ERR_SHA256` | `-11` | `"SHA256_MISMATCH"` | Flash readback or component SHA-256 verification mismatch |
| `K230_OTA_ERR_META_COMMIT` | `-12` | `"META_COMMIT_FAILED"` | Ping-pong commit of `ota_meta_v2` failed |
| `K230_OTA_ERR_NO_GOOD_PEER` | `-13` | `"NO_GOOD_PEER_SLOT"` | The peer slot is not `GOOD`, so rollback is impossible |
| `K230_OTA_ERR_NOT_STARTED` | `-14` | `"SESSION_NOT_STARTED"` | The session has not started or has already been closed |
| `K230_OTA_ERR_UNSUPPORTED` | `-15` | `"UNSUPPORTED_MEDIUM"` | Unsupported boot medium or operation |
| `K230_OTA_ERR_NOT_CONFIRMED` | `-16` | `"NOT_CONFIRMED"` | The currently running slot is an unconfirmed A/B `TRIAL` slot, an active FS-only trial boot, or has already been rolled back; confirmation, rollback, or reboot is required first |
| `K230_OTA_ERR_CANCELLED` | `-17` | `"CANCELLED"` | The progress callback returned a nonzero value and the session was aborted (returned by the HAL only) |
| `K230_OTA_ERR_FS_DEFERRED` | `-18` | `"FS_OVERLAY_DEFERRED"` | `k230_ota_confirm_boot()` refused confirmation because the FS overlay for the current slot has not yet been fully installed (returned by the HAL only) |

### Slot State, Boot Reason, Stage, and Signature Algorithms

```c
typedef enum {
    K230_OTA_SLOT_EMPTY = 0, /* Empty slot (or an interrupted upgrade preset to empty) */
    K230_OTA_SLOT_TRIAL = 1, /* Trial boot state pending confirmation */
    K230_OTA_SLOT_GOOD  = 2, /* Confirmed and usable */
    K230_OTA_SLOT_BAD   = 3, /* Trial boot failed or manually rolled back */
} k230_ota_slot_state_t;

typedef enum {
    K230_OTA_BOOT_NORMAL            = 0, /* Normal boot from the GOOD slot */
    K230_OTA_BOOT_TRIAL             = 1, /* Trial boot from the TRIAL slot */
    K230_OTA_BOOT_FALLBACK_LOAD_ERR = 2, /* Image loading failure triggered fallback */
    K230_OTA_BOOT_FALLBACK_TRIES    = 3, /* Trial boot attempts exhausted, triggering fallback */
    K230_OTA_BOOT_FACTORY_DEFAULT   = 4, /* Factory-default boot slot A when metadata is empty */
} k230_ota_boot_reason_t;

typedef enum {
    K230_OTA_STAGE_IDLE       = 0,
    K230_OTA_STAGE_HEADER     = 1,
    K230_OTA_STAGE_WRITING    = 2,
    K230_OTA_STAGE_VERIFYING  = 3,
    K230_OTA_STAGE_COMMITTING = 4,
    K230_OTA_STAGE_DONE       = 5,
    K230_OTA_STAGE_FAILED     = 6,
} k230_ota_stage_t;

typedef enum {
    K230_OTA_SIG_NONE        = 0,
    K230_OTA_SIG_ECDSA_P256  = 1, /* Public key 64 B (x||y) */
    K230_OTA_SIG_RSA2048_PSS = 2, /* Public key 260 B (n[256]||e_le32) */
    K230_OTA_SIG_SM2         = 3, /* Public key 64 B (x||y) */
} k230_ota_sig_algo_t;
```

### Option Flags, Status Flags, and Commit Result Flags

```c
/* k230_ota_opts_t.flags */
#define K230_OTA_FLAG_DISABLE_WDT   (1u << 0) /* Disable WDT0 protection during trial boot */
#define K230_OTA_FLAG_ALLOW_SPL     (1u << 1) /* Allow writing the SPL component in .kota */
#define K230_OTA_FLAG_ALLOW_PARTIAL (1u << 2) /* Allow partial upgrade packages without rtapp */
#define K230_OTA_FLAG_REQUIRE_SIG   (1u << 3) /* Mandatory rejection of unsigned .kota upgrade packages */
#define K230_OTA_FLAG_FS_LOW_SPACE  (1u << 4) /* HAL only: temporarily stage KFS1 overlay in memory (<= 32 MiB) and write in place without retaining .ota/backup */

/* k230_ota_info_t.fs_flags (FS-only trial boot and automatic rollback status) */
#define K230_OTA_INFO_FLAG_FS_TRIAL      (1u << 0) /* FS-only trial boot has been armed in metadata (pending reboot or running) */
#define K230_OTA_INFO_FLAG_FS_REVERT     (1u << 1) /* FS-only trial boot attempts exhausted or rolled back; files pending restoration */
#define K230_OTA_INFO_FLAG_FS_TRIAL_BOOT (1u << 2) /* This boot is an unconfirmed FS-only trial boot */

/* k230_ota_commit_result_t.flags */
#define K230_OTA_RESULT_FLAG_SPL_WRITTEN (1u << 0) /* SPL was written during this commit */
#define K230_OTA_RESULT_FLAG_SPL_SKIPPED (1u << 1) /* The SPL in the package differs from the current one, but ALLOW_SPL was not set, so it was skipped */
#define K230_OTA_RESULT_FLAG_LEGACY_META (1u << 2) /* Legacy SPL: only v1 metadata was written, with no trial-boot/rollback protection */
#define K230_OTA_RESULT_FLAG_FS_STAGED   (1u << 3) /* HAL: A/B+FS overlay has been staged and will be applied on the target slot's first boot */
```

### Core Structures

```c
typedef struct k230_ota_ctx k230_ota_t;

typedef struct {
    uint8_t  state;               /* k230_ota_slot_state_t */
    uint8_t  tries_left;          /* Remaining trial boot attempts */
    uint16_t flags;
    uint32_t fw_version;          /* Numeric version number */
    uint32_t rollback_index;      /* Rollback-prevention index */
    char     fw_ver_str[32];      /* Version string */
    uint8_t  manifest_sha256[32]; /* SHA-256 of this slot's .kota 4096 B header */
} k230_ota_slot_info_t;

typedef struct {
    uint8_t  booted_slot;         /* 0 = A, 1 = B */
    uint8_t  target_slot;         /* 1 - booted_slot */
    uint8_t  preferred_slot;      /* Preferred slot for the next boot */
    uint8_t  boot_reason;         /* k230_ota_boot_reason_t */
    uint8_t  wdt0_armed;          /* 1 indicates that trial-boot WDT0 protection is active */
    uint8_t  atag_valid;          /* 1 indicates that booted_slot comes from ATAG_K230_OTA */
    uint8_t  boot_medium;         /* 0=NOR, 1=NAND, 2=eMMC, 3=SD */
    uint8_t  legacy_spl;          /* 1 indicates that the current SPL predates OTA v2 */
    uint16_t wdt_timeout_sec;     /* WDT0 timeout in seconds */
    uint16_t fs_flags;            /* K230_OTA_INFO_FLAG_FS_* */
    uint32_t min_rollback_index;  /* Minimum rollback_index currently allowed on the device */
    uint64_t meta_seq;            /* Monotonic sequence number for ping-pong metadata */
    k230_ota_slot_info_t slots[2];
} k230_ota_info_t;

typedef struct {
    uint32_t flags;               /* Combination of K230_OTA_FLAG_* */
    uint8_t  max_tries;           /* 0 indicates the default of 3 attempts */
    uint8_t  reserved0;
    uint16_t wdt_timeout_sec;     /* 0 indicates the default of 30 s; otherwise, at least 10 s */
    uint64_t total_size;          /* Optional total upgrade package size in bytes (use 0 if unknown) */
    char     fw_ver_str[32];      /* Optional version string override */
} k230_ota_opts_t;

typedef struct {
    uint32_t stage;               /* k230_ota_stage_t */
    int32_t  last_error;          /* k230_ota_err_t */
    uint64_t bytes_received;
    uint64_t total_size;
    uint64_t rtt_written;
    uint64_t rtt_total;
    uint64_t rtapp_written;
    uint64_t rtapp_total;
    uint8_t  target_slot;
    uint8_t  reserved[7];
} k230_ota_progress_t;

typedef struct {
    int32_t  error;               /* k230_ota_err_t */
    uint32_t new_fw_version;
    uint8_t  target_slot;         /* 0 = A, 1 = B */
    uint8_t  flags;               /* K230_OTA_RESULT_FLAG_* */
    uint8_t  reserved[2];
} k230_ota_commit_result_t;

/* Return 0 to continue; a nonzero return aborts the session and returns K230_OTA_ERR_CANCELLED */
typedef int (*k230_ota_progress_cb_t)(const k230_ota_progress_t *prog, void *user_data);
```

---

## Status Query, Boot Confirmation, and Security Interfaces

### `k230_ota_get_info`

Reads the current OTA status, ATAG/`WDT0` information, metadata serial number, and detailed information for both A/B slots.

```c
k230_ota_err_t k230_ota_get_info(k230_ota_info_t *info);
```

- **Parameters**: `info` (output) — pointer to the structure that receives OTA status information.
- **Return value**: Returns `K230_OTA_OK` on success and a negative error code on failure.

### `k230_ota_confirm_boot`

Confirms the currently booting slot in the A/B `TRIAL` state as `GOOD`, or confirms the FS-only trial boot on the current slot (if it is already `GOOD` and no trial boot is in progress, it safely returns idempotently without canceling a newly committed A/B update pending reboot), advances `min_rollback_index`, stops the kernel `WDT0` trial-boot watchdog, and cleans up the `KFS1` filesystem overlay backup corresponding to the current slot.

```c
k230_ota_err_t k230_ota_confirm_boot(void);
```

- **Note**: RT-Smart pure C firmware does not automatically confirm trial boots. The application must complete its self-check and call this interface within `CONFIG_OTA_CONFIRM_TIMEOUT_SEC` (default: `120 s`); otherwise, after 3 failed trial boots, SPL automatically rolls back. This interface first performs a `k230_ota_fs_recover()` call (processing any pending FS rollback).
- **Return value**: Returns `K230_OTA_OK` on success; if the FS overlay on the current slot has still not been completely installed, it does not confirm the boot and returns `K230_OTA_ERR_FS_DEFERRED`; if the current slot has already been rolled back (`BAD`), it returns `K230_OTA_ERR_NOT_CONFIRMED`; other errors return the corresponding negative value.

### `k230_ota_rollback`

Marks the current boot slot as `BAD`, switches `preferred_slot` to the peer slot in the `GOOD` state, and rolls back the `KFS1` filesystem overlay applied by the slot being abandoned. If the current slot is a `GOOD` slot undergoing an FS-only trial boot, the files from that update are directly restored from `.ota/backup/` and the FS trial-boot marker is cleared, without switching A/B slots (this also works when the peer slot is `EMPTY`).

```c
k230_ota_err_t k230_ota_rollback(void);
```

- **Return value**: Returns `K230_OTA_OK` on success; when performing an A/B rollback, if the peer slot is not `GOOD`, it returns `K230_OTA_ERR_NO_GOOD_PEER`.

### `k230_ota_reboot`

Flushes the OTA storage cache and resets the SoC (via `OTA_IOC_REBOOT`). Under normal circumstances, it does not return.

```c
k230_ota_err_t k230_ota_reboot(void);
```

### `k230_ota_set_pubkey` / `k230_ota_set_pubkey_file`

Installs the raw binary public key used by the kernel to verify `.kota` signatures at runtime (exported by `tools/gen_ota_pkg.py --export-pubkey-bin`).

```c
k230_ota_err_t k230_ota_set_pubkey(k230_ota_sig_algo_t algo, const void *key_data, size_t key_len);
k230_ota_err_t k230_ota_set_pubkey_file(k230_ota_sig_algo_t algo, const char *pubkey_path);
```

- **Single-installation locking rule**: A public key may only be installed once per boot cycle. If the kernel already has a built-in public key through `CONFIG_OTA_PUBKEY_FILE`, or this interface has already been called, subsequent calls return `K230_OTA_ERR_BUSY`. Clearing the public key is not permitted (passing `K230_OTA_SIG_NONE` or an empty key returns `K230_OTA_ERR_INVALID_ARG`). After the public key is installed, unsigned upgrade packages are unconditionally rejected.

### `k230_ota_fs_recover`

Activates incremental `KFS1` filesystem overlays and performs crash recovery: applies deferred A/B overlays on the first boot of a new slot, completes or rolls back unfinished overlay transactions under `<mount>/.ota/` for `/sdcard`, `/data`, and `/bin`, handles failed FS-only rollback requests (`OTA_GFLAG_FS_REVERT`), and cleans up settled FS-only logs. Internally, it serializes access across processes through `OTA_IOC_FS_LOCK`; it is idempotent and has extremely low overhead when there are no logs.

```c
k230_ota_err_t k230_ota_fs_recover(void);
```

- **When to call**: It is recommended to call this interface once early in application startup, before accessing business files at mounted locations (the CanMV runtime automatically calls it before `boot.py`; a pure RT-Smart image automatically runs `CONFIG_OTA_FS_RECOVER_CMD` before `CONFIG_RTT_AUTO_EXEC_CMD` when overlay logs or rollback flags are present).
- *Note*: `k230_ota_restore_fs_backups()` is deprecated and is handled internally by `k230_ota_rollback()`.

---

## Streaming OTA Session Interface

Suitable for network streaming downloads (such as `ota_client.elf --stream`) or custom chunked reading scenarios. During streaming writes, `KOTA_COMP_FS_BUNDLE` is automatically unpacked and verified in user space; at `k230_ota_commit()`, A/B rollback-mode overwrites remain `STAGED` until the target slot is first booted and applied (with `K230_OTA_RESULT_FLAG_FS_STAGED` also set in `res->flags`), while FS-only and `K230_OTA_FLAG_FS_LOW_SPACE` overwrites take effect immediately.

### `k230_ota_begin`

```c
k230_ota_t *k230_ota_begin(const k230_ota_opts_t *opts, k230_ota_err_t *err);
```

- **Parameters**: `opts` may be `NULL` (to use the default configuration); `err` may be `NULL`, in which case no detailed error code is output on failure.
- **Behavior**: If a pending FS rollback exists, `k230_ota_fs_recover()` is run automatically first (if it cannot complete, its error is returned). If an unacknowledged/unsettled FS-only trial boot exists on a mounted root, a new overwrite package targeting the **same mounted root** is rejected and `K230_OTA_ERR_BUSY` is returned.
- **Return value**: Returns a session handle on success; returns `NULL` on failure (for example, `*err = K230_OTA_ERR_NOT_CONFIRMED` when there is an unacknowledged A/B or FS-only trial boot).

### `k230_ota_write`

```c
k230_ota_err_t k230_ota_write(k230_ota_t *ctx, const void *buf, size_t size);
```

Writes the upgrade package byte stream sequentially (supports `.kota` v2 and legacy `.kdimg`).

### `k230_ota_get_progress`

```c
k230_ota_err_t k230_ota_get_progress(k230_ota_t *ctx, k230_ota_progress_t *prog);
```

Queries the current upgrade stage, total number of bytes written, `rtt`/`rtapp` progress, and the latest error code.

### `k230_ota_commit`

```c
k230_ota_err_t k230_ota_commit(k230_ota_t *ctx, k230_ota_commit_result_t *res);
```

Triggers kernel-side data integrity validation, read-back SHA-256 verification, storage synchronization, updating the changed SPL copy as needed, committing `ota_meta_v2` (setting the target slot to `TRIAL`, or arming `OTA_GFLAG_FS_TRIAL` for rollback-mode FS-only updates), and keeping A/B overwrites `STAGED` (setting `K230_OTA_RESULT_FLAG_FS_STAGED`) or immediately applying FS-only / low-space overwrites.

- **Return value**: Returns `K230_OTA_OK` on success; returns `K230_OTA_ERR_BUSY` if a pending FS rollback occurred during the session and invalidated it (a new session must be initiated and the data retransmitted after calling `k230_ota_abort()` and `k230_ota_fs_recover()`); other negative values indicate failure, with the active slot left unmodified.

### `k230_ota_abort`

```c
void k230_ota_abort(k230_ota_t *ctx);
```

Aborts an uncommitted session and releases `ctx`. **Regardless of whether `k230_ota_commit()` succeeds or fails, this function must be called afterward to release the handle.**

---

## One-Stop File Installation and Auxiliary Interface

### `k230_ota_apply_file`

Encapsulates the complete flow of “opening the file → `begin` → chunked `write` and progress callback according to `chunk_size` → `commit` → `abort`”.

```c
k230_ota_err_t k230_ota_apply_file(const char *image_path,
                                   size_t chunk_size,
                                   const k230_ota_opts_t *opts,
                                   k230_ota_progress_cb_t cb,
                                   void *user_data,
                                   k230_ota_commit_result_t *res);
```

- **Parameters**:
  - `image_path`: Path to the `.kota` (or `.kdimg`) file.
  - `chunk_size`: Chunk read size (`64 * 1024` is recommended; the default value is used when `0` is passed).
  - `opts`: Optional configuration (may be `NULL`).
  - `cb` / `user_data`: Optional progress callback and user context (may be `NULL`); a nonzero return value from the callback aborts the upgrade and returns `K230_OTA_ERR_CANCELLED`.
  - `res`: Optional output commit result (may be `NULL`).

### `k230_ota_err_str` / `k230_ota_slot_state_str`

```c
const char *k230_ota_err_str(k230_ota_err_t err);
const char *k230_ota_slot_state_str(uint8_t state);
```

Converts an error code or slot state into a human-readable string.

---

## Legacy v1 Compatibility Interface

To keep historical code compilable, `k230_ota.h` still retains the following v1 compatibility wrappers. New projects should use the OTA v2 interface described above:

```c
k230_ota_t *k230_ota_create(void);
int         k230_ota_update(k230_ota_t *ctx, const void *buf, size_t size);
void        k230_ota_destroy(k230_ota_t *ctx);
int         k230_ota_write_file(const char *image_path, size_t chunk_size);
```

> `k230_ota_destroy()` automatically calls `k230_ota_commit()` before releasing the session when data has been written and no write error has occurred.

---

## Recommended Invocation Flow and Examples

### 1. Startup Phase (Recovery and Health Confirmation)

```c
#include "k230_ota.h"
#include <stdio.h>

void app_startup_ota_check(void)
{
    /* 1. First recover any interrupted KFS1 filesystem overlay transaction */
    k230_ota_fs_recover();

    /* 2. Perform the application's own health checks (peripherals, network, critical services, etc.) */
    /* ... self_check() ... */

    /* 3. If currently in A/B TRIAL or FS-only trial boot state, confirm that the current slot is GOOD */
    k230_ota_info_t info;
    if (k230_ota_get_info(&info) == K230_OTA_OK) {
        uint8_t booted = info.booted_slot & 1;
        if (info.slots[booted].state == K230_OTA_SLOT_TRIAL ||
            (info.fs_flags & K230_OTA_INFO_FLAG_FS_TRIAL_BOOT)) {
            k230_ota_err_t err = k230_ota_confirm_boot();
            printf("confirm boot slot %c: %s\n", booted ? 'B' : 'A', k230_ota_err_str(err));
        }
    }
}
```

### 2. Upgrade Phase (Install the Signed `.kota` and Reboot)

```c
#include "k230_ota.h"
#include <stdio.h>
#include <string.h>

static int on_progress(const k230_ota_progress_t *p, void *arg)
{
    (void)arg;
    if (p->total_size > 0) {
        int pct = (int)((p->bytes_received * 100ULL) / p->total_size);
        printf("OTA stage=%u progress=%d%%\n", p->stage, pct);
    }
    return 0;
}

int run_signed_ota(const char *pubkey_path, const char *pkg_path)
{
    k230_ota_err_t err;

    /* If the kernel was not built with an embedded public key, the runtime public key can be latched once here */
    err = k230_ota_set_pubkey_file(K230_OTA_SIG_ECDSA_P256, pubkey_path);
    if (err != K230_OTA_OK && err != K230_OTA_ERR_BUSY)
        return -1;

    k230_ota_opts_t opts;
    memset(&opts, 0, sizeof(opts));
    opts.flags = K230_OTA_FLAG_REQUIRE_SIG;

    k230_ota_commit_result_t res;
    err = k230_ota_apply_file(pkg_path, 64 * 1024, &opts, on_progress, NULL, &res);
    if (err != K230_OTA_OK) {
        fprintf(stderr, "OTA failed: %s (%d)\n", k230_ota_err_str(err), err);
        return -1;
    }

    if (res.flags & K230_OTA_RESULT_FLAG_FS_STAGED)
        printf("FS overlay staged; will be applied on first boot of slot %c\n",
               res.target_slot ? 'B' : 'A');
    printf("Committed to slot %c (fw_version=%u), rebooting...\n",
           res.target_slot ? 'B' : 'A', res.new_fw_version);
    k230_ota_reboot();
    return 0;
}
```

---

## Notes

1. OTA v2 supports power-loss-safe recovery, but it is still recommended to use `k230_ota_reboot()` to flush storage after the commit is complete and then reset.
1. When the currently running slot is in the unconfirmed `TRIAL` state, starting OTA again returns `K230_OTA_ERR_NOT_CONFIRMED (-16)`. Please confirm or roll back first.
1. For network downloads and resumable transfers, refer to `ota_client.elf` in the [NetMgmt API documentation](./netmgmt.md) and [OTA usage example](../../app_develop_guide/peripheral/ota.md).
1. For system architecture and partition layout, see the [K230 OTA v2 User Guide](../../advanced_development_guide/how_to_use_k230_ota.md).
