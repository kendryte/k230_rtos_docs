# Watchdog (WDT) API Reference

## Overview

The K230 has a hardware watchdog timer (WDT). Once started, it resets the system if the software does not feed it before the configured timeout expires. The API provides operations to configure, start, stop, and feed the watchdog.

## API Reference

### wdt_set_timeout

**Description**

Set the watchdog timeout.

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

Get the current watchdog timeout.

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

Start the watchdog. Call `wdt_feed()` before each timeout expires to avoid a system reset.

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

Feed the watchdog to restart its countdown and prevent a timeout reset.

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
