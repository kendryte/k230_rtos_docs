# USB Input Device (HID) API Reference

## Overview

The USB HID input interface in the RTOS SDK is provided by `drv_input`, offering a unified abstraction for keyboard, mouse, and USB touch input devices.

Header file location:

```c
#include "drv_input.h"
```

Corresponding source code:

- `src/rtsmart/libs/rtsmart_hal/drivers/input/drv_input.h`
- `src/rtsmart/libs/rtsmart_hal/drivers/input/drv_input.c`

## API Reference

### Basic Instance API

#### drv_input_inst_create

**Description**

Opens an input device by event number, such as `event0`.

**Syntax**

```c
int drv_input_inst_create(int id, drv_input_inst_t **inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `id` | Device number. | Input |
| `inst` | Driver instance handle. | Output |

#### drv_input_inst_create_path

**Description**

Opens an input device by path, such as `/dev/hidk0`.

**Syntax**

```c
int drv_input_inst_create_path(const char *path, drv_input_inst_t **inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `path` | Device path. | Input |
| `inst` | Driver instance handle. | Output |

#### drv_input_inst_destroy

**Description**

Closes and destroys the instance.

**Syntax**

```c
void drv_input_inst_destroy(drv_input_inst_t **inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input/Output |

**Return Value**

None.

### Read/Write API

#### drv_input_poll

**Description**

Waits for an input event.

**Syntax**

```c
int drv_input_poll(drv_input_inst_t *inst, int timeout_ms);
```

**Return Value**

| Return Value | Description |
| --- | --- |
| `> 0` | An event is available |
| `0` | Timed out |
| `< 0` | Error code |

#### drv_input_read_event

**Description**

Reads a single raw `input_event`.

**Syntax**

```c
int drv_input_read_event(drv_input_inst_t *inst, struct input_event *event);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |
| `event` | Raw input event. | Output |

#### drv_input_read_frame

**Description**

Reads a frame of raw input events until a synchronization event is encountered or no more data is available.

**Syntax**

```c
int drv_input_read_frame(drv_input_inst_t *inst, struct drv_input_frame *frame);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |
| `frame` | Input frame read. | Output |

#### drv_input_read_keyboard_frame

**Description**

Reads a keyboard frame.

**Syntax**

```c
int drv_input_read_keyboard_frame(drv_input_inst_t *inst, struct drv_keyboard_frame *frame);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |
| `frame` | Input frame read. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `> 0` | Number of key-value pairs in the frame |
| `0` | No complete keyboard event currently available |
| `< 0` | Error code |

#### drv_input_read_pointer_frame

**Description**

Reads a pointer frame for use with mice and USB touch input.

**Syntax**

```c
int drv_input_read_pointer_frame(drv_input_inst_t *inst, struct drv_pointer_frame *frame);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |
| `frame` | Input frame read. | Output |

### Information and Discovery API

#### drv_input_get_info

**Description**

Queries device capability information.

**Syntax**

```c
int drv_input_get_info(drv_input_inst_t *inst, struct drv_input_info *info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |
| `info` | Device capability information. | Output |

#### drv_input_find_first_by_type

**Description**

Finds the first input device of the specified type and returns its path and capability information.

Applicable to the following scenarios:

- Automatically discovering a USB keyboard at startup
- Rebinding a device of the same type after hot-plugging

**Syntax**

```c
int drv_input_find_first_by_type(uint32_t kind,
                                 char *path,
                                 size_t path_size,
                                 struct drv_input_info *info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `kind` | Input device type. | Input |
| `path` | Device path. | Output |
| `path_size` | Path buffer capacity in bytes. | Input |
| `info` | Device capability information. | Output |

### Hot-Plug-Related APIs

#### drv_input_is_disconnect_error

**Description**

Determines whether an error code indicates that the device has been disconnected.

The following errors are currently recognized:

- `-ENODEV`
- `-EIO`
- `-ENXIO`

**Syntax**

```c
bool drv_input_is_disconnect_error(int ret);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `ret` | The error code to be checked. | Input |

#### drv_input_reconnect_path

**Description**

Reopens the device using a fixed path.

**Syntax**

```c
int drv_input_reconnect_path(drv_input_inst_t **inst,
                             const char *path,
                             struct drv_input_info *info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input/Output |
| `path` | Device path. | Input |
| `info` | Device capability information. | Output |

#### drv_input_reconnect_by_type

**Description`

Rediscovers and reconnects to the device by device type.

This is the most commonly used interface in USB HID hot-plug scenarios.

**Syntax**

```c
int drv_input_reconnect_by_type(drv_input_inst_t **inst,
                                uint32_t kind,
                                char *path,
                                size_t path_size,
                                struct drv_input_info *info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input/Output |
| `kind` | Input device type. | Input |
| `path` | Device path. | Output |
| `path_size` | Path buffer capacity in bytes. | Input |
| `info` | Device capability information. | Output |

### Event Auxiliary Judgment API

#### drv_input_is_key_event

**Description**

Determines whether a raw event is a key event.

**Syntax**

```c
bool drv_input_is_key_event(const struct input_event *event);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `event` | Raw input event. | Input |

#### drv_input_is_rel_event

**Description**

Determines whether a raw event is a relative coordinate event.

**Syntax**

```c
bool drv_input_is_rel_event(const struct input_event *event);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `event` | Raw input event. | Input |

#### drv_input_is_abs_event

**Description**

Determines whether a raw event is an absolute coordinate event.

**Syntax**

```c
bool drv_input_is_abs_event(const struct input_event *event);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `event` | Raw input event. | Input |

#### drv_input_is_sync_event

**Description**

Used to determine the raw `input_event` type.

**Syntax**

```c
bool drv_input_is_sync_event(const struct input_event *event);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `event` | Raw input event. | Input |

## Data Types

### Device Type

**Syntax**

```c
enum drv_input_device_type {
    DRV_INPUT_DEV_UNKNOWN = 0,
    DRV_INPUT_DEV_KEYBOARD,
    DRV_INPUT_DEV_MOUSE,
    DRV_INPUT_DEV_TOUCH,
};
```

### struct drv_input_info

**Description**

Device capability information:

**Members**

| Member Name | Description |
| --- | --- |
| `kind` | Device type |
| `ev_bits` | Bitmap of supported events |
| `key_bits` | Bitmap of supported keys |
| `rel_bits` | Bitmap of supported relative coordinates |
| `abs_bits` | Bitmap of supported absolute coordinates |
| `name` | Device name |

### drv_input_inst_t

**Description**

Input device instance handle, containing:

- `id`: Device number
- `fd`: Device file descriptor
- `button_state`: Current button status bits
- `path`: Device path

The application layer should only use it as a handle; direct modification of its members is not recommended.

### struct drv_keyboard_frame

**Description**

Keyboard frame:

**Members**

| Member Name | Description |
| --- | --- |
| `keycodes[]` | Keycode array |
| `values[]` | Key value array, corresponding to `KEY_PRESSED` / `KEY_RELEASED` / `KEY_REPEAT` |
| `count` | Number of events in this frame |
| `complete` | Whether the synchronization end event was read |

### struct drv_pointer_frame

**Description**

Pointer frame, applicable to mice and USB touch devices:

- `complete`
- `has_rel`
- `has_abs`
- `touch_seen`
- `touch_down`
- `rel_x` / `rel_y`
- `wheel` / `hwheel`
- `abs_x` / `abs_y`
- `pressure`
- `buttons`
- `pressed_mask`
- `released_mask`

## Usage Workflow

### Keyboard

1. Use `drv_input_inst_create_path()` or `drv_input_reconnect_by_type()` to open the device
1. Call `drv_input_poll()` to wait for data
1. Call `drv_input_read_keyboard_frame()` to read a frame
1. If an error is returned, use `drv_input_is_disconnect_error()` to determine whether reconnection is needed
1. Call `drv_input_inst_destroy()` on exit

### Mouse / USB Touch

1. Open the input instance
1. Call `drv_input_poll()` to wait for data
1. Call `drv_input_read_pointer_frame()` to read the pointer frame
1. Handle input using fields such as `has_rel` / `has_abs` / `buttons` / `touch_down`
1. Perform reconnection when disconnected

## Usage Example

```c
drv_input_inst_t *inst = NULL;
struct drv_input_info info;

if (drv_input_reconnect_by_type(&inst,
                                DRV_INPUT_DEV_KEYBOARD,
                                NULL,
                                0,
                                &info) == 0) {
    printf("keyboard ready: %s\n", info.name);
}
```

```c
struct drv_keyboard_frame frame;
int ret = drv_input_read_keyboard_frame(inst, &frame);
if (ret > 0) {
    for (size_t i = 0; i < frame.count; i++) {
        printf("key=%u value=%d\n", frame.keycodes[i], frame.values[i]);
    }
}
```

## Notes

1. Do not treat Linux input keycodes as sequential character numbers, especially for letter keys.
1. For hot-swappable devices, it is recommended to always use `drv_input_is_disconnect_error()` together with `drv_input_reconnect_by_type()`.
1. The reading interfaces for keyboard and pointer devices are different. Do not mix `drv_input_read_keyboard_frame()` and `drv_input_read_pointer_frame()`.

## Related Documentation

- [USB HID Examples and Testing Notes](../../app_develop_guide/peripheral/usb_hid.md)
