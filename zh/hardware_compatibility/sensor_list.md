# 图像传感器支持列表

当前 SDK 中已内置了多种不同型号图像传感器的驱动支持，列表如下（Timing 以各 Sensor 的 `sensor_csi*_mode_list.c` 为准）：

| 型号 | 支持 Timing List |
| :-- | :-- |
| GC2093 | 1920x1080@30、1920x1080@60、1280x960@90、1280x720@90 |
| OV5647 | 2592x1944@15、1920x1080@30、1280x960@45、1280x720@60、640x480@90、640x480@60 |
| IMX290 | 1920x1080@30 |
| IMX335 | 1920x1080@30（2-lane）、2592x1944@30（2-lane / 4-lane）；4-lane HDR：2592x1944 2DOL@25、3DOL@7.5。4-lane 与 HDR 仅 CSI0，需 `CSI0 LANE NUM=4LANE` 并打开 `Enable 4LANE Configure` |
| IMX415 | 2-lane：3840x2160@15、3840x2160@25、3840x2160@30、1920x1080@30、1280x720@30、1920x1080@30 HDR 2DOL（RAW12）；4-lane：3840x2160@30（仅 CSI0，需 `CSI0 LANE NUM=4LANE` 并打开 `Enable 4LANE Configure`） |
| IMX675 | 2592x1944@30 |
| SC130GS | 1280x1024@90（MONO） |
| SC132GS | 1080x1280@120、640x480@240（MONO） |
| XS9950 | 1280x720@25（YUV422） |
| BF3238 | 1920x1080@30、1280x960@30 |
| OV13850 | 3840x2160@7（2-lane）；4-lane：3840x2160@27、1920x1080@30、1920x1080@60、2112x1568@30、2112x1568@60（需 `CSI0 LANE NUM=4LANE` 并打开 `Enable 4LANE Configure`） |
| OV9732 | 1280x720@30（1-lane RAW10，IR）。仅 `BOARD_K230_EVB` / `BOARD_K230D_EVB` 的 menuconfig 中可见 |
| OV9286 | 1280x720@30、1280x720@60（2-lane RAW10，MONO）。仅 `BOARD_K230_EVB` / `BOARD_K230D_EVB` 的 menuconfig 中可见 |

```{note}
- 支持列表会随着代码迭代持续更新；板端以 `list_sensor` 输出为准
- CSI0 默认 **2LANE**；选 **4LANE** 后可编入 CSI0 4-lane 模式。`Enable CSI1` 可继续编译，但运行时 CSI0 4LANE 与 CSI1 不能同时初始化（原厂接线仍共用 PHY）
- 同分辨率 2L/4L 运行时用 `sample_vicap_sensor -lane 2|4`（或 `-stype`）区分，详见 [如何配置 Sensor](../userguide/how_to_configure_sensor.md)
- 4K Sensor 限制：采集超过约 3072×2160 的 **YUV/RGB 预览**需 `VICAP_WORK_SW_TILE_MODE`，且通常仅一路 Sensor；`sample_vicap_sensor -ofmt 3`（RAW Dump）默认走 **ONLINE**（可用 `-tile 1` 强制 SW_TILE）。详见 [VICAP Sensor Demo](../app_develop_guide/media/vicap.md)。
```

## 传感器桥接芯片（GMSL2 MIPI Bridge）

SDK 内置 Sensor Bridge 框架，支持通过 GMSL2 SerDes 桥接接入单路或双路远端 MIPI CSI-2 摄像头（1 / 2 / 4-lane，CSI-2 输出速率支持 800 / 1200 / 1500 Mbit/s）：

| 桥接芯片 | 角色 | 工作模式与主要规格 | 配置宏 |
| :-- | :-- | :-- | :-- |
| MAX96716A | 双路 GMSL2 解串器（接收端） | CSI-2 Tunnel 模式；每链路独立协商 3 / 6 Gbit/s；透传多 VC（支持 HDR）；主机 `CAM_IO0` 隧道复位 | `MPP_SENSOR_BRIDGE_GMSL2` |
| MAX9296A | 双路 GMSL2 解串器（接收端） | Pixel 模式；双链路共享 3 / 6 Gbit/s；支持 RAW8/10/12/14/16 与 YUV422 8-bit；单 VC（不支持 HDR）；串行器脉冲复位与两槽位 I2C 翻译 | `MPP_SENSOR_BRIDGE_GMSL2` |
| MAX96717 / MAX96717F | GMSL2 串行器（相机端） | 3 / 6 Gbit/s（MAX96717F 仅支持 3 Gbit/s）；支持 MFP4 远端参考时钟输出与自定义载板 UART / SPI 外设透传 | `MPP_SENSOR_BRIDGE_GMSL2` |

详细接线、地址规划与调试见 [GMSL2 传感器桥接使用指南](../advanced_development_guide/how_to_use_gmsl2_bridge.md)。

## 相关文档

- [如何配置 Sensor](../userguide/how_to_configure_sensor.md)：menuconfig（含 **CSI0 LANE NUM**）、CSI/4LANE、应用层 `-lane` 匹配、ISP bin/XML 切换、`list_sensor` 验证
- [GMSL2 传感器桥接使用指南](../advanced_development_guide/how_to_use_gmsl2_bridge.md)：MAX96716A / MAX9296A + MAX96717/F 桥接配置、速率/带宽限制、`gmsl2_status` 诊断与扩展开发
- [VICAP Sensor Demo](../app_develop_guide/media/vicap.md)：`sample_vicap_sensor` 参数、工作模式（含 `-ofmt 3` ONLINE）、Dump 用法
- [如何增加 Sensor](../advanced_development_guide/how_to_add_sensor.md)：从零接入新型号驱动、模式表、应用层对接
- [如何进行 ISP 标定](../advanced_development_guide/how_to_calibrate_isp.md)
- [如何进行 ISP 调优](../advanced_development_guide/how_to_tune_isp.md)

## 板端验证

确认镜像中已启用目标 Sensor 驱动后，可在板端执行 `list_sensor` 查看已支持的摄像头和模式（使用 GMSL2 桥接时可执行 `gmsl2_status` 检查链路与视频锁定状态；这两条命令在 `make rtsmart-menuconfig → K230 MSH commands → Media` 中默认关闭，需启用 `MSH_CMD_LIST_SENSOR` / `MSH_CMD_GMSL2_STATUS`），再运行对应的 VICAP/Sensor 示例进行验证。配置步骤详见 [如何配置 Sensor](../userguide/how_to_configure_sensor.md)。
