# 引脚复用（FPIOA）API 参考

## 概述

K230 内部集成了 FPIOA（Field Programmable IO Array）控制器，用于管理芯片引脚的功能复用。该控制器支持最多 64 个引脚，每个引脚可配置多种不同的功能，包括但不限于 GPIO、UART、SPI、I2C、PWM 等外设功能。

## API 参考

### drv_fpioa_get_pin_cfg

**描述**

获取指定引脚的配置寄存器值。

**语法**

```c
int drv_fpioa_get_pin_cfg(int pin, uint32_t* value);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号，范围 `[0, 63]` | 输入 |
| `value` | 用于存储配置值的指针 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_fpioa_set_pin_cfg

**描述**

设置指定引脚的配置寄存器值。

**语法**

```c
int drv_fpioa_set_pin_cfg(int pin, uint32_t value);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号，范围 `[0, 63]` | 输入 |
| `value` | 要设置的配置值 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_fpioa_get_pin_func

**描述**

获取指定引脚当前配置的功能。

**语法**

```c
int drv_fpioa_get_pin_func(int pin, fpioa_func_t* func);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号，范围 `[0, 63]` | 输入 |
| `func` | 用于存储功能类型的指针 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_fpioa_set_pin_func

**描述**

设置指定引脚的功能。如果该功能已经分配给其他引脚，会先取消其他引脚的配置。

**语法**

```c
int drv_fpioa_set_pin_func(int pin, fpioa_func_t func);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号，范围 `[0, 63]` | 输入 |
| `func` | 要设置的功能类型 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败（引脚不支持该功能） |

### drv_fpioa_func_available_pins

**描述**

获取指定功能可以分配到的所有引脚。

**语法**

```c
int drv_fpioa_func_available_pins(fpioa_func_t func, int pins[FPIOA_PIN_FUNC_ALT_NUM]);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `func` | 功能类型 | 输入 |
| `pins` | 用于存储引脚编号的数组，最多4个 | 输出 |

**返回值**

- 可用引脚的数量

### drv_fpioa_pin_supported_funcs

**描述**

获取指定引脚支持的所有功能。

**语法**

```c
int drv_fpioa_pin_supported_funcs(int pin, fpioa_func_t funcs[FPIOA_PIN_MAX_FUNCS]);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号，范围 `[0, 63]` | 输入 |
| `funcs` | 用于存储功能类型的数组，最多5个 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_fpioa_get_func_name

**描述**

获取指定功能的名称字符串。

**语法**

```c
int drv_fpioa_get_func_name(fpioa_func_t func, char* buf, size_t buf_size);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `func` | 功能类型 | 输入 |
| `buf` | 用于存储名称的缓冲区 | 输出 |
| `buf_size` | 缓冲区大小 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_fpioa_get_pin_func_name

**描述**

获取指定引脚当前功能的名称。

**语法**

```c
int drv_fpioa_get_pin_func_name(int pin, char* buf, size_t buf_size);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号 | 输入 |
| `buf` | 用于存储名称的缓冲区 | 输出 |
| `buf_size` | 缓冲区大小 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_fpioa_get_pin_alt_func_names

**描述**

获取指定引脚所有可选功能的名称，以 "/" 分隔。

**语法**

```c
int drv_fpioa_get_pin_alt_func_names(int pin, char* buf, size_t buf_size);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号 | 输入 |
| `buf` | 用于存储名称的缓冲区 | 输出 |
| `buf_size` | 缓冲区大小 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_fpioa_get_func_assigned_pin

**描述**

获取指定功能当前分配到的引脚编号。

**语法**

```c
int drv_fpioa_get_func_assigned_pin(fpioa_func_t func);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `func` | 功能类型 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `>=0` | 分配该功能的引脚编号 |
| `-1` | 该功能未分配或无效 |

### 引脚参数配置函数

以下函数用于配置引脚的电气特性参数。设置函数的 `value` 通常为 `0` 或 `1`，驱动电流参数 `ds` 的范围为 `0`～`15`。

#### drv_fpioa_set_pin_st

**描述**

设置引脚的施密特触发器使能。

**语法**

```c
int drv_fpioa_set_pin_st(int pin, int value);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号。 | 输入 |
| `value` | 要设置的值。 | 输入 |

#### drv_fpioa_get_pin_st

**描述**

获取引脚的施密特触发器使能状态。

**语法**

```c
int drv_fpioa_get_pin_st(int pin);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号。 | 输入 |

#### drv_fpioa_set_pin_ds

**描述**

设置引脚的驱动电流强度（0-15）。

**语法**

```c
int drv_fpioa_set_pin_ds(int pin, int value);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号。 | 输入 |
| `value` | 要设置的值。 | 输入 |

#### drv_fpioa_get_pin_ds

**描述**

获取引脚的驱动电流强度。

**语法**

```c
int drv_fpioa_get_pin_ds(int pin);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号。 | 输入 |

#### drv_fpioa_set_pin_pd

**描述**

设置引脚的下拉电阻使能。

**语法**

```c
int drv_fpioa_set_pin_pd(int pin, int value);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号。 | 输入 |
| `value` | 要设置的值。 | 输入 |

#### drv_fpioa_get_pin_pd

**描述**

获取引脚的下拉电阻使能状态。

**语法**

```c
int drv_fpioa_get_pin_pd(int pin);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号。 | 输入 |

#### drv_fpioa_set_pin_pu

**描述**

设置引脚的上拉电阻使能。

**语法**

```c
int drv_fpioa_set_pin_pu(int pin, int value);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号。 | 输入 |
| `value` | 要设置的值。 | 输入 |

#### drv_fpioa_get_pin_pu

**描述**

获取引脚的上拉电阻使能状态。

**语法**

```c
int drv_fpioa_get_pin_pu(int pin);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号。 | 输入 |

#### drv_fpioa_set_pin_oe

**描述**

设置引脚的输出使能。

**语法**

```c
int drv_fpioa_set_pin_oe(int pin, int value);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号。 | 输入 |
| `value` | 要设置的值。 | 输入 |

#### drv_fpioa_get_pin_oe

**描述**

获取引脚的输出使能状态。

**语法**

```c
int drv_fpioa_get_pin_oe(int pin);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号。 | 输入 |

#### drv_fpioa_set_pin_ie

**描述**

设置引脚的输入使能。

**语法**

```c
int drv_fpioa_set_pin_ie(int pin, int value);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号。 | 输入 |
| `value` | 要设置的值。 | 输入 |

#### drv_fpioa_get_pin_ie

**描述**

获取引脚的输入使能状态。

**语法**

```c
int drv_fpioa_get_pin_ie(int pin);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | 引脚编号，范围 `[0, 63]` | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `>=0` | 成功（get 函数返回当前值） |
| `-1` | 失败 |

## 数据类型

### fpioa_func_t

**描述**

定义所有可用的引脚功能，包括 GPIO0~GPIO63 以及各种外设功能（UART、SPI、I2C、PWM等）。

### fpioa_iomux_cfg_t

**描述**

引脚配置结构体，包含以下配置位：

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `st` | 输入施密特触发器控制使能 |
| `ds` | 驱动电流控制（4位） |
| `pd` | 下拉使能 |
| `pu` | 上拉使能 |
| `oe` | 输出使能 |
| `ie` | 输入使能 |
| `msc` | 电压选择 |
| `io_sel` | 复用功能选择（3位） |
| `di` | 当前PAD输入数据 |

## 使用示例

请参考`src/rtsmart/libs/testcases/rtsmart_hal/test_fpioa.c`
