# Watchdog (WDT) Example

## Introduction

This example demonstrates how to set the timeout, start the watchdog, feed it periodically, and return the watchdog-feeding task to the kernel upon exit.

Source location: `src/rtsmart/examples/peripheral/wdt/test_wdt.c`

## Example Behavior

- Set a timeout of 1 to 60 seconds and start the watchdog. The actual timeout may be rounded due to hardware limitations.
- In the default mode, the application calls `wdt_feed()` periodically. After specifying `--no-feed`, the application stops feeding the watchdog from the moment the watchdog is started.
- In either of the above modes, pressing Ctrl+C before timeout calls `wdt_close()` to return feeding to the kernel. This does not stop the watchdog.
- `--exit-no-handoff` disables automatic handoff and exits immediately. Process cleanup closes the handle without restarting the countdown or resuming kernel feeding.

## Key Interfaces

- `wdt_set_timeout()` / `wdt_get_timeout()`
- `wdt_start()`
- `wdt_feed()`
- `wdt_set_auto_handoff()`
- `wdt_close()`

## Build and Run

In `make menuconfig`, select `RT-Smart UserSpace Examples Configuration`, `Enable build peripheral examples` and `Enable Build wdt`. Rebuild and flash the firmware, then run on the board:

```shell
cd /sdcard/app/examples/peripheral
./wdt.elf 5
```

> **Timeout test:** Run this only when the board can be rebooted. Unless interrupted with Ctrl+C before the timeout, this command causes a reboot.

```shell
./wdt.elf 5 --no-feed
```

> **Process exit test:** The following command returns to the shell, then the board resets when the watchdog expires. Ctrl+C after exit cannot cancel the reset.

```shell
./wdt.elf 5 --exit-no-handoff
```

```{admonition} Tip
For WDT interface details, please refer to the [WDT API Documentation](../../api_reference/peripheral/wdt.md).
```
