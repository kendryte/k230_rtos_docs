# Image Sensor Driver Configuration Guide

## Overview

In the K230 RTOS SDK, whether the Sensor driver is compiled into the firmware, which CSI it is attached to, whether CSI0 uses 2-lane or 4-lane mode, whether the on-chip MCLK is used, and how ISP parameters are packaged and loaded are jointly determined by **MPP Kconfig** and the VICAP API.

The configuration entry point is uniformly accessed from the SDK root directory:

```bash
make menuconfig
# Docker flow: k230 make menuconfig
```

Related code and configuration locations:

| Content | Path |
| :-- | :-- |
| Sensor / CSI / ISP installation switches | `src/rtsmart/mpp/Kconfig` → `MPP Configuration` → `Sensor Configuration` (driver submenu is located in `kernel/sensor/drivers/Kconfig`, and the bridge is located in `kernel/sensor/bridge/Kconfig`) |
| Sensor driver and mode tables | `src/rtsmart/mpp/kernel/sensor/drivers/` |
| Sensor bridge driver (GMSL2) | `src/rtsmart/mpp/kernel/sensor/bridge/` |
| Board-side `list_sensor` command | `src/rtsmart/mpp/kernel/sensor/sensor_dev.c` |
| Sensor type enumeration | `src/rtsmart/mpp/include/comm/k_sensor_comm.h` |
| Application-layer Sensor information table / detection matching | `src/rtsmart/mpp/userapps/src/sensor/mpi_sensor.c` (`kd_mpi_sensor_adapt_get_ex`) |
| ISP calibration / tuning source files | `src/rtsmart/mpp/userapps/src/sensor/config/` |
| ISP installation rules | `src/rtsmart/mpp/userapps/src/sensor/Makefile` |
| ISP loading and parsing mode | `src/rtsmart/mpp/userapps/src/vicap/src/mpi_vicap.c` |

For the list of supported models and resolutions, see [Image Sensor Support List](../hardware_compatibility/sensor_list.md). For integrating a new model from scratch, see [How to Add a Sensor](../advanced_development_guide/how_to_add_sensor.md).

## Opening menuconfig

- First select the board-level defconfig (example):

   ```bash
   make k230_rtos_01studio_defconfig
   ```

- Enter interactive configuration:

   ```bash
   make menuconfig
   ```

- Navigate to:

   ```text
   MPP Configuration
     └── Sensor Configuration
   ```

- Rebuild and flash to apply the changes:

   ```bash
   make
   ```

Menu example (`Sensor Configuration`):

![menuconfig Sensor Configuration](https://www.kendryte.com/api/imagecdn/zh/sensorconfig.png)

> The figure above is an example of the menuconfig interface. For the specific entries, refer to the `mpp/Kconfig` in the current SDK.

## How to View the Currently Supported Sensors

### Method 1: Check with menuconfig (before compilation)

Under `Sensor Configuration`, find **`Sensor Drivers Configuration`**. Each `Enable <model>` item corresponds to a driver already integrated into the SDK, for example:

- `Enable GC2093`
- `Enable OV5647`

- **Checked**: The driver is compiled into the kernel, the corresponding modes appear in the board-side `list_sensor`, and the matching ISP configurations are installed into the image according to the rules.
- **Unchecked**: This model does not appear in the current firmware.

The list is based on `src/rtsmart/mpp/kernel/sensor/drivers/Kconfig` (introduced by `src/rtsmart/mpp/Kconfig`) and increases with the SDK version.

### Method 2: Check the Board-Level defconfig

```bash
grep CONFIG_MPP_ENABLE_SENSOR_ configs/<your_board>_defconfig
grep CONFIG_MPP_CSI0_LINK_MODE_ configs/<your_board>_defconfig
```

Example:

```text
CONFIG_MPP_CSI0_LINK_MODE_2LANE=y
CONFIG_MPP_ENABLE_SENSOR_IMX335=y
CONFIG_MPP_ENABLE_SENSOR_GC2093=y
```

### Method 3: Board-side `list_sensor` (confirm whether the driver is enabled)

`list_sensor` is an RT-Smart `msh` command exported by `sensor_dev.c` (compiled only when `CONFIG_SDK_ENABLE_CANMV` is unset, and controlled by `MSH_CMD_LIST_SENSOR` under `make rtsmart-menuconfig → K230 MSH commands → Media`, which defaults to off; enable it and rebuild when needed). It first prints the currently detected drivers, supported modes, and lane counts by CSI, then lists all configured Sensor types and marks them as `SUPPORTED` or `NOT DETECTED`.

After entering `msh` through the serial port, run:

```bash
list_sensor
```

Example output:

```text
Detected Sensor Drivers:
CSI0: ov5647_csi0 (2 supported modes)
  Sensor Type List:
                  7 -> OV5647_MIPI_CSI0 (..., 2 lanes)
CSI1: no sensor driver detected
CSI2: no sensor driver detected

All Configured Sensor Types:
  [SUPPORTED]    CSI0                 7 -> OV5647_MIPI_CSI0 (..., 2 lanes)
  [NOT DETECTED]                     23 -> GC2093_MIPI_CSI0
```

Usage notes:

| Symptom | Meaning |
| :-- | :-- |
| `CSI<n>: <driver> (...)` | A driver has been detected on this CSI. The value in parentheses is the number of driver modes. |
| `CSI<n>: no sensor driver detected` | No loaded Sensor driver has been detected on this CSI. |
| `[SUPPORTED]` | The configured type appears in the detected driver mode table. |
| `[NOT DETECTED]` | The type is configured, but the corresponding driver / mode is not currently detected on the board. |
| `2 lanes` / `4 lanes` in an entry | The number of MIPI lanes used by the currently detected mode. |
| A type is present but the preview is black | The driver has been loaded. The problem is more likely related to the hardware wiring, MIPI link, or ISP parameters. |

When selecting a sensor at the application layer, use the **name / type** printed by `list_sensor`. Do not hard-code volatile numeric IDs, as the numbering changes with the Kconfig combination.

The types for CSI0 / CSI1 / CSI2 are isolated according to `CONFIG_MPP_ENABLE_CSI_DEV_n` in the enumeration (`k_sensor_comm.h`), the `list_sensor` table, and the `mpi_sensor.c` adaptation table. When a CSI is not enabled, its corresponding types are not compiled into the firmware.

## CSI0 LANE NUM（2LANE / 4LANE）

At the top of `Sensor Hardware Configuration`, there is a separate option **`CSI0 LANE NUM`** (default: **2LANE**):

```text
MPP Configuration
  └── Sensor Configuration
        ├── CSI0 LANE NUM (2LANE) --->
        │     ├── (X) 2LANE          # Default; the 4LANE option for each Sensor is hidden
        │     └── ( ) 4LANE          # CSI0 supports 2L+4L; 4LANE Configure can be enabled for each Sensor
        ├── [*] Enable CSI0  --->    # GPIO / I2C / MCLK
        ├── [*] Enable CSI1          # Can be compiled for coexistence; cannot be initialized simultaneously with CSI0 4LANE at runtime
        └── [*] Enable CSI2
```

| `CSI0 LANE NUM` | Macro | Effect |
| :-- | :-- | :-- |
| 2LANE（default） | `CONFIG_MPP_CSI0_LINK_MODE_2LANE=y` | Each `*_ENABLE_4LANE_CONFIGURE` / IMX415 is not visible or compiled |
| 4LANE | `CONFIG_MPP_CSI0_LINK_MODE_4LANE=y` | CSI0 can retain both 2-lane and 4-lane modes; `Enable CSI1` remains selectable |

Hardware note: By default, using CSI0 for 4-lane aggregation on the board consumes the PHY shared with CSI1. The software **no longer** hides CSI1 for this reason, so that customers can use CSI1 after wiring modifications/board redesign; do not enable CSI0 4LANE and CSI1 simultaneously with the original factory wiring on an unmodified board.

### How to switch to 4LANE mode

Currently, the models providing a per-sensor 4-lane switch include **IMX335**, **OV13850**, and **IMX415** (the complete IMX415 sensor is visible only in 4LANE link mode).

1. `make menuconfig` → `Sensor Configuration`
2. **`CSI0 LANE NUM` → select `4LANE`**
3. Confirm `[*] Enable CSI0`
4. Enable the target Sensor and select **`Enable 4LANE Configure`** in its submenu (IMX335 / OV13850 are enabled by default in 4LANE mode; IMX415 is enabled by default)
5. (Optional) If CSI1 is still needed after a board redesign, you can continue to select `Enable CSI1`

```text
CSI0 LANE NUM (4LANE) --->
[*] Enable CSI0
[ ] Enable CSI1          # Can remain unselected by default; enable after wiring modifications/board redesign
[*] Enable IMX335
  └── [*] IMX335 Enable 4LANE Configure
```

The same applies to OV13850 / IMX415.

Corresponding Kconfig macros:

| Option | Macro |
| :-- | :-- |
| CSI0 2LANE | `CONFIG_MPP_CSI0_LINK_MODE_2LANE` |
| CSI0 4LANE | `CONFIG_MPP_CSI0_LINK_MODE_4LANE` |
| IMX335 4-lane mode | `CONFIG_MPP_SENSOR_IMX335_ENABLE_4LANE_CONFIGURE` |
| OV13850 4-lane mode | `CONFIG_MPP_SENSOR_OV13850_ENABLE_4LANE_CONFIGURE` |
| IMX415 4-lane mode | `CONFIG_MPP_SENSOR_IMX415_ENABLE_4LANE_CONFIGURE` |

IMX335 submenu example:

![IMX335 4LANE menuconfig](https://www.kendryte.com/api/imagecdn/zh/imx335config.png)

### How to confirm after enabling it

- `.config` / defconfig contains `CONFIG_MPP_CSI0_LINK_MODE_4LANE=y`
- The corresponding `*_CSI0_4LANE_*` mode appears under `Detected Sensor Drivers` in `list_sensor` on the board (along with the still-available CSI0 2LANE mode)
- `*_CSI1_*` does not appear when `Enable CSI1` is not enabled; it appears after enabling it
- On the application side, add **`-lane 4`** when probing the resolution, or use `-stype` to specify the 4LANE type (see the next section)
- The module and ribbon cable must genuinely support 4-lane; enabling it only in software when the hardware supports only 2-lane will result in link errors or a black screen

> 4K Sensors (such as OV13850 and IMX415) are also subject to the VICAP operating mode restrictions. See [sensor_list.md](../hardware_compatibility/sensor_list.md).

## How the Application Layer Matches Sensors by Resolution / FPS / Lane

Examples such as `sample_vicap_sensor` probe modes by parameters through `kd_mpi_sensor_adapt_get_ex(config, info, lane_pref)` (`mpi_sensor.c`); `-stype` can also be used to force a specified enumeration. The legacy interface `kd_mpi_sensor_adapt_get()` is retained for compatibility, but always uses `ANY` and cannot specify a lane preference.

### Command-Line Arguments (`sample_vicap_sensor`)

See [VICAP Sensor Demo](../app_develop_guide/media/vicap.md) for the complete parameter table and examples. Common parameters related to probing include:

| Parameter | Description | Default |
| :-- | :-- | :-- |
| `-s <0\|1\|2>` | CSI port | 2 |
| `-width` / `-height` / `-fps` | Expected resolution and frame rate | 1920 / 1080 / 30 |
| `-lane <2\|4>` | Lane preference (`lane_pref`) when the resolution is the same | **ANY** (unrestricted; ties are ranked in favor of 2LANE) |
| `-stype <id>` | Force `k_vicap_sensor_type` | Not set |
| `-ofmt <0\|1\|2\|3>` | CHN0: YUV / RGB888 / RGB888P / RAW | 0 |
| `-dump <n>` | Automatically dump n frames and then exit | Interactive |
| `-tile <0\|1>` | Force SW_TILE (debugging) | 0 |

Working mode summary: `-ofmt 3` (RAW) defaults to **ONLINE**; YUV/RGB previews that exceed limits, such as 4K, use **SW_TILE**; `-tile 1` can force SW_TILE.

Examples:

```bash
# IMX335 2592×1944@30, CSI0; defaults to ANY, selecting 2-lane in a tie
./sample_vicap_sensor.elf -c <connector> -s 0 -width 2592 -height 1944 -fps 30

# Same resolution, explicitly select 4-lane (requires firmware CSI0 LANE NUM=4LANE and 4LANE Configure to be enabled)
./sample_vicap_sensor.elf -c <connector> -s 0 -width 2592 -height 1944 -fps 30 -lane 4

# RAW dump (ONLINE) and automatically save 1 frame
./sample_vicap_sensor.elf -c <connector> -s 0 -ofmt 3 -dump 1

# Force type (based on the list_sensor output on the board)
./sample_vicap_sensor.elf -c <connector> -s 0 -stype <id>
```

### `kd_mpi_sensor_adapt_get_ex` Matching Rules

The probing structure `k_vicap_probe_config` contains conditions such as `csi_num`, `width`, `height`, and `fps`, and no longer contains `lane_pref`. The caller should zero the structure and pass the lane preference through the third argument of `kd_mpi_sensor_adapt_get_ex()`; when `VICAP_MIPI_LANE_PREF_ANY=0` is used, no lane-based filtering is performed, allowing 4LANE-only sensors such as IMX415 / OV13850 at 1080p to still be detected.

1. **Candidate filtering**
   - The CSI port must equal the requested `csi_num`
   - `lane_pref=ANY`: no filtering; `=2LANE`: retain non-4LANE (including 1LANE); `=4LANE`: retain only `VICAP_MIPI_4LANE`; invalid values are treated as `ANY`; 4LANE is supported only on CSI0
   - Only sensors that can successfully `open` become candidates (actually present on the board)
2. **Ranking**: higher fps → larger width → larger height → for the same resolution, **2LANE takes priority over 4LANE**
3. **Matching priority**
   1. When `fps != 0`, first find an exact match on **width + height + fps**
   2. Then find a match on **width + height** (fps may differ)
   3. Then find a higher resolution **not smaller than** the requested width and height
   4. If none is found, the match fails

Therefore, for 2LANE / 4LANE at the same resolution: with the default `ANY`, the ranking favors 2LANE; use `-lane` / `lane_pref` to force a specific side. At compile time, `CSI0 LANE NUM` determines whether the 4LANE type is compiled into the firmware; at application runtime, 4LANE cannot be requested on CSI1/CSI2, and CSI0 4LANE and CSI1 cannot be initialized simultaneously.

## CSI and Driver Common Options

### Default CSI

- **`Default SENSOR on CSI`**: The default CSI port (0 / 1 / 2).

### Sensor Hardware Configuration

| Option | Description |
| :-- | :-- |
| **CSI0 LANE NUM** | `2LANE` (default) / `4LANE`; see the previous section |
| Enable CSI0 | When enabled, configures PowerDown / Reset / I2C / MCLK |
| Enable CSI1 | Can be compiled together with 4LANE; at runtime, CSI0 4LANE and CSI1 cannot be initialized simultaneously |
| Enable CSI2 | No PHY conflict with 4LANE; can be enabled as needed |

Common options for each CSI (once enabled):

| Option | Description |
| :-- | :-- |
| Use sensor bridge on CSI0/1/2 | Whether this CSI port is connected through a sensor bridge chip (such as GMSL2); `Sensor bridges` must be enabled first |
| PowerDown GPIO | Power pin; set to `-1` if absent |
| Reset GPIO | Reset pin; set to `-1` if absent |
| I2c Bus | For example, `i2c0` |
| MCLK num | Internal MCLK1/2/3, or an external crystal oscillator |

### Sensor Suboptions

| Option | Description |
| :-- | :-- |
| `On CSI0/1/2 Use CHIP MCLK` | Whether the Sensor uses the internal MCLK on the corresponding CSI |
| `Enable 4LANE Configure` | Additionally compiles CSI0 4-lane mode; **appears only when `CSI0 LANE NUM=4LANE`** |

### AutoFocus (Optional)

`Enable AutoFocus` → You can additionally select a voice coil motor (VCM) driver (such as DW9714P); this is required only if the hardware supports AF.

### Sensor Bridge / GMSL2 (Optional)

Under `Sensor Configuration`, select **`Sensor bridges`** (`CONFIG_MPP_ENABLE_SENSOR_BRIDGE`) and enable **`MAX96716A / MAX9296A dual GMSL2 receiver (Rev C)`** (`CONFIG_MPP_SENSOR_BRIDGE_GMSL2`), then select **`Use sensor bridge on CSIx`** (`CONFIG_MPP_CSI_DEVx_USE_BRIDGE`) in the corresponding CSI submenu to connect a GMSL2 camera bridge:

- CSI ports without `Use sensor bridge` selected skip bridge detection and directly probe a directly connected Sensor.
- If no bridge chip is detected after selection, the port automatically falls back to direct Sensor probing; once a bridge chip is identified, the port will not perform direct I2C probing even if the link is not locked.
- The board-side `gmsl2_status` command can be used to view GMSL2 link lock, video lock, CSI-2 output rate, and serializer status.
- For complete details on link mapping, CSI-2 output rate (800/1200/1500 Mbit/s), MAX9296A continuous clock, I2C address, and board-level wiring, see the [GMSL2 Sensor Bridge Guide](../advanced_development_guide/how_to_use_gmsl2_bridge.md).

## ISP Configuration: Switching Between bin and XML/JSON

### Source Files and Installation

ISP parameter source file directory:

```text
src/rtsmart/mpp/userapps/src/sensor/config/
```

Naming convention (using IMX335 2592×1944 as an example):

| File | Purpose |
| :-- | :-- |
| `imx335-2592x1944_auto.json` | Auto mode; one of the inputs for generating `.bin` |
| `imx335-2592x1944_manual.json` | Manual mode |
| `imx335-2592x1944.xml` | XML calibration / tuning parameters |

The two installation options at the top of `Sensor Configuration`:

| Option | Macro | Function |
| :-- | :-- | :-- |
| Install binary ISP configurations | `CONFIG_MPP_ISP_CONFIG_INSTALL_BIN` | Generate and install `*.bin` into the image's `bin/` |
| Install JSON and XML ISP configurations | `CONFIG_MPP_ISP_CONFIG_INSTALL_JSON_XML` | Copy matching `.json` / `.xml` files into the image's `bin/` |

Only **Enabled Sensors** have their prefix-matched ISP files installed (see `userapps/src/sensor/Makefile`).

Build artifacts are generally located at:

```text
output/<defconfig>/images/bin/
```

The path on the device is usually `/bin/`, for example, `/bin/imx335-2592x1944.bin` and `/bin/imx335-2592x1944.xml`.

### Why bin Mode Cannot “Swap ISP Files in Real Time”

Default logic (when no parsing mode is explicitly specified):

- `kd_mpi_vicap_init()` probes for `/bin/<database_name>.bin`.
- If the `.bin` exists and loads successfully, **bin mode** is used (internally represented by `VICAP_DATABASE_PARSE_HEADER`).
- The bin is a binary generated at build time by `gen_isp_config_bin`, which **bakes in** the xml/json content; changing the device-side `.xml` / `.json` at runtime **will not** automatically be reflected in the loaded bin.
- To incorporate new parameters into the bin, the source files must be changed → `make` must be run again to generate the bin → the image must be reflashed, or `/bin/*.bin` must be replaced → and then the application must be started again.

Therefore: **If ISP parameters need to be changed frequently during the tuning phase, switch to XML/JSON parsing mode.**

### How to Switch to XML/JSON Mode (Code)

Before calling **`kd_mpi_vicap_init()`**, call:

```c
#include "mpi_vicap_api.h"
#include "k_vicap_comm.h"

k_vicap_dev vicap_dev = VICAP_DEV_ID_0;

/* Force loading from /bin/<database>.xml and *_auto.json / *_manual.json */
ret = kd_mpi_vicap_set_database_parse_mode(vicap_dev, VICAP_DATABASE_PARSE_XML_JSON);
if (ret) {
    printf("set_database_parse_mode failed, ret=%d\n", ret);
    return ret;
}

ret = kd_mpi_vicap_init(vicap_dev);
```

Enum meanings (`k_vicap_comm.h`):

| Enum | Value | Actual Behavior |
| :-- | :-- | :-- |
| `VICAP_DATABASE_PARSE_XML_JSON` | 0 | Use XML + JSON, **without prioritizing bin loading** |
| `VICAP_DATABASE_PARSE_HEADER` | 1 | Force bin; initialization fails if the bin does not exist |

> HEADER once meant “header file mode” in the API comments; in the current implementation, it corresponds to **binary bin configuration**.

Many examples in the SDK (such as `examples/ai/yolo/src/pipeline.cc`) explicitly set XML/JSON before `vicap_init`:

```c
ret = kd_mpi_vicap_set_database_parse_mode(vicap_dev, VICAP_DATABASE_PARSE_XML_JSON);
ret = kd_mpi_vicap_init(vicap_dev);
```

Meanwhile, programs such as `sample_vicap_sensor` that do not call this interface automatically use bin when a `.bin` is available.

### How to Change Parameters in XML/JSON Mode

- Keep **`Install JSON and XML ISP configurations`** set to y in menuconfig to ensure that xml/json files are included in the image.
- In the application, switch to `VICAP_DATABASE_PARSE_XML_JSON` as described in the previous section.
- Modify and replace the files on the device, for example:

   ```bash
   # Push from the host side (the path depends on the actual filesystem)
   adb push imx335-2592x1944.xml /bin/
   adb push imx335-2592x1944_auto.json /bin/
   adb push imx335-2592x1944_manual.json /bin/
   ```

- **Run the application again** (`vicap_init` is required again). The ISP loads parameters during init, so **hot-swapping** an active bin memory image is **not possible** while keeping the same stream running.

The default loading paths are constructed by combining `database_name` (such as `imx335-2592x1944`) with the ISP config path (default: `/bin/`):

```text
/bin/imx335-2592x1944.xml
/bin/imx335-2592x1944_auto.json
/bin/imx335-2592x1944_manual.json
```

### Mode Selection Recommendations

| Scenario | Recommendation |
| :-- | :-- |
| Mass production / fast startup | bin (default probing is sufficient), with baked-in parameters |
| ISP calibration / tuning / frequent parameter changes | Set the code to `VICAP_DATABASE_PARSE_XML_JSON`, then restart the application after modifying xml/json |
| Explicit requirement to use bin | `kd_mpi_vicap_set_database_parse_mode(..., VICAP_DATABASE_PARSE_HEADER)` |

Calibration and tuning details:

- [How to Calibrate the ISP](../advanced_development_guide/how_to_calibrate_isp.md)
- [How to Tune the ISP](../advanced_development_guide/how_to_tune_isp.md)

## Configuration Checklist

- **`CSI0 LANE NUM`**: defaults to 2LANE; change it to 4LANE when CSI0 4-lane is required (CSI1 can be compiled, but cannot be initialized simultaneously with CSI0 4LANE).
- `Enable CSIx` must match the board wiring (GPIO / I2C / MCLK); when using GMSL2 bridging, enable `Sensor bridges`, the corresponding driver, and `Use sensor bridge` for the port.
- Check the target `Enable <Sensor>`; under 4LANE, also confirm `Enable 4LANE Configure`.
- Same-resolution 2L/4L: defaults to `lane_pref=ANY` (equal-preference ordering favors 2LANE); use `-lane 2|4` or `-stype` to force a preference.
- ISP: use bin for mass production; for tuning, switch to XML/JSON in the code and ensure json/xml is installed in `/bin/`.
- `make` → flash → **`list_sensor`** (for GMSL2 scenarios, use it together with **`gmsl2_status`**) to confirm the detected CSI / type / lane → then run the VICAP / Sensor examples.

## Related Documentation

- [Image Sensor Support List](../hardware_compatibility/sensor_list.md)
- [GMSL2 Sensor Bridge User Guide](../advanced_development_guide/how_to_use_gmsl2_bridge.md)
- [How to Add a Sensor](../advanced_development_guide/how_to_add_sensor.md)
- [How to Build the Firmware](./how_to_build.md)
- [How to Run Sample Programs](./how_to_run_samples.md)
