# 图像信号处理（ISP）API 参考

## 概述

ISP 接口用于图像处理设备控制、自动曝光区域和日夜模式判断。头文件为 `mpi_isp_api.h`，类型定义在 `k_isp_comm.h`，链接 `libisp.a`。

普通摄像头采集由 [VICAP](vicap.md) 管理流程。只有需要直接控制 ISP 或调试图像处理时，才需要使用本页的设备管理接口。除另有说明外，返回 `0` 表示成功，非 `0` 表示失败。

## API 参考

### 设备与采集

**描述**

管理 ISP 设备、采集流和输出帧。

**语法**

```c
k_s32 kd_mpi_isp_set_dev_attr(k_isp_dev dev_num, k_isp_dev_attr dev_attr);
k_s32 kd_mpi_isp_set_chn_attr(k_isp_dev dev_num, k_isp_chn chn_num,
                            k_isp_chn_attr chn_attr);
k_s32 kd_mpi_isp_init(k_isp_dev dev_num, void *database);
k_s32 kd_mpi_isp_deinit(k_isp_dev dev_num);
k_s32 kd_mpi_isp_connect(k_isp_dev dev_num);
k_s32 kd_mpi_isp_disconnect(k_isp_dev dev_num);
k_s32 kd_mpi_isp_start_stream(k_isp_dev dev_num);
k_s32 kd_mpi_isp_stop_stream(k_isp_dev dev_num);
k_s32 kd_mpi_isp_dump_frame(k_isp_dev dev_num, k_isp_chn chn_num,
                          k_vicap_dump_format foramt,
                          k_video_frame_info *vf_info, k_u32 milli_sec);
k_s32 kd_mpi_isp_dump_release(k_isp_dev dev_num, k_isp_chn chn_num,
                            const k_video_frame_info *vf_info);
k_s32 kd_mpi_isp_get_chn_buf_size(k_isp_dev dev_num, k_isp_chn chn_num);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| dev_num、chn_num | ISP 设备号、通道号。 | 输入 |
| dev_attr、chn_attr | 设备/通道属性，当前头文件标注这两个设置接口不生效，应通过 VICAP 配置采集参数。 | 输入 |
| database | 初始化使用的 ISP 数据库。 | 输入 |
| foramt | 抓帧格式。 | 输入 |
| vf_info | 抓帧时输出图像描述；释放时传回同一帧。 | 输入/输出 |
| milli_sec | 抓帧等待时间，单位为毫秒。 | 输入 |

**返回值**

`get_chn_buf_size()` 返回通道缓冲区大小或错误值；其他接口返回 `0` 表示成功、非 `0` 表示失败。

**需求**

- 头文件：`mpi_isp_api.h`
- 库文件：`libisp.a`

**注意事项**

每次成功 `dump_frame()` 后必须用相同设备、通道调用 `dump_release()`。

### 自动曝光区域（ROI）

**描述**

设置、读取或使能 AE 统计区域。

**语法**

```c
k_s32 kd_mpi_isp_ae_set_roi(k_isp_dev dev_num, k_isp_ae_roi user_roi);
k_s32 kd_mpi_isp_ae_get_roi(k_isp_dev dev_num, k_isp_ae_roi *user_roi);
k_s32 kd_mpi_isp_ae_roi_set_enable(k_isp_dev dev_num, k_bool enable);
k_s32 kd_mpi_isp_ae_set_roi_by_chn(k_isp_dev dev_num, k_isp_chn chn_num,
                                 k_isp_ae_roi user_roi);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| dev_num、chn_num | ISP 设备号、输出通道号。 | 输入 |
| user_roi | AE 区域；设置时按值传入，读取时通过指针输出。 | 输入/输出 |
| enable | 是否启用 ROI。 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_isp_api.h`
- 库文件：`libisp.a`

**注意事项**

`set_roi_by_chn()` 按指定输出通道设置区域，区域结构及坐标约束见 `k_isp_comm.h` 中的 `k_isp_ae_roi`。

<a id="day-night-detection"></a>

### 日夜模式判断

**描述**

读取曝光/颜色统计，或执行一次日夜切换判断。

**语法**

```c
k_s32 kd_mpi_isp_ir_query(k_isp_dev dev, k_isp_ir_meter *meter);
k_s32 kd_mpi_isp_ir_auto_run_once(k_isp_dev dev, k_isp_ir_auto_attr *attr);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| dev | ISP 设备号。 | 输入 |
| meter | 当前曝光和颜色统计，类型为 `k_isp_ir_meter`。 | 输出 |
| attr | 日夜判断条件及输出建议，类型为 `k_isp_ir_auto_attr`。 | 输入/输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_isp_api.h`
- 库文件：`libisp.a`

**注意事项**

`ir_query()` 不建议切换，也不控制 IR-Cut。`ir_auto_run_once()` 成功时只更新 `attr->suggest`，不直接切换 IR-Cut。应用负责对连续建议计数、执行切换并重新初始化 VICAP。IR-Cut 控制见 [Sensor](sensor.md#ir-cut-control)。

### 3A 和调试接口

**描述**

注册应用 3A 库、加载图像或执行调试命令。

**语法**

```c
k_s32 kd_mpi_isp_register_3alib(k_isp_dev dev_num,
    void *usr_awb_lib, void *usr_ae_lib, void *usr_af_lib);
k_s32 kd_mpi_isp_unregister_3alib(k_isp_dev dev_num);
k_s32 kd_mpi_isp_load_image(k_isp_dev dev_num,
                          const void *image_data, k_u32 data_len);
int kd_mpi_isp_tuning(char *command, k_u32 command_size,
                    char **response, k_u32 *response_size);
k_s32 kd_mpi_submodule_control(k_isp_dev dev_num);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| dev_num | ISP 设备号。 | 输入 |
| usr_awb_lib、usr_ae_lib、usr_af_lib | 应用提供的 AWB、AE、AF 库。 | 输入 |
| image_data、data_len | 输入图像数据及字节数。 | 输入 |
| command、command_size | 调试命令及长度。 | 输入 |
| response、response_size | 调试响应及长度。 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_isp_api.h`
- 库文件：`libisp.a`

**注意事项**

普通采集无需直接调用 `kd_mpi_submodule_control()`。

## 数据类型

### k_isp_ir_meter

**成员**

包含 `exposure_index`、积分时间、模拟/数字增益、曝光上限以及 `rg`、`bg` 比值。`exposure_index` 是当前曝光相对当前模式 AE 上限的比例。

### k_isp_ir_auto_attr

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `enable` | 是否启用判断；关闭时建议为 `K_ISP_IR_SWITCH_NONE` |
| `mode` | 应用上一次实际设置的 `K_IRCUT_MODE_COLOR` 或 `K_IRCUT_MODE_IR` |
| `day2night`、`night2day` | 彩色转红外、红外转彩色的曝光比例阈值 |
| `rg_min`、`rg_max`、`bg_min`、`bg_max` | 红外灯的颜色比值窗口，用于红外转彩色判断 |
| `suggest` | 输出：`K_ISP_IR_SWITCH_NONE`、`K_ISP_IR_SWITCH_TO_IR` 或 `K_ISP_IR_SWITCH_TO_COLOR` |

彩色转红外使用曝光比例判断；红外转彩色还需检查 R/G 或 B/G 是否在红外灯窗口之外。
