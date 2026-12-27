# OTA 使用示例

## 简介

RT-Smart SDK 提供两个 OTA v2 示例程序，覆盖本地升级包烧录与远程 HTTP(S) 断点续传升级两类常见场景：

- **本地 OTA CLI 工具（`ota.elf`）**：`src/rtsmart/examples/peripheral/ota/test_ota.c`
  - 查询槽位与元数据状态、导入验签公钥、烧录 `.kota`（兼容旧版 `.kdimg`）、确认试启动、手动回滚、FS 覆盖恢复与重启。
- **HTTP(S) 断点续传客户端（`ota_client.elf`）**：`src/rtsmart/examples/peripheral/ota_client/ota_client.c`
  - 支持 HTTP/1.1 与 mbedTLS HTTPS、JSON 版本清单检测（`check` / `update`）、分块传输（`chunked`）、301/302/307/308 重定向、基于 `Range` + `ETag`/`Last-Modified` 的 `.part`/`.state` 断点续传与退避重试、SHA-256 校验，以及零落盘且支持断点续传的直写流模式（`--stream`）。在 Kconfig 中启用 `CONFIG_RTSMART_PERIPHERAL_ENABLE_OTA_CLIENT` 会自动选中 `cJSON` 与 `mbedTLS`。

---

## 示例一：本地升级工具（`ota.elf`）

### 编译

```shell
cd src/rtsmart/examples/peripheral/ota
make
```

生成的可执行文件位于示例输出目录的 `ota.elf`。

### 命令语法

```shell
ota.elf info                                Show OTA v2 slot & boot status
ota.elf confirm                             Confirm current TRIAL boot as GOOD
ota.elf rollback                            Rollback to peer GOOD slot
ota.elf fs-recover                          Finish/revert interrupted FS overlay updates
ota.elf reboot                              Flush OTA storage and reboot SoC
ota.elf set-pubkey <ecdsa-p256|rsa2048-pss|sm2> <key.bin>  (once per boot)
ota.elf [flash] <pkg.kota|img.kdimg> [--no-wdt] [--allow-spl] [--require-sig] [--allow-partial] [--fs-low-space]
```

> 默认镜像路径为 `/data/ota_test.kota`。

### 典型操作流程

1. **查看当前槽位状态**（也可直接使用内核内置 MSH 命令 `ota_info`）：

   ```shell
   /sdcard/app/examples/peripheral/ota.elf info
   ```

1. **安装运行时公钥并烧录签名 `.kota` 升级包**（若已在编译期通过 `CONFIG_OTA_PUBKEY_FILE` 内置公钥，可省略 `set-pubkey`）：

   ```shell
   /sdcard/app/examples/peripheral/ota.elf set-pubkey ecdsa-p256 /sdcard/ota_ec.pub.bin
   /sdcard/app/examples/peripheral/ota.elf flash /sdcard/release_v2.kota --require-sig
   ```

   - 若本次升级包含新的 SPL 且确需更新，追加 `--allow-spl`（系统会仅重写变更副本并回读校验 SHA-256，优先写入不可启动副本）。
   - 若升级包仅包含 `rtt`（不含 `rtapp`）且头部设置了 `REQUIRE_AB_PAIR`，需显式追加 `--allow-partial`。
   - 若目标文件系统剩余空间紧张，可追加 `--fs-low-space` 在内存中暂存 `KFS1` 覆盖并就地写入（不保留 `.ota/backup`，无 FS 回滚与 FS-only 试启动）。

1. **重启进入试启动（`TRIAL`）**：

   ```shell
   /sdcard/app/examples/peripheral/ota.elf reboot
   ```

1. **验证新版本并确认启动**（须在 `CONFIG_OTA_CONFIRM_TIMEOUT_SEC` 内完成，默认 120 秒）：

   ```shell
   /sdcard/app/examples/peripheral/ota.elf info
   /sdcard/app/examples/peripheral/ota.elf confirm
   ```

   - 若发现新固件异常，可执行手动回滚后重启：

     ```shell
     /sdcard/app/examples/peripheral/ota.elf rollback
     /sdcard/app/examples/peripheral/ota.elf reboot
     ```

   - 串口控制台也提供内置 MSH 快捷命令：`ota_info`（默认开启），以及默认关闭、可在 `make rtsmart-menuconfig → K230 MSH commands → OTA and developer tests` 中按需开启的 `ota_confirm`（`MSH_CMD_OTA_CONFIRM`）与 `ota_rollback`（`MSH_CMD_OTA_ROLLBACK`）（注：MSH `ota_confirm` 仅更新元数据，FS 覆盖备份留待下次 `fs-recover`/开机恢复钩子清理；`ota.elf confirm` 则会立即清理备份）。

---

## 示例二：HTTP(S) 断点续传客户端（`ota_client.elf`）

### 编译

```shell
cd src/rtsmart/examples/peripheral/ota_client
make
```

生成的可执行文件位于示例输出目录的 `ota_client.elf`。

### 命令语法与选项

```shell
ota_client.elf check  <manifest_url> [options]
ota_client.elf update <manifest_url> [options]
ota_client.elf fetch  <package_url>  [options]
ota_client.elf info | confirm | rollback | fs-recover
```

| 选项 | 说明 |
| --- | --- |
| `--out <path>` | 本地暂存文件路径（默认 `/data/ota_download.kota`，断点续传状态保存在 `.part`/`.state`） |
| `--stream` | 直接将 HTTP(S) 响应体流式写入 `/dev/ota`（支持断线续传，无需本地存储暂存空间） |
| `--fs-low-space` | 内存暂存 `KFS1` 覆盖并就地写入（不保留 `.ota/backup`，无 FS 回滚与 FS-only 试启动） |
| `--ca-cert <pem>` | HTTPS CA 证书 PEM 文件路径 |
| `--insecure` | 跳过 HTTPS 证书校验并允许 HTTPS → HTTP 重定向（仅限开发调试） |
| `--retries <n>` | 连续失败重试次数（默认 `5`，范围 `0..511`；有数据进展的连接不消耗重试，单次下载总连接上限 `512`） |
| `--timeout <seconds>` | TCP 连接、TLS 握手与单次套接字 I/O 超时时间（秒，默认 `15`，范围 `1..300`） |
| `--pubkey <algo> <file>` | 单次锁存验签公钥（`ecdsa-p256` / `rsa2048-pss` / `sm2`）并自动开启 `--require-sig` |
| `--require-sig` | 强制要求验证 `.kota` 签名 |
| `--allow-spl` | 允许写入包内变更的 SPL |
| `--force` | 即使服务端版本号不大于当前版本号也强制重装 |
| `--reboot` | 提交成功后自动刷新存储并重启 |

### 服务端 JSON 清单格式

`check` 与 `update` 命令要求服务端返回包含以下字段的 JSON 对象：

- `version`（必填，无符号 32 位整数）：数字固件版本号，与当前运行槽位的 `fw_version` 进行比较。
- `url`（必填，字符串）：`.kota` 升级包的 HTTP/HTTPS 下载地址。
- `ver_str`（可选，字符串）：人类可读的版本字符串，仅用于 `check` / `update` 日志展示。
- `size`（可选，正整数）：`.kota` 升级包预期字节大小，用于进度显示以及下载/断点续传大小校验。
- `sha256`（可选，64 位十六进制字符串）：整包 SHA-256 校验值（当 HTTPS 清单指向明文 HTTP 升级包地址时，除非使用 `--insecure`，否则必须提供该字段）。

```json
{
  "version": 2026120101,
  "ver_str": "v2.1.0",
  "url": "https://ota.example.com/firmware/release_v2.kota",
  "size": 12582912,
  "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
}
```

### 典型操作流程

1. **检查服务端是否有可用更新**：

   ```shell
   /sdcard/app/examples/peripheral/ota_client.elf check https://ota.example.com/manifest.json \
     --ca-cert /sdcard/ca.pem
   ```

1. **断点续传下载、验签并升级（成功后自动重启）**：

   ```shell
   /sdcard/app/examples/peripheral/ota_client.elf update https://ota.example.com/manifest.json \
     --ca-cert /sdcard/ca.pem \
     --out /data/release_v2.kota \
     --pubkey rsa2048-pss /sdcard/ota_rsa.pub.bin \
     --require-sig \
     --reboot
   ```

1. **零落盘直写流模式**（适用于 SPI NOR 等本地空间受限的介质）：

   ```shell
   /sdcard/app/examples/peripheral/ota_client.elf fetch https://ota.example.com/firmware/release_v2.kota \
     --ca-cert /sdcard/ca.pem \
     --stream \
     --require-sig \
     --reboot
   ```

   - 若未通过 `CONFIG_OTA_PUBKEY_FILE` 在内核内置公钥，请同时传入 `--pubkey <algo> <file>`；仅当本次发布确需升级 SPL 时才追加 `--allow-spl`。
   - **明文 HTTP `fetch` 安全提示**：与 `update` 不同，`fetch` 不读取 JSON 清单，因此没有清单级的整包 SHA-256 或大小固定校验。通过明文 HTTP（`http://`）执行 `fetch` 且未启用 `--require-sig`/`--pubkey`（或未内置验签公钥）时，传输层与升级包均无完整性认证（`ota_client.elf` 会打印 `WARNING: HTTP fetch has no manifest digest...` 告警）。生产环境务必使用 HTTPS（`--ca-cert`）并强制验签。

1. **新版本启动后确认**：

   ```shell
   /sdcard/app/examples/peripheral/ota_client.elf confirm
   ```

---

## 注意事项

1. 在纯 RT-Smart 固件中，新槽位启动后处于 `TRIAL` 状态，若未在 `CONFIG_OTA_CONFIRM_TIMEOUT_SEC`（默认 120 秒）内调用 `confirm`，设备将自动复位并在 3 次未确认后回滚至旧槽位。
1. 当当前槽位尚未确认时，不允许发起新的 OTA 升级（返回 `NOT_CONFIRMED (-16)`）。
1. 生产环境请始终通过 `CONFIG_OTA_PUBKEY_FILE` 或 `--pubkey` 配合 `--require-sig` 启用签名校验，将签名私钥保存在 SDK 工作区之外，并在 HTTPS 中使用 `--ca-cert` 而非 `--insecure`（避免未验签的明文 HTTP `fetch`）。

```{admonition} 提示
- 完整 C HAL 接口请参考 [固件升级（OTA）API 参考](../../api_reference/peripheral/ota.md)。
- 分区布局、状态机、打包工具 `tools/gen_ota_pkg.py` 与安全模型请参考 [K230 OTA v2 使用指南](../../advanced_development_guide/how_to_use_k230_ota.md)。
```
