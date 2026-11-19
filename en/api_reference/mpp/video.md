# Video Codec (VENC/VDEC) API Reference

## Overview

The video codec module provides powerful capabilities for H.264, H.265, and JPEG encoding and decoding. The VENC module handles both 2D operations and encoding, which can be enabled simultaneously or operated independently. The VDEC module focuses on decoding.
It should be noted that VENC, VENC + 2D, and VDEC support system binding, but system binding is not supported when 2D operates independently.

### Feature Description

#### Video Encoding Module

![encode flow](https://download.kendryte.com/developer/pictures/9f7f41ea96a97ae9bf514535f6af1622.jpeg)

A typical video encoding process consists of several key steps, such as receiving input images, masking and overwriting image content, encoding images, and outputting the final bitstream.

The encoding module mainly consists of a VENC receive channel, encoding channels, a 2D receive channel, and a 2D operation module. For detailed encoding capabilities and 2D operation capabilities, see the table below.

In the encoding data flow diagram, the path indicated by the green arrow represents 2D operation alone; the path indicated by the blue arrow represents encoding operation alone; and the path indicated by the purple arrow represents performing 2D operation first, followed by encoding.

| | H264 | HEVC | JPEG |
| --- | --- | --- | --- |
| Input Format | YUV420 NV12 8bit, ARGB8888, BGRA8888 | YUV420 NV12 8bit, ARGB8888, BGRA8888 | YUV420 NV12 8bit, YUV422 UYVY 8bit, ARGB8888, BGRA8888 |
| Output Format | YUV420 H.264 Baseline Profile(BP) ; H.264 Main Profile(MP) ; H.264 High Profile(HP);  H.264 High 10 Profile(HP) | YUV420 HEVC (H.265) Main ; HEVC (H.265) Main 10 Profile | YUV420 and YUV422 JPEG baseline sequential |
| Maximum Resolution | 3840x2160 | 3840x2160 | 8192x8192 |
| Minimum Resolution | 128x64 | 128x64 | 128x64 |
| Bitrate Control Mode | CBR/VBR/FIXQP | CBR/VBR/FIXQP | FIXQP |
| GOP | I/P frames | I/P frames | - |
| Encoding Channels | 4 channels | 4 channels | 4 channels |

**Notes**

H264/HEVC/JPEG share 4 channels.

| video Input Format | video Output Format | Overlay Data Format | Maximum Resolution |
| --- | --- | --- | --- |
| I420/NV12/ARGB8888/BGRA8888 | Same as input format | ARGB8888/ARGB4444/ARGB1555 | 3840x2160 |

##### Encoding Channel

An encoding channel serves as a basic container for storing various user settings for encoding channels and managing various internal resources of encoding channels. It primarily performs image overlay and encoding. The 2D module implements image overlay operations, while the encoder module implements image encoding. These two modules can be used independently or work together.

![encode channel](https://download.kendryte.com/developer/pictures/d8ea12750bef3150afebf98c8a4563fd.jpeg)

##### Bitrate Control

The primary function of the bitrate controller is to precisely control the encoding bitrate.

From an information theory perspective, image compression ratio and compressed image quality are inversely proportional. In other words, the lower the image compression ratio, the higher the compressed image quality; conversely, the higher the image compression ratio, the lower the compressed image quality. When the scene changes, pursuing stable image quality results in significant fluctuations in encoding bitrate; pursuing stable encoding bitrate, on the other hand, results in significant fluctuations in image quality. H264/H265 encoding supports three bitrate control modes: CBR, VBR, and FIXQP, while MJPEG supports only FIXQP mode.

- CBR: (Constant Bit Rate) fixed bit rate. That is, the encoding bitrate is kept stable during the bitrate statistics interval.
- VBR: ( Variable Bit Rate) variable bit rate, which allows the encoding bitrate to fluctuate during the bitrate statistics interval, thereby ensuring stable encoded image quality.
- FIXQP: fixed QP value. During the bitrate statistics interval, all macroblock QP values in the encoded image are identical, using the user-specified image QP value.

##### GOP Structure

This module supports only I-frames and P-frames

##### 2D Operations

The 2D operation module can perform OSD overlays on image data. The OSD mode supports overlay of 8 region images, with no overlap between regions. Supported OSD formats are: ARGB4444/ARGB1555/ARGB8888.

<a id="venc-2d-conversion-coefficients"></a>

###### Calculation of 2D Conversion Coefficients

During OSD overlay operations, if the input video format is YUV, the OSD layer requires RGB to YUV conversion. A set of default conversion coefficients is available in kernel mode. If users need to customize a set of 12-bit conversion coefficients, they can obtain them using the RGB to YUV conversion formula.

The known RGB to YUV conversion formula is as follows:

![osd formula](https://download.kendryte.com/developer/pictures/osd_formula.png)

The specific calculation method is: multiply the coefficients in the 3\*3 matrix by 256 and round to the nearest integer to obtain the corresponding conversion coefficients. The values in the 3\*1 matrix are the corresponding conversion coefficients.

Taking BT709 LIMITED as an example, the RGB-\>YUV conversion formula is:

Y = 0.1826\*R + 0.6142\*G + 0.0620\*B + 16

U = -0.1007\*R - 0.3385\*G + 0.4392\*B + 128

V = 0.4392\*R - 0.3990\*G - 0.0402\*B + 128

Thus, the conversion coefficients are: { 47, 157, 16, 16, -26, -86, 112, 128, 112, -102, -10, 128 }

###### Configuration of 2D Conversion Coefficients

2D conversion coefficients can be configured through the user-defined coefficient interface [kd_mpi_venc_set_2d_custom_coef](#kd_mpi_venc_set_2d_custom_coef) and the color gamut configuration interface [kd_mpi_venc_set_2d_color_gamut](#kd_mpi_venc_set_2d_color_gamut). Users only need to select one of these interfaces for configuration. If neither interface is called before operations begin, default coefficients are used for color gamut conversion. Select either interface for configuration. If neither interface is called before operations begin, default coefficients are used for color gamut conversion.

##### Restrictions

The encoding operation has the following restrictions:

1. If the input data format is YUV420, the physical starting address of the image data for each of the Y, U, and V components must be 4k aligned.
1. If the input data format is NV12, the physical starting addresses of the Y and UV image data must be 4k aligned.

The 2D operation has the following restrictions:

1. The physical starting addresses of the source and destination images in ddr must be 8byte aligned.
1. The dimensions of supported images, osd, and boxes must be even.
1. The src and dst addresses of the video data in overlay and frame-drawing operations must be identical.

The decoding operation has the following restriction: the physical starting address of the input data for each frame must be 4k aligned.

##### Typical Encoding Application Examples

![venc sample flow](https://download.kendryte.com/developer/pictures/e57bfe4e5657980663f22e7cdef1f182.jpeg)

#### Video Decoding Module

| | H264 | HEVC | JPEG |
| :-- | :-- | :-- | :-- |
| Input Format | H.264 Baseline;H.264 Main;H.264 High;H.264 High10;Supports interlaced stream | HEVC (H.265) Main/Main10 | JPEG, baseline sequential |
| Output Format | YUV420 NV12 | YUV420 NV12 | YUV422 UYVY, YUV420 NV12 |
| Decoding Channels | 4 channels | 4 channels | 4 channels |

**Notes**

H264/HEVC/JPEG share 4 channels.

VDEC supports streaming transmission:

- Streaming transmission ( K_VDEC_SEND_MODE_STREAM): The user can send a bitstream of any length to the decoder each time, and the decoder internally completes the process of identifying the end of a frame bitstream. It should be noted that, for H.264/H.265, the end of the current frame bitstream can only be identified after receiving the next frame bitstream. Therefore, in this transmission mode, when inputting one frame of an H.264/H.265 bitstream, you cannot expect image decoding to begin immediately.

##### Example of a Typical Decoding Application

![vdec sample flow](https://download.kendryte.com/developer/pictures/e49f8a05613f3b2524e3dc075009146e.jpeg)

## API Reference

### Video Encoding

This functional module provides the following APIs:

- [kd_mpi_venc_request_chn](#kd_mpi_venc_request_chn): Requests an encoding channel.
- [kd_mpi_venc_release_chn](#kd_mpi_venc_release_chn): Releases an encoding channel.
- [kd_mpi_venc_attach_vb_pool](#kd_mpi_venc_attach_vb_pool): Binds a VB pool to an encoding channel.
- [kd_mpi_venc_detach_vb_pool](#kd_mpi_venc_detach_vb_pool): Removes the VB pool binding from an encoding channel.
- [kd_mpi_venc_create_chn](#kd_mpi_venc_create_chn): Creates an encoding channel.
- [kd_mpi_venc_destroy_chn](#kd_mpi_venc_destroy_chn): Destroys an encoding channel.
- [kd_mpi_venc_start_chn](#kd_mpi_venc_start_chn): Starts an encoding channel to receive input images.
- [kd_mpi_venc_stop_chn](#kd_mpi_venc_stop_chn): Stops an encoding channel from receiving input images.
- [kd_mpi_venc_query_status](#kd_mpi_venc_query_status): Queries the status of an encoding channel.
- [kd_mpi_venc_get_stream](#kd_mpi_venc_get_stream): Obtains an encoded stream.
- [kd_mpi_venc_release_stream](#kd_mpi_venc_release_stream): Releases a stream buffer.
- [kd_mpi_venc_send_frame](#kd_mpi_venc_send_frame): Supports sending raw images for encoding by the user.
- [kd_mpi_venc_set_rotation](#kd_mpi_venc_set_rotation): Sets the rotation angle of encoded images.
- [kd_mpi_venc_get_rotation](#kd_mpi_venc_get_rotation): Obtains the rotation angle of encoded images.
- [kd_mpi_venc_set_mirror](#kd_mpi_venc_set_mirror): Sets the rotation angle of encoded images.
- [kd_mpi_venc_get_mirror](#kd_mpi_venc_get_mirror): Obtains the mirroring mode of encoded images.
- [kd_mpi_venc_enable_idr](#kd_mpi_venc_enable_idr): Enables IDR frames, which are generated according to the GOP interval.
- [kd_mpi_venc_set_2d_mode](#kd_mpi_venc_set_2d_mode): Sets the 2D computation mode.
- [kd_mpi_venc_get_2d_mode](#kd_mpi_venc_get_2d_mode): Obtains the 2D computation mode.
- [kd_mpi_venc_set_2d_osd_param](#kd_mpi_venc_set_2d_osd_param): Sets the region attributes of the OSD in 2D computations.
- [kd_mpi_venc_get_2d_osd_param](#kd_mpi_venc_get_2d_osd_param): Obtains the region attributes of the OSD at the specified index in 2D computations.
- [kd_mpi_venc_set_2d_border_param](#kd_mpi_venc_set_2d_border_param): Sets the border attributes in 2D computations.
- [kd_mpi_venc_get_2d_border_param](#kd_mpi_venc_get_2d_border_param): Obtains the border attributes in 2D computations.
- [kd_mpi_venc_set_2d_custom_coef](#kd_mpi_venc_set_2d_custom_coef): Sets the image format conversion coefficients in 2D computations.
- [kd_mpi_venc_get_2d_custom_coef](#kd_mpi_venc_get_2d_custom_coef): Obtains the image format conversion coefficients in 2D computations.
- [kd_mpi_venc_set_2d_color_gamut](#kd_mpi_venc_set_2d_color_gamut): Sets the color gamut of 2D computations.
- [kd_mpi_venc_get_2d_color_gamut](#kd_mpi_venc_get_2d_color_gamut): Obtains the color gamut of 2D computations
- [kd_mpi_venc_attach_2d](#kd_mpi_venc_attach_2d): Associates a 2D computation with venc.
- [kd_mpi_venc_detach_2d](#kd_mpi_venc_detach_2d): Separates a 2D computation from venc.
- [kd_mpi_venc_send_2d_frame](#kd_mpi_venc_send_2d_frame): Sends one frame of data to the 2D module.
- [kd_mpi_venc_get_2d_frame](#kd_mpi_venc_get_2d_frame): Obtains the 2D computation result.
- [kd_mpi_venc_start_2d_chn](#kd_mpi_venc_start_2d_chn): Starts a 2D channel to receive input images.
- [kd_mpi_venc_stop_2d_chn](#kd_mpi_venc_stop_2d_chn): Stops a 2D channel from receiving input images.
- [kd_mpi_venc_request_idr](#kd_mpi_venc_request_idr): Requests an IDR frame, which is generated immediately after the call.
- [kd_mpi_venc_set_h265_sao](#kd_mpi_venc_set_h265_sao): Sets the Sao attributes of an H.265 channel.
- [kd_mpi_venc_get_h265_sao](#kd_mpi_venc_get_h265_sao): Obtains the Sao attributes of an H.265 channel.
- [kd_mpi_venc_set_dblk](#kd_mpi_venc_set_dblk): Sets Deblocking enablement for a protocol encoding channel.
- [kd_mpi_venc_get_dblk](#kd_mpi_venc_get_dblk): Obtains the Deblocking status of a protocol encoding channel.
- [kd_mpi_venc_set_intbuf_size](#kd_mpi_venc_set_intbuf_size): Sets the VENC internal buffer size.
- [kd_mpi_venc_get_2d_csc_param](#kd_mpi_venc_get_2d_csc_param): Obtains the 2D CSC parameters.
- [kd_mpi_venc_set_h264_entropy](#kd_mpi_venc_set_h264_entropy): Sets the entropy coding mode of an H.264 protocol encoding channel.
- [kd_mpi_venc_get_h264_entropy](#kd_mpi_venc_get_h264_entropy): Obtains the entropy coding mode of an H.264 protocol encoding channel.
- [kd_mpi_venc_set_h265_entropy](#kd_mpi_venc_set_h265_entropy): Sets the entropy coding mode of an H.265 protocol encoding channel.
- [kd_mpi_venc_get_h265_entropy](#kd_mpi_venc_get_h265_entropy): Obtains the entropy coding mode of an H.265 protocol encoding channel.

#### kd_mpi_venc_request_chn

**Description**

Requests an encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_request_chn(k_u32* chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Outputs the allocated encoding channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_release_chn

**Description**

Releases an encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_release_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- Before release, image reception must be stopped and channel-related resources must be destroyed; otherwise, the call fails.

**Related Topics**

[kd_mpi_venc_stop_chn](#kd_mpi_venc_stop_chn)
[kd_mpi_venc_destroy_chn](#kd_mpi_venc_destroy_chn)

#### kd_mpi_venc_attach_vb_pool

**Description**

Binds a VB pool to an encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_attach_vb_pool(k_u32 chn_num, k_u32 pool_id);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| pool_id | VB pool ID. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Related Topics**

[kd_mpi_venc_detach_vb_pool](#kd_mpi_venc_detach_vb_pool)

#### kd_mpi_venc_detach_vb_pool

**Description**

Removes the VB pool binding from an encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_detach_vb_pool(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Related Topics**

[kd_mpi_venc_attach_vb_pool](#kd_mpi_venc_attach_vb_pool)

#### kd_mpi_venc_create_chn

**Description**

Creates an encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_create_chn(k_u32 chn_num, k_venc_chn_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel information. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| attr | Pointer to the encoding channel attributes. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_destroy_chn

**Description**

Destroys an encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_destroy_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- Before destruction, image reception must be stopped; otherwise, the call fails.

**Related Topics**

[kd_mpi_venc_stop_chn](#kd_mpi_venc_stop_chn)

#### kd_mpi_venc_start_chn

**Description**

Starts an encoding channel to receive input images.

**Syntax**

```c
k_s32 kd_mpi_venc_start_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- If the channel has not been created, the failure K_ERR_VENC_UNEXIST is returned.
- If the channel has already started receiving images, calling this interface again to specify the number of frames to receive before image reception has been stopped returns an operation-not-allowed error.
- The encoder starts receiving and encoding images only after reception is enabled.

**Related Topics**

[kd_mpi_venc_create_chn](#kd_mpi_venc_create_chn)
[kd_mpi_venc_stop_chn](#kd_mpi_venc_stop_chn)

#### kd_mpi_venc_stop_chn

**Description**

Stops an encoding channel from receiving input images.

**Syntax**

```c
k_s32 kd_mpi_venc_stop_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- If the channel has not been created, the call fails.
- This interface does not determine whether image reception is currently stopped, so repeated calls to stop reception are allowed and do not return an error.
- This interface stops an encoding channel from receiving images for encoding. Image reception must be stopped before the encoding channel is destroyed or reset.
- Calling this interface only stops reception of raw data for encoding; the stream buffer is not cleared.

**Related Topics**

[kd_mpi_venc_destroy_chn](#kd_mpi_venc_destroy_chn)

#### kd_mpi_venc_query_status

**Description**

Queries the status of an encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_query_status(k_u32 chn_num, k_venc_chn_status *status);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| status | Pointer to the encoding channel status. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- If the channel has not been created, the call fails.

**Related Topics**

[kd_mpi_venc_create_chn](#kd_mpi_venc_create_chn)

#### kd_mpi_venc_get_stream

**Description**

Obtains an encoded stream.

**Syntax**

```c
k_s32 kd_mpi_venc_get_stream(k_u32 chn_num, k_venc_stream *stream, k_s32 milli_sec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| stream | Pointer to the stream structure. | Output |
| milli_sec | Stream acquisition timeout. Value range: [-1, +∞). -1: Blocking. 0: Non-blocking. Greater than 0: Timeout | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- If the channel has not been created, the call fails.
- If stream is null, K_ERR_VENC_NULL_PTR is returned.
- If milli_sec is less than -1, K_ERR_VENC_ILLEGAL_PARAM is returned.

**Related Topics**

[kd_mpi_venc_create_chn](#kd_mpi_venc_create_chn)
[kd_mpi_venc_start_chn](#kd_mpi_venc_start_chn)

#### kd_mpi_venc_release_stream

**Description**

Releases a stream buffer.

**Syntax**

```c
k_s32 kd_mpi_venc_release_stream(k_u32 chn_num, k_venc_stream *stream);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| stream | Pointer to the stream structure. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- If the channel has not been created, the error code K_ERR_VENC_UNEXIST is returned.
- If stream is null, the error code K_ERR_VENC_NULL_PTR is returned.

**Related Topics**

[kd_mpi_venc_create_chn](#kd_mpi_venc_create_chn)
[kd_mpi_venc_start_chn](#kd_mpi_venc_start_chn)

#### kd_mpi_venc_send_frame

**Description**

Supports sending raw images for encoding by the user.

**Syntax**

```c
k_s32 kd_mpi_venc_send_frame(k_u32 chn_num, k_video_frame_info *frame, k_s32 milli_sec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| frame | Pointer to the raw image information structure. Refer to the *K230 System Control API Reference*. | Input |
| milli_sec | Image sending timeout. Value range: [-1,+∞). -1: Blocking. 0: Non-blocking.\> 0: Timeout. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- This interface supports sending images to an encoding channel by the user.
- If milli_sec is less than -1, K_ERR_VENC_ILLEGAL_PARAM is returned.
- When calling this interface to send an image, the user must ensure that the encoding channel has been created and has started receiving input images.

**Related Topics**

[kd_mpi_venc_create_chn](#kd_mpi_venc_create_chn)
[kd_mpi_venc_start_chn](#kd_mpi_venc_start_chn)

#### kd_mpi_venc_set_rotation

**Description**

Sets the rotation angle of encoded images.

**Syntax**

```c
k_s32 kd_mpi_venc_set_rotation(k_u32 chn_num, const k_rotation rotation);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| rotation | Rotation angle enumeration. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_get_rotation

**Description**

Obtains the rotation angle of encoded images.

**Syntax**

```c
k_s32 kd_mpi_venc_get_rotation(k_u32 chn_num, k_rotation *rotation);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| rotation | Pointer to the rotation angle enumeration. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_set_mirror

**Description**

Sets the mirroring mode of encoded images.

**Syntax**

```c
k_s32 kd_mpi_venc_set_mirror(k_u32 chn_num, const k_venc_mirror mirror);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| mirror | Mirroring mode enumeration. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_get_mirror

**Description**

Sets the mirroring mode of encoded images.

**Syntax**

```c
k_s32 kd_mpi_venc_get_mirror(k_u32 chn_num, k_venc_mirror *mirror);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| mirror | Mirroring mode enumeration. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_enable_idr

**Description**

Sets IDR frame enablement.

**Syntax**

```c
k_s32 kd_mpi_venc_enable_idr(k_u32 chn_num, k_bool idr_enable);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| idr_enable | Whether to enable IDR frames. 0: Disabled. 1: Enabled. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- This interface must be called after the encoding channel is created and before the encoding channel is started.

#### kd_mpi_venc_set_2d_mode

**Description**

Sets the 2D computation mode.

**Syntax**

```c
k_s32 kd_mpi_venc_set_2d_mode(k_u32 chn_num, k_venc_2d_calc_mode mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| mode | 2D computation mode enumeration. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- The computation mode currently does not support the K_VENC_2D_CALC_MODE_CSC mode.

#### kd_mpi_venc_get_2d_mode

**Description**

Obtains the 2D computation mode.

**Syntax**

```c
k_s32 kd_mpi_venc_get_2d_mode(k_u32 chn_num, k_venc_2d_calc_mode *mode);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| mode | Pointer to the 2D computation mode enumeration. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- The computation mode currently does not support the K_VENC_2D_CALC_MODE_CSC mode.

#### kd_mpi_venc_set_2d_osd_param

**Description**

Sets the region attributes of the OSD in 2D computations.

**Syntax**

```c
k_s32 kd_mpi_venc_set_2d_osd_param(k_u32 chn_num, k_u8 index, const k_venc_2d_osd_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| index | OSD region index. Value range: [0,[K_VENC_MAX_2D_OSD_REGION_NUM](#k_venc_max_2d_osd_region_num)). | Input |
| attr | Pointer to the OSD attributes. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- If there are n overlay regions, the index values should be set to 0\~n-1 respectively.

#### kd_mpi_venc_get_2d_osd_param

**Description**

Obtains the region attributes of the OSD at the specified index in 2D computations.

**Syntax**

```c
k_s32 kd_mpi_venc_get_2d_osd_param(k_u32 chn_num, k_u8 index, k_venc_2d_osd_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| index | OSD region index. Value range: [0,[K_VENC_MAX_2D_OSD_REGION_NUM](#k_venc_max_2d_osd_region_num)). | Input |
| attr | Pointer to the OSD attributes. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_set_2d_border_param

**Description**

Sets the border attributes in 2D computations.

**Syntax**

```c
k_s32 kd_mpi_venc_set_2d_border_param(k_u32 chn_num, k_u8 index, const k_venc_2d_border_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| index | Border index. Value range: [0,[K_VENC_MAX_2D_BORDER_NUM](#k_venc_max_2d_border_num)). | Input |
| attr | Pointer to the border attributes. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- If there are n borders, the index values should be set to 0\~n-1 respectively.

#### kd_mpi_venc_get_2d_border_param

**Description**

Obtains the border attributes in 2D computations.

**Syntax**

```c
k_s32 kd_mpi_venc_get_2d_border_param(k_u32 chn_num, k_u8 index, k_venc_2d_border_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| index | Border index. Value range: [0,[K_VENC_MAX_2D_BORDER_NUM](#k_venc_max_2d_border_num)). | Input |
| attr | Pointer to the border attributes. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_set_2d_custom_coef

**Description**

Sets the image format conversion coefficients in 2D computations.

**Syntax**

```c
k_s32 kd_mpi_venc_set_2d_custom_coef(k_u32 chn_num, const k_s16 *coef);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| coef | Pointer to the conversion coefficients. Refer to [Calculation of 2D Conversion Coefficients](#venc-2d-conversion-coefficients) | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- The kernel has a set of default conversion coefficients. If custom conversion coefficients are required, they can be configured through this interface.
- This interface should be called after the computation mode is set.
- For details about the conversion coefficients, see [Calculation of 2D Conversion Coefficients](#venc-2d-conversion-coefficients).
- Conversion coefficients do not apply when the computation mode is K_VENC_2D_CALC_MODE_BORDER, and calling this interface results in an error.

**Related Topics**

[kd_mpi_venc_set_2d_mode](#kd_mpi_venc_set_2d_mode)

#### kd_mpi_venc_get_2d_custom_coef

**Description**

Obtains the image format conversion coefficients in 2D computations.

**Syntax**

```c
k_s32 kd_mpi_venc_get_2d_custom_coef(k_u32 chn_num, const k_s16 *coef);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| coef | Pointer to the conversion coefficients. Refer to [Calculation of 2D Conversion Coefficients](#venc-2d-conversion-coefficients) | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- This interface should be called after the computation mode is set.
- Conversion coefficients do not apply when the computation mode is K_VENC_2D_CALC_MODE_BORDER, and calling this interface results in an error.

#### kd_mpi_venc_set_2d_color_gamut

**Description**

Sets the color gamut of 2D computations.

**Syntax**

```c
k_s32 kd_mpi_venc_set_2d_color_gamut(k_u32 chn_num, const k_venc_2d_color_gamut color_gamut);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| color_gamut | Color gamut enumeration. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- The kernel has a set of default conversion coefficients. If custom conversion coefficients are required, they can be configured through this interface.
- This interface should be called after the computation mode is set.
- The color gamut does not apply when the computation mode is K_VENC_2D_CALC_MODE_BORDER, and calling this interface results in an error.

#### kd_mpi_venc_get_2d_color_gamut

**Description**

Obtains the color gamut of 2D computations.

**Syntax**

```c
k_s32 kd_mpi_venc_get_2d_color_gamut(k_u32 chn_num, k_venc_2d_color_gamut *color_gamut);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| color_gamut | Pointer to the color gamut enumeration. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- The kernel has a set of default conversion coefficients. If custom conversion coefficients are required, they can be configured through this interface.
- This interface should be called after the computation mode is set.
- The color gamut does not apply when the computation mode is K_VENC_2D_CALC_MODE_BORDER, and calling this interface results in an error.

#### kd_mpi_venc_attach_2d

**Description**

Associates a 2D computation with venc.

**Syntax**

```c
k_s32 kd_mpi_venc_attach_2d(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- The binding currently supports only the mode in which the encoding channel number and the 2D computation channel number are the same. Only the first three encoding channels support the attach 2D operation.

#### kd_mpi_venc_detach_2d

**Description**

Separates a 2D computation from venc.

**Syntax**

```c
k_s32 kd_mpi_venc_detach_2d(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | 2D computation channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- When calling this interface, the user must ensure that the encoding channel has been stopped.

**Related Topics**

[kd_mpi_venc_stop_chn](#kd_mpi_venc_stop_chn)

#### kd_mpi_venc_send_2d_frame

**Description**

Sends one frame of data to the 2D module.

**Syntax**

```c
k_s32 kd_mpi_venc_send_2d_frame(k_u32 chn_num, k_video_frame_info *frame);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | 2D computation channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| frame | Pointer to the raw image information structure. Refer to the *K230 System Control API Reference*. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code) |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- This interface is used only in single-2D-computation scenarios. In scenarios where encoding is performed after 2D computation, the venc image-sending interface [kd_mpi_venc_send_frame](#kd_mpi_venc_send_frame) must be used.

**Related Topics**

[kd_mpi_venc_send_frame](#kd_mpi_venc_send_frame)

#### kd_mpi_venc_get_2d_frame

**Description**

Obtains the 2D computation result.

**Syntax**

```c
k_s32 kd_mpi_venc_get_2d_frame(k_u32 chn_num, k_video_frame_info *frame);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | 2D computation channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| frame | Pointer to the output image information structure. Refer to the *K230 System Control API Reference*. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- This interface is used only in single-2D-computation scenarios. In scenarios where encoding is performed after 2D computation, [kd_mpi_venc_get_stream](#kd_mpi_venc_get_stream) must be used to obtain the encoded stream.

**Related Topics**

[kd_mpi_venc_get_stream](#kd_mpi_venc_get_stream)

#### kd_mpi_venc_start_2d_chn

**Description**

Starts a 2D channel to receive input images.

**Syntax**

```c
k_s32 kd_mpi_venc_start_2d_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | 2D computation channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`

**Notes**

- This interface is used only in single-2D-computation scenarios. In VENC+2D scenarios, [kd_mpi_venc_start_chn](#kd_mpi_venc_start_chn) must be called.

**Related Topics**

[kd_mpi_venc_start_chn](#kd_mpi_venc_start_chn)

#### kd_mpi_venc_stop_2d_chn

**Description**

Stops a 2D channel from receiving input images.

**Syntax**

```c
k_s32 kd_mpi_venc_stop_2d_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | 2D computation channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_request_idr

**Description**

Requests an IDR frame, which is generated immediately after the call.

**Syntax**

```c
k_s32 kd_mpi_venc_request_idr(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_set_h265_sao

**Description**

Sets the Sao attributes of an H.265 channel.

**Syntax**

```c
k_s32 kd_mpi_venc_set_h265_sao(k_u32 chn_num, const k_venc_h265_sao *h265_sao);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| h265_sao | Sao configuration of the H.265 protocol encoding channel. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- This interface must be called after the encoding channel is created and before the encoding channel is started.

#### kd_mpi_venc_get_h265_sao

**Description**

Obtains the Sao attributes of an H.265 channel.

**Syntax**

```c
k_s32 kd_mpi_venc_get_h265_sao(k_u32 chn_num, k_venc_h265_sao *h265_sao);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| h265_sao | Sao configuration of the H.265 protocol encoding channel. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_set_dblk

**Description**

Sets Deblocking enablement for an H.264/H.265 protocol encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_set_dblk(k_u32 chn_num, const k_bool dblk_en);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| dblk_en | Whether to enable deblocking. K_TRUE: Enabled. K_FALSE: Disabled. Enabled by default. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- This interface must be called after the encoding channel is created and before the encoding channel is started.

#### kd_mpi_venc_get_dblk

**Description**

Obtains the Deblocking status of an H.264/H.265 protocol encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_get_dblk(k_u32 chn_num, k_bool *dblk_en);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| dblk_en | Whether to enable deblocking. K_TRUE: Enabled. K_FALSE: Disabled. Enabled by default. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_set_intbuf_size

**Description**

Sets the VENC buffer size.

**Syntax**

```c
k_s32 kd_mpi_venc_set_intbuf_size(k_u32 chn_num, k_u32 size);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| size | buffer size. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- This interface must be called before the encoding channel is created.

#### kd_mpi_venc_get_2d_csc_param

**Description**

Obtains the 2D CSC attributes of a VENC channel.

**Syntax**

```c
k_s32 kd_mpi_venc_get_2d_csc_param(k_u32 chn_num, k_venc_2d_csc_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| attr | 2D CSC parameters. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_set_h264_entropy

**Description**

Sets the entropy coding mode of an H.264 protocol encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_set_h264_entropy(k_u32 chn_num, const k_venc_h264_entropy *h264_entropy);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| h264_entropy | Entropy coding mode of the H.264 protocol encoding channel. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- This interface must be called after the encoding channel is created and before the encoding channel is started.

#### kd_mpi_venc_get_h264_entropy

**Description**

Obtains the entropy coding mode of an H.264 protocol encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_get_h264_entropy(k_u32 chn_num, k_venc_h264_entropy *h264_entropy);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| h264_entropy | Entropy coding mode of the H.264 protocol encoding channel. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

#### kd_mpi_venc_set_h265_entropy

**Description**

Sets the entropy coding mode of an H.265 protocol encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_set_h265_entropy(k_u32 chn_num, const k_venc_h265_entropy *h265_entropy);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| h265_entropy | Entropy coding mode of the H.265 protocol encoding channel. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-0 | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

**Notes**

- This interface must be called after the encoding channel is created and before the encoding channel is started.

#### kd_mpi_venc_get_h265_entropy

**Description**

Obtains the entropy coding mode of an H.265 protocol encoding channel.

**Syntax**

```c
k_s32 kd_mpi_venc_get_h265_entropy(k_u32 chn_num, k_venc_h265_entropy *h265_entropy);
```

**Parameters**

| Parameter | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| h265_entropy | Entropy coding mode of the H.265 protocol encoding channel. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Non-zero | Failure. Returns an [error code](#error-code). |

**Requirements**

- Header files: `mpi_venc_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_venc_comm.h`
- Library file: `libvenc.a`

### Video Decoding

This functional module provides the following APIs:

- [kd_mpi_vdec_request_chn](#kd_mpi_vdec_request_chn): Requests a decoding channel.
- [kd_mpi_vdec_release_chn](#kd_mpi_vdec_release_chn): Releases a decoding channel.
- [kd_mpi_vdec_attach_vb_pool](#kd_mpi_vdec_attach_vb_pool): Binds a VB pool to a decoding channel.
- [kd_mpi_vdec_detach_vb_pool](#kd_mpi_vdec_detach_vb_pool): Unbinds the VB pool from a decoding channel.
- [kd_mpi_vdec_create_chn](#kd_mpi_vdec_create_chn): Creates a video decoding channel.
- [kd_mpi_vdec_destroy_chn](#kd_mpi_vdec_destroy_chn): Destroys a video decoding channel.
- [kd_mpi_vdec_start_chn](#kd_mpi_vdec_start_chn): Starts a video decoding channel.
- [kd_mpi_vdec_stop_chn](#kd_mpi_vdec_stop_chn): Stops a video decoding channel.
- [kd_mpi_vdec_query_status](#kd_mpi_vdec_query_status): The decoder stops receiving the bitstream sent by the user.
- [kd_mpi_vdec_send_stream](#kd_mpi_vdec_send_stream): Sends bitstream data to a video decoding channel.
- [kd_mpi_vdec_get_frame](#kd_mpi_vdec_get_frame): Obtains the decoded image of a video decoding channel.
- [kd_mpi_vdec_release_frame](#kd_mpi_vdec_release_frame): Obtains the decoded image of a video decoding channel.
- [kd_mpi_vdec_set_downscale](#kd_mpi_vdec_set_downscale): Sets the downscaled image of the decoding output (specified width and height or by ratio).
- [kd_mpi_vdec_set_rotation](#kd_mpi_vdec_set_rotation): Sets the decoding rotation angle.
- [kd_mpi_vdec_close_fd](#kd_mpi_vdec_close_fd): Closes the VDEC device

#### kd_mpi_vdec_request_chn

**Description**

Requests a decoding channel.

**Syntax**

```c
k_s32 kd_mpi_vdec_request_chn(k_u32* chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Outputs the requested decoding channel number. Value range: [0,VDEC_MAX_CHN_NUMS] | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

#### kd_mpi_vdec_release_chn

**Description**

Releases a decoding channel.

**Syntax**

```c
k_s32 kd_mpi_vdec_release_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Decoding channel number. Value range: [0,VDEC_MAX_CHN_NUMS] | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

**Notes**

- All operations related to the decoding channel must be stopped before it is released; otherwise, the function returns failure.

#### kd_mpi_vdec_attach_vb_pool

**Description**

Binds a VB pool to a decoding channel.

**Syntax**

```c
k_s32 kd_mpi_vdec_attach_vb_pool(k_u32 chn_num, k_u32 pool_id);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Decoding channel number. Value range: [0,VDEC_MAX_CHN_NUMS] | Input |
| pool_id | VB pool ID. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

**Related Topics**

[kd_mpi_vdec_detach_vb_pool](#kd_mpi_vdec_detach_vb_pool)

#### kd_mpi_vdec_detach_vb_pool

**Description**

Unbinds the VB pool from a decoding channel.

**Syntax**

```c
k_s32 kd_mpi_vdec_detach_vb_pool(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Decoding channel number. Value range: [0,VDEC_MAX_CHN_NUMS] | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

**Related Topics**

[kd_mpi_vdec_attach_vb_pool](#kd_mpi_vdec_attach_vb_pool)

#### kd_mpi_vdec_create_chn

**Description**

Creates a video decoding channel.

**Syntax**

```c
k_s32 kd_mpi_vdec_create_chn(k_u32 chn_num, k_vdec_chn_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel information. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| attr | Pointer to the decoding channel attributes. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

#### kd_mpi_vdec_destroy_chn

**Description**

Destroys a video decoding channel.

**Syntax**

```c
k_s32 kd_mpi_vdec_destroy_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel information. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

#### kd_mpi_vdec_start_chn

**Description**

Starts a video decoding channel.

**Syntax**

```c
k_s32 kd_mpi_vdec_start_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel information. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

#### kd_mpi_vdec_stop_chn

**Description**

Stops a video decoding channel.

**Syntax**

```c
k_s32 kd_mpi_vdec_stop_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel information. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

#### kd_mpi_vdec_query_status

**Description**

Queries the decoding channel status.

**Syntax**

```c
k_s32 kd_mpi_vdec_query_status(k_u32 chn_num, k_vdec_chn_status *status);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel information. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| status | Pointer to the video decoding channel status structure. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

#### kd_mpi_vdec_send_stream

**Description**

Sends bitstream data to a video decoding channel.

**Syntax**

```c
k_s32 kd_mpi_vdec_send_stream(k_u32 chn_num, k_vdec_stream *stream, k_s32 milli_sec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel information. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| stream | Pointer to the decoding bitstream data. | Input |
| milli_sec | Bitstream sending mode flag. Value range: -1: blocking. 0: non-blocking. Positive value: timeout, with no upper limit, in ms. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

#### kd_mpi_vdec_get_frame

**Description**

Obtains the decoded image of a video decoding channel.

**Syntax**

```c
k_s32 kd_mpi_vdec_get_frame(k_u32 chn_num, k_video_frame_info *frame, k_vdec_supplement_info *supplement, k_s32 milli_sec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn | Encoding channel information. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| frame_info | Obtained decoded image information. Refer to the *K230 System Control API Reference*. | Output |
| supplement | Obtained supplementary decoded image information. | Output |
| milli_sec | Bitstream sending mode flag. Value range: -1: blocking. 0: non-blocking. Positive value: timeout, with no upper limit, in ms. Dynamic attribute. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

#### kd_mpi_vdec_release_frame

**Description**

Obtains the decoded image of a video decoding channel.

**Syntax**

```c
k_s32 kd_mpi_vdec_release_frame(k_u32 chn_num, k_video_frame_info *frame);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn | Encoding channel information. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| frame_info | Pointer to the decoded image information, obtained through the [kd_mpi_vdec_get_frame](#kd_mpi_vdec_get_frame) API. Refer to the *K230 System Control API Reference*. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

**Related Topics**

[kd_mpi_vdec_get_frame](#kd_mpi_vdec_get_frame)

#### kd_mpi_vdec_set_downscale

**Description**

Sets the downscaled image of the decoding output (specified width and height or by ratio).

**Syntax**

```c
k_s32 kd_mpi_vdec_set_downscale(k_u32 chn_num, const k_vdec_downscale *downscale);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel information. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| downscale | Pointer to the downscaling parameter structure. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

**Notes**

Set it between kd_mpi_vdec_create_chn and kd_mpi_vdec_start_chn.

#### kd_mpi_vdec_set_rotation

**Description**

Sets the decoding rotation angle.

**Syntax**

```c
k_s32 kd_mpi_vdec_set_rotation(k_u32 chn_num, k_rotation rotation);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel information. Value range: [0,[VENC_MAX_CHN_NUMS](#venc_max_chn_nums)). | Input |
| rotation | Rotation angle enumeration. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

**Notes**

Set it between kd_mpi_vdec_create_chn and kd_mpi_vdec_start_chn.

#### kd_mpi_vdec_close_fd

**Description**

Closes the VDEC device.

**Syntax**

```c
k_s32 kd_mpi_vdec_close_fd();
```

**Parameters**

None

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success. |
| Nonzero | Failure. See [Error Codes](#error-code). |

**Requirements**

- Header files: `mpi_vdec_api.h`, `k_type.h`, `k_module.h`, `k_sys_comm.h`, `k_vdec_comm.h`
- Library file: `libvdec.a`

**Notes**

Call this function after destroying all chns using kd_mpi_vdec_destroy_chn.

### Encoding Extension Interfaces

#### Encoding Handle Lifecycle

**Description**

Manages the component lifecycle of shared encoding device handles within a process.

**Syntax**

```c
k_s32 kd_mpi_venc_acquire_fd(void);
k_s32 kd_mpi_venc_release_fd(void);
k_s32 kd_mpi_venc_close_fd(void);
```

**Parameters**

None.

**Return Value**

`0` indicates success, while a non-`0` value indicates failure. `close_fd()` returns `K_ERR_VENC_BUSY` when holders remain. These interfaces do not return file descriptors that can be operated on directly.

**Requirements**

- Header file: `mpi_venc_api.h`
- Library file: `libvenc.a`

**Notes**

Every successful call to `acquire_fd()` should be paired with `release_fd()`. After the last holder releases the handle, wait for ongoing MPI operations to finish before closing the shared VENC and 2D handles. `close_fd()` is used to close on-demand handles that are not explicitly held; when components coexist, prefer the acquire/release interfaces.

#### Specifying the Number of Encoding VB Blocks and CSC Settings

**Description**

Specifies the VB pool and number of blocks for an encoding channel, or configures the 2D color space conversion attributes.

**Syntax**

```c
k_s32 kd_mpi_venc_attach_vb_pool_ex(k_u32 chn_num, k_u32 pool_id, k_s32 buff_num);
k_s32 kd_mpi_venc_set_2d_csc_param(k_u32 chn_num, const k_venc_2d_csc_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Encoding channel number. | Input |
| pool_id | VB pool ID. | Input |
| buff_num | Number of buffer blocks; the two-parameter `kd_mpi_venc_attach_vb_pool()` internally passes `0`. | Input |
| attr | CSC attributes of type `k_venc_2d_csc_attr`. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes of the corresponding module. |

**Requirements**

- Header file: `mpi_venc_api.h`
- Library file: `libvenc.a`

**Notes**

The CSC settings are paired with `kd_mpi_venc_get_2d_csc_param()`. The channel must have already been started.

## Data Types

### Video Encoding Module

The relevant data type definitions for this functional module are as follows:

- [VENC_MAX_CHN_NUMS](#venc_max_chn_nums): Defines the maximum number of channels.
- [K_VENC_MAX_2D_OSD_REGION_NUM](#k_venc_max_2d_osd_region_num): Defines the maximum number of Regions for OSD overlay in 2D operations.
- [K_VENC_MAX_2D_BORDER_NUM](#k_venc_max_2d_border_num): Defines the maximum number of borders for 2D operations.
- [K_VENC_2D_COEF_NUM](#k_venc_2d_coef_num): Defines the number of CSC conversion coefficients for 2D operations.
- [K_VENC_2D_MAX_CHN_NUM](#k_venc_2d_max_chn_num): Defines the number of channels for 2D operations.
- [k_venc_rc_mode](#k_venc_rc_mode): Defines the bitrate control modes for encoding channels.
- [k_venc_pack_type](#k_venc_pack_type): Defines the enumeration of JPEG bitstream PACK types.
- [k_venc_2d_calc_mode](#k_venc_2d_calc_mode): Defines the enumeration of calculation modes for 2D operations.
- [k_venc_2d_src_dst_fmt](#k_venc_2d_src_dst_fmt): Defines the enumeration of input and output data formats for 2D operations.
- [k_venc_2d_osd_fmt](#k_venc_2d_osd_fmt): Defines the enumeration of OSD layer data formats for 2D operations.
- [k_venc_2d_add_order](#k_venc_2d_add_order): Defines the enumeration of OSD overlay orders for 2D operations.
- [k_rotation](#k_rotation): Defines the enumeration of encoding rotation angles.
- [k_venc_mirror](#k_venc_mirror): Defines the enumeration of encoding mirroring modes.
- [k_venc_2d_color_gamut](#k_venc_2d_color_gamut): Defines the enumeration of color gamuts for 2D operations.
- [k_venc_chn_attr](#k_venc_chn_attr): Defines the encoding channel attribute structure.
- [k_venc_attr](#k_venc_attr): Defines the encoder attribute structure.
- [k_venc_rc_attr](#k_venc_rc_attr): Defines the bitrate controller attribute structure for an encoding channel.
- [k_venc_cbr](#k_venc_cbr): Defines the CBR attribute structure for an H.264/H.265 encoding channel.
- [k_venc_vbr](#k_venc_vbr): Defines the VBR attribute structure for an H.264/H.265 encoding channel.
- [k_venc_fixqp](#k_venc_fixqp): Defines the Fixqp attribute structure for an H.264/H.265 encoding channel.
- [k_venc_mjpeg_fixqp](#k_venc_mjpeg_fixqp): Defines the Fixqp attribute structure for an MJPEG encoding channel.
- [k_venc_chn_status](#k_venc_chn_status): Defines the status structure of an encoding channel.
- [k_venc_stream](#k_venc_stream): Defines the frame bitstream type structure.
- [k_venc_pack](#k_venc_pack): Defines the frame bitstream packet structure.
- [k_venc_2d_osd_attr](#k_venc_2d_osd_attr): 2D overlay attribute structure.
- [k_venc_2d_border_attr](#k_venc_2d_border_attr): 2D border structure.
- [k_venc_h265_sao](#k_venc_h265_sao): Defines the Sao structure for an H.265 protocol encoding channel.
- [k_venc_rect](#k_venc_rect): Defines the rectangular region information structure.
- [k_venc_roi_attr](#k_venc_roi_attr): Defines the encoding region of interest information.
- [k_venc_h264_entropy](#k_venc_h264_entropy): Defines the entropy coding structure for an H.264 protocol encoding channel.
- [k_venc_h265_entropy](#k_venc_h265_entropy): Defines the entropy coding structure for an H.265 protocol encoding channel.
- [k_venc_2d_csc_attr](#k_venc_2d_csc_attr): Defines the 2D CSC parameter structure.

#### VENC_MAX_CHN_NUMS

**Description**

Defines the maximum number of channels.

**Syntax**

```c
#define VENC_MAX_CHN_NUMS 4
```

**Notes**

FV

None.

#### K_VENC_MAX_2D_OSD_REGION_NUM

**Description**

Defines the maximum number of Regions for OSD overlay in 2D operations.

**Syntax**

```c
#define K_VENC_MAX_2D_OSD_REGION_NUM 8
```

#### K_VENC_MAX_2D_BORDER_NUM

**Description**

Defines the maximum number of borders for 2D operations.

**Syntax**

```c
#define K_VENC_MAX_2D_BORDER_NUM 32
```

#### K_VENC_2D_COEF_NUM

**Description**

Defines the number of CSC conversion coefficients for 2D operations.

**Syntax**

```c
#define K_VENC_2D_COEF_NUM 12
```

#### K_VENC_2D_MAX_CHN_NUM

**Description**

Defines the number of channels for 2D operations.

**Syntax**

```c
#define K_VENC_2D_MAX_CHN_NUM 3
```

#### k_venc_rc_mode

**Description**

Defines the bitrate control modes for encoding channels.

**Syntax**

```c
typedef enum {
    K_VENC_RC_MODE_CBR = 1,
    K_VENC_RC_MODE_VBR,
    K_VENC_RC_MODE_FIXQP,
    K_VENC_RC_MODE_MJPEG_FIXQP,
    K_VENC_RC_MODE_BUTT,
} k_venc_rc_mode;
```

**Members**

| Member Name | Description |
| --- | --- |
| K_VENC_RC_MODE_CBR | H.264/H.265 CBR mode. |
| K_VENC_RC_MODE_VBR | H.264/H.265 VBR mode. |
| K_VENC_RC_MODE_FIXQP | H.264/H.265 Fixqp mode. |
| K_VENC_RC_MODE_MJPEG_FIXQP | MJPEG Fixqp mode. |

#### k_venc_pack_type

**Description**

Defines the enumeration of JPEG bitstream PACK types.

**Syntax**

```c
typedef enum {
    K_VENC_P_FRAME = 1,
    K_VENC_I_FRAME = 2,
    K_VENC_HEADER = 3,
    K_VENC_BUTT
} k_venc_pack_type;
```

**Members**

| Member Name | Description |
| --- | --- |
| K_VENC_P_FRAME | I-frame. |
| K_VENC_I_FRAME | P-frame. |
| K_VENC_HEADER | Header. |

#### k_venc_2d_calc_mode

**Description**

Defines the enumeration of calculation modes for 2D operations.

**Syntax**

```c
typedef enum {
    K_VENC_2D_CALC_MODE_CSC = 0,
    K_VENC_2D_CALC_MODE_OSD,
    K_VENC_2D_CALC_MODE_BORDER,
    K_VENC_2D_CALC_MODE_OSD_BORDER,
    K_VENC_2D_CALC_MODE_BUTT
} k_venc_2d_calc_mode;
```

**Members**

| Member Name | Description |
| --- | --- |
| K_VENC_2D_CALC_MODE_CSC | Image format conversion. |
| K_VENC_2D_CALC_MODE_OSD | Image overlay. |
| K_VENC_2D_CALC_MODE_BORDER | Border drawing. |
| K_VENC_2D_CALC_MODE_OSD_BORDER | Performs image overlay first, and then draws the border. |

**Notes**

- K_VENC_2D_CALC_MODE_CSC mode is currently not supported.

#### k_venc_2d_src_dst_fmt

**Description**

Defines the enumeration of input and output data formats for 2D operations.

**Syntax**

```c
typedef enum {
    K_VENC_2D_SRC_DST_FMT_YUV420_NV12= 0,
    K_VENC_2D_SRC_DST_FMT_YUV420_NV21,
    K_VENC_2D_SRC_DST_FMT_YUV420_I420,
    K_VENC_2D_SRC_DST_FMT_ARGB8888 = 4,
    K_VENC_2D_SRC_DST_FMT_ARGB4444,
    K_VENC_2D_SRC_DST_FMT_ARGB1555,
    K_VENC_2D_SRC_DST_FMT_XRGB8888,
    K_VENC_2D_SRC_DST_FMT_XRGB4444,
    K_VENC_2D_SRC_DST_FMT_XRGB1555,
    K_VENC_2D_SRC_DST_FMT_BGRA8888,
    K_VENC_2D_SRC_DST_FMT_BGRA4444,
    K_VENC_2D_SRC_DST_FMT_BGRA5551,
    K_VENC_2D_SRC_DST_FMT_BGRX8888,
    K_VENC_2D_SRC_DST_FMT_BGRX4444,
    K_VENC_2D_SRC_DST_FMT_BGRX5551,
    K_VENC_2D_SRC_DST_FMT_RGB888,
    K_VENC_2D_SRC_DST_FMT_BGR888,
    K_VENC_2D_SRC_DST_FMT_RGB565,
    K_VENC_2D_SRC_DST_FMT_BGR565,
    K_VENC_2D_SRC_DST_FMT_SEPERATE_RGB,
    K_VENC_2D_SRC_DST_FMT_BUTT
} k_venc_2d_src_dst_fmt;
```

#### k_venc_2d_osd_fmt

**Description**

Defines the enumeration of OSD layer data formats for 2D operations.

**Syntax**

```c
typedef enum {
    K_VENC_2D_OSD_FMT_ARGB8888= 0,
    K_VENC_2D_OSD_FMT_ARGB4444,
    K_VENC_2D_OSD_FMT_ARGB1555,
    K_VENC_2D_OSD_FMT_XRGB8888,
    K_VENC_2D_OSD_FMT_XRGB4444,
    K_VENC_2D_OSD_FMT_XRGB1555,
    K_VENC_2D_OSD_FMT_BGRA8888,
    K_VENC_2D_OSD_FMT_BGRA4444,
    K_VENC_2D_OSD_FMT_BGRA5551,
    K_VENC_2D_OSD_FMT_BGRX8888,
    K_VENC_2D_OSD_FMT_BGRX4444,
    K_VENC_2D_OSD_FMT_BGRX5551,
    K_VENC_2D_OSD_FMT_RGB888,
    K_VENC_2D_OSD_FMT_BGR888,
    K_VENC_2D_OSD_FMT_RGB565,
    K_VENC_2D_OSD_FMT_BGR565,
    K_VENC_2D_OSD_FMT_SEPERATE_RGB,
    K_VENC_2D_OSD_FMT_BUTT
} k_venc_2d_osd_fmt;
```

**Notes**

- Currently, overlaid images support only the ARGB8888, ARGB4444, and ARGB1555 formats.

#### k_venc_2d_add_order

**Description**

Defines the enumeration of OSD overlay orders (video, osd, and background layers) for 2D operations.

**Syntax**

```c
typedef enum {
/* bottom ------> top */
    K_VENC_2D_ADD_ORDER_VIDEO_OSD= 0,
    K_VENC_2D_ADD_ORDER_OSD_VIDEO,
    K_VENC_2D_ADD_ORDER_VIDEO_BG,
    K_VENC_2D_ADD_ORDER_BG_VIDEO,
    K_VENC_2D_ADD_ORDER_VIDEO_BG_OSD,
    K_VENC_2D_ADD_ORDER_VIDEO_OSD_BG,
    K_VENC_2D_ADD_ORDER_BG_VIDEO_OSD,
    K_VENC_2D_ADD_ORDER_BG_OSD_VIDEO,
    K_VENC_2D_ADD_ORDER_OSD_VIDEO_BG,
    K_VENC_2D_ADD_ORDER_OSD_BG_VIDEO,
    K_VENC_2D_ADD_ORDER_BUTT
} k_venc_2d_add_order;
```

**Members**

| Member Name | Description |
| --- | --- |
| K_VENC_2D_ADD_ORDER_VIDEO_OSD | Video is on the bottom layer, and OSD is on the top layer. |
| K_VENC_2D_ADD_ORDER_OSD_VIDEO | OSD is on the bottom layer, and video is on the top layer. |
| K_VENC_2D_ADD_ORDER_VIDEO_BG | Video is on the bottom layer, and the background color is on the top layer. |
| K_VENC_2D_ADD_ORDER_BG_VIDEO | The background color is on the bottom layer, and video is on the top layer. |
| K_VENC_2D_ADD_ORDER_VIDEO_BG_OSD | Video is on the bottom layer, the background color is on the middle layer, and OSD is on the top layer. |
| K_VENC_2D_ADD_ORDER_VIDEO_OSD_BG | Video is on the bottom layer, OSD is on the middle layer, and the background color is on the top layer. |
| K_VENC_2D_ADD_ORDER_BG_VIDEO_OSD | The background color is on the bottom layer, video is on the middle layer, and OSD is on the top layer. |
| K_VENC_2D_ADD_ORDER_BG_OSD_VIDEO | The background color is on the bottom layer, OSD is on the middle layer, and video is on the top layer. |
| K_VENC_2D_ADD_ORDER_OSD_VIDEO_BG | OSD is on the bottom layer, video is on the middle layer, and the background color is on the top layer. |
| K_VENC_2D_ADD_ORDER_OSD_BG_VIDEO | OSD is on the bottom layer, the background color is on the middle layer, and video is on the top layer. |

#### k_rotation

**Description**

Defines the enumeration of encoding rotation angles.

**Syntax**

```c
typedef enum {
    K_VPU_ROTATION_0 = 0,
    K_VPU_ROTATION_90 = 1,
    K_VPU_ROTATION_180 = 2,
    K_VPU_ROTATION_270 = 3,
    K_VPU_ROTATION_BUTT
} k_rotation;
```

**Members**

| Member Name | Description |
| --- | --- |
| K_VPU_ROTATION_0 | No rotation, 0 degrees. |
| K_VPU_ROTATION_90 | Rotates by 90 degrees. |
| K_VPU_ROTATION_180 | Rotates by 180 degrees. |
| K_VPU_ROTATION_270 | Rotates by 270 degrees. |

#### k_venc_mirror

**Description**

Defines the enumeration of encoding mirroring modes.

**Syntax**

```c
typedef enum {
    K_VENC_MIRROR_HORI = 0,
    K_VENC_MIRROR_VERT = 1,
    K_VENC_MIRROR_BUTT
} k_venc_mirror;
```

**Members**

| Member Name | Description |
| --- | --- |
| K_VENC_MIRROR_HORI | Horizontal mirroring. |
| K_VENC_MIRROR_VERT | Vertical mirroring. |

#### k_venc_2d_color_gamut

**Description**

Defines the enumeration of color gamuts for 2D operations.

**Syntax**

```c
typedef enum {
    VENC_2D_COLOR_GAMUT_BT601 = 0,
    VENC_2D_COLOR_GAMUT_BT709,
    VENC_2D_COLOR_GAMUT_BT2020,
    VENC_2D_COLOR_GAMUT_BUTT
} k_venc_2d_color_gamut;
```

**Members**

| Member Name | Description |
| --- | --- |
| VENC_2D_COLOR_GAMUT_BT601 | BT.601 color gamut |
| VENC_2D_COLOR_GAMUT_BT709, | BT.709 color gamut |
| VENC_2D_COLOR_GAMUT_BT2020 | BT.2020 color gamut |

#### k_venc_chn_attr

**Description**

Defines the encoding channel attribute structure.

**Syntax**

```c
typedef struct {
    k_venc_attr venc_attr;
    k_venc_rc_attr rc_attr;
} k_venc_chn_attr;
```

**Members**

| Member Name | Description |
| --- | --- |
| venc_attr | Encoder attributes. |
| rc_attr | Bitrate controller attributes. |

#### k_venc_attr

**Description**

Defines the encoder attribute structure.

**Syntax**

```c
typedef struct {
    k_payload_type type;
    k_u32 pic_width;
    k_u32 pic_height;
    k_venc_profile profile;
} k_venc_attr;
```

**Members**

| Member Name | Description |
| --- | --- |
| type | Encoding protocol type enumeration. |
| profile | Encoding level enumeration. |
| pic_width | Encoding image width. Value range: `[MIN_WIDTH, MAX_WIDTH]`, in pixels. Must be an integer multiple of MIN_ALIGN. |
| pic_height | Encoding image height. Value range: `[MIN_HEIGHT, MAX_HEIGHT]`, in pixels. Must be an integer multiple of MIN_ALIGN. |

#### k_venc_rc_attr

**Description**

Defines the bitrate controller attribute structure for an encoding channel.

**Syntax**

```c
typedef struct {
    k_venc_rc_mode rc_mode;
    union { k_venc_cbr cbr;
        k_venc_vbr vbr;
        k_venc_fixqp fixqp;
        k_venc_mjpeg_fixqp mjpeg_fixqp;
    };
} k_venc_rc_attr;
```

**Members**

| Member Name | Description |
| --- | --- |
| rc_mode | RC mode. |
| cbr | Fixed bitrate mode attributes for an H.264/H.265 protocol encoding channel. |
| vbr | Variable bitrate mode attributes for an H.264/H.265 protocol encoding channel. |
| fixqp | Fixed qp mode attributes for an H.264/H.265 protocol encoding channel. |
| mjpeg_fixqp | Fixqp mode attributes for an Mjpeg protocol encoding channel. |

#### k_venc_cbr

**Description**

Defines the CBR attribute structure for an H.264/H.265 encoding channel.

**Syntax**

```c
typedef struct {
    k_u32 gop;
    k_u32 stats_time;
    k_u32 src_frame_rate;
    k_u32 dst_frame_rate;
    k_u32 bit_rate;
} k_venc_cbr;
```

**Members**

| Member Name | Description |
| --- | --- |
| gop | gop value. |
| stats_time | CBR bitrate statistics duration, in seconds. Value range: `[1, 60]`. |
| src_frame_rate | Input frame rate, in fps. |
| dst_frame_rate | Encoder output frame rate, in fps. |
| bit_rate | Average bitrate, in kbps. |

**Notes**

- If the configured bitrate exceeds the maximum real-time bitrate specified in the chip manual, real-time encoding cannot be guaranteed.

#### k_venc_vbr

**Description**

Defines the VBR attribute structure for an H.264/H.265 encoding channel.

**Syntax**

```c
typedef struct {
    k_u32 gop;
    k_u32 stats_time;
    k_u32 src_frame_rate;
    k_u32 dst_frame_rate;
    k_u32 max_bit_rate;
    k_u32 bit_rate;
} k_venc_vbr;
```

**Members**

| Member Name | Description |
| --- | --- |
| gop | gop value. |
| stats_time | VBR bitrate statistics duration, in seconds. Value range: `[1, 60]`. |
| src_frame_rate | Input frame rate, in fps. |
| dst_frame_rate | Encoder output frame rate, in fps. |
| max_bit_rate | Maximum bitrate, in kbps. |
| bit_rate | Average bitrate, in kbps. |

**Notes**

For descriptions of src_frame_rate and dst_frame_rate, see [k_venc_cbr](#k_venc_cbr).

#### k_venc_fixqp

**Description**

Defines the Fixqp attribute structure for an H.264/H.265 encoding channel.

**Syntax**

```c
typedef struct {
    k_u32 gop;
    k_u32 src_frame_rate;
    k_u32 dst_frame_rate;
    k_u32 i_qp; k_u32 p_qp;
} k_venc_fixqp;
```

**Members**

| Member Name | Description |
| --- | --- |
| gop | gop value. |
| src_frame_rate | Input frame rate, in fps. |
| dst_frame_rate | Encoder output frame rate, in fps. |
| i_qp | Qp value for all macroblocks in an I-frame. Value range: `[0, 51]`. |
| q_qp | Qp value for all macroblocks in a P-frame. Value range: `[0, 51]`. |

**Notes**

For descriptions of src_frame_rate and dst_frame_rate, see [k_venc_cbr](#k_venc_cbr).

#### k_venc_mjpeg_fixqp

**Description**

Defines the Fixqp attribute structure for an MJPEG encoding channel.

**Syntax**

```c
typedef struct {
    k_u32 src_frame_rate;
    k_u32 dst_frame_rate;
    k_u32 q_factor;
} k_venc_mjpeg_fixqp;
```

**Members**

| Member Name | Description |
| --- | --- |
| src_frame_rate | Input frame rate, in fps. |
| dst_frame_rate | Encoder output frame rate, in fps. |
| q_factor | Qfactor for MJPEG encoding. Value range: `[1, 99]`. |

**Notes**

For descriptions of src_frame_rate and dst_frame_rate, see [k_venc_cbr](#k_venc_cbr).

#### k_venc_chn_status

**Description**

Defines the status structure of an encoding channel.

**Syntax**

```c
typedef struct {
    k_u32 cur_packs;
    k_u64 release_pic_pts;
    k_bool end_of_stream;
} k_venc_chn_status;
```

**Members**

| Member Name | Description |
| --- | --- |
| cur_packs | Number of bitstream packets in the current frame. |
| release_pic_pts | PTS of the image corresponding to the released bitstream. |
| end_of_stream | Stream end flag. |

#### k_venc_stream

**Description**

Defines the frame bitstream type structure.

**Syntax**

```c
typedef struct {
    k_venc_pack *pack;
    k_u32 pack_cnt;
} k_venc_stream;
```

**Members**

| Member Name | Description |
| --- | --- |
| pack | Frame bitstream packet structure. |
| pack_cnt | Number of all packets in one frame of bitstream. |

#### k_venc_pack

**Description**

Defines the frame bitstream packet structure.

**Syntax**

&emsp;typedef struct {
&emsp;k_u64 phys_addr;
&emsp;k_u32 len;
&emsp;k_u64 pts;
&emsp;[k_venc_pack_type](#k_venc_pack_type) type;
} k_venc_pack;

**Members**

| Member Name | Description |
| --- | --- |
| phys_addr | Physical address of the bitstream packet. |
| len | Length of the bitstream packet. |
| pts | Timestamp. Unit: us. |
| type | Packet data type. |

#### k_venc_2d_osd_attr

**Description**

2D overlay attribute structure.

**Syntax**

```c
typedef struct{
    k_u16 width;
    k_u16 height;
    k_u16 startx;
    k_u16 starty;
    k_u32 phys_addr[3];
    k_u8 bg_alpha;
    k_u8 osd_alpha;
    k_u8 video_alpha;
    k_venc_2d_add_order add_order;
    k_u32 bg_color;
    k_venc_2d_osd_fmt fmt;
} k_venc_2d_osd_attr;
```

**Members**

| Member Name | Description |
| --- | --- |
| width | Width of the OSD overlay region. |
| height | Height of the OSD overlay region. |
| startx | Pixel offset in the x direction of the upper-left point of the OSD overlay region in the original image |
| starty | Pixel offset in the y direction of the upper-left point of the OSD overlay region in the original image |
| phys_addr | Physical address of the OSD image. |
| bg_alpha | Transparency of the background layer. |
| osd_alpha | Transparency of the OSD image. |
| video_alpha | Transparency of the video input image. |
| add_order | OSD overlay order enumeration. |
| bg_color | OSD background layer color, in YUV444 format. Y: bit0\~bit7 U: bit8\~bit15 V: bit16\~bit 23 |
| fmt | OSD image format enumeration. |

**Notes**

- The starting addresses of the source and destination images in ddr must be 8byte aligned.
- The dimensions of the supported images and osd must be even numbers.
- The src and dst addresses of OSD must be the same.

#### k_venc_2d_border_attr

**Description**

2D border structure.

**Syntax**

```c
typedef struct {
    k_u16 width;
    k_u16 height;
    k_u16 line_width;
    k_u32 color;
    k_u16 startx;
    k_u16 starty;
} k_venc_2d_border_attr;
```

**Members**

| Member Name | Description |
| --- | --- |
| width | Width of the border region. This is the outer frame width and includes the line width. |
| height | Height of the border region. This is the outer frame height and includes the line width. |
| line_width | Line width of the border. |
| color | Border color. The format is YUV444 Y: bit0\~bit7 U: bit8\~bit15 V: bit16\~bit 23 |
| startx | Pixel offset in the x direction of the upper-left point of the border region in the original image |
| starty | Pixel offset in the y direction of the upper-left point of the border region in the original image |

**Notes**

- The starting addresses of the source and destination images in ddr must be 8byte aligned.
- The dimensions of the supported images and borders must be even numbers.
- The src and dst addresses must be the same.

#### k_venc_h265_sao

**Description**

Defines the Sao structure for an H.265 protocol encoding channel.

**Syntax**

```c
typedef struct {
    k_u32 slice_sao_luma_flag;
    k_u32 slice_sao_chroma_flag;
} k_venc_h265_sao;
```

**Members**

| Member Name | Description |
| :-- | :-- |
| slice_sao_luma_flag | Defaults to 1. Value range: 0 or 1. |
| slice_sao_chroma_flag | Defaults to 1. Value range: 0 or 1. |

#### k_venc_rect

**Description**

Defines the rectangular region information structure.

**Syntax**

```c
typedef struct {
    k_s32 left;
    k_s32 right;
    k_u32 top;
    k_u32 bottom;
} k_venc_rect;
```

**Members**

| Member Name | Description |
| :-- | :-- |
| left | Left offset. |
| right | Right offset. |
| top | Top offset. |
| bottom | Bottom offset. |

#### k_venc_roi_attr

**Description**

Defines the encoding region of interest information.

**Syntax**

```c
typedef struct {
    k_u32 idx;
    k_bool enable;
    k_bool is_abs_qp;
    k_s32 qp;
    k_venc_rect rect;
} k_venc_roi_attr;
```

**Members**

| Member Name | Description |
| :-- | :-- |
| idx | Index of the ROI region. The index range supported by the system is `[0,15]`, and indices outside this range are not supported. |
| enable | Whether to enable this ROI region. |
| is_abs_qp | ROI region QP mode. K_FALSE: relative QP. K_TRUE: absolute QP. |
| qp | QP value, in the range `[0,51]`. |
| rect | ROI region. left, right, top, and bottom must be 16-aligned. |

#### k_venc_h264_entropy

**Description**

Defines the entropy coding structure for an H.264 protocol encoding channel.

**Syntax**

```c
typedef struct {
    k_u32 entropy_coding_mode;
    k_u32 cabac_init_idc;
} k_venc_h264_entropy;
```

**Members**

| Member Name | Description |
| :-- | :-- |
| entropy_coding_mode | Entropy coding mode. 0: cavlc. 1: cabac. >=2 is meaningless. Baseline does not support cabac. The default value is 1. |
| cabac_init_idc | Value range: `[0, 2]`, default value: 0. For details, see the H.264 specification. |

#### k_venc_h265_entropy

**Description**

Defines the entropy coding structure for an H.265 protocol encoding channel.

**Syntax**

```c
typedef struct {
    k_u32 cabac_init_flag;
} k_venc_h265_entropy;
```

**Members**

| Member Name | Description |
| :-- | :-- |
| cabac_init_flag | Value range: `[0, 1]`, default value: 1. For details, see the H.265 specification. |

#### k_venc_2d_csc_attr

**Description**

Defines the VENC 2D CSC parameter structure.

**Syntax**

```c
typedef struct
{
    k_venc_2d_src_dst_fmt dst_fmt;
} k_venc_2d_csc_attr;
```

**Members**

| Member Name | Description |
| :-- | :-- |
| dst_fmt | Value range: . See [k_venc_2d_src_dst_fmt](#k_venc_2d_src_dst_fmt) |

### Video Decoding

The data types related to this functional module are defined as follows:

- [k_vdec_send_mode](#k_vdec_send_mode): Defines the decoding channel attribute structure.
- [k_vdec_chn_attr](#k_vdec_chn_attr): Defines the decoding channel attribute structure.
- [k_vdec_chn_status](#k_vdec_chn_status): Defines the channel status structure.
- [k_vdec_dec_err](#k_vdec_dec_err): Defines the decoding error information structure.
- [k_vdec_stream](#k_vdec_stream): Defines the bitstream structure for video decoding.
- [k_vdec_supplement_info](#k_vdec_supplement_info): Defines supplementary information for output frames.
- [k_vdec_dsl_mode](#k_vdec_dsl_mode): Defines the decoding downscale mode enumeration.
- [k_vdec_dsl_size](#k_vdec_dsl_size): Defines the decoding downscale parameter structure based on size.
- [k_vdec_dsl_ratio](#k_vdec_dsl_ratio): Defines the decoding downscale parameter structure based on ratio.
- [k_vdec_downscale](#k_vdec_downscale): Defines the downscale structure.

#### k_vdec_send_mode

**Description**

Defines the decoding channel attribute structure.

**Syntax**

```c
typedef enum {
    K_VDEC_SEND_MODE_STREAM = 0,
    K_VDEC_SEND_MODE_FRAME,
    K_VDEC_SEND_MODE_BUTT
} k_vdec_send_mode;
```

**Members**

| Member Name | Description |
| --- | --- |
| K_VDEC_SEND_MODE_STREAM | Sends bitstreams in stream mode. |
| OT_VDEC_SEND_MODE_FRAME | Sends bitstreams in frame mode. In frame units. |

**Notes**

Currently, only stream-based sending is supported.

#### k_vdec_chn_attr

**Description**

Defines the decoding channel attribute structure.

**Syntax**

```c
typedef struct {
    k_payload_type type;
    k_vdec_send_mode mode;
    k_u32 pic_width;
    k_u32 pic_height;
    k_u32 stream_buf_size;
} k_vdec_chn_attr;
```

**Members**

| Member Name | Description |
| --- | --- |
| type | Decoding protocol type enumeration value. |
| mode | Bitstream sending mode. |
| pic_width | Maximum width of images supported by the channel for decoding (in pixels) |
| pic_height | Maximum height of images supported by the channel for decoding (in pixels) |
| stream_buf_size | Size of the bitstream buffer. |

**Notes**

- The currently supported pic_format values are: PIXEL_FORMAT_YUV_SEMIPLANAR_420 and PIXEL_FORMAT_YVU_PLANAR_420.

#### k_vdec_chn_status

**Description**

Defines the channel status structure.

**Syntax**

```c
typedef struct {
    k_payload_type type;
    k_bool is_started;
    k_u32 recv_stream_frames;
    k_u32 dec_stream_frames;
    k_vdec_dec_err dec_err;
    k_u32 width;
    k_u32 height;
    k_u64 latest_frame_pts;
    k_bool end_of_stream;
} k_vdec_chn_status;
```

**Members**

| Member Name | Description |
| --- | --- |
| type | Decoding protocol. |
| is_started | Whether the decoder has started receiving bitstreams. |
| recv_stream_frames | "Number of bitstream frames received in the bitstream buffer. -1 indicates invalid. Invalid when sending in stream mode." |
| dec_stream_frames | Number of frames decoded in the bitstream buffer. |
| dec_err | Decoding error information. |
| width | Image width. |
| height | Image height. |
| latest_frame_pts | Timestamp of the latest decoded image. |
| end_of_stream | End-of-stream flag. |

#### k_vdec_dec_err

**Description**

Defines the decoding error information structure.

**Syntax**

```c
typedef struct {
    k_s32 set_pic_size_err;
    k_s32 format_err;
    k_s32 stream_unsupport;
} k_vdec_dec_err;
```

**Members**

| Member Name | Description |
| --- | --- |
| set_pic_size_err | The image width (or height) is greater than the channel width (or height). |
| format_err | Unsupported format. |
| stream_unsupport | Unsupported specification (the bitstream specification is inconsistent with the specifications supported by the solution). |

#### k_vdec_stream

**Description**

Defines the bitstream structure for video decoding.

**Syntax**

```c
typedef struct {
    k_bool end_of_stream;
    k_u64 pts;
    k_u32 len;
    k_u8 * addr;
} k_vdec_stream;
```

**Members**

| Member Name | Description |
| --- | --- |
| end_of_stream | Whether all bitstreams have been sent. |
| pts | Timestamp of the bitstream packet. In μs. |
| len | Length of the bitstream packet. In bytes. |
| addr | Address of the bitstream packet. |

#### k_vdec_supplement_info

**Description**

Defines supplementary information for output frames.

**Syntax**

```c
typedef struct {
    k_payload_type type;
    k_bool is_valid_frame;
    k_bool end_of_stream;
} k_vdec_supplement_info;
```

**Members**

| Member Name | Description |
| --- | --- |
| type | Decoding protocol type enumeration value. |
| is_valid_frame | Whether it is a valid frame. |
| end_of_stream | End-of-stream flag. |

#### k_vdec_dsl_mode

**Description**

Defines the decoding downscale mode enumeration.

**Syntax**

```c
typedef enum {
    K_VDEC_DSL_MODE_BY_SIZE,
    K_VDEC_DSL_MODE_BY_RATIO,
    K_VDEC_DSL_MODE_BUTT
} k_vdec_dsl_mode;
```

**Members**

| Member Name | Description |
| --- | --- |
| K_VDEC_DSL_MODE_BY_SIZE | Downscales based on size. |
| K_VDEC_DSL_MODE_BY_RATIO | Downscales based on ratio. |

#### k_vdec_dsl_size

**Description**

Defines the decoding downscale parameter structure based on size.

**Syntax**

```c
typedef struct {
    k_u32 dsl_frame_width;
    k_u32 dsl_frame_height;
} k_vdec_dsl_size;
```

**Members**

| Member Name | Description |
| --- | --- |
| dsl_frame_width | Width after downscaling. |
| dsl_frame_height | Height after downscaling. |

#### k_vdec_dsl_ratio

**Description**

Defines the decoding downscale parameter structure based on ratio.

**Syntax**

```c
typedef struct {
    k_u8 dsl_ratio_hor;
    k_u8 dsl_ratio_ver;
} k_vdec_dsl_ratio;
```

**Members**

| Member Name | Description |
| --- | --- |
| dsl_frame_width | Horizontal downscale ratio. |
| dsl_frame_height | Vertical downscale ratio. |

#### k_vdec_downscale

**Description**

Defines the downscale structure.

**Syntax**

```c
typedef struct {
    k_vdec_dsl_mode dsl_mode;
    union
{
        k_vdec_dsl_size dsl_size;
        k_vdec_dsl_ratio dsl_ratio;
};
} k_vdec_downscale;
```

**Members**

| Member Name | Description |
| --- | --- |
| dsl_mode | Downscale mode enumeration. |
| dsl_size | Downscale parameter structure based on size. |
| dsl_ratio | Downscale parameter structure based on ratio. |

<a id="error-code"></a>

## Error Codes

Encoding API error codes

| Error Code | Macro Definition | Description |
| --- | --- | --- |
| 0xa0098001 | K_ERR_VENC_INVALID_DEVID | The device ID is outside the valid range |
| 0xa0098002 | K_ERR_VENC_INVALID_CHNID | The channel ID is outside the valid range |
| 0xa0098003 | K_ERR_VENC_ILLEGAL_PARAM | The parameter is outside the valid range |
| 0xa0098004 | K_ERR_VENC_EXIST | Attempts to request or create a device, channel, or resource that already exists |
| 0xa0098005 | K_ERR_VENC_UNEXIST | Attempts to use or destroy a device, channel, or resource that does not exist |
| 0xa0098006 | K_ERR_VENC_NULL_PTR | A null pointer is present in the function parameters |
| 0xa0098007 | K_ERR_VENC_NOT_CONFIG | The configuration has not been completed before use |
| 0xa0098008 | K_ERR_VENC_NOT_SUPPORT | Unsupported parameter or function |
| 0xa0098009 | K_ERR_VENC_NOT_PERM | The operation is not permitted, such as attempting to modify static configuration parameters |
| 0xa009800c | K_ERR_VENC_NOMEM | Memory allocation failed, such as when system memory is insufficient |
| 0xa009800d | K_ERR_VENC_NOBUF | Buffer allocation failed, such as when the requested data buffer is too large |
| 0xa009800e | K_ERR_VENC_BUF_EMPTY | There is no data in the buffer |
| 0xa009800f | K_ERR_VENC_BUF_FULL | The buffer is full of data |
| 0xa0098010 | K_ERR_VENC_NOTREADY | The system has not been initialized or the corresponding module has not been loaded |
| 0xa0098011 | K_ERR_VENC_BADADDR | The address is outside the valid range |
| 0xa0098012 | K_ERR_VENC_BUSY | The VENC system is busy |

Decoding API error codes

| Error Code | Macro Definition | Description |
| --- | --- | --- |
| 0xa00a8001 | K_ERR_VDEC_INVALID_DEVID | The device ID is outside the valid range |
| 0xa00a8002 | K_ERR_VDEC_INVALID_CHNID | The channel ID is outside the valid range |
| 0xa00a8003 | K_ERR_VDEC_ILLEGAL_PARAM | The parameter is outside the valid range |
| 0xa00a8004 | K_ERR_VDEC_EXIST | Attempts to request or create a device, channel, or resource that already exists |
| 0xa00a8005 | K_ERR_VDEC_UNEXIST | Attempts to use or destroy a device, channel, or resource that does not exist |
| 0xa00a8006 | K_ERR_VDEC_NULL_PTR | A null pointer is present in the function parameters |
| 0xa00a8007 | K_ERR_VDEC_NOT_CONFIG | The configuration has not been completed before use |
| 0xa00a8008 | K_ERR_VDEC_NOT_SUPPORT | Unsupported parameter or function |
| 0xa00a8009 | K_ERR_VDEC_NOT_PERM | The operation is not permitted, such as attempting to modify static configuration parameters |
| 0xa00a800c | K_ERR_VDEC_NOMEM | Memory allocation failed, such as when system memory is insufficient |
| 0xa00a800d | K_ERR_VDEC_NOBUF | Buffer allocation failed, such as when the requested data buffer is too large |
| 0xa00a800e | K_ERR_VDEC_BUF_EMPTY | There is no data in the buffer |
| 0xa00a800f | K_ERR_VDEC_BUF_FULL | The buffer is full of data |
| 0xa00a8010 | K_ERR_VDEC_NOTREADY | The system has not been initialized or the corresponding module has not been loaded |
| 0xa00a8011 | K_ERR_VDEC_BADADDR | The address is outside the valid range |
| 0xa00a8012 | K_ERR_VDEC_BUSY | The VDEC system is busy |

## Debugging Information

For multimedia memory management and system binding debugging information, please refer to 《K230 System Control API Reference》.
