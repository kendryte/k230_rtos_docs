# SBUS 通信 API 参考

## 概述

K230 支持通过 UART 接口实现 SBUS（Serial Bus）协议。SBUS 是一种常用于遥控器接收机的串行通信协议，使用 100kbps 波特率，8 位数据位，2 位停止位，偶校验。支持 16 个通道（每通道 11 位精度），以及帧丢失和故障安全标志位。

```{warning}
连接 SBUS 设备前必须核对 K230 UART I/O 域与外部设备的信号电平，禁止输入 5 V 信号。完整要求见 [串口电平与转接模块安全](../../app_develop_guide/peripheral/uart.md)。
```

## API 参考

### sbus_create

**描述**

创建 SBUS 设备实例，配置 UART 参数。

**语法**

```c
sbus_dev_t sbus_create(int uart_id);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `uart` | UART 设备id，支持 1 ~ 4，代表uart1 ~ uart4 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| 成功 | 返回 SBUS 设备句柄 |
| 失败 | 返回 `NULL` |

### sbus_destroy

**描述**

销毁 SBUS 设备实例，释放资源。

**语法**

```c
void sbus_destroy(sbus_dev_t dev);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `dev` | SBUS 设备句柄 | 输入 |

**返回值**

无。

### sbus_set_channel

**描述**

设置指定通道的值。

**语法**

```c
int sbus_set_channel(sbus_dev_t dev, uint8_t channel_index, uint16_t value);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `dev` | SBUS 设备句柄 | 输入 |
| `channel_index` | 通道索引，范围 `[0, 15]` | 输入 |
| `value` | 通道值，11 位精度，典型范围 `[172, 1811]`，中位值 1024 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### sbus_set_all_channels

**描述**

设置所有 16 个通道的值。

**语法**

```c
int sbus_set_all_channels(sbus_dev_t dev, uint16_t *channels);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `dev` | SBUS 设备句柄 | 输入 |
| `channels` | 包含 16 个通道值的数组 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### sbus_set_flags

**描述**

设置 SBUS 标志位。

**语法**

```c
void sbus_set_flags(sbus_dev_t dev, const sbus_flag_t *flags);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `dev` | SBUS 设备句柄 | 输入 |
| `flags` | 标志位结构体指针 | 输入 |

**返回值**

无。

### sbus_get_flags

**描述**

获取当前 SBUS 标志位。

**语法**

```c
void sbus_get_flags(sbus_dev_t dev, sbus_flag_t *flags_out);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `dev` | SBUS 设备句柄 | 输入 |
| `flags_out` | 用于存储标志位的结构体指针 | 输出 |

**返回值**

无。

### sbus_send_frame

**描述**

发送 SBUS 数据帧。将当前设置的通道值和标志位编码成 25 字节的 SBUS 帧并通过 UART 发送。

**语法**

```c
int sbus_send_frame(sbus_dev_t dev);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `dev` | SBUS 设备句柄 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 失败 |

### sbus_set_debug

**描述**

设置调试模式。调试模式下发送帧时会打印解码后的通道值和标志位。

**语法**

```c
void sbus_set_debug(sbus_dev_t dev, bool val);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `dev` | SBUS 设备句柄 | 输入 |
| `val` | `true` 开启调试，`false` 关闭调试 | 输入 |

**返回值**

无。

## 数据类型

### sbus_flag_t

**描述**

SBUS 标志位结构体。

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `ch17` | 数字通道 17 状态 |
| `ch18` | 数字通道 18 状态 |
| `frame_lost` | 帧丢失标志 |
| `failsafe` | 故障安全标志 |

### sbus_dev_t

**描述**

SBUS 设备句柄类型。

## 使用示例

请参考`src/rtsmart/libs/testcases/rtsmart_hal/test_sbus.c`

**注意事项**

1. 使用前需要通过 FPIOA 配置相应的 UART TX 引脚
