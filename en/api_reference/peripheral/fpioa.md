# Pin Multiplexing (FPIOA) API Reference

## Overview

K230 integrates an FPIOA (Field Programmable IO Array) controller for managing the function multiplexing of chip pins. The controller supports up to 64 pins, and each pin can be configured with various functions, including but not limited to GPIO, UART, SPI, I2C, PWM, and other peripheral functions.

## API Reference

### drv_fpioa_get_pin_cfg

**Description**

Gets the configuration register value of the specified pin.

**Syntax**

```c
int drv_fpioa_get_pin_cfg(int pin, uint32_t* value);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number, in the range `[0, 63]` | Input |
| `value` | Pointer used to store the configuration value | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_fpioa_set_pin_cfg

**Description**

Sets the configuration register value of the specified pin.

**Syntax**

```c
int drv_fpioa_set_pin_cfg(int pin, uint32_t value);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number, in the range `[0, 63]` | Input |
| `value` | Configuration value to set | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_fpioa_get_pin_func

**Description**

Gets the function currently configured for the specified pin.

**Syntax**

```c
int drv_fpioa_get_pin_func(int pin, fpioa_func_t* func);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number, in the range `[0, 63]` | Input |
| `func` | Pointer used to store the function type | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_fpioa_set_pin_func

**Description**

Sets the function of the specified pin. If the function has already been assigned to another pin, the configuration of the other pin is cleared first.

**Syntax**

```c
int drv_fpioa_set_pin_func(int pin, fpioa_func_t func);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number, in the range `[0, 63]` | Input |
| `func` | Function type to set | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure (the pin does not support the function) |

### drv_fpioa_func_available_pins

**Description**

Gets all pins to which the specified function can be assigned.

**Syntax**

```c
int drv_fpioa_func_available_pins(fpioa_func_t func, int pins[FPIOA_PIN_FUNC_ALT_NUM]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `func` | Function type | Input |
| `pins` | Array used to store pin numbers, up to 4 | Output |

**Return Value**

- Number of available pins

### drv_fpioa_pin_supported_funcs

**Description**

Gets all functions supported by the specified pin.

**Syntax**

```c
int drv_fpioa_pin_supported_funcs(int pin, fpioa_func_t funcs[FPIOA_PIN_MAX_FUNCS]);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number, in the range `[0, 63]` | Input |
| `funcs` | Array used to store function types, up to 5 | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_fpioa_get_func_name

**Description**

Gets the name string of the specified function.

**Syntax**

```c
int drv_fpioa_get_func_name(fpioa_func_t func, char* buf, size_t buf_size);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `func` | Function type | Input |
| `buf` | Buffer used to store the name | Output |
| `buf_size` | Buffer size | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_fpioa_get_pin_func_name

**Description**

Gets the name of the current function of the specified pin.

**Syntax**

```c
int drv_fpioa_get_pin_func_name(int pin, char* buf, size_t buf_size);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number | Input |
| `buf` | Buffer used to store the name | Output |
| `buf_size` | Buffer size | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_fpioa_get_pin_alt_func_names

**Description**

Gets the names of all optional functions for the specified pin, separated by "/".

**Syntax**

```c
int drv_fpioa_get_pin_alt_func_names(int pin, char* buf, size_t buf_size);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number | Input |
| `buf` | Buffer used to store the names | Output |
| `buf_size` | Buffer size | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_fpioa_get_func_assigned_pin

**Description**

Gets the pin number currently assigned to the specified function.

**Syntax**

```c
int drv_fpioa_get_func_assigned_pin(fpioa_func_t func);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `func` | Function type | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `>=0` | Pin number assigned to the function |
| `-1` | The function is unassigned or invalid |

### Pin Parameter Configuration Functions

The following functions are used to configure the electrical characteristics of pins. The `value` passed to the setter functions is usually `0` or `1`, and the drive strength parameter `ds` ranges from `0` to `15`.

#### drv_fpioa_set_pin_st

**Description**

Sets the Schmitt trigger enable of the pin.

**Syntax**

```c
int drv_fpioa_set_pin_st(int pin, int value);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number. | Input |
| `value` | Value to set. | Input |

#### drv_fpioa_get_pin_st

**Description**

Gets the Schmitt trigger enable state of the pin.

**Syntax**

```c
int drv_fpioa_get_pin_st(int pin);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number. | Input |

#### drv_fpioa_set_pin_ds

**Description**

Sets the drive strength of the pin (0-15).

**Syntax**

```c
int drv_fpioa_set_pin_ds(int pin, int value);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number. | Input |
| `value` | Value to set. | Input |

#### drv_fpioa_get_pin_ds

**Description**

Gets the drive strength of the pin.

**Syntax**

```c
int drv_fpioa_get_pin_ds(int pin);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number. | Input |

#### drv_fpioa_set_pin_pd

**Description**

Sets the pull-down resistor enable of the pin.

**Syntax**

```c
int drv_fpioa_set_pin_pd(int pin, int value);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number. | Input |
| `value` | Value to set. | Input |

#### drv_fpioa_get_pin_pd

**Description**

Gets the pull-down resistor enable state of the pin.

**Syntax**

```c
int drv_fpioa_get_pin_pd(int pin);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number. | Input |

#### drv_fpioa_set_pin_pu

**Description**

Sets the pull-up resistor enable of the pin.

**Syntax**

```c
int drv_fpioa_set_pin_pu(int pin, int value);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number. | Input |
| `value` | Value to set. | Input |

#### drv_fpioa_get_pin_pu

**Description**

Gets the pull-up resistor enable state of the pin.

**Syntax**

```c
int drv_fpioa_get_pin_pu(int pin);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number. | Input |

#### drv_fpioa_set_pin_oe

**Description**

Sets the output enable of the pin.

**Syntax**

```c
int drv_fpioa_set_pin_oe(int pin, int value);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number. | Input |
| `value` | Value to set. | Input |

#### drv_fpioa_get_pin_oe

**Description**

Gets the output enable state of the pin.

**Syntax**

```c
int drv_fpioa_get_pin_oe(int pin);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number. | Input |

#### drv_fpioa_set_pin_ie

**Description**

Sets the input enable of the pin.

**Syntax**

```c
int drv_fpioa_set_pin_ie(int pin, int value);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number. | Input |
| `value` | Value to set. | Input |

#### drv_fpioa_get_pin_ie

**Description**

Gets the input enable state of the pin.

**Syntax**

```c
int drv_fpioa_get_pin_ie(int pin);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | Pin number, in the range `[0, 63]` | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `>=0` | Success (the get function returns the current value) |
| `-1` | Failure |

## Data Types

### fpioa_func_t

**Description**

Defines all available pin functions, including GPIO0~GPIO63 and various peripheral functions (UART, SPI, I2C, PWM, etc.).

### fpioa_iomux_cfg_t

**Description**

Pin configuration structure containing the following configuration bits:

**Members**

| Member Name | Description |
| --- | --- |
| `st` | Input Schmitt trigger control enable |
| `ds` | Drive current control (4 bits) |
| `pd` | Pull-down enable |
| `pu` | Pull-up enable |
| `oe` | Output enable |
| `ie` | Input enable |
| `msc` | Voltage selection |
| `io_sel` | Multiplexed function selection (3 bits) |
| `di` | Current PAD input data |

## Usage Example

Please refer to `src/rtsmart/libs/testcases/rtsmart_hal/test_fpioa.c`
