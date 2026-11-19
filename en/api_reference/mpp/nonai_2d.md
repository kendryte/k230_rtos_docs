# Image Format Conversion (NonAI 2D) API Reference

## Overview

nonai 2D hardware can implement OSD, frame drawing, and CSC functions. This document describes only the CSC function. The OSD and frame drawing functions have not yet been implemented in the APIs described in this document, but they may be added in the future if required.

The VENC module uses nonai 2D hardware to overlay OSD and frames on encoded images. It can only be used with encoded images and cannot be used independently. See sections 1.2.1.4 and 2.1.14 ~ 2.1.29 of the *K230_Video Codec API Reference*.

### Functional Description

Implements mutual conversion between RGB and YUV. It serves as an MPP module and can participate in system binding functionality. When not bound, it can perform single-frame processing.

The following image formats are supported for mutual conversion:

PIXEL_FORMAT_YUV_SEMIPLANAR_420

PIXEL_FORMAT_YVU_PLANAR_420

PIXEL_FORMAT_YUV_PACKAGE_444

PIXEL_FORMAT_YVU_PLANAR_444

PIXEL_FORMAT_RGB_565

PIXEL_FORMAT_RGB_888

PIXEL_FORMAT_RGB_888_PLANAR

Code example:

```c
k_nonai_2d_chn_attr attr_2d;
k_video_frame_info input;
k_video_frame_info output;
int ch = 0;

attr_2d.mode = K_NONAI_2D_CALC_MODE_CSC;
attr_2d.dst_fmt = PIXEL_FORMAT_YUV_SEMIPLANAR_420;
kd_mpi_nonai_2d_create_chn(ch, &attr_2d);
kd_mpi_nonai_2d_start_chn(ch);

input.v_frame.pixel_format = PIXEL_FORMAT_RGB_888;
kd_mpi_nonai_2d_send_frame(ch, &input, 1000);
kd_mpi_nonai_2d_get_frame(ch, &output, 1000);

kd_mpi_nonai_2d_release_frame(ch, &output);
kd_mpi_nonai_2d_stop_chn(ch);
kd_mpi_nonai_2d_destroy_chn(ch);
```

## API Reference

- [kd_mpi_nonai_2d_request_chn](#kd_mpi_nonai_2d_request_chn)
- [kd_mpi_nonai_2d_release_chn](#kd_mpi_nonai_2d_release_chn)
- [kd_mpi_nonai_2d_attach_vb_pool](#kd_mpi_nonai_2d_attach_vb_pool)
- [kd_mpi_nonai_2d_detach_vb_pool](#kd_mpi_nonai_2d_detach_vb_pool)
- [kd_mpi_nonai_2d_create_chn](#kd_mpi_nonai_2d_create_chn)
- [kd_mpi_nonai_2d_destroy_chn](#kd_mpi_nonai_2d_destroy_chn)
- [kd_mpi_nonai_2d_start_chn](#kd_mpi_nonai_2d_start_chn)
- [kd_mpi_nonai_2d_stop_chn](#kd_mpi_nonai_2d_stop_chn)
- [kd_mpi_nonai_2d_get_frame](#kd_mpi_nonai_2d_get_frame)
- [kd_mpi_nonai_2d_release_frame](#kd_mpi_nonai_2d_release_frame)
- [kd_mpi_nonai_2d_send_frame](#kd_mpi_nonai_2d_send_frame)

### kd_mpi_nonai_2d_request_chn

**Description**

Requests an idle 2D channel.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_request_chn(k_u32* chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Outputs the requested idle channel number. Value range: [0, K_NONAI_2D_MAX_CHN_NUMS]. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_nonai_2d_comm.h`
- Library file: `libnonai_2d.a`

**Notes**

- If chn_num is a null pointer, K_ERR_NONAI_2D_NULL_PTR is returned.
- If no idle channel is available, K_ERR_NONAI_2D_NOBUF or the corresponding no-resource error code is returned.
- The requested channel must be initialized with kd_mpi_nonai_2d_create_chn before use.

**Related Topics**

kd_mpi_nonai_2d_release_chn、kd_mpi_nonai_2d_create_chn

### kd_mpi_nonai_2d_release_chn

**Description**

Releases a requested 2D channel.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_release_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number to release. Value range: [0, K_NONAI_2D_MAX_CHN_NUMS]. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_nonai_2d_comm.h`
- Library file: `libnonai_2d.a`

**Notes**

- If the channel number is outside the valid range, K_ERR_NONAI_2D_INVALID_CHNID is returned.
- If the channel has not been requested or has already been released, K_ERR_NONAI_2D_UNEXIST is returned.
- Before releasing a channel, ensure that it has been stopped (kd_mpi_nonai_2d_stop_chn) and destroyed (kd_mpi_nonai_2d_destroy_chn); otherwise, an operation-not-permitted error is returned.

**Related Topics**

kd_mpi_nonai_2d_request_chn、kd_mpi_nonai_2d_destroy_chn

### kd_mpi_nonai_2d_attach_vb_pool

**Description**

Binds a VB (Video Buffer) pool to the specified 2D channel.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_attach_vb_pool(k_u32 chn_num, k_u32 pool_id);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0, K_NONAI_2D_MAX_CHN_NUMS]. | Input |
| pool_id | VB pool ID. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_nonai_2d_comm.h`
- Library file: `libnonai_2d.a`

**Notes**

- It can be set on the fly
- If the channel number is invalid, K_ERR_NONAI_2D_INVALID_CHNID is returned.
- If the channel has not been created, K_ERR_NONAI_2D_UNEXIST is returned.
- If the VB pool ID is invalid, K_ERR_NONAI_2D_ILLEGAL_PARAM is returned.
- A channel can be bound to only one VB pool at a time. Rebinding overwrites the original binding.

**Related Topics**

kd_mpi_nonai_2d_detach_vb_pool

### kd_mpi_nonai_2d_detach_vb_pool

**Description**

Removes the binding between the specified 2D channel and the VB pool.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_detach_vb_pool(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0, K_NONAI_2D_MAX_CHN_NUMS]. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_nonai_2d_comm.h`
- Library file: `libnonai_2d.a`

**Notes**

- It can be set on the fly
- If the channel number is invalid, K_ERR_NONAI_2D_INVALID_CHNID is returned.
- If the channel has not been created, K_ERR_NONAI_2D_UNEXIST is returned.
- If the channel is not bound to any VB pool, success is still returned (no error).

**Related Topics**

kd_mpi_nonai_2d_attach_vb_pool

### kd_mpi_nonai_2d_create_chn

**Description**

Creates a channel.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_create_chn(k_u32 chn_num, k_nonai_2d_chn_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0, K_NONAI_2D_MAX_CHN_NUMS]. | Input |
| attr | Channel attribute pointer. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_nonai_2d_comm.h`
- Library file: `libnonai_2d.a`

### kd_mpi_nonai_2d_destroy_chn

**Description**

Destroys a channel.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_destroy_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0, K_NONAI_2D_MAX_CHN_NUMS]. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_nonai_2d_comm.h`
- Library file: `libnonai_2d.a`

**Notes**

- Before destruction, kd_mpi_nonai_2d_stop_chn must be called to stop receiving images; otherwise, failure is returned.

### kd_mpi_nonai_2d_start_chn

**Description**

Starts receiving input images.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_start_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0, K_NONAI_2D_MAX_CHN_NUMS]. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_nonai_2d_comm.h`
- Library file: `libnonai_2d.a`

**Notes**

- If the channel has not been created, failure K_ERR_NONAI_2D_UNEXIST is returned.
- If the channel has already started receiving images, calling this interface again to specify the number of frames to receive before image reception has stopped returns operation not permitted.
- Frame processing begins only after reception is enabled.

### kd_mpi_nonai_2d_stop_chn

**Description**

Stops receiving input images.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_stop_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0, K_NONAI_2D_MAX_CHN_NUMS]. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_nonai_2d_comm.h`
- Library file: `libnonai_2d.a`

**Notes**

- If the channel has not been created, failure is returned.
- This interface does not check whether image reception is currently stopped; repeated calls to stop reception are allowed without returning an error.
- This interface is used to stop receiving images and must be called before destroying or resetting a channel.
- Calling this interface only stops the reception of raw data; the frame buffer is not cleared.

### kd_mpi_nonai_2d_get_frame

**Description**

Gets a processed image.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_get_frame(k_u32 chn_num, k_video_frame_info *frame, k_s32 milli_sec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0, K_NONAI_2D_MAX_CHN_NUMS]. | Input |
| frame | Image structure pointer. | Output |
| milli_sec | Image acquisition timeout. Value range: [-1, +∞] -1: blocking. 0: non-blocking. Greater than 0: timeout duration | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_nonai_2d_comm.h`
- Library file: `libnonai_2d.a`

**Notes**

- If the channel has not been created, failure is returned.
- If frame is null, K_ERR_NONAI_2D_NULL_PTR is returned.
- If milli_sec is less than -1, K_ERR_NONAI_2D_ILLEGAL_PARAM is returned.

### kd_mpi_nonai_2d_release_frame

**Description**

Releases an image buffer.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_release_frame(k_u32 chn_num, k_video_frame_info *frame);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0, K_NONAI_2D_MAX_CHN_NUMS]. | Input |
| frame | Image structure pointer. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_nonai_2d_comm.h`
- Library file: `libnonai_2d.a`

**Notes**

- If the channel has not been created, error code K_ERR_NONAI_2D_UNEXIST is returned.
- If frame is null, error code K_ERR_NONAI_2D_NULL_PTR is returned.

### kd_mpi_nonai_2d_send_frame

**Description**

Allows the user to send a raw image for 2D computation.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_send_frame(k_u32 chn_num, k_video_frame_info *frame, k_s32 milli_sec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0, K_NONAI_2D_MAX_CHN_NUMS]. | Input |
| frame | Raw image information structure pointer. Refer to the "K230 System Control API Reference". | Input |
| milli_sec | Image sending timeout. Value range: [-1,+∞] -1: blocking. 0: non-blocking. > 0: timeout duration. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_nonai_2d_comm.h`
- Library file: `libnonai_2d.a`

**Notes**

- This interface allows the user to send an image to a channel.
- If milli_sec is less than -1, K_ERR_NONAI_2D_ILLEGAL_PARAM is returned.
- When calling this interface to send an image, the user must ensure that the channel has been created and has started receiving input images.

### kd_mpi_nonai_2d_close

**Description**

Closes the user-space device handle for nonai 2D.

**Syntax**

```c
k_s32 kd_mpi_nonai_2d_close();
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header files: `mpi_nonai_2d_api.h`
- Library file: `libnonai_2d.a`

**Notes**

Release the acquired output frames, stop and destroy the channels, and then close the device.

## Data Types

The data types related to this functional module are defined as follows:

### K_NONAI_2D_MAX_CHN_NUMS

**Description**

Defines the maximum number of channels.

**Syntax**

```c
#define K_NONAI_2D_MAX_CHN_NUMS  24
```

### k_nonai_2d_calc_mode

**Description**

Defines the 2D calculation mode.

**Syntax**

```text
typedef enum
{
​     K_NONAI_2D_CALC_MODE_CSC = 0,    /* Color space conversion */
​     K_NONAI_2D_CALC_MODE_OSD,      /* On Screen Display */
​     K_NONAI_2D_CALC_MODE_BORDER,     /* Draw border */
​     K_NONAI_2D_CALC_MODE_OSD_BORDER,   /* OSD first, then draw border */
​     K_NONAI_2D_CALC_MODE_BUTT
} k_nonai_2d_calc_mode;
```

**Members**

| Member Name | Description |
| --- | --- |
| mode | 2D calculation mode |

**Notes**

Currently, only the CSC mode is supported. Other modes have not yet been implemented.

### k_nonai_2d_chn_attr

**Description**

Defines channel attributes.

**Syntax**

```text
typedef struct
{
​      k_pixel_format dst_fmt;     /* Format of output image */
​      k_nonai_2d_calc_mode mode;
} k_nonai_2d_chn_attr;
```

**Members**

| Member Name | Description |
| --- | --- |
| dst_fmt | Format of the output image. See Section 1.2 |
| mode | 2D calculation mode. See Section 3.2 |

### k_nonai_2d_color_gamut

**Description**

Defines the color type for CSC. The default is BT601.

**Syntax**

```text
typedef enum
{
​     NONAI_2D_COLOR_GAMUT_BT601 = 0,
​     NONAI_2D_COLOR_GAMUT_BT709,
​     NONAI_2D_COLOR_GAMUT_BT2020,
​     NONAI_2D_COLOR_GAMUT_BUTT
} k_nonai_2d_color_gamut;
```

<a id="error-code"></a>

## Error Codes

Table 41  API Error Codes

| Error Code | Macro Definition | Description |
| --- | --- | --- |
| 0xa0188001 | K_ERR_NONAI_2D_INVALID_DEVID | The device ID is outside the valid range |
| 0xa0188002 | K_ERR_NONAI_2D_INVALID_CHNID | The channel ID is outside the valid range |
| 0xa0188003 | K_ERR_NONAI_2D_ILLEGAL_PARAM | The parameter is outside the valid range |
| 0xa0188004 | K_ERR_NONAI_2D_EXIST | An attempt was made to request or create a device, channel, or resource that already exists |
| 0xa0188005 | K_ERR_NONAI_2D_UNEXIST | An attempt was made to use or destroy a device, channel, or resource that does not exist |
| 0xa0188006 | K_ERR_NONAI_2D_NULL_PTR | A null pointer exists among the function parameters |
| 0xa0188007 | K_ERR_NONAI_2D_NOT_CONFIG | The configuration was not completed before use |
| 0xa0188008 | K_ERR_NONAI_2D_NOT_SUPPORT | The parameter or function is not supported |
| 0xa0188009 | K_ERR_NONAI_2D_NOT_PERM | The operation is not permitted, such as an attempt to modify static configuration parameters |
| 0xa018800c | K_ERR_NONAI_2D_NOMEM | Memory allocation failed, such as insufficient system memory |
| 0xa018800d | K_ERR_NONAI_2D_NOBUF | Buffer allocation failed, such as the requested data buffer being too large |
| 0xa018800e | K_ERR_NONAI_2D_BUF_EMPTY | There is no data in the buffer |
| 0xa018800f | K_ERR_NONAI_2D_BUF_FULL | The buffer is full of data |
| 0xa0188010 | K_ERR_NONAI_2D_NOTREADY | The system has not been initialized or the corresponding module has not been loaded |
| 0xa0188011 | K_ERR_NONAI_2D_BADADDR | The address is outside the valid range |
| 0xa0188012 | K_ERR_NONAI_2D_BUSY | The NONAI_2D system is busy |
