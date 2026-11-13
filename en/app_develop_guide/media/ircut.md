# IR-Cut

## Introduction

IR-Cut is the infrared-cut filter in front of the lens. In color mode, the filter sits in front of the sensor to block infrared light, and the image is captured using visible light. In infrared mode, the filter moves away, allowing the sensor to receive infrared light for nighttime use.

The application selects the mode through VICAP. The ISP only provides a recommendation during automatic switching; it does not actuate the filter or load configurations.

## Feature Description

The filter and the ISP configuration are two separate things and must be switched together. If only the filter is actuated while the color white balance is still in use, the infrared image will have a color cast. If only the JSON is changed without actuating the filter, daytime images will contain infrared light.

The software is divided into three layers:

| Layer | What It Does | What It Does Not Do |
|----|--------|----------|
| `ircut_ctrl` | Outputs GPIO waveforms according to the module wiring and remembers the current mode | Does not write sensor registers, determine day or night, load JSON, or control the infrared illuminator |
| VICAP | Actuates the filter during `kd_mpi_vicap_init`; only in infrared mode does it add `-ir` to the ISP database name | Does not poll brightness or actuate the filter again during `deinit` |
| ISP | Reads the current exposure and color ratios and provides one switching recommendation | Does not stop the stream, reinitialize, or actuate GPIO |

The module reset pin is not part of IR-Cut. For example, on the current IMX415 board, GPIO9 is the CSI reset, while GPIO10 is the filter.

### Two Wiring Methods

There are two filter circuits, and both applications call `kd_mpi_vicap_set_ircut` without selecting the waveform themselves. The wiring method is specified in the configuration for the corresponding CSI port on the board. Each port supports only one method. The default is `None`, indicating that the port has no filter.

| | Level Hold `K_IRCUT_CTRL_LEVEL` | Pulse `K_IRCUT_CTRL_PULSE` |
|---|---|---|
| Number of Pins Used | One: `level.gpio` | Two: `pulse.open_gpio` and `pulse.close_gpio` |
| Color | This pin is set to `level.color_level` and held continuously | The open pin is high and the close pin is low; after holding for `pulse.pulse_ms`, both return to `pulse.idle_level` |
| Infrared | This pin is set to the opposite level and held continuously | The open pin is low and the close pin is high; after the same pulse, both are released |
| How the Filter Is Held in Position | The driver chip or coil holds the position by level | Mechanical self-locking. The coil must be released after pulsing; otherwise, it will continue to generate heat |
| Whether the Mode Can Be Determined from the Pin Levels After Switching | The level remains on the pin. The read interface still returns the previously recorded mode | Both pins are already at the idle level, so only the previously recorded mode can be used |
| Call Duration | One GPIO write | Blocks for `pulse.pulse_ms` in the ioctl. Uses 200 ms when set to 0. Do not call it from a frame interrupt |
| Reversed Polarity | Swap `level.color_level` between 0 and 1. With reversed polarity, daytime images will appear pink | Swap the two pins |
| Current IMX415 Board | Uses this method. GPIO10, with color level 1 and infrared level 0 | This board does not use this wiring method |

`pulse.idle_level` is generally 0. The two pins must not have the same number.

### ISP Configuration

Color and infrared use two separate configurations. Color uses the `database_name` in the sensor mode table. Infrared uses a separate configuration whose name has `-ir` appended. A sensor without this infrared configuration cannot perform IR-Cut switching. When initialization requests infrared mode, it returns unsupported and does not actuate the filter. IMX415 3840×2160 has both:

```text
彩色  /bin/imx415-3840x2160_manual.json
      /bin/imx415-3840x2160_auto.json
红外  /bin/imx415-3840x2160-ir_manual.json
      /bin/imx415-3840x2160-ir_auto.json
```

The infrared configuration requires an `-ir` bin, or both `-ir_manual.json` and `-ir_auto.json` to exist, before switching is considered supported. The calibration XML may be provided separately as `-ir.xml`; when it is absent, packaging still generates the infrared bin and the calibration continues to use the color XML. The two sets of JSON are not merged. Sensors with only a color configuration will not generate an infrared bin.

`kd_mpi_vicap_deinit` clears the current IR-Cut request and also clears the device and channel attributes. Before the next initialization, `set_dev_attr` and `set_chn_attr` must be called again, followed by `set_ircut`. If `set_ircut` is not called, the color database remains in use and the pins are not actuated.

### Automatic Switching Criteria

The ISP provides only one recommendation at a time and does not actuate the filter. `sample_sensor_ircut -auto` obtains a recommendation approximately every 500 ms and stops the stream and reinitializes only after three consecutive recommendations in the same direction. When the direction changes, the count restarts at 1.

The day/night signal uses exposure ratios rather than image brightness. After AE converges, brightness remains near the target, and bright and dark scenes may look similar, making it difficult to distinguish day from night. The darker the scene, the closer the integration time or gain is to the upper limit for the current mode, and the closer `exposure_index` is to 1.

```text
exposure_index = (积分时间_秒 × again × dgain)
               / (积分时间上限_秒 × 增益上限)
```

The result is limited to `0..1`. The limits are the maximum integration time for channel 0 of the sensor and the maximum analog gain multiplied by the maximum digital gain. The integration time interface returns microseconds, so convert it to seconds before calculation.

R/G and B/G come from a 32×32 exposure grid, with each cell arranged as R, Gr, Gb, and B:

```text
rg = sum(R) / mean(Gr, Gb)
bg = sum(B) / mean(Gr, Gb)
```

When the grid does not yet contain data from the first frame, these two values are 0, indicating that no data has been read. A value of 0 does not participate in window comparisons and does not trigger a recommendation to switch back to color.

| Current Mode | Recommendation | Condition |
|----------|------|------|
| Color | Switch to infrared | `index > day2night` |
| Infrared | Switch back to color | `index < night2day`, and either R/G falls outside `[rg_min, rg_max]` or B/G falls outside `[bg_min, bg_max]` |
| Any | Do not switch | All other cases. Equality does not count as crossing the threshold |

`day2night` must be greater than `night2day`. The interval between them provides hysteresis: in color mode, the mode remains color while `index` has not exceeded `day2night`; in infrared mode, the mode remains infrared while `index` has not fallen below `night2day`. This prevents critical brightness levels from causing repeated switching.

The transition from color to infrared considers only exposure. The color window is used only when switching from infrared back to color. When the infrared illuminator turns on, the image becomes brighter and `index` drops. If both ratios remain within the illuminator's window, the scene is still an infrared scene and must not be treated as daytime. The ISP does not control the illuminator; the application controls it.

`sample_sensor_ircut -auto` hard-codes the thresholds as `day2night = 0.75` and `night2day = 0.20`. The default color window is `0.74..1.09`, which is the initial value for a gray world rather than a calibration for a specific sensor under infrared illumination. After connecting the illuminator, use `-rg` and `-bg` to change the window to the measured range. The following command logs illustrate four possible outcomes:

```shell
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 0 -auto
```

It is daytime, and the filter is in the color position. `index` is well below 0.75, so the recommendation is to remain in color mode, and the demo does not print `confirm`:

```text
[ir] auto on, start=color (filter on) day2night=0.75 night2day=0.20 rg=0.74..1.09 bg=0.74..1.09
[ir] index=0.010 rg=1.090 bg=0.950 int=0.000332s again=1.000
```

The environment becomes darker, and `index` is above 0.75 three consecutive times. Color ratios do not participate in this direction. After the third confirmation, the mode switches to infrared, followed by a 2000 ms wait for AE to converge under the new configuration:

```text
[ir] confirm 1/3 to_ir index=0.812 rg=1.020 bg=0.980
[ir] confirm 2/3 to_ir index=0.840 rg=1.010 bg=0.970
[ir] confirm 3/3 to_ir index=0.855 rg=1.000 bg=0.960
[ir] switch color (filter on) -> ir (filter off)
[ir] switch ok, mode=ir (filter off), settle 2000 ms
```

Already in infrared mode, the fill light brightens the image and `index` drops below 0.20, but R/G and B/G remain within `0.74..1.09`. The recommendation is to remain in infrared mode, and this `hold` message is printed only once per continuous interval:

```text
[ir] hold ir index=0.120 rg=0.820 bg=0.900
```

In infrared mode, when `index` is below 0.20 and at least one of R/G or B/G falls outside the window, the mode switches back to color after three consecutive confirmations. Changing only one ratio is sufficient; both do not need to fall outside the window simultaneously:

```text
[ir] confirm 1/3 to_color index=0.120 rg=1.200 bg=0.900
[ir] confirm 2/3 to_color index=0.110 rg=1.220 bg=0.880
[ir] confirm 3/3 to_color index=0.100 rg=1.250 bg=0.860
[ir] switch ir (filter off) -> color (filter on)
```

No switch occurs when `index` is exactly 0.75 or 0.20. No switch occurs when `index` remains between 0.20 and 0.75 in color mode. Within 2000 ms after a successful switch, the demo does not query again, preventing another count before AE has stabilized.

## API Description

Header files: `k_sensor_comm.h`, `mpi_sensor_api.h`, `mpi_vicap_api.h`, `k_isp_comm.h`, `mpi_isp_api.h`. Library file: `libvicap.a`.

Use `kd_mpi_vicap_set_ircut` when the application switches modes. It is bound to the ISP database name in the same initialization. Calling `kd_mpi_sensor_ircut_set` separately only actuates the pins and does not switch to the `-ir` configuration.

### Data Types

#### k_ircut_mode

The mode in which the IR-cut filter is positioned. The application, VICAP, and ISP share this enumeration.

**Definition**

```c
typedef enum {
    K_IRCUT_MODE_COLOR = 0,
    K_IRCUT_MODE_IR    = 1,
} k_ircut_mode;
```

**Members**

| Member | Value | Description |
|------|------|------|
| `K_IRCUT_MODE_COLOR` | 0 | Color. The IR-cut filter blocks infrared light, and the ISP uses a database without `-ir` |
| `K_IRCUT_MODE_IR` | 1 | Infrared. The IR-cut filter moves away, and the ISP database name is appended with `-ir` |

Other values are invalid. `kd_mpi_vicap_set_ircut` and `kd_mpi_isp_ir_auto_run_once` return `K_ERR_VICAP_ILLEGAL_PARAM`.

#### k_ircut_ctrl_type

The wiring method for the IR-cut filter on the module. This is populated by the sensor `probe`. The application only queries it and does not modify it.

**Definition**

```c
typedef enum {
    K_IRCUT_CTRL_NONE  = 0,
    K_IRCUT_CTRL_LEVEL = 1,
    K_IRCUT_CTRL_PULSE = 2,
} k_ircut_ctrl_type;
```

**Members**

| Member | Value | Description |
|------|------|------|
| `K_IRCUT_CTRL_NONE` | 0 | No IR-cut filter. In this case, `isSupport` is 0, and the other wiring fields are ignored |
| `K_IRCUT_CTRL_LEVEL` | 1 | One GPIO with a maintained level. Uses `level.gpio` and `level.color_level` |
| `K_IRCUT_CTRL_PULSE` | 2 | Two GPIOs that are released after the pulse. Uses `pulse.open_gpio`, `pulse.close_gpio`, `pulse.pulse_ms`, and `pulse.idle_level` |

#### k_sensor_ircut_caps

The IR-cut filter capabilities of one module. This describes the wiring method, but not the resolution, and does not contain the ISP database name.

**Definition**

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

| Member | Value | Description |
|------|------|------|
| `isSupport` | 0 or non-zero | A non-zero value indicates that this module has an IR-cut filter. When it is 0, `set` / `get` fail, but `get_ircut_caps` still succeeds |
| `type` | See `k_ircut_ctrl_type` | Determines whether to read `level` or `pulse`. Both wiring methods share the same memory region, and the fields for the other method are invalid |
| `level.gpio` | Board-level GPIO number; must be `>= 0` | The only IR-cut filter pin for the level-maintained type. It is currently 10 for the IMX415 |
| `level.color_level` | 0 or 1 | The level written to `level.gpio` in color mode; infrared mode writes the opposite level. It is currently 1 for the IMX415 |
| `pulse.open_gpio` | Board-level GPIO number; must be `>= 0` and must not equal `pulse.close_gpio` | The pin driven high in color mode for the pulse type |
| `pulse.close_gpio` | Board-level GPIO number; must be `>= 0` and must not equal `pulse.open_gpio` | The pin driven high in infrared mode for the pulse type |
| `pulse.pulse_ms` | `0` or a positive value, in milliseconds | Coil energization time. `0` uses the module default of 200 ms |
| `pulse.idle_level` | Usually 0 | The level to which both pins return after the pulse ends |

#### k_isp_ir_meter

One exposure and color sampling result. All fields are populated internally by `kd_mpi_isp_ir_query` or `run_once`, and are read-only to the application.

**Definition**

```c
typedef struct {
    float exposure_index;
    float integration_time_s;
    float again;
    float dgain;
    float max_integration_time_s;
    float max_gain;
    float rg;
    float bg;
} k_isp_ir_meter;
```

**Members**

| Member | Value | Description |
|------|------|------|
| `exposure_index` | `0..1` | The ratio of the current exposure to the AE upper limit for this mode. The darker the scene, the closer the value is to 1. Equality with the threshold does not count as exceeding it |
| `integration_time_s` | Seconds, greater than 0 | The current integration time. The raw interface value is in microseconds, but it has already been converted to seconds here |
| `again` | Greater than 0 | The current analog gain |
| `dgain` | Greater than 0 | The current digital gain |
| `max_integration_time_s` | Seconds, greater than 0 | The integration time upper limit for channel 0, used as part of the denominator |
| `max_gain` | Greater than 0 | The analog gain upper limit multiplied by the digital gain upper limit |
| `rg` | `0`, or a ratio greater than 0 | The R/G of the 32×32 grid. `0` means that this frame has not yet been measured and must not be treated as outside the window |
| `bg` | `0`, or a ratio greater than 0 | The B/G of the 32×32 grid. It has the same meaning as `rg` |

#### k_isp_ir_switch

A suggestion provided by the ISP. It does not indicate that the IR-cut filter has already moved.

**Definition**

```c
typedef enum {
    K_ISP_IR_SWITCH_NONE = 0,
    K_ISP_IR_SWITCH_TO_IR,
    K_ISP_IR_SWITCH_TO_COLOR,
} k_isp_ir_switch;
```

**Members**

| Member | Value | Description |
|------|------|------|
| `K_ISP_IR_SWITCH_NONE` | 0 | Maintain the current mode |
| `K_ISP_IR_SWITCH_TO_IR` | 1 | Suggests switching from color to infrared |
| `K_ISP_IR_SWITCH_TO_COLOR` | 2 | Suggests switching from infrared back to color |

#### k_isp_ir_auto_attr

The thresholds and current mode passed to `kd_mpi_isp_ir_auto_run_once`. Except for `suggest`, all fields are populated by the application, and the function does not modify these inputs.

**Definition**

```c
typedef struct {
    k_bool enable;
    float day2night;
    float night2day;
    float rg_min;
    float rg_max;
    float bg_min;
    float bg_max;
    k_ircut_mode mode;
    k_isp_ir_switch suggest;
} k_isp_ir_auto_attr;
```

**Members**

| Member | Value | Description |
|------|------|------|
| `enable` | `K_TRUE` or `K_FALSE` | When `K_FALSE`, exposure is not read, and `suggest` is directly set to `NONE` |
| `day2night` | `(0, 1]`, and greater than `night2day` | The exposure ratio for switching from color to infrared. The demo uses `0.75` |
| `night2day` | `(0, 1]`, and less than `day2night` | The exposure ratio for switching from infrared back to color. The demo uses `0.20` |
| `rg_min` | Greater than 0 and less than `rg_max` | The lower bound of the IR-light R/G window. Used only when switching from infrared back to color. The demo defaults to `0.74` |
| `rg_max` | Greater than `rg_min` | The upper bound of the IR-light R/G window. The demo defaults to `1.09` |
| `bg_min` | Greater than 0 and less than `bg_max` | The lower bound of the IR-light B/G window. The demo defaults to `0.74` |
| `bg_max` | Greater than `bg_min` | The upper bound of the IR-light B/G window. The demo defaults to `1.09` |
| `mode` | `K_IRCUT_MODE_COLOR` or `K_IRCUT_MODE_IR` | The actual mode at the last successful application initialization. The ISP does not read the GPIO |
| `suggest` | See `k_isp_ir_switch` | Output. Valid only when the function returns 0 |

If `day2night` or `night2day` is not in `(0, 1]`, or `day2night <= night2day`, or the color window does not satisfy `min > 0 && max > min`, the function returns `K_ERR_VICAP_ILLEGAL_PARAM` and does not write `suggest`.

### kd_mpi_sensor_ircut_set

Switch the filter according to the module's wiring and record the mode. Does not load the ISP configuration.

**Function prototype**

```c
k_s32 kd_mpi_sensor_ircut_set(k_s32 fd, k_ircut_mode mode);
```

**Parameters**

| Parameter | Type | Description | Input/Output |
|------|------|------|-----------|
| `fd` | `k_s32` | Sensor descriptor returned by `kd_mpi_sensor_open`; must be `>= 0` | Input |
| `mode` | `k_ircut_mode` | `0` for color, `1` for infrared. Other values do not switch the pins and return an error | Input |

**Return value**

| Return value | Description |
|--------|------|
| `0` | Success; the filter has been switched according to `mode` |
| Non-`0` | Invalid descriptor, module does not support it, or `mode` is invalid |

**Notes**

- For the pulse type, this call blocks for `pulse.pulse_ms`. Do not call it in the frame interrupt.
- When the application needs to switch together with the ISP configuration, use `kd_mpi_vicap_set_ircut` instead of calling only this function.

### kd_mpi_sensor_ircut_get

Reads the mode recorded after the last successful setting. Does not read the pins. After the pulse ends, both pins are at their idle levels, so reading the pins cannot determine the current mode.

**Function prototype**

```c
k_s32 kd_mpi_sensor_ircut_get(k_s32 fd, k_ircut_mode *mode);
```

**Parameters**

| Parameter | Type | Description | Input/Output |
|------|------|------|-----------|
| `fd` | `k_s32` | Sensor descriptor; must be `>= 0` | Input |
| `mode` | `k_ircut_mode *` | Outputs `0` or `1`. The pointer must not be null | Output |

**Return value**

| Return value | Description |
|--------|------|
| `0` | Success; `*mode` has been written |
| `K_ERR_VICAP_NULL_PTR` | `mode` is null |
| Non-`0` | The module does not support an IR-cut filter, or the descriptor is invalid. In this case, `*mode` is not written |

### kd_mpi_sensor_get_ircut_caps

Queries whether this module has an IR-cut filter and whether it is level-held or pulse-driven. Does not switch the pins.

**Function prototype**

```c
k_s32 kd_mpi_sensor_get_ircut_caps(k_s32 fd, k_sensor_ircut_caps *caps);
```

**Parameters**

| Parameter | Type | Description | Input/Output |
|------|------|------|-----------|
| `fd` | `k_s32` | Sensor descriptor; must be `>= 0` | Input |
| `caps` | `k_sensor_ircut_caps *` | Outputs the capabilities. When there is no IR-cut filter, `isSupport` is 0 and all other fields are 0. The pointer must not be null | Output |

**Return value**

| Return value | Description |
|--------|------|
| `0` | Success. Returns 0 even when there is no IR-cut filter |
| `K_ERR_VICAP_NULL_PTR` | `caps` is null |
| Non-`0` | Invalid descriptor |

### kd_mpi_vicap_set_ircut

Records the mode to be used for this initialization. The call itself does not switch the pins or load the JSON.

**Function prototype**

```c
k_s32 kd_mpi_vicap_set_ircut(k_vicap_dev dev_num, k_ircut_mode mode);
```

**Parameters**

| Parameter | Type | Description | Input/Output |
|------|------|------|-----------|
| `dev_num` | `k_vicap_dev` | VICAP device number. Values `0`, `1`, and `2` correspond to `VICAP_DEV_ID_0` through `VICAP_DEV_ID_2` | Input |
| `mode` | `k_ircut_mode` | `0` for color; the database name is not changed during initialization. `1` for infrared; `-ir` is appended to `database_name` during initialization | Input |

**Return value**

| Return value | Description |
|--------|------|
| `0` | Success; the request has been recorded |
| `K_ERR_VICAP_INVALID_DEVID` | `dev_num` is not in `0..2` |
| `K_ERR_VICAP_ILLEGAL_PARAM` | `mode` is neither `0` nor `1` |

**Notes**

- Only `kd_mpi_vicap_init` switches the pins. If there is no IR-cut filter, or no corresponding `-ir` configuration, initialization fails, the database name remains in color mode, and the filter does not move.
- `kd_mpi_vicap_deinit` clears this request. It must be called again before the next initialization.
- When infrared initialization succeeds, `IR-Cut mode, isp database: <name>-ir` is printed.

**Example**

```c
kd_mpi_vicap_set_ircut(VICAP_DEV_ID_0, K_IRCUT_MODE_IR);
kd_mpi_vicap_init(VICAP_DEV_ID_0);
```

### kd_mpi_isp_ir_query

Reads the current exposure ratio and R/G and B/G. Does not examine thresholds, generate recommendations, or switch the filter.

**Function prototype**

```c
k_s32 kd_mpi_isp_ir_query(k_isp_dev dev, k_isp_ir_meter *meter);
```

**Parameters**

| Parameter | Type | Description | Input/Output |
|------|------|------|-----------|
| `dev` | `k_isp_dev` | ISP device that is already streaming. Values `0`, `1`, and `2`; the device must be `enable` and hold an ISP handle. It is the same as the current VICAP device | Input |
| `meter` | `k_isp_ir_meter *` | Outputs this sample. The pointer must not be null. On failure, the caller-provided contents are not modified | Output |

**Return value**

| Return value | Description |
|--------|------|
| `0` | Success; `meter` has been written |
| `K_ERR_VICAP_NULL_PTR` | `meter` is null |
| `K_ERR_VICAP_INVALID_DEVID` | `dev` is not in `0..2` |
| `K_ERR_VICAP_NOTREADY` | The device is not streaming, or the exposure, gain, or integration-time limit cannot be read |

**Notes**

- Call it in the application thread; it does not need to be called every frame.
- The function still succeeds when the grid is not ready, and `rg` and `bg` are 0.
- The current exposure can also be read in manual AE mode. Automatic switching is meaningful only when AE is enabled in the preview; otherwise, `exposure_index` cannot reach the limit.

### kd_mpi_isp_ir_auto_run_once

Provides a switching recommendation based on the current exposure and color window. It writes only `attr->suggest`. Consecutive confirmation, stopping the stream, and reinitialization are handled by the application.

**Function prototype**

```c
k_s32 kd_mpi_isp_ir_auto_run_once(k_isp_dev dev, k_isp_ir_auto_attr *attr);
```

**Parameters**

| Parameter | Type | Description | Input/Output |
|------|------|------|-----------|
| `dev` | `k_isp_dev` | ISP device that is already streaming, with values `0`, `1`, and `2`. When `enable` is `K_FALSE`, this device is not read | Input |
| `attr` | `k_isp_ir_auto_attr *` | Inputs the thresholds, color window, and current mode, and outputs `suggest`. The pointer must not be null. See `k_isp_ir_auto_attr` for the valid values of each field | Input, Output |

**Return value**

| Return value | Description |
|--------|------|
| `0` | Success; `attr->suggest` has been written |
| `K_ERR_VICAP_NULL_PTR` | `attr` is null |
| `K_ERR_VICAP_ILLEGAL_PARAM` | The thresholds, color window, or `mode` is outside the permitted range. `suggest` is not written |
| `K_ERR_VICAP_INVALID_DEVID` | `dev` is not in `0..2` |
| `K_ERR_VICAP_NOTREADY` | The device is not streaming, or the exposure cannot be read |

**Notes**

- When `enable == K_FALSE`, `NONE` is written directly and 0 is returned without checking whether the device is streaming.
- The absence of an IR-cut filter does not cause this function to fail. The pins are switched by the subsequent `kd_mpi_vicap_init`.
- The function does not remember the previous recommendation. The demo calls it once every 500 ms and switches only after three consecutive recommendations in the same direction.

**Example**

```c
k_isp_ir_auto_attr attr = {
    .enable = K_TRUE,
    .day2night = 0.75f,
    .night2day = 0.20f,
    .rg_min = 0.74f,
    .rg_max = 1.09f,
    .bg_min = 0.74f,
    .bg_max = 1.09f,
    .mode = K_IRCUT_MODE_COLOR,
};

kd_mpi_isp_ir_auto_run_once(ISP_DEV_ID_0, &attr);
```

## Code Location

The example is `sample_sensor_ircut`, and the preview pipeline is Sensor → VICAP DEV0 → CHN1 → VO.

```text
src/rtsmart/examples/mpp/sample_sensor_ircut/
```

## Supported Parameters

| Parameter | Description | Default |
|------|------|--------|
| `-c` | Connector type, required | None |
| `-s` | CSI index, 0–2 | 0 |
| `-stype` | `k_vicap_sensor_type`, required. Run `list_sensor` in `msh` on the board and use the type number in the output | None |
| `-ir_cut <0\|1>` | Startup mode, required. 0 for color, 1 for infrared | None |
| `-auto` | Automatically switch based on exposure | Disabled |
| `-rg <min> <max>` | Infrared lamp R/G window | 0.74 1.09 |
| `-bg <min> <max>` | Infrared lamp B/G window | 0.74 1.09 |

Do not hard-code `-stype`. The number changes depending on the sensors enabled in the firmware. Use the `number -> name` printed by `list_sensor` on the current board as the authority. Use `list_connector` to query `-c`.

The criteria for `-auto` are `day2night = 0.75` and `night2day = 0.20`. It queries once every 500 ms and switches only after three consecutive readings in the same direction. After a successful switch, it waits idly for 2000 ms. Press `q` to exit.

## Usage Instructions

### Enable IR-Cut

Enable it on the CSI port to which the filter is connected. Run `make menuconfig` in the SDK root directory, and navigate to `MPP Configuration` → `Sensor Configuration` → `Enable CSI0` (or CSI1 or CSI2), and find `CSI0 IR-Cut`. Each port has its own entry, and all default to `None`.

With `None`, this port has no filter. The sensor can still probe successfully. `kd_mpi_sensor_get_ircut_caps` returns success, but `isSupport` is 0, and `set` / `get` return an error. Requesting infrared will neither actuate the pins nor switch to the `-ir` database. If a sensor is found on this port during startup, `IR-Cut not supported` will be printed.

After selecting `Level hold, one GPIO`, two entries appear:

| Menu Entry | What to Enter |
|--------|--------|
| `CSI0 IR-Cut GPIO` | The pin connected to the filter. A value less than 0 is treated as unsupported |
| `CSI0 IR-Cut color level` | Color level, which can only be 0 or 1. Infrared uses the opposite level |

The current IMX415 board uses this configuration. It can be written directly into `configs/k230_rtos_01studio_defconfig`:

```text
CONFIG_MPP_CSI_DEV0_IRCUT_LEVEL=y
CONFIG_MPP_CSI_DEV0_IRCUT_GPIO=10
CONFIG_MPP_CSI_DEV0_IRCUT_COLOR_LEVEL=1
```

After selecting `Pulse, two GPIOs`, the two level-hold entries are hidden and replaced with these four entries. The pin numbers below are only examples and must be replaced with the numbers from the schematic:

| Menu Entry | What to Enter |
|--------|--------|
| `CSI0 IR-Cut open GPIO` | The pin to be pulled high in color mode |
| `CSI0 IR-Cut close GPIO` | The pin to be pulled high in infrared mode. It cannot be the same as the open pin |
| `CSI0 IR-Cut pulse ms` | Coil energization duration in milliseconds. If 0 is entered, the driver uses 200 ms |
| `CSI0 IR-Cut idle level` | The levels of the two pins after the pulse. This can only be 0 or 1, and 0 is generally used |

```text
CONFIG_MPP_CSI_DEV0_IRCUT_PULSE=y
CONFIG_MPP_CSI_DEV0_IRCUT_OPEN_GPIO=12
CONFIG_MPP_CSI_DEV0_IRCUT_CLOSE_GPIO=13
CONFIG_MPP_CSI_DEV0_IRCUT_PULSE_MS=200
CONFIG_MPP_CSI_DEV0_IRCUT_IDLE_LEVEL=0
```

For CSI1 and CSI2, replace the menu names and `DEV0` in `CONFIG_MPP_CSI_DEV0` with `DEV1` and `DEV2`. Do not configure these entries for ports without a filter.

Do not add the filter pin to the sensor driver or enter it in `CSI0 Reset GPIO`. The reset is used to power up the entire module and is not on the same line as the filter. Whichever sensor probes successfully on this port uses that port's wiring, so the same IMX415 driver can be used on boards with or without a filter.

After the wiring is enabled, this sensor also requires an `-ir` configuration. Only then will requesting infrared actuate the pins and load the infrared JSON. With only a color configuration, an initialization request for infrared will return unsupported before the pins are actuated.

After modifying the defconfig, regenerate and rebuild the firmware with this configuration. Only then will the new `CONFIG_MPP_CSI_DEVn_IRCUT_*` entries be included in the header file.

### Compilation

Enable `RTSMART_MPP_ENABLE_SAMPLE_SENSOR_IRCUT` in `make menuconfig` in the SDK root directory, and then rebuild the firmware. The color and `-ir` JSON files must also be placed on the board.

### Manually Specify the Startup Mode

Call it once before `kd_mpi_vicap_init`. The device and channel attributes must be set first.

```c
kd_mpi_vicap_set_dev_attr(dev, dev_attr);
kd_mpi_vicap_set_chn_attr(dev, chn, chn_attr);
kd_mpi_vicap_set_ircut(dev, K_IRCUT_MODE_COLOR);   /* or K_IRCUT_MODE_IR */
kd_mpi_vicap_init(dev);
kd_mpi_vicap_start_stream(dev);
```

After successful initialization, the filter is already in position, and the ISP has loaded the corresponding JSON. VO binding can be completed before this initialization and does not need to be unbound during switching.

### Switching During Runtime

`deinit` clears the IR-Cut request and device attributes, so the sequence is to stop the stream, deinitialize, reset the attributes, call `set_ircut` again, initialize, and start the stream.

```text
kd_mpi_vicap_stop_stream(dev)
kd_mpi_vicap_deinit(dev)
kd_mpi_vicap_set_dev_attr(dev, dev_attr)
kd_mpi_vicap_set_chn_attr(dev, chn, chn_attr)
kd_mpi_vicap_set_ircut(dev, new_mode)
kd_mpi_vicap_init(dev)
kd_mpi_vicap_start_stream(dev)
```

If initialization fails, do not update the mode saved by the application. Repeat the setup and initialization above using the original mode to restore the preview.

### Automatic Switching

The application saves the current mode. After the stream starts, call `kd_mpi_isp_ir_auto_run_once` approximately every 500 ms and enter the mode from the last successful initialization in `attr.mode`. It is recommended that the same non-`NONE` value appear three consecutive times before performing the runtime switching sequence above. Reset the counter whenever the direction changes.

```c
k_isp_ir_auto_attr attr = {
    .enable = K_TRUE,
    .day2night = 0.75f,
    .night2day = 0.20f,
    .rg_min = 0.74f,
    .rg_max = 1.09f,
    .bg_min = 0.74f,
    .bg_max = 1.09f,
    .mode = current,
};

kd_mpi_isp_ir_auto_run_once(isp, &attr);
```

After a successful switch, change `current` to the new mode and wait idly for approximately 2 seconds to allow the AE to converge. Do not include this wait in `run_once`. If initialization fails, `current` retains its old value.

`0.75` and `0.20` are the demo's initial values. `0.74..1.09` is the starting window for a grayscale world, not the calibrated value for a particular sensor under infrared illumination. After connecting the infrared lamp, use the `rg` and `bg` values in the logs to narrow the window so that both ratios fall within it while the lamp is on.

### Example

Fixed color preview:

```shell
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 0
```

Start directly in infrared mode:

```shell
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 1
```

Start in color mode and switch automatically. After connecting the infrared lamp, enter the measured ratios in `-rg` and `-bg`:

```shell
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 0 -auto
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 0 -auto -rg 0.50 0.80 -bg 0.40 0.70
```

After startup, the current thresholds will be displayed. The following line shows the current exposure and color ratios:

```text
[ir] auto on, start=color (filter on) day2night=0.75 night2day=0.20 rg=0.74..1.09 bg=0.74..1.09
[ir] index=0.010 rg=1.090 bg=0.950 int=0.000332s again=1.000
```

Confirmation and switching:

```text
[ir] confirm 1/3 to_ir index=0.812 rg=1.020 bg=0.980
[ir] switch color (filter on) -> ir (filter off)
[ir] switch ok, mode=ir (filter off), settle 2000 ms
```

In infrared mode, if the exposure is already below `night2day` but both ratios remain within the window, the following message is printed only once:

```text
[ir] hold ir index=0.120 rg=0.820 bg=0.900
```

If initialization fails, `restore` will be printed, and an attempt will be made to restart the stream using the mode from before the switch. If restoration also fails, `pipeline is down` will be printed before exiting.

```{admonition} Tip
- First enable IR-Cut on the corresponding CSI port. With the default `None`, requesting infrared will not actuate the pins.
- The infrared JSON must be placed in `/bin` together with the color JSON. Infrared initialization will fail if the `-ir` file is missing.
- Keep AE enabled during automatic switching. The demo enables AE, AWB, and DNR3 by default.
- IMX415 may print `sensor_set_focus_power err` during startup. This is the focus power ioctl and is unrelated to the filter.
```

## Related Documentation

- [VICAP Sensor Demo](./vicap.md)
- [How to Configure the Sensor](../../userguide/how_to_configure_sensor.md)
- [VICAP API](../../api_reference/mpp/vicap.md)
- [Sensor API](../../api_reference/mpp/sensor.md)
