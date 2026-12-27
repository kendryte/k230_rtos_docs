# PDM 麦克风阵列

头文件：`src/rtsmart/libs/rtsmart_hal/drivers/pdm_array/drv_pdm_array.h`

该接口采集通过 QSPI 连接的 Tang Nano 9K FPGA 麦克风阵列（要求设备 ID `0x00D1`、寄存器映射版本 `MAP_VERSION 4`，与旧版 V3 不兼容；升级 ioctl 布局后需同步重编内核、HAL 与应用）。板级配置决定总线和引脚。除读取帧数和释放实例外，以下函数成功时返回 `0`，失败时返回负错误码。

## 打开阵列与设备信息

```c
int drv_pdm_array_inst_create(int id, drv_pdm_array_inst_t *inst);
int drv_pdm_array_get_info(drv_pdm_array_inst_t inst, drv_pdm_array_info_t *info);
void drv_pdm_array_inst_destroy(drv_pdm_array_inst_t *inst);
```

`id` 对应 `/dev/pdm_array<id>`。每个阵列仅支持一个实例：设备已打开时返回 `-EBUSY`，阵列无响应或版本不匹配时返回 `-ENODEV`。通过 `info` 可获取麦克风槽位数（16 或 32）、FIFO 深度、`rates` 中前 `rate_count` 个支持采样率、当前链路时钟 `sck_hz`，以及 V4 扩展信息（`device_id`、`map_version`、`format_mask`（含 `DRV_PDM_ARRAY_FIFO_32BIT` 标志）、`link_config`、`audio_caps`、`diag_caps`、`page_mask`、`build_id`、`git_hash`、`build_flags`）。销毁实例会停止采集、关闭设备并将句柄置为 `NULL`。

## 采集配置与 V4 扩展启动

```c
int drv_pdm_array_start(drv_pdm_array_inst_t inst, const drv_pdm_array_cfg_t *cfg,
                        drv_pdm_array_stream_t *stream);
int drv_pdm_array_start_ext(drv_pdm_array_inst_t inst, const drv_pdm_array_cfg_t *cfg,
                            const drv_pdm_array_options_t *options, drv_pdm_array_stream_t *stream);
int drv_pdm_array_stop(drv_pdm_array_inst_t inst);
```

| `cfg` | 含义 |
| --- | --- |
| `rate` | 设备支持的采样率，单位 Hz |
| `format` | `DRV_PDM_ARRAY_FMT_S16`（2 字节）、`DRV_PDM_ARRAY_FMT_S24`（4 字节）、`DRV_PDM_ARRAY_FMT_S32`（4 字节） |
| `channel_mask` | 第 n 位选中麦克风 n，0 表示全部 |
| `watermark` | FIFO 中断阈值（帧），0 表示深度的一半，最大值为 FIFO 深度 |

`drv_pdm_array_start_ext()` 额外接收 `drv_pdm_array_options_t`（传入 `NULL` 或全零结构与 `drv_pdm_array_start()` 默认行为一致）：

| `options` | 含义 |
| --- | --- |
| `test` | `0` 为实时采集，`1..5` 为诊断信号源（位 12:8 指定单通道源） |
| `dc_mode` | 直流抑制：`0` 旁路，`1`/`2`/`3` 分别约 10/20/80 Hz 高通 |
| `map_count`、`map[32]` | 对前 `map_count` 个输出槽位进行通道重排，其余保持恒等映射 |
| `delay[32]` | 每个物理麦克风的 `0..63` PDM 采样周期延时（位于 `map` 之前） |
| `fir_profile` | 滤波器配置：`0` 补偿、`1` 常规、`2` 窄带语音、`3` 宽带语音 |
| `spike_set`、`spike_threshold` | 置 `spike_set=1` 覆盖默认毛刺阈值 1024；设为 `0` 关闭计数 |
| `mute_mask` | 初始物理麦克风静音掩码（不改变帧大小） |
| `limit_level` | 限幅阈值（S16 单位，`0` 旁路，`1..32767`） |
| `rx_phase` | 奇/偶接收相位半字节（各 `5..9`），`0` 使用默认 `0x88` |

无效参数返回 `-EINVAL`，当前 FPGA 镜像不支持所选能力时返回 `-ENOSYS`。建议传入 `stream` 获取实际帧布局。每帧按启用通道序号递增交错存放采样；S24 使用符号扩展，S32 在精简固件下低字节为 0。三种格式的 DC 满量程分别为 `±31250`（S16）、`±8000000`（S24）和 `±2048000000`（S32）。启动后滤波器预热约 100 毫秒；停止时丢弃未读帧。

## 读取与统计

```c
int drv_pdm_array_read(drv_pdm_array_inst_t inst, void *pcm, uint32_t frames,
                       int timeout_ms, uint32_t *first_index);
int drv_pdm_array_get_stats(drv_pdm_array_inst_t inst, drv_pdm_array_stats_t *stats);
```

为 `pcm` 至少分配 `frames * stream.frame_bytes` 字节。`timeout_ms` 为等待首帧的毫秒数，`0` 表示不等待，`-1` 表示一直等待。返回实际读取帧数（非字节数），超时返回 `0`，停止后返回 `-EPIPE`，链路错误返回 `-EIO` 或 `-EPROTO`。

一次读取只返回连续帧。可选输出 `first_index` 为从启动时 `0` 开始的首帧序号。若序号不连续，检查自上次启动以来的 `fpga_dropped`、`bad_frames`、`buffer_dropped`、`max_fifo_level` 及 `order_errors`（被拒绝的重复或倒退帧号计数）。

## 增益与实时斜坡控制

```c
int drv_pdm_array_set_gain(drv_pdm_array_inst_t inst, uint32_t first, uint32_t count, const uint16_t *gain);
int drv_pdm_array_set_gain_ramp(drv_pdm_array_inst_t inst, uint32_t first, uint32_t count,
                                const uint16_t *gain, uint32_t frames);
int drv_pdm_array_get_gain(drv_pdm_array_inst_t inst, uint32_t first, uint32_t count, uint16_t *gain);
```

从物理麦克风 `first` 开始读写 `count` 个无符号 Q4.12 增益值：`DRV_PDM_ARRAY_GAIN_UNITY`（`0x1000` / 4096）表示 0 dB，`0` 表示静音，`0xffff` 约为 +24.08 dB。实例创建后默认均为 0 dB，设置值在后续采集中持续保持直至更改或关闭。

- 停止状态下直接写入寄存器；采集期间若 FPGA 支持影子寄存器，`drv_pdm_array_set_gain()` 自动以 256 帧斜坡提交（不支持斜坡时按阶跃提交）。不支持在线增益或已有斜坡进行中时返回 `-EBUSY`。
- `drv_pdm_array_set_gain_ramp()` 支持显式指定过渡帧数 `frames`：`0`（阶跃）或采集期间的 `64`/`256`/`1024`（不支持斜坡时返回 `-ENOSYS`），提交成功后立即返回而不阻塞等待斜坡结束。
- `drv_pdm_array_get_gain()` 始终从 FPGA 读回已提交的目标增益（而非斜坡中间值）。

## 静音、极性、诊断与时序

```c
int drv_pdm_array_detect(drv_pdm_array_inst_t inst, uint32_t *disconnected);
int drv_pdm_array_set_polarity(drv_pdm_array_inst_t inst, uint32_t physical_mask);
int drv_pdm_array_set_mute(drv_pdm_array_inst_t inst, uint32_t physical_mask);
int drv_pdm_array_get_meters(drv_pdm_array_inst_t inst, drv_pdm_array_meters_t *meters);
int drv_pdm_array_get_timing(drv_pdm_array_inst_t inst, drv_pdm_array_timing_t *timing);
```

- `drv_pdm_array_detect()`：仅停止状态下调用，扫描疑似未连接或异常的物理输入，按物理麦克风位掩码写入 `*disconnected`。
- `drv_pdm_array_set_polarity()`：仅停止状态下调用，反转所选物理输入的极性，设置持续生效直至更改或关闭。
- `drv_pdm_array_set_mute()`：仅采集期间调用，按 256 帧斜坡更新物理静音掩码；单次调用只允许修改单个 16 通道分组（同时修改两个分组返回 `-EINVAL`，掩码未变化返回 `-EALREADY`，斜坡忙返回 `-EBUSY`）。
- `drv_pdm_array_get_meters()`：采集期间返回实时表计，停止后可读取冻结快照（通过 `snapshot` 与 `metric_caps` 判断有效性，下次启动清零），包含削波掩码 `clipped`、`drops`、`fifo_peak`、各通道峰值 `peak[]`、毛刺统计 `spikes[]`/`window_spikes[]`/`first_spike[]`、物理输入 PDM 密度 `pdm_ones[]`、RMS（`rms_q8[]`）和直流统计（`dc_q10[]`）。
- `drv_pdm_array_get_timing()`：当 `valid & 1` 时返回帧 0 对应的 48 MHz 时间戳 `epoch`（低 48 位）；当 `valid & 2` 时返回最近一次在线增益或静音生效的首帧序号 `apply_frame`。

## 用户 Flash 访问

```c
int drv_pdm_array_flash_read(drv_pdm_array_inst_t inst, unsigned index, uint32_t *value);
int drv_pdm_array_flash_program(drv_pdm_array_inst_t inst, unsigned index, uint32_t value);
int drv_pdm_array_flash_erase(drv_pdm_array_inst_t inst, unsigned slot);
```

仅在独占打开且停止采集时可用，用于访问 FPGA 的 2 个 User Flash 槽位（`slot` 为 `0` 或 `1`，每槽 512 个 32 位字）。`read`/`program` 的 `index` 为字索引 `0..1023`；`erase` 传入槽位号 `0` 或 `1`（HAL 内部换算为 `slot * 512`）。

参见[阵列采集示例](../../app_develop_guide/peripheral/pdm_array.md)。
