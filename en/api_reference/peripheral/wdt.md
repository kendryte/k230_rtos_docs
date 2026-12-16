# Watchdog (WDT) API Reference

## Overview

K230 integrates a watchdog timer (Watchdog Timer) for monitoring the system operating status. When the system encounters an abnormality and cannot "feed the watchdog" in a timely manner, the watchdog triggers a system reset to prevent the system from hanging. The watchdog timeout period is configurable and supports start, stop, and feed operations.

## API Reference

### wdt_set_timeout

**Description**

Sets the watchdog timeout period.

**Syntax**

```c
int wdt_set_timeout(uint32_t timeout_sec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `timeout_sec` | Timeout period (seconds) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### wdt_get_timeout

**Description**

Gets the current watchdog timeout setting.

**Syntax**

```c
uint32_t wdt_get_timeout(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `>=0` | Current timeout period (seconds) |
| `-1` | Failure |

### wdt_start

**Description**

Starts the watchdog. After startup, the watchdog must be fed regularly; otherwise, the system will reset after the timeout expires.

**Syntax**

```c
int wdt_start();
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### wdt_stop

**Description**

> **Deprecated:** `wdt_stop()` is a **no-op** and is retained only for backward compatibility. It returns `0` but does not actually stop the watchdog. Use `wdt_close()` to release the user-space handle and return watchdog feeding to the kernel.

**Syntax**

```c
int wdt_stop(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Always returns success (but does not stop the watchdog) |

### wdt_close

**Description**

The close operation releases the user-space handle and returns watchdog feeding to the kernel. This is the correct way to release watchdog resources. After `wdt_close()` is called, the watchdog will once again be managed by the kernel.

**Syntax**

```c
int wdt_close(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### wdt_feed

**Description**

Feeds the watchdog and refreshes the watchdog timer to prevent a system reset.

**Syntax**

```c
int wdt_feed();
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

## Usage Example

Please refer to `src/rtsmart/examples/peripheral/wdt/test_wdt.c`
