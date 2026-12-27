# MSH 内置命令配置与裁剪指南

## 概述

RT-Smart 内核采用 **Kconfig 驱动的链接器段选择机制** 管理内置 MSH（FinSH）命令。每条命令的符号表条目被拆分到独立段 `FSymTab.__cmd_<name>`，链接脚本生成工具 `genld.py` 根据内核配置中启用的 `MSH_CMD_*` 宏在 `link.lds.in` 中生成 `KEEP(*(FSymTab.__cmd_*))` 列表；未选中的命令及其私有处理函数会在链接阶段被垃圾回收，无需在驱动代码中维护大量零散的 `#ifdef`。

禁用某条 MSH 命令**不会**禁用对应的底层设备驱动或系统服务，只移除该命令的控制台入口。

源码位置：

- 核心命令菜单：`src/rtsmart/rtsmart/kernel/rt-thread/components/finsh/Kconfig.msh`
- K230 平台命令菜单：`src/rtsmart/rtsmart/kernel/bsp/maix3/Kconfig.msh`
- 链接脚本生成：`src/rtsmart/rtsmart/kernel/bsp/maix3/genld.py`、`link.lds.in`
- 符号表校验测试：`src/rtsmart/rtsmart/kernel/bsp/maix3/testcase/host/test_msh_commands.py`

## 配置入口

在 SDK 根目录加载目标板配置后，进入 RT-Smart 内核配置界面：

```shell
make <board>_defconfig
make rtsmart-menuconfig
```

内核中有两处内置命令配置菜单：

1. **RT-Thread 核心 MSH 命令**：

```text
RT-Thread Components
  -> MSH: command shell (RT_USING_MSH)
    -> Built-in MSH commands (MSH_USING_BUILT_IN_COMMANDS)
```

包含以下子菜单：`System and shell`、`Files and storage`、`Tasks and memory`、`Kernel objects`、`Network`、`Hardware and drivers`、`Power management`、`Developer tests and logging`。

1. **K230 平台与外设 MSH 命令**：

```text
K230 MSH commands
```

位于 `K230 Custom Configure Start` 下的顶层菜单（依赖 `MSH_USING_BUILT_IN_COMMANDS`），包含以下子菜单：`Board and console`、`Files and storage`、`CPU usage`、`Network`、`USB`、`Hardware and drivers`、`Media`、`Power and clocks`、`OTA and developer tests`。

在 `menuconfig` 中可按 `/` 搜索 `MSH_CMD_<命令名大写>` 查看菜单路径与依赖条件。保存退出后，`make rtsmart-menuconfig` 会自动回写当前选中的内核 defconfig；随后重新执行 `make` 编译并烧录固件即可生效。

## 默认启用与按需启用命令

默认启用的命令收敛为日常调试所需的核心控制台、文件系统、任务/内存与网络命令，以及其所属软件包本身为按需开启的命令；实验性测试、硬件写寄存器、运维格式化和细粒度诊断命令默认关闭（`default n`），需要时在 `make rtsmart-menuconfig` 或板级 defconfig 中按需勾选。

### 默认启用的核心命令

| 分类 | 默认启用命令（在对应子系统启用时） |
| --- | --- |
| 系统与控制台 | `help`、`clear`、`version`、`date`、`set`、`list_device`、`reboot`、`reboot_to_upgrade`、`exit`（ADB）、`chip_temp`、`shutdown`（`RT_USING_RTC_PMU`） |
| 文件与存储 | `ls`、`cd`、`pwd`、`cat`、`echo`、`cp`、`mv`、`mkdir`、`rm`、`df`、`hexdump`、`mount`、`unmount`、`sha256`（`RT_USING_PUFS`） |
| 任务、内存与 CPU | `ps`、`list_thread`、`free`、`list_heap`、`list_page`、`list_process`、`kill`、`killall`、`pidof`、`cpu_bind`（SMP）、`list_module`、`list_symbols`、`sys_usage`、`usage_show` |
| 网络与 USB | `ifconfig`、`ping`、`dns`、`netstat`、`wifi`、`ntp_sync`、`lsusb`（USB Host），以及按需开启软件包附带的 `iperf`、`netio`、`tcpdump`、`tftp`、`telnet_server`、`at` |
| 硬件、媒体与 OTA | `devmem2`、`list_connector`、`mpp_get_log_level`、`ota_info`（需 SDK 层 `CONFIG_ENABLE_OTA`） |
| 按需组件自带命令 | `sensor*`、`dac`、`canstat`、`alarm_dump`、`sf`、`mtd_nand`、`utest_list`/`utest_run`、`ulog_*`、`rtlink_*`、`ry`/`sy`、`memtrace`/`memcheck`、`rtc_sample`/`alarm_sample`/`rtc_interface_sample` |

### 默认关闭的常用诊断与硬件命令

以下命令默认关闭（`default n`），需要在 `make rtsmart-menuconfig` 中显式启用：

| 分类 | 命令 | Kconfig 选项 | 菜单位置 |
| --- | --- | --- | --- |
| 媒体与传感器 | `list_sensor`、`gmsl2_status` | `MSH_CMD_LIST_SENSOR`、`MSH_CMD_GMSL2_STATUS` | `K230 MSH commands → Media` |
| ISP / VENC / VO | `isp_read`、`isp_reg_dump`、`isp_write`、`mpp_set_log_level`、`venc_enable_drop`、`venc_flush_output`、`vo_debug`、`canmv_vo_debug` | `MSH_CMD_ISP_*`、`MSH_CMD_MPP_SET_LOG_LEVEL`、`MSH_CMD_VENC_*`、`MSH_CMD_VO_DEBUG`、`MSH_CMD_CANMV_VO_DEBUG` | `K230 MSH commands → Media` |
| 电源与时钟 | `k230_clk_dump`、`k230_media_clk_dump`、`k230_pd_dump`、`k230_pm_dump`、`k230_pm_selftest`、`k230_pm_release_boot`、`k230_pm_dvfs_dump`、`k230_pm_thermal_dump` | `MSH_CMD_K230_*` | `K230 MSH commands → Power and clocks` |
| RT-Thread PM | `pm_dump`、`pm_request`、`pm_release`、`pm_run` | `MSH_CMD_PM_*` | `Built-in MSH commands → Power management` |
| OTA 与崩溃测试 | `ota_confirm`、`ota_rollback`、`backtrace_test` | `MSH_CMD_OTA_CONFIRM`、`MSH_CMD_OTA_ROLLBACK`、`MSH_CMD_BACKTRACE_TEST` | `K230 MSH commands → OTA and developer tests` |
| PUFS 与 OTP | `pufs_otp`、`pufs_otp_sec`、`pufs_file_hash` | `MSH_CMD_PUFS_OTP`、`MSH_CMD_PUFS_OTP_SEC`、`MSH_CMD_PUFS_FILE_HASH` | `K230 MSH commands → Hardware and drivers` / `Files and storage` |
| 网络与无线诊断 | `nat`、`rtl`、`aic8800_stat`、`aic8800_recover`、`rtl8152_stats`、`esp_spi_hd_stats` | `MSH_CMD_NAT`、`MSH_CMD_RTL`、`MSH_CMD_AIC8800_*`、`MSH_CMD_RTL8152_STATS`、`MSH_CMD_ESP_SPI_HD_STATS` | `Built-in MSH commands → Network` / `K230 MSH commands → Network` |
| USB 调试 | `rd`、`wr`、`uvc_host_formats`、`uvc_host_profile*`、`hid_rd`、`hid_wr` | `MSH_CMD_RD`、`MSH_CMD_WR`、`MSH_CMD_UVC_HOST_*`、`MSH_CMD_HID_RD`、`MSH_CMD_HID_WR` | `K230 MSH commands → USB` |
| 外设调试与自测 | `adc`、`pwm`、`pwm_enable`/`disable`/`set`、`i2c_transfer`、`i2cdetect`、`gpio`、`fpioa`、`pdma_selftest`、`pdma_uart3_loopback`、`spi1_loopback`、`regulator`、`sdio_reprobe` | `MSH_CMD_ADC`、`MSH_CMD_PWM*`、`MSH_CMD_I2C*`、`MSH_CMD_GPIO`、`MSH_CMD_FPIOA`、`MSH_CMD_PDMA_*`、`MSH_CMD_SPI1_LOOPBACK`、`MSH_CMD_REGULATOR`、`MSH_CMD_SDIO_REPROBE` | `Built-in MSH commands → Hardware and drivers` / `K230 MSH commands → Hardware and drivers` / `Files and storage` |
| 磁盘、任务与内核对象 | `mkfs`、`lsof`、`list_fd`、`list_memheap`、`list_mempool`、`list_channel`、`list_shm`、`sys_log`、`list_timer`、`list_sem`、`list_mutex`、`list_event`、`list_mailbox`、`list_msgqueue`、`dbg`、`top`、`top_exit`、`thread_usage`、`set_usage_period` | 对应 `MSH_CMD_*` | `Built-in MSH commands` / `K230 MSH commands → CPU usage` |

```{note}
- 部分命令除内核 `MSH_CMD_*` 外，还受 SDK 顶层 `make menuconfig` 配置控制：例如 `ota_info`/`ota_confirm`/`ota_rollback` 需要 `CONFIG_ENABLE_OTA=y`，`gmsl2_status` 需要 `CONFIG_MPP_SENSOR_BRIDGE_GMSL2=y`，`list_sensor` 仅在非 CanMV 配置（未设置 `CONFIG_SDK_ENABLE_CANMV`）下编译。
- 源码编译的 MPP 模块（如 `connector`、`sensor` 及源码构建的 MPP）按上述 `MSH_CMD_*` 精细裁剪；若使用在拆分段前预编译的公开 MPP 静态库，其中仍保留在未拆分 `FSymTab` 段中的命令只要 `MSH_USING_BUILT_IN_COMMANDS=y` 就会继续链接。
```

## 旧版 Kconfig 迁移对照

以下分散在各驱动和组件中的旧版命令开关已统一迁移到 `Kconfig.msh`：

| 旧版 Kconfig | 新版 Kconfig | 说明 |
| --- | --- | --- |
| `K230_PM_CMD` | `MSH_CMD_K230_CLK_DUMP`、`MSH_CMD_K230_MEDIA_CLK_DUMP`、`MSH_CMD_K230_PD_DUMP`、`MSH_CMD_K230_PM_DUMP`、`MSH_CMD_K230_PM_SELFTEST`、`MSH_CMD_K230_PM_RELEASE_BOOT`、`MSH_CMD_K230_PM_DVFS_DUMP`、`MSH_CMD_K230_PM_THERMAL_DUMP` | 全部默认 `n` |
| `RT_PUFS_ENABLE_BUILTIN_CMD` | `MSH_CMD_PUFS_OTP`、`MSH_CMD_PUFS_OTP_SEC` | 默认 `n` |
| `RT_USING_PUFS_FILE_HASH` | `MSH_CMD_SHA256`、`MSH_CMD_PUFS_FILE_HASH` | `sha256` 默认 `y`；`pufs_file_hash` 默认 `n` |
| `REALTEK_INTERACTIVE_CMD` | `MSH_CMD_RTL` | 自动 `select REALTEK_ENABLE_DEBUG` |
| `AIC8800_WIFI_DEBUG_STATS`（导出命令） | `MSH_CMD_AIC8800_STAT`、`MSH_CMD_AIC8800_RECOVER` | 自动 `select AIC8800_WIFI_DEBUG_STATS`；仅开 stats 选项不再导出命令 |
| `ESP_HOSTED_SPI_HD_STATS`（导出命令） | `MSH_CMD_ESP_SPI_HD_STATS` | 自动 `select ESP_HOSTED_SPI_HD_STATS`；仅开 stats 选项不再导出命令 |
| `CHERRY_USB_RTL8152_STATS`（导出命令） | `MSH_CMD_RTL8152_STATS` | 自动 `select CHERRY_USB_RTL8152_STATS`；仅开 stats 选项不再导出命令 |
| `RT_USING_VO_DEBUG` | `MSH_CMD_VO_DEBUG`、`MSH_CMD_CANMV_VO_DEBUG` | 默认 `n`，可独立选择 |
| `RT_USING_DEVMEM2` | `MSH_CMD_DEVMEM2` | 默认 `y` |
| `CHERRY_USB_HOST_ENABLE_BUILTIN_CMD` | `MSH_CMD_LSUSB`、`MSH_CMD_RD`、`MSH_CMD_WR` | `lsusb` 默认 `y`；`rd`/`wr` 默认 `n` |
| `CHERRY_USB_HOST_UVC_DIAGNOSTIC_CMDS` | `MSH_CMD_UVC_HOST_FORMATS`、`MSH_CMD_UVC_HOST_PROFILE*` | 默认 `n` |
| `CHERRY_USB_DEVICE_FUNC_HID_DEBUG` | `MSH_CMD_HID_RD`、`MSH_CMD_HID_WR` | 默认 `n` |
| `RT_GPIO_ENABLE_BUILTIN_CMD` / `RT_FPIOA_ENABLE_BUILTIN_CMD` / `RT_I2C_ENABLE_BUILTIN_CMD` / `RT_PWM_ENABLE_BUILTIN_CMD` / `RT_PDMA_ENABLE_BUILTIN_TESTS` / `RT_SDIO_ENABLE_REPROBE_CMD` / `RT_SPI1_ENABLE_LOOPBACK_TEST` / `RT_REGULATOR_ENABLE_BUILTIN_CMD` | 对应的 `MSH_CMD_*` 选项 | 均默认 `n` |
| `NETDEV_USING_IFCONFIG` / `PING` / `NETSTAT`、`RT_WLAN_MSH_CMD_ENABLE`、`RT_USING_SENSOR_CMD`、`AT_USING_CLI` | 对应的 `MSH_CMD_*` 选项 | 变为内部 `def_bool` 宏，由对应 `MSH_CMD_*` 自动推导 |

## 完全关闭 MSH（`RT_USING_MSH=n`）

量产镜像需要移除交互式串口 Shell 时，可在 `make rtsmart-menuconfig` 中关闭 `RT_USING_MSH`：

- 内核和板级驱动均已做 `RT_USING_MSH` / `RT_USING_FINSH` 条件编译隔离，关闭后可干净编译和链接。
- 崩溃转储使用的 `list_process()` 内部逻辑仍会保留，不影响异常现场输出。
- 若启用了 USB ADB 设备功能，`adb push` / `adb pull` 文件同步继续正常工作；不支持的 `adb shell` 打开请求会被主动回复 `A_CLSE` 拒绝，不会阻塞或卡死 ADB 同步通道。

## `devmem2` 使用说明

`devmem2` 默认启用（`MSH_CMD_DEVMEM2=y`），用于读写物理内存或外设寄存器：

```shell
devmem2 <address> [type [data]]
```

- `address`：物理地址，支持 `0x...` 十六进制或十进制，并校验物理地址位宽。
- `type`：访问宽度，可选 `b`（8 位）、`h`（16 位）、`w`（32 位，默认）、`d`（64 位）；地址必须按对应宽度自然对齐（1/2/4/8 字节）。
- `data`：可选写入值，支持 `0x...` 或十进制，写入前会检查数值是否超出对应位宽范围。

## 新增自定义命令与主机端校验

在内核或驱动中新增一条名为 `my_cmd` 的命令时：

1. 使用 `MSH_CMD_EXPORT(my_cmd, ...)` 或 `MSH_CMD_EXPORT_ALIAS(handler, my_cmd, ...)` 导出命令，并用 `#ifdef RT_USING_MSH` 包裹仅 Shell 使用的代码。
2. 在对应的 `Kconfig.msh` 中添加 `config MSH_CMD_MY_CMD`（Kconfig 名称为全大写，链接脚本会自动映射为 `FSymTab.__cmd_my_cmd`）。
3. 编译后可使用主机端校验脚本确认 `rtthread.elf` 中实际链接的命令与 `.config` 一致，并可导出各命令代码与元数据体积：

```shell
python3 src/rtsmart/rtsmart/kernel/bsp/maix3/testcase/host/test_msh_commands.py \
    src/rtsmart/rtsmart/kernel/bsp/maix3/rtthread.elf
```

脚本会自动读取同目录下的 `.config` 和 `k_autoconf_comm.h`，也可传入 `--sizes <path.csv>` 输出各命令的处理函数及元数据字节数。

## 常见问题

### 增量编译报错 `Stale rtconfig.h/.config: RT_USING_MSH is enabled, but MSH_USING_BUILT_IN_COMMANDS is missing`

这是 `genld.py` 的防错保护，用于避免旧的 `rtconfig.h`/`.config` 导致所有内置命令被链接器丢弃。SDK 顶层 `src/rtsmart/Makefile` 已将 `Kconfig*` 纳入 `.parse_config` 依赖；若从旧构建目录增量升级时仍触发该提示，可执行 `make rtsmart-clean` 后重新 `make`（或删除构建目录下的 `.parse_config` 重新生成配置）。

### 串口执行某条调试命令提示 `command not found`

按前文表格在 `make rtsmart-menuconfig` 中搜索并开启对应的 `MSH_CMD_*` 选项，重新编译并烧录固件。若涉及 `list_sensor`、`gmsl2_status` 或 `ota_*`，请同时核对 SDK 顶层 `make menuconfig` 中的对应开关。
