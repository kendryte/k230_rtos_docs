# Image Rotation and Memory Copy (GSDMA) API Reference

## Overview

GSDMA provides two types of functionality: GDMA for image rotation and mirroring, and SDMA for memory copy and fill. The current user interface is located in `mpi_gsdma_api.h`, data types are located in `k_gsdma_comm.h`, and it links against `libgsdma.a`.

Applications submit operations as tasks and do not need to use the legacy channel creation, channel startup, and frame retrieval processes. If rotation or mirroring is only being configured for VO display, directly configure [the layer's `func` attribute](display.md#k_vo_layer_attr).

Except for pointer-returning interfaces, the following interfaces return `0` to indicate success and non-`0` to indicate failure. Before processing images, VB should be initialized and physical memory prepared; see [System Control](mpp_sys.md).

## API Reference

### Device Management

#### Initialization and Device Attributes

**Description**

Initializes/deinitializes GSDMA and sets or reads device attributes.

**Syntax**

```c
k_s32 kd_mpi_gsdma_init(void);
k_s32 kd_mpi_gsdma_deinit(void);
k_s32 kd_mpi_gsdma_set_dev_attr(k_gsdma_dev_attr_t *attr);
k_s32 kd_mpi_gsdma_get_dev_attr(k_gsdma_dev_attr_t *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| attr | Device attributes. `set` uses it as input, `get` uses it as output, and the type is `k_gsdma_dev_attr_t`. | Input/Output |

**Return Values**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the corresponding module error codes. |

**Requirements**

- Header file: `mpi_gsdma_api.h`
- Library file: `libgsdma.a`

**Notes**

Initialize before use, and deinitialize only after all tasks have completed. Device attributes are used for performance tuning and usually do not need to be modified by ordinary applications.

### Image Rotation and Mirroring

#### kd_mpi_gsdma_send_frame

**Description**

Rotates or mirrors the source image into the destination VB block provided by the application and returns the result through the destination frame description.

**Syntax**

```c
k_s32 kd_mpi_gsdma_send_frame(k_gdma_chn_cfg_t* cfg, k_video_frame_info* src_frame, k_video_frame_info* dst_frame, k_vb_blk_handle blk_handle, k_s32 timeout_ms);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| cfg | Rotation/mirroring configuration. Set `rotation`; there is no need to manually set the internally used `dst_type`. | Input |
| src_frame | Source image frame description. | Input |
| dst_frame | Destination image frame description. | Output |
| blk_handle | Destination VB block provided by the application. | Input |
| timeout_ms | Wait time in milliseconds; `-1` means wait indefinitely. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_gsdma_api.h`
- Library file: `libgsdma.a`

**Notes**

The destination block must have enough capacity to hold the processing result. The width and height are swapped for 90°/270° rotations. The source frame and destination VB block are managed by the caller.

#### kd_mpi_gsdma_send_buffer

**Description**

Writes the rotation or mirroring result to the specified physical memory.

**Syntax**

```c
k_s32 kd_mpi_gsdma_send_buffer(k_gdma_chn_cfg_t* cfg, k_video_frame_info* src_frame, k_u64 buffer_phys_addr, k_u64 buffer_size, k_s32 timeout_ms);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| cfg | Rotation/mirroring configuration. | Input |
| src_frame | Source image frame description. | Input |
| buffer_phys_addr | Destination physical address. | Input |
| buffer_size | Destination capacity in bytes. | Input |
| timeout_ms | Wait timeout in milliseconds. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_gsdma_api.h`
- Library file: `libgsdma.a`

### Memory Copying and Filling

#### kd_mpi_gsdma_sdma_memcpy

**Description**

Copies data between physical memory regions.

**Syntax**

```c
k_s32 kd_mpi_gsdma_sdma_memcpy(k_sdma_memcpy_t* cfg);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| cfg | Source/destination physical address, number of bytes to copy, and timeout configuration, of type `k_sdma_memcpy_t`. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_gsdma_api.h`
- Library file: `libgsdma.a`

#### kd_mpi_gsdma_sdma_memset

**Description**

Fills physical memory with a fixed value of 1, 2, or 4 bytes.

**Syntax**

```c
k_s32 kd_mpi_gsdma_sdma_memset(k_sdma_memset_t* cfg);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| cfg | Destination physical address, number of bytes, fill value, data width, and timeout configuration, of type `k_sdma_memset_t`. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_gsdma_api.h`
- Library file: `libgsdma.a`

#### kd_mpi_dma_memcpy / kd_mpi_dma_memset

**Description**

Provides auxiliary interfaces with parameter forms similar to those of `memcpy` and `memset`.

**Syntax**

```c
void *kd_mpi_dma_memcpy(void *dst, const void *src, size_t n);
void *kd_mpi_dma_memset(void *dst, int c, size_t n);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| dst | Destination pointer. | Input |
| src | Source pointer, used by the copy interface. | Input |
| c | Byte fill value, used by the fill interface. | Input |
| n | Number of bytes for the operation. | Input |

**Return Value**

Returns a pointer. Applications that require status codes should use the corresponding `kd_mpi_gsdma_sdma_*` interface.

**Requirements**

- Header file: `mpi_gsdma_api.h`
- Library file: `libgsdma.a`

**Notes**

Use the `kd_mpi_gsdma_sdma_*` interface when physical addresses, timeouts, and transfer status checks must be explicitly specified.

#### kd_mpi_gsdma_mem_transfer

**Description**

Performs one-dimensional or two-dimensional SDMA transfers. It is suitable for scenarios requiring fine-grained control over transfer parameters.

**Syntax**

```c
k_s32 kd_mpi_gsdma_mem_transfer(k_sdma_transfer_cfg_t* cfg);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| cfg | One-dimensional or two-dimensional transfer parameters, of type `k_sdma_transfer_cfg_t`. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_gsdma_api.h`
- Library file: `libgsdma.a`

## Data Types

### k_gsdma_dev_attr_t

**Members**

| `k_gsdma_dev_attr_t` Field | Type | Description |
| --- | --- | --- |
| `burst_len` | `k_u8` | Burst transfer length |
| `outstanding` | `k_u8` | Configuration for the number of outstanding transfers |
| `ckg_bypass` | `k_u8` | Clock gating bypass |
| `arbitration_weight` | `k_u32` | Arbitration weight |

### k_gdma_chn_cfg_t

**Members**

`rotation` specifies the rotation/mirroring mode, while `dst_type` is used internally by the interface. The rotation enumeration is defined as follows:

| Value | Description |
| --- | --- |
| `GDMA_ROTATE_NONE` | No rotation |
| `GDMA_ROTATE_DEGREE_0` | 0° |
| `GDMA_ROTATE_DEGREE_90` | 90° |
| `GDMA_ROTATE_DEGREE_180` | 180° |
| `GDMA_ROTATE_DEGREE_270` | 270° |
| `GDMA_ROTATE_MIRROR_HOR` | Horizontal mirroring |
| `GDMA_ROTATE_MIRROR_VER` | Vertical mirroring |

### k_sdma_memcpy_t

**Members**

| Member Name | Type | Description |
| --- | --- | --- |
| `dst_phys_addr` | `k_u64` | Destination physical address |
| `src_phys_addr` | `k_u64` | Source physical address |
| `size` | `k_u64` | Number of bytes to copy |
| `timeout_ms` | `k_s32` | Wait timeout in milliseconds |

### k_sdma_memset_t

**Members**

| `k_sdma_memset_t` Field | Type | Description |
| --- | --- | --- |
| `phys_addr` | `k_u64` | Destination physical address |
| `size` | `k_u64` | Number of bytes to fill |
| `data` | `k_u32` | Fill value |
| `data_size` | `k_sdma_data_size_e` | 1, 2, or 4 bytes of the fill value used each time |
| `timeout_ms` | `k_s32` | Wait timeout in milliseconds |

`data_size` can be `SDMA_DATA_SIZE_1_BYTE`, `SDMA_DATA_SIZE_2_BYTE`, or `SDMA_DATA_SIZE_4_BYTE`.

### k_sdma_transfer_cfg_t

**Members**

| `k_sdma_transfer_cfg_t` Field | Description |
| --- | --- |
| `src_addr`、`dst_addr` | Source and destination physical addresses; the field type is `void *` |
| `dimension` | `DIMENSION1` for one-dimensional and `DIMENSION2` for two-dimensional |
| `line_size` | Number of bytes transferred per line; total transfer length in one-dimensional mode |
| `line_num` | Number of lines in two-dimensional mode |
| `line_space` | Line spacing in two-dimensional mode |
| `user_data` | Data used in fixed-value fill mode |
| `timeout_ms` | Wait timeout in milliseconds |
| `ch_cfg` | Settings such as data mode, data width, and endianness |

The `ch_cfg` type is `k_sdma_ch_cfg_t`. Commonly used fields are `dat_mode`, `dat_size`, and `dat_endian`, whose enumerations are `k_sdma_data_mode_e`, `k_sdma_data_size_e`, and `k_sdma_data_endian_e`, respectively. Normal copy uses `SDMA_DATA_MODE_NORMAL_MODE`, while fixed-value fill uses `SDMA_DATA_MODE_FIXED_MODE`.

## Usage Example

After GSDMA initialization, the following function can copy application-allocated physical memory.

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

## Notes

After the CPU writes to the cache-mapped source image, call `kd_mpi_sys_mmz_flush_cache()` before submitting it to the DMA. Before the CPU reads the destination image written by the DMA through cache mapping, call `kd_mpi_sys_mmz_invalidate_cache()`. The source and destination memory must remain valid while the hardware is using it; an error or timeout cannot serve as proof that the hardware has stopped accessing it.

The interfaces on this page replace the channel-based interfaces in the legacy `mpi_dma_api.h`. Legacy interfaces such as `kd_mpi_dma_set_chn_attr()`, `kd_mpi_dma_start_chn()`, and `kd_mpi_dma_get_frame()` are not included in the current user API. New applications should be written using the task interfaces described above.
