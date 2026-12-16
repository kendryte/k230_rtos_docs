# Analog-to-Digital Converter (ADC) API Reference

## Overview

The K230 integrates one ADC converter with a total of 6 channels and a resolution of 12 bits.

## API Reference

### drv_adc_init

**Description**

Initializes the ADC driver.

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
| `-1` | Failed to open the device |

### drv_adc_deinit

**Description**

Deinitializes the ADC driver.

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

Reads the raw ADC value of the specified channel (an integer, 12 bits).

**Syntax**

```c
uint32_t drv_adc_read(int channel);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | ADC channel number, ranging from `[0, DRV_ADC_MAX_CHANNEL - 1]` | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| When valid | Raw ADC reading, ranging from `0~4095` |
| When invalid | Returns `UINT32_MAX` |

### drv_adc_read_uv

**Description**

Reads the voltage value of the specified channel (in μV).

**Syntax**

```c
uint32_t drv_adc_read_uv(int channel, uint32_t ref_uv);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `channel` | ADC channel number | Input |
| `ref_uv` | Reference voltage value in μV (if using the default 1.8V, pass `DRV_ADC_DEFAULT_REF_UV`) | Input |

**Return Value**

- Converted voltage value (μV)

### drv_adc_raw_to_uv

**Description**

Converts a raw ADC reading into a voltage value in microvolts (μV).

**Syntax**

```c
int drv_adc_raw_to_uv(uint32_t raw, uint32_t ref_uv, uint32_t* uv);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `raw` | Raw ADC reading (the 12-bit ADC range is 0-4095) | Input |
| `ref_uv` | Reference voltage (μV); pass `DRV_ADC_DEFAULT_REF_UV` when using the default 1.8V | Input |
| `uv` | Output pointer——receives the converted voltage value in microvolts | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success |
| `<0` | Error |

## Usage Example

Please refer to `src/rtsmart/examples/peripheral/adc/test_adc.c`
