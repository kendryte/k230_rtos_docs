# I2C Bus API Reference

## Overview

K230 has a total of 5 i2c channels. The i2c module supports master and slave modes, 7/10-bit addressing, and interrupts. The i2c module supports transfer rates of 100k/400k/1M/3.4M.

## API Reference

### I2C Master Mode Interfaces

#### drv_i2c_inst_create

**Description**

Creates an I2C master instance.

**Syntax**

```c
int drv_i2c_inst_create(int id, uint32_t freq, uint32_t timeout_ms, uint8_t scl, uint8_t sda, drv_i2c_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `id` | I2C number. 0-4 are hardware I2C, and values greater than 4 are software I2C | Input |
| `freq` | I2C clock frequency (Hz) | Input |
| `timeout_ms` | Timeout duration (milliseconds) | Input |
| `scl` | SCL pin number (valid for software I2C; must be less than 64) | Input |
| `sda` | SDA pin number (valid for software I2C; must be less than 64) | Input |
| `inst` | Used to store the pointer to the created I2C instance | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_i2c_inst_destroy

**Description**

Destroys an I2C master instance and releases resources.

**Syntax**

```c
void drv_i2c_inst_destroy(drv_i2c_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Pointer to the I2C instance pointer | Input/Output |

**Return Value**

None.

#### drv_i2c_set_7b_addr

**Description**

Sets I2C to 7-bit address mode.

**Syntax**

```c
int drv_i2c_set_7b_addr(drv_i2c_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | I2C instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_i2c_set_10b_addr

**Description**

Sets I2C to 10-bit address mode.

**Syntax**

```c
int drv_i2c_set_10b_addr(drv_i2c_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | I2C instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_i2c_set_freq

**Description**

Sets the I2C clock frequency.

**Syntax**

```c
int drv_i2c_set_freq(drv_i2c_inst_t* inst, uint32_t freq);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | I2C instance pointer | Input |
| `freq` | Clock frequency (Hz) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_i2c_set_timeout

**Description**

Sets the I2C timeout duration.

**Syntax**

```c
int drv_i2c_set_timeout(drv_i2c_inst_t* inst, uint32_t timeout_ms);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | I2C instance pointer | Input |
| `timeout_ms` | Timeout duration (milliseconds) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_i2c_transfer

**Description**

Performs an I2C transfer operation.

**Syntax**

```c
int drv_i2c_transfer(drv_i2c_inst_t* inst, i2c_msg_t* msgs, int msg_cnt);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | I2C instance pointer | Input |
| `msgs` | Message array | Input/Output |
| `msg_cnt` | Number of messages | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### I2C Master Property Getter Functions

**Description**

Gets the properties of an I2C master instance.

**Syntax**

```c
uint32_t drv_i2c_master_get_type(drv_i2c_inst_t* inst);
int drv_i2c_master_get_id(drv_i2c_inst_t* inst);
int drv_i2c_master_get_fd(drv_i2c_inst_t* inst);
uint32_t drv_i2c_master_get_freq(drv_i2c_inst_t* inst);
uint32_t drv_i2c_master_get_timeout_ms(drv_i2c_inst_t* inst);
uint8_t drv_i2c_master_get_pin_scl(drv_i2c_inst_t* inst);
uint8_t drv_i2c_master_get_pin_sda(drv_i2c_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Handle of the corresponding I2C instance. | Input |

**Return Value**

Each interface returns the corresponding instance property:

| Interface | Description |
| --- | --- |
| `drv_i2c_master_get_type` | Gets the I2C type (hardware/software) |
| `drv_i2c_master_get_id` | Gets the I2C number |
| `drv_i2c_master_get_fd` | Gets the file descriptor |
| `drv_i2c_master_get_freq` | Gets the clock frequency |
| `drv_i2c_master_get_timeout_ms` | Gets the timeout duration |
| `drv_i2c_master_get_pin_scl` | Gets the SCL pin number |
| `drv_i2c_master_get_pin_sda` | Gets the SDA pin number |

### I2C Slave Mode Interface

#### drv_i2c_slave_inst_create

**Description**

Creates an I2C slave instance.

**Syntax**

```c
int drv_i2c_slave_inst_create(int id, uint32_t buffer_size, uint16_t slave_address, uint8_t scl, uint8_t sda, drv_i2c_slave_inst_t** inst);
```

**Parameters**

| Parameter | Description | Input/Output |
| --- | --- | --- |
| `id` | I2C number | Input |
| `buffer_size` | Buffer size | Input |
| `slave_address` | Slave address | Input |
| `scl` | SCL pin number | Input |
| `sda` | SDA pin number | Input |
| `inst` | Used to store the pointer to the created slave instance | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### I2C Slave Property Getter Functions

**Description**

Gets the properties of an I2C slave instance.

**Syntax**

```c
int drv_i2c_slave_get_id(drv_i2c_slave_inst_t* inst);
int drv_i2c_slave_get_fd(drv_i2c_slave_inst_t* inst);
uint8_t drv_i2c_slave_get_pin_scl(drv_i2c_slave_inst_t* inst);
uint8_t drv_i2c_slave_get_pin_sda(drv_i2c_slave_inst_t* inst);
uint32_t drv_i2c_slave_get_buffer_size(drv_i2c_slave_inst_t* inst);
uint16_t drv_i2c_slave_get_slave_address(drv_i2c_slave_inst_t* inst);
```

**Parameters**

| Parameter | Description | Input/Output |
| --- | --- | --- |
| `inst` | Corresponding I2C instance handle. | Input |

**Return Value**

Each interface returns the corresponding instance property:

| Interface | Description |
| --- | --- |
| `drv_i2c_slave_get_id` | Gets the I2C number |
| `drv_i2c_slave_get_fd` | Gets the file descriptor |
| `drv_i2c_slave_get_pin_scl` | Gets the SCL pin number |
| `drv_i2c_slave_get_pin_sda` | Gets the SDA pin number |
| `drv_i2c_slave_get_buffer_size` | Gets the buffer size |
| `drv_i2c_slave_get_slave_address` | Gets the slave address |

## Data Types

### drv_i2c_inst_t

**Description**

I2C master instance structure, containing I2C configuration and status information.

### i2c_msg_t

**Description**

I2C message structure.

**Members**

| Member Name | Description |
| --- | --- |
| `addr` | Device address |
| `flags` | Transfer flags (read/write, 10-bit address, etc.) |
| `len` | Data length |
| `buf` | Data buffer pointer |

### drv_i2c_slave_inst_t

**Description**

I2C slave instance structure.

### I2C Transfer Flags

**Members**

| Member Name | Description |
| --- | --- |
| `DRV_I2C_WR` | Write operation |
| `DRV_I2C_RD` | Read operation |
| `DRV_I2C_ADDR_10BIT` | 10-bit address mode |
| `DRV_I2C_NO_START` | Do not send the start signal |
| `DRV_I2C_IGNORE_NACK` | Ignore NACK |
| `DRV_I2C_NO_READ_ACK` | Do not send ACK during reading |
| `DRV_I2C_NO_STOP` | Do not send the stop signal |

## Usage Example

Please refer to `src/rtsmart/examples/peripheral/i2c_ssd1306/test_i2c_ssd1306.c`

**Notes**

1. Before using hardware I2C, the corresponding pin functions must be configured through FPIOA
