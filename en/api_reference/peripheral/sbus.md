# SBUS Communication API Reference

## Overview

K230 supports implementing the SBUS (Serial Bus) protocol through the UART interface. SBUS is a serial communication protocol commonly used for remote-control receivers, using a 100 kbps baud rate, 8 data bits, 2 stop bits, and even parity. It supports 16 channels (with 11-bit precision per channel), as well as frame-lost and failsafe flag bits.

```{warning}
Before connecting an SBUS device, the signal voltage levels of the K230 UART I/O domain and the external device must be verified. Inputting 5 V signals is prohibited. For complete requirements, see [Serial Port Levels and Adapter Module Safety](../../app_develop_guide/peripheral/uart.md).
```

## API Reference

### sbus_create

**Description**

Creates an SBUS device instance and configures the UART parameters.

**Syntax**

```c
sbus_dev_t sbus_create(int uart_id);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `uart` | UART device ID; supports 1 ~ 4, representing uart1 ~ uart4 | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| Success | Returns the SBUS device handle |
| Failure | Returns `NULL` |

### sbus_destroy

**Description**

Destroys the SBUS device instance and releases resources.

**Syntax**

```c
void sbus_destroy(sbus_dev_t dev);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `dev` | SBUS device handle | Input |

**Return Value**

None.

### sbus_set_channel

**Description**

Sets the value of the specified channel.

**Syntax**

```c
int sbus_set_channel(sbus_dev_t dev, uint8_t channel_index, uint16_t value);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `dev` | SBUS device handle | Input |
| `channel_index` | Channel index, in the range `[0, 15]` | Input |
| `value` | Channel value, with 11-bit precision, typically in the range `[172, 1811]`, with a center value of 1024 | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### sbus_set_all_channels

**Description**

Sets the values of all 16 channels.

**Syntax**

```c
int sbus_set_all_channels(sbus_dev_t dev, uint16_t *channels);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `dev` | SBUS device handle | Input |
| `channels` | Array containing the values of 16 channels | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### sbus_set_flags

**Description**

Sets the SBUS flag bits.

**Syntax**

```c
void sbus_set_flags(sbus_dev_t dev, const sbus_flag_t *flags);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `dev` | SBUS device handle | Input |
| `flags` | Pointer to the flag-bit structure | Input |

**Return Value**

None.

### sbus_get_flags

**Description**

Gets the current SBUS flag bits.

**Syntax**

```c
void sbus_get_flags(sbus_dev_t dev, sbus_flag_t *flags_out);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `dev` | SBUS device handle | Input |
| `flags_out` | Pointer to the structure used to store the flag bits | Output |

**Return Value**

None.

### sbus_send_frame

**Description**

Sends an SBUS data frame. The currently configured channel values and flag bits are encoded into a 25-byte SBUS frame and sent through the UART.

**Syntax**

```c
int sbus_send_frame(sbus_dev_t dev);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `dev` | SBUS device handle | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### sbus_set_debug

**Description**

Sets the debug mode. In debug mode, the decoded channel values and flag bits are printed when a frame is sent.

**Syntax**

```c
void sbus_set_debug(sbus_dev_t dev, bool val);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `dev` | SBUS device handle | Input |
| `val` | `true` enables debugging, `false` disables debugging | Input |

**Return Value**

None.

## Data Types

### sbus_flag_t

**Description**

SBUS flag bit structure.

**Members**

| Member Name | Description |
| --- | --- |
| `ch17` | Digital channel 17 status |
| `ch18` | Digital channel 18 status |
| `frame_lost` | Frame loss flag |
| `failsafe` | Failsafe flag |

### sbus_dev_t

**Description**

SBUS device handle type.

## Usage Example

Please refer to `src/rtsmart/libs/testcases/rtsmart_hal/test_sbus.c`

**Notes**

1. Before use, the corresponding UART TX pin must be configured via FPIOA.
