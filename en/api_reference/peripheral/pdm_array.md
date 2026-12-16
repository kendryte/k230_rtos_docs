# PDM Microphone Array

Header file: `src/rtsmart/libs/rtsmart_hal/drivers/pdm_array/drv_pdm_array.h`

This interface collects data from an FPGA microphone array connected via QSPI. The bus and pins are determined by the board configuration. In addition to retrieving the frame count and destroying the instance, the following functions return `0` on success and a negative error code on failure.

## Opening the Array

```c
int drv_pdm_array_inst_create(int id, drv_pdm_array_inst_t *inst);
int drv_pdm_array_get_info(drv_pdm_array_inst_t inst, drv_pdm_array_info_t *info);
void drv_pdm_array_inst_destroy(drv_pdm_array_inst_t *inst);
```

`id` corresponds to `/dev/pdm_array<id>`. Each array supports only one instance. It returns `-EBUSY` when the device is already open and `-ENODEV` when the array is unresponsive. Use `info` to obtain the number of microphones, FIFO depth, and the first `rate_count` available sampling rates in `rates`. Destroying the instance stops acquisition, closes the device, and sets the handle to `NULL`.

## Acquisition Configuration

```c
int drv_pdm_array_start(drv_pdm_array_inst_t inst, const drv_pdm_array_cfg_t *cfg,
                        drv_pdm_array_stream_t *stream);
int drv_pdm_array_stop(drv_pdm_array_inst_t inst);
```

| `cfg` | Meaning |
| --- | --- |
| `rate` | Sampling rate supported by the device, in Hz |
| `format` | `DRV_PDM_ARRAY_FMT_S16` (2 bytes), `DRV_PDM_ARRAY_FMT_S24`, `DRV_PDM_ARRAY_FMT_S32` (4 bytes) |
| `channel_mask` | Bit n selects microphone n; 0 selects all |
| `watermark` | FIFO interrupt threshold (frames); 0 means half the depth, and the maximum value is the FIFO depth |

Unsupported configurations return `-EINVAL`. It is recommended to pass in `stream` to obtain the actual layout. Each frame stores one sample from each enabled channel interleaved in increasing microphone index order. S24 uses sign extension, while S32 left-shifts the 24-bit sample by 8 bits. After startup, the filter warms up for approximately 100 milliseconds; any unread frames are discarded when stopped.

## Reading and Statistics

```c
int drv_pdm_array_read(drv_pdm_array_inst_t inst, void *pcm, uint32_t frames,
                       int timeout_ms, uint32_t *first_index);
int drv_pdm_array_get_stats(drv_pdm_array_inst_t inst, drv_pdm_array_stats_t *stats);
```

Allocate at least `frames * stream.frame_bytes` bytes for `pcm`. `timeout_ms` is the number of milliseconds to wait for the first frame; `0` means do not wait, and `-1` means wait indefinitely. The actual number of frames is returned (not the number of bytes); `0` is returned on timeout, `-EPIPE` after stopping, and `-EIO` or `-EPROTO` on a link error.

A single read returns only contiguous frames. The optional output `first_index` is the index of the first frame, starting from 0 at startup. If the indices are not contiguous, check `fpga_dropped`, `bad_frames`, and `buffer_dropped` since the last startup.

## Gain

```c
int drv_pdm_array_set_gain(drv_pdm_array_inst_t inst, uint32_t first, uint32_t count, const uint16_t *gain);
int drv_pdm_array_get_gain(drv_pdm_array_inst_t inst, uint32_t first, uint32_t count, uint16_t *gain);
```

Read and write `count` unsigned Q4.12 gain values starting from microphone `first`. `DRV_PDM_ARRAY_GAIN_UNITY` (4096) represents 0 dB, and 0 represents mute. Gain can be read during acquisition, but setting the gain returns `-EBUSY`. See the [Array Acquisition Example](../../app_develop_guide/peripheral/pdm_array.md).
