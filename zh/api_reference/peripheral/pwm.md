# 脉宽调制（PWM）API 参考

## 概述

K230 内部集成了 PWM 控制器，提供 2 路 PWM，共 6 个 Channel。其中 Channel 0 ~ 2 属于一路 PWM，Channel 3 ~5 属于另一路 PWM。**注意，同一路 PWM 只能使用相同的频率，但是占空比可以不同**。

## API 参考

### drv_pwm_init

**描述**

初始化 PWM 驱动。

**语法**

```c
int drv_pwm_init(void);
```

**参数**

无。

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_pwm_deinit

**描述**

反初始化 PWM 驱动，关闭设备。

**语法**

```c
int drv_pwm_deinit(void);
```

**参数**

无。

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |

### drv_pwm_set_freq

**描述**

设置指定通道的 PWM 频率。设置频率时会保持当前占空比不变。

**语法**

```c
int drv_pwm_set_freq(int channel, uint32_t freq);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `channel` | PWM 通道号，范围 `[0, 5]` | 输入 |
| `freq` | 频率值（Hz），不能为 0 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_pwm_get_freq

**描述**

获取指定通道的 PWM 频率。

**语法**

```c
int drv_pwm_get_freq(int channel, uint32_t* freq);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `channel` | PWM 通道号，范围 `[0, 5]` | 输入 |
| `freq` | 用于存储频率值的指针（Hz） | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_pwm_set_duty

**描述**

设置指定通道的 PWM 占空比。

**语法**

```c
int drv_pwm_set_duty(int channel, uint32_t duty);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `channel` | PWM 通道号，范围 `[0, 5]` | 输入 |
| `duty` | 占空比（%），范围 `[0, 100]` | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_pwm_get_duty

**描述**

获取指定通道的 PWM 占空比。

**语法**

```c
int drv_pwm_get_duty(int channel, uint32_t* duty);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `channel` | PWM 通道号，范围 `[0, 5]` | 输入 |
| `duty` | 用于存储占空比值的指针（%） | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_pwm_enable

**描述**

使能指定通道的 PWM 输出。

**语法**

```c
int drv_pwm_enable(int channel);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `channel` | PWM 通道号，范围 `[0, 5]` | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### drv_pwm_disable

**描述**

禁用指定通道的 PWM 输出。

**语法**

```c
int drv_pwm_disable(int channel);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `channel` | PWM 通道号，范围 `[0, 5]` | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

## 使用示例

请参考`src/rtsmart/libs/testcases/rtsmart_hal/test_pwm.c`

**注意事项**

1. 使用 PWM 前需要通过 FPIOA 将对应引脚配置为 PWM 功能。
1. 同一路 PWM 只能使用相同的频率，但是占空比可以不同。
