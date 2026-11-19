# USB Video (UVC) API Reference

## Overview

The UVC interface is used to capture video from USB cameras (Host) or provide video to USB hosts (Device). The header file is `mpi_uvc_api.h`, and the library to link is `libuvc.a`. The actual role and device support depend on the firmware USB configuration.

## API Reference

### UVC Host

Typical flow: select a device → initialize the format → start → acquire/release frames → exit.

#### Device and Frame Management

**Description**

Select a USB camera, start capture, and acquire and release frames.

**Syntax**

```c
int uvc_host_select_device(unsigned int index);
int uvc_host_init(struct uvc_format *fmt);
int uvc_host_start_stream(void);
int uvc_host_get_frame(struct uvc_frame *frame, unsigned int timeout_ms);
int uvc_host_put_frame(struct uvc_frame *frame);
void uvc_host_exit(void);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| index | Corresponds to `/dev/video<index>` and must be less than `UVC_HOST_MAX_DEVICES`, which is currently `8`. | Input |
| fmt | Capture format. It is recommended to select from the list of formats supported by the device. | Input |
| frame | Outputs frame information when acquiring and receives the same frame back when releasing it. | Input/Output |
| timeout_ms | Waiting time in milliseconds. | Input |

**Return Value**

Status interfaces return `0` on success and a negative value on failure; `exit()` has no return value. Selecting an invalid index returns `-EINVAL`, while selecting a device when already initialized returns `-EBUSY`.

**Requirements**

- Header file: `mpi_uvc_api.h`
- Library file: `libuvc.a`

**Notes**

`video0` is selected by default. Devices can only be selected while in the stopped state; the selection is retained after exit and reinitialization. A valid index does not guarantee that the node exists. Every successfully acquired frame must be released in a paired manner, and it must not be accessed after being released.

#### Device and Format Queries

**Description**

Read device information and enumerate available formats.

**Syntax**

```c
int uvc_host_get_devinfo(char *info, int len);
int uvc_host_get_formats(struct uvc_format **fmts);
void uvc_host_free_formats(struct uvc_format **fmts);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| info、len | Caller-provided string buffer and its capacity in bytes. | Input/Output |
| fmts | Outputs an array of formats. After use, pass it to `free_formats()` to free it. | Output |

**Return Value**

`get_devinfo()` returns `0` on success; `get_formats()` returns the number of formats or an error value; `free_formats()` has no return value.

**Requirements**

- Header file: `mpi_uvc_api.h`
- Library file: `libuvc.a`

#### Raw Frame Conversion

**Description**

Convert supported raw UVC images to NV12, RGB565, or YUYV.

**Syntax**

```c
int uvc_host_raw_to_nv12(const struct uvc_frame *frame, void *dst, size_t dst_len);
int uvc_host_raw_to_rgb565(const struct uvc_frame *frame, void *dst, size_t dst_len);
int uvc_host_raw_to_yuyv(const struct uvc_frame *frame, void *dst, size_t dst_len);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| frame | Source frame that has been acquired but not yet released. | Input |
| dst | Caller-provided destination buffer. | Output |
| dst_len | Destination capacity in bytes. | Input |

**Return Value**

`0` indicates success, and a negative value indicates failure.

**Requirements**

- Header file: `mpi_uvc_api.h`
- Library file: `libuvc.a`

**Notes**

Release the source frame only after the conversion is complete. MJPEG-compressed frames must be decoded first and cannot be used directly with these conversion interfaces.

### UVC Device

#### Device and Send Buffer

**Description**

Initializes a USB video device, creates a transmission pool, and submits video to the host.

**Syntax**

```c
int uvc_device_init(void);
void uvc_device_deinit(void);
int uvc_device_create_buffer_pool(uint32_t buffer_size, uint32_t buffer_count);
int uvc_device_conf(struct uvc_device_conf_t *cfg);
int uvc_device_start();
int uvc_device_stop();
int uvc_device_get_state(int *opened);
int uvc_device_get_buf(uint32_t **buffer, uint32_t *max_size);
int uvc_device_put_buf(uint32_t *buffer, uint32_t size);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| buffer_size、buffer_count | Size of a single block in bytes and number of buffer blocks. | Input |
| cfg | Configuration structure, currently containing `int frame_rate`. | Input |
| opened | Host open status, read as output on success. | Output |
| buffer、max_size | `get_buf` outputs a writable pointer and the maximum byte capacity. | Output |
| buffer、size | `put_buf` submits a filled buffer and the number of valid bytes. | Input |

**Return Value**

The status interfaces return `0` on success and a negative value on failure; `deinit()` has no return value.

**Requirements**

- Header file: `mpi_uvc_api.h`
- Library file: `libuvc.a`

**Notes**

After initialization, create the transmission pool and configure it. Once started, obtain a buffer, fill it with data in the format negotiated by the host, and submit it. Writes and submissions must not exceed the obtained capacity. When finished, stop first, and then deinitialize.

## Data Types

**Members**

| Type | Fields and Description |
| --- | --- |
| `struct uvc_format` | `width`, `height`, `fourcc`, `frameinterval`. The frame interval uses units of 100 ns. Available FOURCC macros include YUY2, UYVY, NV12, I420, and MJPEG. |
| `struct uvc_frame` | Buffer index `index`, number of valid bytes `bytesused`, data pointer `userptr`, and the `v_info` / `v_stream` union. |
| `struct uvc_device_conf_t` | `int frame_rate`. |
