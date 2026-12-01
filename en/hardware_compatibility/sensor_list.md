# Supported Image Sensors

The current SDK includes built-in driver support for multiple image sensor models. The list is as follows (for Timing, refer to each Sensor's `sensor_csi*_mode_list.c`):

| Model | Supported Timing List |
| :-- | :-- |
| GC2093 | 1920x1080@30、1920x1080@60、1280x960@90、1280x720@90 |
| OV5647 | 2592x1944@15、1920x1080@30、1280x960@45、1280x720@60、640x480@90、640x480@60 |
| IMX290 | 1920x1080@30 |
| IMX335 | 1920x1080@30（2-lane）、2592x1944@30（2-lane / 4-lane）；4-lane HDR: 2592x1944 2DOL@25、3DOL@7.5. 4-lane and HDR are CSI0 only; requires `CSI0 LANE NUM=4LANE` and enabling `Enable 4LANE Configure` |
| IMX415 | 2-lane: 3840x2160@15、3840x2160@25、3840x2160@30、1920x1080@30、1280x720@30、1920x1080@30 HDR 2DOL (RAW12); 4-lane: 3840x2160@30 (CSI0 only; requires `CSI0 LANE NUM=4LANE` and enabling `Enable 4LANE Configure`) |
| IMX675 | 2592x1944@30 |
| SC130GS | 1280x1024@90（MONO） |
| SC132GS | 1080x1280@120、640x480@240（MONO） |
| XS9950 | 1280x720@25（YUV422） |
| BF3238 | 1920x1080@30、1280x960@30 |
| OV13850 | 3840x2160@7（2-lane）；4-lane: 3840x2160@27、1920x1080@30、1920x1080@60、2112x1568@30、2112x1568@60（requires `CSI0 LANE NUM=4LANE` and enabling `Enable 4LANE Configure`） |
| OV9732 | 1280x720@30（1-lane RAW10, IR). Visible only in the menuconfig of `BOARD_K230_EVB` / `BOARD_K230D_EVB` |
| OV9286 | 1280x720@30、1280x720@60（2-lane RAW10, MONO). Visible only in the menuconfig of `BOARD_K230_EVB` / `BOARD_K230D_EVB` |

```{note}
- Support list will be continuously updated as code overlaps; on-device based on `list_sensor` output
- CSI0 Default **2LANE**; Selection **4LANE** can then be incorporated into CSI0 4-lane mode. `Enable CSI1` can continue to compile, but CSI0 4LANE cannot be initialized at the same time as CSI1 (the original plant connection is still shared PHY)
- Same resolution 2L/4L running for `sample_vicap_sensor -lane 2|4` (or) `-stype` The difference is more detailed. [How to Configure Sensor](../userguide/how_to_configure_sensor.md)
- 4K Sensor Limit: Collection of more than approximately 3072 x 2160 **YUV/RGB Preview** Yes. `VICAP_WORK_SW_TILE_MODE` And usually only a way to Sensor; `sample_vicap_sensor -ofmt 3` (RAW DUMP) Default to go **ONLINE** Available `-tile 1` Force SW_TILE) For more details [VICAP Sensor Demo](../app_develop_guide/media/vicap.md)。
```

## Related Documentation

- [How to Configure a Sensor](../userguide/how_to_configure_sensor.md): menuconfig (including **CSI0 LANE NUM**), CSI/4LANE, application-layer `-lane` matching, ISP bin/XML switching, and `list_sensor` verification
- [VICAP Sensor Demo](../app_develop_guide/media/vicap.md): `sample_vicap_sensor` parameters, operating modes (including `-ofmt 3` ONLINE), and Dump usage
- [How to Add a Sensor](../advanced_development_guide/how_to_add_sensor.md): integrating a new model driver from scratch, mode tables, and application-layer integration
- [How to Perform ISP Calibration](../advanced_development_guide/how_to_calibrate_isp.md)
- [How to Perform ISP Tuning](../advanced_development_guide/how_to_tune_isp.md)

## Board-Side Verification

After confirming that the target Sensor driver has been enabled in the image, run `list_sensor` on the board to view the supported cameras and modes, and then run the corresponding VICAP/Sensor example for verification. For configuration steps, see [How to Configure a Sensor](../userguide/how_to_configure_sensor.md).
