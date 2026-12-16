# SPI Bus API Reference

## Overview

The K230 integrates three SPI controllers (SPI0~SPI2) and supports master mode. It supports standard SPI modes (MODE0~MODE3), with a configurable data width of 4–32 bits. It supports single-line, dual-line, quad-line, and octal-line (SPI0 only) transfer modes. It also supports QSPI extension features, including configuration of phases such as commands, addresses, and dummy cycles.

## API Reference

### drv_spi_inst_create

**Description**

Creates an SPI instance.

**Syntax**

```c
int drv_spi_inst_create(int spi_id, bool active_low, int mode, uint32_t baudrate, uint8_t data_bits, int cs_pin, uint8_t data_line, drv_spi_inst_t *inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `spi_id` | SPI controller number, in the range `[0, 2]` | Input |
| `active_low` | Chip select signal polarity; `true` means active-low, `false` means active-high | Input |
| `mode` | SPI mode (`SPI_HAL_MODE_0` ~ `SPI_HAL_MODE_3`) | Input |
| `baudrate` | Clock frequency (Hz) | Input |
| `data_bits` | Data width, in the range `[4, 32]` | Input |
| `cs_pin` | Chip select pin number, in the range `[0, 63]`; `-1` means chip select is controlled externally | Input |
| `data_line` | Number of data lines (1/2/4/8) | Input |
| `inst` | Used to store the pointer to the created SPI instance | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `Negative value` | Failure |

### drv_spi_inst_destroy

**Description**

Destroys an SPI instance and releases resources.

**Syntax**

```c
void drv_spi_inst_destroy(drv_spi_inst_t *inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Pointer to the SPI instance pointer | Input/Output |

**Return Value**

None.

### drv_spi_transfer

**Description**

Performs a full-duplex SPI transfer.

**Syntax**

```c
int drv_spi_transfer(drv_spi_inst_t inst, const void *tx_data, void *rx_data, size_t len, bool cs_change);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | SPI instance | Input |
| `tx_data` | Transmit data buffer; `NULL` means read-only | Input |
| `rx_data` | Receive data buffer; `NULL` means write-only | Input |
| `len` | Data length (bytes) | Input |
| `cs_change` | `true` means release chip select after the transfer; `false` means keep chip select asserted | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `Positive value` | Number of bytes actually transferred |
| `Negative value` | Failure |

### drv_spi_read

**Description**

Performs an SPI read operation.

**Syntax**

```c
int drv_spi_read(drv_spi_inst_t inst, void *rx_data, size_t len, bool cs_change);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | SPI instance | Input |
| `rx_data` | Receive data buffer | Output |
| `len` | Read length (bytes) | Input |
| `cs_change` | `true` means release chip select after the transfer; `false` means keep chip select asserted | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `Positive value` | Number of bytes actually read |
| `Negative value` | Failure |

### drv_spi_write

**Description**

Performs an SPI write operation.

**Syntax**

```c
int drv_spi_write(drv_spi_inst_t inst, const void *tx_data, size_t len, bool cs_change);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | SPI instance | Input |
| `tx_data` | Transmit data buffer | Input |
| `len` | Write length (bytes) | Input |
| `cs_change` | `true` means release chip select after the transfer; `false` means keep chip select asserted | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `Positive value` | Number of bytes actually written |
| `Negative value` | Failure |

### drv_spi_transfer_message

**Description**

Performs an advanced QSPI transfer, supporting configurations such as commands, addresses, and dummy cycles.

**Syntax**

```c
int drv_spi_transfer_message(drv_spi_inst_t inst, struct rt_qspi_message *msg);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | SPI instance | Input |
| `msg` | QSPI message structure | Input/Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `Positive value` | Number of bytes actually transferred |
| `Negative value` | Failure |

## Data Types

### SPI Mode Definitions

**Members**

| Member Name | Description |
| --- | --- |
| `SPI_HAL_MODE_0` | CPOL = 0, CPHA = 0 |
| `SPI_HAL_MODE_1` | CPOL = 0, CPHA = 1 |
| `SPI_HAL_MODE_2` | CPOL = 1, CPHA = 0 |
| `SPI_HAL_MODE_3` | CPOL = 1, CPHA = 1 |

### Data Line Configuration

**Members**

| Member Name | Description |
| --- | --- |
| `SPI_HAL_DATA_LINE_1` | Single-line SPI |
| `SPI_HAL_DATA_LINE_2` | Dual-line SPI |
| `SPI_HAL_DATA_LINE_4` | Quad-line QSPI |
| `SPI_HAL_DATA_LINE_8` | Octal-line SPI (supported only by SPI0) |

### drv_spi_inst_t

**Description**

SPI instance handle type.

### rt_spi_message

**Description**

SPI message structure.

**Members**

| Member Name | Description |
| --- | --- |
| `send_buf` | Send data buffer |
| `recv_buf` | Receive data buffer |
| `length` | Data length |
| `next` | Next message (linked list) |
| `cs_take` | Whether to assert chip select |
| `cs_release` | Whether to release chip select |

### rt_qspi_message

**Description**

QSPI extended message structure, inherited from `rt_spi_message`.

**Members**

| Member Name | Description |
| --- | --- |
| `instruction` | Instruction phase configuration |
| `address` | Address phase configuration |
| `alternate_bytes` | Alternate byte phase configuration |
| `dummy_cycles` | Number of dummy cycles |
| `qspi_data_lines` | Number of data lines used in the data phase |

## Usage Examples

Please refer to `src/rtsmart/examples/peripheral/spi_st7789/test_spi_st7789.c` and `src/rtsmart/examples/peripheral/spi_w25qxx/test_spi_wq128.c`

**Notes**

1. Before using SPI, the corresponding pin functions (CLK, MOSI, MISO, etc.) must be configured through FPIOA.
1. 8-wire mode is supported only by SPI0.
1. When the chip select pin is set to -1, the chip select signal must be controlled externally, and the `cs_change` parameter will not take effect.
1. drv_spi_transfer_message supports hardware chip select, while other HAL interfaces support only software chip select.
