# 模数转换（ADC）API 参考

## 概述

K230内部集成了一路ADC转换器，共6个通道，分辨率12bit。

## API 参考

### drv_adc_init

**描述**

初始化 ADC 驱动。

**语法**

```c
int drv_adc_init(void);
```

**参数**

无。

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 初始化成功 |
| `-1` | 打开设备失败 |

### drv_adc_deinit

**描述**

反初始化 ADC 驱动。

**语法**

```c
int drv_adc_deinit(void);
```

**参数**

无。

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |

### drv_adc_read

**描述**

读取指定通道的 ADC 原始值（整数，12bit）。

**语法**

```c
uint32_t drv_adc_read(int channel);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `channel` | ADC 通道编号，范围 `[0, DRV_ADC_MAX_CHANNEL - 1]` | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| 有效时 | ADC 原始读数，范围 `0~4095` |
| 无效时 | 返回 `UINT32_MAX` |

### drv_adc_read_uv

**描述**

读取指定通道的电压值（单位：μV）。

**语法**

```c
uint32_t drv_adc_read_uv(int channel, uint32_t ref_uv);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `channel` | ADC 通道编号 | 输入 |
| `ref_uv` | 参考电压值，单位为 μV（如使用默认 1.8V，则传 `DRV_ADC_DEFAULT_REF_UV`） | 输入 |

**返回值**

- 转换后的电压值（μV）

### drv_adc_raw_to_uv

**描述**

将 ADC 原始读数转换为微伏（μV）电压值。

**语法**

```c
int drv_adc_raw_to_uv(uint32_t raw, uint32_t ref_uv, uint32_t* uv);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `raw` | ADC 原始读数（12 位 ADC 范围为 0-4095） | 输入 |
| `ref_uv` | 参考电压（μV），使用默认 1.8V 时传 `DRV_ADC_DEFAULT_REF_UV` | 输入 |
| `uv` | 输出指针——接收转换后的微伏电压值 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `<0` | 错误 |

## 使用示例

请参考`src/rtsmart/examples/peripheral/adc/test_adc.c`
