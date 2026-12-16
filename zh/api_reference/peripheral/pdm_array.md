# PDM 麦克风阵列

头文件: `src/rtsmart/libs/rtsmart_hal/drivers/pdm_array/drv_pdm_array.h`

该接口采集通过 QSPI 连接的 FPGA 麦克风阵列。板级配置决定总线和引脚。除读取帧数和释放实例外，以下函数成功时返回 `0`，失败时返回负错误码。

## 打开阵列

```c
int drv_pdm_array_inst_create(int id, drv_pdm_array_inst_t *inst);
int drv_pdm_array_get_info(drv_pdm_array_inst_t inst, drv_pdm_array_info_t *info);
void drv_pdm_array_inst_destroy(drv_pdm_array_inst_t *inst);
```

`id` 对应 `/dev/pdm_array<id>`。每个阵列仅支持一个实例。设备已打开时返回 `-EBUSY`，阵列无响应时返回 `-ENODEV`。通过 `info` 获取麦克风数量、FIFO 深度以及 `rates` 中前 `rate_count` 个可用采样率。销毁实例会停止采集、关闭设备并将句柄置为 `NULL`。

## 采集配置

```c
int drv_pdm_array_start(drv_pdm_array_inst_t inst, const drv_pdm_array_cfg_t *cfg,
                        drv_pdm_array_stream_t *stream);
int drv_pdm_array_stop(drv_pdm_array_inst_t inst);
```

| `cfg` | 含义 |
| --- | --- |
| `rate` | 设备支持的采样率，单位 Hz |
| `format` | `DRV_PDM_ARRAY_FMT_S16` (2 字节), `DRV_PDM_ARRAY_FMT_S24`, `DRV_PDM_ARRAY_FMT_S32` (4 字节) |
| `channel_mask` | 第 n 位选中麦克风 n，0 表示全部 |
| `watermark` | FIFO 中断阈值（帧），0 表示深度的一半，最大值为 FIFO 深度 |

不支持的配置返回 `-EINVAL`。建议传入 `stream` 获取实际布局。每帧按麦克风编号递增顺序交错存放各启用通道的一个采样。S24 使用符号扩展，S32 将 24 位采样左移 8 位。启动后滤波器预热约 100 毫秒；停止时丢弃未读帧。

## 读取与统计

```c
int drv_pdm_array_read(drv_pdm_array_inst_t inst, void *pcm, uint32_t frames,
                       int timeout_ms, uint32_t *first_index);
int drv_pdm_array_get_stats(drv_pdm_array_inst_t inst, drv_pdm_array_stats_t *stats);
```

为 `pcm` 至少分配 `frames * stream.frame_bytes` 字节。`timeout_ms` 为等待首帧的毫秒数，`0` 表示不等待，`-1` 表示一直等待。返回实际帧数（非字节数），超时返回 `0`，停止后返回 `-EPIPE`，链路错误返回 `-EIO` 或 `-EPROTO`。

一次读取只返回连续帧。可选输出 `first_index` 是从启动时的 0 开始的首帧序号。若序号不连续，检查自上次启动以来的 `fpga_dropped`、`bad_frames` 和 `buffer_dropped`。

## 增益

```c
int drv_pdm_array_set_gain(drv_pdm_array_inst_t inst, uint32_t first, uint32_t count, const uint16_t *gain);
int drv_pdm_array_get_gain(drv_pdm_array_inst_t inst, uint32_t first, uint32_t count, uint16_t *gain);
```

从麦克风 `first` 开始读写 `count` 个无符号 Q4.12 增益值。`DRV_PDM_ARRAY_GAIN_UNITY`（4096）表示 0 dB，0 表示静音。采集时可读取增益，但设置增益会返回 `-EBUSY`。参见[阵列采集示例](../../app_develop_guide/peripheral/pdm_array.md)。
