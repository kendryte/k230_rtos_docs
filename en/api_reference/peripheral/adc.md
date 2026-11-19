# Analog-to-Digital Converter (ADC) API Reference

## Overview

The K230 has one integrated 12-bit ADC with six channels.

## API Reference

### drv_adc_init

**Description**

Initializes the ADC drive.

**Syntax**

```c
int drv_adc_init(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Initialization successful |
| `-1` | Failed to open device |

### drv_adc_deinit

**Description**

Reverse initialization ADC driver.

**Syntax**

```c
int drv_adc_deinit(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |

### drv_adc_read

**Description**

Reads the original ADC value of the specified channel (integer, 12bit).

**Syntax**

```c
uint32_t drv_adc_read(int channel);
```

**Parameters**

| Parameter | Description | Input/Output |
| --- | --- | --- |
| `channel` | ADC channel number, range `[0, DRV_ADC_MAX_CHANNEL - 1]` | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| When valid | ADC original reading, range `0~4095` |
| When invalid | returns `UINT32_MAX` |

### drv_adc_read_uv

**Description**

Reads the voltage values of the specified channel (in μV).

**Syntax**

```c
uint32_t drv_adc_read_uv(int channel, uint32_t ref_uv);
```

**Parameters**

| Parameter | Description | Input/Output |
| --- | --- | --- |
| `channel` | ADC Channel Number | Input |
| `ref_uv` | Reference voltage value in μV (if default 1.8V is used, pass `DRV_ADC_DEFAULT_REF_UV`) | Input |

**Return Value**

- Converted voltage value (μV)

## Usage Example

Please refer to `src/rtsmart/libs/testcases/rtsmart_hal/test_adc.c`
