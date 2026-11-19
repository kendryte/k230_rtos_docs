# 显示输出（VO/Connector）API 参考

## 概述

视频输出（VO）将视频层和 OSD 图形层合成后输出到 LCD、HDMI 或虚拟显示设备。应用只需选择显示设备、配置图层并提供图像；屏幕时序、PHY 和 DSI 初始化由 Connector 驱动完成。新增屏幕驱动见[如何新增一个屏幕驱动](../../advanced_development_guide/how_to_add_display.md)。

常用头文件和库：

| 用途 | 头文件 | 库 |
| --- | --- | --- |
| 显示辅助接口，封装设备初始化和图层配置 | `framework/kd_display.h` | `libframework.a`，以及下列依赖库 |
| 图层、送帧、回写 | `mpi_vo_api.h`、`k_vo_comm.h` | `libvo.a` |
| 显示设备 | `mpi_connector_api.h`、`k_connector_comm.h` | `libconnector.a` |

普通显示应用可直接使用 `kd_display_*`。需要独立控制 Connector 或图层属性时，使用后面的 MPI 接口。除特别说明外，接口返回 `0` 表示成功，非 `0` 表示失败；应检查每次调用的返回值。

<a id="quick-start"></a>

### 快速开始

以下示例是应用可调用的显示初始化函数。VB 由应用统一初始化；图像由摄像头、解码器或应用自己的 VB 缓冲区提供。

```c
#include "framework/kd_display.h"

k_s32 display_start(void)
{
    k_s32 ret;

    /* 按实际硬件选择设备，此处为 LT9611 HDMI 720p60。 */
    ret = kd_display_init(LT9611_1280_720_HDMI_V1);
    if (ret != 0) {
        return ret;
    }

    /* 输入为 1280 x 720 NV12；配置图层后还需要使能。 */
    ret = kd_display_layer_configure(K_VO_LAYER_VIDEO0,
                                    PIXEL_FORMAT_YUV_SEMIPLANAR_420,
                                    1280, 720);
    if (ret == 0) {
        ret = kd_display_layer_enable(K_VO_LAYER_VIDEO0);
    }
    if (ret != 0) {
        (void)kd_display_deinit();
    }
    return ret;
}

/* frame 描述已准备好的 NV12 图像，尺寸与图层配置一致。 */
k_s32 display_show(const k_video_frame_info *frame)
{
    return kd_display_layer_push_frame(K_VO_LAYER_VIDEO0, frame);
}

/* 先停止上游送帧，并解除系统绑定，再关闭显示。 */
k_s32 display_stop(void)
{
    return kd_display_deinit();
}
```

`display_show()` 提交成功只表示帧已交给 VO，不能据此立即覆盖该帧内存。应用自行复用缓冲区时，按[帧的使用与释放](#frame-lifecycle)处理。

摄像头预览也可以通过 `kd_mpi_sys_bind()` 自动送帧，目标通道的 `mod_id` 为 `K_ID_VO`，`dev_id` 为 `K_VO_DISPLAY_DEV_ID`，`chn_id` 为图层枚举值，例如 `K_VO_LAYER_VIDEO0`。使用绑定时不必逐帧调用 `display_show()`，绑定接口见[系统控制](mpp_sys.md#kd_mpi_sys_bind)。

### 显示设备和分辨率

`k_connector_comm.h` 定义可用的设备类型。常见类型如下，实际可用设备取决于固件配置和板上硬件。

| 类型 | 用途 |
| --- | --- |
| `LT9611_1280_720_HDMI_V1` | HDMI，1280 × 720，60 fps |
| `LT9611_1920_1080_HDMI_V1` | HDMI，1920 × 1080，30 fps |
| `LT9611_1920_1080_HDMI_V2` | HDMI，1920 × 1080，60 fps |
| `LT9611_HDMI_AUTO` | 初始化时按显示器 EDID 选择模式 |
| `HX8399_1080_1920_DSI_V1` | HX8399 DSI 屏 |
| `ST7701_480_800_DSI_V1` | ST7701 DSI 屏 |
| `ST7789_320_240_SPI_V1` | ST7789 SPI 屏 |
| `VIRTUAL_DISPLAY_DEVICE` | 虚拟显示，配合回写获取合成结果 |

物理屏幕的模式由设备类型决定。`kd_display_init()` 支持 1、3、4 或 5 个参数，常见调用为：

```c
/* 物理设备使用驱动提供的模式。 */
kd_display_init(ST7701_480_800_DSI_V1);

/* 请求尺寸与面板宽高互换时，辅助接口自动设置 90° 旋转。 */
kd_display_init(ST7701_480_800_DSI_V1, 800, 480);

/* 虚拟显示必须指定尺寸；第 5 个参数为帧率，省略时为 60。 */
kd_display_init(VIRTUAL_DISPLAY_DEVICE, 1280, 720, GDMA_ROTATE_NONE, 30);
```

上面是互相独立的初始化示例，一次只初始化一个显示设备。重复初始化会返回忙错误，应先调用 `kd_display_deinit()`。

初始化成功后，用 `kd_display_get_resolution(&width, &height)` 或 `kd_mpi_vo_get_resolution()` 获取实际显示尺寸，尤其是使用旋转或 HDMI 自动模式时。物理设备的 `width`、`height` 参数仅用于上述自动旋转判断，不能任意改变屏幕模式；`fps` 仅对虚拟显示生效。虚拟显示忽略设备旋转参数。

### 图层选择

视频层和 OSD 层共用 `k_vo_layer_id`、`k_vo_layer_attr` 和同一组配置、使能、送帧接口。

| 图层 | 枚举值 | 输入格式 |
| --- | --- | --- |
| 视频层 0～2 | `K_VO_LAYER_VIDEO0`、`K_VO_LAYER_VIDEO1`、`K_VO_LAYER_VIDEO2` | `PIXEL_FORMAT_YUV_SEMIPLANAR_420`（NV12） |
| OSD 层 0～3 | `K_VO_LAYER_OSD0`～`K_VO_LAYER_OSD3` | 下表中的 RGB、ARGB、灰度格式 |

`K_VO_LAYER_VIDEO3` 当前不支持。使用枚举名选择图层；OSD0 的通道值为 `4`。

OSD 支持的像素格式：

| 类型 | `k_pixel_format` |
| --- | --- |
| RGB565 | `PIXEL_FORMAT_RGB_565`、`PIXEL_FORMAT_BGR_565`、`PIXEL_FORMAT_RGB_565_LE`、`PIXEL_FORMAT_BGR_565_LE` |
| RGB888 | `PIXEL_FORMAT_RGB_888`、`PIXEL_FORMAT_BGR_888` |
| 32 位带 Alpha | `PIXEL_FORMAT_ARGB_8888`、`PIXEL_FORMAT_ABGR_8888`、`PIXEL_FORMAT_RGBA_8888`、`PIXEL_FORMAT_BGRA_8888` |
| 16 位带 Alpha | `PIXEL_FORMAT_ARGB_4444`、`PIXEL_FORMAT_ABGR_4444`、`PIXEL_FORMAT_ARGB_1555`、`PIXEL_FORMAT_ABGR_1555` |
| 8 位灰度 | `PIXEL_FORMAT_RGB_MONOCHROME_8BPP` |

### 添加 OSD

例如在视频上叠加一张 320 × 240 的 ARGB8888 图像：

```c
#include "framework/kd_display.h"

k_s32 display_osd_start(void)
{
    /* 位置 (16, 16)，全局 Alpha 为 255。 */
    k_s32 ret = kd_display_layer_configure(K_VO_LAYER_OSD0,
                                          PIXEL_FORMAT_ARGB_8888,
                                          320, 240, 16, 16, 255);
    if (ret != 0) {
        return ret;
    }
    return kd_display_layer_enable(K_VO_LAYER_OSD0);
}

k_s32 display_osd_show(const k_video_frame_info *frame)
{
    return kd_display_layer_push_frame(K_VO_LAYER_OSD0, frame);
}
```

输入帧的尺寸、像素格式和行跨度须与实际内存布局一致，图层位置和显示尺寸须适合当前屏幕。图层的 `img_size` 表示输入图像尺寸，不是缩放目标尺寸；需要缩放或格式转换时，应在上游处理。

## API 参考

### 显示辅助接口

#### kd_display_init / kd_display_init_ex

**描述**

选择显示设备并初始化 Connector 和 VO 设备属性。

**语法**

```c
k_s32 kd_display_init_ex(k_connector_type type, k_u32 width, k_u32 height,
                         k_gdma_rotation_e rotate, k_u8 fps);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| type | 显示设备类型，见概述中的设备表。 | 输入 |
| width、height | 虚拟显示尺寸；物理屏幕用于自动旋转判断。 | 输入 |
| rotate | 设备旋转，默认 `GDMA_ROTATE_NONE`。 | 输入 |
| fps | 虚拟显示帧率，默认 `60`。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`framework/kd_display.h`
- 库文件：`libframework.a`

**注意事项**

`kd_display_init(...)` 是辅助宏，支持 1、3、4、5 个参数，示例见快速开始。物理屏幕模式由设备类型决定；虚拟显示忽略旋转。重复初始化返回忙错误。

#### kd_display_deinit

**描述**

关闭显示设备、图层和回写，清理 VO 设备属性。

**语法**

```c
k_s32 kd_display_deinit(void);
```

**参数**

无。

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`framework/kd_display.h`
- 库文件：`libframework.a`

**注意事项**

先停止上游送帧并解除系统绑定。VB 仍由应用管理。

#### kd_display_layer_configure / kd_display_layer_configure_ex

**描述**

配置视频层或 OSD 层，不自动使能图层。

**语法**

```c
k_s32 kd_display_layer_configure_ex(k_vo_layer_id layer,
    k_pixel_format pixel_format, k_u32 width, k_u32 height,
    k_u32 offset_x, k_u32 offset_y, k_u8 alpha,
    k_gdma_rotation_e rotate, k_u8 rot_buf_nr, k_u8 rot_buf_bpp);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| layer | 图层 ID。 | 输入 |
| pixel_format | 输入像素格式。 | 输入 |
| width、height | 输入图像宽、高。任一为 0 时，两者均使用当前显示尺寸。 | 输入 |
| offset_x、offset_y | 屏幕上的显示位置，默认均为 `0`。 | 输入 |
| alpha | 全局透明度，默认 `255`。 | 输入 |
| rotate | 旋转或镜像，默认 `GDMA_ROTATE_NONE`。 | 输入 |
| rot_buf_nr、rot_buf_bpp | 旋转缓冲参数，默认 `2`、`0`，通常无需修改。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`framework/kd_display.h`
- 库文件：`libframework.a`

**注意事项**

`kd_display_layer_configure(...)` 必须提供图层、格式、宽、高四个参数，其余参数可按上表顺序依次补充。配置完成后调用 `kd_display_layer_enable()`。

#### 其他显示辅助接口

**描述**

以下辅助接口调用相应的 MPI 接口，参数和缓冲区使用规则相同。

| 辅助接口 | 用途 |
| --- | --- |
| `kd_display_get_resolution(width, height)` | 获取当前显示尺寸 |
| `kd_display_get_connector_info(info)` | 获取初始化时保存的 Connector 信息 |
| `kd_display_layer_set_attr(layer, attr)` / `kd_display_layer_get_attr(layer, attr)` | 设置/获取完整图层属性 |
| `kd_display_layer_enable(layer)` / `kd_display_layer_disable(layer)` | 使能/关闭图层 |
| `kd_display_layer_push_frame(layer, frame)` | 提交图像帧 |
| `kd_display_layer_update_position(layer, x, y)` | 更新位置 |
| `kd_display_layer_update_layer_image_size(layer, width, height)` | 更新输入尺寸，函数名中包含两次 `layer` |
| `kd_display_layer_update_pixel_format(layer, format)` | 更新输入格式 |
| `kd_display_layer_update_func(layer, func)` | 更新旋转/镜像 |
| `kd_display_layer_update_alpha(layer, alpha)` | 更新全局透明度 |
| `kd_display_set_layer_mix_order(order)` | 设置混合优先级 |

`kd_display_control_backlight(int mode, int value)` 当前尚未实现，返回失败。需要控制背光时使用下面的 Connector 接口。

### VO 图层

#### kd_mpi_vo_set_layer_attr / kd_mpi_vo_get_layer_attr

**描述**

设置或读取视频层、OSD 层属性。

**语法**

```c
k_s32 kd_mpi_vo_set_layer_attr(k_vo_layer_id layer_id, const k_vo_layer_attr *attr);
k_s32 kd_mpi_vo_get_layer_attr(k_vo_layer_id layer_id, k_vo_layer_attr *attr);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| layer_id | 图层 ID。 | 输入 |
| attr | 图层属性；`set` 为输入，`get` 为输出。 | 输入/输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_vo_api.h`
- 库文件：`libvo.a`

**注意事项**

首次使用应先配置属性，再使能图层。完整重配前先停止送帧并关闭图层。

#### kd_mpi_vo_enable_layer / kd_mpi_vo_disable_layer

**描述**

使能或关闭指定视频层、OSD 层。

**语法**

```c
k_s32 kd_mpi_vo_enable_layer(k_vo_layer_id layer_id);
k_s32 kd_mpi_vo_disable_layer(k_vo_layer_id layer_id);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| layer_id | 图层 ID。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_vo_api.h`
- 库文件：`libvo.a`

**注意事项**

关闭前先停止上游送帧；采用系统绑定时先解除绑定。

#### 动态更新图层属性

**描述**

更新已配置图层的位置、输入尺寸、像素格式、旋转/镜像或透明度。

**语法**

```c
k_s32 kd_mpi_vo_update_layer_position(k_vo_layer_id layer_id,
                                    k_u32 offset_x, k_u32 offset_y);
k_s32 kd_mpi_vo_update_layer_image_size(k_vo_layer_id layer_id,
                                      k_u32 img_width, k_u32 img_height);
k_s32 kd_mpi_vo_update_layer_pixel_format(k_vo_layer_id layer_id,
                                        k_pixel_format pixel_format);
k_s32 kd_mpi_vo_update_layer_func(k_vo_layer_id layer_id, k_gdma_rotation_e func);
k_s32 kd_mpi_vo_update_layer_alpha(k_vo_layer_id layer_id, k_u8 alpha);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| layer_id | 图层 ID。 | 输入 |
| offset_x、offset_y | 显示位置。 | 输入 |
| img_width、img_height | 输入图像宽、高，不是缩放目标尺寸。 | 输入 |
| pixel_format | 输入像素格式。 | 输入 |
| func | 旋转或镜像模式。 | 输入 |
| alpha | 全局透明度，范围 `0`～`255`。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_vo_api.h`
- 库文件：`libvo.a`

**注意事项**

改变尺寸或格式时，后续输入帧和缓冲区容量也必须相应调整。

#### kd_mpi_vo_set_layer_mix_order

**描述**

设置图层混合优先级。

**语法**

```c
k_s32 kd_mpi_vo_set_layer_mix_order(k_u64 mix_prio);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| mix_prio | 图层混合优先级值，默认 `K_VO_DEFAULT_MIX_ORDER`。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_vo_api.h`
- 库文件：`libvo.a`

**注意事项**

通常无需修改。需要调整时使用 `struct vo_disp_layer_mix_priority_t`，其中 `layerN_sel` 对应 API 图层 N 的优先级字段，每个字段占 4 位，将其 `reg` 传给此接口。

<a id="frame-lifecycle"></a>

### 帧的使用与释放

#### kd_mpi_vo_insert_frame

**描述**

向已配置并使能的图层提交一帧。

**语法**

```c
k_s32 kd_mpi_vo_insert_frame(k_vo_layer_id layer_id, const k_video_frame_info* vf_info);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| layer_id | 目标图层 ID。 | 输入 |
| vf_info | 输入帧描述，包含物理地址、尺寸、格式、stride 和 pool 信息。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_vo_api.h`
- 库文件：`libvo.a`

**注意事项**

CPU 修改缓存映射的图像后，应先调用 `kd_mpi_sys_mmz_flush_cache()`。VO 异步读取图像，新输入还可能替换待处理帧；提交成功不表示已经显示，也不表示内存已可写。应用须保留待复用的 VB 块，确认 VO 释放后再改写或释放自己的引用。

#### kd_mpi_vo_wait_frame_release

**描述**

等待指定图层不再持有该帧，包括待处理帧。用于应用自行管理、复用输入缓冲区。

**语法**

```c
k_s32 kd_mpi_vo_wait_frame_release(k_vo_layer_id layer_id, const k_video_frame_info* frame, k_s32 timeout_ms);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| layer_id | 需要检查的图层 ID。 | 输入 |
| frame | 待检查的帧，等待期间必须保留 VB 块。 | 输入 |
| timeout_ms | `0` 只检查，`-1` 无限等待，正值为毫秒期限，包含等待其他 VO 操作的时间。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 指定图层已释放帧。 |
| `-1` | 失败并设置 `errno`，包括 `EBUSY`、`ETIMEDOUT`、`EINTR`、`EINVAL`、`ENODEV`、`EIO`。 |

**需求**

- 头文件：`mpi_vo_api.h`
- 库文件：`libvo.a`

**注意事项**

等待期间不能并发重新提交该块。此接口只检查指定图层，不检查其他图层或模块；持续显示的帧可能一直被持有，应先提交替代帧或关闭图层。等待失败时不要复用或释放该块。有限超时受 RT-Thread tick 精度和定时器范围限制，调度可能延迟返回。

### Connector

使用 `kd_display_init()` 的应用不必重复管理 Connector。

#### 设备生命周期

**描述**

查询、打开、初始化、去初始化和关闭显示设备。

**语法**

```c
k_s32 kd_mpi_get_connector_info(k_connector_type connector_type,
                              k_connector_info *connector_info);
k_s32 kd_mpi_connector_open(const char *connector_name);
k_s32 kd_mpi_connector_init(k_s32 fd, k_connector_info info);
k_s32 kd_mpi_connector_deinit(k_s32 fd);
k_s32 kd_mpi_connector_close(k_s32 fd);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| connector_type | 显示设备类型。 | 输入 |
| connector_info | 查询到的设备信息。 | 输出 |
| connector_name | 查询结果中的设备名称。 | 输入 |
| fd | `open()` 返回的句柄。 | 输入 |
| info | 查询得到的设备信息。 | 输入 |

**返回值**

| 接口 | 成功 | 失败 |
| --- | --- | --- |
| `open` | 非负文件描述符。 | `-1`。 |
| 其他接口 | `0`。 | 非 `0`。 |

**需求**

- 头文件：`mpi_connector_api.h`
- 库文件：`libconnector.a`

**注意事项**

按获取信息、打开、初始化的顺序调用，结束时先去初始化再关闭句柄。`close()` 仅关闭句柄，不代替 `deinit()`。

#### 背光与设备 ID

**描述**

控制背光、查询屏幕设备 ID，或使用兼容电源接口。

**语法**

```c
k_s32 kd_mpi_connector_set_backlight(k_s32 fd, k_connector_backlight_attr attr);
k_s32 kd_mpi_connector_id_get(k_s32 fd, k_u32 *id);
k_s32 kd_mpi_connector_power_set(k_s32 fd, k_bool on);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| fd | 已打开的 Connector 句柄。 | 输入 |
| attr | 背光模式和占空比，见数据类型。 | 输入 |
| id | 查询到的设备 ID。 | 输出 |
| on | 兼容接口：`K_TRUE` 开启背光，`K_FALSE` 完整关闭 Connector。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_connector_api.h`
- 库文件：`libconnector.a`

**注意事项**

只想熄灭背光时使用 `set_backlight()`；设备初始化由 `connector_init()` 完成。背光和 ID 查询的支持情况由具体驱动决定。

### VO 设备

#### 设备属性与分辨率

**描述**

设置、读取或清理设备级旋转属性，查询实际显示尺寸。

**语法**

```c
k_s32 kd_mpi_vo_set_dev_attr(const k_vo_dev_attr *attr);
k_s32 kd_mpi_vo_get_dev_attr(k_vo_dev_attr *attr);
k_s32 kd_mpi_vo_clr_dev_attr(void);
k_s32 kd_mpi_vo_get_resolution(k_vo_size *resolution);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| attr | 设备属性；`set` 为输入，`get` 为输出。 | 输入/输出 |
| resolution | 当前显示宽、高。 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_vo_api.h`
- 库文件：`libvo.a`

**注意事项**

使用显示辅助接口初始化时，设备属性已在内部设置。

### 回写（WBC）

回写将合成后的显示结果写回内存，可用于截图或虚拟显示，普通显示无需配置。SPI 类驱动可能已在内部使用 WBC，应避免同时争用。

#### 回写配置和开关

**描述**

配置回写缓冲区，使能/关闭回写，查询运行状态。

**语法**

```c
k_s32 kd_mpi_vo_set_wbc_attr(k_vo_wbc_attr *attr);
k_s32 kd_mpi_vo_enable_wbc(void);
k_s32 kd_mpi_vo_disable_wbc(void);
k_s32 kd_mpi_vo_get_stats(k_bool *is_running);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| attr | 回写缓冲块数，见 `k_vo_wbc_attr`。 | 输入 |
| is_running | 运行状态。 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_vo_api.h`
- 库文件：`libvo.a`

**注意事项**

先配置，再使能。通常使用默认 `3` 块，保留上一帧再获取下一帧的用法至少需要 `3` 块。

#### kd_mpi_wbc_dump_frame / kd_mpi_wbc_dump_release

**描述**

获取或释放回写帧。

**语法**

```c
k_s32 kd_mpi_wbc_dump_frame(k_video_frame_info *vf_info, k_u32 timeout_ms);
k_s32 kd_mpi_wbc_dump_release(const k_video_frame_info *vf_info);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| vf_info | `dump_frame` 输出帧信息，`dump_release` 传入待释放帧。 | 输入/输出 |
| timeout_ms | 获取帧的等待时间，单位为毫秒。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_vo_api.h`
- 库文件：`libvo.a`

**注意事项**

按返回的尺寸、像素格式和 stride 处理图像，每次成功获取都必须配对释放。CPU 通过缓存映射读取硬件写入的图像前，调用 `kd_mpi_sys_mmz_invalidate_cache()`。

#### 回写辅助接口

**描述**

`framework/kd_display.h` 提供以下封装，参数及返回值与对应 MPI 接口一致：

| 辅助接口 | 用途 |
| --- | --- |
| `kd_display_wbc_configure()` / `kd_display_wbc_configure(blk_cnt)` | 配置缓冲块数，默认 `3`。 |
| `kd_display_wbc_set_attr(attr)` | 设置回写属性。 |
| `kd_display_wbc_enable()` / `kd_display_wbc_disable()` | 使能/关闭。 |
| `kd_display_wbc_stats(is_running)` | 查询运行状态。 |
| `kd_display_wbc_dump_frame(frame)` / `kd_display_wbc_dump_frame(frame, timeout_ms)` | 获取帧，默认等待 `1000 ms`。 |
| `kd_display_wbc_release_frame(frame)` | 释放帧。 |

## 数据类型

### k_vo_layer_attr

**描述**

视频层和 OSD 层共用的图层属性。

**语法**

```c
typedef struct {
    k_vo_layer_id     layer_id;
    k_vo_position     position;
    k_vo_size         img_size;
    k_pixel_format    pixel_format;
    k_gdma_rotation_e func;
    k_u8              global_alpha;
    k_u8              rot_buf_nr;
    k_u8              rot_buf_bpp;
} k_vo_layer_attr;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `layer_id` | 与接口参数一致的图层 ID |
| `position.x`、`position.y` | 显示位置，单位为像素 |
| `img_size.width`、`img_size.height` | 输入图像的宽、高 |
| `pixel_format` | 输入像素格式，见图层选择 |
| `func` | 旋转或镜像模式，默认 `GDMA_ROTATE_NONE` |
| `global_alpha` | `0` 为全透明，`255` 为不透明；零初始化后需显式设置 |
| `rot_buf_nr` | 内部旋转缓冲块数，`0` 使用默认值 `2`；通常保持默认 |
| `rot_buf_bpp` | 旋转缓冲区每像素字节数，`0` 自动计算；需要动态切换到更大像素格式时可预留为 `4` |

旋转和镜像由 VO 内部使用 GDMA 完成，应用无需单独创建 DMA 通道。模式定义在 `k_gsdma_comm.h`：`GDMA_ROTATE_NONE`、`GDMA_ROTATE_DEGREE_0/90/180/270`、`GDMA_ROTATE_MIRROR_HOR`、`GDMA_ROTATE_MIRROR_VER`。旋转缓存不足时可能丢弃输入帧，提交返回成功不保证每帧都会显示。

### 设备、尺寸和回写属性

**语法**

```c
typedef struct {
    k_gdma_rotation_e dev_rot_flg;
} k_vo_dev_attr;

typedef struct {
    k_u32 width;
    k_u32 height;
} k_vo_size;

typedef struct {
    k_u32 blk_cnt;
} k_vo_wbc_attr;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `dev_rot_flg` | 设备级旋转。 |
| `width`、`height` | 宽、高，单位为像素。 |
| `blk_cnt` | 回写缓冲块数，`0` 使用默认值 `3`。 |

### Connector 属性

**成员**

| 类型 | 字段与说明 |
| --- | --- |
| `k_connector_info` | `connector_name[32]`、`type`、`timing`、`bg_color`。物理设备通常使用查询结果；虚拟显示填写 `timing.hactive`、`timing.vactive`，并通过 `timing.pclk_khz` 传入帧率。`resolution` 是 `timing` 的兼容别名。 |
| `k_connector_backlight_attr` | `mode` 可选 `K_CONNECTOR_BL_MODE_OFF`、`K_CONNECTOR_BL_MODE_ON`、`K_CONNECTOR_BL_MODE_PWM`；`duty` 的有效行为取决于驱动，部分屏幕只支持开关。 |

## 从旧版 API 迁移

| 旧用法 | 当前用法 |
| --- | --- |
| 应用配置 PHY、DSI 和屏幕 timing | `kd_display_init()`，或通过 Connector 初始化设备 |
| 分别配置视频层、OSD 层属性 | `k_vo_layer_attr` + `kd_mpi_vo_set_layer_attr()` |
| 分别使能/关闭视频层和 OSD 层 | `kd_mpi_vo_enable_layer()` / `kd_mpi_vo_disable_layer()` |
| `kd_mpi_vo_chn_insert_frame()` | `kd_mpi_vo_insert_frame()` |
| OSD 序号加固定偏移作为通道 | 直接使用 `K_VO_LAYER_OSD0`～`K_VO_LAYER_OSD3` |
| 旧 VO dump 接口 | `kd_mpi_wbc_dump_frame()` / `kd_mpi_wbc_dump_release()` |

新增代码使用 `k_connector_comm.h` 中的设备宏和统一图层枚举。旧的 `k_vo_layer`、`k_vo_osd` 已标记为弃用。
