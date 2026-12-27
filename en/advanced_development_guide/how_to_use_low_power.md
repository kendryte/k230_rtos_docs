# Low-Power Configuration Guide

This document explains how to reduce the operating power consumption of the K230 RTOS SDK in the order of “Select a development board → Configure the kernel → Build the tools → Flash → Verify on the board.” For the initial configuration, complete Steps 1–5 first and confirm that everything works before pruning peripherals.

**The SDK enables all functional modules by default, making it easy for developers to evaluate and debug individual features.** Products usually use only some of them, so unused modules must be manually disabled based on the actual hardware and business requirements to create a product-specific low-power configuration. Power consumption under the default configuration cannot be directly used as the power consumption after the product has been pruned.

| Desired result | Feature used | What to do |
| --- | --- | --- |
| Power off idle peripherals, clock-gate them, and power down switchable power domains | Runtime PM | Enable boot reference release, disable unused drivers, and release peripheral resources after use |
| Run the CPU and KPU at lower frequencies | DVFS (dynamic voltage and frequency scaling) | Enable kernel support, then configure the frequency scaling policy on the development board |
| Shut down and wake up the entire board | PMU | Refer to the [PMU API documentation](../api_reference/peripheral/pmu.md) |

The following configuration is used for power management during runtime and does not put the CPU into system sleep.

## 1. Select a development board and identify the two configuration entry points

First, prepare the SDK build environment according to the [Build Guide](../userguide/how_to_build.md). All `make` commands in this document are executed in the **SDK root directory on the build host**; when using the `k230` Docker tool, write `make ...` as `k230 make ...`, or run `k230 bash` first to enter the container.

If no board-level configuration has been selected yet, run the corresponding defconfig. The following example uses 01Studio's RTOS firmware; replace it with the configuration for your actual development board. Projects that already have a configuration selected can skip this step:

```shell
make k230_rtos_01studio_defconfig
```

This process uses two different configuration interfaces:

| Command | What to configure here | Save location |
| --- | --- | --- |
| `make rtsmart-menuconfig` | Kernel power management, serial/I2C/SPI drivers, etc. | The selected RT-Smart board defconfig is automatically written back after saving and exiting |
| `make menuconfig` | `pm.elf` examples, sensor and display connectors | SDK configuration `.config`; run `make savedefconfig` to write it back to the SDK board defconfig |

The SDK and RT-Smart defconfig names may differ. For example, the kernel configuration used by `k230_rtos_01studio_defconfig` by default is:

```text
src/rtsmart/rtsmart/kernel/bsp/maix3/configs/k230_canmv_01studio_defconfig
```

The actual name is determined by `make menuconfig → RT-Smart Configuration → Rtsmart config file prefix` (`RTSMART_CONFIG_FILE`, without the `_defconfig` suffix). Multiple SDK configurations may share the same kernel defconfig, and saving the kernel configuration will modify that shared file.

## 2. Enable kernel power management

Run the following on the build host:

```shell
make rtsmart-menuconfig
```

Use the arrow keys to navigate the menus and the spacebar to toggle options. Check the options along the paths below. `[*]` indicates that an option is enabled; leave already enabled options as they are.

```text
RT-Thread Components
  [*] MSH: command shell
  Device Drivers
    [*] Using Power Management device drivers

Drivers Configuration
  InterDriver
    [*] Release runtime-manageable boot pins late in boot
    [*] Enable K230 DVFS policy layer and /dev/pm
    [*] Enable K230 PM thermal protection

K230 MSH commands
  Power and clocks
    [*] k230_clk_dump
    [*] k230_media_clk_dump
    [*] k230_pd_dump
    [*] k230_pm_dump
    [*] k230_pm_release_boot
    [*] k230_pm_dvfs_dump
    [*] k230_pm_thermal_dump
```

These options serve the following purposes. If an option cannot be found, press `/` in the interface and search for its configuration name to view its menu location and dependencies.

| Configuration name (do not add `CONFIG_` when searching) | Purpose |
| --- | --- |
| `RT_USING_MSH` | Provides an on-board command line for running diagnostic commands |
| `RT_USING_PM` | Prerequisite for DVFS; enable it first to make the K230 DVFS option visible |
| `MSH_CMD_K230_*` | Under `K230 MSH commands → Power and clocks`, select diagnostic commands such as `k230_clk_dump`, `k230_media_clk_dump`, `k230_pd_dump`, `k230_pm_dump`, `k230_pm_dvfs_dump`, `k230_pm_thermal_dump`, and `k230_pm_release_boot` (all disabled by default; see the [MSH Built-In Command Guide](how_to_use_msh.md)) |
| `K230_PM_AGGRESSIVE_DEFAULT` | Releases runtime-manageable boot references late in the startup process so that resources with no users can be powered down |
| `K230_PM_DVFS` | Provides frequency scaling policies and the `/dev/pm` device |
| `K230_PM_THERMAL_PROTECT` | Provides thermal frequency limits and protection policies; retain the default parameters during initial configuration |

`K230_PM_RUNTIME` is an internal option enabled by default and has no selectable menu item. It does not depend on `RT_USING_PM`; the latter is a dependency of DVFS.

SPL keeps multiple clocks and power domains enabled during the boot stage. `K230_PM_AGGRESSIVE_DEFAULT` releases these boot references after drivers have requested the resources they need: resources with no users can subsequently have their clocks disabled, and runtime-switchable power domains can also be powered down. Enabling DVFS alone does not replace this step.

Exit and select Save. The current SDK automatically writes the changes back to the corresponding kernel defconfig under `src/rtsmart/rtsmart/kernel/bsp/maix3/configs/`; **there is no need to use `make savedefconfig` to save the kernel settings**. Because a defconfig retains only non-default values, the absence of an explicit `=y` does not mean that the feature is disabled.

## 3. Enable the PM command-line tool

Run the SDK top-level configuration command on the build host:

```shell
make menuconfig
```

Enable the following options:

```text
[*] RT-Smart UserSpace Examples Configuration
  [*] Enable build peripheral examples
    [*] Enable Build pm
```

The corresponding configuration names are, in order, `RTSMART_ENABLE_BUILD_EXAMPLES`, `RTSMART_ENABLE_PERIPHERAL_EXAMPLES`, and `RTSMART_PERIPHERAL_ENABLE_PM`. These options are used to build `pm.elf` and are not available in `rtsmart-menuconfig`.

If the main examples switch is not visible, check `CanMV Components Configuration` (`SDK_ENABLE_CANMV`). The examples menu requires it to be disabled; for the method for building pure RTOS firmware, see the [Build Guide](../userguide/how_to_build.md). Products that need to retain CanMV can configure the policy through the application API; `pm.elf` is not required for kernel PM to take effect.

Save and exit. To save the settings from this step to the SDK board defconfig, run the following on the build host:

```shell
make savedefconfig
```

## 4. Rebuild and flash the firmware

After completing the kernel, tool, and required peripheral configurations, perform a complete rebuild on the build host:

```shell
make clean
make
```

The images are located in `output/<SDK board defconfig name>/images/`. For example, the output directory for the 01Studio configuration above is:

```text
output/k230_rtos_01studio_defconfig/images/
```

Update the firmware and restart the development board according to the [Flashing Guide](../userguide/how_to_flash.md). Replacing only `pm.elf` will not update the power management and driver configurations in the kernel.

## 5. Verify on the development board and configure the frequency scaling policy

All the following commands are executed in the **RT-Smart serial console (MSH) on the development board**.

### Check clocks and power domains

```shell
k230_pm_dump
k230_clk_dump
k230_pd_dump
```

Use `k230_pm_dump` to find the clocks and power domains associated with a device, then check their states in the other two tables.

| Output field | Meaning | What is normally expected for an unused resource that can be managed at runtime |
| --- | --- | --- |
| `ref` in `k230_clk_dump` | Current clock reference count | `0` |
| `pin` in `k230_clk_dump` | Whether the boot reference is still held | `no` |
| `eff` in `k230_clk_dump` | Effective state after considering the parent clock | `off` |
| `hw` in `k230_pd_dump` | Hardware state of the power domain | `off` when there are no users and power-down is permitted |

`gate` is the hardware gating state of the clock itself; when determining whether a clock is actually effective, also check `eff`. Resources used by the console, storage, or business applications should remain enabled; shared parent clocks and shared power domains may also remain enabled because of other users.

### Configure CPU and KPU policies

Enter the tool directory on the development board and query the available profiles:

```shell
cd /sdcard/app/examples/peripheral
./pm.elf help
./pm.elf profiles cpu
./pm.elf profiles kpu
```

First, allow the CPU to scale its frequency automatically according to the workload:

```shell
./pm.elf governor set cpu auto
./pm.elf governor get cpu
./pm.elf freq cpu
```

When AI performance is not required, the KPU can be set to its lowest frequency. When running inference workloads, select a policy based on throughput and latency:

```shell
./pm.elf governor set kpu energysaving
./pm.elf governor get kpu
./pm.elf freq kpu
```

`energysaving` only selects the lowest profile; whether the KPU is powered down still depends on resource usage. Enabling `K230_PM_DVFS` does not automatically select CPU `auto`; you must run the command above or have the application configure it.

**Governor and profile settings are not saved across reboots.** Once the configuration is satisfactory, add the policy to the application startup flow, as shown in the application example below.

## Disable Modules Enabled by Default as Required by the Product

The SDK’s default configuration is intended for feature evaluation, and the enabled modules may exceed the product’s actual requirements. Some drivers continuously hold clock or power-domain references after initialization. Even if the application does not access the device, the associated resources may remain enabled. Therefore, “the application does not use a module” does not mean “the module has stopped consuming power.”

Runtime PM determines whether the hardware can be powered down based on the driver’s resource references. It cannot make decisions on behalf of developers regarding product wiring and business requirements, nor does it forcibly power down resources still held by drivers. The compile options for unused modules must be manually disabled to prevent their drivers from initializing and holding resources; modules still in use should release resources through the API after the corresponding operations are complete. Enabling PM alone or reducing the CPU/KPU frequency cannot replace this step.

First establish a working baseline using Steps 1–5, then disable unnecessary drivers one by one according to the modules actually used by the product. After each modification, rebuild, flash, and compare power consumption.

For example, if only UART0 is used for the console and UART1–UART4 are not connected to any business devices, configure the following in `make rtsmart-menuconfig`:

```text
Drivers Configuration
  InterDriver
    [*] USING Serial device drivers
      [*] Enable Uart device 0
      [ ] Enable Uart device 1
      [ ] Enable Uart device 2
      [ ] Enable Uart device 3
      [ ] Enable Uart device 4
```

The console UART is selected through `make menuconfig → RT-Smart Configuration → Rtsmart console uart` (`RTT_CONSOLE_ID`) at the SDK’s top level. If another UART is used as the console, the corresponding instance should be retained.

### Peripheral Configuration Quick Reference

The kernel drivers in the table below are usually located in `make rtsmart-menuconfig → Drivers Configuration → InterDriver`. USB is located under `Components Configuration → Enable CherryUSB` in the same interface. Sensor and display connectors are located in the SDK’s top-level `make menuconfig`; use `/` to search for the configuration name.

| Resource | Menu Name or Entry | Configuration Name | Check Before Disabling |
| --- | --- | --- | --- |
| UART0–UART4 | `USING Serial device drivers` | `RT_USING_SERIAL`, `RT_SERIAL_ENABLE_UART0` through `RT_SERIAL_ENABLE_UART4` | Retain the console and business serial ports |
| I2C0–I2C4 | `Enable I2C` | `RT_USING_I2C`, `RT_USING_I2C0` through `RT_USING_I2C4` | Buses used by Sensors, Touch, display bridges, and board-level devices |
| SPI0–SPI2 | `Enable SPI Driver` | `RT_USING_SPI`, `RT_USING_SPI0` through `RT_USING_SPI2` | SPI NOR/NAND boot media, LCD, and external devices |
| SDIO0–SDIO1 | `Enable SDIO Driver` | `RT_USING_SDIO`, `RT_USING_SDIO0`, `RT_USING_SDIO1` | Retain the controllers hosting the eMMC/SD file system and SDIO Wi-Fi |
| USB0–USB1 | `Enable CherryUSB` | `ENABLE_CHERRY_USB`, `ENABLE_CHERRY_USB_DEVICE`, `ENABLE_CHERRY_USB_HOST`, `ENABLE_CHERRY_USB_OTG` | Roles, `*_USING_DEV0/1`, USB classes, and connected devices |
| ADC, PWM | `Enable Kendryte K230 ADC hardware driver`, `Using PWM device drivers` | `RT_USING_K230_ADC`, `RT_USING_PWM` | Uses such as battery/key sampling, backlighting, and motors |
| Timer0–Timer5 | `Using hardware timer device drivers` | `RT_USING_HWTIMER`, `RT_USING_HW_TIMER0` through `RT_USING_HW_TIMER5` | MPP selects Timer5; media applications should not forcibly disable it |
| WDT1, GZIP, PDMA | `Using Watch Dog device drivers`, `Using HW gzip decompress driver`, `Enable PDMA Driver` | `RT_USING_WDT`, `RT_USING_GZIP_DECOMP`, `RT_USING_PDMA` | Watchdog resets, compressed file loading, and DMA operations |
| Security Engine | `Enable CIPHER` | `RT_USING_CIPHER`, `RT_USING_PUFS` | Key/OTP access, Hash, and encryption/decryption processes |
| AI and FFT | `Enable GNNE driver for ai`, `Enable FFT driver` | `RT_USING_GNNE`, `RT_USING_FFT` | nncase/KPU applications may also use the AI domain |
| GPU2D | `Enable VG-Lite GPU driver` | `RT_USING_VG_LITE` | LVGL, display composition, and 2D rendering |
| VICAP/CSI | SDK top-level Sensor configuration | `MPP_ENABLE_CSI_DEV_0`, `MPP_ENABLE_CSI_DEV_1`, `MPP_ENABLE_CSI_DEV_2` | Retain the Sensor ports and drivers actually connected |
| Display Connectors | SDK top-level display configuration | `MPP_ENABLE_DSI_HDMI`, `MPP_ENABLE_DSI_LCD`, `MPP_ENABLE_SPI_LCD`, `MPP_ENABLE_QSPI_LCD`, `MPP_ENABLE_OSPI_LCD` | Retain the interfaces and panels actually used |

Retain the console, the eMMC/SD/SPI controller hosting the RT-Smart file system, and peripherals actually used by applications. Examples or applications that depend on these peripherals should also be disabled during trimming.

### Release Media Modules Through the API

`gsdma`, `nonai2d`, `vpu`, `dpu`, `dewarp`, `audio`, `audio_codec`, and some MCLK instances do not have independent driver switches and belong to the MPP or shared media path.

- When the product still uses media features, fully execute the stop, close, or deinit process for the corresponding module. Only after the last user releases the resources can Runtime PM power down the associated clocks and switchable power domains.
- When the product does not use media features at all, `Use Kendryte MPP` (`RT_USING_MPP`) can be disabled in `make rtsmart-menuconfig → Board Configuration`, and the related applications and examples in the SDK’s top level should also be disabled.

Other drivers, such as GPIO, FPIOA, Touch, and network drivers, can also be trimmed as needed, but they do not necessarily correspond to independent PM clocks or power domains. Applications can manage the hardware through the normal peripheral, AI, and MPP APIs; adapted drivers call `k230_pm_get()` / `k230_pm_put()` to manage references.

## Select a fixed frequency based on the workload

The available governors are as follows:

| Governor | Behavior | Applicable scenario |
| --- | --- | --- |
| `auto` | Dynamically adjusts the frequency based on load; currently supported only on the CPU | CPU load varies over time |
| `manual` | Uses the specified profile | Fixed-frequency measurements or an established product profile |
| `performance` | Uses profile 0 at the highest frequency | Prioritizes performance |
| `energysaving` | Uses the last profile at the lowest frequency | Performance degradation is acceptable |

When setting a fixed frequency, first query the profile table, then switch to `manual` and select an index. Run the following commands in the tool directory on the development board:

```shell
./pm.elf profiles cpu
./pm.elf governor set cpu manual
./pm.elf profile set cpu 5
./pm.elf freq cpu

./pm.elf profiles kpu
./pm.elf governor set kpu manual
./pm.elf profile set kpu 1
./pm.elf freq kpu
```

CPU profile 5 and KPU profile 1 are currently both 400 MHz. The frequency ranges are as follows. Profile indices may vary between SDK versions; use the query results on the target board as the source of truth.

| Domain | Highest profile | Lowest profile |
| --- | --- | --- |
| CPU | Profile 0, 1.6 GHz | Profile 10, 200 MHz |
| KPU | Profile 0, 800 MHz | Profile 6, 100 MHz |

When the development board provides `regulator_cpu`, CPU profiles also include voltage. The driver raises the voltage before increasing the frequency and lowers the frequency before decreasing the voltage. Use the PM API to set profiles to preserve this ordering.

## Apply the policy at application startup

After command-line validation, call the public API in `mpi_pm_api.h` during application initialization. For example, if the product allows the KPU to run at the lowest frequency:

```c
#include "mpi_pm_api.h"

int configure_low_power(void)
{
    int ret;

    ret = kd_mpi_pm_set_governor(PM_DOMAIN_CPU, PM_GOVERNOR_AUTO);
    if (ret != 0)
        return ret;

    return kd_mpi_pm_set_governor(PM_DOMAIN_KPU,
                                  PM_GOVERNOR_ENERGYSAVING);
}
```

Call this function at every startup and check its return value. For a fixed profile, first set `PM_GOVERNOR_MANUAL`, then call `kd_mpi_pm_set_profile()`.

Thermal protection may limit the actual frequency below the selected profile. Retain thermal protection and use the board's `./pm.elf freq cpu`, `./pm.elf freq kpu`, and `k230_pm_dvfs_dump` commands to compare the actual frequency, requested profile, and protection status.

## Common issues

| Symptom | Checks and remediation |
| --- | --- |
| K230 DVFS options cannot be found | In `rtsmart-menuconfig`, first enable `RT_USING_PM`, and then enter `Drivers Configuration → InterDriver` |
| `Enable Build pm` cannot be found | Use the top-level `make menuconfig` in the SDK; check the main example switch, the peripheral sub-switch, and the `SDK_ENABLE_CANMV` dependency |
| The development board does not contain `pm.elf` | Confirm that the tool has been enabled and rebuild and flash the image; the host package is located at `output/<defconfig>/images/sdcard/app/examples/peripheral/pm.elf` |
| The tool cannot open `/dev/pm` | Confirm that the flashed kernel has `RT_USING_PM` and `K230_PM_DVFS` enabled, and check the boot logs |
| The `k230_*_dump` command cannot be found | Check the kernel's `RT_USING_MSH`, `MSH_USING_BUILT_IN_COMMANDS`, and the corresponding `MSH_CMD_K230_*` options under `K230 MSH commands → Power and clocks` (disabled by default), then rebuild and flash the image |
| An idle resource still has `ref > 0` | Check enabled drivers, services that start automatically at boot, and unfinished stop/close/deinit operations; for shared resources, also check other users |
| An unused resource still has `pin=yes` | Check `K230_PM_AGGRESSIVE_DEFAULT`; some boot-critical resources retain their boot references, so `pin=yes` alone does not indicate a problem |
| Power consumption does not decrease noticeably after setting a low frequency | First use `freq` to confirm the actual frequency, and then check media tasks and peripheral references; CPU/KPU frequency scaling cannot replace peripheral release |
| The actual frequency is lower than the specified profile | Check the temperature, thermal limits, and regulator status, and use `k230_pm_dvfs_dump` to assist with diagnosis |

If `K230_PM_AGGRESSIVE_DEFAULT` is temporarily disabled during adaptation on a new board, manually verify boot reference release on the development board console after all driver initialization is complete and the required resources have been acquired:

```shell
k230_pm_release_boot
k230_clk_dump
k230_pd_dump
```

The accelerator's `clock` / `power` voting commands are documented in [PM Tools](../app_develop_guide/media/pm.md). They are used to verify reference counts and are not steps for pruning peripherals; normal applications should acquire and release resources through the AI and MPP APIs.

## Product configuration validation

1. Boot with the final configuration and confirm that storage, the console, network, display, and Sensor work correctly.
1. Measure the overall board input power, throughput, latency, and temperature under idle and actual workload conditions, and then determine the CPU/KPU policy.
1. Repeatedly start and stop AI, video, display, USB, and storage services to check whether resources can be released and started again, and whether any transaction timeouts occur.
1. Validate each development board separately and retain the modifications to both the SDK and RT-Smart defconfig files; the regulator, boot medium, and peripherals may differ between boards.

The kernel implementation is located at `src/rtsmart/rtsmart/kernel/bsp/maix3/drivers/interdrv/k230_pm`, and the tool source code is located at `src/rtsmart/examples/peripheral/pm`.
