# 串口通信（UART）API 参考

## 概述

K230 内部集成了五个 UART（通用异步收发传输器）硬件模块，其中rtsmart系统占用一个串口（默认占用串口 0），其他串口可以供用户使用。

```{warning}
物理连接 UART 引脚前，必须确认开发板对应 I/O 域使用 **1.8 V** 还是 **3.3 V**，确保外部设备电平匹配，禁止接入 5 V UART 信号。不要使用文档所示的劣质 CH340G 模块。接线要求、禁用模块图片及电压检查方法见 [串口电平与转接模块安全](../../app_develop_guide/peripheral/uart.md)。
```

## API 参考

### drv_uart_inst_create

**描述**

创建 UART 驱动实例。

**语法**

```c
int drv_uart_inst_create(int id, drv_uart_inst_t** inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `id` | UART 接口 ID，范围 `[0, KD_HARD_UART_MAX_NUM-1]` | 输入 |
| `inst` | 双重指针，用于存储创建的实例 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 创建成功 |
| `-1` | 参数无效 |
| `-2` | UART ID 无效 |
| `-3` | 内存分配失败 |

### drv_uart_inst_destroy

**描述**

销毁 UART 驱动实例。

**语法**

```c
void drv_uart_inst_destroy(drv_uart_inst_t** inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | 双重指针，指向要销毁的实例 | 输入/输出 |

**返回值**

无。

### drv_uart_read

**描述**

从 UART 读取数据。

**语法**

```c
ssize_t drv_uart_read(drv_uart_inst_t* inst, uint8_t* buffer, size_t size);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | UART 实例 | 输入 |
| `buffer` | 存储读取数据的缓冲区 | 输出 |
| `size` | 要读取的字节数 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| 成功时 | 实际读取的字节数 |
| 负值 | 错误码 |

### drv_uart_write

**描述**

向 UART 写入数据。

**语法**

```c
ssize_t drv_uart_write(drv_uart_inst_t* inst, const uint8_t* buffer, size_t size);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | UART 实例 | 输入 |
| `buffer` | 要写入的数据 | 输入 |
| `size` | 要写入的字节数 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| 成功时 | 实际写入的字节数 |
| 负值 | 错误码 |

### drv_uart_poll

**描述**

轮询 UART 读取可用性。

**语法**

```c
int drv_uart_poll(drv_uart_inst_t* inst, int timeout_ms);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | UART 实例 | 输入 |
| `timeout_ms` | 超时时间（毫秒），`-1` 表示无限等待，`0` 表示非阻塞 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `>0` | 有数据可读 |
| `0` | 超时 |
| `-1` | 参数无效 |
| `-errno` | 轮询错误（负的 errno 值） |
| `-EIO` | 设备错误 |

### drv_uart_recv_available

**描述**

检查可读取的字节数。

**语法**

```c
ssize_t drv_uart_recv_available(drv_uart_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | UART 实例 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| 成功时 | 可读取的字节数 |
| 负值 | 错误码 |

### drv_uart_is_dtr_asserted

**描述**

对于有效的硬件 UART 实例，此函数固定返回 `1`，不读取 DTR 引脚。对于其他有效实例，通过驱动查询 DTR（数据终端就绪）状态。

**语法**

```c
int drv_uart_is_dtr_asserted(drv_uart_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | UART 实例 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `1` | DTR 有效。有效的硬件 UART 实例固定返回 `1`。 |
| `0` | DTR 无效 |
| `-1` | 实例无效：`inst == NULL` 或 `inst->fd == -1` |
| `-2` | IOCTL 错误 |

### drv_uart_send_break

**描述**

在 UART TX 线上发送中断信号。将 TX 线强制拉低一段时间，用于特殊事件信号（如 LIN 同步、注意请求、软复位等）。

**语法**

```c
int drv_uart_send_break(drv_uart_inst_t* inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | UART 实例 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 实例无效或未打开 |
| `-2` | IOCTL 调用失败 |

### drv_uart_set_config

**描述**

设置 UART 配置。

**语法**

```c
int drv_uart_set_config(drv_uart_inst_t* inst, struct uart_configure* cfg);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | UART 实例 | 输入 |
| `cfg` | 配置结构体 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 参数无效 |
| `-2` | IOCTL 错误 |

**注意事项**

此函数不能修改 `bufsz`，请使用 `drv_uart_configure_buffer_size` 修改缓冲区大小。

### drv_uart_get_config

**描述**

获取当前 UART 配置。

**语法**

```c
int drv_uart_get_config(drv_uart_inst_t* inst, struct uart_configure* cfg);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | UART 实例 | 输入 |
| `cfg` | 用于存储配置的结构体 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | 参数无效 |
| `-2` | IOCTL 错误 |

### drv_uart_configure_buffer_size

**描述**

配置指定 UART 设备的缓冲区大小。

**语法**

```c
int drv_uart_configure_buffer_size(int id, uint16_t size);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `id` | UART 设备 ID（如 0 表示 UART0，1 表示 UART1 等） | 输入 |
| `size` | 要设置的缓冲区大小 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| `-1` | UART ID 无效或状态错误 |
| `-2` | 设备未找到或配置失败 |

**注意事项**

应在创建实例之前调用此函数。

### drv_uart_get_id

**描述**

获取 UART 实例的 ID。

**语法**

```c
int drv_uart_get_id(drv_uart_inst_t *inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | UART 实例 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| 有效时 | UART ID |
| 无效时 | `-1` |

### drv_uart_get_fd

**描述**

获取 UART 实例的文件描述符。

**语法**

```c
int drv_uart_get_fd(drv_uart_inst_t *inst);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `inst` | UART 实例 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| 有效时 | 文件描述符 |
| 无效时 | `-1` |

## 数据类型

### struct uart_configure

**描述**

UART 配置结构体，包含以下成员：

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `baud_rate` | 波特率 |
| `data_bits` | 数据位数（5-9） |
| `stop_bits` | 停止位（0-3 对应 1-4 个停止位） |
| `parity` | 校验位（0：无校验，1：奇校验，2：偶校验） |
| `bit_order` | 位顺序（0：LSB 优先，1：MSB 优先） |
| `invert` | 信号反转（0：正常模式，1：反转模式） |
| `bufsz` | 缓冲区大小 |
| `reserved` | 保留字段 |

## 使用示例

请参考`src/rtsmart/examples/peripheral/uart/test_uart.c`

## 注意事项

1. `struct uart_configure` 的 `bufsz` 字段只能通过 `drv_uart_configure_buffer_size` 接口修改，使用 `drv_uart_set_config` 无法修改`bufsz`。一般做法是先调用 `drv_uart_get_config` 获取当前配置，修改除 `bufsz` 外的其他参数，然后调用 `drv_uart_set_config`。

1. `drv_uart_configure_buffer_size` 必须在创建实例之前调用。

1. invert 字段在 K230 上不支持。
