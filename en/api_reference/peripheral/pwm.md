# Pulse Width Modulation (PWM) API Reference

## Overview

The K230 integrates a PWM controller, providing 2 PWM instances and 6 Channels in total. Channel 0 ~ 2 belong to one PWM instance, while Channel 3 ~ 5 belong to the other PWM instance. **Note that each PWM instance can only use the same frequency, but the duty cycles may differ**.

## API Reference

### drv_pwm_init

**Description**

Initializes the PWM driver.

**Syntax**

```c
int drv_pwm_init(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_deinit

**Description**

Deinitializes the PWM driver and closes the device.

**Syntax**

```c
int drv_pwm_deinit(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |

### drv_pwm_set_freq

**Description**

Sets the PWM frequency of the specified channel. The current duty cycle is kept unchanged when the frequency is set.

**Syntax**

```c
int drv_pwm_set_freq(int channel, uint32_t freq);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, in the range `[0, 5]` | Input |
| `freq` | Frequency value (Hz), which cannot be 0 | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_get_freq

**Description**

Gets the PWM frequency of the specified channel.

**Syntax**

```c
int drv_pwm_get_freq(int channel, uint32_t* freq);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, in the range `[0, 5]` | Input |
| `freq` | Pointer used to store the frequency value (Hz) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_set_duty

**Description**

Sets the PWM duty cycle of the specified channel.

**Syntax**

```c
int drv_pwm_set_duty(int channel, uint32_t duty);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, in the range `[0, 5]` | Input |
| `duty` | Duty cycle (%), in the range `[0, 100]` | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_get_duty

**Description**

Gets the PWM duty cycle of the specified channel.

**Syntax**

```c
int drv_pwm_get_duty(int channel, uint32_t* duty);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, in the range `[0, 5]` | Input |
| `duty` | Pointer used to store the duty cycle value (%) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_set_duty_u16

**Description**

Sets the duty cycle of the specified PWM channel using a 16-bit value (0-65535).

**Syntax**

```c
int drv_pwm_set_duty_u16(int channel, uint16_t duty_u16);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, in the range `[0, 5]` | Input |
| `duty_u16` | Duty cycle value, in the range `[0, 65535]` | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_get_duty_u16

**Description**

Gets the duty cycle of the specified PWM channel as a 16-bit value.

**Syntax**

```c
int drv_pwm_get_duty_u16(int channel, uint16_t* duty_u16);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, in the range `[0, 5]` | Input |
| `duty_u16` | Pointer used to store the duty cycle value | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_set_duty_ns

**Description**

Sets the duty cycle of the specified PWM channel in nanoseconds.

**Syntax**

```c
int drv_pwm_set_duty_ns(int channel, uint32_t pulse_ns);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, in the range `[0, 5]` | Input |
| `pulse_ns` | High level duration (nanoseconds), which must not exceed the current period | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_get_duty_ns

**Description**

Gets the duty cycle of the specified PWM channel in nanoseconds.

**Syntax**

```c
int drv_pwm_get_duty_ns(int channel, uint32_t* pulse_ns);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, in the range `[0, 5]` | Input |
| `pulse_ns` | Pointer used to store the duty cycle in nanoseconds | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_enable

**Description**

Enables the PWM output of the specified channel.

**Syntax**

```c
int drv_pwm_enable(int channel);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, in the range `[0, 5]` | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_disable

**Description**

Disables the PWM output of the specified channel.

**Syntax**

```c
int drv_pwm_disable(int channel);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, in the range `[0, 5]` | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

## Usage Example

Please refer to `src/rtsmart/examples/peripheral/pwm/test_pwm.c`

**Notes**

1. Before using PWM, the corresponding pin must be configured as a PWM function through FPIOA.
1. The same PWM channel can only use the same frequency, but the duty cycle may differ.
