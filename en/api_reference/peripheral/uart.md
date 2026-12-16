# Serial Communication (UART) API Reference

## Overview

K230 integrates five UART (Universal Asynchronous Receiver/Transmitter) hardware modules. The rtsmart system occupies one serial port (serial port 0 by default), while the other serial ports are available to users.

```{warning}
Before physically connecting UART pins, you must confirm whether the development board's corresponding I/O domain uses **1.8 V** or **3.3 V**, ensuring that the external device voltage levels match. Connecting 5 V UART signals is prohibited. Do not use the low-quality CH340G module shown in the documentation. For wiring requirements, module disablement images, and voltage inspection methods, see [Serial Port Levels and Adapter Module Safety](../../app_develop_guide/peripheral/uart.md).
```

## API Reference

### drv_uart_inst_create

**Description**

Creates a UART driver instance.

**Syntax**

```c
int drv_uart_inst_create(int id, drv_uart_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `id` | UART interface ID, in the range `[0, KD_HARD_UART_MAX_NUM-1]` | Input |
| `inst` | Double pointer used to store the created instance | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Created successfully |
| `-1` | Invalid parameter |
| `-2` | Invalid UART ID |
| `-3` | Memory allocation failed |

### drv_uart_inst_destroy

**Description**

Destroys a UART driver instance.

**Syntax**

```c
void drv_uart_inst_destroy(drv_uart_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Double pointer pointing to the instance to be destroyed | Input/Output |

**Return Value**

None.

### drv_uart_read

**Description**

Reads data from the UART.

**Syntax**

```c
ssize_t drv_uart_read(drv_uart_inst_t* inst, uint8_t* buffer, size_t size);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | UART instance | Input |
| `buffer` | Buffer for storing the data read | Output |
| `size` | Number of bytes to read | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| On success | Number of bytes actually read |
| Negative value | Error code |

### drv_uart_write

**Description**

Writes data to the UART.

**Syntax**

```c
ssize_t drv_uart_write(drv_uart_inst_t* inst, const uint8_t* buffer, size_t size);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | UART instance | Input |
| `buffer` | Data to write | Input |
| `size` | Number of bytes to write | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| On success | Number of bytes actually written |
| Negative value | Error code |

### drv_uart_poll

**Description**

Polls UART read availability.

**Syntax**

```c
int drv_uart_poll(drv_uart_inst_t* inst, int timeout_ms);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | UART instance | Input |
| `timeout_ms` | Timeout (milliseconds); `-1` means wait indefinitely, and `0` means non-blocking | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `>0` | Data is available to read |
| `0` | Timed out |
| `-1` | Invalid parameter |
| `-errno` | Polling error (negative errno value) |
| `-EIO` | Device error |

### drv_uart_recv_available

**Description**

Checks the number of bytes available to read.

**Syntax**

```c
ssize_t drv_uart_recv_available(drv_uart_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | UART instance | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| On success | Number of bytes available to read |
| Negative value | Error code |

### drv_uart_is_dtr_asserted

**Description**

For a valid hardware UART instance, this function always returns `1` and does not read the DTR pin. For other valid instances, the DTR (Data Terminal Ready) status is queried through the driver.

**Syntax**

```c
int drv_uart_is_dtr_asserted(drv_uart_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | UART instance | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `1` | DTR is asserted. A valid hardware UART instance always returns `1`. |
| `0` | DTR is not asserted |
| `-1` | Invalid instance: `inst == NULL` or `inst->fd == -1` |
| `-2` | IOCTL error |

### drv_uart_send_break

**Description**

Sends a break signal on the UART TX line. The TX line is forced low for a period of time to generate special event signals (such as LIN synchronization, attention requests, soft resets, etc.).

**Syntax**

```c
int drv_uart_send_break(drv_uart_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | UART instance | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Invalid instance or not opened |
| `-2` | IOCTL call failed |

### drv_uart_set_config

**Description**

Sets the UART configuration.

**Syntax**

```c
int drv_uart_set_config(drv_uart_inst_t* inst, struct uart_configure* cfg);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | UART instance | Input |
| `cfg` | Configuration structure | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Invalid parameter |
| `-2` | IOCTL error |

**Notes**

This function cannot modify `bufsz`. Use `drv_uart_configure_buffer_size` to modify the buffer size.

### drv_uart_get_config

**Description**

Gets the current UART configuration.

**Syntax**

```c
int drv_uart_get_config(drv_uart_inst_t* inst, struct uart_configure* cfg);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | UART instance | Input |
| `cfg` | Structure used to store the configuration | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Invalid parameter |
| `-2` | IOCTL error |

### drv_uart_configure_buffer_size

**Description**

Configures the buffer size of the specified UART device.

**Syntax**

```c
int drv_uart_configure_buffer_size(int id, uint16_t size);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `id` | UART device ID (e.g., 0 for UART0, 1 for UART1, etc.) | Input |
| `size` | Buffer size to set | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Invalid UART ID or invalid state |
| `-2` | Device not found or configuration failed |

**Notes**

This function should be called before creating an instance.

### drv_uart_get_id

**Description**

Gets the ID of a UART instance.

**Syntax**

```c
int drv_uart_get_id(drv_uart_inst_t *inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | UART instance | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| When valid | UART ID |
| When invalid | `-1` |

### drv_uart_get_fd

**Description**

Gets the file descriptor of a UART instance.

**Syntax**

```c
int drv_uart_get_fd(drv_uart_inst_t *inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | UART instance | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| When valid | File descriptor |
| When invalid | `-1` |

## Data Types

### struct uart_configure

**Description**

UART configuration structure containing the following members:

**Members**

| Member Name | Description |
| --- | --- |
| `baud_rate` | Baud rate |
| `data_bits` | Number of data bits (5–9) |
| `stop_bits` | Stop bits (0–3 corresponds to 1–4 stop bits) |
| `parity` | Parity (0: no parity, 1: odd parity, 2: even parity) |
| `bit_order` | Bit order (0: LSB first, 1: MSB first) |
| `invert` | Signal inversion (0: normal mode, 1: inverted mode) |
| `bufsz` | Buffer size |
| `reserved` | Reserved field |

## Usage Examples

Please refer to `src/rtsmart/examples/peripheral/uart/test_uart.c`

## Notes

1. The `bufsz` field of `struct uart_configure` can only be modified through the `drv_uart_configure_buffer_size` interface. It cannot be modified using `drv_uart_set_config`. The usual approach is to first call `drv_uart_get_config` to obtain the current configuration, modify the other parameters except `bufsz`, and then call `drv_uart_set_config`.

1. `drv_uart_configure_buffer_size` must be called before creating an instance.

1. The invert field is not supported on K230.
