# Temperature Sensor (TSensor) API Reference

## Overview

The K230 integrates a temperature sensor (Temperature Sensor) for monitoring the internal chip temperature. It supports both single-shot sampling and continuous sampling modes, and allows temperature calibration adjustments through trim values.

## API Reference

### drv_tsensor_read_temperature

**Description**

Reads the current temperature value.

**Syntax**

```c
int drv_tsensor_read_temperature(double *temp);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `temp` | Pointer used to store the temperature value (unit: degrees Celsius) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_tsensor_set_mode

**Description**

Sets the temperature sensor operating mode.

**Syntax**

```c
int drv_tsensor_set_mode(uint8_t mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `mode` | Operating mode - `RT_DEVICE_TS_CTRL_MODE_SINGLE`: single-shot sampling mode - `RT_DEVICE_TS_CTRL_MODE_CONTINUUOS`: continuous sampling mode | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure (invalid mode) |

### drv_tsensor_get_mode

**Description**

Gets the current operating mode.

**Syntax**

```c
int drv_tsensor_get_mode(uint8_t *mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `mode` | Pointer used to store the operating mode | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_tsensor_set_trim

**Description**

Sets the temperature sensor trim value for temperature calibration.

**Syntax**

```c
int drv_tsensor_set_trim(uint8_t trim);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `trim` | Trim value, range: `[0, 15]` | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

### drv_tsensor_get_trim

**Description**

Gets the current trim value.

**Syntax**

```c
int drv_tsensor_get_trim(uint8_t *trim);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `trim` | Pointer used to store the trim value | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `-1` | Failure |

## Data Types

### Macro Definition Description

### Operating Modes

**Members**

| Member Name | Description |
| --- | --- |
| `RT_DEVICE_TS_CTRL_MODE_SINGLE` | Single sampling mode |
| `RT_DEVICE_TS_CTRL_MODE_CONTINUUOS` | Continuous sampling mode |

### Trim Value Range

**Members**

| Member Name | Description |
| --- | --- |
| `RT_DEVICE_TS_CTRL_MAX_TRIM` | Maximum trim value (15) |

## Usage Example

Please refer to `src/rtsmart/examples/peripheral/tsensor/test_tsensor.c`
