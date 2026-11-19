# Watchdog (WDT) API Reference

## Overview

The K230 integrates an internal Watchdog Timer used to monitor system running status. When the system experiences an abnormality and fails to "feed the dog" in time, the watchdog will trigger a system reset to prevent system crashes. The watchdog timeout duration is configurable, supporting start, stop, and feed operations.

## API Reference

### wdt_set_timeout

**Description**

Set the guard dog timeout.

**Syntax**

```c
int wdt_set_timeout(uint32_t timeout_sec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `timeout_sec` | Timeout (seconds) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### wdt_get_timeout

**Description**

Get the current guard dog timeout settings.

**Syntax**

```c
uint32_t wdt_get_timeout(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `>=0` | Current timeout (seconds) |
| `-1` | Failure |

### wdt_start

**Description**

Starts the door dog. The dog needs to be fed regularly after the start, otherwise the system will be reset after the time.

**Syntax**

```c
int wdt_start();
```

**Parameters**

None

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### wdt_stop

**Description**

Stop the watchdog.

**Syntax**

```c
int wdt_stop();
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

Feeding dogs, refreshing door dog timers, preventing system resets.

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

Please refer to `src/rtsmart/libs/testcases/rtsmart_hal/test_wdt.c`
