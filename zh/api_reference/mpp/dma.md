# 图像旋转与内存搬运（GSDMA）API 参考

## 概述

GSDMA 提供两类功能：GDMA 用于图像旋转和镜像，SDMA 用于内存搬运和填充。当前用户接口位于 `mpi_gsdma_api.h`，数据类型位于 `k_gsdma_comm.h`，链接 `libgsdma.a`。

应用按任务提交操作，无需使用旧版的创建通道、启动通道、取帧流程。如果只是为 VO 显示设置旋转或镜像，直接配置[图层的 `func` 属性](display.md#k_vo_layer_attr)即可。

除指针返回接口外，以下接口返回 `0` 表示成功，非 `0` 表示失败。处理图像前应初始化 VB 并准备好物理内存，见[系统控制](mpp_sys.md)。

## API 参考

### 设备管理

#### 初始化与设备属性

**描述**

初始化/退出 GSDMA，设置或读取设备属性。

**语法**

```c
k_s32 kd_mpi_gsdma_init(void);
k_s32 kd_mpi_gsdma_deinit(void);
k_s32 kd_mpi_gsdma_set_dev_attr(k_gsdma_dev_attr_t *attr);
k_s32 kd_mpi_gsdma_get_dev_attr(k_gsdma_dev_attr_t *attr);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| attr | 设备属性，`set` 为输入，`get` 为输出，类型为 `k_gsdma_dev_attr_t`。 | 输入/输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_gsdma_api.h`
- 库文件：`libgsdma.a`

**注意事项**

使用前初始化，结束所有任务后再退出。设备属性用于性能调节，普通应用通常无需修改。

### 图像旋转与镜像

#### kd_mpi_gsdma_send_frame

**描述**

将源图像旋转或镜像到应用提供的目标 VB 块，通过目标帧描述返回结果。

**语法**

```c
k_s32 kd_mpi_gsdma_send_frame(k_gdma_chn_cfg_t* cfg, k_video_frame_info* src_frame, k_video_frame_info* dst_frame, k_vb_blk_handle blk_handle, k_s32 timeout_ms);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| cfg | 旋转/镜像配置，设置 `rotation`，无需手动设置内部使用的 `dst_type`。 | 输入 |
| src_frame | 源图像帧描述。 | 输入 |
| dst_frame | 目标图像帧描述。 | 输出 |
| blk_handle | 应用提供的目标 VB 块。 | 输入 |
| timeout_ms | 毫秒等待时间，`-1` 为无限等待。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_gsdma_api.h`
- 库文件：`libgsdma.a`

**注意事项**

目标块须足够容纳处理结果，90°/270° 旋转时宽、高互换。源帧、目标 VB 块均由调用者管理。

#### kd_mpi_gsdma_send_buffer

**描述**

将旋转或镜像结果写入指定的物理内存。

**语法**

```c
k_s32 kd_mpi_gsdma_send_buffer(k_gdma_chn_cfg_t* cfg, k_video_frame_info* src_frame, k_u64 buffer_phys_addr, k_u64 buffer_size, k_s32 timeout_ms);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| cfg | 旋转/镜像配置。 | 输入 |
| src_frame | 源图像帧描述。 | 输入 |
| buffer_phys_addr | 目标物理地址。 | 输入 |
| buffer_size | 目标容量，单位为字节。 | 输入 |
| timeout_ms | 等待超时，单位为毫秒。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_gsdma_api.h`
- 库文件：`libgsdma.a`

### 内存复制和填充

#### kd_mpi_gsdma_sdma_memcpy

**描述**

在物理内存之间复制数据。

**语法**

```c
k_s32 kd_mpi_gsdma_sdma_memcpy(k_sdma_memcpy_t* cfg);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| cfg | 源/目标物理地址、复制字节数和超时配置，类型为 `k_sdma_memcpy_t`。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_gsdma_api.h`
- 库文件：`libgsdma.a`

#### kd_mpi_gsdma_sdma_memset

**描述**

使用 1、2 或 4 字节的固定值填充物理内存。

**语法**

```c
k_s32 kd_mpi_gsdma_sdma_memset(k_sdma_memset_t* cfg);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| cfg | 目标物理地址、字节数、填充值、数据宽度和超时配置，类型为 `k_sdma_memset_t`。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_gsdma_api.h`
- 库文件：`libgsdma.a`

#### kd_mpi_dma_memcpy / kd_mpi_dma_memset

**描述**

提供与 `memcpy`、`memset` 类似参数形式的辅助接口。

**语法**

```c
void *kd_mpi_dma_memcpy(void *dst, const void *src, size_t n);
void *kd_mpi_dma_memset(void *dst, int c, size_t n);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| dst | 目标指针。 | 输入 |
| src | 源指针，供复制接口使用。 | 输入 |
| c | 字节填充值，供填充接口使用。 | 输入 |
| n | 操作字节数。 | 输入 |

**返回值**

返回指针；需要状态码的应用应使用对应的 `kd_mpi_gsdma_sdma_*` 接口。

**需求**

- 头文件：`mpi_gsdma_api.h`
- 库文件：`libgsdma.a`

**注意事项**

需要显式指定物理地址、超时和检查传输状态时，使用 `kd_mpi_gsdma_sdma_*` 接口。

#### kd_mpi_gsdma_mem_transfer

**描述**

执行一维/二维 SDMA 传输，适用于需要细化传输参数的场景。

**语法**

```c
k_s32 kd_mpi_gsdma_mem_transfer(k_sdma_transfer_cfg_t* cfg);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| cfg | 一维/二维传输参数，类型为 `k_sdma_transfer_cfg_t`。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_gsdma_api.h`
- 库文件：`libgsdma.a`

## 数据类型

### k_gsdma_dev_attr_t

**成员**

| `k_gsdma_dev_attr_t` 字段 | 类型 | 描述 |
| --- | --- | --- |
| `burst_len` | `k_u8` | 突发传输长度 |
| `outstanding` | `k_u8` | 未完成传输数量配置 |
| `ckg_bypass` | `k_u8` | 时钟门控旁路 |
| `arbitration_weight` | `k_u32` | 仲裁权重 |

### k_gdma_chn_cfg_t

**成员**

`rotation` 为旋转/镜像模式，`dst_type` 由接口内部使用。旋转枚举定义如下：

| 值 | 描述 |
| --- | --- |
| `GDMA_ROTATE_NONE` | 不旋转 |
| `GDMA_ROTATE_DEGREE_0` | 0° |
| `GDMA_ROTATE_DEGREE_90` | 90° |
| `GDMA_ROTATE_DEGREE_180` | 180° |
| `GDMA_ROTATE_DEGREE_270` | 270° |
| `GDMA_ROTATE_MIRROR_HOR` | 水平镜像 |
| `GDMA_ROTATE_MIRROR_VER` | 垂直镜像 |

### k_sdma_memcpy_t

**成员**

| 成员名称 | 类型 | 描述 |
| --- | --- | --- |
| `dst_phys_addr` | `k_u64` | 目标物理地址 |
| `src_phys_addr` | `k_u64` | 源物理地址 |
| `size` | `k_u64` | 复制字节数 |
| `timeout_ms` | `k_s32` | 等待超时，单位为毫秒 |

### k_sdma_memset_t

**成员**

| `k_sdma_memset_t` 字段 | 类型 | 描述 |
| --- | --- | --- |
| `phys_addr` | `k_u64` | 目标物理地址 |
| `size` | `k_u64` | 填充字节数 |
| `data` | `k_u32` | 填充值 |
| `data_size` | `k_sdma_data_size_e` | 每次使用填充值的 1、2 或 4 字节 |
| `timeout_ms` | `k_s32` | 等待超时，单位为毫秒 |

`data_size` 可选 `SDMA_DATA_SIZE_1_BYTE`、`SDMA_DATA_SIZE_2_BYTE`、`SDMA_DATA_SIZE_4_BYTE`。

### k_sdma_transfer_cfg_t

**成员**

| `k_sdma_transfer_cfg_t` 字段 | 描述 |
| --- | --- |
| `src_addr`、`dst_addr` | 源、目标物理地址，字段类型为 `void *` |
| `dimension` | `DIMENSION1` 为一维，`DIMENSION2` 为二维 |
| `line_size` | 每行传输字节数；一维模式下为总传输长度 |
| `line_num` | 二维模式的行数 |
| `line_space` | 二维模式的行间隔 |
| `user_data` | 固定值填充模式使用的数据 |
| `timeout_ms` | 等待超时，单位为毫秒 |
| `ch_cfg` | 数据模式、数据宽度、字节序等设置 |

`ch_cfg` 类型为 `k_sdma_ch_cfg_t`。常用字段为 `dat_mode`、`dat_size` 和 `dat_endian`，枚举分别为 `k_sdma_data_mode_e`、`k_sdma_data_size_e`、`k_sdma_data_endian_e`。普通复制使用 `SDMA_DATA_MODE_NORMAL_MODE`，固定值填充使用 `SDMA_DATA_MODE_FIXED_MODE`。

## 使用示例

GSDMA 初始化后，下面的函数可复制应用已经分配好的物理内存。

```c
#include "mpi_gsdma_api.h"

k_s32 copy_phys(k_u64 dst, k_u64 src, k_u64 size)
{
    k_sdma_memcpy_t cfg = {
        .dst_phys_addr = dst,
        .src_phys_addr = src,
        .size = size,
        .timeout_ms = 1000,
    };
    return kd_mpi_gsdma_sdma_memcpy(&cfg);
}
```

## 注意事项

CPU 写入缓存映射的源图像后，提交给 DMA 前调用 `kd_mpi_sys_mmz_flush_cache()`。CPU 通过缓存映射读取 DMA 写入的目标图像前，调用 `kd_mpi_sys_mmz_invalidate_cache()`。源和目标内存在硬件使用期间必须保持有效，出错或超时不能作为硬件已经停止访问的证明。

本页接口替代旧版 `mpi_dma_api.h` 的通道式接口。旧版 `kd_mpi_dma_set_chn_attr()`、`kd_mpi_dma_start_chn()`、`kd_mpi_dma_get_frame()` 等不在当前用户 API 中，新增应用应按上述任务接口编写。
