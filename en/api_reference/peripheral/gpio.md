# General-Purpose Input/Output (GPIO) API Reference

## Overview

The k230 has 2 GPIO banks, each containing 32 GPIO ports, for a total of 64 GPIO ports. Every GPIO port supports input and output functions, rising-edge interrupts, falling-edge interrupts, high- and low-level interrupts, and both-edge interrupts. The interrupts of each GPIO port on the k230 are independent of and do not affect one another.

## API Reference

### drv_gpio_inst_create

**Description**

Creates a GPIO instance. Before creating the instance, ensure that the corresponding pin has been configured as a GPIO function through FPIOA.

**Syntax**

```c
int drv_gpio_inst_create(int pin, drv_gpio_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pin` | GPIO pin number, ranging from `[0, 71]` | Input |
| `inst` | Used to store the pointer to the created GPIO instance | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_gpio_inst_destroy

**Description**

Destroys a GPIO instance and releases its resources.

**Syntax**

```c
void drv_gpio_inst_destroy(drv_gpio_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Pointer to the GPIO instance pointer | Input/Output |

**Return Value**

None.

### drv_gpio_value_set

**Description**

Sets the GPIO output value (effective only in output mode).

**Syntax**

```c
int drv_gpio_value_set(drv_gpio_inst_t* inst, gpio_pin_value_t val);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | GPIO instance pointer | Input |
| `val` | Level value to set (`GPIO_PV_LOW` or `GPIO_PV_HIGH`) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_gpio_value_get

**Description**

Gets the current level value of a GPIO pin.

**Syntax**

```c
gpio_pin_value_t drv_gpio_value_get(drv_gpio_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | GPIO instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `GPIO_PV_LOW` | Low level |
| `GPIO_PV_HIGH` | High level |

### drv_gpio_mode_set

**Description**

Sets the GPIO operating mode.

**Syntax**

```c
int drv_gpio_mode_set(drv_gpio_inst_t* inst, gpio_drive_mode_t mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | GPIO instance pointer | Input |
| `mode` | Operating mode (`GPIO_DM_OUTPUT` or `GPIO_DM_INPUT`) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_gpio_mode_get

**Description**

Gets the current GPIO operating mode.

**Syntax**

```c
gpio_drive_mode_t drv_gpio_mode_get(drv_gpio_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | GPIO instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `GPIO_DM_OUTPUT` | Output mode |
| `GPIO_DM_INPUT` | Input mode |
| `GPIO_DM_MAX` | Failed to get the value |

### drv_gpio_register_irq

**Description**

Registers a GPIO interrupt handler. Only pins 0-63 are supported.

**Syntax**

```c
int drv_gpio_register_irq(drv_gpio_inst_t* inst, gpio_pin_edge_t mode, int debounce, gpio_irq_callback callback, void* userargs);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | GPIO instance pointer | Input |
| `mode` | Interrupt trigger mode | Input |
| `debounce` | Debounce time (unit: ms, minimum value: 10) | Input |
| `callback` | Interrupt callback function | Input |
| `userargs` | User parameters passed to the callback function | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_gpio_unregister_irq

**Description**

Unregisters a GPIO interrupt.

**Syntax**

```c
int drv_gpio_unregister_irq(drv_gpio_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | GPIO instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_gpio_set_irq

**Description**

Enables or disables a GPIO interrupt.

**Syntax**

```c
int drv_gpio_set_irq(drv_gpio_inst_t* inst, int enable);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | GPIO instance pointer | Input |
| `enable` | `1` enables, `0` disables | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### Helper Functions

#### drv_gpio_get_pin_id

**Description**

Gets the pin number corresponding to a GPIO instance.

**Syntax**

```c
int drv_gpio_get_pin_id(drv_gpio_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |

#### drv_gpio_toggle

**Description**

Toggles the GPIO output level.

**Syntax**

```c
int drv_gpio_toggle(drv_gpio_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |

#### drv_gpio_enable_irq

**Description**

Enables a GPIO interrupt (equivalent to `drv_gpio_set_irq(inst, 1)`).

**Syntax**

```c
int drv_gpio_enable_irq(drv_gpio_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |

#### drv_gpio_disable_irq

**Description**

Disables a GPIO interrupt (equivalent to `drv_gpio_set_irq(inst, 0)`).

**Syntax**

```c
int drv_gpio_disable_irq(drv_gpio_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |

**Notes**

1. Before using a GPIO, the corresponding pin must first be configured as a GPIO function through FPIOA
1. The interrupt function supports only pins 0-63
1. The minimum debounce time is 10ms

## Data Types

### gpio_pin_edge_t

**Description**

Enumeration of GPIO interrupt trigger edge types.

**Members**

| Member Name | Description |
| --- | --- |
| `GPIO_PE_RISING` | Rising-edge trigger |
| `GPIO_PE_FALLING` | Falling-edge trigger |
| `GPIO_PE_BOTH` | Both-edge trigger |
| `GPIO_PE_HIGH` | High-level trigger |
| `GPIO_PE_LOW` | Low-level trigger |

### gpio_drive_mode_t

**Description**

Enumeration of GPIO drive modes.

**Members**

| Member Name | Description |
| --- | --- |
| `GPIO_DM_OUTPUT` | Output mode |
| `GPIO_DM_INPUT` | Input mode |

### gpio_pin_value_t

**Description**

Enumeration of GPIO pin level values.

**Members**

| Member Name | Description |
| --- | --- |
| `GPIO_PV_LOW` | Low level |
| `GPIO_PV_HIGH` | High level |

### drv_gpio_inst_t

**Description**

GPIO instance structure containing pin configuration and status information.

## Usage Example

Please refer to `src/rtsmart/libs/testcases/rtsmart_hal/test_gpio.c`
