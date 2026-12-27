# Image Sensor Support List

The current SDK includes built-in driver support for multiple image sensor models, as listed below (for Timing, refer to each Sensor's `sensor_csi*_mode_list.c`):

| Model | Supported Timing List |
| :-- | :-- |
| GC2093 | 1920x1080@30、1920x1080@60、1280x960@90、1280x720@90 |
| OV5647 | 2592x1944@15、1920x1080@30、1280x960@45、1280x720@60、640x480@90、640x480@60 |
| IMX290 | 1920x1080@30 |
| IMX335 | 1920x1080@30（2-lane）、2592x1944@30（2-lane / 4-lane）；4-lane HDR：2592x1944 2DOL@25、3DOL@7.5。4-lane and HDR are only supported on CSI0. `CSI0 LANE NUM=4LANE` is required and `Enable 4LANE Configure` must be enabled |
| IMX415 | 2-lane：3840x2160@15、3840x2160@25、3840x2160@30、1920x1080@30、1280x720@30、1920x1080@30 HDR 2DOL（RAW12）；4-lane：3840x2160@30（only CSI0. `CSI0 LANE NUM=4LANE` is required and `Enable 4LANE Configure` must be enabled） |
| IMX675 | 2592x1944@30 |
| SC130GS | 1280x1024@90（MONO） |
| SC132GS | 1080x1280@120、640x480@240（MONO） |
| XS9950 | 1280x720@25（YUV422） |
| BF3238 | 1920x1080@30、1280x960@30 |
| OV13850 | 3840x2160@7（2-lane）；4-lane：3840x2160@27、1920x1080@30、1920x1080@60、2112x1568@30、2112x1568@60（`CSI0 LANE NUM=4LANE` is required and `Enable 4LANE Configure` must be enabled） |
| OV9732 | 1280x720@30（1-lane RAW10，IR）。Only visible in the menuconfig of `BOARD_K230_EVB` / `BOARD_K230D_EVB` |
| OV9286 | 1280x720@30、1280x720@60（2-lane RAW10，MONO）。Only visible in the menuconfig of `BOARD_K230_EVB` / `BOARD_K230D_EVB` |

```{note}
- The support list is continuously updated as the code evolves; refer to the `list_sensor` output on the board for the authoritative list
- CSI0 defaults to **2LANE**; after selecting **4LANE**, the CSI0 4-lane mode can be compiled in. `Enable CSI1` can still be compiled, but CSI0 4LANE and CSI1 cannot be initialized simultaneously at runtime (the factory wiring still shares the PHY)
- At runtime, use `sample_vicap_sensor -lane 2|4` (or `-stype`) to distinguish between 2L/4L at the same resolution. For details, see [How to Configure a Sensor](../userguide/how_to_configure_sensor.md)
- 4K Sensor limitation: capturing **YUV/RGB previews** above approximately 3072×2160 requires `VICAP_WORK_SW_TILE_MODE`, and typically only one Sensor stream is supported; `sample_vicap_sensor -ofmt 3` (RAW Dump) uses **ONLINE** by default (use `-tile 1` to force SW_TILE). See [VICAP Sensor Demo](../app_develop_guide/media/vicap.md).
```

## Sensor Bridge Chips (GMSL2 MIPI Bridge)

The SDK includes a Sensor Bridge framework that supports connecting single- or dual-channel remote MIPI CSI-2 cameras through a GMSL2 SerDes bridge (1 / 2 / 4-lane, with CSI-2 output rates of 800 / 1200 / 1500 Mbit/s):

| Bridge Chip | Role | Operating Mode and Main Specifications | Configuration Macro |
| :-- | :-- | :-- | :-- |
| MAX96716A | Dual-channel GMSL2 deserializer (receiver) | CSI-2 Tunnel mode; each link independently negotiates 3 / 6 Gbit/s; transparent transmission of multiple VCs (HDR supported); host-side `CAM_IO0` tunnel reset | `MPP_SENSOR_BRIDGE_GMSL2` |
| MAX9296A | Dual-channel GMSL2 deserializer (receiver) | Pixel mode; dual links share 3 / 6 Gbit/s; supports RAW8/10/12/14/16 and YUV422 8-bit; single VC (HDR not supported); serializer pulse reset and two-slot I2C translation | `MPP_SENSOR_BRIDGE_GMSL2` |
| MAX96717 / MAX96717F | GMSL2 serializer (camera side) | 3 / 6 Gbit/s (MAX96717F supports only 3 Gbit/s); supports MFP4 remote reference clock output and transparent transmission of custom carrier-board UART / SPI peripherals | `MPP_SENSOR_BRIDGE_GMSL2` |

For detailed wiring, address planning, and debugging, see [GMSL2 Sensor Bridge User Guide](../advanced_development_guide/how_to_use_gmsl2_bridge.md).

## Related Documentation

- [How to Configure a Sensor](../userguide/how_to_configure_sensor.md): menuconfig (including **CSI0 LANE NUM**), CSI/4LANE, application-layer `-lane` matching, ISP bin/XML switching, and `list_sensor` verification
- [GMSL2 Sensor Bridge User Guide](../advanced_development_guide/how_to_use_gmsl2_bridge.md): MAX96716A / MAX9296A + MAX96717/F bridge configuration, rate/bandwidth limitations, `gmsl2_status` diagnostics, and extension development
- [VICAP Sensor Demo](../app_develop_guide/media/vicap.md): `sample_vicap_sensor` parameters, operating modes (including `-ofmt 3` ONLINE), and Dump usage
- [How to Add a Sensor](../advanced_development_guide/how_to_add_sensor.md): integrating a new driver model from scratch, mode tables, and application-layer integration
- [How to Perform ISP Calibration](../advanced_development_guide/how_to_calibrate_isp.md)
- [How to Perform ISP Tuning](../advanced_development_guide/how_to_tune_isp.md)

## Board-Side Verification

After confirming that the target Sensor driver is enabled in the image, run `list_sensor` on the board to view the supported cameras and modes (when using a GMSL2 bridge, run `gmsl2_status` to check link and video lock status; both commands default to off under `make rtsmart-menuconfig → K230 MSH commands → Media` and require `MSH_CMD_LIST_SENSOR` / `MSH_CMD_GMSL2_STATUS`), and then run the corresponding VICAP/Sensor example for verification. For configuration steps, see [How to Configure a Sensor](../userguide/how_to_configure_sensor.md).
