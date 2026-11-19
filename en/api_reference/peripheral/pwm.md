# Pulse Width Modulation（PWM）API Reference

## Overview

The K230 integrates a PWM controller internally, providing 2 PWM channels with a total of 6 Channels. Among them, Channel 0 ~ 2 belong to one PWM, and Channel 3 ~ 5 belong to another PWM. **Note that the same PWM can only use the same frequency, but the duty cycle can be different**.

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

Deinitialize the PWM driver and turn off the device.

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

Sets the PWM frequency for the specified channel. The current duty cycle remains unchanged when setting the frequency.

**Syntax**

```c
int drv_pwm_set_freq(int channel, uint32_t freq);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, range `[0, 5]` | Input |
| `freq` | Frequency value (Hz), not 0 | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_get_freq

**Description**

Gets the PWM frequency for the specified channel.

**Syntax**

```c
int drv_pwm_get_freq(int channel, uint32_t* freq);
```

**Parameters**

| Parameter | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, range `[0, 5]` | Input |
| `freq` | Pointers for storing frequency values (Hz) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_set_duty

**Description**

Sets the PWM selected cycle of the specified channel.

**Syntax**

```c
int drv_pwm_set_duty(int channel, uint32_t duty);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, range `[0, 5]` | Input |
| `duty` | duey cycle (%), range `[0, 100]` | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_pwm_get_duty

**Description**

Fetching PWM selected cycle from the specified channel.

**Syntax**

```c
int drv_pwm_get_duty(int channel, uint32_t* duty);
```

**Parameters**

| Parameter | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, range `[0, 5]` | Input |
| `duty` | The pointer used to store the duey cycle value (%) | Output |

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

| Parameter | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, range `[0, 5]` | Input |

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

| Parameter | Description | Input/Output |
| --- | --- | --- |
| `channel` | PWM channel number, range `[0, 5]` | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

## Usage Example

Please refer to `src/rtsmart/libs/testcases/rtsmart_hal/test_pwm.c`

**Notes**

1. Before using PWM, the corresponding pin needs to be configured as PWM function through FPIOA.
1. The same PWM channel can only use the same frequency, but the duty cycle can be different.
