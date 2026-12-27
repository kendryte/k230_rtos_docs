# OTA Usage Examples

## Introduction

The RT-Smart SDK provides two OTA v2 example programs, covering two common scenarios: flashing local upgrade packages and resuming upgrades via remote HTTP(S):

- **Local OTA CLI tool (`ota.elf`)**: `src/rtsmart/examples/peripheral/ota/test_ota.c`
  - Query slot and metadata status, import signature verification public keys, flash `.kota` packages (compatible with legacy `.kdimg` packages), confirm trial boot, manually roll back, recover FS overlays, and reboot.
- **HTTP(S) resumable download client (`ota_client.elf`)**: `src/rtsmart/examples/peripheral/ota_client/ota_client.c`
  - Supports HTTP/1.1 and mbedTLS HTTPS, JSON version manifest detection (`check` / `update`), chunked transfer (`chunked`), 301/302/307/308 redirects, `.part`/`.state` resumable downloads with backoff retries based on `Range` + `ETag`/`Last-Modified`, SHA-256 verification, and a zero-disk direct streaming mode (`--stream`) that supports resuming. Enabling `CONFIG_RTSMART_PERIPHERAL_ENABLE_OTA_CLIENT` in Kconfig automatically selects `cJSON` and `mbedTLS`.

---

## Example 1: Local Upgrade Tool (`ota.elf`)

### Building

```shell
cd src/rtsmart/examples/peripheral/ota
make
```

The generated executable is located at `ota.elf` in the example output directory.

### Command Syntax

```shell
ota.elf info                                Show OTA v2 slot & boot status
ota.elf confirm                             Confirm current TRIAL boot as GOOD
ota.elf rollback                            Rollback to peer GOOD slot
ota.elf fs-recover                          Finish/revert interrupted FS overlay updates
ota.elf reboot                              Flush OTA storage and reboot SoC
ota.elf set-pubkey <ecdsa-p256|rsa2048-pss|sm2> <key.bin>  (once per boot)
ota.elf [flash] <pkg.kota|img.kdimg> [--no-wdt] [--allow-spl] [--require-sig] [--allow-partial] [--fs-low-space]
```

> The default image path is `/data/ota_test.kota`.

### Typical Workflow

1. **View the current slot status** (you can also directly use the built-in kernel MSH command `ota_info`):

   ```shell
   /sdcard/app/examples/peripheral/ota.elf info
   ```

1. **Install the runtime public key and flash the signed `.kota` upgrade package** (if the public key has already been built in via `CONFIG_OTA_PUBKEY_FILE` at compile time, `set-pubkey` can be omitted):

   ```shell
   /sdcard/app/examples/peripheral/ota.elf set-pubkey ecdsa-p256 /sdcard/ota_ec.pub.bin
   /sdcard/app/examples/peripheral/ota.elf flash /sdcard/release_v2.kota --require-sig
   ```

   - If this upgrade includes a new SPL and an update is genuinely required, append `--allow-spl` (the system rewrites only the changed copy and reads it back to verify the SHA-256, preferentially writing to the non-bootable copy).
   - If the upgrade package contains only `rtt` (not `rtapp`) and the header specifies `REQUIRE_AB_PAIR`, you must explicitly append `--allow-partial`.
   - If free space on the target file system is tight, you can append `--fs-low-space` to temporarily buffer the `KFS1` overlay in memory and write it in place (without retaining `.ota/backup`, and with no FS rollback or FS-only trial boot).

1. **Reboot into trial boot (`TRIAL`)**:

   ```shell
   /sdcard/app/examples/peripheral/ota.elf reboot
   ```

1. **Verify the new version and confirm the boot** (this must be completed within `CONFIG_OTA_CONFIRM_TIMEOUT_SEC`, which defaults to 120 seconds):

   ```shell
   /sdcard/app/examples/peripheral/ota.elf info
   /sdcard/app/examples/peripheral/ota.elf confirm
   ```

   - If the new firmware is found to be abnormal, you can perform a manual rollback and then reboot:

     ```shell
     /sdcard/app/examples/peripheral/ota.elf rollback
     /sdcard/app/examples/peripheral/ota.elf reboot
     ```

   - The serial console also provides built-in MSH shortcut commands: `ota_info` (enabled by default), plus `ota_confirm` (`MSH_CMD_OTA_CONFIRM`) and `ota_rollback` (`MSH_CMD_OTA_ROLLBACK`), which default to disabled and can be enabled under `make rtsmart-menuconfig → K230 MSH commands → OTA and developer tests` (note: MSH `ota_confirm` only updates metadata; the FS overlay backup is left for cleanup by the next `fs-recover`/boot recovery hook, whereas `ota.elf confirm` immediately cleans up the backup).

---

## Example 2: HTTP(S) Resumable Download Client (`ota_client.elf`)

### Building

```shell
cd src/rtsmart/examples/peripheral/ota_client
make
```

The generated executable is located in the example output directory as `ota_client.elf`.

### Command Syntax and Options

```shell
ota_client.elf check  <manifest_url> [options]
ota_client.elf update <manifest_url> [options]
ota_client.elf fetch  <package_url>  [options]
ota_client.elf info | confirm | rollback | fs-recover
```

| Option | Description |
| --- | --- |
| `--out <path>` | Local staging file path (default: `/data/ota_download.kota`; resumable download state is stored in `.part`/`.state`) |
| `--stream` | Stream the HTTP(S) response body directly to `/dev/ota` (supports resuming after disconnection and requires no local staging space) |
| `--fs-low-space` | Overwrite in place using in-memory staging for `KFS1` (does not retain `.ota/backup`; no FS rollback or FS-only trial boot) |
| `--ca-cert <pem>` | Path to the HTTPS CA certificate PEM file |
| `--insecure` | Skip HTTPS certificate validation and allow HTTPS → HTTP redirects (for development and debugging only) |
| `--retries <n>` | Number of consecutive failure retries (default: `5`, range: `0..511`; connections that make data progress do not consume retries; total connection limit for a single download: `512`) |
| `--timeout <seconds>` | Timeout for TCP connection, TLS handshake, and individual socket I/O operations (seconds, default: `15`, range: `1..300`) |
| `--pubkey <algo> <file>` | One-time latched signature-verification public key (`ecdsa-p256` / `rsa2048-pss` / `sm2`), automatically enabling `--require-sig` |
| `--require-sig` | Require verification of the `.kota` signature |
| `--allow-spl` | Allow writing an SPL modified within the package |
| `--force` | Force reinstallation even if the server version is not greater than the current version |
| `--reboot` | Automatically flush storage and reboot after a successful commit |

### Server JSON Manifest Format

The `check` and `update` commands require the server to return a JSON object containing the following fields:

- `version` (required, unsigned 32-bit integer): Numeric firmware version, compared with the `fw_version` of the currently running slot.
- `url` (required, string): HTTP/HTTPS download URL for the `.kota` upgrade package.
- `ver_str` (optional, string): Human-readable version string, used only for `check` / `update` log output.
- `size` (optional, positive integer): Expected byte size of the `.kota` upgrade package, used for progress display and download/resume size validation.
- `sha256` (optional, 64-character hexadecimal string): SHA-256 checksum of the entire package (when an HTTPS manifest points to a plaintext HTTP upgrade package URL, this field must be provided unless `--insecure` is used).

```json
{
  "version": 2026120101,
  "ver_str": "v2.1.0",
  "url": "https://ota.example.com/firmware/release_v2.kota",
  "size": 12582912,
  "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
}
```

### Typical Operation Workflow

1. **Check whether an update is available on the server**:

   ```shell
   /sdcard/app/examples/peripheral/ota_client.elf check https://ota.example.com/manifest.json \
     --ca-cert /sdcard/ca.pem
   ```

1. **Resumable download, signature verification, and upgrade (automatic reboot upon success)**:

   ```shell
   /sdcard/app/examples/peripheral/ota_client.elf update https://ota.example.com/manifest.json \
     --ca-cert /sdcard/ca.pem \
     --out /data/release_v2.kota \
     --pubkey rsa2048-pss /sdcard/ota_rsa.pub.bin \
     --require-sig \
     --reboot
   ```

1. **Zero-disk direct-write streaming mode** (suitable for media with limited local space, such as SPI NOR):

   ```shell
   /sdcard/app/examples/peripheral/ota_client.elf fetch https://ota.example.com/firmware/release_v2.kota \
     --ca-cert /sdcard/ca.pem \
     --stream \
     --require-sig \
     --reboot
   ```

   - If the kernel does not have a built-in public key configured through `CONFIG_OTA_PUBKEY_FILE`, also specify `--pubkey <algo> <file>`; add `--allow-spl` only when this release genuinely requires an SPL upgrade.
   - **Plaintext HTTP `fetch` security notice**: Unlike `update`, `fetch` does not read a JSON manifest and therefore has no manifest-level checksum or fixed-size validation for the entire package. When `fetch` is performed over plaintext HTTP (`http://`) without enabling `--require-sig`/`--pubkey` (or without a built-in signature-verification public key), neither the transport nor the upgrade package has integrity authentication (`ota_client.elf` prints the `WARNING: HTTP fetch has no manifest digest...` warning). Always use HTTPS (`--ca-cert`) and require signature verification in production environments.

1. **Confirm after booting the new version**:

   ```shell
   /sdcard/app/examples/peripheral/ota_client.elf confirm
   ```

---

## Important Notes

1. In pure RT-Smart firmware, the new slot enters the `TRIAL` state after startup. If `confirm` is not called within `CONFIG_OTA_CONFIRM_TIMEOUT_SEC` (120 seconds by default), the device will automatically reset and roll back to the old slot after 3 failed confirmations.
1. When the current slot has not yet been confirmed, starting a new OTA update is not allowed (returns `NOT_CONFIRMED (-16)`).
1. In production environments, always enable signature verification via `CONFIG_OTA_PUBKEY_FILE` or `--pubkey` together with `--require-sig`, store the signing private key outside the SDK workspace, and use `--ca-cert` over HTTPS instead of `--insecure` (to avoid unverified plaintext HTTP `fetch`).

```{admonition} Tip
- For the complete C HAL interface, see [Firmware Update (OTA) API Reference](../../api_reference/peripheral/ota.md).
- For the partition layout, state machine, packaging tool `tools/gen_ota_pkg.py`, and security model, see [K230 OTA v2 User Guide](../../advanced_development_guide/how_to_use_k230_ota.md).
```
