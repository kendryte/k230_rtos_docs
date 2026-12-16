# Timer API Reference

## Overview

The K230 integrates 6 hardware timers (Timer0~Timer5), supporting up-counting mode. Each timer can independently configure its frequency, period, and operating mode. It also provides a software timer function implemented based on POSIX timers, suitable for timing scenarios with low precision requirements.

## API Reference

### Hardware Timer Interfaces

#### drv_hard_timer_inst_create

**Description**

Creates a hardware timer instance.

**Syntax**

```c
int drv_hard_timer_inst_create(int id, drv_hard_timer_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `id` | Timer number, ranging from `[0, 5]` | Input |
| `inst` | Used to store the pointer to the created timer instance | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| Negative value | Failure |

#### drv_hard_timer_inst_destroy

**Description**

Destroys a hardware timer instance and releases its resources.

**Syntax**

```c
void drv_hard_timer_inst_destroy(drv_hard_timer_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Pointer to the timer instance pointer | Input/Output |

**Return Value**

None.

#### drv_hard_timer_get_info

**Description**

Gets information about the timer hardware features.

**Syntax**

```c
int drv_hard_timer_get_info(drv_hard_timer_inst_t* inst, rt_hwtimer_info_t* info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |
| `info` | Pointer to the structure used to store timer information | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_hard_timer_set_mode

**Description**

Sets the timer operating mode. It must be set while the timer is stopped.

**Syntax**

```c
int drv_hard_timer_set_mode(drv_hard_timer_inst_t* inst, rt_hwtimer_mode_t mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |
| `mode` | Operating mode (one-shot or periodic) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_hard_timer_set_freq

**Description**

Sets the timer counting frequency. It must be set while the timer is stopped.

**Syntax**

```c
int drv_hard_timer_set_freq(drv_hard_timer_inst_t* inst, uint32_t freq);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |
| `freq` | Counting frequency (Hz), which must be within the range supported by the hardware | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_hard_timer_set_period

**Description**

Sets the timer period. It must be set while the timer is stopped.

**Syntax**

```c
int drv_hard_timer_set_period(drv_hard_timer_inst_t* inst, uint32_t period_ms);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |
| `period_ms` | Timer period (milliseconds) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure (period out of range) |

#### drv_hard_timer_get_freq

**Description**

Gets the current timer counting frequency.

**Syntax**

```c
int drv_hard_timer_get_freq(drv_hard_timer_inst_t* inst, uint32_t* freq);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |
| `freq` | Pointer used to store the frequency value (Hz) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_hard_timer_start

**Description**

Starts the timer.

**Syntax**

```c
int drv_hard_timer_start(drv_hard_timer_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_hard_timer_stop

**Description**

Stops the timer.

**Syntax**

```c
int drv_hard_timer_stop(drv_hard_timer_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_hard_timer_register_irq

**Description**

Registers a timer interrupt callback function. It must be registered while the timer is stopped.

**Syntax**

```c
int drv_hard_timer_register_irq(drv_hard_timer_inst_t* inst, timer_irq_callback callback, void* userargs);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |
| `callback` | Interrupt callback function | Input |
| `userargs` | User parameters passed to the callback function | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_hard_timer_unregister_irq

**Description**

Unregisters the timer interrupt callback. It must be unregistered while the timer is stopped.

**Syntax**

```c
int drv_hard_timer_unregister_irq(drv_hard_timer_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### Helper Functions

##### drv_hard_timer_get_id

**Description**

Gets the timer number.

**Syntax**

```c
int drv_hard_timer_get_id(drv_hard_timer_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |

##### drv_hard_timer_is_started

**Description**

Queries whether the timer has been started.

**Syntax**

```c
int drv_hard_timer_is_started(drv_hard_timer_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |

### Software Timer Interface

#### drv_soft_timer_create

**Description**

Creates a software timer instance. The system supports only one software timer instance.

**Syntax**

```c
int drv_soft_timer_create(drv_soft_timer_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Used to store the pointer to the created timer instance | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_soft_timer_destroy

**Description**

Destroys a software timer instance.

**Syntax**

```c
void drv_soft_timer_destroy(drv_soft_timer_inst_t** inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Pointer to the timer instance pointer | Input/Output |

**Return Value**

None.

#### drv_soft_timer_set_mode

**Description**

Sets the operating mode of the software timer. This must be set while the timer is stopped.

**Syntax**

```c
int drv_soft_timer_set_mode(drv_soft_timer_inst_t* inst, rt_hwtimer_mode_t mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |
| `mode` | Operating mode (one-shot or periodic) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_soft_timer_set_period

**Description**

Sets the software timer period. This must be set while the timer is stopped.

**Syntax**

```c
int drv_soft_timer_set_period(drv_soft_timer_inst_t* inst, int period_ms);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |
| `period_ms` | Timer period (milliseconds) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_soft_timer_start

**Description**

Starts the software timer.

**Syntax**

```c
int drv_soft_timer_start(drv_soft_timer_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_soft_timer_stop

**Description**

Stops the software timer.

**Syntax**

```c
int drv_soft_timer_stop(drv_soft_timer_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_soft_timer_register_irq

**Description**

Registers a software timer callback function. This must be registered while the timer is stopped.

**Syntax**

```c
int drv_soft_timer_register_irq(drv_soft_timer_inst_t* inst, timer_irq_callback callback, void* userargs);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |
| `callback` | Callback function | Input |
| `userargs` | User parameters passed to the callback function | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_soft_timer_unregister_irq

**Description**

Unregisters the software timer callback. This must be unregistered while the timer is stopped.

**Syntax**

```c
int drv_soft_timer_unregister_irq(drv_soft_timer_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

#### drv_soft_timer_is_started

**Description**

Queries whether the software timer has been started.

**Syntax**

```c
int drv_soft_timer_is_started(drv_soft_timer_inst_t* inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Timer instance pointer | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `1` | Started |
| `0` | Not started |

## Data Types

### rt_hwtimer_info_t

**Description**

Timer hardware feature information.

**Members**

| Member Name | Description |
| --- | --- |
| `maxfreq` | Maximum supported counting frequency |
| `minfreq` | Minimum supported counting frequency |
| `maxcnt` | Maximum counter value |
| `cntmode` | Counting mode (`HWTIMER_CNTMODE_UP`: count up) |

### rt_hwtimer_mode_t

**Description**

Timer operating mode enumeration.

**Members**

| Member Name | Description |
| --- | --- |
| `HWTIMER_MODE_ONESHOT` | One-shot trigger mode |
| `HWTIMER_MODE_PERIOD` | Periodic trigger mode |

### timer_irq_callback

**Description**

Timer interrupt callback function type.

**Syntax**

```c
typedef void (*timer_irq_callback)(void* args);
```

## Usage Example

Please refer to `src/rtsmart/examples/peripheral/timer/test_timer.c`
