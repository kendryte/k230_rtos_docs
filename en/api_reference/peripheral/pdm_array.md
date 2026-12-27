# PDM Microphone Array

Header file: `src/rtsmart/libs/rtsmart_hal/drivers/pdm_array/drv_pdm_array.h`

This interface captures audio from the Tang Nano 9K FPGA microphone array connected via QSPI (device ID `0x00D1` and register map version `MAP_VERSION 4` are required; it is incompatible with the older V3 version; after upgrading the ioctl layout, the kernel, HAL, and applications must be rebuilt together). The board configuration determines the bus and pins. Except for retrieving the frame count and destroying the instance, the following functions return `0` on success and a negative error code on failure.

## Opening the Array and Retrieving Device Information

```c
int drv_pdm_array_inst_create(int id, drv_pdm_array_inst_t *inst);
int drv_pdm_array_get_info(drv_pdm_array_inst_t inst, drv_pdm_array_info_t *info);
void drv_pdm_array_inst_destroy(drv_pdm_array_inst_t *inst);
```

`id` corresponds to `/dev/pdm_array<id>`. Each array supports only one instance: `-EBUSY` is returned if the device is already open, and `-ENODEV` is returned if the array is unresponsive or the version does not match. `info` provides the number of microphone slots (16 or 32), FIFO depth, the first `rate_count` supported sample rates in `rates`, the current link clock `sck_hz`, and V4 extended information (`device_id`, `map_version`, `format_mask` (including the `DRV_PDM_ARRAY_FIFO_32BIT` flag), `link_config`, `audio_caps`, `diag_caps`, `page_mask`, `build_id`, `git_hash`, `build_flags`). Destroying the instance stops capture, closes the device, and sets the handle to `NULL`.

## Capture Configuration and V4 Extended Startup

```c
int drv_pdm_array_start(drv_pdm_array_inst_t inst, const drv_pdm_array_cfg_t *cfg,
                        drv_pdm_array_stream_t *stream);
int drv_pdm_array_start_ext(drv_pdm_array_inst_t inst, const drv_pdm_array_cfg_t *cfg,
                            const drv_pdm_array_options_t *options, drv_pdm_array_stream_t *stream);
int drv_pdm_array_stop(drv_pdm_array_inst_t inst);
```

| `cfg` | Meaning |
| --- | --- |
| `rate` | Sample rate supported by the device, in Hz |
| `format` | `DRV_PDM_ARRAY_FMT_S16` (2 bytes), `DRV_PDM_ARRAY_FMT_S24` (4 bytes), `DRV_PDM_ARRAY_FMT_S32` (4 bytes) |
| `channel_mask` | Bit n selects microphone n; 0 means all microphones |
| `watermark` | FIFO interrupt threshold (frames); 0 means half the depth; the maximum value is the FIFO depth |

`drv_pdm_array_start_ext()` additionally accepts `drv_pdm_array_options_t` (passing `NULL` or an all-zero structure produces the same default behavior as `drv_pdm_array_start()`):

| `options` | Meaning |
| --- | --- |
| `test` | `0` for real-time capture; `1..5` for diagnostic signal sources (bits 12:8 specify the single-channel source) |
| `dc_mode` | DC suppression: `0` bypasses it; `1`/`2`/`3` enable approximately 10/20/80 Hz high-pass filtering, respectively |
| `map_count`, `map[32]` | Rearranges the channels of the first `map_count` output slots; all remaining slots retain the identity mapping |
| `delay[32]` | PDM sampling-cycle delay of `0..63` for each physical microphone (applied before `map`) |
| `fir_profile` | Filter configuration: `0` compensation, `1` standard, `2` narrowband speech, `3` wideband speech |
| `spike_set`, `spike_threshold` | Setting `spike_set=1` overrides the default spike threshold of 1024; setting it to `0` disables counting |
| `mute_mask` | Initial physical microphone mute mask (does not change the frame size) |
| `limit_level` | Clipping threshold (S16 units; `0` bypasses it; `1..32767`) |
| `rx_phase` | Odd/even receive phase nibbles (each `5..9`); `0` uses the default `0x88` |

Invalid parameters return `-EINVAL`, and `-ENOSYS` is returned if the current FPGA image does not support the selected capability. It is recommended to pass `stream` to obtain the actual frame layout. Samples in each frame are interleaved in ascending order of enabled channel index; S24 uses sign extension, and the low byte of S32 is 0 in the reduced firmware. The DC full-scale values for the three formats are `±31250` (S16), `±8000000` (S24), and `±2048000000` (S32), respectively. After startup, the filter warms up for approximately 100 ms; unread frames are discarded when stopping.

## Reading and Statistics

```c
int drv_pdm_array_read(drv_pdm_array_inst_t inst, void *pcm, uint32_t frames,
                       int timeout_ms, uint32_t *first_index);
int drv_pdm_array_get_stats(drv_pdm_array_inst_t inst, drv_pdm_array_stats_t *stats);
```

Allocate at least `frames * stream.frame_bytes` bytes for `pcm`. `timeout_ms` is the number of milliseconds to wait for the first frame; `0` means do not wait, and `-1` means wait indefinitely. The return value is the number of frames actually read (not the number of bytes); `0` is returned on timeout, `-EPIPE` after stopping, and `-EIO` or `-EPROTO` on a link error.

A single read returns only consecutive frames. The optional `first_index` output is the index of the first frame, starting from `0` at startup. If the indices are not consecutive, inspect `fpga_dropped`, `bad_frames`, `buffer_dropped`, `max_fifo_level`, and `order_errors` (the count of rejected duplicate or backward frame indices) since the previous startup.

## Gain and Real-Time Ramp Control

```c
int drv_pdm_array_set_gain(drv_pdm_array_inst_t inst, uint32_t first, uint32_t count, const uint16_t *gain);
int drv_pdm_array_set_gain_ramp(drv_pdm_array_inst_t inst, uint32_t first, uint32_t count,
                                const uint16_t *gain, uint32_t frames);
int drv_pdm_array_get_gain(drv_pdm_array_inst_t inst, uint32_t first, uint32_t count, uint16_t *gain);
```

Read and write `count` unsigned Q4.12 gain values starting from physical microphone `first`: `DRV_PDM_ARRAY_GAIN_UNITY` (`0x1000` / 4096) represents 0 dB, `0` represents mute, and `0xffff` represents approximately +24.08 dB. After instance creation, all gains default to 0 dB, and the set values remain in effect during subsequent capture until changed or closed.

- While stopped, values are written directly to the registers; during capture, if the FPGA supports shadow registers, `drv_pdm_array_set_gain()` automatically submits the values using a 256-frame ramp (or as a step if ramping is unsupported). `-EBUSY` is returned if online gain adjustment is unsupported or a ramp is already in progress.
- `drv_pdm_array_set_gain_ramp()` supports explicitly specifying the number of transition frames as `frames`: `0` (step) or `64`/`256`/`1024` during capture (`-ENOSYS` is returned if ramping is unsupported). The function returns immediately after a successful submission without blocking until the ramp completes.
- `drv_pdm_array_get_gain()` always reads back the committed target gain from the FPGA, rather than an intermediate ramp value.

## Mute, Polarity, Diagnostics, and Timing

```c
int drv_pdm_array_detect(drv_pdm_array_inst_t inst, uint32_t *disconnected);
int drv_pdm_array_set_polarity(drv_pdm_array_inst_t inst, uint32_t physical_mask);
int drv_pdm_array_set_mute(drv_pdm_array_inst_t inst, uint32_t physical_mask);
int drv_pdm_array_get_meters(drv_pdm_array_inst_t inst, drv_pdm_array_meters_t *meters);
int drv_pdm_array_get_timing(drv_pdm_array_inst_t inst, drv_pdm_array_timing_t *timing);
```

- `drv_pdm_array_detect()`: Can only be called while stopped; scans for physical inputs that may be disconnected or abnormal and writes the physical microphone bitmask to `*disconnected`.
- `drv_pdm_array_set_polarity()`: Can only be called while stopped; inverts the polarity of the selected physical inputs, and the setting remains in effect until changed or closed.
- `drv_pdm_array_set_mute()`: Can only be called during capture; updates the physical mute mask using a 256-frame ramp. A single call may modify only one 16-channel group (`-EINVAL` is returned if both groups are modified simultaneously, `-EALREADY` if the mask is unchanged, and `-EBUSY` if a ramp is busy).
- `drv_pdm_array_get_meters()`: Returns real-time meters during capture; after stopping, it can return a frozen snapshot (use `snapshot` and `metric_caps` to determine validity; the data is cleared at the next startup). It includes the clipping mask `clipped`, `drops`, `fifo_peak`, per-channel peaks `peak[]`, spike statistics `spikes[]`/`window_spikes[]`/`first_spike[]`, physical-input PDM density `pdm_ones[]`, RMS (`rms_q8[]`), and DC statistics (`dc_q10[]`).
- `drv_pdm_array_get_timing()`: When `valid & 1`, returns the 48 MHz `epoch` timestamp (lower 48 bits) corresponding to frame 0; when `valid & 2`, returns the index of the first frame in which the most recent online gain or mute adjustment took effect as `apply_frame`.

## User Flash Access

```c
int drv_pdm_array_flash_read(drv_pdm_array_inst_t inst, unsigned index, uint32_t *value);
int drv_pdm_array_flash_program(drv_pdm_array_inst_t inst, unsigned index, uint32_t value);
int drv_pdm_array_flash_erase(drv_pdm_array_inst_t inst, unsigned slot);
```

These functions are available only when the device is exclusively open and capture is stopped. They access the FPGA's two User Flash slots (`slot` is `0` or `1`, with 512 32-bit words per slot). The `index` for `read`/`program` is a word index in the range `0..1023`; `erase` takes a slot number of `0` or `1` (the HAL internally converts this to `slot * 512`).

See [Array Capture Example](../../app_develop_guide/peripheral/pdm_array.md).
