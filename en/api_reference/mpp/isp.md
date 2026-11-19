# Image Signal Processing (ISP) API Reference

## Overview

The ISP interface is used for image processing device control, automatic exposure regions, and day/night mode detection. The header file is `mpi_isp_api.h`, type definitions are in `k_isp_comm.h`, and the library to link is `libisp.a`.

Ordinary camera capture is managed through the [VICAP](vicap.md) workflow. The device management interfaces on this page are only needed when direct ISP control or image processing debugging is required. Unless otherwise specified, a return value of `0` indicates success, while a non-`0` value indicates failure.

## API Reference

### Device and Capture

**Description**

Manages ISP devices, capture streams, and output frames.

**Syntax**

```c
k_s32 kd_mpi_isp_set_dev_attr(k_isp_dev dev_num, k_isp_dev_attr dev_attr);
k_s32 kd_mpi_isp_set_chn_attr(k_isp_dev dev_num, k_isp_chn chn_num,
                            k_isp_chn_attr chn_attr);
k_s32 kd_mpi_isp_init(k_isp_dev dev_num, void *database);
k_s32 kd_mpi_isp_deinit(k_isp_dev dev_num);
k_s32 kd_mpi_isp_connect(k_isp_dev dev_num);
k_s32 kd_mpi_isp_disconnect(k_isp_dev dev_num);
k_s32 kd_mpi_isp_start_stream(k_isp_dev dev_num);
k_s32 kd_mpi_isp_stop_stream(k_isp_dev dev_num);
k_s32 kd_mpi_isp_dump_frame(k_isp_dev dev_num, k_isp_chn chn_num,
                          k_vicap_dump_format foramt,
                          k_video_frame_info *vf_info, k_u32 milli_sec);
k_s32 kd_mpi_isp_dump_release(k_isp_dev dev_num, k_isp_chn chn_num,
                            const k_video_frame_info *vf_info);
k_s32 kd_mpi_isp_get_chn_buf_size(k_isp_dev dev_num, k_isp_chn chn_num);
```

**Parameters**

| Parameter | Description | Input/Output |
| --- | --- | --- |
| dev_num、chn_num | ISP device number and channel number. | Input |
| dev_attr、chn_attr | Device/channel attributes. The current header file states that these two configuration interfaces do not take effect; capture parameters should be configured through VICAP. | Input |
| database | ISP database used for initialization. | Input |
| foramt | Frame capture format. | Input |
| vf_info | Output image description during frame capture; the same frame is passed back during release. | Input/Output |
| milli_sec | Frame capture wait time, in milliseconds. | Input |

**Return Value**

`get_chn_buf_size()` returns the channel buffer size or an error value; the other interfaces return `0` on success and a non-`0` value on failure.

**Requirements**

- Header file: `mpi_isp_api.h`
- Library file: `libisp.a`

**Notes**

After each successful `dump_frame()` call, `dump_release()` must be called with the same device and channel.

### Automatic Exposure Region (ROI)

**Description**

Sets, reads, or enables AE statistics regions.

**Syntax**

```c
k_s32 kd_mpi_isp_ae_set_roi(k_isp_dev dev_num, k_isp_ae_roi user_roi);
k_s32 kd_mpi_isp_ae_get_roi(k_isp_dev dev_num, k_isp_ae_roi *user_roi);
k_s32 kd_mpi_isp_ae_roi_set_enable(k_isp_dev dev_num, k_bool enable);
k_s32 kd_mpi_isp_ae_set_roi_by_chn(k_isp_dev dev_num, k_isp_chn chn_num,
                                 k_isp_ae_roi user_roi);
```

**Parameters**

| Parameter | Description | Input/Output |
| --- | --- | --- |
| dev_num、chn_num | ISP device number and output channel number. | Input |
| user_roi | AE region; passed by value when setting and output through a pointer when reading. | Input/Output |
| enable | Whether to enable the ROI. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the corresponding module error codes. |

**Requirements**

- Header file: `mpi_isp_api.h`
- Library file: `libisp.a`

**Notes**

`set_roi_by_chn()` sets the region for the specified output channel. For the region structure and coordinate constraints, see `k_isp_ae_roi` in `k_isp_comm.h`.

<a id="day-night-detection"></a>

### Day/Night Mode Detection

**Description**

Reads exposure/color statistics or performs a single day/night switching determination.

**Syntax**

```c
k_s32 kd_mpi_isp_ir_query(k_isp_dev dev, k_isp_ir_meter *meter);
k_s32 kd_mpi_isp_ir_auto_run_once(k_isp_dev dev, k_isp_ir_auto_attr *attr);
```

**Parameters**

| Parameter | Description | Input/Output |
| --- | --- | --- |
| dev | ISP device number. | Input |
| meter | Current exposure and color statistics, of type `k_isp_ir_meter`. | Output |
| attr | Day/night detection conditions and output recommendation, of type `k_isp_ir_auto_attr`. | Input/Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the corresponding module error codes. |

**Requirements**

- Header file: `mpi_isp_api.h`
- Library file: `libisp.a`

**Notes**

`ir_query()` is not recommended for switching and does not control IR-Cut. On success, `ir_auto_run_once()` only updates `attr->suggest` and does not directly switch the IR-Cut. The application is responsible for counting consecutive recommendations, performing the switch, and reinitializing VICAP. For IR-Cut control, see [Sensor](sensor.md#ir-cut-control).

### 3A and Debugging Interfaces

**Description**

Registers the application's 3A libraries, loads images, or executes debugging commands.

**Syntax**

```c
k_s32 kd_mpi_isp_register_3alib(k_isp_dev dev_num,
    void *usr_awb_lib, void *usr_ae_lib, void *usr_af_lib);
k_s32 kd_mpi_isp_unregister_3alib(k_isp_dev dev_num);
k_s32 kd_mpi_isp_load_image(k_isp_dev dev_num,
                          const void *image_data, k_u32 data_len);
int kd_mpi_isp_tuning(char *command, k_u32 command_size,
                    char **response, k_u32 *response_size);
k_s32 kd_mpi_submodule_control(k_isp_dev dev_num);
```

**Parameters**

| Parameter | Description | Input/Output |
| --- | --- | --- |
| dev_num | ISP device number. | Input |
| usr_awb_lib、usr_ae_lib、usr_af_lib | AWB, AE, and AF libraries provided by the application. | Input |
| image_data、data_len | Input image data and its length in bytes. | Input |
| command、command_size | Debugging command and its length. | Input |
| response、response_size | Debugging response and its length. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the corresponding module error codes. |

**Requirements**

- Header file: `mpi_isp_api.h`
- Library file: `libisp.a`

**Notes**

Ordinary capture does not require directly calling `kd_mpi_submodule_control()`.

## Data Types

### k_isp_ir_meter

**Members**

Includes `exposure_index`, integration time, analog/digital gain, exposure limit, and the `rg` and `bg` ratios. `exposure_index` is the ratio of the current exposure to the current mode's AE limit.

### k_isp_ir_auto_attr

**Members**

| Member Name | Description |
| --- | --- |
| `enable` | Whether to enable the determination; when disabled, it is recommended to set it to `K_ISP_IR_SWITCH_NONE` |
| `mode` | Applies the previously actually configured `K_IRCUT_MODE_COLOR` or `K_IRCUT_MODE_IR` |
| `day2night`、`night2day` | Exposure ratio thresholds for color-to-IR and IR-to-color transitions |
| `rg_min`、`rg_max`、`bg_min`、`bg_max` | IR light color ratio window, used for IR-to-color determination |
| `suggest` | Output: `K_ISP_IR_SWITCH_NONE`, `K_ISP_IR_SWITCH_TO_IR`, or `K_ISP_IR_SWITCH_TO_COLOR` |

Color-to-IR uses exposure ratio determination; IR-to-color also requires checking whether R/G or B/G is outside the IR light window.
