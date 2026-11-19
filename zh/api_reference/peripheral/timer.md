# 定时器（Timer）API 参考

## 概述

K230 内部集成了 6 路硬件定时器（Timer0~Timer5），支持向上计数模式。每个定时器可独立配置频率、周期和工作模式。同时提供软件定时器功能，基于 POSIX timer 实现，可用于对精度要求不高的定时场景。

## API 参考

### 硬件定时器接口

#### drv_hard_timer_inst_create

**描述**

创建硬件定时器实例。

**语法**

```c
int drv_hard_timer_inst_create(int id, drv_hard_timer_inst_t** inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `id` | 定时器编号，范围 `[0, 5]` | 输入 |
| `inst` | 用于存储创建的定时器实例指针 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `负值` | 失败 |

#### drv_hard_timer_inst_destroy

**描述**

销毁硬件定时器实例，释放资源。

**语法**

```c
void drv_hard_timer_inst_destroy(drv_hard_timer_inst_t** inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针的指针 | 输入/输出 |

**返回值**

无。

#### drv_hard_timer_get_info

**描述**

获取定时器硬件特性信息。

**语法**

```c
int drv_hard_timer_get_info(drv_hard_timer_inst_t* inst, rt_hwtimer_info_t* info);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |
| `info` | 用于存储定时器信息的结构体指针 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_hard_timer_set_mode

**描述**

设置定时器工作模式。必须在定时器停止状态下设置。

**语法**

```c
int drv_hard_timer_set_mode(drv_hard_timer_inst_t* inst, rt_hwtimer_mode_t mode);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |
| `mode` | 工作模式（单次或周期） | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_hard_timer_set_freq

**描述**

设置定时器计数频率。必须在定时器停止状态下设置。

**语法**

```c
int drv_hard_timer_set_freq(drv_hard_timer_inst_t* inst, uint32_t freq);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |
| `freq` | 计数频率（Hz），需在硬件支持的范围内 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_hard_timer_set_period

**描述**

设置定时器周期。必须在定时器停止状态下设置。

**语法**

```c
int drv_hard_timer_set_period(drv_hard_timer_inst_t* inst, uint32_t period_ms);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |
| `period_ms` | 定时周期（毫秒） | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败（周期超出范围） |

#### drv_hard_timer_get_freq

**描述**

获取定时器当前计数频率。

**语法**

```c
int drv_hard_timer_get_freq(drv_hard_timer_inst_t* inst, uint32_t* freq);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |
| `freq` | 用于存储频率值的指针（Hz） | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_hard_timer_start

**描述**

启动定时器。

**语法**

```c
int drv_hard_timer_start(drv_hard_timer_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_hard_timer_stop

**描述**

停止定时器。

**语法**

```c
int drv_hard_timer_stop(drv_hard_timer_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_hard_timer_register_irq

**描述**

注册定时器中断回调函数。必须在定时器停止状态下注册。

**语法**

```c
int drv_hard_timer_register_irq(drv_hard_timer_inst_t* inst, timer_irq_callback callback, void* userargs);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |
| `callback` | 中断回调函数 | 输入 |
| `userargs` | 传递给回调函数的用户参数 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_hard_timer_unregister_irq

**描述**

注销定时器中断回调。必须在定时器停止状态下注销。

**语法**

```c
int drv_hard_timer_unregister_irq(drv_hard_timer_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### 辅助函数

##### drv_hard_timer_get_id

**描述**

获取定时器编号。

**语法**

```c
int drv_hard_timer_get_id(drv_hard_timer_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 驱动实例句柄。 | 输入 |

##### drv_hard_timer_is_started

**描述**

查询定时器是否已启动。

**语法**

```c
int drv_hard_timer_is_started(drv_hard_timer_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 驱动实例句柄。 | 输入 |

### 软件定时器接口

#### drv_soft_timer_create

**描述**

创建软件定时器实例。系统只支持一个软件定时器实例。

**语法**

```c
int drv_soft_timer_create(drv_soft_timer_inst_t** inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 用于存储创建的定时器实例指针 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_soft_timer_destroy

**描述**

销毁软件定时器实例。

**语法**

```c
void drv_soft_timer_destroy(drv_soft_timer_inst_t** inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针的指针 | 输入/输出 |

**返回值**

无。

#### drv_soft_timer_set_mode

**描述**

设置软件定时器工作模式。必须在定时器停止状态下设置。

**语法**

```c
int drv_soft_timer_set_mode(drv_soft_timer_inst_t* inst, rt_hwtimer_mode_t mode);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |
| `mode` | 工作模式（单次或周期） | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_soft_timer_set_period

**描述**

设置软件定时器周期。必须在定时器停止状态下设置。

**语法**

```c
int drv_soft_timer_set_period(drv_soft_timer_inst_t* inst, int period_ms);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |
| `period_ms` | 定时周期（毫秒） | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_soft_timer_start

**描述**

启动软件定时器。

**语法**

```c
int drv_soft_timer_start(drv_soft_timer_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_soft_timer_stop

**描述**

停止软件定时器。

**语法**

```c
int drv_soft_timer_stop(drv_soft_timer_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_soft_timer_register_irq

**描述**

注册软件定时器回调函数。必须在定时器停止状态下注册。

**语法**

```c
int drv_soft_timer_register_irq(drv_soft_timer_inst_t* inst, timer_irq_callback callback, void* userargs);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |
| `callback` | 回调函数 | 输入 |
| `userargs` | 传递给回调函数的用户参数 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_soft_timer_unregister_irq

**描述**

注销软件定时器回调。必须在定时器停止状态下注销。

**语法**

```c
int drv_soft_timer_unregister_irq(drv_soft_timer_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

#### drv_soft_timer_is_started

**描述**

查询软件定时器是否已启动。

**语法**

```c
int drv_soft_timer_is_started(drv_soft_timer_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 定时器实例指针 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `1` | 已启动 |
| `0` | 未启动 |

## 数据类型

### rt_hwtimer_info_t

**描述**

定时器硬件特性信息。

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `maxfreq` | 支持的最大计数频率 |
| `minfreq` | 支持的最小计数频率 |
| `maxcnt` | 计数器最大值 |
| `cntmode` | 计数模式（HWTIMER_CNTMODE_UP：向上计数） |

### rt_hwtimer_mode_t

**描述**

定时器工作模式枚举。

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `HWTIMER_MODE_ONESHOT` | 单次触发模式 |
| `HWTIMER_MODE_PERIOD` | 周期触发模式 |

### timer_irq_callback

**描述**

定时器中断回调函数类型。

**语法**

```c
typedef void (*timer_irq_callback)(void* args);
```

## 使用示例

请参考`src/rtsmart/libs/testcases/rtsmart_hal/test_timer.c`
