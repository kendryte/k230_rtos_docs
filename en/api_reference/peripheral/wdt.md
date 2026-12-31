# Watchdog (WDT) API Reference

## Overview

By default, the K230 watchdog is fed by the kernel. Once a user process takes over, it must feed the watchdog before the timeout expires; otherwise, the system will reset. The hardware watchdog cannot be stopped once started.

## API Reference

### wdt_set_timeout

**Description**

Sets the watchdog timeout.

**Syntax**

```c
int wdt_set_timeout(uint32_t timeout_sec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `timeout_sec` | Timeout in seconds, with a minimum of 1. The actual timeout is rounded up to the nearest hardware-supported level and may be up to approximately 3% longer. | Input |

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
| `>=0` | Current timeout in seconds |
| `-1` | Failure |

### wdt_start

**Description**

Starts the watchdog. After it is started, the watchdog must be fed periodically; otherwise, the system will reset after the timeout expires.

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

> **Deprecated:** `wdt_stop()` is a **no-op** and is retained only for backward compatibility. Use `wdt_close()` to release the userspace handle.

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

### wdt_set_auto_handoff

**Description**

After `wdt_start()` is called, only the process currently controlling the watchdog can set the behavior when it calls `wdt_close()`, exits, or crashes. This setting itself does not feed the watchdog.

| `enable` | Behavior when the controlling process closes the watchdog, exits, or crashes |
| --- | --- |
| `1` (default) | The kernel restores the default timeout and resumes feeding the watchdog. |
| `0` | The remaining countdown since the last feed is retained. Neither the kernel nor other processes can take over before the system resets. The only exception is a thermal shutdown: in this case, the kernel continues feeding the watchdog to prevent the board from resetting under high temperatures. |

To properly hand the watchdog back to the kernel, be sure to call `wdt_set_auto_handoff(1)` **before** calling `wdt_close()` and confirm that it succeeds.

This setting also takes effect when a child process or another process still has the device open. In this case, if the controlling process crashes or exits, the kernel may take up to 0.5 seconds to resume feeding the watchdog, and it may take longer when the CPU is fully loaded; if the remaining countdown is shorter, the system may still reset.

Although the process ID remains unchanged, the controlling process calling `execve()` is equivalent to exiting. When set to `1`, the kernel resumes feeding the watchdog, and the new program can start the watchdog again. When set to `0`, the system will reset after the timeout expires, and the new program cannot prevent it. If you do not want the system to reset, call `wdt_set_auto_handoff(1)` before calling `execve()`.

**Syntax**

```c
int wdt_set_auto_handoff(int enable);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `enable` | `1`: The kernel resumes feeding the watchdog; `0`: The countdown continues until the system resets | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure: `enable` is not `0` or `1`, the current process is not controlling the watchdog, or the kernel version is too old to support this setting |

### wdt_close

**Description**

Relinquishes control of the watchdog and closes the userspace handle. By default, the kernel resumes feeding the watchdog. If automatic handoff has been disabled, the watchdog countdown continues until the system resets. When called by a process that does not control the watchdog, such as a child process of the controlling process, it only closes the handle.

Before calling `wdt_close()`, stop all watchdog-feeding threads. When automatic handoff is enabled, executing `wdt_feed()` during or after the call may cause the watchdog to be taken over again, in which case the system will reset once feeding stops.

**Syntax**

```c
int wdt_close(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success; also returns `0` when called by a process that does not control the watchdog |
| `-1` | The handle is no longer available, but it cannot be confirmed that the watchdog has been relinquished or the handle has been closed properly; the system may still reset after the timeout expires |

Older kernels cannot confirm the result of the handoff, so `wdt_close()` always returns `-1`. On these kernels, the kernel resumes feeding the watchdog only when no other process has the device open.

### wdt_feed

**Description**

Feeds the watchdog and refreshes the watchdog timer to prevent the system from resetting.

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

The following code resets the system when the process hangs or crashes, but does not reset it during normal shutdown:

```c
if (wdt_set_timeout(5) != 0 || wdt_start() != 0 || wdt_set_auto_handoff(0) != 0)
    return -1; /* The countdown may have already started: the kernel takes over feeding the watchdog after the process exits */

while (running) {
    do_work(); /* The execution time must be less than 5 seconds */
    wdt_feed();
}

/* Normal shutdown: enable auto handoff first, then close. */
if (wdt_set_auto_handoff(1) != 0 || wdt_close() != 0)
    printf("The system may reset after the timeout\n");
```

For the complete program, see `src/rtsmart/examples/peripheral/wdt/test_wdt.c`
