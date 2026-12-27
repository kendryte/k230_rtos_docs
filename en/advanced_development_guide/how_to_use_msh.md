# MSH Built-in Command Configuration and Trimming Guide

## Overview

The RT-Smart kernel uses a **Kconfig-driven linker section selection mechanism** to manage built-in MSH (FinSH) commands. Each command's symbol table entry is split into a separate `FSymTab.__cmd_<name>` section. The linker script generation tool `genld.py` generates a `KEEP(*(FSymTab.__cmd_*))` list in `link.lds.in` based on the `MSH_CMD_*` macros enabled in the kernel configuration; unselected commands and their private handler functions are garbage-collected during the linking stage, eliminating the need to maintain a large number of scattered `#ifdef` directives in driver code.

Disabling an MSH command **does not** disable the corresponding low-level device driver or system service; it only removes the command's console entry point.

Source locations:

- Core command menu: `src/rtsmart/rtsmart/kernel/rt-thread/components/finsh/Kconfig.msh`
- K230 platform command menu: `src/rtsmart/rtsmart/kernel/bsp/maix3/Kconfig.msh`
- Linker script generation: `src/rtsmart/rtsmart/kernel/bsp/maix3/genld.py`, `link.lds.in`
- Symbol table validation test: `src/rtsmart/rtsmart/kernel/bsp/maix3/testcase/host/test_msh_commands.py`

## Configuration Entry Point

After loading the target board configuration in the SDK root directory, enter the RT-Smart kernel configuration interface:

```shell
make <board>_defconfig
make rtsmart-menuconfig
```

There are two built-in command configuration menus in the kernel:

1. **RT-Thread core MSH commands**:

```text
RT-Thread Components
  -> MSH: command shell (RT_USING_MSH)
    -> Built-in MSH commands (MSH_USING_BUILT_IN_COMMANDS)
```

The following submenus are included: `System and shell`, `Files and storage`, `Tasks and memory`, `Kernel objects`, `Network`, `Hardware and drivers`, `Power management`, `Developer tests and logging`.

1. **K230 platform and peripheral MSH commands**:

```text
K230 MSH commands
```

This is a top-level menu under `K230 Custom Configure Start` (dependent on `MSH_USING_BUILT_IN_COMMANDS`) and includes the following submenus: `Board and console`, `Files and storage`, `CPU usage`, `Network`, `USB`, `Hardware and drivers`, `Media`, `Power and clocks`, `OTA and developer tests`.

In `menuconfig`, press `/` and search for `MSH_CMD_<COMMAND NAME IN UPPERCASE>` to view the menu path and dependency conditions. After saving and exiting, `make rtsmart-menuconfig` automatically writes the currently selected kernel defconfig back; subsequently, run `make` again to compile and flash the firmware for the changes to take effect.

## Commands Enabled by Default and Enabled on Demand

The commands enabled by default are limited to the core console, file system, task/memory, and network commands needed for routine debugging, as well as commands provided by software packages that are themselves enabled on demand. Experimental tests, hardware register writes, operations and maintenance formatting, and fine-grained diagnostic commands are disabled by default (`default n`) and must be selected on demand in `make rtsmart-menuconfig` or the board-level defconfig.

### Core Commands Enabled by Default

| Category | Commands Enabled by Default (when the corresponding subsystem is enabled) |
| --- | --- |
| System and console | `help`, `clear`, `version`, `date`, `set`, `list_device`, `reboot`, `reboot_to_upgrade`, `exit` (ADB), `chip_temp`, `shutdown` (`RT_USING_RTC_PMU`) |
| Files and storage | `ls`, `cd`, `pwd`, `cat`, `echo`, `cp`, `mv`, `mkdir`, `rm`, `df`, `hexdump`, `mount`, `unmount`, `sha256` (`RT_USING_PUFS`) |
| Tasks, memory, and CPU | `ps`, `list_thread`, `free`, `list_heap`, `list_page`, `list_process`, `kill`, `killall`, `pidof`, `cpu_bind` (SMP), `list_module`, `list_symbols`, `sys_usage`, `usage_show` |
| Network and USB | `ifconfig`, `ping`, `dns`, `netstat`, `wifi`, `ntp_sync`, `lsusb` (USB Host), as well as `iperf`, `netio`, `tcpdump`, `tftp`, `telnet_server`, `at` provided by software packages enabled on demand |
| Hardware, media, and OTA | `devmem2`, `list_connector`, `mpp_get_log_level`, `ota_info` (requires SDK-layer `CONFIG_ENABLE_OTA`) |
| Commands provided by on-demand components | `sensor*`, `dac`, `canstat`, `alarm_dump`, `sf`, `mtd_nand`, `utest_list`/`utest_run`, `ulog_*`, `rtlink_*`, `ry`/`sy`, `memtrace`/`memcheck`, `rtc_sample`/`alarm_sample`/`rtc_interface_sample` |

### Commonly Used Diagnostic and Hardware Commands Disabled by Default

The following commands are disabled by default (`default n`) and must be explicitly enabled in `make rtsmart-menuconfig`:

| Category | Commands | Kconfig Options | Menu Location |
| --- | --- | --- | --- |
| Media and sensors | `list_sensor`, `gmsl2_status` | `MSH_CMD_LIST_SENSOR`, `MSH_CMD_GMSL2_STATUS` | `K230 MSH commands → Media` |
| ISP / VENC / VO | `isp_read`, `isp_reg_dump`, `isp_write`, `mpp_set_log_level`, `venc_enable_drop`, `venc_flush_output`, `vo_debug`, `canmv_vo_debug` | `MSH_CMD_ISP_*`, `MSH_CMD_MPP_SET_LOG_LEVEL`, `MSH_CMD_VENC_*`, `MSH_CMD_VO_DEBUG`, `MSH_CMD_CANMV_VO_DEBUG` | `K230 MSH commands → Media` |
| Power and clocks | `k230_clk_dump`, `k230_media_clk_dump`, `k230_pd_dump`, `k230_pm_dump`, `k230_pm_selftest`, `k230_pm_release_boot`, `k230_pm_dvfs_dump`, `k230_pm_thermal_dump` | `MSH_CMD_K230_*` | `K230 MSH commands → Power and clocks` |
| RT-Thread PM | `pm_dump`, `pm_request`, `pm_release`, `pm_run` | `MSH_CMD_PM_*` | `Built-in MSH commands → Power management` |
| OTA and crash tests | `ota_confirm`, `ota_rollback`, `backtrace_test` | `MSH_CMD_OTA_CONFIRM`, `MSH_CMD_OTA_ROLLBACK`, `MSH_CMD_BACKTRACE_TEST` | `K230 MSH commands → OTA and developer tests` |
| PUFS and OTP | `pufs_otp`, `pufs_otp_sec`, `pufs_file_hash` | `MSH_CMD_PUFS_OTP`, `MSH_CMD_PUFS_OTP_SEC`, `MSH_CMD_PUFS_FILE_HASH` | `K230 MSH commands → Hardware and drivers` / `Files and storage` |
| Network and wireless diagnostics | `nat`, `rtl`, `aic8800_stat`, `aic8800_recover`, `rtl8152_stats`, `esp_spi_hd_stats` | `MSH_CMD_NAT`, `MSH_CMD_RTL`, `MSH_CMD_AIC8800_*`, `MSH_CMD_RTL8152_STATS`, `MSH_CMD_ESP_SPI_HD_STATS` | `Built-in MSH commands → Network` / `K230 MSH commands → Network` |
| USB debugging | `rd`, `wr`, `uvc_host_formats`, `uvc_host_profile*`, `hid_rd`, `hid_wr` | `MSH_CMD_RD`, `MSH_CMD_WR`, `MSH_CMD_UVC_HOST_*`, `MSH_CMD_HID_RD`, `MSH_CMD_HID_WR` | `K230 MSH commands → USB` |
| Peripheral debugging and self-tests | `adc`, `pwm`, `pwm_enable`/`disable`/`set`, `i2c_transfer`, `i2cdetect`, `gpio`, `fpioa`, `pdma_selftest`, `pdma_uart3_loopback`, `spi1_loopback`, `regulator`, `sdio_reprobe` | `MSH_CMD_ADC`, `MSH_CMD_PWM*`, `MSH_CMD_I2C*`, `MSH_CMD_GPIO`, `MSH_CMD_FPIOA`, `MSH_CMD_PDMA_*`, `MSH_CMD_SPI1_LOOPBACK`, `MSH_CMD_REGULATOR`, `MSH_CMD_SDIO_REPROBE` | `Built-in MSH commands → Hardware and drivers` / `K230 MSH commands → Hardware and drivers` / `Files and storage` |
| Disk, tasks, and kernel objects | `mkfs`, `lsof`, `list_fd`, `list_memheap`, `list_mempool`, `list_channel`, `list_shm`, `sys_log`, `list_timer`, `list_sem`, `list_mutex`, `list_event`, `list_mailbox`, `list_msgqueue`, `dbg`, `top`, `top_exit`, `thread_usage`, `set_usage_period` | Corresponding `MSH_CMD_*` | `Built-in MSH commands` / `K230 MSH commands → CPU usage` |

```{note}
- In addition to the kernel's `MSH_CMD_*` options, some commands are also controlled by the SDK top-level `make menuconfig` configuration. For example, `ota_info`/`ota_confirm`/`ota_rollback` require `CONFIG_ENABLE_OTA=y`, `gmsl2_status` requires `CONFIG_MPP_SENSOR_BRIDGE_GMSL2=y`, and `list_sensor` is compiled only in non-CanMV configurations (`CONFIG_SDK_ENABLE_CANMV` is not set).
- Source-built MPP modules (such as `connector`, `sensor`, and source-built MPP) are finely trimmed according to the `MSH_CMD_*` options described above; if a publicly available prebuilt MPP static library compiled before section splitting is used, commands still remaining in the unsplit `FSymTab` section continue to be linked as long as `MSH_USING_BUILT_IN_COMMANDS=y`.
```

## Legacy Kconfig Migration Mapping

The legacy command switches scattered across drivers and components have been uniformly migrated to `Kconfig.msh`:

| Legacy Kconfig | New Kconfig | Description |
| --- | --- | --- |
| `K230_PM_CMD` | `MSH_CMD_K230_CLK_DUMP`、`MSH_CMD_K230_MEDIA_CLK_DUMP`、`MSH_CMD_K230_PD_DUMP`、`MSH_CMD_K230_PM_DUMP`、`MSH_CMD_K230_PM_SELFTEST`、`MSH_CMD_K230_PM_RELEASE_BOOT`、`MSH_CMD_K230_PM_DVFS_DUMP`、`MSH_CMD_K230_PM_THERMAL_DUMP` | All default to `n` |
| `RT_PUFS_ENABLE_BUILTIN_CMD` | `MSH_CMD_PUFS_OTP`、`MSH_CMD_PUFS_OTP_SEC` | Default to `n` |
| `RT_USING_PUFS_FILE_HASH` | `MSH_CMD_SHA256`、`MSH_CMD_PUFS_FILE_HASH` | `sha256` defaults to `y`; `pufs_file_hash` defaults to `n` |
| `REALTEK_INTERACTIVE_CMD` | `MSH_CMD_RTL` | Automatically `select REALTEK_ENABLE_DEBUG` |
| `AIC8800_WIFI_DEBUG_STATS` (exports a command) | `MSH_CMD_AIC8800_STAT`、`MSH_CMD_AIC8800_RECOVER` | Automatically `select AIC8800_WIFI_DEBUG_STATS`; enabling only the stats option no longer exports the command |
| `ESP_HOSTED_SPI_HD_STATS` (exports a command) | `MSH_CMD_ESP_SPI_HD_STATS` | Automatically `select ESP_HOSTED_SPI_HD_STATS`; enabling only the stats option no longer exports the command |
| `CHERRY_USB_RTL8152_STATS` (exports a command) | `MSH_CMD_RTL8152_STATS` | Automatically `select CHERRY_USB_RTL8152_STATS`; enabling only the stats option no longer exports the command |
| `RT_USING_VO_DEBUG` | `MSH_CMD_VO_DEBUG`、`MSH_CMD_CANMV_VO_DEBUG` | Default to `n` and can be selected independently |
| `RT_USING_DEVMEM2` | `MSH_CMD_DEVMEM2` | Defaults to `y` |
| `CHERRY_USB_HOST_ENABLE_BUILTIN_CMD` | `MSH_CMD_LSUSB`、`MSH_CMD_RD`、`MSH_CMD_WR` | `lsusb` defaults to `y`; `rd`/`wr` default to `n` |
| `CHERRY_USB_HOST_UVC_DIAGNOSTIC_CMDS` | `MSH_CMD_UVC_HOST_FORMATS`、`MSH_CMD_UVC_HOST_PROFILE*` | Default to `n` |
| `CHERRY_USB_DEVICE_FUNC_HID_DEBUG` | `MSH_CMD_HID_RD`、`MSH_CMD_HID_WR` | Default to `n` |
| `RT_GPIO_ENABLE_BUILTIN_CMD` / `RT_FPIOA_ENABLE_BUILTIN_CMD` / `RT_I2C_ENABLE_BUILTIN_CMD` / `RT_PWM_ENABLE_BUILTIN_CMD` / `RT_PDMA_ENABLE_BUILTIN_TESTS` / `RT_SDIO_ENABLE_REPROBE_CMD` / `RT_SPI1_ENABLE_LOOPBACK_TEST` / `RT_REGULATOR_ENABLE_BUILTIN_CMD` | Corresponding `MSH_CMD_*` options | All default to `n` |
| `NETDEV_USING_IFCONFIG` / `PING` / `NETSTAT`、`RT_WLAN_MSH_CMD_ENABLE`、`RT_USING_SENSOR_CMD`、`AT_USING_CLI` | Corresponding `MSH_CMD_*` options | Converted to internal `def_bool` macros and automatically inferred from the corresponding `MSH_CMD_*` |

## Completely Disabling MSH (`RT_USING_MSH=n`)

When a production image needs to remove the interactive serial Shell, `RT_USING_MSH` can be disabled in `make rtsmart-menuconfig`:

- The kernel and board-level drivers are isolated through conditional compilation using `RT_USING_MSH` / `RT_USING_FINSH`, allowing clean compilation and linking after it is disabled.
- The internal logic of `list_process()` used for crash dumps remains in place and does not affect exception-scene output.
- If the USB ADB device feature is enabled, `adb push` / `adb pull` file synchronization continues to work normally; unsupported `adb shell` open requests are actively rejected with an `A_CLSE` response and will not block or hang the ADB synchronization channel.

## `devmem2` Usage

`devmem2` is enabled by default (`MSH_CMD_DEVMEM2=y`) and is used to read or write physical memory or peripheral registers:

```shell
devmem2 <address> [type [data]]
```

- `address`: Physical address; supports `0x...` hexadecimal or decimal notation, with the physical address width validated.
- `type`: Access width; options are `b` (8-bit), `h` (16-bit), `w` (32-bit, default), and `d` (64-bit); the address must be naturally aligned to the corresponding width (1/2/4/8 bytes).
- `data`: Optional value to write; supports `0x...` or decimal notation, and the value is checked against the corresponding bit-width range before writing.

## Adding Custom Commands and Host-Side Verification

When adding a command named `my_cmd` in the kernel or a driver:

1. Export the command using `MSH_CMD_EXPORT(my_cmd, ...)` or `MSH_CMD_EXPORT_ALIAS(handler, my_cmd, ...)`, and wrap code used only by the Shell with `#ifdef RT_USING_MSH`.
2. Add `config MSH_CMD_MY_CMD` to the corresponding `Kconfig.msh` (the Kconfig name is in all uppercase, and the linker script automatically maps it to `FSymTab.__cmd_my_cmd`).
3. After compilation, the host-side verification script can confirm that the commands actually linked into `rtthread.elf` match `.config`, and can report the size of each command's code and metadata:

```shell
python3 src/rtsmart/rtsmart/kernel/bsp/maix3/testcase/host/test_msh_commands.py \
    src/rtsmart/rtsmart/kernel/bsp/maix3/rtthread.elf
```

The script automatically reads `.config` and `k_autoconf_comm.h` from the same directory. `--sizes <path.csv>` can also be passed to output the handler and metadata byte sizes of each command.

## Common Issues

### Incremental Compilation Error `Stale rtconfig.h/.config: RT_USING_MSH is enabled, but MSH_USING_BUILT_IN_COMMANDS is missing`

This is an error-prevention check in `genld.py`, used to prevent old `rtconfig.h`/`.config` files from causing all built-in commands to be discarded by the linker. The top-level SDK `src/rtsmart/Makefile` has included `Kconfig*` in the `.parse_config` dependencies. If this message still appears when incrementally upgrading from an old build directory, run `make rtsmart-clean` followed by `make` again (or delete `.parse_config` in the build directory to regenerate the configuration).

### `command not found` When Running a Debug Command over the Serial Port

Search for and enable the corresponding `MSH_CMD_*` option in `make rtsmart-menuconfig` according to the table above, then recompile and flash the firmware. If `list_sensor`, `gmsl2_status`, or `ota_*` is involved, also verify the corresponding switches in the top-level SDK `make menuconfig`.
