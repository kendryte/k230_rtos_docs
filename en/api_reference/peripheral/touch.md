# Touch Input (Touch) API Reference

## Overview

K230's touch capabilities consist of two components:

- Touch device management: dynamically registers/unregisters touch devices through canmv_misc
- Touch read/write HAL: reads touch points and device information through drv_touch instances

Related header files:

- `src/rtsmart/libs/rtsmart_hal/components/canmv_misc/canmv_misc.h`
- `src/rtsmart/libs/rtsmart_hal/drivers/touch/drv_touch.h`

## API Reference

### Device Management API (canmv_misc)

#### canmv_misc_create_touch_device

**Description**

Registers a touch device according to `cfg`.

**Syntax**

```c
int canmv_misc_create_touch_device(struct drv_touch_config_t* cfg);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `cfg` | Device configuration. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. |

#### canmv_misc_delete_touch_device

**Description**

Unregisters a touch device by index.

**Syntax**

```c
int canmv_misc_delete_touch_device(int index);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `index` | Device index. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. |

### Read/Write HAL API (drv_touch)

#### drv_touch_inst_create

**Description**

Creates a touch instance.

**Syntax**

```c
int drv_touch_inst_create(int id, drv_touch_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `id` | Device number. | Input |
| `inst` | Driver instance handle. | Output |

**Return Value**

Common errors: `-1` invalid parameter, `-2` invalid device ID, `-3` insufficient memory.

#### drv_touch_inst_destroy

**Description**

Destroys the instance and releases resources.

**Syntax**

```c
void drv_touch_inst_destroy(drv_touch_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input/Output |

**Return Value**

None.

#### drv_touch_read

**Description**

Reads touch points.

**Syntax**

```c
int drv_touch_read(drv_touch_inst_t* inst, struct drv_touch_data* touch_data, int max_points);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |
| `touch_data` | Touch point data buffer. | Output |
| `max_points` | Maximum number of touch points to read. | Input |

**Return Value**

`>0` indicates the number of touch points, `0` indicates no events, and `<0` indicates an error (commonly `-1/-2`).

#### drv_touch_get_info

**Description**

Queries device capability information.

**Syntax**

```c
int drv_touch_get_info(drv_touch_inst_t* inst, struct drv_touch_info* info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |
| `info` | Device capability information. | Output |

#### drv_touch_get_config

**Description**

Queries the current device configuration.

**Syntax**

```c
int drv_touch_get_config(drv_touch_inst_t* inst, struct drv_touch_config_t* cfg);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |
| `cfg` | Device configuration. | Output |

#### drv_touch_reset

**Description**

Resets the touch device.

**Syntax**

```c
int drv_touch_reset(drv_touch_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |

#### drv_touch_get_default_rotate

**Description**

Reads the default rotation configuration (`0/90/180/270/swap_xy`).

**Syntax**

```c
int drv_touch_get_default_rotate(drv_touch_inst_t* inst, int* rotate);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |
| `rotate` | Default rotation configuration. | Output |

## Data Types

### struct drv_touch_config_t

**Description**

Hardware configuration passed in when creating a touch device:

**Members**

| Member Name | Description |
| --- | --- |
| `touch_dev_index` | Device index |
| `range_x` / `range_y` | Coordinate range (0 can be left to the system default) |
| `pin_intr` / `intr_value` | Interrupt pin and active level (`-1` can be used when there is no interrupt) |
| `pin_reset` / `reset_value` | Reset pin and active level (`-1` can be used when there is no reset) |
| `i2c_bus_index` / `i2c_bus_speed` | I2C bus number and speed |

### struct drv_touch_data

**Description**

Data for a single touch point:

**Members**

| Member Name | Description |
| --- | --- |
| `event` | Event type (`NONE`/`UP`/`DOWN`/`MOVE`) |
| `track_id` | Touch point tracking ID |
| `x_coordinate` / `y_coordinate` | Touch point coordinates |
| `width` | Touch point width |
| `timestamp` | Timestamp |

### struct drv_touch_info

**Description**

Device capability information:

**Members**

| Member Name | Description |
| --- | --- |
| `type` | Touch type |
| `vendor` | Vendor information |
| `point_num` | Maximum number of touch points |
| `range_x` / `range_y` | Coordinate range |

## Usage Workflow

1. To dynamically create a device, first call `canmv_misc_create_touch_device()`.
1. Call `drv_touch_inst_create()` to open an instance.
1. First call `drv_touch_get_info()` / `drv_touch_get_config()` to confirm the capabilities and coordinate range.
1. Repeatedly call `drv_touch_read()` to read touch events.
1. When exiting, call `drv_touch_inst_destroy()`.
1. If the device was dynamically created, finally call `canmv_misc_delete_touch_device()`.

## Related Documentation

- `src/rtsmart/examples/peripheral/touch/test_touch.c`
