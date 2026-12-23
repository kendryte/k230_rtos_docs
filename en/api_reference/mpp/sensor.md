# Image Sensor (Sensor) API Reference

## Overview

The Sensor API is used to open, power on, initialize, switch modes, read and write registers, and adjust runtime parameters for image sensor devices. This group of interfaces primarily corresponds to the sensor driver control plane and is typically used together with VICAP and ISP.

HDR multi-exposure has no separate switch function. After the application selects DOL mode based on the sensor type, exposure and gain still call the existing interfaces, using array indices to distinguish long, short, and ultra-short frames. See [HDR](#hdr).

The current API header is located at `src/rtsmart/mpp/userapps/api/mpi_sensor_api.h`, and the related data type definitions are located in `k_sensor_comm.h` and `k_vicap_comm.h`.

## Code Location

- Header file: `src/rtsmart/mpp/userapps/api/mpi_sensor_api.h`
- Related types: `src/rtsmart/mpp/include/comm/k_sensor_comm.h`
- VICAP-related types: `src/rtsmart/mpp/include/comm/k_vicap_comm.h`

## Quick Index

### Device Lifecycle Management

- [kd_mpi_sensor_open](#kd_mpi_sensor_open)
- [kd_mpi_sensor_close](#kd_mpi_sensor_close)
- [kd_mpi_sensor_power_set](#kd_mpi_sensor_power_set)
- [kd_mpi_sensor_init](#kd_mpi_sensor_init)
- [kd_mpi_sensor_stream_enable](#kd_mpi_sensor_stream_enable)

### Device Information and Mode Management

- [kd_mpi_sensor_id_get](#kd_mpi_sensor_id_get)
- [kd_mpi_sensor_mode_get](#kd_mpi_sensor_mode_get)
- [kd_mpi_sensor_mode_set](#kd_mpi_sensor_mode_set)
- [kd_mpi_sensor_mode_enum](#kd_mpi_sensor_mode_enum)
- [kd_mpi_sensor_caps_get](#kd_mpi_sensor_caps_get)
- [kd_mpi_sensor_connection_check](#kd_mpi_sensor_connection_check)
- [kd_mpi_sensor_adapt_get](#kd_mpi_sensor_adapt_get)
- [kd_mpi_sensor_adapt_get_ex](#kd_mpi_sensor_adapt_get_ex)

### Register Access

- [kd_mpi_sensor_reg_read](#kd_mpi_sensor_reg_read)
- [kd_mpi_sensor_reg_write](#kd_mpi_sensor_reg_write)

### Exposure and Gain Control

- [kd_mpi_sensor_again_set](#kd_mpi_sensor_again_set)
- [kd_mpi_sensor_again_get](#kd_mpi_sensor_again_get)
- [kd_mpi_sensor_dgain_set](#kd_mpi_sensor_dgain_set)
- [kd_mpi_sensor_dgain_get](#kd_mpi_sensor_dgain_get)
- [kd_mpi_sensor_intg_time_set](#kd_mpi_sensor_intg_time_set)
- [kd_mpi_sensor_intg_time_get](#kd_mpi_sensor_intg_time_get)
- [kd_mpi_sensor_get_exposure_time_range](#kd_mpi_sensor_get_exposure_time_range)
- [kd_mpi_sensor_get_gain_range](#kd_mpi_sensor_get_gain_range)

### Frame Rate Control

- [kd_mpi_sensor_fps_set](#kd_mpi_sensor_fps_set)
- [kd_mpi_sensor_fps_get](#kd_mpi_sensor_fps_get)

### Image Quality Control

- [kd_mpi_sensor_isp_status_get](#kd_mpi_sensor_isp_status_get)
- [kd_mpi_sensor_blc_set](#kd_mpi_sensor_blc_set)
- [kd_mpi_sensor_wb_set](#kd_mpi_sensor_wb_set)
- [kd_mpi_sensor_tpg_set](#kd_mpi_sensor_tpg_set)
- [kd_mpi_sensor_tpg_get](#kd_mpi_sensor_tpg_get)
- [kd_mpi_sensor_expand_curve_get](#kd_mpi_sensor_expand_curve_get)
- [kd_mpi_sensor_mirror_set](#kd_mpi_sensor_mirror_set)

### OTP and Focus Control

- [kd_mpi_sensor_otpdata_get](#kd_mpi_sensor_otpdata_get)
- [kd_mpi_sensor_otpdata_set](#kd_mpi_sensor_otpdata_set)
- [kd_mpi_sensor_set_focus_pos](#kd_mpi_sensor_set_focus_pos)
- [kd_mpi_sensor_get_focus_pos](#kd_mpi_sensor_get_focus_pos)
- [kd_mpi_sensor_get_focus_caps](#kd_mpi_sensor_get_focus_caps)
- [kd_mpi_sensor_set_focus_power](#kd_mpi_sensor_set_focus_power)

### Information Query Interfaces

- [kd_mpi_sensor_list_mode](#kd_mpi_sensor_list_mode)
- [kd_mpi_sensor_get_exposure_time_range](#kd_mpi_sensor_get_exposure_time_range)
- [kd_mpi_sensor_get_gain_range](#kd_mpi_sensor_get_gain_range)
- [kd_mpi_sensor_get_focus_caps](#kd_mpi_sensor_get_focus_caps)

### HDR

- [HDR](#hdr)

### IR-Cut

- [IR-Cut Control](#ir-cut-control)
- [k_ircut_ctrl_type](#k_ircut_ctrl_type)
- [k_sensor_ircut_caps](#k_sensor_ircut_caps)

## API Reference

### Device Lifecycle Management

#### kd_mpi_sensor_open

**Description**

Opens the sensor device.

**Syntax**

```c
k_s32 kd_mpi_sensor_open(const char *sensor_name);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `sensor_name` | Type: `const char*`. Sensor name (e.g., "gc2093_csi2") | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `>= 0` | Sensor file descriptor (fd) |
| `< 0` | Failure; returns an error code |

**Notes**

- The returned fd is used for all subsequent sensor operations
- The device must be closed by calling `kd_mpi_sensor_close()` after use
- The sensor name must match the name registered in the driver

**Example**

```c
k_s32 fd = kd_mpi_sensor_open("gc2093_csi2");
if (fd < 0) {
    printf("Failed to open sensor\n");
    return -1;
}
// Use fd for subsequent operations
kd_mpi_sensor_close(fd);
```

#### kd_mpi_sensor_close

**Description**

Closes the sensor device.

**Syntax**

```c
k_s32 kd_mpi_sensor_close(k_s32 fd);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- The fd is no longer valid after the device is closed
- Must be used in conjunction with `kd_mpi_sensor_open()`

#### kd_mpi_sensor_power_set

**Description**

Sets the sensor power state.

**Syntax**

```c
k_s32 kd_mpi_sensor_power_set(k_s32 fd, k_bool on);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `on` | Type: `k_bool`. K_TRUE: power on; K_FALSE: power off | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- Initialization and configuration can only be performed after power is turned on
- Ensure that the data stream has been stopped before turning off the power

#### kd_mpi_sensor_init

**Description**

Initializes the sensor device.

**Syntax**

```c
k_s32 kd_mpi_sensor_init(k_s32 fd, k_sensor_mode mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `mode` | Type: `k_sensor_mode`. Sensor operating mode configuration | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- Must be called after power is turned on
- The mode structure must be correctly configured with parameters such as resolution and frame rate
- When a sensor is connected through a sensor bridge (such as GMSL2), the kernel first asks the bridge driver to validate lane count, data type, HDR compatibility, and bandwidth and configure the bridge endpoint (failing with an error such as `-ENOTSUP` if unsupported) before initializing the sensor

#### kd_mpi_sensor_stream_enable

**Description**

Enables or disables the sensor data stream.

**Syntax**

```c
k_s32 kd_mpi_sensor_stream_enable(k_s32 fd, k_s32 enable);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `enable` | Type: `k_s32`. 1: enable; 0: disable | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- After being enabled, the sensor begins outputting image data
- After being disabled, output stops, but the configuration is retained
- If a sensor is connected via the sensor bridge, the bridge video channel is started before the data stream is enabled, and is automatically stopped after the data stream is disabled or power is turned off

### Device Information and Mode Management

#### kd_mpi_sensor_id_get

**Description**

Gets the sensor ID.

**Syntax**

```c
k_s32 kd_mpi_sensor_id_get(k_s32 fd, k_u32 *sensor_id);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `sensor_id` | Type: `k_u32*`. Output sensor ID | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_mode_get

**Description**

Gets the current sensor mode configuration.

**Syntax**

```c
k_s32 kd_mpi_sensor_mode_get(k_s32 fd, k_sensor_mode *mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `mode` | Type: `k_sensor_mode*`. Output mode configuration | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- For bridged sensors, `mode->mipi_info.phy_freq` is populated with the bridge's K230 MIPI PHY band (`k_vicap_mipi_phy_freq`); for direct sensors it is `0`

#### kd_mpi_sensor_mode_set

**Description**

Sets the sensor operating mode.

**Syntax**

```c
k_s32 kd_mpi_sensor_mode_set(k_s32 fd, k_sensor_mode mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `mode` | Type: `k_sensor_mode`. Mode configuration | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- Switching between certain modes may require restarting the data stream
- If the sensor is connected through a sensor bridge, before switching sensor modes, the kernel first has the bridge driver validate and synchronize the mode configuration

#### kd_mpi_sensor_mode_enum

**Description**

Enumerates the modes supported by the sensor.

**Syntax**

```c
k_s32 kd_mpi_sensor_mode_enum(k_s32 fd, k_sensor_enum_mode *enum_mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `enum_mode` | Type: `k_sensor_enum_mode*`. Mode enumeration information | Input/Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_caps_get

**Description**

Gets sensor capability information.

**Syntax**

```c
k_s32 kd_mpi_sensor_caps_get(k_s32 fd, k_sensor_caps *caps);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `caps` | Type: `k_sensor_caps*`. Output capability information | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_connection_check

**Description**

Checks the sensor connection status.

**Syntax**

```c
k_s32 kd_mpi_sensor_connection_check(k_s32 fd, k_s32 *connection);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `connection` | Type: `k_s32*`. Output connection status (1: connected, 0: disconnected) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_adapt_get

**Description**

Gets sensor information according to the configuration.

**Syntax**

```c
k_s32 kd_mpi_sensor_adapt_get(k_vicap_probe_config *config, k_vicap_sensor_info *info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `config` | Type: `k_vicap_probe_config*`. Probe configuration (CSI number, resolution, frame rate) | Input |
| `info` | Type: `k_vicap_sensor_info*`. Output sensor information | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_adapt_get_ex

**Description**

Gets sensor information according to the configuration and an explicitly specified MIPI lane preference. `k_vicap_probe_config` contains only probe conditions such as CSI, resolution, and frame rate, while the lane preference is passed through the third parameter. The legacy interface `kd_mpi_sensor_adapt_get` remains compatible and always probes using `VICAP_MIPI_LANE_PREF_ANY`.

**Syntax**

```c
k_s32 kd_mpi_sensor_adapt_get_ex(k_vicap_probe_config *config, k_vicap_sensor_info *info, k_vicap_mipi_lane_pref lane_pref);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `config` | Type: `k_vicap_probe_config*`. Probe configuration (CSI number, resolution, frame rate) | Input |
| `info` | Type: `k_vicap_sensor_info*`. Output sensor information | Output |
| `lane_pref` | Type: `k_vicap_mipi_lane_pref`. `ANY`, `2LANE`, or `4LANE` probe preference | Input |

**Description**

- `ANY` does not filter by lane; for the same resolution, firmware ordering prioritizes 2LANE.
- An invalid `lane_pref` is treated as `ANY`.
- 4LANE is supported only on CSI0; passing `VICAP_MIPI_LANE_PREF_4LANE` on CSI1/CSI2 fails.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Example**

```c
k_vicap_probe_config probe_cfg = {0};
k_vicap_sensor_info sensor_info = {0};
probe_cfg.csi_num = 0;
probe_cfg.width = 2592;
probe_cfg.height = 1944;
probe_cfg.fps = 30;

k_s32 ret = kd_mpi_sensor_adapt_get_ex(
    &probe_cfg, &sensor_info, VICAP_MIPI_LANE_PREF_4LANE);
```

### Register Access

#### kd_mpi_sensor_reg_read

**Description**

Reads a sensor register.

**Syntax**

```c
k_s32 kd_mpi_sensor_reg_read(k_s32 fd, k_u32 reg_addr, k_u32 *reg_val);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `reg_addr` | Type: `k_u32`. Register address | Input |
| `reg_val` | Type: `k_u32*`. Output register value | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- Used for debugging or special configurations
- Register addresses and bit widths vary by sensor

#### kd_mpi_sensor_reg_write

**Description**

Writes a sensor register.

**Syntax**

```c
k_s32 kd_mpi_sensor_reg_write(k_s32 fd, k_u32 reg_addr, k_u32 reg_val);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `reg_addr` | Type: `k_u32`. Register address | Input |
| `reg_val` | Type: `k_u32`. Register value | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- Incorrect register configurations may cause sensor malfunction
- Refer to the sensor data sheet for recommendations

### Exposure and Gain Control

#### kd_mpi_sensor_again_set

**Description**

Sets the analog gain (Again).

**Syntax**

```c
k_s32 kd_mpi_sensor_again_set(k_s32 fd, k_sensor_gain gain);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `gain` | Type: `k_sensor_gain`. Gain value structure | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- The gain value must be within the range supported by the sensor
- It is recommended to first call `kd_mpi_sensor_get_gain_range()` to obtain the range
- In linear mode, write `gain.gain[SENSOR_LINEAR_PARAS]`. For the indices of each exposure frame in HDR, see [HDR](#hdr)

**Example**

```c
k_sensor_gain gain = {0};
gain.gain[SENSOR_LINEAR_PARAS] = 2.0f;
k_s32 ret = kd_mpi_sensor_again_set(fd, gain);
```

#### kd_mpi_sensor_again_get

**Description**

Gets the current analog gain value.

**Syntax**

```c
k_s32 kd_mpi_sensor_again_get(k_s32 fd, k_sensor_gain *gain);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `gain` | Type: `k_sensor_gain*`. Output gain value | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_dgain_set

**Description**

Sets the digital gain (Dgain).

**Syntax**

```c
k_s32 kd_mpi_sensor_dgain_set(k_s32 fd, k_sensor_gain gain);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `gain` | Type: `k_sensor_gain`. Gain value structure | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_dgain_get

**Description**

Gets the current digital gain value.

**Syntax**

```c
k_s32 kd_mpi_sensor_dgain_get(k_s32 fd, k_sensor_gain *gain);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `gain` | Type: `k_sensor_gain*`. Output gain value | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_intg_time_set

**Description**

Sets the integration time (exposure time).

**Syntax**

```c
k_s32 kd_mpi_sensor_intg_time_set(k_s32 fd, k_sensor_intg_time time);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `time` | Type: `k_sensor_intg_time`. Integration time structure (unit: seconds) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- The integration time must be within the range supported by the sensor, in seconds
- It is recommended to first call `kd_mpi_sensor_get_exposure_time_range()` to obtain the range
- In linear mode, write `time.intg_time[SENSOR_LINEAR_PARAS]`. For the indices of the exposure frames in HDR, see [HDR](#hdr)

**Example**

```c
k_sensor_intg_time time = {0};
time.intg_time[SENSOR_LINEAR_PARAS] = 0.01f;  // 10ms
k_s32 ret = kd_mpi_sensor_intg_time_set(fd, time);
```

#### kd_mpi_sensor_intg_time_get

**Description**

Gets the current integration time.

**Syntax**

```c
k_s32 kd_mpi_sensor_intg_time_get(k_s32 fd, k_sensor_intg_time *time);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `time` | Type: `k_sensor_intg_time*`. Output integration time | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_get_exposure_time_range

**Description**

Gets the exposure time range. Must be called after start

**Syntax**

```c
k_s32 kd_mpi_sensor_get_exposure_time_range(k_s32 fd, k_sensor_exposure_time_range *range);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `range` | Type: `k_sensor_exposure_time_range*`. Output exposure range (unit: microseconds) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Example**

```c
k_sensor_exposure_time_range range;
k_s32 ret = kd_mpi_sensor_get_exposure_time_range(fd, &range);
if (ret == 0) {
    printf("Exposure range: %.0f - %.0f us\n",
           range.min_intg_time_us, range.max_intg_time_us);
}
```

#### kd_mpi_sensor_get_gain_range

**Description**

Gets the gain range. Must be called after start

**Syntax**

```c
k_s32 kd_mpi_sensor_get_gain_range(k_s32 fd, k_sensor_gain_info *range);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `range` | Type: `k_sensor_gain_info*`. Output gain range | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Example**

```c
k_sensor_gain_info range;
k_s32 ret = kd_mpi_sensor_get_gain_range(fd, &range);
if (ret == 0) {
    printf("Gain range: %.2f - %.2f, step: %.6f\n",
           range.min_gain, range.max_gain, range.step_gain);
}
```

### Frame Rate Control

#### kd_mpi_sensor_fps_set

**Description**

Sets the sensor frame rate.

**Syntax**

```c
k_s32 kd_mpi_sensor_fps_set(k_s32 fd, k_u32 fps);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `fps` | Type: `k_u32`. Frame rate value | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_fps_get

**Description**

Gets the current frame rate.

**Syntax**

```c
k_s32 kd_mpi_sensor_fps_get(k_s32 fd, k_u32 *fps);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `fps` | Type: `k_u32*`. Output frame rate | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

### Image Quality Control

#### kd_mpi_sensor_isp_status_get

**Description**

Retrieves ISP status information.

**Syntax**

```c
k_s32 kd_mpi_sensor_isp_status_get(k_s32 fd, k_sensor_isp_status *isp_status);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `isp_status` | Type: `k_sensor_isp_status*`. Output ISP status | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; an error code is returned |

#### kd_mpi_sensor_blc_set

**Description**

Sets black level correction (BLC).

**Syntax**

```c
k_s32 kd_mpi_sensor_blc_set(k_s32 fd, k_sensor_blc blc);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `blc` | Type: `k_sensor_blc`. Black level correction value (including four channels: R/Gr/Gb/B) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; an error code is returned |

#### kd_mpi_sensor_wb_set

**Description**

Sets white balance (WB).

**Syntax**

```c
k_s32 kd_mpi_sensor_wb_set(k_s32 fd, k_sensor_white_balance wb);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `wb` | Type: `k_sensor_white_balance`. White balance gains (including four channels: R/Gr/Gb/B) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; an error code is returned |

#### kd_mpi_sensor_tpg_set

**Description**

Sets the test pattern generator (TPG).

**Syntax**

```c
k_s32 kd_mpi_sensor_tpg_set(k_s32 fd, k_sensor_test_pattern tpg);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `tpg` | Type: `k_sensor_test_pattern`. Test pattern configuration (enable/pattern) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; an error code is returned |

**Notes**

- TPG is used for debugging and does not depend on actual image input

#### kd_mpi_sensor_tpg_get

**Description**

Retrieves the TPG configuration.

**Syntax**

```c
k_s32 kd_mpi_sensor_tpg_get(k_s32 fd, k_sensor_test_pattern *tpg);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `tpg` | Type: `k_sensor_test_pattern*`. Output TPG configuration | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; an error code is returned |

#### kd_mpi_sensor_expand_curve_get

**Description**

Retrieves the expansion curve configuration.

**Syntax**

```c
k_s32 kd_mpi_sensor_expand_curve_get(k_s32 fd, k_sensor_compand_curve *curve);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `curve` | Type: `k_sensor_compand_curve*`. Output expansion curve configuration | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; an error code is returned |

#### kd_mpi_sensor_mirror_set

**Description**

Sets mirror flip.

**Syntax**

```c
k_s32 kd_mpi_sensor_mirror_set(k_s32 fd, k_vicap_mirror_mode mirror);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `mirror` | Type: `k_vicap_mirror_mode`. Mirror mode configuration | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; an error code is returned |

### OTP and Focus Control

#### kd_mpi_sensor_otpdata_get

**Description**

Obtains OTP data.

**Syntax**

```c
k_s32 kd_mpi_sensor_otpdata_get(k_s32 fd, void *ota_data);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `otp_data` | Type: `void*`. Output OTP data buffer | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_otpdata_set

**Description**

Sets OTP data.

**Syntax**

```c
k_s32 kd_mpi_sensor_otpdata_set(k_s32 fd, void *ota_data);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `otp_data` | Type: `void*`. OTP data buffer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- OTP write operations require caution and may be irreversible

#### kd_mpi_sensor_set_focus_pos

**Description**

Sets the focus position.

**Syntax**

```c
k_s32 kd_mpi_sensor_set_focus_pos(k_s32 fd, k_sensor_focus_pos *focus_pos);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `focus_pos` | Type: `k_sensor_focus_pos*`. Focus position configuration | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- Only sensor modules with autofocus functionality are supported

#### kd_mpi_sensor_get_focus_pos

**Description**

Obtains the current focus position.

**Syntax**

```c
k_s32 kd_mpi_sensor_get_focus_pos(k_s32 fd, k_sensor_focus_pos *focus_pos);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `focus_pos` | Type: `k_sensor_focus_pos*`. Output focus position | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_get_focus_caps

**Description**

Obtains focus capability information.

**Syntax**

```c
k_s32 kd_mpi_sensor_get_focus_caps(k_s32 fd, k_sensor_autofocus_caps *caps);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `caps` | Type: `k_sensor_autofocus_caps*`. Output focus capability information | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

#### kd_mpi_sensor_set_focus_power

**Description**

Sets the focus power state.

**Syntax**

```c
k_s32 kd_mpi_sensor_set_focus_power(k_s32 fd, k_bool power);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `fd` | Type: `k_s32`. Sensor file descriptor | Input |
| `power` | Type: `k_bool`. K_TRUE: power on, K_FALSE: power off | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

### Information Query Interface

#### kd_mpi_sensor_list_mode

**Description**

Obtains the list of modes supported by the sensor.

**Syntax**

```c
k_s32 kd_mpi_sensor_list_mode(const char *sensor_name, k_sensor_mode_list *list);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `sensor_name` | Type: `const char*`. Sensor name | Input |
| `list` | Type: `k_sensor_mode_list*`. Output mode list | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Non-`0` | Failure; returns an error code |

**Notes**

- Returns at most 6 modes
- Automatically matches the corresponding sensor_type and csi_num based on sensor_name

**Example**

```c
k_sensor_mode_list list;
k_s32 ret = kd_mpi_sensor_list_mode("gc2093_csi2", &list);
if (ret == 0) {
    for (k_u32 i = 0; i < list.count; i++) {
        printf("Mode %u: %ux%u@%ufps\n",
               i, list.modes[i].width, list.modes[i].height, list.modes[i].fps);
    }
}
```

<a id="ir-cut-control"></a>

### IR-Cut Control

**Description**

Queries the IR-Cut capabilities of a sensor module and sets or reads the color/infrared mode.

**Syntax**

```c
k_s32 kd_mpi_sensor_get_ircut_caps(k_s32 fd, k_sensor_ircut_caps *caps);
k_s32 kd_mpi_sensor_ircut_set(k_s32 fd, k_ircut_mode mode);
k_s32 kd_mpi_sensor_ircut_get(k_s32 fd, k_ircut_mode *mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | An opened sensor handle. | Input |
| caps | Outputs module capabilities. The type is [`k_sensor_ircut_caps`](#k_sensor_ircut_caps). `isSupport` indicates whether it is supported, and `type` is [`k_ircut_ctrl_type`](#k_ircut_ctrl_type). | Output |
| mode | `K_IRCUT_MODE_COLOR` (color) or `K_IRCUT_MODE_IR` (infrared); input when setting and output when reading. | Input/Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_sensor_api.h`
- Library file: `libsensor.a`

**Notes**

Query the capabilities before use. For the `type`, `level`, and `pulse` fields, see [k_ircut_ctrl_type](#k_ircut_ctrl_type) and [k_sensor_ircut_caps](#k_sensor_ircut_caps). VICAP applications can also call `kd_mpi_vicap_set_ircut()`; for automatic determination, see [ISP Interface](isp.md#day-night-detection).

### Detecting Sensors by CSI

**Description**

Detects sensor modes on CSI0, CSI1, and CSI2.

**Syntax**

```c
k_s32 kd_mpi_adapt_sensor_get(k_vicap_adapt_id *csi0_adapt_id, k_vicap_adapt_id *csi1_adapt_id, k_vicap_adapt_id *csi2_adapt_id);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| csi0_adapt_id、csi1_adapt_id、csi2_adapt_id | Three non-null result structures; `adapt_len` is the valid count, and `adapt_id` stores the matched type. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_sensor_api.h`
- Library file: `libsensor.a`

**Notes**

To detect using a specified configuration, use `kd_mpi_sensor_adapt_get()` or `kd_mpi_sensor_adapt_get_ex()`.

<a id="hdr"></a>

### HDR

**Description**

HDR enables the sensor to output multiple exposures simultaneously, with ISP stitching combining them into an image with a wider dynamic range. The current driver uses virtual channel (VC) DOL: long exposure uses VC0, short exposure uses VC1, and the ultra-short exposure of 3DOL uses VC2.

The application side selects the HDR mode according to `k_vicap_sensor_type`. After `kd_mpi_vicap_init()` encounters an HDR type with 2-frame or 3-frame VC, it enables ISP stitching, and `pipe_ctrl.bits.ahdr_enable` no longer needs to be set to 1. Exposure and gain continue to use the existing interfaces below, with array indices distinguishing the exposure frames:

```c
k_s32 kd_mpi_sensor_again_set(k_s32 fd, k_sensor_gain gain);
k_s32 kd_mpi_sensor_again_get(k_s32 fd, k_sensor_gain *gain);
k_s32 kd_mpi_sensor_dgain_set(k_s32 fd, k_sensor_gain gain);
k_s32 kd_mpi_sensor_dgain_get(k_s32 fd, k_sensor_gain *gain);
k_s32 kd_mpi_sensor_intg_time_set(k_s32 fd, k_sensor_intg_time time);
k_s32 kd_mpi_sensor_intg_time_get(k_s32 fd, k_sensor_intg_time *time);
k_s32 kd_mpi_sensor_mode_get(k_s32 fd, k_sensor_mode *mode);
k_s32 kd_mpi_vicap_get_sensor_info(k_vicap_sensor_type sensor_type, k_vicap_sensor_info *sensor_info);
```

`kd_mpi_vicap_get_sensor_info()` is declared in `mpi_vicap_api.h` and implemented in the Sensor module. It retrieves a `k_vicap_sensor_info` containing `hdr_mode` by type.

**Currently Supported Modes**

| Sensor Type | Resolution / Frame Rate | Lane | Output | VICAP `hdr_mode` | `stitching_mode` |
| --- | --- | --- | --- | --- | --- |
| `IMX415_MIPI_CSI{0,1,2}_2LANE_1920X1080_30FPS_12BIT_HDR2` | 1920x1080@30 | 2-lane, CSI0/1/2 | RAW12, VC0 long / VC1 short | `VICAP_VCID_HDR_2FRAME` | `SENSOR_STITCHING_L_AND_S` |
| `IMX335_MIPI_CSI0_4LANE_2592X1944_25FPS_10BIT_2DOL` | 2592x1944@25 | 4-lane, CSI0 only | RAW10, VC0 long / VC1 short | `VICAP_VCID_HDR_2FRAME` | `SENSOR_STITCHING_L_AND_S` |
| `IMX335_MIPI_CSI0_4LANE_2592X1944_7P5FPS_10BIT_3DOL` | 2592x1944@7.5 | 4-lane, CSI0 only | RAW10, VC0 long / VC1 short / VC2 ultra-short | `VICAP_VCID_HDR_3FRAME` | `SENSOR_STITCHING_3DOL` |

The type number varies with menuconfig. Use the board-side `list_sensor` as the authoritative source. The 4-lane and HDR configurations for IMX335 require `CSI0 LANE NUM=4LANE` and enabling `Enable 4LANE Configure`. 3DOL is recorded as 7 in `k_vicap_sensor_info.fps`.

#### k_sensor_hdr_mode

**Description**

The sensor-side HDR operating mode, stored in `k_sensor_mode.hdr_mode`.

**Syntax**

```c
typedef enum {
    SENSOR_MODE_LINEAR,
    SENSOR_MODE_HDR_STITCH,
    SENSOR_MODE_HDR_NATIVE,
} k_sensor_hdr_mode;
```

**Members**

| Member Name | Description |
| --- | --- |
| `SENSOR_MODE_LINEAR` | Linear mode with a single exposure |
| `SENSOR_MODE_HDR_STITCH` | Multiple exposures are output through virtual channels and composited by ISP stitching. The current HDR modes of IMX415 and IMX335 use this value |
| `SENSOR_MODE_HDR_NATIVE` | HDR composited internally by the sensor. Not currently used by the driver |

#### k_sensor_stitching_mode

**Description**

The stitching mode under `SENSOR_MODE_HDR_STITCH`, stored in `k_sensor_mode.stitching_mode`.

**Syntax**

```c
typedef enum {
    SENSOR_STITCHING_DUAL_DCG        = 0, /**< dual DCG mode 3x12-bit */
    SENSOR_STITCHING_3DOL            = 1, /**< dol3 frame 3x12-bit */
    SENSOR_STITCHING_LINEBYLINE      = 2, /**< 3x12-bit line by line without waiting */
    SENSOR_STITCHING_16BIT_COMPRESS  = 3, /**< 16-bit compressed data + 12-bit RAW */
    SENSOR_STITCHING_DUAL_DCG_NOWAIT = 4, /**< 2x12-bit dual DCG without waiting */
    SENSOR_STITCHING_2DOL            = 5, /**< dol2 frame or 1 CG+VS sx12-bit RAW */
    SENSOR_STITCHING_L_AND_S         = 6, /**< L+S 2x12-bit RAW */
    SENSOR_STITCHING_4DOL            = 7, /**< dol4 frame 3x12-bit */
    SENSOR_STITCHING_MAX
} k_sensor_stitching_mode;
```

**Members**

| Member Name | Description |
| --- | --- |
| `SENSOR_STITCHING_L_AND_S` | Long frame + short frame. IMX415 1080p 2DOL and IMX335 2DOL use this value |
| `SENSOR_STITCHING_3DOL` | Long frame + short frame + ultra-short frame. IMX335 3DOL uses this value |
| Other enumerations | Stitching modes reserved in the header, currently unused by the IMX415 / IMX335 HDR modes |

#### k_vicap_hdr_mode

**Description**

The HDR frame organization received by VICAP, stored in `k_vicap_sensor_info.hdr_mode`.

**Syntax**

```c
typedef enum {
    VICAP_VCID_HDR_2FRAME = 0,
    VICAP_VCID_HDR_3FRAME = 1,
    VICAP_SONY_HDR_3FRAME = 2,
    VICAP_SONY_HDR_2FRAME = 3,
    VICAP_LINERA_MODE     = 4,
} k_vicap_hdr_mode;
```

**Members**

| Member Name | Description |
| --- | --- |
| `VICAP_VCID_HDR_2FRAME` | Two-frame virtual channel HDR. VC0 is the long exposure and VC1 is the short exposure |
| `VICAP_VCID_HDR_3FRAME` | Three-frame virtual channel HDR. VC0 / VC1 / VC2 are the long, short, and ultra-short exposures, respectively |
| `VICAP_SONY_HDR_3FRAME` | Sony line information 3-frame HDR. Not used in the current sensor mode |
| `VICAP_SONY_HDR_2FRAME` | Sony line information 2-frame HDR. Not used in the current sensor mode |
| `VICAP_LINERA_MODE` | Linear mode |

#### Exposure frame indices

`k_sensor_gain.gain[4]` and `k_sensor_intg_time.intg_time[4]` use the same set of indices. The macros are defined in `k_sensor_comm.h`.

| Macro | Value | Meaning |
| --- | --- | --- |
| `SENSOR_LINEAR_PARAS` | 0 | Linear mode |
| `SENSOR_DUAL_EXP_L_PARAS` | 0 | 2-frame HDR long exposure |
| `SENSOR_DUAL_EXP_S_PARAS` | 1 | 2-frame HDR short exposure |
| `SENSOR_TRI_EXP_L_PARAS` | 0 | 3-frame HDR long exposure |
| `SENSOR_TRI_EXP_S_PARAS` | 1 | 3-frame HDR short exposure |
| `SENSOR_TRI_EXP_VS_PARAS` | 2 | 3-frame HDR very short exposure |

When read back, `cur_long_*` in `k_sensor_ae_info` corresponds to index 0, `cur_*` corresponds to index 1, and `cur_vs_*` corresponds to index 2.

**Selecting an HDR mode**

`kd_mpi_sensor_adapt_get()` and `kd_mpi_sensor_adapt_get_ex()` match only by resolution, frame rate, and lane within `VICAP_LINERA_MODE`. HDR entries with the same resolution will not be selected by these two detection interfaces.

Obtain the HDR configuration by type:

```c
k_vicap_sensor_info info;

k_s32 ret = kd_mpi_vicap_get_sensor_info(
    IMX415_MIPI_CSI0_2LANE_1920X1080_30FPS_12BIT_HDR2, &info);
if (ret == 0) {
    /* info.hdr_mode == VICAP_VCID_HDR_2FRAME
     * Fill info.width / info.height / info.fps / info.sensor_type into k_vicap_dev_attr.sensor_info
     */
}
```

On the board, you can also run `list_sensor` first to obtain the type number, then start it using `sample_vicap_sensor -c 20 -s 0 -stype <id>`. `-stype` ignores `-width`, `-height`, `-fps`, and `-lane`.

**Setting exposure and gain**

Disable AE (`pipe_ctrl.bits.ae_enable = 0`) before manual adjustment. The integration time is measured in seconds, and the driver clamps values outside the range to valid line counts based on the line time and DOL constraints of the current mode.

For IMX415 2DOL, the long exposure and short exposure, as well as the long gain and short gain, are written separately. After setting, `ae_info.hdr_ratio` is updated to the rounded value of `(long exposure × long gain) / (short exposure × short gain)`.

```c
k_sensor_intg_time time = {0};
k_sensor_gain gain = {0};

time.intg_time[SENSOR_DUAL_EXP_L_PARAS] = 0.010f;     /* Long exposure 10 ms */
time.intg_time[SENSOR_DUAL_EXP_S_PARAS] = 0.000625f;  /* Short exposure 0.625 ms */
kd_mpi_sensor_intg_time_set(fd, time);

gain.gain[SENSOR_DUAL_EXP_L_PARAS] = 4.0f;
gain.gain[SENSOR_DUAL_EXP_S_PARAS] = 4.0f;
kd_mpi_sensor_again_set(fd, gain);

kd_mpi_sensor_intg_time_get(fd, &time);
kd_mpi_sensor_again_get(fd, &gain);
```

For IMX335 2DOL / 3DOL, the remaining frames are calculated only from the long exposure at index 0: the short exposure is approximately 1/16 of the long exposure, and the very short exposure in 3DOL is approximately 1/16 of the short exposure. There is only one set of analog gain registers, and the short and very short frames follow the long frame. Values written to indices 1 and 2 do not take effect individually, and readback still returns the result for each frame using the indices shown in the table above.

The upper and lower limits for each frame are available in the `ae_info` returned by `kd_mpi_sensor_mode_get()`: `min_long_integraion_time` / `max_long_integraion_time` for the long frame, `min_integraion_time` / `max_integraion_time` for the short frame, and `min_vs_integraion_time` / `max_vs_integraion_time` for the very short frame. `kd_mpi_sensor_get_exposure_time_range()` returns only the short-frame set, in microseconds.

**Return values**

The return values of the interfaces listed above are consistent with their respective original entries: `0` indicates success, and a non-`0` value indicates failure. If the current mode is not an HDR stitching method supported by the sensor driver, the exposure and gain interfaces return a failure.

**Requirements**

- Header files: `mpi_sensor_api.h`, `k_sensor_comm.h`, `k_vicap_comm.h`; `mpi_vicap_api.h` is also required when querying by type
- Library file: `libsensor.a`

**Notes**

- An HDR sensor must be bound to DVP port 0. Port 0 corresponds to CSI0 by default. IMX415 HDR on CSI1 / CSI2 requires the port mapping to be changed first. See the description of `k_vicap_vi_dvp_port` in [VICAP](vicap.md).
- Disable 3DNR in HDR mode (`pipe_ctrl.bits.dnr3_enable = 0`). `sample_vicap_sensor` automatically disables DNR3 for HDR types.
- The digital gain interface for IMX415 HDR only records the value issued by AE; it does not write the digital gain register on the sensor side.
- When AE is enabled, AE writes the exposure and gain for each frame. If the application requires a fixed exposure, keep AE disabled.
- When connecting through a GMSL2 bridge, MAX9296A (pixel mode) forwards only a single VC per link and rejects HDR mode, returning `-ENOTSUP`; MAX96716A (tunnel mode) forwards all VCs and is not subject to this restriction. See the [GMSL2 Sensor Bridge Usage Guide](../../advanced_development_guide/how_to_use_gmsl2_bridge.md).

## Data Types

### k_ircut_ctrl_type

**Description**

The wiring method for the filter on the module. It is filled in according to the configuration of the CSI port by the sensor `probe`. The application only queries it and does not modify it.

**Syntax**

```c
typedef enum {
    K_IRCUT_CTRL_NONE  = 0,
    K_IRCUT_CTRL_LEVEL = 1,
    K_IRCUT_CTRL_PULSE = 2,
} k_ircut_ctrl_type;
```

**Members**

| Member Name | Description |
| --- | --- |
| `K_IRCUT_CTRL_NONE` | `0`. No filter. In this case, `isSupport` is 0, and the other wiring method fields are ignored |
| `K_IRCUT_CTRL_LEVEL` | `1`. One GPIO, held at a constant level. Uses `level.gpio` and `level.color_level` |
| `K_IRCUT_CTRL_PULSE` | `2`. Two GPIOs, released after the pulse. Uses `pulse.open_gpio`, `pulse.close_gpio`, `pulse.pulse_ms`, and `pulse.idle_level` |

### k_sensor_ircut_caps

**Description**

The IR-cut filter capabilities of a module. Describes the wiring method, but not the resolution or the ISP database name. `type` determines whether `level` or `pulse` is read. Both wiring methods share this memory block, and the fields in the other group are invalid.

**Syntax**

```c
typedef struct {
    k_s32 isSupport;
    k_ircut_ctrl_type type;
    union {
        struct {
            k_s32 gpio;
            k_u32 color_level;
        } level;
        struct {
            k_s32 open_gpio;
            k_s32 close_gpio;
            k_u32 pulse_ms;
            k_u32 idle_level;
        } pulse;
    };
} k_sensor_ircut_caps;
```

**Members**

| Member | Description |
| --- | --- |
| `isSupport` | A nonzero value indicates that the module has an IR-cut filter. When it is 0, `kd_mpi_sensor_ircut_set` / `kd_mpi_sensor_ircut_get` fail, while `kd_mpi_sensor_get_ircut_caps` still succeeds |
| `type` | See [`k_ircut_ctrl_type`](#k_ircut_ctrl_type) |
| `level.gpio` | The sole IR-cut filter pin for level control. Board-level GPIO number; must be `>= 0` |
| `level.color_level` | The level written to `level.gpio` in color mode; either 0 or 1. The opposite level is used for infrared mode |
| `pulse.open_gpio` | The pin pulled high for color mode in pulse mode. Board-level GPIO number; must be `>= 0` and cannot equal `pulse.close_gpio` |
| `pulse.close_gpio` | The pin pulled high for infrared mode in pulse mode. Board-level GPIO number; must be `>= 0` and cannot equal `pulse.open_gpio` |
| `pulse.pulse_ms` | Coil energization duration, in milliseconds. Either `0` or a positive value. `0` uses the module default of 200 ms |
| `pulse.idle_level` | The level to which both pins return after the pulse ends, typically 0 |

**Notes**

- Pulse mode blocks for `pulse.pulse_ms` in `kd_mpi_sensor_ircut_set`. Do not call it in a frame interrupt.
- The two pulse pins cannot have the same number.

## Typical Usage Workflow

```c
// 1. Open the sensor
k_s32 fd = kd_mpi_sensor_open("gc2093_csi2");
if (fd < 0) {
    printf("Failed to open sensor\n");
    return -1;
}

// 2. Power on
kd_mpi_sensor_power_set(fd, K_TRUE);

// 3. Initialize (configure mode)
k_sensor_mode mode;
// ... Configure the mode structure ...
kd_mpi_sensor_init(fd, mode);

// 4. Adjust parameters (optional)
kd_mpi_sensor_fps_set(fd, 30);
kd_mpi_sensor_again_set(fd, gain);

// 5. Enable the data stream
kd_mpi_sensor_stream_enable(fd, 1);

// ... Use the sensor ...

// 6. Disable the data stream
kd_mpi_sensor_stream_enable(fd, 0);

// 7. Power off
kd_mpi_sensor_power_set(fd, K_FALSE);

// 8. Close the device
kd_mpi_sensor_close(fd);
```

## Notes

- **fd Management**: All operations depend on the fd returned by `kd_mpi_sensor_open()`. You must call `kd_mpi_sensor_close()` to close it after use.

- **Call Order**: It is recommended to call the APIs in the order power on → initialize → configure → enable stream.

- **Parameter Ranges**: Before setting parameters such as gain and exposure, it is recommended to call the corresponding `get_*_range()` API to obtain the valid ranges. For the upper and lower limits of each HDR frame, see [HDR](#hdr).

- **HDR**: HDR modes with the same resolution are not automatically selected by `kd_mpi_sensor_adapt_get()`; they must be specified according to sensor type. Exposure and gain use array indices to distinguish long, short, and ultra-short frames.

- **Sensor Differences**: Different sensors may support different features and parameter ranges. Their specific capabilities are determined by the driver.

- **Concurrent Access**: Avoid having multiple threads operate on the same sensor fd simultaneously.

- **Error Handling**: A non-0 return value from any API indicates failure. Check the return value and handle the error accordingly.
