# 固件升级（OTA）API 参考

## 概述

K230 OTA v2 提供用户态 C HAL 库（`libk230_ota`），封装 `/dev/ota` 内核驱动与 `KFS1` 文件系统增量覆盖引擎，支持在 **eMMC / SD 卡 / SPI NOR / SPI NAND** 上进行掉电安全的 A/B 双槽升级、PUFS 硬件验签、防回滚、双副本 SPL 升级、试启动确认与自动/手动回滚。

- 用户态 HAL 头文件：`src/rtsmart/libs/rtsmart_hal/components/k230_ota/k230_ota.h`
- 用户态 HAL 实现：`src/rtsmart/libs/rtsmart_hal/components/k230_ota/`（`k230_ota.c`、`ota_fs_overlay.c`、`ota_gunzip.c`、`ota_sha256.c`）
- 内核 UAPI 定义：`src/rtsmart/rtsmart/kernel/bsp/maix3/components/ota/ota_uapi.h`
- 参考示例：
  - 本地 CLI 工具：`src/rtsmart/examples/peripheral/ota/test_ota.c`
  - HTTP(S) 断点续传客户端：`src/rtsmart/examples/peripheral/ota_client/ota_client.c`

---

## 数据类型与常量

### 错误码（`k230_ota_err_t`）

| 枚举值 | 数值 | 字符串（`k230_ota_err_str`） | 说明 |
| --- | --- | --- | --- |
| `K230_OTA_OK` | `0` | `"OK"` | 成功 |
| `K230_OTA_ERR_INVALID_ARG` | `-1` | `"INVALID_ARG"` | 参数非法或缺少必要组件 |
| `K230_OTA_ERR_BUSY` | `-2` | `"BUSY"` | 已有活动 OTA 会话、同挂载点存在未决 FS-only 试启动、存在待执行的 FS 回退、未决 FS 覆盖事务，或验签公钥已在本轮启动中锁存 |
| `K230_OTA_ERR_IO` | `-3` | `"IO_ERROR"` | 底层存储或设备 I/O 失败 |
| `K230_OTA_ERR_BAD_MAGIC` | `-4` | `"BAD_MAGIC"` | 升级包、CROMFS `bin` 或 SPL 魔数不合法（含介质格式不匹配） |
| `K230_OTA_ERR_BAD_CRC` | `-5` | `"BAD_CRC"` | 头部 CRC32 校验失败 |
| `K230_OTA_ERR_BAD_SIGNATURE` | `-6` | `"BAD_SIGNATURE"` | 缺少签名、公钥不匹配或硬件 PUFS 验签失败 |
| `K230_OTA_ERR_BOARD_MISMATCH` | `-7` | `"BOARD_MISMATCH"` | `chip_info` 或 `board_info` 与当前硬件不匹配 |
| `K230_OTA_ERR_ROLLBACK_DENY` | `-8` | `"ROLLBACK_DENIED"` | 升级包 `rollback_index` 小于设备 `min_rollback_index` |
| `K230_OTA_ERR_NO_SPACE` | `-9` | `"NO_SPACE"` | 分区容量不足、文件系统可写空间不足或低空间模式超出 32 MiB 内存上限 |
| `K230_OTA_ERR_TRUNCATED` | `-10` | `"TRUNCATED_IMAGE"` | 升级包数据截断或不完整 |
| `K230_OTA_ERR_SHA256` | `-11` | `"SHA256_MISMATCH"` | 闪存回读或组件 SHA-256 校验不匹配 |
| `K230_OTA_ERR_META_COMMIT` | `-12` | `"META_COMMIT_FAILED"` | `ota_meta_v2` 乒乓提交失败 |
| `K230_OTA_ERR_NO_GOOD_PEER` | `-13` | `"NO_GOOD_PEER_SLOT"` | 对端槽位不是 `GOOD`，无法回滚 |
| `K230_OTA_ERR_NOT_STARTED` | `-14` | `"SESSION_NOT_STARTED"` | 会话尚未开始或已关闭 |
| `K230_OTA_ERR_UNSUPPORTED` | `-15` | `"UNSUPPORTED_MEDIUM"` | 不支持的启动介质或操作 |
| `K230_OTA_ERR_NOT_CONFIRMED` | `-16` | `"NOT_CONFIRMED"` | 当前运行槽位处于未确认的 A/B `TRIAL`、活跃的 FS-only 试启动或已被回滚，需先确认、回滚或重启 |
| `K230_OTA_ERR_CANCELLED` | `-17` | `"CANCELLED"` | 进度回调返回非零值，已中止会话（仅 HAL 返回） |
| `K230_OTA_ERR_FS_DEFERRED` | `-18` | `"FS_OVERLAY_DEFERRED"` | `k230_ota_confirm_boot()` 因当前槽位的 FS 覆盖仍未完整安装而拒绝确认（仅 HAL 返回） |

### 槽位状态、启动原因、阶段与签名算法

```c
typedef enum {
    K230_OTA_SLOT_EMPTY = 0, /* 空槽位（或升级中断被预置为空） */
    K230_OTA_SLOT_TRIAL = 1, /* 待确认试启动状态 */
    K230_OTA_SLOT_GOOD  = 2, /* 已确认可用 */
    K230_OTA_SLOT_BAD   = 3, /* 试启动失败或已手动回滚 */
} k230_ota_slot_state_t;

typedef enum {
    K230_OTA_BOOT_NORMAL            = 0, /* 正常启动 GOOD 槽位 */
    K230_OTA_BOOT_TRIAL             = 1, /* 试启动 TRIAL 槽位 */
    K230_OTA_BOOT_FALLBACK_LOAD_ERR = 2, /* 镜像加载失败触发回退 */
    K230_OTA_BOOT_FALLBACK_TRIES    = 3, /* 试启动次数耗尽触发回退 */
    K230_OTA_BOOT_FACTORY_DEFAULT   = 4, /* 出厂空元数据默认启动槽位 A */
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
    K230_OTA_SIG_ECDSA_P256  = 1, /* 公钥 64 B (x||y) */
    K230_OTA_SIG_RSA2048_PSS = 2, /* 公钥 260 B (n[256]||e_le32) */
    K230_OTA_SIG_SM2         = 3, /* 公钥 64 B (x||y) */
} k230_ota_sig_algo_t;
```

### 选项标志、状态标志与提交结果标志

```c
/* k230_ota_opts_t.flags */
#define K230_OTA_FLAG_DISABLE_WDT   (1u << 0) /* 试启动时禁用 WDT0 保护 */
#define K230_OTA_FLAG_ALLOW_SPL     (1u << 1) /* 允许写入 .kota 中的 SPL 组件 */
#define K230_OTA_FLAG_ALLOW_PARTIAL (1u << 2) /* 允许不含 rtapp 的部分升级包 */
#define K230_OTA_FLAG_REQUIRE_SIG   (1u << 3) /* 强制拒绝未签名的 .kota 升级包 */
#define K230_OTA_FLAG_FS_LOW_SPACE  (1u << 4) /* 仅 HAL：内存暂存 KFS1 覆盖（<= 32 MiB）并就地写入、不保留 .ota/backup */

/* k230_ota_info_t.fs_flags（FS-only 试启动与自动回退状态） */
#define K230_OTA_INFO_FLAG_FS_TRIAL      (1u << 0) /* 元数据中已布防 FS-only 试启动（待重启或运行中） */
#define K230_OTA_INFO_FLAG_FS_REVERT     (1u << 1) /* FS-only 试启动耗尽或已回滚，待还原文件 */
#define K230_OTA_INFO_FLAG_FS_TRIAL_BOOT (1u << 2) /* 本次启动为未确认的 FS-only 试启动 */

/* k230_ota_commit_result_t.flags */
#define K230_OTA_RESULT_FLAG_SPL_WRITTEN (1u << 0) /* 本次提交写入了 SPL */
#define K230_OTA_RESULT_FLAG_SPL_SKIPPED (1u << 1) /* 包内 SPL 与当前不同但未设 ALLOW_SPL，已跳过 */
#define K230_OTA_RESULT_FLAG_LEGACY_META (1u << 2) /* 旧版 SPL，仅写入 v1 元数据，无试启动/回滚保护 */
#define K230_OTA_RESULT_FLAG_FS_STAGED   (1u << 3) /* HAL：A/B+FS 覆盖已暂存，将于目标槽位首次启动时应用 */
```

### 核心结构体

```c
typedef struct k230_ota_ctx k230_ota_t;

typedef struct {
    uint8_t  state;               /* k230_ota_slot_state_t */
    uint8_t  tries_left;          /* 剩余试启动次数 */
    uint16_t flags;
    uint32_t fw_version;          /* 数值版本号 */
    uint32_t rollback_index;      /* 防回滚索引 */
    char     fw_ver_str[32];      /* 版本字符串 */
    uint8_t  manifest_sha256[32]; /* 该槽位 .kota 4096 B 头部 SHA-256 */
} k230_ota_slot_info_t;

typedef struct {
    uint8_t  booted_slot;         /* 0 = A, 1 = B */
    uint8_t  target_slot;         /* 1 - booted_slot */
    uint8_t  preferred_slot;      /* 下次启动首选槽位 */
    uint8_t  boot_reason;         /* k230_ota_boot_reason_t */
    uint8_t  wdt0_armed;          /* 1 表示试启动 WDT0 保护激活 */
    uint8_t  atag_valid;          /* 1 表示 booted_slot 来自 ATAG_K230_OTA */
    uint8_t  boot_medium;         /* 0=NOR, 1=NAND, 2=eMMC, 3=SD */
    uint8_t  legacy_spl;          /* 1 表示当前 SPL 为 OTA v2 之前的旧版本 */
    uint16_t wdt_timeout_sec;     /* WDT0 超时秒数 */
    uint16_t fs_flags;            /* K230_OTA_INFO_FLAG_FS_* */
    uint32_t min_rollback_index;  /* 当前设备最低允许 rollback_index */
    uint64_t meta_seq;            /* 乒乓元数据单调序列号 */
    k230_ota_slot_info_t slots[2];
} k230_ota_info_t;

typedef struct {
    uint32_t flags;               /* K230_OTA_FLAG_* 组合 */
    uint8_t  max_tries;           /* 0 表示默认 3 次 */
    uint8_t  reserved0;
    uint16_t wdt_timeout_sec;     /* 0 表示默认 30 s；否则至少 10 s */
    uint64_t total_size;          /* 可选升级包总字节数（未知填 0） */
    char     fw_ver_str[32];      /* 可选版本字符串覆盖 */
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

/* 返回 0 继续，返回非零则中止会话并返回 K230_OTA_ERR_CANCELLED */
typedef int (*k230_ota_progress_cb_t)(const k230_ota_progress_t *prog, void *user_data);
```

---

## 状态查询、启动确认与安全接口

### `k230_ota_get_info`

读取当前 OTA 状态、ATAG/`WDT0` 信息、元数据序列号及 A/B 两个槽位的详细信息。

```c
k230_ota_err_t k230_ota_get_info(k230_ota_info_t *info);
```

- **参数**：`info`（输出）— 接收 OTA 状态信息的结构体指针。
- **返回值**：成功返回 `K230_OTA_OK`，失败返回负错误码。

### `k230_ota_confirm_boot`

将当前处于 A/B `TRIAL` 状态的启动槽位确认为 `GOOD`，或确认当前槽位上的 FS-only 试启动（若已是 `GOOD` 且无试启动则安全幂等返回，且不会取消已提交待重启的新 A/B 更新），提升 `min_rollback_index`，停止内核 `WDT0` 试启动守护，并清理当前槽位对应的 `KFS1` 文件系统覆盖备份。

```c
k230_ota_err_t k230_ota_confirm_boot(void);
```

- **注意**：RT-Smart 纯 C 固件不会自动确认试启动，应用必须在 `CONFIG_OTA_CONFIRM_TIMEOUT_SEC`（默认 `120 s`）内完成自检并调用本接口，否则 3 次试启动失败后 SPL 将自动回滚。本接口会先执行一次 `k230_ota_fs_recover()`（处理待执行的 FS 回退）。
- **返回值**：成功返回 `K230_OTA_OK`；若当前槽位的 FS 覆盖仍未完整安装则不确认并返回 `K230_OTA_ERR_FS_DEFERRED`；若当前槽位已被回滚（`BAD`）则返回 `K230_OTA_ERR_NOT_CONFIRMED`；其他错误返回对应负值。

### `k230_ota_rollback`

将当前启动槽位标记为 `BAD`，将 `preferred_slot` 切换为处于 `GOOD` 状态的对端槽位，并回退当前被放弃槽位所应用的 `KFS1` 文件系统覆盖。若当前在 `GOOD` 槽位上处于 FS-only 试启动，则直接从 `.ota/backup/` 还原该次更新的文件并清除 FS 试启动标记，不切换 A/B 槽位（对端槽位为 `EMPTY` 时同样可用）。

```c
k230_ota_err_t k230_ota_rollback(void);
```

- **返回值**：成功返回 `K230_OTA_OK`；执行 A/B 回滚时若对端槽位不是 `GOOD`，返回 `K230_OTA_ERR_NO_GOOD_PEER`。

### `k230_ota_reboot`

刷新 OTA 存储缓存并复位 SoC（通过 `OTA_IOC_REBOOT`）。正常情况下不会返回。

```c
k230_ota_err_t k230_ota_reboot(void);
```

### `k230_ota_set_pubkey` / `k230_ota_set_pubkey_file`

在运行时向内核安装用于验证 `.kota` 签名的原始二进制公钥（由 `tools/gen_ota_pkg.py --export-pubkey-bin` 导出）。

```c
k230_ota_err_t k230_ota_set_pubkey(k230_ota_sig_algo_t algo, const void *key_data, size_t key_len);
k230_ota_err_t k230_ota_set_pubkey_file(k230_ota_sig_algo_t algo, const char *pubkey_path);
```

- **单次锁定规则**：每次启动周期仅允许安装一次公钥；若内核已通过 `CONFIG_OTA_PUBKEY_FILE` 内置公钥，或此前已调用过本接口，重复调用返回 `K230_OTA_ERR_BUSY`。不允许清除公钥（传入 `K230_OTA_SIG_NONE` 或空密钥返回 `K230_OTA_ERR_INVALID_ARG`）。公钥安装后，未签名升级包会被无条件拒绝。

### `k230_ota_fs_recover`

执行 `KFS1` 文件系统增量覆盖的激活与崩溃恢复：在新槽位首次启动时应用延迟的 A/B 覆盖，完成或回退 `/sdcard`、`/data`、`/bin` 下 `<mount>/.ota/` 中尚未结束的覆盖事务，处理失败的 FS-only 回退请求（`OTA_GFLAG_FS_REVERT`），并清理已结算的 FS-only 日志。内部通过 `OTA_IOC_FS_LOCK` 跨进程串行化，幂等且无日志时开销极低。

```c
k230_ota_err_t k230_ota_fs_recover(void);
```

- **调用时机**：建议在应用启动早期、访问挂载点业务文件之前调用一次（CanMV 运行时会在 `boot.py` 之前自动调用；纯 RT-Smart 镜像在存在覆盖日志或回退标志时会在 `CONFIG_RTT_AUTO_EXEC_CMD` 之前自动运行 `CONFIG_OTA_FS_RECOVER_CMD`）。
- *注*：`k230_ota_restore_fs_backups()` 已废弃，由 `k230_ota_rollback()` 内部处理。

---

## 流式升级会话接口

适用于网络流式下载（如 `ota_client.elf --stream`）或自定义分块读取场景。流式写入期间，`KOTA_COMP_FS_BUNDLE` 会自动在用户态解包校验；在 `k230_ota_commit()` 时，A/B 回滚模式覆盖保持 `STAGED` 等待目标槽位首次启动时应用（同时在 `res->flags` 置位 `K230_OTA_RESULT_FLAG_FS_STAGED`），FS-only 与 `K230_OTA_FLAG_FS_LOW_SPACE` 覆盖则立即生效。

### `k230_ota_begin`

```c
k230_ota_t *k230_ota_begin(const k230_ota_opts_t *opts, k230_ota_err_t *err);
```

- **参数**：`opts` 可为 `NULL`（使用默认配置）；`err` 可为 `NULL`，失败时输出详细错误码。
- **行为**：若存在待执行的 FS 回退，会先自动运行 `k230_ota_fs_recover()`（若未能完成则返回其错误）。若某挂载根上存在尚未确认/结算的 FS-only 试启动，针对**同一挂载根**的新覆盖包会被拒绝并返回 `K230_OTA_ERR_BUSY`。
- **返回值**：成功返回会话句柄；失败返回 `NULL`（例如当前为未确认的 A/B 或 FS-only 试启动时 `*err = K230_OTA_ERR_NOT_CONFIRMED`）。

### `k230_ota_write`

```c
k230_ota_err_t k230_ota_write(k230_ota_t *ctx, const void *buf, size_t size);
```

顺序写入升级包字节流（支持 `.kota` v2 与旧版 `.kdimg`）。

### `k230_ota_get_progress`

```c
k230_ota_err_t k230_ota_get_progress(k230_ota_t *ctx, k230_ota_progress_t *prog);
```

查询当前升级阶段、已写入总字节数、`rtt`/`rtapp` 进度及最近错误码。

### `k230_ota_commit`

```c
k230_ota_err_t k230_ota_commit(k230_ota_t *ctx, k230_ota_commit_result_t *res);
```

触发内核校验数据完整性、回读校验 SHA-256、同步存储、按需更新变更的 SPL 副本、提交 `ota_meta_v2`（将目标槽位设为 `TRIAL`，或为回滚模式 FS-only 更新布防 `OTA_GFLAG_FS_TRIAL`），并将 A/B 覆盖保持 `STAGED`（置位 `K230_OTA_RESULT_FLAG_FS_STAGED`）或立即应用 FS-only / 低空间覆盖。

- **返回值**：成功返回 `K230_OTA_OK`；若会话期间发生待执行的 FS 回退导致会话失效，返回 `K230_OTA_ERR_BUSY`（需调用 `k230_ota_abort()` 与 `k230_ota_fs_recover()` 后重新发起新会话重传）；其余负值表示失败且活动槽位未被修改。

### `k230_ota_abort`

```c
void k230_ota_abort(k230_ota_t *ctx);
```

中止未提交的会话并释放 `ctx`。**无论 `k230_ota_commit()` 成功与否，结束后都必须调用本函数释放句柄。**

---

## 一站式文件安装与辅助接口

### `k230_ota_apply_file`

封装“打开文件 → `begin` → 按 `chunk_size` 分块 `write` 与进度回调 → `commit` → `abort`”的完整流程。

```c
k230_ota_err_t k230_ota_apply_file(const char *image_path,
                                   size_t chunk_size,
                                   const k230_ota_opts_t *opts,
                                   k230_ota_progress_cb_t cb,
                                   void *user_data,
                                   k230_ota_commit_result_t *res);
```

- **参数**：
  - `image_path`：`.kota`（或 `.kdimg`）文件路径。
  - `chunk_size`：分块读取大小（推荐 `64 * 1024`，传 `0` 时使用默认值）。
  - `opts`：可选配置（可为 `NULL`）。
  - `cb` / `user_data`：可选进度回调及用户上下文（可为 `NULL`）；回调返回非零会中止升级并返回 `K230_OTA_ERR_CANCELLED`。
  - `res`：可选输出提交结果（可为 `NULL`）。

### `k230_ota_err_str` / `k230_ota_slot_state_str`

```c
const char *k230_ota_err_str(k230_ota_err_t err);
const char *k230_ota_slot_state_str(uint8_t state);
```

将错误码或槽位状态转换为可读字符串。

---

## 旧版 v1 兼容接口

为保持历史代码可编译，`k230_ota.h` 仍保留以下 v1 兼容封装，新项目请使用上述 OTA v2 接口：

```c
k230_ota_t *k230_ota_create(void);
int         k230_ota_update(k230_ota_t *ctx, const void *buf, size_t size);
void        k230_ota_destroy(k230_ota_t *ctx);
int         k230_ota_write_file(const char *image_path, size_t chunk_size);
```

> `k230_ota_destroy()` 会在已写入数据且未发生写入错误时自动调用 `k230_ota_commit()` 再释放会话。

---

## 推荐调用流程与示例

### 1. 启动阶段（恢复与健康确认）

```c
#include "k230_ota.h"
#include <stdio.h>

void app_startup_ota_check(void)
{
    /* 1. 先恢复任何中断的 KFS1 文件系统覆盖事务 */
    k230_ota_fs_recover();

    /* 2. 执行应用自身健康检查（外设、网络、关键服务等） */
    /* ... self_check() ... */

    /* 3. 若当前处于 A/B TRIAL 或 FS-only 试启动状态，确认当前槽位为 GOOD */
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

### 2. 升级阶段（安装签名 `.kota` 并重启）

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

    /* 若内核未编译期内置公钥，可在此单次锁存运行时公钥 */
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

## 注意事项

1. OTA v2 支持掉电安全恢复，但仍建议在提交完成后使用 `k230_ota_reboot()` 刷新存储后再复位。
1. 在当前运行槽位处于未确认的 `TRIAL` 状态时，再次启动 OTA 会返回 `K230_OTA_ERR_NOT_CONFIRMED (-16)`，请先确认或回滚。
1. 网络下载与断点续传可参考 [NetMgmt API 文档](./netmgmt.md) 与 [OTA 使用示例](../../app_develop_guide/peripheral/ota.md) 中的 `ota_client.elf`。
1. 系统架构与分区布局详见 [K230 OTA v2 使用指南](../../advanced_development_guide/how_to_use_k230_ota.md)。
