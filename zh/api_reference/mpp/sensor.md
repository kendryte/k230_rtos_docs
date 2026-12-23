# 图像传感器（Sensor）API 参考

## 概述

Sensor API 用于完成图像传感器设备的打开、上电、初始化、模式切换、寄存器读写以及运行期参数调节。这组接口主要对应传感器驱动控制面，通常与 VICAP、ISP 一起使用。

HDR 多曝光没有单独的开关函数。应用按传感器类型选中 DOL 模式后，曝光和增益仍调用现有接口，用数组下标区分长帧、短帧和极短帧。详见 [HDR](#hdr)。

当前 API 头文件位于 `src/rtsmart/mpp/userapps/api/mpi_sensor_api.h`，相关数据类型定义位于 `k_sensor_comm.h` 和 `k_vicap_comm.h`。

## 代码位置

- 头文件：`src/rtsmart/mpp/userapps/api/mpi_sensor_api.h`
- 相关类型：`src/rtsmart/mpp/include/comm/k_sensor_comm.h`
- VICAP 相关类型：`src/rtsmart/mpp/include/comm/k_vicap_comm.h`

## 快速索引

### 设备生命周期管理

- [kd_mpi_sensor_open](#kd_mpi_sensor_open)
- [kd_mpi_sensor_close](#kd_mpi_sensor_close)
- [kd_mpi_sensor_power_set](#kd_mpi_sensor_power_set)
- [kd_mpi_sensor_init](#kd_mpi_sensor_init)
- [kd_mpi_sensor_stream_enable](#kd_mpi_sensor_stream_enable)

### 设备信息与模式管理

- [kd_mpi_sensor_id_get](#kd_mpi_sensor_id_get)
- [kd_mpi_sensor_mode_get](#kd_mpi_sensor_mode_get)
- [kd_mpi_sensor_mode_set](#kd_mpi_sensor_mode_set)
- [kd_mpi_sensor_mode_enum](#kd_mpi_sensor_mode_enum)
- [kd_mpi_sensor_caps_get](#kd_mpi_sensor_caps_get)
- [kd_mpi_sensor_connection_check](#kd_mpi_sensor_connection_check)
- [kd_mpi_sensor_adapt_get](#kd_mpi_sensor_adapt_get)
- [kd_mpi_sensor_adapt_get_ex](#kd_mpi_sensor_adapt_get_ex)

### 寄存器访问

- [kd_mpi_sensor_reg_read](#kd_mpi_sensor_reg_read)
- [kd_mpi_sensor_reg_write](#kd_mpi_sensor_reg_write)

### 曝光与增益控制

- [kd_mpi_sensor_again_set](#kd_mpi_sensor_again_set)
- [kd_mpi_sensor_again_get](#kd_mpi_sensor_again_get)
- [kd_mpi_sensor_dgain_set](#kd_mpi_sensor_dgain_set)
- [kd_mpi_sensor_dgain_get](#kd_mpi_sensor_dgain_get)
- [kd_mpi_sensor_intg_time_set](#kd_mpi_sensor_intg_time_set)
- [kd_mpi_sensor_intg_time_get](#kd_mpi_sensor_intg_time_get)
- [kd_mpi_sensor_get_exposure_time_range](#kd_mpi_sensor_get_exposure_time_range)
- [kd_mpi_sensor_get_gain_range](#kd_mpi_sensor_get_gain_range)

### 帧率控制

- [kd_mpi_sensor_fps_set](#kd_mpi_sensor_fps_set)
- [kd_mpi_sensor_fps_get](#kd_mpi_sensor_fps_get)

### 图像质量控制

- [kd_mpi_sensor_isp_status_get](#kd_mpi_sensor_isp_status_get)
- [kd_mpi_sensor_blc_set](#kd_mpi_sensor_blc_set)
- [kd_mpi_sensor_wb_set](#kd_mpi_sensor_wb_set)
- [kd_mpi_sensor_tpg_set](#kd_mpi_sensor_tpg_set)
- [kd_mpi_sensor_tpg_get](#kd_mpi_sensor_tpg_get)
- [kd_mpi_sensor_expand_curve_get](#kd_mpi_sensor_expand_curve_get)
- [kd_mpi_sensor_mirror_set](#kd_mpi_sensor_mirror_set)

### OTP 与对焦控制

- [kd_mpi_sensor_otpdata_get](#kd_mpi_sensor_otpdata_get)
- [kd_mpi_sensor_otpdata_set](#kd_mpi_sensor_otpdata_set)
- [kd_mpi_sensor_set_focus_pos](#kd_mpi_sensor_set_focus_pos)
- [kd_mpi_sensor_get_focus_pos](#kd_mpi_sensor_get_focus_pos)
- [kd_mpi_sensor_get_focus_caps](#kd_mpi_sensor_get_focus_caps)
- [kd_mpi_sensor_set_focus_power](#kd_mpi_sensor_set_focus_power)

### 信息查询接口

- [kd_mpi_sensor_list_mode](#kd_mpi_sensor_list_mode)
- [kd_mpi_sensor_get_exposure_time_range](#kd_mpi_sensor_get_exposure_time_range)
- [kd_mpi_sensor_get_gain_range](#kd_mpi_sensor_get_gain_range)
- [kd_mpi_sensor_get_focus_caps](#kd_mpi_sensor_get_focus_caps)

### HDR

- [HDR](#hdr)

### IR-Cut

- [IR-Cut 控制](#ir-cut-control)
- [k_ircut_ctrl_type](#k_ircut_ctrl_type)
- [k_sensor_ircut_caps](#k_sensor_ircut_caps)

## API 参考

### 设备生命周期管理

#### kd_mpi_sensor_open

**描述**

打开传感器设备。

**语法**

```c
k_s32 kd_mpi_sensor_open(const char *sensor_name);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `sensor_name` | 类型：`const char*`。传感器名称（如 "gc2093_csi2"） | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `>= 0` | 传感器文件描述符（fd） |
| `< 0` | 失败，返回错误码 |

**注意事项**

- 返回的 fd 用于后续所有 sensor 操作
- 使用完成后必须调用 `kd_mpi_sensor_close()` 关闭设备
- 传感器名称必须与驱动中注册的名称匹配

**示例**

```c
k_s32 fd = kd_mpi_sensor_open("gc2093_csi2");
if (fd < 0) {
    printf("Failed to open sensor\n");
    return -1;
}
// 使用 fd 进行后续操作
kd_mpi_sensor_close(fd);
```

#### kd_mpi_sensor_close

**描述**

关闭传感器设备。

**语法**

```c
k_s32 kd_mpi_sensor_close(k_s32 fd);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 关闭后 fd 不再有效
- 必须与 `kd_mpi_sensor_open()` 配对使用

#### kd_mpi_sensor_power_set

**描述**

设置传感器电源状态。

**语法**

```c
k_s32 kd_mpi_sensor_power_set(k_s32 fd, k_bool on);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `on` | 类型：`k_bool`。K_TRUE: 上电，K_FALSE: 断电 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 上电后才能进行初始化和配置
- 断电前确保已停止数据流

#### kd_mpi_sensor_init

**描述**

初始化传感器设备。

**语法**

```c
k_s32 kd_mpi_sensor_init(k_s32 fd, k_sensor_mode mode);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `mode` | 类型：`k_sensor_mode`。传感器工作模式配置 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 必须在上电后调用
- mode 结构体需要正确配置分辨率、帧率等参数
- 若传感器经由传感器桥接（如 GMSL2）接入，内核会先调用桥接驱动校验 lane 数、数据类型、HDR 兼容性与带宽并配置桥接端点（不满足时返回失败，例如 `-ENOTSUP`），再初始化传感器

#### kd_mpi_sensor_stream_enable

**描述**

使能或禁用传感器数据流。

**语法**

```c
k_s32 kd_mpi_sensor_stream_enable(k_s32 fd, k_s32 enable);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `enable` | 类型：`k_s32`。1: 使能，0: 禁用 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 使能后传感器开始输出图像数据
- 禁用后停止输出，但保持配置
- 若传感器经由传感器桥接接入，开启数据流前会先启动桥接视频通道，关闭数据流或断电后会自动停止桥接视频通道

### 设备信息与模式管理

#### kd_mpi_sensor_id_get

**描述**

获取传感器 ID。

**语法**

```c
k_s32 kd_mpi_sensor_id_get(k_s32 fd, k_u32 *sensor_id);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `sensor_id` | 类型：`k_u32*`。输出传感器 ID | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_mode_get

**描述**

获取当前传感器模式配置。

**语法**

```c
k_s32 kd_mpi_sensor_mode_get(k_s32 fd, k_sensor_mode *mode);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `mode` | 类型：`k_sensor_mode*`。输出模式配置 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 若传感器经由传感器桥接接入，返回的 `mode->mipi_info.phy_freq` 会填充桥接输出的 K230 MIPI PHY 频段（`k_vicap_mipi_phy_freq`）；直连传感器时为 `0`

#### kd_mpi_sensor_mode_set

**描述**

设置传感器工作模式。

**语法**

```c
k_s32 kd_mpi_sensor_mode_set(k_s32 fd, k_sensor_mode mode);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `mode` | 类型：`k_sensor_mode`。模式配置 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 某些模式切换可能需要重启数据流
- 若传感器经由传感器桥接接入，内核会在切换传感器模式前先由桥接驱动校验并同步模式配置

#### kd_mpi_sensor_mode_enum

**描述**

枚举传感器支持的模式。

**语法**

```c
k_s32 kd_mpi_sensor_mode_enum(k_s32 fd, k_sensor_enum_mode *enum_mode);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `enum_mode` | 类型：`k_sensor_enum_mode*`。枚举模式信息 | 输入/输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_caps_get

**描述**

获取传感器能力信息。

**语法**

```c
k_s32 kd_mpi_sensor_caps_get(k_s32 fd, k_sensor_caps *caps);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `caps` | 类型：`k_sensor_caps*`。输出能力信息 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_connection_check

**描述**

检查传感器连接状态。

**语法**

```c
k_s32 kd_mpi_sensor_connection_check(k_s32 fd, k_s32 *connection);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `connection` | 类型：`k_s32*`。输出连接状态（1: 已连接，0: 未连接） | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_adapt_get

**描述**

根据配置获取传感器信息。

**语法**

```c
k_s32 kd_mpi_sensor_adapt_get(k_vicap_probe_config *config, k_vicap_sensor_info *info);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `config` | 类型：`k_vicap_probe_config*`。探测配置（CSI 编号、分辨率、帧率） | 输入 |
| `info` | 类型：`k_vicap_sensor_info*`。输出传感器信息 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_adapt_get_ex

**描述**

按配置和显式指定的 MIPI lane 偏好获取传感器信息。`k_vicap_probe_config` 只包含 CSI、分辨率和帧率等探测条件，lane 偏好通过第三个参数传入。旧接口 `kd_mpi_sensor_adapt_get` 保留兼容性，始终按 `VICAP_MIPI_LANE_PREF_ANY` 探测。

**语法**

```c
k_s32 kd_mpi_sensor_adapt_get_ex(k_vicap_probe_config *config, k_vicap_sensor_info *info, k_vicap_mipi_lane_pref lane_pref);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `config` | 类型：`k_vicap_probe_config*`。探测配置（CSI 编号、分辨率、帧率） | 输入 |
| `info` | 类型：`k_vicap_sensor_info*`。输出传感器信息 | 输出 |
| `lane_pref` | 类型：`k_vicap_mipi_lane_pref`。`ANY`、`2LANE` 或 `4LANE` 探测偏好 | 输入 |

**描述**

- `ANY` 不按 lane 过滤；同分辨率时固件排序优先 2LANE。
- 非法的 `lane_pref` 按 `ANY` 处理。
- 4LANE 仅支持 CSI0；在 CSI1/CSI2 上传入 `VICAP_MIPI_LANE_PREF_4LANE` 会失败。

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**示例**

```c
k_vicap_probe_config probe_cfg = {0};
k_vicap_sensor_info sensor_info = {0};
probe_cfg.csi_num = 0;
probe_cfg.width = 2592;
probe_cfg.height = 1944;
probe_cfg.fps = 30;

k_s32 ret = kd_mpi_sensor_adapt_get_ex(
    &probe_cfg, &sensor_info, VICAP_MIPI_LANE_PREF_4LANE);
```

### 寄存器访问

#### kd_mpi_sensor_reg_read

**描述**

读取传感器寄存器。

**语法**

```c
k_s32 kd_mpi_sensor_reg_read(k_s32 fd, k_u32 reg_addr, k_u32 *reg_val);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `reg_addr` | 类型：`k_u32`。寄存器地址 | 输入 |
| `reg_val` | 类型：`k_u32*`。输出寄存器值 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 用于调试或特殊配置
- 寄存器地址和位宽因传感器而异

#### kd_mpi_sensor_reg_write

**描述**

写入传感器寄存器。

**语法**

```c
k_s32 kd_mpi_sensor_reg_write(k_s32 fd, k_u32 reg_addr, k_u32 reg_val);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `reg_addr` | 类型：`k_u32`。寄存器地址 | 输入 |
| `reg_val` | 类型：`k_u32`。寄存器值 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 错误的寄存器配置可能导致传感器工作异常
- 建议参考传感器数据手册

### 曝光与增益控制

#### kd_mpi_sensor_again_set

**描述**

设置模拟增益（Again）。

**语法**

```c
k_s32 kd_mpi_sensor_again_set(k_s32 fd, k_sensor_gain gain);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `gain` | 类型：`k_sensor_gain`。增益值结构体 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 增益值必须在传感器支持范围内
- 建议先调用 `kd_mpi_sensor_get_gain_range()` 获取范围
- 线性模式写 `gain.gain[SENSOR_LINEAR_PARAS]`。HDR 各曝光帧的下标见 [HDR](#hdr)

**示例**

```c
k_sensor_gain gain = {0};
gain.gain[SENSOR_LINEAR_PARAS] = 2.0f;
k_s32 ret = kd_mpi_sensor_again_set(fd, gain);
```

#### kd_mpi_sensor_again_get

**描述**

获取当前模拟增益值。

**语法**

```c
k_s32 kd_mpi_sensor_again_get(k_s32 fd, k_sensor_gain *gain);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `gain` | 类型：`k_sensor_gain*`。输出增益值 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_dgain_set

**描述**

设置数字增益（Dgain）。

**语法**

```c
k_s32 kd_mpi_sensor_dgain_set(k_s32 fd, k_sensor_gain gain);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `gain` | 类型：`k_sensor_gain`。增益值结构体 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_dgain_get

**描述**

获取当前数字增益值。

**语法**

```c
k_s32 kd_mpi_sensor_dgain_get(k_s32 fd, k_sensor_gain *gain);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `gain` | 类型：`k_sensor_gain*`。输出增益值 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_intg_time_set

**描述**

设置积分时间（曝光时间）。

**语法**

```c
k_s32 kd_mpi_sensor_intg_time_set(k_s32 fd, k_sensor_intg_time time);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `time` | 类型：`k_sensor_intg_time`。积分时间结构体（单位：秒） | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 积分时间必须在传感器支持范围内，单位是秒
- 建议先调用 `kd_mpi_sensor_get_exposure_time_range()` 获取范围
- 线性模式写 `time.intg_time[SENSOR_LINEAR_PARAS]`。HDR 各曝光帧的下标见 [HDR](#hdr)

**示例**

```c
k_sensor_intg_time time = {0};
time.intg_time[SENSOR_LINEAR_PARAS] = 0.01f;  // 10ms
k_s32 ret = kd_mpi_sensor_intg_time_set(fd, time);
```

#### kd_mpi_sensor_intg_time_get

**描述**

获取当前积分时间。

**语法**

```c
k_s32 kd_mpi_sensor_intg_time_get(k_s32 fd, k_sensor_intg_time *time);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `time` | 类型：`k_sensor_intg_time*`。输出积分时间 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_get_exposure_time_range

**描述**

获取曝光时间范围。需要在start之后调用

**语法**

```c
k_s32 kd_mpi_sensor_get_exposure_time_range(k_s32 fd, k_sensor_exposure_time_range *range);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `range` | 类型：`k_sensor_exposure_time_range*`。输出曝光范围（单位：微秒） | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**示例**

```c
k_sensor_exposure_time_range range;
k_s32 ret = kd_mpi_sensor_get_exposure_time_range(fd, &range);
if (ret == 0) {
    printf("Exposure range: %.0f - %.0f us\n",
           range.min_intg_time_us, range.max_intg_time_us);
}
```

#### kd_mpi_sensor_get_gain_range

**描述**

获取增益范围。需要在start之后调用

**语法**

```c
k_s32 kd_mpi_sensor_get_gain_range(k_s32 fd, k_sensor_gain_info *range);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `range` | 类型：`k_sensor_gain_info*`。输出增益范围 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**示例**

```c
k_sensor_gain_info range;
k_s32 ret = kd_mpi_sensor_get_gain_range(fd, &range);
if (ret == 0) {
    printf("Gain range: %.2f - %.2f, step: %.6f\n",
           range.min_gain, range.max_gain, range.step_gain);
}
```

### 帧率控制

#### kd_mpi_sensor_fps_set

**描述**

设置传感器帧率。

**语法**

```c
k_s32 kd_mpi_sensor_fps_set(k_s32 fd, k_u32 fps);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `fps` | 类型：`k_u32`。帧率值 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_fps_get

**描述**

获取当前帧率。

**语法**

```c
k_s32 kd_mpi_sensor_fps_get(k_s32 fd, k_u32 *fps);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `fps` | 类型：`k_u32*`。输出帧率 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

### 图像质量控制

#### kd_mpi_sensor_isp_status_get

**描述**

获取 ISP 状态信息。

**语法**

```c
k_s32 kd_mpi_sensor_isp_status_get(k_s32 fd, k_sensor_isp_status *isp_status);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `isp_status` | 类型：`k_sensor_isp_status*`。输出 ISP 状态 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_blc_set

**描述**

设置黑电平校正（BLC）。

**语法**

```c
k_s32 kd_mpi_sensor_blc_set(k_s32 fd, k_sensor_blc blc);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `blc` | 类型：`k_sensor_blc`。黑电平校正值（包含 R/Gr/Gb/B 四个通道） | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_wb_set

**描述**

设置白平衡（WB）。

**语法**

```c
k_s32 kd_mpi_sensor_wb_set(k_s32 fd, k_sensor_white_balance wb);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `wb` | 类型：`k_sensor_white_balance`。白平衡增益（包含 R/Gr/Gb/B 四个通道） | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_tpg_set

**描述**

设置测试图案发生器（TPG）。

**语法**

```c
k_s32 kd_mpi_sensor_tpg_set(k_s32 fd, k_sensor_test_pattern tpg);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `tpg` | 类型：`k_sensor_test_pattern`。测试图案配置（enable/pattern） | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- TPG 用于调试，不依赖真实图像输入

#### kd_mpi_sensor_tpg_get

**描述**

获取 TPG 配置。

**语法**

```c
k_s32 kd_mpi_sensor_tpg_get(k_s32 fd, k_sensor_test_pattern *tpg);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `tpg` | 类型：`k_sensor_test_pattern*`。输出 TPG 配置 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_expand_curve_get

**描述**

获取扩展曲线配置。

**语法**

```c
k_s32 kd_mpi_sensor_expand_curve_get(k_s32 fd, k_sensor_compand_curve *curve);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `curve` | 类型：`k_sensor_compand_curve*`。输出扩展曲线配置 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_mirror_set

**描述**

设置镜像翻转。

**语法**

```c
k_s32 kd_mpi_sensor_mirror_set(k_s32 fd, k_vicap_mirror_mode mirror);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `mirror` | 类型：`k_vicap_mirror_mode`。镜像模式配置 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

### OTP 与对焦控制

#### kd_mpi_sensor_otpdata_get

**描述**

获取 OTP 数据。

**语法**

```c
k_s32 kd_mpi_sensor_otpdata_get(k_s32 fd, void *ota_data);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `otp_data` | 类型：`void*`。输出 OTP 数据缓冲区 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_otpdata_set

**描述**

设置 OTP 数据。

**语法**

```c
k_s32 kd_mpi_sensor_otpdata_set(k_s32 fd, void *ota_data);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `otp_data` | 类型：`void*`。OTP 数据缓冲区 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- OTP 写入操作需谨慎，可能不可逆

#### kd_mpi_sensor_set_focus_pos

**描述**

设置对焦位置。

**语法**

```c
k_s32 kd_mpi_sensor_set_focus_pos(k_s32 fd, k_sensor_focus_pos *focus_pos);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `focus_pos` | 类型：`k_sensor_focus_pos*`。对焦位置配置 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 仅支持带自动对焦功能的传感器模组

#### kd_mpi_sensor_get_focus_pos

**描述**

获取当前对焦位置。

**语法**

```c
k_s32 kd_mpi_sensor_get_focus_pos(k_s32 fd, k_sensor_focus_pos *focus_pos);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `focus_pos` | 类型：`k_sensor_focus_pos*`。输出对焦位置 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_get_focus_caps

**描述**

获取对焦能力信息。

**语法**

```c
k_s32 kd_mpi_sensor_get_focus_caps(k_s32 fd, k_sensor_autofocus_caps *caps);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `caps` | 类型：`k_sensor_autofocus_caps*`。输出对焦能力信息 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

#### kd_mpi_sensor_set_focus_power

**描述**

设置对焦电源状态。

**语法**

```c
k_s32 kd_mpi_sensor_set_focus_power(k_s32 fd, k_bool power);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `fd` | 类型：`k_s32`。传感器文件描述符 | 输入 |
| `power` | 类型：`k_bool`。K_TRUE: 上电，K_FALSE: 断电 | 输入 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

### 信息查询接口

#### kd_mpi_sensor_list_mode

**描述**

获取传感器支持的模式列表。

**语法**

```c
k_s32 kd_mpi_sensor_list_mode(const char *sensor_name, k_sensor_mode_list *list);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| `sensor_name` | 类型：`const char*`。传感器名称 | 输入 |
| `list` | 类型：`k_sensor_mode_list*`。输出模式列表 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功 |
| 非 `0` | 失败，返回错误码 |

**注意事项**

- 最多返回 6 个模式
- 根据 sensor_name 自动匹配对应的 sensor_type 和 csi_num

**示例**

```c
k_sensor_mode_list list;
k_s32 ret = kd_mpi_sensor_list_mode("gc2093_csi2", &list);
if (ret == 0) {
    for (k_u32 i = 0; i < list.count; i++) {
        printf("Mode %u: %ux%u@%ufps\n",
               i, list.modes[i].width, list.modes[i].height, list.modes[i].fps);
    }
}
```

<a id="ir-cut-control"></a>

### IR-Cut 控制

**描述**

查询传感器模组的 IR-Cut 能力，设置或读取彩色/红外模式。

**语法**

```c
k_s32 kd_mpi_sensor_get_ircut_caps(k_s32 fd, k_sensor_ircut_caps *caps);
k_s32 kd_mpi_sensor_ircut_set(k_s32 fd, k_ircut_mode mode);
k_s32 kd_mpi_sensor_ircut_get(k_s32 fd, k_ircut_mode *mode);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| fd | 已打开的 Sensor 句柄。 | 输入 |
| caps | 输出模组能力，类型为 [`k_sensor_ircut_caps`](#k_sensor_ircut_caps)。`isSupport` 表示是否支持，`type` 为 [`k_ircut_ctrl_type`](#k_ircut_ctrl_type)。 | 输出 |
| mode | `K_IRCUT_MODE_COLOR`（彩色）或 `K_IRCUT_MODE_IR`（红外），设置时输入、读取时输出。 | 输入/输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_sensor_api.h`
- 库文件：`libsensor.a`

**注意事项**

先查询能力再使用。`type` 和 `level`、`pulse` 字段见 [k_ircut_ctrl_type](#k_ircut_ctrl_type)、[k_sensor_ircut_caps](#k_sensor_ircut_caps)。VICAP 应用也可调用 `kd_mpi_vicap_set_ircut()`；自动判断见 [ISP 接口](isp.md#day-night-detection)。

### 按 CSI 探测传感器

**描述**

探测 CSI0、CSI1、CSI2 上的传感器模式。

**语法**

```c
k_s32 kd_mpi_adapt_sensor_get(k_vicap_adapt_id *csi0_adapt_id, k_vicap_adapt_id *csi1_adapt_id, k_vicap_adapt_id *csi2_adapt_id);
```

**参数**

| 参数名称 | 描述 | 输入/输出 |
| --- | --- | --- |
| csi0_adapt_id、csi1_adapt_id、csi2_adapt_id | 三个非空结果结构，`adapt_len` 为有效数量，`adapt_id` 保存匹配类型。 | 输出 |

**返回值**

| 返回值 | 描述 |
| --- | --- |
| `0` | 成功。 |
| 非 `0` | 失败，参见对应模块错误码。 |

**需求**

- 头文件：`mpi_sensor_api.h`
- 库文件：`libsensor.a`

**注意事项**

按指定配置探测可使用 `kd_mpi_sensor_adapt_get()` 或 `kd_mpi_sensor_adapt_get_ex()`。

<a id="hdr"></a>

### HDR

**描述**

HDR 让传感器同时输出多档曝光，由 ISP stitching 合成一张动态范围更大的图像。当前驱动使用虚拟通道（VC）DOL：长曝光走 VC0，短曝光走 VC1，3DOL 的极短曝光走 VC2。

应用侧按 `k_vicap_sensor_type` 选中 HDR 模式。`kd_mpi_vicap_init()` 看到 2 帧或 3 帧 VC 的 HDR 类型后会打开 ISP stitching，不必再把 `pipe_ctrl.bits.ahdr_enable` 置 1。曝光和增益继续调用下面这些已有接口，用数组下标区分各曝光帧：

```c
k_s32 kd_mpi_sensor_again_set(k_s32 fd, k_sensor_gain gain);
k_s32 kd_mpi_sensor_again_get(k_s32 fd, k_sensor_gain *gain);
k_s32 kd_mpi_sensor_dgain_set(k_s32 fd, k_sensor_gain gain);
k_s32 kd_mpi_sensor_dgain_get(k_s32 fd, k_sensor_gain *gain);
k_s32 kd_mpi_sensor_intg_time_set(k_s32 fd, k_sensor_intg_time time);
k_s32 kd_mpi_sensor_intg_time_get(k_s32 fd, k_sensor_intg_time *time);
k_s32 kd_mpi_sensor_mode_get(k_s32 fd, k_sensor_mode *mode);
k_s32 kd_mpi_vicap_get_sensor_info(k_vicap_sensor_type sensor_type, k_vicap_sensor_info *sensor_info);
```

`kd_mpi_vicap_get_sensor_info()` 声明在 `mpi_vicap_api.h`，实现位于 Sensor 模块，用来按类型取出含 `hdr_mode` 的 `k_vicap_sensor_info`。

**当前支持的模式**

| 传感器类型 | 分辨率 / 帧率 | Lane | 输出 | VICAP `hdr_mode` | `stitching_mode` |
| --- | --- | --- | --- | --- | --- |
| `IMX415_MIPI_CSI{0,1,2}_2LANE_1920X1080_30FPS_12BIT_HDR2` | 1920x1080@30 | 2-lane，CSI0/1/2 | RAW12，VC0 长 / VC1 短 | `VICAP_VCID_HDR_2FRAME` | `SENSOR_STITCHING_L_AND_S` |
| `IMX335_MIPI_CSI0_4LANE_2592X1944_25FPS_10BIT_2DOL` | 2592x1944@25 | 4-lane，仅 CSI0 | RAW10，VC0 长 / VC1 短 | `VICAP_VCID_HDR_2FRAME` | `SENSOR_STITCHING_L_AND_S` |
| `IMX335_MIPI_CSI0_4LANE_2592X1944_7P5FPS_10BIT_3DOL` | 2592x1944@7.5 | 4-lane，仅 CSI0 | RAW10，VC0 长 / VC1 短 / VC2 极短 | `VICAP_VCID_HDR_3FRAME` | `SENSOR_STITCHING_3DOL` |

类型号随 menuconfig 变化，以板端 `list_sensor` 为准。IMX335 的 4-lane 与 HDR 需要 `CSI0 LANE NUM=4LANE`，并打开 `Enable 4LANE Configure`。3DOL 在 `k_vicap_sensor_info.fps` 里记为 7。

#### k_sensor_hdr_mode

**描述**

传感器侧 HDR 工作方式，保存在 `k_sensor_mode.hdr_mode`。

**语法**

```c
typedef enum {
    SENSOR_MODE_LINEAR,
    SENSOR_MODE_HDR_STITCH,
    SENSOR_MODE_HDR_NATIVE,
} k_sensor_hdr_mode;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `SENSOR_MODE_LINEAR` | 线性模式，单次曝光 |
| `SENSOR_MODE_HDR_STITCH` | 多曝光经虚拟通道输出，由 ISP stitching 合成。当前 IMX415、IMX335 HDR 模式使用该值 |
| `SENSOR_MODE_HDR_NATIVE` | 传感器内部合成 HDR。当前驱动未使用 |

#### k_sensor_stitching_mode

**描述**

`SENSOR_MODE_HDR_STITCH` 下的拼接方式，保存在 `k_sensor_mode.stitching_mode`。

**语法**

```c
typedef enum {
    SENSOR_STITCHING_DUAL_DCG        = 0, /**< dual DCG mode 3x12-bit */
    SENSOR_STITCHING_3DOL            = 1, /**< dol3 frame 3x12-bit */
    SENSOR_STITCHING_LINEBYLINE      = 2, /**< 3x12-bit line by line without waiting */
    SENSOR_STITCHING_16BIT_COMPRESS  = 3, /**< 16-bit compressed data + 12-bit RAW */
    SENSOR_STITCHING_DUAL_DCG_NOWAIT = 4, /**< 2x12-bit dual DCG without waiting */
    SENSOR_STITCHING_2DOL            = 5, /**< dol2 frame or 1 CG+VS sx12-bit RAW */
    SENSOR_STITCHING_L_AND_S         = 6, /**< L+S 2x12-bit RAW */
    SENSOR_STITCHING_4DOL            = 7, /**< dol4 frame 3x12-bit */
    SENSOR_STITCHING_MAX
} k_sensor_stitching_mode;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `SENSOR_STITCHING_L_AND_S` | 长帧 + 短帧。IMX415 1080p 2DOL 和 IMX335 2DOL 使用该值 |
| `SENSOR_STITCHING_3DOL` | 长帧 + 短帧 + 极短帧。IMX335 3DOL 使用该值 |
| 其余枚举 | 头文件保留的拼接方式，当前 IMX415 / IMX335 HDR 模式不使用 |

#### k_vicap_hdr_mode

**描述**

VICAP 收到的 HDR 帧组织方式，保存在 `k_vicap_sensor_info.hdr_mode`。

**语法**

```c
typedef enum {
    VICAP_VCID_HDR_2FRAME = 0,
    VICAP_VCID_HDR_3FRAME = 1,
    VICAP_SONY_HDR_3FRAME = 2,
    VICAP_SONY_HDR_2FRAME = 3,
    VICAP_LINERA_MODE     = 4,
} k_vicap_hdr_mode;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `VICAP_VCID_HDR_2FRAME` | 两帧虚拟通道 HDR。VC0 为长曝光，VC1 为短曝光 |
| `VICAP_VCID_HDR_3FRAME` | 三帧虚拟通道 HDR。VC0 / VC1 / VC2 分别为长、短、极短曝光 |
| `VICAP_SONY_HDR_3FRAME` | Sony 行信息 3 帧 HDR。当前传感器模式未使用 |
| `VICAP_SONY_HDR_2FRAME` | Sony 行信息 2 帧 HDR。当前传感器模式未使用 |
| `VICAP_LINERA_MODE` | 线性模式 |

#### 曝光帧下标

`k_sensor_gain.gain[4]` 和 `k_sensor_intg_time.intg_time[4]` 用同一组下标。宏定义在 `k_sensor_comm.h`。

| 宏 | 值 | 含义 |
| --- | --- | --- |
| `SENSOR_LINEAR_PARAS` | 0 | 线性模式 |
| `SENSOR_DUAL_EXP_L_PARAS` | 0 | 2 帧 HDR 长曝光 |
| `SENSOR_DUAL_EXP_S_PARAS` | 1 | 2 帧 HDR 短曝光 |
| `SENSOR_TRI_EXP_L_PARAS` | 0 | 3 帧 HDR 长曝光 |
| `SENSOR_TRI_EXP_S_PARAS` | 1 | 3 帧 HDR 短曝光 |
| `SENSOR_TRI_EXP_VS_PARAS` | 2 | 3 帧 HDR 极短曝光 |

读回时，`k_sensor_ae_info` 的 `cur_long_*` 对应下标 0，`cur_*` 对应下标 1，`cur_vs_*` 对应下标 2。

**选择 HDR 模式**

`kd_mpi_sensor_adapt_get()` 和 `kd_mpi_sensor_adapt_get_ex()` 只在 `VICAP_LINERA_MODE` 里按分辨率、帧率和 lane 匹配。同分辨率的 HDR 条目不会被这两支探测接口选中。

按类型取 HDR 配置：

```c
k_vicap_sensor_info info;

k_s32 ret = kd_mpi_vicap_get_sensor_info(
    IMX415_MIPI_CSI0_2LANE_1920X1080_30FPS_12BIT_HDR2, &info);
if (ret == 0) {
    /* info.hdr_mode == VICAP_VCID_HDR_2FRAME
     * info.width / info.height / info.fps / info.sensor_type 填入 k_vicap_dev_attr.sensor_info
     */
}
```

板端也可以先执行 `list_sensor` 得到类型号，再用 `sample_vicap_sensor -c 20 -s 0 -stype <id>` 启动。`-stype` 会忽略 `-width`、`-height`、`-fps` 和 `-lane`。

**设置曝光和增益**

手动调节前关闭 AE（`pipe_ctrl.bits.ae_enable = 0`）。积分时间单位是秒，驱动会按当前模式的行时间和 DOL 约束把超出范围的值夹到合法行数。

IMX415 2DOL 的长曝光和短曝光、长增益和短增益分别写入。设置之后 `ae_info.hdr_ratio` 更新为四舍五入后的 `(长曝光 × 长增益) / (短曝光 × 短增益)`。

```c
k_sensor_intg_time time = {0};
k_sensor_gain gain = {0};

time.intg_time[SENSOR_DUAL_EXP_L_PARAS] = 0.010f;     /* 长曝光 10 ms */
time.intg_time[SENSOR_DUAL_EXP_S_PARAS] = 0.000625f;  /* 短曝光 0.625 ms */
kd_mpi_sensor_intg_time_set(fd, time);

gain.gain[SENSOR_DUAL_EXP_L_PARAS] = 4.0f;
gain.gain[SENSOR_DUAL_EXP_S_PARAS] = 4.0f;
kd_mpi_sensor_again_set(fd, gain);

kd_mpi_sensor_intg_time_get(fd, &time);
kd_mpi_sensor_again_get(fd, &gain);
```

IMX335 2DOL / 3DOL 只根据下标 0 的长曝光计算其余帧：短曝光约为长曝光的 1/16，3DOL 的极短曝光再约为短曝光的 1/16。模拟增益只有一组寄存器，短帧和极短帧跟随长帧。下标 1、2 的写入值不单独生效，读回仍按上表的下标返回各帧结果。

各帧上下限在 `kd_mpi_sensor_mode_get()` 返回的 `ae_info` 里：长帧用 `min_long_integraion_time` / `max_long_integraion_time`，短帧用 `min_integraion_time` / `max_integraion_time`，极短帧用 `min_vs_integraion_time` / `max_vs_integraion_time`。`kd_mpi_sensor_get_exposure_time_range()` 只返回短帧那一组，单位是微秒。

**返回值**

上列接口的返回值与各自原条目一致：`0` 为成功，非 `0` 为失败。当前模式不是该传感器驱动支持的 HDR 拼接方式时，曝光和增益接口返回失败。

**需求**

- 头文件：`mpi_sensor_api.h`、`k_sensor_comm.h`、`k_vicap_comm.h`；按类型查询时还包括 `mpi_vicap_api.h`
- 库文件：`libsensor.a`

**注意事项**

- HDR 传感器必须绑定到 DVP 端口 0。默认端口 0 对应 CSI0。CSI1 / CSI2 上的 IMX415 HDR 需要先改端口映射，见 [VICAP](vicap.md) 中 `k_vicap_vi_dvp_port` 的说明。
- HDR 模式下关闭 3DNR（`pipe_ctrl.bits.dnr3_enable = 0`）。`sample_vicap_sensor` 在 HDR 类型上会自动关掉 DNR3。
- IMX415 HDR 的数字增益接口只记录 AE 下发的值，传感器侧不写数字增益寄存器。
- 打开 AE 时由 AE 写各帧曝光和增益。应用若要固定曝光，保持 AE 关闭。
- 通过 GMSL2 桥接接入时，MAX9296A（Pixel 模式）每链路仅转发单个 VC，会拒绝 HDR 模式并返回 `-ENOTSUP`；MAX96716A（Tunnel 模式）透传所有 VC，不受此限制。详见 [GMSL2 传感器桥接使用指南](../../advanced_development_guide/how_to_use_gmsl2_bridge.md)。

## 数据类型

### k_ircut_ctrl_type

**描述**

模组上滤光片的接法。由 sensor `probe` 按该 CSI 口的配置填写，应用只查询，不修改。

**语法**

```c
typedef enum {
    K_IRCUT_CTRL_NONE  = 0,
    K_IRCUT_CTRL_LEVEL = 1,
    K_IRCUT_CTRL_PULSE = 2,
} k_ircut_ctrl_type;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `K_IRCUT_CTRL_NONE` | `0`。没有滤光片。此时 `isSupport` 为 0，其余接法字段忽略 |
| `K_IRCUT_CTRL_LEVEL` | `1`。一根 GPIO，电平保持。使用 `level.gpio`、`level.color_level` |
| `K_IRCUT_CTRL_PULSE` | `2`。两根 GPIO，脉冲后松开。使用 `pulse.open_gpio`、`pulse.close_gpio`、`pulse.pulse_ms`、`pulse.idle_level` |

### k_sensor_ircut_caps

**描述**

一块模组的滤光片能力。描述接法，不描述分辨率，也不写 ISP 数据库名。`type` 决定读 `level` 还是 `pulse`。两种接法共用这一块内存，另一组字段无效。

**语法**

```c
typedef struct {
    k_s32 isSupport;
    k_ircut_ctrl_type type;
    union {
        struct {
            k_s32 gpio;
            k_u32 color_level;
        } level;
        struct {
            k_s32 open_gpio;
            k_s32 close_gpio;
            k_u32 pulse_ms;
            k_u32 idle_level;
        } pulse;
    };
} k_sensor_ircut_caps;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| `isSupport` | 不为 0 表示这块模组有滤光片。为 0 时 `kd_mpi_sensor_ircut_set` / `kd_mpi_sensor_ircut_get` 失败，`kd_mpi_sensor_get_ircut_caps` 仍成功 |
| `type` | 见 [`k_ircut_ctrl_type`](#k_ircut_ctrl_type) |
| `level.gpio` | 电平保持型的唯一滤光片脚。板级 GPIO 号，须 `>= 0` |
| `level.color_level` | 彩色时写到 `level.gpio` 的电平，取 0 或 1。红外写相反电平 |
| `pulse.open_gpio` | 脉冲型里彩色时拉高的那根脚。板级 GPIO 号，须 `>= 0`，且不能等于 `pulse.close_gpio` |
| `pulse.close_gpio` | 脉冲型里红外时拉高的那根脚。板级 GPIO 号，须 `>= 0`，且不能等于 `pulse.open_gpio` |
| `pulse.pulse_ms` | 线圈通电时间，单位毫秒。取 `0` 或正数。`0` 使用模块默认 200 ms |
| `pulse.idle_level` | 脉冲结束后两根脚回到的电平，通常为 0 |

**注意事项**

- 脉冲型在 `kd_mpi_sensor_ircut_set` 里阻塞 `pulse.pulse_ms`。不要在帧中断里调用。
- 两根脉冲脚不能是同一个号。

## 典型使用流程

```c
// 1. 打开传感器
k_s32 fd = kd_mpi_sensor_open("gc2093_csi2");
if (fd < 0) {
    printf("Failed to open sensor\n");
    return -1;
}

// 2. 上电
kd_mpi_sensor_power_set(fd, K_TRUE);

// 3. 初始化（配置模式）
k_sensor_mode mode;
// ... 配置 mode 结构体 ...
kd_mpi_sensor_init(fd, mode);

// 4. 调整参数（可选）
kd_mpi_sensor_fps_set(fd, 30);
kd_mpi_sensor_again_set(fd, gain);

// 5. 使能数据流
kd_mpi_sensor_stream_enable(fd, 1);

// ... 使用传感器 ...

// 6. 禁用数据流
kd_mpi_sensor_stream_enable(fd, 0);

// 7. 断电
kd_mpi_sensor_power_set(fd, K_FALSE);

// 8. 关闭设备
kd_mpi_sensor_close(fd);
```

## 注意事项

- **fd 管理**：所有操作都依赖 `kd_mpi_sensor_open()` 返回的 fd，使用完成后必须调用 `kd_mpi_sensor_close()` 关闭。

- **调用顺序**：建议按照 上电 → 初始化 → 配置 → 使能流 的顺序调用。

- **参数范围**：设置增益、曝光等参数前，建议先调用对应的 `get_*_range()` 接口获取有效范围。HDR 各帧的上下限见 [HDR](#hdr)。

- **HDR**：同分辨率的 HDR 模式不会被 `kd_mpi_sensor_adapt_get()` 自动选中，需要按传感器类型指定。曝光和增益用数组下标区分长帧、短帧和极短帧。

- **传感器差异**：不同传感器支持的功能和参数范围可能不同，具体能力由驱动决定。

- **并发访问**：避免多个线程同时操作同一个传感器 fd。

- **错误处理**：所有接口返回非 0 值表示失败，应检查返回值并进行相应处理。
