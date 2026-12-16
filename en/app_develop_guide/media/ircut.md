# IR-Cut Day/Night Switching Example

## Introduction

This example `sample_sensor_ircut` demonstrates how to switch the IR-Cut using VICAP and, in automatic mode, reinitialize after stopping the stream according to ISP recommendations.

IR-Cut is the infrared-cut filter in front of the lens. In color mode, the filter sits in front of the sensor to block infrared light, and the image is captured using visible light. In infrared mode, the filter moves away, allowing the sensor to receive infrared light for nighttime use.

Link:

```text
Sensor → VICAP DEV0 → CHN1 → VO
```

The application selects the mode through VICAP. The ISP only provides a recommendation during automatic switching; it does not actuate the filter or load configurations.

## Feature Description

The filter and the ISP configuration are two separate things and must be switched together. If only the filter is actuated while the color white balance is still in use, the infrared image will have a color cast. If only the JSON is changed without actuating the filter, daytime images will contain infrared light.

The software is divided into three layers:

| Layer | What It Does | What It Does Not Do |
| --- | --- | --- |
| `ircut_ctrl` | Outputs GPIO waveforms according to the module wiring and remembers the current mode | Does not write sensor registers, determine day or night, load JSON, or control the infrared illuminator |
| VICAP | Actuates the filter during `kd_mpi_vicap_init`; only in infrared mode does it add `-ir` to the ISP database name | Does not poll brightness or actuate the filter again during `deinit` |
| ISP | Reads the current exposure and color ratios and provides one switching recommendation | Does not stop the stream, reinitialize, or actuate GPIO |

The module reset pin is not part of IR-Cut. For example, on the current IMX415 board, GPIO9 is the CSI reset, while GPIO10 is the filter.

Use `kd_mpi_vicap_set_ircut` when switching application modes. It is bound to the ISP database name in the same initialization. Calling `kd_mpi_sensor_ircut_set` alone only actuates the pins and does not switch to the `-ir` configuration. For interface definitions, see [Sensor API](../../api_reference/mpp/sensor.md#ir-cut-control), [VICAP API](../../api_reference/mpp/vicap.md), and [ISP API](../../api_reference/mpp/isp.md#day-night-detection).

### Two Wiring Methods

There are two filter circuits, and both applications call `kd_mpi_vicap_set_ircut` without selecting the waveform themselves. The wiring method is specified in the configuration for the corresponding CSI port on the board. Each port supports only one method. The default is `None`, indicating that the port has no filter.

| | Level Hold `K_IRCUT_CTRL_LEVEL` | Pulse `K_IRCUT_CTRL_PULSE` |
| --- | --- | --- |
| Number of Pins Used | One: `level.gpio` | Two: `pulse.open_gpio` and `pulse.close_gpio` |
| Color | This pin is set to `level.color_level` and held continuously | The open pin is high and the close pin is low; after holding for `pulse.pulse_ms`, both return to `pulse.idle_level` |
| Infrared | This pin is set to the opposite level and held continuously | The open pin is low and the close pin is high; after the same pulse, both are released |
| How the Filter Is Held in Position | The driver chip or coil holds the position by level | Mechanical self-locking. The coil must be released after pulsing; otherwise, it will continue to generate heat |
| Whether the Mode Can Be Determined from the Pin Levels After Switching | The level remains on the pin. The read interface still returns the previously recorded mode | Both pins are already at the idle level, so only the previously recorded mode can be used |
| How long will it take to call? | Write it once. | Block `pulse.pulse_ms` in octl. Use 200 ms when filling 0. Do not call in frame interrupt |
| Polar Reverse | Put it on. `level.color_level` Intersect between 0 and 1. The image will pollute during the day. | Tighten your feet. |
| Current IMX415 Board | Uses this method. GPIO10, with color level 1 and infrared level 0 | This board does not use this wiring method |

`pulse.idle_level` is usually `0`. The two pins must have different numbers.

### ISP Configuration

Color and infrared use two separate configurations. Color uses the `database_name` in the sensor mode table. Infrared uses a separate configuration whose name has `-ir` appended. A sensor without this infrared configuration cannot perform IR-Cut switching. When initialization requests infrared mode, it returns unsupported and does not actuate the filter. IMX415 3840×2160 has both:

```text
Color     /bin/imx415-3840x2160_manual.json
      /bin/imx415-3840x2160_auto.json
Infrared  /bin/imx415-3840x2160-ir_manual.json
      /bin/imx415-3840x2160-ir_auto.json
```

The infrared configuration requires an `-ir` bin, or both `-ir_manual.json` and `-ir_auto.json` to exist, before switching is considered supported. The calibration XML may be provided separately as `-ir.xml`; when it is absent, packaging still generates the infrared bin and the calibration continues to use the color XML. The two sets of JSON are not merged. Sensors with only a color configuration will not generate an infrared bin.

`kd_mpi_vicap_deinit` clears the current IR-Cut request and also clears the device and channel attributes. Before the next initialization, `set_dev_attr` and `set_chn_attr` must be called again, followed by `set_ircut`. If `set_ircut` is not called, the color database remains in use and the pins are not actuated.

### Automatic Switching Criteria

The ISP returns one recommendation per call and does not move the filter. `sample_sensor_ircut -auto` polls approximately every 500 ms, and stops and reinitializes the stream only after 3 consecutive recommendations in the same direction. When the direction changes, the count restarts at 1.

Day/night detection uses the exposure ratio rather than image brightness. Once AE settles, brightness stays near the target, so bright and dark scenes can look alike. As the scene gets darker, the integration time or gain approaches the current mode's limit and `exposure_index` approaches 1.

```text
exposure_index = (integration_time_sec * again * dgain)
               / (max_integration_time_sec * max_gain)
```

The result is limited to `0..1`. The limits are the maximum integration time for channel 0 of the sensor and the maximum analog gain multiplied by the maximum digital gain. The integration time interface returns microseconds, so convert it to seconds before calculation.

R/G and B/G come from a 32×32 exposure grid, with each cell arranged as R, Gr, Gb, and B:

```text
rg = sum(R) / mean(Gr, Gb)
bg = sum(B) / mean(Gr, Gb)
```

When the grid does not yet contain data from the first frame, these two values are 0, indicating that no data has been read. A value of 0 does not participate in window comparisons and does not trigger a recommendation to switch back to color.

| Current Mode | Recommendation | Condition |
| --- | --- | --- |
| Color | Switch to infrared | `index > day2night` |
| Infrared | Switch back to color | `index < night2day`, and either R/G falls outside `[rg_min, rg_max]` or B/G falls outside `[bg_min, bg_max]` |
| Any | Do not switch | All other cases. Equality does not count as crossing the threshold |

`day2night` must be greater than `night2day`. The interval between them provides hysteresis: in color mode, the mode remains color while `index` has not exceeded `day2night`; in infrared mode, the mode remains infrared while `index` has not fallen below `night2day`. This prevents critical brightness levels from causing repeated switching.

The transition from color to infrared considers only exposure. The color window is used only when switching from infrared back to color. When the infrared illuminator turns on, the image becomes brighter and `index` drops. If both ratios remain within the illuminator's window, the scene is still an infrared scene and must not be treated as daytime. The ISP does not control the illuminator; the application controls it.

`sample_sensor_ircut -auto` hard-codes the thresholds as `day2night = 0.75` and `night2day = 0.20`. The default color window is `0.74..1.09`, which is the initial value for a gray world rather than a calibration for a specific sensor under infrared illumination. After connecting the illuminator, use `-rg` and `-bg` to change the window to the measured range.

## Supported Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `-c` | Connector type, required | None |
| `-s` | CSI index, 0–2 | 0 |
| `-stype` | `k_vicap_sensor_type`, required. Run `list_sensor` in `msh` on the board and use the type number in the output | None |
| `-ir_cut <0\|1>` | Startup mode, required. 0 for color, 1 for infrared | None |
| `-auto` | Automatically switch based on exposure | Disabled |
| `-rg <min> <max>` | Infrared lamp R/G window | 0.74 1.09 |
| `-bg <min> <max>` | Infrared lamp B/G window | 0.74 1.09 |

`-stype` Do not write to death. The number changes the Sensor opened in the Fireware, using the current board. `list_sensor` Printed `Number -> Name` Subject to. `-c` Use `list_connector` Query.

In `-auto` mode, the thresholds are `day2night = 0.75` and `night2day = 0.20`. The example polls every 500 ms and switches after 3 consecutive recommendations in the same direction. After a successful switch, it waits 2000 ms. Press `q` to exit.

## Code Location

```shell
src/rtsmart/examples/mpp/sample_sensor_ircut/
```

## Usage Instructions

### Enable IR-Cut

Enable it on the CSI port to which the filter is connected. Run `make menuconfig` in the SDK root directory, and navigate to `MPP Configuration` → `Sensor Configuration` → `Enable CSI0` (or CSI1 or CSI2), and find `CSI0 IR-Cut`. Each port has its own entry, and all default to `None`.

With `None`, this port has no filter. The sensor can still probe successfully. `kd_mpi_sensor_get_ircut_caps` returns success, but `isSupport` is 0, and `set` / `get` return an error. Requesting infrared will neither actuate the pins nor switch to the `-ir` database. If a sensor is found on this port during startup, `IR-Cut not supported` will be printed.

After selecting `Level hold, one GPIO`, two entries appear:

| Menu Entry | What to Enter |
| --- | --- |
| `CSI0 IR-Cut GPIO` | The pin connected to the filter. A value less than 0 is treated as unsupported |
| `CSI0 IR-Cut color level` | Colour level, 0 or 1 only. Infrared use opposite level |

The current IMX415 board uses this configuration. It can be written directly into `configs/k230_rtos_01studio_defconfig`:

```text
CONFIG_MPP_CSI_DEV0_IRCUT_LEVEL=y
CONFIG_MPP_CSI_DEV0_IRCUT_GPIO=10
CONFIG_MPP_CSI_DEV0_IRCUT_COLOR_LEVEL=1
```

After selecting `Pulse, two GPIOs`, the two level-hold entries are hidden and replaced with these four entries. The pin numbers below are only examples and must be replaced with the numbers from the schematic:

| Menu Entry | What to Enter |
| --- | --- |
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

CSI1, CSI2 put menu names and `CONFIG_MPP_CSI_DEV0` Yeah. `DEV0` Change it to `DEV1`, `DEV2`. Don't write these items without a filter.

Do not add the filter pin to the sensor driver or enter it in `CSI0 Reset GPIO`. The reset is used to power up the entire module and is not on the same line as the filter. Whichever sensor probes successfully on this port uses that port's wiring, so the same IMX415 driver can be used on boards with or without a filter.

After the wiring is enabled, this sensor also requires an `-ir` configuration. Only then will requesting infrared actuate the pins and load the infrared JSON. With only a color configuration, an initialization request for infrared will return unsupported before the pins are actuated.

After modifying the defconfig, regenerate and rebuild the firmware with this configuration. Only then will the new `CONFIG_MPP_CSI_DEVn_IRCUT_*` entries be included in the header file.

### Compilation

In SDK Root Directory `make menuconfig` Open `RTSMART_MPP_ENABLE_SAMPLE_SENSOR_IRCUT`, compile the first message. on-deveice and put the color on `-ir` JSON.

### Running Example

Fixed color preview:

```shell
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 0
```

Enter infrared directly:

```shell
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 1
```

Start in color mode and switch automatically. After connecting the infrared light, enter the measured ratios into `-rg` and `-bg`:

```shell
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 0 -auto
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 0 -auto -rg 0.50 0.80 -bg 0.40 0.70
```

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

The application stores the current mode. Once streaming starts, call `kd_mpi_isp_ir_auto_run_once` approximately every 500 ms and set `attr.mode` to the mode that was last initialized successfully. Follow the runtime switching sequence above only after 3 consecutive identical recommendations other than `NONE`.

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

### Interaction and Output

After startup, the current thresholds will be displayed. The following line shows the current exposure and color ratios:

During the day, when the filter is in color mode, if `index` is far below 0.75, it is recommended to remain in color mode, and the demo does not print `confirm`:

```text
[ir] auto on, start=color (filter on) day2night=0.75 night2day=0.20 rg=0.74..1.09 bg=0.74..1.09
[ir] index=0.010 rg=1.090 bg=0.950 int=0.000332s again=1.000
```

When the environment becomes darker and `index` is above 0.75 three consecutive times. Color ratios do not participate in this direction. After the third confirmation, switch to infrared, then wait for 2000 ms to allow AE to converge under the new configuration:

```text
[ir] confirm 1/3 to_ir index=0.812 rg=1.020 bg=0.980
[ir] confirm 2/3 to_ir index=0.840 rg=1.010 bg=0.970
[ir] confirm 3/3 to_ir index=0.855 rg=1.000 bg=0.960
[ir] switch color (filter on) -> ir (filter off)
[ir] switch ok, mode=ir (filter off), settle 2000 ms
```

Already in infrared mode, with the fill light illuminating the scene, `index` drops below 0.20, but R/G and B/G remain within `0.74..1.09`. It is recommended to remain in infrared mode; this `hold` message is printed only once per continuous interval:

```text
[ir] hold ir index=0.120 rg=0.820 bg=0.900
```

In infrared mode, `index` is below 0.20 and at least one of R/G or B/G is outside the window; only after three consecutive confirmations does it switch back to color mode. Changing just one ratio is sufficient; both do not need to be out of the window at the same time:

```text
[ir] confirm 1/3 to_color index=0.120 rg=1.200 bg=0.900
[ir] confirm 2/3 to_color index=0.110 rg=1.220 bg=0.880
[ir] confirm 3/3 to_color index=0.100 rg=1.250 bg=0.860
[ir] switch ir (filter off) -> color (filter on)
```

When `index` is exactly 0.75 or 0.20, no switch occurs. In color mode, no switch occurs either when `index` stays between 0.20 and 0.75. The demo does not query again during the 2000 ms after a successful switch, to avoid counting again before AE has stabilized.

If initialization fails, `restore` will be printed, and an attempt will be made to restart the stream using the mode from before the switch. If restoration also fails, `pipeline is down` will be printed before exiting.

```{admonition} Message
- First enable IR-Cut on the corresponding CSI port. With the default `None`, requesting infrared will not actuate the pins.
- The infrared JSON must be placed in `/bin` together with the color JSON. Infrared initialization will fail if the `-ir` file is missing.
- Keep AE enabled during automatic switching. The demo enables AE, AWB, and DNR3 by default.
- IMX415 may print `sensor_set_focus_power err` during startup. This is the focus power ioctl and is unrelated to the filter.
```

## Related Documentation

- [VICAP Sensor Demo](./vicap.md)
- [How to Configure the Sensor](../../userguide/how_to_configure_sensor.md)
- [VICAP API](../../api_reference/mpp/vicap.md)
- [Sensor API](../../api_reference/mpp/sensor.md#ir-cut-control)
- [ISP Day/Night Detection](../../api_reference/mpp/isp.md#day-night-detection)
