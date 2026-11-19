# 畸变校正与缩放（Dewarp）API 参考

## 概述

Dewarp 提供图像畸变校正（DWE）和缩放处理（VSE）。头文件为 `mpi_dewarp_api.h`，类型定义在 `k_dewarp_comm.h`，相关实现位于 `libvicap.a`。

需要配置采集链路的畸变校正时，优先使用下面的 VICAP 配合接口。普通采集和显示应用无需直接操作 DWE 的总线、中断和寄存器参数。

## API 参考

### 配合 VICAP 使用

**描述**

配置或退出采集链路的畸变校正处理。

**语法**

```c
int kd_mpi_dw_init(struct k_dw_settings *settings);
int kd_mpi_dw_exit(unsigned dev_id);
int kd_mpi_vicap_dw_init(k_isp_dev dev_num);
void kd_mpi_vicap_dw_exit(k_isp_dev dev_num);
int kd_mpi_vicap_dw_load(struct k_dw_load_request *lr);
int kd_mpi_vicap_dw_dump_register(k_isp_dev dev_num, FILE *f);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| settings | 输入/输出尺寸、格式、裁剪、分区、LUT 地址和大小、设备及 VB 池等配置。 | 输入 |
| dev_id、dev_num | 设备号。 | 输入 |
| lr | 输入 `vb_info` 及各输出通道的 `output_vb_info`。 | 输入 |
| f | 接收寄存器信息的已打开文件。 | 输入 |

**返回值**

`int` 状态接口返回 `0` 表示成功、非 `0` 表示失败；`void` 接口无返回值。

**需求**

- 头文件：`mpi_dewarp_api.h`
- 库文件：`libvicap.a`

**注意事项**

必须先调用 `kd_mpi_vicap_init()`，再调用 `kd_mpi_dw_init()`，因为 VICAP 初始化会复位 Dewarp。停止上游处理后再释放校正资源。图像和查表缓冲区在使用期间须保持有效。

### 底层设备控制

**描述**

初始化/退出设备，控制总线和中断，查询中断状态。

**语法**

```c
int kd_mpi_dewarp_init(void);
void kd_mpi_dewarp_exit(void);
int kd_mpi_dewarp_reset(void);
int kd_mpi_dewarp_dwe_enable_bus(void);
int kd_mpi_dewarp_dwe_disable_bus(void);
int kd_mpi_dewarp_dwe_disable_irq(void);
int kd_mpi_dewarp_clear_irq(bool select);
uint32_t kd_mpi_dewarp_read_irq(bool select);
int kd_mpi_dewarp_mask_irq(uint32_t mask);
int kd_mpi_dewarp_poll_irq(void);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| select | 中断来源选择。 | 输入 |
| mask | 中断掩码。 | 输入 |

**返回值**

`read_irq()` 返回中断状态字，`exit()` 无返回值；其他状态接口返回 `0` 表示成功、非 `0` 表示失败。

**需求**

- 头文件：`mpi_dewarp_api.h`
- 库文件：`libvicap.a`

**注意事项**

普通采集和显示应用无需直接操作。兼容辅助接口 `kd_mpi_dewarp_enable_bus()`、`kd_mpi_dewarp_disable_bus()`、`kd_mpi_dewarp_disable_irq()` 分别调用对应的 `dwe_*` 接口。

### 底层参数与缓冲区

**描述**

配置校正/缩放参数及硬件缓冲区。

**语法**

```c
int kd_mpi_dewarp_dwe_s_params(struct k_dwe_hw_info *params);
int kd_mpi_dewarp_set_map_lut_addr(uint32_t addr);
int kd_mpi_dewarp_start_dwe(void);
int kd_mpi_dewarp_vse_s_params(struct k_vse_params *params);
int kd_mpi_dewarp_update_buffer(uint32_t *addr);
int kd_mpi_dewarp_set_mi_info(void);
int kd_mpi_dewarp_set_dst_buffer_addr(uint32_t addr);
int kd_mpi_dewarp_start_dma_read(uint32_t addr);
int kd_mpi_dewarp_set_dma_buffer_info(uint32_t addr);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| params | DWE 或 VSE 参数，类型见数据类型。 | 输入 |
| addr | LUT、图像或 DMA 缓冲区的物理地址；`update_buffer` 接收地址数组。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_dewarp_api.h`
- 库文件：`libvicap.a`

**注意事项**

地址参数宽度为 `uint32_t`；调用前须准备好图像和查表数据。

## 数据类型

**成员**

| 类型 | 描述 |
| --- | --- |
| `struct k_dw_settings` | 输入/输出图像、裁剪、分区、LUT、设备及 VB 池配置；图像格式使用 `enum k_dw_pix_format`，不能直接代入 `k_pixel_format` 数值。 |
| `struct k_dw_load_request` | 输入 `vb_info` 和各通道 `output_vb_info`。 |
| `struct k_dwe_hw_info` | 校正尺寸、格式、stride、查表尺寸和分区参数。 |
| `struct k_vse_params` | 裁剪、缩放和输出参数。 |

结构定义见 `k_dewarp_comm.h`。
