# Image Sensor (Sensor) API Reference

## Overview

The Sensor API is used to open, power on, initialize, switch modes, read and write registers, and adjust runtime parameters for image sensor devices. This group of interfaces primarily corresponds to the sensor driver control plane and is typically used together with VICAP and ISP.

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

**Example**

```c
k_sensor_gain gain;
gain.gain[0] = 2.0f;  // Set the gain to 2.0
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

- The integration time must be within the range supported by the sensor
- It is recommended to first call `kd_mpi_sensor_get_exposure_time_range()` to obtain the range

**Example**

```c
k_sensor_intg_time time;
time.intg_time[0] = 0.01f;  // 10ms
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
| caps | Outputs module capabilities; `isSupport` indicates whether it is supported, and `type` indicates the control method. | Output |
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

Query the capabilities before use. VICAP applications can also call `kd_mpi_vicap_set_ircut()`; for automatic determination, see [ISP Interface](isp.md#day-night-detection).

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

- **Parameter Ranges**: Before setting parameters such as gain and exposure, it is recommended to call the corresponding `get_*_range()` API to obtain the valid ranges.

- **Sensor Differences**: Different sensors may support different features and parameter ranges. Their specific capabilities are determined by the driver.

- **Concurrent Access**: Avoid having multiple threads operate on the same sensor fd simultaneously.

- **Error Handling**: A non-0 return value from any API indicates failure. Check the return value and handle the error accordingly.
