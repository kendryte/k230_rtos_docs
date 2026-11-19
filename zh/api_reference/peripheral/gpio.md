# 通用输入输出（GPIO）API 参考

## 概述

k230 共有 2 路 gpio ，每路 gpio 包含 32 个gpio端口，共 64 个 gpio 端口，每个 gpio 端口均支持输入输出功能，支持上升沿中断，下降沿中断，高低电平中断，和双边沿中断。 k230 的每个 gpio 端口的中断相互独立互不影响。

## API 参考

### drv_gpio_inst_create

**描述**

创建 GPIO 实例。创建前需确保对应引脚已通过 FPIOA 配置为 GPIO 功能。

**语法**

```c
int drv_gpio_inst_create(int pin, drv_gpio_inst_t** inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `pin` | GPIO 引脚编号，范围 `[0, 71]` | 输入 |
| `inst` | 用于存储创建的 GPIO 实例指针 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_gpio_inst_destroy

**描述**

销毁 GPIO 实例，释放资源。

**语法**

```c
void drv_gpio_inst_destroy(drv_gpio_inst_t** inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | GPIO 实例指针的指针 | 输入/输出 |

**返回值**

无。

### drv_gpio_value_set

**描述**

设置 GPIO 输出值（仅在输出模式下有效）。

**语法**

```c
int drv_gpio_value_set(drv_gpio_inst_t* inst, gpio_pin_value_t val);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | GPIO 实例指针 | 输入 |
| `val` | 要设置的电平值（`GPIO_PV_LOW` 或 `GPIO_PV_HIGH`） | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_gpio_value_get

**描述**

获取 GPIO 引脚当前电平值。

**语法**

```c
gpio_pin_value_t drv_gpio_value_get(drv_gpio_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | GPIO 实例指针 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `GPIO_PV_LOW` | 低电平 |
| `GPIO_PV_HIGH` | 高电平 |

### drv_gpio_mode_set

**描述**

设置 GPIO 工作模式。

**语法**

```c
int drv_gpio_mode_set(drv_gpio_inst_t* inst, gpio_drive_mode_t mode);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | GPIO 实例指针 | 输入 |
| `mode` | 工作模式（`GPIO_DM_OUTPUT` 或 `GPIO_DM_INPUT`） | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_gpio_mode_get

**描述**

获取 GPIO 当前工作模式。

**语法**

```c
gpio_drive_mode_t drv_gpio_mode_get(drv_gpio_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | GPIO 实例指针 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `GPIO_DM_OUTPUT` | 输出模式 |
| `GPIO_DM_INPUT` | 输入模式 |
| `GPIO_DM_MAX` | 获取失败 |

### drv_gpio_register_irq

**描述**

注册 GPIO 中断处理函数。仅支持引脚 0-63。

**语法**

```c
int drv_gpio_register_irq(drv_gpio_inst_t* inst, gpio_pin_edge_t mode, int debounce, gpio_irq_callback callback, void* userargs);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | GPIO 实例指针 | 输入 |
| `mode` | 中断触发模式 | 输入 |
| `debounce` | 防抖时间（单位：ms，最小值为 10） | 输入 |
| `callback` | 中断回调函数 | 输入 |
| `userargs` | 传递给回调函数的用户参数 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_gpio_unregister_irq

**描述**

注销 GPIO 中断。

**语法**

```c
int drv_gpio_unregister_irq(drv_gpio_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | GPIO 实例指针 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_gpio_set_irq

**描述**

使能或禁用 GPIO 中断。

**语法**

```c
int drv_gpio_set_irq(drv_gpio_inst_t* inst, int enable);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | GPIO 实例指针 | 输入 |
| `enable` | `1` 使能，`0` 禁用 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### 辅助函数

#### drv_gpio_get_pin_id

**描述**

获取 GPIO 实例对应的引脚编号。

**语法**

```c
int drv_gpio_get_pin_id(drv_gpio_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 驱动实例句柄。 | 输入 |

#### drv_gpio_toggle

**描述**

翻转 GPIO 输出电平。

**语法**

```c
int drv_gpio_toggle(drv_gpio_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 驱动实例句柄。 | 输入 |

#### drv_gpio_enable_irq

**描述**

使能 GPIO 中断（等同于 `drv_gpio_set_irq(inst, 1)`）。

**语法**

```c
int drv_gpio_enable_irq(drv_gpio_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 驱动实例句柄。 | 输入 |

#### drv_gpio_disable_irq

**描述**

禁用 GPIO 中断（等同于 `drv_gpio_set_irq(inst, 0)`）。

**语法**

```c
int drv_gpio_disable_irq(drv_gpio_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 驱动实例句柄。 | 输入 |

**注意事项**

1. 使用 GPIO 前必须先通过 FPIOA 将对应引脚配置为 GPIO 功能
1. 中断功能仅支持引脚 0-63
1. 防抖时间最小为 10ms

## 数据类型

### gpio_pin_edge_t

**描述**

GPIO 中断触发边沿类型枚举。

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `GPIO_PE_RISING` | 上升沿触发 |
| `GPIO_PE_FALLING` | 下降沿触发 |
| `GPIO_PE_BOTH` | 双边沿触发 |
| `GPIO_PE_HIGH` | 高电平触发 |
| `GPIO_PE_LOW` | 低电平触发 |

### gpio_drive_mode_t

**描述**

GPIO 驱动模式枚举。

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `GPIO_DM_OUTPUT` | 输出模式 |
| `GPIO_DM_INPUT` | 输入模式 |

### gpio_pin_value_t

**描述**

GPIO 引脚电平值枚举。

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `GPIO_PV_LOW` | 低电平 |
| `GPIO_PV_HIGH` | 高电平 |

### drv_gpio_inst_t

**描述**

GPIO 实例结构体，包含引脚配置和状态信息。

## 使用示例

请参考`src/rtsmart/libs/testcases/rtsmart_hal/test_gpio.c`
