# Power Management Unit (PMU) API Reference

## Overview

K230 provides PMU HAL interfaces for handling the long-press shutdown process during system runtime, as well as configuring RTC timed shutdown/power-on.

- User-space HAL header: `src/rtsmart/libs/rtsmart_hal/drivers/pmu/drv_pmu.h`
- User-space HAL implementation: `src/rtsmart/libs/rtsmart_hal/drivers/pmu/drv_pmu.c`
- Reference example: `src/rtsmart/examples/peripheral/pmu/test_pmu.c`

The PMU HAL currently primarily covers five categories of capabilities:

1. Long-press power-key shutdown notification and user-space confirmation
1. Application-initiated immediate shutdown
1. RTC timed shutdown and timed power-on (power cycle)
1. Reading the current level of the shutdown wakeup PAD
1. Reading the wakeup source captured during the current boot

> Note: Normal RTC time read/write and normal alarm/tick interrupt configuration belong to the RTC device interface capabilities and are not included in the `drv_pmu.h` HAL header.

The interfaces are grouped by function: `key_*` only handles power-key long-press events, `rtc_*` only handles RTC timed power cycles, and `drv_pmu_shutdown_now()` is the interface for an application to initiate an immediate shutdown.

### Kernel Configuration

The PMU driver and post-shutdown wakeup sources must be enabled in the RT-Smart kernel configuration. Configuration entry point:

```text
Drivers Configuration
  -> InterDriver
    -> Using RTC/PMU device drivers
```

After enabling `Using RTC/PMU device drivers`, the corresponding Kconfig symbol is `RT_USING_RTC_PMU`. This option enables the PMU/RTC kernel driver and generates device nodes such as `/dev/pmu_pwrkey`.

### PAD64 Long-Press Parameters

Under `Using RTC/PMU device drivers`, enter:

```text
PMU PAD64 long press
```

This menu contains two mutually independent modification switches:

| Configuration Item | Kconfig Symbol | Function |
| --- | --- | --- |
| Modify PMU long press shutdown seconds | `RT_PMU_LONG_PRESS_SHUTDOWN_CONFIG` | When enabled, displays `PMU long press shutdown seconds` and sets the software long-press shutdown duration during system runtime in seconds. The range is 1 ~ 30, with a default of 5. |
| Modify PMU long press poweron seconds | `RT_PMU_LONG_PRESS_POWERON_CONFIG` | When enabled, displays `PMU long press poweron seconds` and sets the hardware threshold for long-press power-on after PAD64 shutdown in seconds. The range is 1 ~ 30, with a default of 5. |

Both modification switches are disabled by default. When `Modify PMU long press shutdown seconds` is disabled, the software long-press shutdown duration during runtime uses the default 5 seconds; when `Modify PMU long press poweron seconds` is disabled, the driver does not write the PMU hardware long-press power-on threshold register.

### Post-Shutdown PAD Wakeup

Under `Using RTC/PMU device drivers`, enable:

```text
PMU shutdown wakeup PADs
```

The corresponding symbol is `RT_PMU_SHUTDOWN_WAKEUP`. Once enabled, PAD64, PAD65, PAD66, PAD67, PAD68, and PAD69 can be enabled individually; multiple PADs can be enabled simultaneously.

PAD64 is the power key (int0) and is reserved by default for the power-key long-press power-on/shutdown process. If it must be used as a general edge/level wakeup source, enable `RT_PMU_SHUTDOWN_WAKEUP_PAD64` (menu item `Enable PAD64 (power key) as edge/level shutdown wakeup`). Once enabled, PAD64 is completely consistent with PAD65 ~ PAD68: during runtime, its current level can be read as a GPIO, and during shutdown, it is armed as a PMU edge/level wakeup source according to the configuration; however, **PAD64's runtime long-press power-on/shutdown function will be forfeited**. When disabled, the long-press behavior is retained, and PAD64 is not used as a general wakeup PAD.

> **Selection Recommendation**: PAD64 is a dedicated power-key input, and its "long press for N seconds before power-on" threshold is essentially debounce and false-trigger protection for the power-on action. **By default, PAD64 should be used for power-key long-press power-on/shutdown and should not be configured as a general level/edge wakeup source like PAD68**. Once general wakeup is enabled, any key press (even an instantaneous touch, or one satisfying the configured level condition) will immediately wake the system—the "power-on only after a long press" semantics are thereby invalidated, and the power key degrades into an ordinary wakeup trigger, making false wakeups extremely likely. Therefore, using PAD64 as a general wakeup source is recommended only when the hardware does not expose any other PMU wakeup PADs (PAD65 ~ PAD69) and there is genuinely no available wakeup pin. In this case, the trigger type and pull-up/pull-down configuration should be combined to minimize the probability of false wakeups.

Each PAD has an independent `Enable PAD* shutdown wakeup` submenu. The following configuration for a PAD is displayed only after the corresponding PAD has been enabled, and the three configuration items are at the same level:

```text
Enable PAD68 shutdown wakeup
  PAD68 wakeup source name
  PAD68 wakeup trigger type
  PAD68 wakeup PAD pull bias
```

PAD64, PAD65, PAD66, and PAD67 also display their respective debounce configurations. The corresponding Kconfig symbols are as follows:

| Configuration Content | PAD65 Example | Other PADs (PAD64, PAD66 ~ PAD69) |
| --- | --- | --- |
| Enable PAD | `RT_PMU_SHUTDOWN_WAKEUP_PAD65` | Replace `PAD65` with the corresponding PAD |
| Wakeup source name | `RT_PMU_SHUTDOWN_WAKEUP_SOURCE_PAD65` | Replace `PAD65` with the corresponding PAD |
| Trigger type | `RT_PMU_SHUTDOWN_WAKEUP_PAD65_TRIGGER` | Replace `PAD65` with the corresponding PAD |
| PAD pull-up/pull-down | `RT_PMU_SHUTDOWN_WAKEUP_PAD65_BIAS` | Replace `PAD65` with the corresponding PAD |
| debounce ticks | `RT_PMU_SHUTDOWN_WAKEUP_PAD65_DEBOUNCE_TICKS` | Supported only by PAD64, PAD65, PAD66, and PAD67 |

After PAD64 is enabled as a general wakeup source, its configuration symbols follow the same rules as the table above: `RT_PMU_SHUTDOWN_WAKEUP_SOURCE_PAD64`, `RT_PMU_SHUTDOWN_WAKEUP_PAD64_TRIGGER`, `RT_PMU_SHUTDOWN_WAKEUP_PAD64_BIAS`, and `RT_PMU_SHUTDOWN_WAKEUP_PAD64_DEBOUNCE_TICKS`, with the default source name being `PAD64_WAKEUP`.

The available trigger types are high level, low level, rising edge, and falling edge, with rising edge as the default. The available PAD pull-up/pull-down settings are retain current setting, pull-up, pull-down, and disable pull-up/pull-down, with retaining the current `PMU_IO_CFG_x` setting as the default. The debounce ticks for PAD64, PAD65, PAD66, and PAD67 are measured in 32 KHz PMU clock cycles, with a range of 0 ~ 4095 and a default of 256; PAD68 and PAD69 have no corresponding debounce registers.

`wakeup source name` is a string compiled into the kernel, for example `PIR_WAKEUP` or `4G_WAKEUP`. The string buffer is 64 bytes, so it is recommended to enter a non-empty name of no more than 63 characters. After the system is woken by that PAD, `drv_pmu_wakeup_source_get()` returns this name.

Notes:

1. `PMU_IO_CFG_0` ~ `PMU_IO_CFG_5` correspond to PAD64 ~ PAD69, respectively. After runtime initialization is complete, all enabled wakeup PADs are switched to GPIO inputs to facilitate reading the current level; when entering the shutdown process, the driver switches them back to PMU inputs and writes their respective trigger type, pull-up/pull-down, and debounce configurations.
1. `drv_pmu_wakeup_pad_get_level()` can only read an enabled PAD, and the caller must pass the PAD number; an unenabled PAD returns failure.
1. The PAD level read is the current runtime GPIO level, not the result of the trigger condition evaluation.
1. If RTC timed power-on is also configured, the driver enables both the RTC alarm wakeup source and the enabled PAD wakeup sources before shutdown.
1. PAD64 (after being enabled as a general wakeup source) and PAD65 ~ PAD69 all support high-level, low-level, rising-edge, and falling-edge wakeup trigger configurations.

After completing the configuration, recompile and flash the kernel. The next time the system executes the PMU shutdown process, the driver will write the PMU interrupt detection and wakeup routing according to the configuration of each enabled PAD before shutdown.

### Key Shutdown Model

Short-press detection, long-press timing, and key release are all handled by the kernel driver, and user space does not receive these low-level events.

1. User space calls `drv_pmu_key_register_notify()` to register a power-key shutdown request notification
1. The kernel filters out short presses; after the long-press threshold is reached, it sends a shutdown request notification to user space only once
1. User space calls `drv_pmu_key_wait_shutdown()` to wait for the shutdown request
1. User space completes cleanup actions such as saving state and unmounting the file system
1. User space calls `drv_pmu_key_confirm_shutdown()` to confirm that cleanup is complete
1. After the interface returns, the driver continues to wait for the user to release the power key; the actual shutdown is performed only after confirming that the key has been released

If user space does not send a confirmation, the system remains in its current running state and does not shut down automatically.

## API Reference

### drv_pmu_inst_create

**Description**

Creates a PMU HAL instance and opens `/dev/pmu_pwrkey`.

**Syntax**

```c
int drv_pmu_inst_create(drv_pmu_inst_t **inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Returns the created PMU instance | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pmu_inst_destroy

**Description**

Destroys a PMU HAL instance, automatically unregisters notifications, and closes the device.

**Syntax**

```c
void drv_pmu_inst_destroy(drv_pmu_inst_t **inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Pointer to a PMU instance pointer | Input/Output |

**Return Value**

None.

### drv_pmu_key_register_notify

**Description**

Registers a PMU event notification.

After successful registration, the driver sends the specified signal to the current process, allowing user space to wait for a shutdown request through `drv_pmu_key_wait_shutdown()`.

- The HAL automatically blocks this signal internally and restores it when the notification is destroyed or unregistered
- Repeated calls first unregister the old notification and then register it again

**Syntax**

```c
int drv_pmu_key_register_notify(drv_pmu_inst_t *inst, int signo);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | PMU instance | Input |
| `signo` | Notification signal number; `SIGUSR1` is used by default when less than or equal to `0` | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pmu_key_unregister_notify

**Description**

Unregisters a PMU event notification.

**Syntax**

```c
int drv_pmu_key_unregister_notify(drv_pmu_inst_t *inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | PMU instance | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pmu_key_wait_shutdown

**Description**

Waits for a long-press shutdown request confirmed by the kernel.

- `drv_pmu_key_register_notify()` must have been called before invocation
- A short press does not return a shutdown request

**Syntax**

```c
int drv_pmu_key_wait_shutdown(drv_pmu_inst_t *inst, int timeout_ms);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | PMU instance | Input |
| `timeout_ms` | Wait timeout in ms; less than `0` means wait indefinitely | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Shutdown request received |
| `1` | Timed out, or the wait was interrupted by a signal |
| `-1` | Failure |

### drv_pmu_key_confirm_shutdown

**Description**

Confirms that user-space cleanup in the power-key long-press shutdown flow has been completed.

After `drv_pmu_key_wait_shutdown()` returns successfully, this function may be called once user-space cleanup is complete. After the call, the driver continues to wait for the user to release the power key, and user space does not need to wait for or determine the release event.

**Syntax**

```c
int drv_pmu_key_confirm_shutdown(drv_pmu_inst_t *inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | PMU instance | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pmu_shutdown_now

**Description**

Performs a PMU shutdown immediately.

This interface does not depend on a power-key long-press event and does not wait for `KEY_RELEASE`. Therefore, it bypasses the key policy that “a long press is required to shut down.” The application should perform any necessary cleanup before calling this interface. This interface should not be called in the power-key shutdown flow of a normal product.

**Syntax**

```c
int drv_pmu_shutdown_now(drv_pmu_inst_t *inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |

### drv_pmu_wakeup_pad_get_level

**Description**

Reads the current IO level of the specified enabled shutdown wakeup PAD.

- After system initialization, all enabled wakeup PADs are configured as GPIO inputs. This interface can directly read the current level and does not switch the pin multiplexing function on each call
- When entering the shutdown flow, the driver switches all enabled PADs back to the PMU input function and then configures their respective wakeup detection
- The value read is the current runtime level, not the logical result of the PMU wakeup trigger condition

**Syntax**

```c
int drv_pmu_wakeup_pad_get_level(drv_pmu_inst_t *inst, uint32_t pad, int *level);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | PMU instance | Input |
| `pad` | PAD number; supports PAD64 (`RT_PMU_SHUTDOWN_WAKEUP_PAD64` must be enabled), PAD65 ~ PAD69; only PADs enabled in the kernel configuration can be read | Input |
| `level` | Outputs the current level; `0` indicates a low level and `1` indicates a high level | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure; also fails when shutdown wakeup PAD configuration is not enabled |

### drv_pmu_wakeup_source_get

**Description**

Reads the name of the wakeup source captured during the current system startup.

- This interface reads the startup wakeup state saved during PMU initialization, not an event generated in real time during operation
- The interface returns failure during a normal cold boot or when no wakeup source is identified
- If the PMU reports multiple wakeup sources simultaneously, the interface returns failure, and the application should not treat the single returned name as the sole source
- This interface does not require a PAD number; the mapping between PADs and names is determined jointly by the kernel configuration and the PMU state during the current startup

**Syntax**

```c
int drv_pmu_wakeup_source_get(drv_pmu_inst_t *inst, char *name, size_t name_size);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | PMU instance | Input |
| `name` | Buffer that outputs the wakeup source name | Output |
| `name_size` | Size of the `name` buffer in bytes | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

**Possible Wakeup Source Names**

- PAD wakeup: Returns the corresponding PAD's Kconfig `wakeup source name`, such as `PIR_WAKEUP`; when PAD64 is enabled as a general wakeup source, its source name is returned (default: `PAD64_WAKEUP`)
- PAD64 long-press power-on (when `RT_PMU_SHUTDOWN_WAKEUP_PAD64` is not enabled): `long press key wake up`
- RTC wakeup: `RTC`

### drv_pmu_rtc_schedule_power_cycle

**Description**

Configures a one-time RTC scheduled shutdown/power-on flow.

The system shuts down after `shutdown_after_s` seconds and automatically powers on after waiting an additional `poweron_after_s` seconds following shutdown.

- Both `shutdown_after_s` and `poweron_after_s` must be greater than or equal to `DRV_PMU_POWER_CYCLE_MIN_DELAY_S`, whose current value is `2` seconds
- `poweron_after_s` is measured from the moment of shutdown, not from the moment the interface is called
- This interface configures the power cycle only once; to cancel a task that has not started execution, call `drv_pmu_rtc_cancel_power_cycle()`
- If the RTC shutdown flow has already entered the actual shutdown stage, calling the cancellation interface cannot guarantee that shutdown will be prevented

**Syntax**

```c
int drv_pmu_rtc_schedule_power_cycle(drv_pmu_inst_t *inst, uint32_t shutdown_after_s, uint32_t poweron_after_s);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | PMU instance | Input |
| `shutdown_after_s` | Delay before shutdown, in seconds | Input |
| `poweron_after_s` | Delay before powering on again, in seconds | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pmu_rtc_cancel_power_cycle

**Description**

Cancels the currently configured RTC scheduled shutdown/power-on flow.

**Syntax**

```c
int drv_pmu_rtc_cancel_power_cycle(drv_pmu_inst_t *inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | PMU instance | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

## Data Types

### drv_pmu_inst_t

**Description**

A PMU HAL instance handle that internally encapsulates the `/dev/pmu_pwrkey` device node, signal wait set, and notification registration state. This type is transparent to the user.

## Usage Flow

### Application-Initiated Immediate Shutdown

1. Call `drv_pmu_inst_create()` to create an instance
1. The application completes the necessary resource cleanup
1. Call `drv_pmu_shutdown_now()` to shut down immediately

This interface does not represent the power button policy and does not check the long-press state. If the product requires “Only a long press can power off,” the application code should not call this interface and should use only the power button monitoring flow below.

### Long-Press Shutdown Scenario

1. Call `drv_pmu_inst_create()` to create a device handle
1. Call `drv_pmu_key_register_notify()` to register for power button event notifications
1. Repeatedly call `drv_pmu_key_wait_shutdown()` to wait for a shutdown request
1. Perform user-space cleanup after receiving a shutdown request
1. Call `drv_pmu_key_confirm_shutdown()` to confirm that cleanup is complete
1. Call `drv_pmu_inst_destroy()` before exiting to release resources

### RTC Scheduled Power Cycle Scenario

1. Call `drv_pmu_inst_create()` to create a device handle
1. Call `drv_pmu_rtc_schedule_power_cycle()` to configure the shutdown and startup delays
1. To cancel, call `drv_pmu_rtc_cancel_power_cycle()`
1. Call `drv_pmu_inst_destroy()` when finished to release resources

## Usage Examples

### Example of Listening for a Long Press to Shut Down

```c
#include <stdio.h>
#include "drv_pmu.h"

int pmu_wait_shutdown(void)
{
    drv_pmu_inst_t *pmu = NULL;
    if (drv_pmu_inst_create(&pmu) < 0)
        return -1;

    if (drv_pmu_key_register_notify(pmu, 0) < 0)
        goto err;

    for (;;) {
        int ret = drv_pmu_key_wait_shutdown(pmu, -1);

        if (ret < 0)
            goto err;
        if (ret > 0)
            continue;

        /* Perform user-space cleanup */
        if (drv_pmu_key_confirm_shutdown(pmu) < 0)
            goto err;
        break;
    }

    drv_pmu_inst_destroy(&pmu);
    return 0;

err:
    drv_pmu_inst_destroy(&pmu);
    return -1;
}
```

### Example of Scheduled Power On and Shutdown Using the RTC

```c
#include <stdint.h>
#include "drv_pmu.h"

int pmu_schedule_cycle(uint32_t shutdown_after_s, uint32_t poweron_after_s)
{
    drv_pmu_inst_t *pmu = NULL;
    int ret = -1;

    if (drv_pmu_inst_create(&pmu) < 0)
        return -1;

    if (drv_pmu_rtc_schedule_power_cycle(pmu,
                                     shutdown_after_s,
                                     poweron_after_s) < 0)
        goto out;

    ret = 0;

out:
    drv_pmu_inst_destroy(&pmu);
    return ret;
}
```

## Precautions

1. Before use, ensure that the system has enabled `RT_USING_RTC_PMU` and that the device node `/dev/pmu_pwrkey` exists.
1. `drv_pmu_key_wait_shutdown()` relies on the signal notification mechanism. It is recommended that a dedicated thread uniformly wait for and handle it.
1. `drv_pmu_key_confirm_shutdown()` applies only to shutdown requests issued by the kernel. After the confirmation is called, the driver waits for the power key to be released and then performs the shutdown. A short press is consumed directly on the kernel side and does not trigger a notification or shutdown.
1. `drv_pmu_shutdown_now()` bypasses the long-press policy. When using it, the application must be responsible for cleanup.
1. If the application decides not to shut down, it may omit the call to `drv_pmu_key_confirm_shutdown()`, and the system will continue running.
1. `drv_pmu_rtc_schedule_power_cycle()` relies on the current RTC time being correct. Before use, it is recommended to first confirm that the RTC time has been set.
1. `drv_pmu_wakeup_source_get()` should be called as early as possible after startup. It reads the state saved during the current boot and cannot be used to monitor subsequent wake-up events.
1. After `RT_PMU_LONG_PRESS_POWERON_CONFIG` is enabled, the driver writes the PMU hardware long-press power-on threshold for PAD64 according to `RT_PMU_LONG_PRESS_POWERON_SECONDS`. When it is disabled, the driver does not modify this register.
1. After modifying Kconfig, the kernel configuration must be regenerated, and the kernel must be compiled and flashed. The user-space HAL and `pmu.elf` must also use new versions that are consistent with the kernel ABI.

### Reference Example

Please refer to `src/rtsmart/examples/peripheral/pmu/test_pmu.c`. The example program is invoked through ELF command-line arguments, rather than through the built-in msh `pmu` command:

```text
/sdcard/app/examples/peripheral/pmu.elf wakeup_source
/sdcard/app/examples/peripheral/pmu.elf wakeup_level 68
/sdcard/app/examples/peripheral/pmu.elf powercycle 10 30
/sdcard/app/examples/peripheral/pmu.elf cancel
```

Where:

- `wakeup_source`: reads the wake-up source for the current boot; it may be a configured PAD name, `long press key wake up`, or `RTC`
- `wakeup_level <pad>`: continuously reads the current level of the specified enabled PAD
- `powercycle <shutdown_after_s> <poweron_after_s>`: pass at least `2 2`
