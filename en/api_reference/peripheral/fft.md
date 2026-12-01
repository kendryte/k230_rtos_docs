# Fast Fourier Transform (FFT) API Reference

## Overview

User-space access to the FFT hardware in the current SDK has been adjusted to use the RT-Smart HAL wrapper, with the public header file `drv_fft.h`.

The current interface has the following features:

- Open the `/dev/fft` device and obtain an instance handle through `drv_fft_open()`.
- `drv_fft_open()` pre-allocates input/output MMZ buffers, covering a maximum of 4096 points by default.
- Perform FFT calculations through `drv_fft_run()` or `drv_fft_fft()` / `drv_fft_ifft()`.
- The HAL handles MMZ buffer allocation, cache synchronization, and ioctl calls internally; the application layer only needs to provide input and output arrays.
- Supports querying and adjusting the internal DMA/MMZ buffer sizes of the HAL.
- Supports 64, 128, 256, 512, 1024, 2048, and 4096 points.
- Both input and output data use the `short` (`int16_t`) format.
- Supports three input formats: `RIRI`, `RRRR`, and `RR_II`, as well as two output formats: `RIRI_OUT` and `RR_II_OUT`.

### Header File and Linking

- Header file: `drv_fft.h`
- Sample projects typically include the FFT HAL library through `librtsmart_hal.mk`

### Interface Index

- [drv_fft_open](#drv_fft_open)
- [drv_fft_close](#drv_fft_close)
- [drv_fft_set_input_alloc_size](#drv_fft_set_input_alloc_size)
- [drv_fft_set_output_alloc_size](#drv_fft_set_output_alloc_size)
- [drv_fft_get_input_alloc_size](#drv_fft_get_input_alloc_size)
- [drv_fft_get_output_alloc_size](#drv_fft_get_output_alloc_size)
- [drv_fft_run](#drv_fft_run)
- [drv_fft_fft](#drv_fft_fft)
- [drv_fft_ifft](#drv_fft_ifft)

## API Reference

### drv_fft_open

**Description**

Opens the FFT device and creates a HAL instance.

**Syntax**

```c
int drv_fft_open(drv_fft_inst_t **inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| inst | Returns the FFT instance handle | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Negative value | Failure; returns a negative errno-style error code |

**Notes**

- Pair each successful `drv_fft_open()` call with a call to `drv_fft_close()` to release the instance.
- Opening fails if `/dev/fft` does not exist or the driver has not been initialized.
- The current implementation preallocates the input/output MMZ buffers during opening, with both defaulting to the capacity required for the maximum FFT scenario.

### drv_fft_close

**Description**

Closes the FFT device and releases the instance.

**Syntax**

```c
void drv_fft_close(drv_fft_inst_t **inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| inst | Address of the FFT instance handle to close | Input/Output |

**Return Value**

None.

**Notes**

- The function returns immediately if `NULL` is passed or `*inst == NULL`.
- After a successful call, `*inst` is set to `NULL`.
- `drv_fft_close()` also releases the internal MMZ input/output buffers.

### drv_fft_set_input_alloc_size

**Description**

Adjusts the size of the internal input MMZ buffer in the FFT HAL.

**Syntax**

```c
int drv_fft_set_input_alloc_size(drv_fft_inst_t *inst, uint32_t size);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| inst | FFT instance handle | Input |
| size | New input buffer size in bytes | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Negative value | Failure; returns a negative errno-style error code |

**Notes**

- If the current size already equals `size`, the function returns success immediately.
- If the adjustment succeeds, the old MMZ buffer is released and replaced with a new buffer.

### drv_fft_set_output_alloc_size

**Description**

Adjusts the size of the internal output MMZ buffer in the FFT HAL.

**Syntax**

```c
int drv_fft_set_output_alloc_size(drv_fft_inst_t *inst, uint32_t size);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| inst | FFT instance handle | Input |
| size | New output buffer size in bytes | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Negative value | Failure; returns a negative errno-style error code |

### drv_fft_get_input_alloc_size

**Description**

Gets the current input MMZ buffer size.

**Syntax**

```c
uint32_t drv_fft_get_input_alloc_size(const drv_fft_inst_t *inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |

### drv_fft_get_output_alloc_size

**Description**

Gets the current output MMZ buffer size.

- The query interfaces above return `0` when `inst == NULL`.
- By default, both the input and output buffers are preallocated after opening.

**Syntax**

```c
uint32_t drv_fft_get_output_alloc_size(const drv_fft_inst_t *inst);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `inst` | Driver instance handle. | Input |

### drv_fft_run

**Description**

Directly performs one FFT or IFFT operation using the mode specified in `drv_fft_cfg_t`.

**Syntax**

```c
int drv_fft_run(drv_fft_inst_t *inst, const drv_fft_cfg_t *cfg,
                const short *in_real, const short *in_imag,
                short *out_real, short *out_imag);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| inst | FFT instance handle | Input |
| cfg | FFT configuration structure; see [drv_fft_cfg_t](#drv_fft_cfg_t) | Input |
| in_real | Input real-part array with a length of `cfg->point` | Input |
| in_imag | Input imaginary-part array with a length of `cfg->point`; may be `NULL` when `input_mode == RRRR` | Input |
| out_real | Output real-part array with a length of `cfg->point` | Output |
| out_imag | Output imaginary-part array with a length of `cfg->point` | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Negative value | Failure; returns a negative errno-style error code |

**Notes**

- `cfg->point` supports only `64/128/256/512/1024/2048/4096`.
- `cfg->mode` determines whether FFT or IFFT is performed.
- Setting `timeout_ms` to `0` disables FFT timeout reporting; the current example uses `0` by default.
- If the input/output byte size required for the current operation exceeds the current internal buffer size, `-ENOMEM` is returned.
- In `RRRR` input mode, `in_imag` may be `NULL`.

### drv_fft_fft

**Description**

Performs FFT. This interface ignores the `cfg->mode` passed by the caller and forcibly sets it to `FFT_MODE` internally.

**Syntax**

```c
int drv_fft_fft(drv_fft_inst_t *inst, const drv_fft_cfg_t *cfg,
                const short *in_real, const short *in_imag,
                short *out_real, short *out_imag);
```

**Parameters**

Same as [drv_fft_run](#drv_fft_run).

### drv_fft_ifft

**Description**

Performs IFFT. This interface ignores the `cfg->mode` passed by the caller and forcibly sets it to `IFFT_MODE` internally.

**Syntax**

```c
int drv_fft_ifft(drv_fft_inst_t *inst, const drv_fft_cfg_t *cfg,
                 const short *in_real, const short *in_imag,
                 short *out_real, short *out_imag);
```

**Parameters**

Same as [drv_fft_run](#drv_fft_run).

## Data Types

### drv_fft_inst_t

**Description**

FFT HAL handle type, an opaque structure used only through pointers.

### drv_fft_cfg_t

**Description**

FFT runtime configuration.

**Syntax**

```c
typedef struct {
    uint32_t           point;
    k_fft_mode_e       mode;
    k_fft_input_mode_e input_mode;
    k_fft_out_mode_e   output_mode;
    uint16_t           shift;
    uint32_t           timeout_ms;
} drv_fft_cfg_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| point | FFT/IFFT number of points, supporting powers of 2 from `64 ~ 4096` |
| mode | Operating mode, see [k_fft_mode_e](#k_fft_mode_e) |
| input_mode | Input format, see [k_fft_input_mode_e](#k_fft_input_mode_e) |
| output_mode | Output format, see [k_fft_out_mode_e](#k_fft_out_mode_e) |
| shift | Scaling control bits for each stage |
| timeout_ms | Timeout configuration; `0` disables timeout reporting |

### k_fft_mode_e

**Syntax**

```c
typedef enum {
    FFT_MODE = 0,
    IFFT_MODE,
} k_fft_mode_e;
```

### k_fft_input_mode_e

**Syntax**

```c
typedef enum {
    RIRI = 0,
    RRRR,
    RR_II,
} k_fft_input_mode_e;
```

**Members**

| Member Name | Description |
| --- | --- |
| `RIRI` | Input is arranged as `real0, imag0, real1, imag1...` |
| `RRRR` | Real-only input, using only `in_real` |
| `RR_II` | All real components first, followed by all imaginary components |

### k_fft_out_mode_e

**Syntax**

```c
typedef enum {
    RIRI_OUT = 0,
    RR_II_OUT,
} k_fft_out_mode_e;
```

**Members**

| Member Name | Description |
| --- | --- |
| `RIRI_OUT` | Output is returned in interleaved format |
| `RR_II_OUT` | Output is split into `out_real[]` and `out_imag[]` |

## Usage Example

```c
#include <stdio.h>
#include <string.h>

#include "drv_fft.h"

int main(void)
{
    drv_fft_inst_t *inst = NULL;
    short in_real[512] = {0};
    short in_imag[512] = {0};
    short out_real[512] = {0};
    short out_imag[512] = {0};
    drv_fft_cfg_t cfg = {
        .point = 512,
        .mode = FFT_MODE,
        .input_mode = RIRI,
        .output_mode = RR_II_OUT,
        .shift = 0x555,
        .timeout_ms = 0,
    };

    if (drv_fft_open(&inst) != 0)
        return -1;

    printf("fft in alloc = %u, out alloc = %u\n",
           drv_fft_get_input_alloc_size(inst),
           drv_fft_get_output_alloc_size(inst));

    if (drv_fft_fft(inst, &cfg, in_real, in_imag, out_real, out_imag) != 0) {
        drv_fft_close(&inst);
        return -1;
    }

    drv_fft_close(&inst);
    return 0;
}
```

## Related Documentation

- FFT HAL regression example: `src/rtsmart/examples/peripheral/fft/test_fft.c`
- Audio spectrum display example: `src/rtsmart/examples/mpp/sample_fft_display/main.c`
- Peripheral example documentation: [FFT Peripheral Example](../../app_develop_guide/peripheral/fft.md)
- Media example documentation: [FFT Spectrum Display Example](../../app_develop_guide/media/fft.md)

## Buffer Size Recommendations

- By default, `drv_fft_open()` has already preallocated buffers for the maximum 4096-point scenario, so manual adjustment is usually unnecessary.
- If the HAL subsequently needs to run fixed-point FFTs in scenarios with lower memory usage, the internal buffers can be reduced via `drv_fft_set_input_alloc_size()` / `drv_fft_set_output_alloc_size()`.
- If the buffers have been manually reduced, subsequently running an FFT with a larger number of points or a larger input layout will cause `drv_fft_run()` to return `-ENOMEM`.
