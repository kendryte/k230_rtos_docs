# 温度传感器（TSensor）API 参考

## 概述

K230 内部集成了温度传感器（Temperature Sensor），用于监测芯片内部温度。支持单次采样和连续采样两种工作模式，可通过 trim 值进行温度校准调整。

## API 参考

### drv_tsensor_read_temperature

**描述**

读取当前温度值。

**语法**

```c
int drv_tsensor_read_temperature(double *temp);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `temp` | 用于存储温度值的指针（单位：摄氏度） | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_tsensor_set_mode

**描述**

设置温度传感器工作模式。

**语法**

```c
int drv_tsensor_set_mode(uint8_t mode);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `mode` | 工作模式 - `RT_DEVICE_TS_CTRL_MODE_SINGLE`：单次采样模式 - `RT_DEVICE_TS_CTRL_MODE_CONTINUUOS`：连续采样模式 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败（模式无效） |

### drv_tsensor_get_mode

**描述**

获取当前工作模式。

**语法**

```c
int drv_tsensor_get_mode(uint8_t *mode);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `mode` | 用于存储工作模式的指针 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_tsensor_set_trim

**描述**

设置温度传感器 trim 值，用于温度校准。

**语法**

```c
int drv_tsensor_set_trim(uint8_t trim);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `trim` | trim 值，范围 `[0, 15]` | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_tsensor_get_trim

**描述**

获取当前 trim 值。

**语法**

```c
int drv_tsensor_get_trim(uint8_t *trim);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `trim` | 用于存储 trim 值的指针 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

## 数据类型

### 宏定义说明

### 工作模式

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `RT_DEVICE_TS_CTRL_MODE_SINGLE` | 单次采样模式 |
| `RT_DEVICE_TS_CTRL_MODE_CONTINUUOS` | 连续采样模式 |

### Trim 值范围

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `RT_DEVICE_TS_CTRL_MAX_TRIM` | 最大 trim 值（15） |

## 使用示例

请参考`src/rtsmart/examples/peripheral/tsensor/test_tsensor.c`
