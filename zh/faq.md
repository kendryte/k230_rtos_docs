# 常见问题解答

## 构建相关

### Q1：`make` 提示先执行 `make xxx_defconfig`，怎么办？

**现象**：构建前直接执行 `make`，报错要求先选择配置。
**解决**：

```bash
make list-def
make <your_board>_defconfig
make
```

---

### Q2：有的板卡只有 `k230_canmv_*_defconfig`，我想做 RTOS 镜像怎么办？

**解决**：可以先选 CanMV defconfig，再通过 `menuconfig` 改成 RTOS 目标：

1. 执行 `make k230_canmv_xxx_defconfig`
1. 执行 `make menuconfig`
1. 关闭 `CanMV Components Configuration`
1. 按需开启 `RT-Smart Configuration > Enable build Rtsmart examples`
1. 按需开启 `MPP Configuration > Enable build MPP samples`
1. 重新执行 `time make log`

---

### Q3：提示工具链缺失，如何处理？

**现象**：`make` 报工具链找不到。
**解决**：

```bash
make dl_toolchain
```

首次下载完成后再次编译即可。

---

### Q4：修改了 `src/rtsmart/mpp` 后，重新 `make` 看不到效果？

**现象**：镜像能编译，但改动未生效。
**解决**：先清理 RT-Smart 相关产物再编译：

```bash
make rtsmart-clean
make
```

## 烧录与启动

### Q5：`*.img` 和 `*.kdimg` 应该怎么选？

**建议**：

- USB 图形工具（K230BurningTool）：优先使用 `*.kdimg`
- SD 卡写盘：使用 `*.img`
- 命令行烧录（k230-flash）：通常使用 `*.img`

---

### Q6：执行 `reboot_to_upgrade` 后没进入烧录模式？

**解决**：

1. 确认烧录工具为较新版本
1. 参考烧录指南中的 patch 说明，先补丁再重试
1. 或改用硬件方式：按住 Boot 键上电进入烧录模式

参考：[`userguide/how_to_flash.md`](./userguide/how_to_flash.md)

---

### Q7：烧录成功但设备没有正常启动？

**排查顺序**：

1. 检查镜像与板卡是否匹配（defconfig 是否对应）
1. 检查启动介质是否正确（EMMC/SD）
1. 检查串口日志，确认是否卡在引导阶段
1. 重新烧录一次，避免文件损坏或中断

---

### Q8：OTA v2 如何快速使用（简要）？

K230 OTA v2 支持 eMMC、SD 卡、SPI NOR 和 SPI NAND 四种介质，内置掉电安全乒乓元数据、PUFS 硬件验签、`WDT0` 试启动保护与自动回滚。可按下面最小流程上手：

1. 在 PC 端构建得到 `*_ota.kota` 升级包（位于 `output/<defconfig>/`），或通过 `tools/gen_ota_pkg.py` 打包签名。
1. 将 `*.kota` 传到设备文件系统（例如 `/sdcard/update.kota`），或托管到 HTTP(S) 服务器配合 `ota_client.elf` 下载。
1. 在板端执行升级并重启（本地 CLI 示例）：

```bash
/sdcard/app/examples/peripheral/ota.elf flash /sdcard/update.kota
/sdcard/app/examples/peripheral/ota.elf reboot
```

1. 重启进入新槽位试启动（`TRIAL`）后，在 `CONFIG_OTA_CONFIRM_TIMEOUT_SEC`（默认 120 秒）内确认启动，否则 3 次未确认将自动回滚（若已在内核配置开启 `MSH_CMD_OTA_CONFIRM`，也可在串口直接执行 `ota_confirm`）：

```bash
/sdcard/app/examples/peripheral/ota.elf confirm
```

**注意**：

- OTA v2 推荐使用 `*_ota.kota` 签名升级包（同时向后兼容旧版 `*.kdimg`，不支持 `*.img`）。
- 生产环境建议通过 `CONFIG_OTA_PUBKEY_FILE` 与 `CONFIG_OTA_REQUIRE_SIGNATURE=y` 强制启用 PUFS 签名校验和防回滚索引。

完整机制与接口说明见：[`advanced_development_guide/how_to_use_k230_ota.md`](./advanced_development_guide/how_to_use_k230_ota.md)

## 示例与应用

### Q9：示例程序不在 `/sdcard/app`，是不是打包失败？

不一定。RT-Smart 示例默认在：

```text
/sdcard/app/examples/
```

可用如下命令检查：

```bash
cd /sdcard/app/examples
find . -name "*.elf" | head
```

---

### Q10：如何设置开机自启动某个示例？

分两种配置：

1. **运行时自启动命令**

在 `menuconfig` 中设置：

```text
RT-Smart Configuration > Rtsmart auto execute command string
```

这里是运行时命令字符串（`CONFIG_RTT_AUTO_EXEC_CMD`）。普通文件系统自启动使用板端绝对路径，例如：

```text
/sdcard/app/examples/integrated_poc/smart_ipc.elf
```

1. **镜像打包时 Fast Boot 文件路径（可用变量）**

若你要配置 Fast Boot 打包源文件路径，请在：

```text
Fast Boot Configuration > Fast boot file path
```

该项支持绝对路径，或 `tools/mkenv.mk` 导出的 `${SDK_*}` 变量（如 `${SDK_BUILD_IMAGES_DIR}`），例如：

```text
${SDK_BUILD_IMAGES_DIR}/sdcard/app/examples/integrated_poc/smart_ipc.elf
```

Fast Boot 还需要把 `CONFIG_RTT_AUTO_EXEC_CMD` 设置为 `@preload`，或设置为 `@preload` 后跟应用参数；不要使用旧入口 `/bin/preload`。完整说明见[如何使用 Fast Boot 与配置 RT-Smart 自动运行](./userguide/how_to_use_fast_boot.md)。

---

### Q11：如何确认当前固件支持哪些 Sensor？

在板端执行（需先在 `make rtsmart-menuconfig → K230 MSH commands → Media` 中启用默认关闭的 `MSH_CMD_LIST_SENSOR`；使用 GMSL2 时同时启用 `MSH_CMD_GMSL2_STATUS`）：

```bash
list_sensor
```

输出会按 CSI 列出检测到的驱动、模式和 lane 数，并在汇总中标记 `SUPPORTED` / `NOT DETECTED`。若看不到目标 sensor / 4LANE 模式，需在 `menuconfig` → `Sensor Configuration` 中：

- 勾选对应 `Enable <Sensor>`
- 需要 CSI0 4-lane 时，将 **`CSI0 LANE NUM` 设为 `4LANE`**，并打开该 Sensor 的 `Enable 4LANE Configure`
- CSI1 可编译启用，但运行时不能与 CSI0 4LANE 同时初始化；原厂接线请勿同时使用两者
- 若通过 GMSL2 MIPI 桥接接入摄像头，需勾选 `Sensor bridges`、`MAX96716A / MAX9296A dual GMSL2 receiver` 及对应 CSI 的 `Use sensor bridge`，板端可用 `gmsl2_status` 检查链路与串行器状态
- 重新编译烧录后再查 `list_sensor`

同分辨率 2L/4L 运行时用 `sample_vicap_sensor -lane 2|4` 或 `-stype` 区分。完整 demo 参数（含 `-ofmt` / `-dump` / `-tile`）见 [VICAP Sensor Demo](./app_develop_guide/media/vicap.md)。

参考：

- [`如何配置 Sensor`](./userguide/how_to_configure_sensor.md)
- [`GMSL2 传感器桥接使用指南`](./advanced_development_guide/how_to_use_gmsl2_bridge.md)
- [`VICAP Sensor Demo`](./app_develop_guide/media/vicap.md)
- [`图像传感器支持列表`](./hardware_compatibility/sensor_list.md)

## 仍未解决？

前往[社区](https://www.kendryte.com/answer/)发帖求助

建议按下面顺序提供信息，定位会更快：

1. 使用的 defconfig 名称
1. 完整报错日志（包含前后 30 行）
1. 烧录方式与镜像文件名
1. 串口启动日志关键片段

并附上你已经尝试过的命令。
