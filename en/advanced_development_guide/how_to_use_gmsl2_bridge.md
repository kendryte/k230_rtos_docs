# GMSL2 Sensor Bridge (MIPI Bridge) User Guide

This document introduces the **Sensor Bridge** framework and **GMSL2 MIPI Bridge** driver in the K230 RTOS SDK, covering menu configuration, link and bandwidth parameters for MAX96716A / MAX9296A receivers and MAX96717 / MAX96717F serializers, virtual I2C bus and address mapping, board wiring configuration, peripheral pass-through, board-side debugging commands, capture limitations, custom bridge driver integration, and host-side unit testing.

> Related source code locations:
>
> - Sensor Bridge core framework: `src/rtsmart/mpp/kernel/sensor/bridge/sensor_bridge.h`, `sensor_bridge.c`, `Kconfig`, `Makefile`
> - GMSL2 Bridge driver: `src/rtsmart/mpp/kernel/sensor/bridge/gmsl2/` (`gmsl2.h`, `gmsl2.c`, `max9296a.c`, `max96717.c`, `Kconfig`)
> - Sensor detection and stream control integration: `src/rtsmart/mpp/kernel/sensor/sensor_dev.c`, `sensor_comm.c`, `sensor_dev.h`
> - MIPI PHY band forwarding and VICAP adaptation: `src/rtsmart/mpp/include/comm/k_sensor_comm.h`, `src/rtsmart/mpp/userapps/src/vicap/src/mpi_vicap.c`
> - Bridge module original documentation and host-side unit tests: `src/rtsmart/mpp/kernel/sensor/bridge/README.md`, `src/rtsmart/mpp/unit_test/sensor/test_gmsl2_bridge.py`

---

## Overview and Architecture

The Sensor Bridge framework allows SerDes and other MIPI bridge chips to be inserted between the K230 MIPI CSI interface and image sensors, while remaining transparent to upper-layer Sensor drivers and VICAP applications.

The currently built-in **GMSL2 Bridge driver** is adapted from the Linux `maxim-serdes` driver to the RT-Smart MPP framework:

- **Supported chips**: MAX96716A (Tunnel mode) and MAX9296A (Pixel mode) dual-channel GMSL2 deserializers (receivers), paired with MAX96717 / MAX96717F serializers (camera side).
- **Single-channel / dual-channel cameras**: Supports any 1 or 2 K230 CSI ports, automatically discovers two serializers that share the same default I2C address at power-up, and registers an independent virtual I2C bus (`gmsl0`, `gmsl1`) for each camera. Existing Sensor drivers can continue using their native 7-bit I2C addresses without modification.
- **Automatic detection and direct-connection fallback**: Bridge switches are enabled independently for each CSI port; ports without the bridge enabled skip bridge detection; ports where no bridge-capable device is detected automatically fall back to direct Sensor detection.
- **CSI-2 output rate and PHY coordination**: Supports 800 / 1200 / 1500 Mbit/s output rates and automatically forwards the K230 MIPI PHY band corresponding to the bridge output to VICAP.

```{mermaid}
flowchart LR
    subgraph CameraA["Camera A (Remote)"]
        SA["MIPI Sensor A"] --> SERA["MAX96717 / MAX96717F (Link A)"]
    end
    subgraph CameraB["Camera B (Remote)"]
        SB["MIPI Sensor B"] --> SERB["MAX96717 / MAX96717F (Link B)"]
    end
    subgraph Rx["GMSL2 Receiver Board"]
        DES["MAX96716A (Tunnel) or MAX9296A (Pixel)"]
    end
    subgraph Host["K230 SoC (RT-Smart MPP)"]
        CSI["CSI0 / CSI1 / CSI2 (D-PHY)"]
        I2C["Shared Host I2C"]
        VI2C["Virtual I2C (gmsl0 / gmsl1)"]
        DRV["Sensor Drivers & VICAP"]
    end

    SERA -- "GMSL2 Coax / STP (3G / 6G)" --> DES
    SERB -- "GMSL2 Coax / STP (3G / 6G)" --> DES
    DES -- "MIPI CSI-2 Output A/B" --> CSI
    DES <--> I2C
    I2C --> VI2C
    VI2C --> DRV
    CSI --> DRV
```

### Comparison of MAX96716A and MAX9296A Features

The two deserializers share the same register map, which is described uniformly by `gmsl2/max9296a.c`, but they have the following key differences in video transmission and control channel mechanisms:

| Feature | MAX96716A (Tunnel mode) | MAX9296A (Pixel mode) |
| --- | --- | --- |
| Default 7-bit I2C address | `0x28` | `0x48` |
| Video transmission method | CSI-2 Tunnel passes through all packets (including multiple VCs) | Pixel mode repackages the data and forwards only a single source VC per link to output VC0 |
| GMSL2 link rate | The two links can negotiate their rates independently (by default, 3 Gbit/s is attempted first, followed by 6 Gbit/s) | The two links share the same link rate |
| Reverse control channel / I2C isolation | Gates the reverse control channel per link and directly passes through the sensor's native I2C address | No per-link gating; uses the serializer address translator (2 slots per link, requiring 4 consecutive alias addresses) |
| Camera reset method | Camera-side reset follows the host `CAM_IO0` tunnel of the corresponding FFC (the receiver-side MFP0 FSYNC is not forwarded) | At startup, camera reset is driven by a serializer pulse; host-side `reset_gpio` / `pwd_gpio` are hidden from the Sensor driver |
| Continuous clock configuration | Ignores `CONTINUOUS_CLOCK_A/B` | Continuous / non-continuous CSI clocks must be configured according to the actual sensor configuration of each coax link |
| Supported data types | Passes through all CSI-2 packets | RAW8 / RAW10 / RAW12 / RAW14 / RAW16, YUV422 8-bit |
| HDR / multi-channel decoding | Supported (passes through multiple VCs) | Not supported; returns `-ENOTSUP` when configured |
| Startup retry and fallback | If a single link fails to lock, that idle link is disabled to ensure normal output on the other link | Up to 3 attempts (the final attempt waits 1 second); if a single link fails, only the normal link is exposed; if both links cannot lock simultaneously, one of them is retained |

---

## Quick Enablement and menuconfig Configuration

All bridge switches are disabled by default. The configuration entry point is `make menuconfig` in the SDK root directory:

```text
MPP Configuration
  └── Sensor Configuration
        ├── [*] Sensor bridges  --->
        │     └── [*] MAX96716A / MAX9296A dual GMSL2 receiver (Rev C)  --->
        ├── [*] Enable CSI0  --->
        │     └── [*] Use sensor bridge on CSI0
        ├── [*] Enable CSI1  --->
        │     └── [*] Use sensor bridge on CSI1
        ├── [*] Enable CSI2  --->
        │     └── [*] Use sensor bridge on CSI2
        └── Sensor Drivers Configuration  --->
              └── [*] Enable <Target sensor>
```

Configuration steps:

1. In `MPP Configuration > Sensor Configuration`, select **Sensor bridges** (`CONFIG_MPP_ENABLE_SENSOR_BRIDGE`), enter the submenu, and select **MAX96716A / MAX9296A dual GMSL2 receiver (Rev C)** (`CONFIG_MPP_SENSOR_BRIDGE_GMSL2`).
2. Under **Enable CSI0**, **Enable CSI1**, or **Enable CSI2** corresponding to the connected port, select **Use sensor bridge on CSIx** (`CONFIG_MPP_CSI_DEV{0,1,2}_USE_BRIDGE`).
3. Ensure that the model of the remote sensor actually connected is selected under **Sensor Drivers Configuration** (for example, IMX335, GC2093, OV5647, IMX290, etc.).
4. If using host-side power supply or peripheral pins, confirm that the I2C bus and PowerDown / Reset GPIO configuration of the selected CSI port match the hardware.

### Detection and Fallback Rules

- **Selecting only the bridge driver does not automatically enable the bridge switch for each CSI port**; the corresponding port's `Use sensor bridge` must be explicitly enabled.
- Ports where `Use sensor bridge` is not enabled proceed directly with direct sensor detection, skipping bridge detection.
- If `Use sensor bridge` is selected, but no enabled bridge driver supports the port or no bridge chip is detected (`-ENODEV` is returned), the port automatically falls back to direct sensor detection.
- **Once a bridge chip is detected, the bridge will retain the ports it has requested even if link establishment on a GMSL link fails, and no sensor will be attached to these ports** (preventing direct detection from broadcasting raw I2C accesses over the shared control channel).

### CSI Port and Link Mapping

The Rev C GMSL2 receiver board supports connecting any 1 or 2 CSI ports (selecting 3 simultaneously will cause an initialization error and be rejected):

- **Default order**: Assignment follows ascending CSI number—the selected CSI with the lowest number provides the shared host I2C bus and maps to **Link A**, while the other selected CSI maps to **Link B**.
- **Reverse order or use Link B only**: Select **Assign link B to the first selected CSI port** (`CONFIG_MPP_SENSOR_BRIDGE_GMSL2_LINK_B_FIRST`) to assign the first selected CSI to Link B (when using two links, the next selected CSI is assigned to Link A).
- **Crossed FFC cable**: Select **Swap receiver outputs A and B (crossed FFCs)** (`CONFIG_MPP_SENSOR_BRIDGE_GMSL2_CROSSED_FFC`) to route coaxial Link A to receiver output B and Link B to output A; this option switches the physical output routing for both video and GPIO without changing which CSI corresponds to which camera.

---

## Detailed Explanation of GMSL2 Configuration Options

The following table summarizes all configuration options in `kernel/sensor/bridge/gmsl2/Kconfig`, along with their default values and applicable scenarios.

### Link Rate, Timeout, and CSI-2 Output Rate

| Kconfig Macro | Menu Item | Default Value | Description |
| --- | --- | --- | --- |
| `MPP_SENSOR_BRIDGE_GMSL2_LINK_B_FIRST` | Assign link B to the first selected CSI port | `n` | Binds Link B to the first selected CSI port (reverses the order of the two links or uses only Link B) |
| `MPP_SENSOR_BRIDGE_GMSL2_CROSSED_FFC` | Swap receiver outputs A and B (crossed FFCs) | `n` | Swaps the video and GPIO routing of receiver outputs A/B |
| `MPP_SENSOR_BRIDGE_GMSL2_RATE_AUTO` / `_RATE_3G` / `_RATE_6G` | GMSL2 forward link rate | `RATE_AUTO` | Forward link rate: `AUTO` first attempts 3 Gbit/s and then 6 Gbit/s; MAX96717F supports only 3 Gbit/s |
| `MPP_SENSOR_BRIDGE_GMSL2_LOCK_MS` | Link lock timeout per rate (ms) | `100` (range `100`–`2000`) | Link lock wait timeout for each rate setting |
| `MPP_SENSOR_BRIDGE_GMSL2_I2C_WRITE_DELAY_MS` | Remote I2C write delay (ms) | `0` (range `0`–`10`) | Additional delay after each successful write transmission to the remote serializer / camera (see the explanation below) |
| `MPP_SENSOR_BRIDGE_GMSL2_TX_800M` / `_TX_1200M` / `_TX_1500M` | CSI-2 output lane rate | `TX_1200M` | Per-lane rate of the receiver's dual CSI-2 outputs (800 / 1200 / 1500 Mbit/s) |

#### CSI-2 Output Rate and K230 MIPI PHY Frequency Band

The receiver's two MIPI CSI-2 outputs share the selected rate. The driver passes the matching K230 PHY frequency band to VICAP through `k_sensor_mode.mipi_info.phy_freq`, replacing the default frequency band in the sensor mode table:

| CSI-2 Output Rate | `MPP_SENSOR_BRIDGE_GMSL2_TX_RATE` | Corresponding K230 PHY Frequency Band | Description |
| --- | --- | --- | --- |
| 800 Mbit/s | `8` | `VICAP_MIPI_PHY_891M` | Uses the 795–905 Mbit/s range to avoid the legacy 2-lane `800M` frequency table |
| 1200 Mbit/s (default) | `12` | `VICAP_MIPI_PHY_1200M` | Suitable for most 1080p / 2-lane sensor modes |
| 1500 Mbit/s | `15` | `VICAP_MIPI_PHY_1500M` | Automatically enables the receiver's D-PHY initial Deskew calibration (`2 × 32k UI`), which has been verified with dual deserializers in dual-link 1080p30 mode |

Precautions when selecting the output rate:

- **The rate must not be lower than the sensor's own per-lane rate**: The receiver forwards the image line by line at this rate. If the transmission time for one line exceeds the sensor's line period, frames may be dropped or no frames may be produced without reporting an error (for example, the sensor-side rate of an IMX335 2-lane 1080p30 sensor is approximately 1188 Mbit/s, and no frames can be received at the 800 Mbit/s setting). When the bridge output frequency band is lower than the sensor's native frequency band, `kd_mpi_vicap_init()` prints a warning.
- **Mode bandwidth validation**: The driver supports automatically configuring 1, 2, or 4 MIPI data lanes based on the sensor mode (the K230 port, FFC cable, and sensor must all support it). When setting a mode, the driver checks whether the average active-pixel bandwidth exceeds `lane count × output rate` or the GMSL2 payload (approximately 2600 Mbit/s at 3 Gbit/s and approximately 5200 Mbit/s at 6 Gbit/s). If the limit is exceeded, it directly returns `-ENOTSUP` and prints a message.

### Pixel mode dedicated options (MAX9296A only)

| Kconfig macro | Menu item | Default | Description |
| --- | --- | --- | --- |
| `MPP_SENSOR_BRIDGE_GMSL2_CONTINUOUS_CLOCK_A` | Continuous sensor clock on link A (pixel mode) | `n` | Whether the sensor corresponding to Link A's physical coaxial connection uses a continuous CSI clock; ignored by MAX96716A |
| `MPP_SENSOR_BRIDGE_GMSL2_CONTINUOUS_CLOCK_B` | Continuous sensor clock on link B (pixel mode) | `n` | Whether the sensor corresponding to Link B's physical coaxial connection uses a continuous CSI clock; ignored by MAX96716A |
| `MPP_SENSOR_BRIDGE_GMSL2_SOURCE_VC` | Pixel mode source virtual channel | `0` (range `0`–`3`) | Selects one source virtual channel for each link and maps it to VC0 of the corresponding output |

- **Continuous clock configuration**: Configured separately for each physical coaxial link. IMX335, IMX290, and GC2093 keep the CSI clock running continuously and **must be enabled**; OV5647 turns the clock off during packet gaps, so **keep it disabled (default)**. Incorrect configuration may result in no frame output.
- **Dual-camera startup sequence**: On MAX9296A, a link's video channel is enabled only when its sensor starts streaming, while both CSI-2 output clocks run whenever any channel has video output. Because the K230 PHY may fail to receive frames if initialized after the clocks have started, **in dual-camera scenarios, the capture initialization of the second camera (`vicap_init` / capture setup) should be completed before the first camera starts streaming**.

### Remote sensor reference clock (MAX96717 MFP4)

| Kconfig macro | Menu item | Default | Description |
| --- | --- | --- | --- |
| `MPP_SENSOR_BRIDGE_GMSL2_CLK_OFF` | Off (camera has its own clock) | Selected by default | Disables the serializer MFP4 clock output (the camera has its own crystal oscillator) |
| `MPP_SENSOR_BRIDGE_GMSL2_CLK_24M` / `_25M` / `_27M` / `_37M125` / `_19M2` / `_13M5` / `_74M25` | Corresponding frequency | `n` | The serializer MFP4 outputs the corresponding reference clock to the external camera module (`25M` is a direct reference passthrough; the others are generated through the REFGEN PLL), affecting both serializers simultaneously |

> Note: Enable the MFP4 clock only when the camera module requires an external clock and there is no other crystal oscillator on the network. **Never drive it in conflict with an onboard crystal oscillator**; the K230 on-chip MCLK option for the corresponding sensor (`*_USE_CHIP_CLK`) should also be disabled. For register configuration details, refer to the RCLKOUT / REFGEN sections of the Analog Devices *MAX96717 Datasheet*.

### I2C address planning and remote write delay

The receiver and the two MAX96717/F serializers share the same host-side I2C controller (from the lowest-numbered selected CSI port). The configuration is located in the **GMSL2 I2C addresses (7-bit)** submenu:

| Kconfig macro | Menu item | Default | Reserved range and requirements |
| --- | --- | --- | --- |
| `MPP_SENSOR_BRIDGE_GMSL2_MAX96716A_ADDR` | MAX96716A receiver | `0x28` | 7-bit address, consistent with the hardware strap (range `0x08`–`0x77`) |
| `MPP_SENSOR_BRIDGE_GMSL2_MAX9296A_ADDR` | MAX9296A receiver | `0x48` | 7-bit address, consistent with the hardware strap (range `0x08`–`0x77`) |
| `MPP_SENSOR_BRIDGE_GMSL2_SER_ADDR` | MAX96717 / MAX96717F power-on address | `0x40` | `SER_ADDR` and `SER_ADDR + 1` must be reserved consecutively (defaults: `0x40`, `0x41`), for the Link A and Link B serializers respectively |
| `MPP_SENSOR_BRIDGE_GMSL2_ALIAS_ADDR` | First remote device alias in pixel mode | `0x32` | Used only in MAX9296A Pixel mode; four consecutive addresses must be reserved (defaults: `0x32`–`0x35`), with two translation slots per link |

Address planning and I2C access notes:

- **Address overlap is prohibited**: The receiver address, the two addresses reserved for the serializer, and the four alias addresses reserved for Pixel mode must not overlap, nor may they conflict with other devices on the host bus. In Pixel mode, alias addresses are broadcast to both remote links, so **no device on the remote camera side (Sensor, AF motor, EEPROM, etc.) may use any of these four alias addresses**; the defaults `0x32`–`0x35` avoid common sensor addresses (such as OV5647 `0x36` and GC2093 `0x37`).
- **Two-slot LRU translator (MAX9296A)**: Each serializer has two address translation slots, sufficient to stably map the sensor and focus motor simultaneously; the slots are reused according to the least recently used (LRU) policy when a third remote device is accessed. A single combined I2C transfer with Repeated-Start must target only one remote device address.
- **Remote write delay (`MPP_SENSOR_BRIDGE_GMSL2_I2C_WRITE_DELAY_MS`)**: Defaults to `0` (disabled). If the serializer abnormally resets while registers are continuously written to the remote camera, try setting it to `1` (in ms). This option is only a troubleshooting workaround, not a chip manual requirement (MAX96717 resets only on power-down, when PWDNB is pulled low, or on `RESET_ALL`; check camera power stability first). The delay takes effect only after each successful write transfer (per transfer, not per byte) and also affects exposure and focus writes during operation; read operations (including Repeated-Start register reads) and the other link are not blocked. When set to `0`, the driver still observes the SerDes guideline and maintains a 10 us stabilization delay after configuration writes such as those for the translator or link gating.

### Board-level wiring (GMSL2 board wiring)

The defaults in the **GMSL2 board wiring** submenu correspond to the **Rev C** receiver board and camera board. A custom carrier board may modify them according to its schematic:

| Kconfig macro | Menu item | Default (Rev C) | Description |
| --- | --- | --- | --- |
| `MPP_SENSOR_BRIDGE_GMSL2_STP` | Shielded twisted-pair (STP) cable | `n` (coaxial) | Setting this to `n` indicates single-ended coaxial cable, while setting it to `y` indicates shielded twisted pair (STP). The driver explicitly configures `CTRL1.CXTP_A/B` before link reset and ignores the receiver CFG1 strap (because a low level means coaxial on MAX9296A and STP on MAX96716A); the serializer still uses its own strap, which must match the cable type |
| `MPP_SENSOR_BRIDGE_GMSL2_RX_LANE_MAP_A` | Receiver output A lane map (MIPI_PHY3) | `0xe4` | Physical-to-logical lane mapping for receiver output A (2 bits per lane; `0x4e` is straight-through, while `0xe4` swaps D0/D1 and D2/D3) |
| `MPP_SENSOR_BRIDGE_GMSL2_RX_LANE_MAP_B` | Receiver output B lane map (MIPI_PHY4) | `0xe4` | Lane mapping for receiver output B (`0xe4` is straight-through) |
| `MPP_SENSOR_BRIDGE_GMSL2_RX_POLARITY_A` | Receiver output A lane polarity (MIPI_PHY5) | `0x3f` | Differential-pair polarity inversion mask for output A (bit 5:0, all inverted on Rev C) |
| `MPP_SENSOR_BRIDGE_GMSL2_RX_POLARITY_B` | Receiver output B lane polarity (MIPI_PHY6) | `0x3f` | Differential-pair polarity inversion mask for output B (bit 5:0, all inverted on Rev C) |
| `MPP_SENSOR_BRIDGE_GMSL2_SER_LANE_MAP` | Serializer CSI-2 input lane map | `0x4e` | Serializer input lane mapping (the upper 4 bits are written to PHY1 `MIPI_RX2`, and the lower 4 bits to PHY2 `MIPI_RX3`) |
| `MPP_SENSOR_BRIDGE_GMSL2_SER_LANE_POLARITY` | Serializer CSI-2 input lane polarity | `0x1f` | Serializer input polarity inversion (bit 0 is the clock, bits 1–4 are data lanes 0–3; all inverted on Rev C) |
| `MPP_SENSOR_BRIDGE_GMSL2_CAMERA_RESET_MFP` | Serializer MFP driving the camera reset (-1: none) | `0` (range `-1`–`8`) | MFP number driven by the serializer for camera reset (MFP0 on Rev C; MFP9/10 are unavailable because they are used for primary I2C; unavailable with SPI pass-through; a compilation error occurs when there is a conflict with remote clock MFP4 or UART MFP7/8) |
| `MPP_SENSOR_BRIDGE_GMSL2_CAM_IO_MFP_A` | MAX96716A MFP carrying CAM_IO0 of output A | `7` (range `0`–`10`) | Pin corresponding to `CAM_IO0` on the FFC of receiver output A (MFP7 on Rev C J1); MFP2/3 (CFG0/1) are output-only and unavailable |
| `MPP_SENSOR_BRIDGE_GMSL2_CAM_IO_MFP_B` | MAX96716A MFP carrying CAM_IO0 of output B | `6` (range `0`–`10`) | Pin corresponding to `CAM_IO0` on the FFC of receiver output B (MFP6 on Rev C J3); must not be the same as `CAM_IO_MFP_A`; MFP2/3 are unavailable |

---

## Peripheral Forwarding (Custom Wiring Only)

> **Warning**: On the officially provided **Rev C** receiver board and camera board, **Peripheral forwarding must remain Disabled (disabled)**. The Rev C receiver uses MFP0 for FSYNC, while MFP0 and MFP7 on the camera side are used for reset and frame synchronization, and the camera FFC does not expose complete UART or SPI interfaces.

Enabling peripheral forwarding (`MPP_SENSOR_BRIDGE_GMSL2_FORWARD_UART` or `MPP_SENSOR_BRIDGE_GMSL2_FORWARD_SPI`) on custom hardware carrier boards requires the following conditions:

- Select **only one** CSI port (selecting two simultaneously will result in an error and rejection before receiver-side configuration); if using Link B, check `Assign link B to the first selected CSI port`.
- Ensure that the I/O voltage levels on both ends match and that the CFG pins maintain the correct hardware strap levels during power-up.
- After switching forwarding modes (including switching back to Disabled) or changing wiring, **both ends must be power-cycled** (PoC camera power may not drop after a K230 soft reset).
- The primary I2C control channel must remain available after forwarding is enabled.

Pin mapping:

| Forwarding Mode | Receiver / Host-Side Pins | MAX96717/F / Camera-Side Pins |
| --- | --- | --- |
| UART1 forwarding (`FORWARD_UART`) | MFP0 RX, MFP1 TX (replacing the original LOCK output) | MFP7 RX, MFP8 TX |
| SPI forwarding (`FORWARD_SPI`, host controller / remote slave, Mode 0) | MFP0 SCLK, MFP5 MOSI, MFP6 MISO, MFP7 RO, MFP2 BNE | MFP0 SCLK, MFP7 MOSI, MFP8 MISO, MFP1 SS1 (active low) |

Notes:

- The GMSL2 driver configures the SerDes chips on both ends only and **does not** automatically configure K230 FPIOA pin multiplexing or the RT-Smart UART/SPI peripheral drivers.
- Under UART forwarding, directly use the corresponding onboard UART and configure the same baud rate and serial port parameters (this conflicts with `CAM_IO_MFP_A/B` being 0 or 1, and with `CAMERA_RESET_MFP` being 7 or 8).
- SPI forwarding uses Mode 0 and active-low remote SS1; serializer MFP0 becomes SCLK and no longer outputs camera reset, so an independent camera reset circuit must be provided and host `CAM_IO0` disconnected. The host side must implement the GMSL SPI protocol via the RO and BNE signals to distinguish commands, writes, and buffered reads; it **cannot be used directly as a full-duplex `spi_transfer`**. For protocol details, refer to the Analog Devices *GMSL2 General User Guide* (SPI Protocol chapter) and *MAX96716A/MAX96716F User Guide*.

---

## Board-Side Validation and Troubleshooting

### Using `gmsl2_status` and `list_sensor`

> Note: Under `make rtsmart-menuconfig → K230 MSH commands → Media`, both `MSH_CMD_LIST_SENSOR` and `MSH_CMD_GMSL2_STATUS` are disabled by default. If either command is not found on the serial console, enable the corresponding option in kernel menuconfig and rebuild the firmware (see the [MSH Built-In Command Guide](how_to_use_msh.md)).

After the firmware boots and enters the RT-Smart `msh`, you can first use `list_sensor` to view the sensors and modes mounted on each CSI, and then use `gmsl2_status` to check the GMSL2 link status:

```bash
msh />gmsl2_status
MAX96716A link A -> CSI0: locked (3 Gbit/s), video locked, TX 1200 Mbit/s/lane, serializer ok
MAX96716A link B -> CSI2: locked (6 Gbit/s), video unlocked, TX 1200 Mbit/s/lane, serializer ok
```

Output field descriptions:

- **`locked` / `unlocked` (`3 Gbit/s` / `6 Gbit/s`)**: GMSL2 bidirectional link lock status and current negotiated rate.
- **`video locked` / `video unlocked`**: Video stream lock status. **`video locked` is expected only when the sensor is actively streaming**; `video unlocked` is normal when idle and not streaming.
- **`TX <rate> Mbit/s/lane`**: Per-lane MIPI CSI-2 output rate configured on the receiver.
- **`serializer ok` / `lost its setup` / `not attached` / `I2C error`**: Determine whether the remote serializer still retains its configuration by checking the serializer ID and the `CMU2.PFDDIV` register initialized via writes (if `lost its setup` appears, the serializer has experienced a power loss or reset).
- If `gmsl2_status` is executed while the link is still initializing at startup, it reports `links are still being set up, try again` without taking control of the I2C bus.

### Common Troubleshooting

| Symptom | Possible Causes and Troubleshooting Recommendations |
| --- | --- |
| No `MAX96716A` / `MAX9296A` identification logs are printed over the serial port, and the port falls back to direct connection probing | Check whether `Use sensor bridge` is selected for the corresponding CSI; confirm that the I2C bus configured for the lowest-numbered selected CSI matches the hardware; verify the receiver-side 7-bit I2C addresses (MAX96716A `0x28` and MAX9296A `0x48` by default) |
| The link remains `unlocked` | Check whether the coax / STP configuration (`MPP_SENSOR_BRIDGE_GMSL2_STP`) is consistent with the cable and serializer straps; MAX96717F must operate at 3 Gbit/s; appropriately increase `LOCK_MS` |
| `list_sensor` detects the sensor, but the MAX9296A preview shows no frames / a black screen | 1) Check `CONTINUOUS_CLOCK_A/B` (enabled for IMX335 / IMX290 / GC2093, disabled for OV5647); 2) Check whether the CSI-2 output rate is lower than the sensor's single-lane rate (for example, running IMX335 1080p30 at 800 Mbit/s); 3) With two cameras, ensure that the second stream's acquisition initialization is completed before the first stream starts |
| `kd_mpi_sensor_init` / `mode_set` returns `-ENOTSUP` | 1) MAX9296A Pixel mode does not support HDR mode or multi-channel decoding, nor data types other than RAW8–16 / YUV422 8-bit; 2) The target resolution and frame rate exceed the current CSI-2 output bandwidth or GMSL2 payload limit; increase the output rate or select a higher link rate / 4-lane mode |
| `gmsl2_status` or mode configuration reports `serializer ... lost its setup` | The remote serializer reset during operation or initialization. First check the remote camera power and PoC power supply; if the issue occurs during consecutive register writes, try setting `MPP_SENSOR_BRIDGE_GMSL2_I2C_WRITE_DELAY_MS` to `1` and recompiling |
| Address conflicts or serializer initialization errors occur during dual-stream acquisition | Check whether `SER_ADDR` (occupies 2 addresses) and Pixel mode `ALIAS_ADDR` (occupies 4 addresses) overlap with the receiver, other host-side I2C devices, or any device on the camera side |

---

## Capture Limitations

- **D-PHY only**: K230 CSI RX supports D-PHY only; do not select C-PHY on the receiving side.
- **Single CSI multi-camera**: VICAP uses multiple virtual channels (VC IDs) to distinguish HDR exposure frames; multiplexing multiple independent cameras over a single CSI port requires additional capture routing and sensor registration support, which is not currently enabled.
- **MAX9296A does not support multi-VC / HDR**: MAX9296A operates in Pixel mode and forwards only a single VC per link, so HDR mode and multi-channel decode mode are rejected and `-ENOTSUP` is returned. MAX96716A operates in Tunnel mode and passes through all packets, so it is not subject to this limitation.
- **External frame sync (FSYNC)**: Requires trigger-mode-capable sensors plus corresponding receiver / serializer GPIO routing; currently disabled by default.
- **No automatic hot-plug recovery**: Bridge chips and serializers perform probing and configuration only during the boot stage. If a camera loses power at runtime, recovery requires re-initializing the serializer, I2C address translation, sensor mode, and stream state; automatic hot-plug recovery is currently not supported.

---

## Adding a Custom Sensor Bridge Driver

To support other MIPI bridge chips, you can extend the driver based on `src/rtsmart/mpp/kernel/sensor/bridge/sensor_bridge.h`:

1. **Directory and build integration**: Create a subdirectory under `src/rtsmart/mpp/kernel/sensor/bridge/` to hold the driver sources and `Kconfig`, `source` that configuration in `bridge/Kconfig`, add the source files conditionally in `bridge/Makefile`, and register a `struct sensor_bridge_driver` instance in the `drivers[]` array of `bridge/sensor_bridge.c` (when multiple drivers can recognize the same port hardware, the array order determines priority).
2. **Port mask and probing (`csi_mask` / `detect`)**: Set `csi_mask` to the CSI mask supported by the hardware. The framework calls `detect(ports, mask)` only for the intersection of `csi_mask` and the remaining requested ports (`ports` is indexed by CSI number). `detect` only performs hardware identification without rewriting chip configuration; it returns `-ENODEV` only when the hardware is absent (allowing an attempt at the next driver or fallback to direct probing).
3. **Sensor filtering and shared initialization (`supports` / `init`)**: Optionally implement `supports` to restrict which sensor drivers may be attached. The framework calls `init(mask)` once only when at least one supported and enabled sensor exists. A recognized bridge retains its ports even if initialization fails, avoiding raw I2C probing on the shared link.
4. **Single-port attachment (`attach`)**: Fill in the I2C bus name and GPIO facing the sensor driver in `attach(port)` (e.g., register a virtual I2C bus device and ensure its name and device object remain valid for the entire lifetime of the sensor). Return `0` on success, or a negative error code on failure, which affects only the current port.
5. **PHY frequency band and mode synchronization (`phy_freq` / `set_mode`)**: Set `phy_freq` to the `k_vicap_mipi_phy_freq` enumeration value corresponding to the bridge output (the framework writes `mode.mipi_info.phy_freq` when `kd_mpi_sensor_mode_get` is called). Optionally implement `set_mode(bus, mode)`: MPP first resolves the target mode according to the mode table of the probed driver before calling it, so only the single endpoint corresponding to `bus` needs to be updated.
6. **Stream control synchronization (`set_stream`)**: Optionally implement `set_stream(bus, enable)`. MPP calls it with `enable=true` before the sensor starts streaming, and with `enable=false` after streaming stops (as well as on stream start failure or power loss). If the bridge chip's CSI-2 output clock may continue after the sensor stops streaming, **the output clock must be turned off here**, otherwise the K230 PHY will be unable to receive frames the next time it establishes reception.

---

## Host-Side Unit Tests

The GMSL2 bridge driver provides host-side register and state machine unit tests (no development board hardware required), requiring Python 3 and a host C compiler that supports AddressSanitizer / UndefinedBehaviorSanitizer. Execute the following under the `src/rtsmart/mpp` directory:

```bash
python3 -B unit_test/sensor/test_gmsl2_bridge.py
```

The script compiles the unmodified `kernel/sensor/bridge` production sources and the `unit_test/sensor/gmsl2/stubs` stub files directly, and simulates MAX9296A / MAX96716A receivers, dual MAX96717 serializers, and an RT-Thread recursive mutex I2C bus, verifying the Rev C default register values, reserved-bit protection, output DPLL reset ordering, link lock and retry, serializer address reallocation, two-slot I2C translation, CAM_IO0 initialization ordering, settling delays, serializer configuration-loss detection, and mode bandwidth limits across multiple bridge configurations (link order, automatic rate, no camera reset, UART / SPI pass-through, CAM_IO0 pin, remote write delay, etc.).

> Note: Host-side unit tests validate only the register protocol and driver logic, and do not replace physical GMSL2 / I2C / CSI-2 signal verification.

---

## Related Documentation

- [Image Sensor Driver Configuration Guide](../userguide/how_to_configure_sensor.md)
- [Image Sensor Support List](../hardware_compatibility/sensor_list.md)
- [Image Sensor Driver Porting Guide](./how_to_add_sensor.md)
- [Sensor API Reference](../api_reference/mpp/sensor.md)
- [VICAP API Reference](../api_reference/mpp/vicap.md)
