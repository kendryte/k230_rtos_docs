# Display Output (VO/Connector) API Reference

## Overview

Video output (VO) composites video layers and OSD graphics layers and outputs the result to an LCD, HDMI, or virtual display device. The application only needs to select a display device, configure the layers, and provide images; screen timing, PHY, and DSI initialization are handled by the Connector driver. For information on adding a display driver, see[How to Add a Display Driver](../../advanced_development_guide/how_to_add_display.md).

Common headers and libraries:

| Purpose | Header | Library |
| --- | --- | --- |
| Display helper interfaces that encapsulate device initialization and layer configuration | `framework/kd_display.h` | `libframework.a`, and the following dependent libraries |
| Layers, frame submission, and readback | `mpi_vo_api.h`、`k_vo_comm.h` | `libvo.a` |
| Display devices | `mpi_connector_api.h`、`k_connector_comm.h` | `libconnector.a` |

General display applications can use `kd_display_*` directly. Use the MPI interfaces described later when you need independent control over the Connector or layer attributes. Unless otherwise specified, an interface return value of `0` indicates success, while a non-`0` value indicates failure; the return value of every call should be checked.

<a id="quick-start"></a>

### Quick Start

The following example is a display initialization function callable by an application. The application initializes VB centrally; images are provided by the camera, decoder, or the application's own VB buffers.

```c
#include "framework/kd_display.h"

k_s32 display_start(void)
{
    k_s32 ret;

    /* Select the device according to the actual hardware; here it is LT9611 HDMI 720p60. */
    ret = kd_display_init(LT9611_1280_720_HDMI_V1);
    if (ret != 0) {
        return ret;
    }

    /* The input is 1280 x 720 NV12; the layer must also be enabled after configuration. */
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

/* frame describes a prepared NV12 image whose dimensions match the layer configuration. */
k_s32 display_show(const k_video_frame_info *frame)
{
    return kd_display_layer_push_frame(K_VO_LAYER_VIDEO0, frame);
}

/* Stop upstream frame submission and unbind the system before disabling the display. */
k_s32 display_stop(void)
{
    return kd_display_deinit();
}
```

A successful call to `display_show()` only means that the frame has been submitted to the VO; the frame's memory must not be overwritten immediately on this basis. When reusing buffers independently, the application must handle them according to [Frame Usage and Release](#frame-lifecycle).

Camera preview can also automatically submit frames through `kd_mpi_sys_bind()`. The target channel uses `K_ID_VO` as its `mod_id`, `K_VO_DISPLAY_DEV_ID` as its `dev_id`, and the layer enumeration value as its `chn_id`, for example, `K_VO_LAYER_VIDEO0`. When using binding, there is no need to call `display_show()` for each frame. For the binding interface, see[System Control](mpp_sys.md#kd_mpi_sys_bind).

### Display Devices and Resolutions

`k_connector_comm.h` defines the available device types. Common types are listed below; the actual available devices depend on firmware configuration and the hardware on the board.

| Type | Purpose |
| --- | --- |
| `LT9611_1280_720_HDMI_V1` | HDMI, 1280 × 720, 60 fps |
| `LT9611_1920_1080_HDMI_V1` | HDMI, 1920 × 1080, 30 fps |
| `LT9611_1920_1080_HDMI_V2` | HDMI, 1920 × 1080, 60 fps |
| `LT9611_HDMI_AUTO` | Selects the mode based on the display's EDID during initialization |
| `HX8399_1080_1920_DSI_V1` | HX8399 DSI display |
| `ST7701_480_800_DSI_V1` | ST7701 DSI display |
| `ST7789_320_240_SPI_V1` | ST7789 SPI display |
| `VIRTUAL_DISPLAY_DEVICE` | Virtual display used with readback to obtain composited output |

The mode for a physical display is determined by the device type. `kd_display_init()` supports 1, 3, 4, or 5 arguments. Common calls are:

```c
/* Physical devices use the mode provided by the driver. */
kd_display_init(ST7701_480_800_DSI_V1);

/* When the requested dimensions swap the panel width and height, the helper interface automatically sets 90° rotation. */
kd_display_init(ST7701_480_800_DSI_V1, 800, 480);

/* A virtual display must specify its dimensions; the fifth argument is the frame rate and defaults to 60 when omitted. */
kd_display_init(VIRTUAL_DISPLAY_DEVICE, 1280, 720, GDMA_ROTATE_NONE, 30);
```

The above are independent initialization examples; initialize only one display device at a time. Repeated initialization returns a busy error, so call `kd_display_deinit()` first.

After successful initialization, use `kd_display_get_resolution(&width, &height)` or `kd_mpi_vo_get_resolution()` to obtain the actual display dimensions, especially when using rotation or HDMI automatic mode. The `width` and `height` arguments for physical devices are used only for the automatic rotation check described above and cannot arbitrarily change the screen mode; `fps` applies only to virtual displays. Virtual displays ignore the device rotation arguments.

### Layer Selection

Video layers and OSD layers share `k_vo_layer_id`, `k_vo_layer_attr`, and the same configuration, enable, and frame submission interfaces.

| Layer | Enumeration Value | Input Format |
| --- | --- | --- |
| Video layers 0～2 | `K_VO_LAYER_VIDEO0`、`K_VO_LAYER_VIDEO1`、`K_VO_LAYER_VIDEO2` | `PIXEL_FORMAT_YUV_SEMIPLANAR_420` (NV12) |
| OSD layers 0～3 | `K_VO_LAYER_OSD0`～`K_VO_LAYER_OSD3` | RGB, ARGB, and grayscale formats in the table below |

`K_VO_LAYER_VIDEO3` is currently unsupported. Select layers by enumeration name; the channel value for OSD0 is `4`.

Supported OSD pixel formats:

| Type | `k_pixel_format` |
| --- | --- |
| RGB565 | `PIXEL_FORMAT_RGB_565`、`PIXEL_FORMAT_BGR_565`、`PIXEL_FORMAT_RGB_565_LE`、`PIXEL_FORMAT_BGR_565_LE` |
| RGB888 | `PIXEL_FORMAT_RGB_888`、`PIXEL_FORMAT_BGR_888` |
| 32-bit with Alpha | `PIXEL_FORMAT_ARGB_8888`、`PIXEL_FORMAT_ABGR_8888`、`PIXEL_FORMAT_RGBA_8888`、`PIXEL_FORMAT_BGRA_8888` |
| 16-bit with Alpha | `PIXEL_FORMAT_ARGB_4444`、`PIXEL_FORMAT_ABGR_4444`、`PIXEL_FORMAT_ARGB_1555`、`PIXEL_FORMAT_ABGR_1555` |
| 8-bit grayscale | `PIXEL_FORMAT_RGB_MONOCHROME_8BPP` |

### Adding an OSD

For example, to overlay a 320 × 240 ARGB8888 image on video:

```c
#include "framework/kd_display.h"

k_s32 display_osd_start(void)
{
    /* Position (16, 16), global Alpha of 255. */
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

The dimensions, pixel format, and line stride of the input frame must match the actual memory layout. The layer position and display dimensions must suit the current screen. A layer's `img_size` indicates the input image dimensions, not the target scaling dimensions; scaling or format conversion should be performed upstream.

## API Reference

### Display Helper Interfaces

#### kd_display_init / kd_display_init_ex

**Description**

Selects a display device and initializes the Connector and VO device properties.

**Syntax**

```c
k_s32 kd_display_init_ex(k_connector_type type, k_u32 width, k_u32 height,
                         k_gdma_rotation_e rotate, k_u8 fps);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| type | Display device type. See the device table in the overview. | Input |
| width、height | Virtual display dimensions; the physical screen is used for automatic rotation determination. | Input |
| rotate | Device rotation. Defaults to `GDMA_ROTATE_NONE`. | Input |
| fps | Virtual display frame rate. Defaults to `60`. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-zero | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `framework/kd_display.h`
- Library file: `libframework.a`

**Notes**

`kd_display_init(...)` is a helper macro that supports 1, 3, 4, or 5 arguments. See Quick Start for examples. The physical screen mode is determined by the device type; virtual display ignores rotation. Repeated initialization returns a busy error.

#### kd_display_deinit

**Description**

Shuts down the display device, layers, and backwritting, and clears the VO device properties.

**Syntax**

```c
k_s32 kd_display_deinit(void);
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-zero | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `framework/kd_display.h`
- Library file: `libframework.a`

**Notes**

First stop upstream frame submission and unbind the system. The VB remains managed by the application.

#### kd_display_layer_configure / kd_display_layer_configure_ex

**Description**

Configures a video or OSD layer without automatically enabling the layer.

**Syntax**

```c
k_s32 kd_display_layer_configure_ex(k_vo_layer_id layer,
    k_pixel_format pixel_format, k_u32 width, k_u32 height,
    k_u32 offset_x, k_u32 offset_y, k_u8 alpha,
    k_gdma_rotation_e rotate, k_u8 rot_buf_nr, k_u8 rot_buf_bpp);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| layer | Layer ID. | Input |
| pixel_format | Input pixel format. | Input |
| width、height | Input image width and height. If either is 0, both use the current display dimensions. | Input |
| offset_x、offset_y | Display position on the screen. Both default to `0`. | Input |
| alpha | Global opacity. Defaults to `255`. | Input |
| rotate | Rotation or mirroring. Defaults to `GDMA_ROTATE_NONE`. | Input |
| rot_buf_nr、rot_buf_bpp | Rotation buffer parameters. Default to `2` and `0`, respectively, and generally do not need to be modified. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-zero | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `framework/kd_display.h`
- Library file: `libframework.a`

**Notes**

`kd_display_layer_configure(...)` must be provided with the four parameters layer, format, width, and height. The remaining parameters can be added in the order shown in the table above. Call `kd_display_layer_enable()` after configuration is complete.

#### Other Display Helper Interfaces

**Description**

The following helper interfaces call the corresponding MPI interfaces and follow the same parameter and buffer usage rules.

| Helper Interface | Purpose |
| --- | --- |
| `kd_display_get_resolution(width, height)` | Gets the current display dimensions |
| `kd_display_get_connector_info(info)` | Gets the Connector information saved during initialization |
| `kd_display_layer_set_attr(layer, attr)` / `kd_display_layer_get_attr(layer, attr)` | Sets/gets the complete layer properties |
| `kd_display_layer_enable(layer)` / `kd_display_layer_disable(layer)` | Enables/disables the layer |
| `kd_display_layer_push_frame(layer, frame)` | Submits an image frame |
| `kd_display_layer_update_position(layer, x, y)` | Updates the position |
| `kd_display_layer_update_layer_image_size(layer, width, height)` | Updates the input dimensions; the function name contains `layer` twice |
| `kd_display_layer_update_pixel_format(layer, format)` | Updates the input format |
| `kd_display_layer_update_func(layer, func)` | Updates rotation/mirroring |
| `kd_display_layer_update_alpha(layer, alpha)` | Updates the global opacity |
| `kd_display_set_layer_mix_order(order)` | Sets the blending priority |

`kd_display_control_backlight(int mode, int value)` is not currently implemented and returns failure. Use the Connector interface below when backlight control is required.

### VO Layer

#### kd_mpi_vo_set_layer_attr / kd_mpi_vo_get_layer_attr

**Description**

Sets or reads the attributes of a video layer or OSD layer.

**Syntax**

```c
k_s32 kd_mpi_vo_set_layer_attr(k_vo_layer_id layer_id, const k_vo_layer_attr *attr);
k_s32 kd_mpi_vo_get_layer_attr(k_vo_layer_id layer_id, k_vo_layer_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| layer_id | Layer ID. | Input |
| attr | Layer attributes; input for `set`, output for `get`. | Input/Output |

**Return Values**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| A value other than `0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_vo_api.h`
- Library file: `libvo.a`

**Notes**

When using a layer for the first time, configure its attributes before enabling it. Before a complete reconfiguration, stop frame submission and disable the layer.

#### kd_mpi_vo_enable_layer / kd_mpi_vo_disable_layer

**Description**

Enables or disables a specified video layer or OSD layer.

**Syntax**

```c
k_s32 kd_mpi_vo_enable_layer(k_vo_layer_id layer_id);
k_s32 kd_mpi_vo_disable_layer(k_vo_layer_id layer_id);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| layer_id | Layer ID. | Input |

**Return Values**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| A value other than `0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_vo_api.h`
- Library file: `libvo.a`

**Notes**

Stop upstream frame submission before disabling the layer; if system binding is used, unbind it first.

#### Dynamically Updating Layer Attributes

**Description**

Updates the position, input size, pixel format, rotation/mirroring, or opacity of a configured layer.

**Syntax**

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

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| layer_id | Layer ID. | Input |
| offset_x, offset_y | Display position. | Input |
| img_width, img_height | Input image width and height, not the target scaling dimensions. | Input |
| pixel_format | Input pixel format. | Input |
| func | Rotation or mirroring mode. | Input |
| alpha | Global opacity, ranging from `0` to `255`. | Input |

**Return Values**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| A value other than `0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_vo_api.h`
- Library file: `libvo.a`

**Notes**

When the size or format changes, subsequent input frames and buffer capacities must also be adjusted accordingly.

#### kd_mpi_vo_set_layer_mix_order

**Description**

Sets the layer blending priority.

**Syntax**

```c
k_s32 kd_mpi_vo_set_layer_mix_order(k_u64 mix_prio);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| mix_prio | Layer blending priority value. The default is `K_VO_DEFAULT_MIX_ORDER`. | Input |

**Return Values**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| A value other than `0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_vo_api.h`
- Library file: `libvo.a`

**Notes**

Usually, no modification is needed. When adjustment is required, use `struct vo_disp_layer_mix_priority_t`, where `layerN_sel` corresponds to the priority field of API layer N. Each field occupies 4 bits. Pass its `reg` value to this interface.

<a id="frame-lifecycle"></a>

### Frame Usage and Release

#### kd_mpi_vo_insert_frame

**Description**

Submits a frame to a configured and enabled layer.

**Syntax**

```c
k_s32 kd_mpi_vo_insert_frame(k_vo_layer_id layer_id, const k_video_frame_info* vf_info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| layer_id | Target layer ID. | Input |
| vf_info | Input frame description, including physical address, dimensions, format, stride, and pool information. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the corresponding module error code. |

**Requirements**

- Header file: `mpi_vo_api.h`
- Library file: `libvo.a`

**Notes**

After modifying an image in a cache-mapped buffer on the CPU, `kd_mpi_sys_mmz_flush_cache()` should be called first. VO reads images asynchronously, and a new input frame may replace a pending frame. A successful submission does not mean that the frame has been displayed or that the memory is writable. The application must retain the VB block for reuse and must not modify or release its reference until VO has released it.

#### kd_mpi_vo_wait_frame_release

**Description**

Waits until the specified layer no longer holds the frame, including any pending frame. Used when the application manages and reuses input buffers itself.

**Syntax**

```c
k_s32 kd_mpi_vo_wait_frame_release(k_vo_layer_id layer_id, const k_video_frame_info* frame, k_s32 timeout_ms);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| layer_id | ID of the layer to check. | Input |
| frame | Frame to check. The VB block must be retained during the wait. | Input |
| timeout_ms | `0` checks only, `-1` waits indefinitely, and a positive value specifies a timeout in milliseconds, including time spent waiting for other VO operations. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | The specified layer has released the frame. |
| `-1` | Failure, with `errno` set to one of `EBUSY`, `ETIMEDOUT`, `EINTR`, `EINVAL`, `ENODEV`, or `EIO`. |

**Requirements**

- Header file: `mpi_vo_api.h`
- Library file: `libvo.a`

**Notes**

The block must not be resubmitted concurrently during the wait. This interface checks only the specified layer and does not check other layers or modules. A continuously displayed frame may remain held indefinitely; submit a replacement frame or close the layer first. If the wait fails, do not reuse or release the block. Finite timeouts are subject to RT-Thread tick precision and timer range limitations, and scheduling may delay the return.

### Connector

Applications using `kd_display_init()` do not need to manage the Connector repeatedly.

#### Device Lifecycle

**Description**

Query, open, initialize, deinitialize, and close a display device.

**Syntax**

```c
k_s32 kd_mpi_get_connector_info(k_connector_type connector_type,
                              k_connector_info *connector_info);
k_s32 kd_mpi_connector_open(const char *connector_name);
k_s32 kd_mpi_connector_init(k_s32 fd, k_connector_info info);
k_s32 kd_mpi_connector_deinit(k_s32 fd);
k_s32 kd_mpi_connector_close(k_s32 fd);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| connector_type | Display device type. | Input |
| connector_info | Queried device information. | Output |
| connector_name | Device name in the query result. | Input |
| fd | Handle returned by `open()`. | Input |
| info | Device information obtained from the query. | Input |

**Return Values**

| Interface | Success | Failure |
| --- | --- | --- |
| `open` | Non-negative file descriptor. | `-1`. |
| Other interfaces | `0`. | Non-`0`. |

**Requirements**

- Header file: `mpi_connector_api.h`
- Library file: `libconnector.a`

**Notes**

Call the interfaces in the order of obtaining information, opening, and initializing. When finished, deinitialize first and then close the handle. `close()` only closes the handle and does not replace `deinit()`.

#### Backlight and Device ID

**Description**

Control the backlight, query the screen device ID, or use the compatible power interface.

**Syntax**

```c
k_s32 kd_mpi_connector_set_backlight(k_s32 fd, k_connector_backlight_attr attr);
k_s32 kd_mpi_connector_id_get(k_s32 fd, k_u32 *id);
k_s32 kd_mpi_connector_power_set(k_s32 fd, k_bool on);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Opened Connector handle. | Input |
| attr | Backlight mode and duty cycle; see the data type. | Input |
| id | Queried device ID. | Output |
| on | Compatible interface: `K_TRUE` turns on the backlight, and `K_FALSE` completely shuts down the Connector. | Input |

**Return Values**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_connector_api.h`
- Library file: `libconnector.a`

**Notes**

Use `set_backlight()` when only turning off the backlight. Device initialization is completed by `connector_init()`. Support for backlight control and ID queries depends on the specific driver.

### VO Device

#### Device Attributes and Resolution

**Description**

Sets, reads, or clears device-level rotation attributes and queries the actual display dimensions.

**Syntax**

```c
k_s32 kd_mpi_vo_set_dev_attr(const k_vo_dev_attr *attr);
k_s32 kd_mpi_vo_get_dev_attr(k_vo_dev_attr *attr);
k_s32 kd_mpi_vo_clr_dev_attr(void);
k_s32 kd_mpi_vo_get_resolution(k_vo_size *resolution);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| attr | Device attributes; `set` takes this as input, while `get` outputs it. | Input/Output |
| resolution | Current display width and height. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_vo_api.h`
- Library file: `libvo.a`

**Notes**

When initializing using the display helper interface, the device attributes have already been set internally.

### Writeback (WBC)

Writeback writes the composited display result back to memory for screenshots or virtual displays. No configuration is required for normal display. SPI-type drivers may already use WBC internally, so concurrent access should be avoided.

#### Writeback Configuration and Switches

**Description**

Configures the writeback buffer, enables/disables writeback, and queries the running status.

**Syntax**

```c
k_s32 kd_mpi_vo_set_wbc_attr(k_vo_wbc_attr *attr);
k_s32 kd_mpi_vo_enable_wbc(void);
k_s32 kd_mpi_vo_disable_wbc(void);
k_s32 kd_mpi_vo_get_stats(k_bool *is_running);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| attr | Number of writeback buffer blocks. See `k_vo_wbc_attr`. | Input |
| is_running | Running status. | Output |

**Return Values**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the corresponding module error codes. |

**Requirements**

- Header file: `mpi_vo_api.h`
- Library file: `libvo.a`

**Notes**

Configure first, then enable. By default, `3` blocks are used. The usage of retaining the previous frame before obtaining the next frame requires at least `3` blocks.

#### kd_mpi_wbc_dump_frame / kd_mpi_wbc_dump_release

**Description**

Obtains or releases a writeback frame.

**Syntax**

```c
k_s32 kd_mpi_wbc_dump_frame(k_video_frame_info *vf_info, k_u32 timeout_ms);
k_s32 kd_mpi_wbc_dump_release(const k_video_frame_info *vf_info);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| vf_info | `dump_frame` outputs frame information, while `dump_release` takes the frame to be released as input. | Input/Output |
| timeout_ms | Wait time for obtaining a frame, in milliseconds. | Input |

**Return Values**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the corresponding module error codes. |

**Requirements**

- Header file: `mpi_vo_api.h`
- Library file: `libvo.a`

**Notes**

Process images according to the returned dimensions, pixel format, and stride. Every successfully obtained frame must be released in pairs. Before the CPU reads an image written by the hardware through a cache mapping, call `kd_mpi_sys_mmz_invalidate_cache()`.

#### Writeback Helper Interfaces

**Description**

`framework/kd_display.h` provides the following wrappers. Their parameters and return values are consistent with the corresponding MPI interfaces:

| Helper Interface | Purpose |
| --- | --- |
| `kd_display_wbc_configure()` / `kd_display_wbc_configure(blk_cnt)` | Configures the number of buffer blocks. The default is `3`. |
| `kd_display_wbc_set_attr(attr)` | Sets the writeback attributes. |
| `kd_display_wbc_enable()` / `kd_display_wbc_disable()` | Enables/disables writeback. |
| `kd_display_wbc_stats(is_running)` | Queries the running status. |
| `kd_display_wbc_dump_frame(frame)` / `kd_display_wbc_dump_frame(frame, timeout_ms)` | Obtains a frame. The default wait time is `1000 ms`. |
| `kd_display_wbc_release_frame(frame)` | Releases a frame. |

## Data Types

### k_vo_layer_attr

**Description**

Layer attributes shared by the video layer and OSD layer.

**Syntax**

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

**Members**

| Member Name | Description |
| --- | --- |
| `layer_id` | Layer ID consistent with the interface parameter |
| `position.x`、`position.y` | Display position, in pixels |
| `img_size.width`、`img_size.height` | Width and height of the input image |
| `pixel_format` | Input pixel format; see Layer Selection |
| `func` | Rotation or mirroring mode; defaults to `GDMA_ROTATE_NONE` |
| `global_alpha` | `0` is fully transparent and `255` is opaque; it must be explicitly set after zero initialization |
| `rot_buf_nr` | Number of internal rotation buffer blocks; `0` uses the default value of `2`; usually keep the default |
| `rot_buf_bpp` | Bytes per pixel in the rotation buffer; `0` is calculated automatically; reserve `4` when dynamic switching to a larger pixel format is required |

Rotation and mirroring are performed internally by VO using GDMA, and the application does not need to create a separate DMA channel. The modes are defined in `k_gsdma_comm.h`: `GDMA_ROTATE_NONE`、`GDMA_ROTATE_DEGREE_0/90/180/270`、`GDMA_ROTATE_MIRROR_HOR`、`GDMA_ROTATE_MIRROR_VER`. Input frames may be discarded when the rotation cache is insufficient; a successful submission does not guarantee that every frame will be displayed.

### Device, Size, and Writeback Attributes

**Syntax**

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

**Members**

| Member Name | Description |
| --- | --- |
| `dev_rot_flg` | Device-level rotation. |
| `width`、`height` | Width and height, in pixels. |
| `blk_cnt` | Number of writeback buffer blocks; `0` uses the default value of `3`. |

### Connector Attributes

**Members**

| Type | Fields and Description |
| --- | --- |
| `k_connector_info` | `connector_name[32]`、`type`、`timing`、`bg_color`. Physical devices generally use query results; for virtual displays, fill in `timing.hactive`、`timing.vactive` and pass the frame rate through `timing.pclk_khz`. `resolution` is a compatibility alias for `timing`. |
| `k_connector_backlight_attr` | `mode` can be `K_CONNECTOR_BL_MODE_OFF`、`K_CONNECTOR_BL_MODE_ON`、`K_CONNECTOR_BL_MODE_PWM`; the effective behavior of `duty` depends on the driver, and some screens only support on/off. |

## Migrating from the Legacy API

| Legacy usage | Current usage |
| --- | --- |
| Configure the application's PHY, DSI, and screen timing | `kd_display_init()`, or initialize the device through Connector |
| Configure video layer and OSD layer properties separately | `k_vo_layer_attr` + `kd_mpi_vo_set_layer_attr()` |
| Enable/disable the video layer and OSD layer separately | `kd_mpi_vo_enable_layer()` / `kd_mpi_vo_disable_layer()` |
| `kd_mpi_vo_chn_insert_frame()` | `kd_mpi_vo_insert_frame()` |
| Use an OSD index plus a fixed offset as the channel | Directly use `K_VO_LAYER_OSD0`–`K_VO_LAYER_OSD3` |
| Legacy VO dump interface | `kd_mpi_wbc_dump_frame()` / `kd_mpi_wbc_dump_release()` |

New code uses the device macros and unified layer enumeration in `k_connector_comm.h`. The legacy `k_vo_layer` and `k_vo_osd` have been marked as deprecated.
