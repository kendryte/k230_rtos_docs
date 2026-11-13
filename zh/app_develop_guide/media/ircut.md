# IR-Cut

## 简介

IR-Cut 是镜头前的红外截止滤光片。彩色模式下滤光片挡在传感器前面，挡住红外，画面按可见光成像。红外模式下滤光片移开，传感器接收红外，用于夜间。

应用通过 VICAP 选择模式。ISP 只在自动切换时给出建议，不拨滤光片，也不加载配置。

## 功能说明

滤光片和 ISP 配置是两件事，必须一起切换。只拨滤光片、仍用彩色白平衡时，红外画面会偏色。只换 JSON、不拨滤光片时，白天画面会带进红外。

软件分成三层：

| 层 | 做什么 | 不做什么 |
|----|--------|----------|
| `ircut_ctrl` | 按模组接法输出 GPIO 波形，并记住当前模式 | 不写 sensor 寄存器，不判断昼夜，不加载 JSON，不控制红外灯 |
| VICAP | `kd_mpi_vicap_init` 时拨滤光片；只有红外模式才给 ISP 数据库名加 `-ir` | 不轮询亮度，不在 `deinit` 时再拨一次 |
| ISP | 读当前曝光和颜色比例，给出一次切换建议 | 不停流，不重新初始化，不拨 GPIO |

模组复位脚不属于 IR-Cut。以当前 IMX415 板为例，GPIO9 是 CSI 复位，GPIO10 才是滤光片。

### 两种接法

滤光片有两种电路，应用都调用 `kd_mpi_vicap_set_ircut`，不自己选波形。接法写在这块板子对应 CSI 口的配置里。一个口只选一种。默认 `None`，表示这个口没有滤光片。

| | 电平保持 `K_IRCUT_CTRL_LEVEL` | 脉冲 `K_IRCUT_CTRL_PULSE` |
|---|---|---|
| 用几根脚 | 一根，`level.gpio` | 两根，`pulse.open_gpio` 和 `pulse.close_gpio` |
| 彩色 | 这根脚写成 `level.color_level`，并一直保持 | 打开脚为高、关闭脚为低，保持 `pulse.pulse_ms` 后两根都回到 `pulse.idle_level` |
| 红外 | 这根脚写成相反电平，并一直保持 | 打开脚为低、关闭脚为高，同样打完后松开 |
| 片子怎么停住 | 驱动芯片或线圈靠电平保持 | 机械自锁。线圈打完必须松开，否则会一直发热 |
| 打完后能否靠脚电平知道模式 | 电平还在脚上。读取接口仍返回上次记下的模式 | 两根脚都已是空闲电平，只能看上次记下的模式 |
| 调用要多久 | 写一次 GPIO | 在 ioctl 里阻塞 `pulse.pulse_ms`。填 0 时用 200 ms。不要在帧中断里调用 |
| 极性接反 | 把 `level.color_level` 在 0 和 1 之间对调。接反时白天画面会发粉 | 把两根脚对调 |
| 当前 IMX415 板 | 使用这种。GPIO10，彩色电平为 1，红外为 0 | 本板不是这种接法 |

`pulse.idle_level` 一般是 0。两根脚不能是同一个号。

### ISP 配置

彩色和红外是两套配置。彩色使用 sensor 模式表里的 `database_name`。红外是另一套，名字是在后面加 `-ir`。没有这套红外配置的 sensor 不能做 IR-Cut 切换，初始化请求红外时返回不支持，也不拨滤光片。IMX415 3840×2160 两套都有：

```text
彩色  /bin/imx415-3840x2160_manual.json
      /bin/imx415-3840x2160_auto.json
红外  /bin/imx415-3840x2160-ir_manual.json
      /bin/imx415-3840x2160-ir_auto.json
```

红外这套要有 `-ir` 的 bin，或者 `-ir_manual.json` 和 `-ir_auto.json` 成对存在，才算支持切换。标定 XML 可以单独提供 `-ir.xml`；没有时打包仍生成红外 bin，标定沿用彩色 XML，两套 JSON 不会并成一套。只有彩色配置的 sensor 不会生成红外 bin。

`kd_mpi_vicap_deinit` 会清掉这次的 IR-Cut 请求，也会清掉设备和通道属性。下一次初始化前要重新 `set_dev_attr`、`set_chn_attr`，再 `set_ircut`。不调用 `set_ircut` 时保持彩色数据库，也不拨脚。

### 自动切换判据

ISP 每次只给出一个建议，不拨滤光片。`sample_sensor_ircut -auto` 大约每 500 ms 取一次建议，同一个方向连续 3 次才停流并重新初始化。方向一变，计数从 1 重新开始。

昼夜信号用曝光比例，不用画面亮度。AE 收敛后亮度会停在目标附近，亮暗场景看起来差不多，分不出白天和黑夜。越暗，积分时间或增益越接近本模式上限，`exposure_index` 越接近 1。

```text
exposure_index = (积分时间_秒 × again × dgain)
               / (积分时间上限_秒 × 增益上限)
```

结果限制在 `0..1`。上限取 sensor 第 0 路的积分时间最大值，以及模拟增益最大值乘数字增益最大值。积分时间接口返回的是微秒，计算前先换成秒。

R/G、B/G 来自 32×32 曝光网格，每个格子按 R、Gr、Gb、B 排列：

```text
rg = sum(R) / mean(Gr, Gb)
bg = sum(B) / mean(Gr, Gb)
```

网格还没有第一帧数据时，这两个值为 0，表示尚未读到。0 不参与窗口比较，也不会因此建议切回彩色。

| 当前模式 | 建议 | 条件 |
|----------|------|------|
| 彩色 | 切到红外 | `index > day2night` |
| 红外 | 切回彩色 | `index < night2day`，并且 R/G 跑出 `[rg_min, rg_max]` 或 B/G 跑出 `[bg_min, bg_max]` |
| 任意 | 不切换 | 其余情况。相等也不算越过阈值 |

`day2night` 必须大于 `night2day`。中间这一段是滞回：彩色模式下 `index` 还没超过 `day2night` 时保持彩色；红外模式下 `index` 还没低于 `night2day` 时保持红外。这样临界亮度不会来回切。

彩色进入红外只看曝光。颜色窗口只在红外回到彩色时使用。红外灯点亮后画面变亮，`index` 会掉下来；如果两个比值仍落在灯的窗口里，就还是红外场景，不能当成白天。灯的开关不在 ISP 里，由应用自己控制。

`sample_sensor_ircut -auto` 把阈值写死为 `day2night = 0.75`、`night2day = 0.20`。颜色窗口默认 `0.74..1.09`，这是灰度世界的起始值，不是某颗 sensor 在红外灯下的标定。灯接上之后用 `-rg`、`-bg` 改成实测范围。下面用这条命令的日志说明四种结果：

```shell
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 0 -auto
```

白天、滤光片在彩色。`index` 远低于 0.75，建议保持彩色，demo 不打印 `confirm`：

```text
[ir] auto on, start=color (filter on) day2night=0.75 night2day=0.20 rg=0.74..1.09 bg=0.74..1.09
[ir] index=0.010 rg=1.090 bg=0.950 int=0.000332s again=1.000
```

环境变暗，`index` 连续三次高于 0.75。颜色比值不参与这一方向。第三次确认后切到红外，然后空等 2000 ms，等 AE 在新配置下收敛：

```text
[ir] confirm 1/3 to_ir index=0.812 rg=1.020 bg=0.980
[ir] confirm 2/3 to_ir index=0.840 rg=1.010 bg=0.970
[ir] confirm 3/3 to_ir index=0.855 rg=1.000 bg=0.960
[ir] switch color (filter on) -> ir (filter off)
[ir] switch ok, mode=ir (filter off), settle 2000 ms
```

已经在红外，补光灯把画面照亮，`index` 掉到 0.20 以下，但 R/G、B/G 仍在 `0.74..1.09` 内。建议保持红外，这条 `hold` 每个连续区间只打印一次：

```text
[ir] hold ir index=0.120 rg=0.820 bg=0.900
```

红外下 `index` 低于 0.20，并且 R/G 或 B/G 至少有一个跑出窗口，才连续三次确认后切回彩色。只改其中一个比值就够，不必两个同时出界：

```text
[ir] confirm 1/3 to_color index=0.120 rg=1.200 bg=0.900
[ir] confirm 2/3 to_color index=0.110 rg=1.220 bg=0.880
[ir] confirm 3/3 to_color index=0.100 rg=1.250 bg=0.860
[ir] switch ir (filter off) -> color (filter on)
```

`index` 刚好等于 0.75 或 0.20 时不切换。彩色模式下 `index` 停在 0.20 和 0.75 之间也不切换。切换成功后的 2000 ms 内 demo 不再查询，避免 AE 还没稳定就再计一次。

## 接口说明

头文件：`k_sensor_comm.h`、`mpi_sensor_api.h`、`mpi_vicap_api.h`、`k_isp_comm.h`、`mpi_isp_api.h`。库文件：`libvicap.a`。

应用切换模式时使用 `kd_mpi_vicap_set_ircut`。它和 ISP 数据库名绑在同一次初始化里。单独调用 `kd_mpi_sensor_ircut_set` 只会拨脚，不会换成 `-ir` 配置。

### 数据类型

#### k_ircut_mode

滤光片所处的模式。应用、VICAP 和 ISP 共用这一个枚举。

**定义**

```c
typedef enum {
    K_IRCUT_MODE_COLOR = 0,
    K_IRCUT_MODE_IR    = 1,
} k_ircut_mode;
```

**成员**

| 成员 | 取值 | 说明 |
|------|------|------|
| `K_IRCUT_MODE_COLOR` | 0 | 彩色。滤光片挡住红外，ISP 使用不带 `-ir` 的数据库 |
| `K_IRCUT_MODE_IR` | 1 | 红外。滤光片移开，ISP 数据库名追加 `-ir` |

其他取值非法。`kd_mpi_vicap_set_ircut` 和 `kd_mpi_isp_ir_auto_run_once` 会返回 `K_ERR_VICAP_ILLEGAL_PARAM`。

#### k_ircut_ctrl_type

模组上滤光片的接法。由 sensor `probe` 填写，应用只查询，不改。

**定义**

```c
typedef enum {
    K_IRCUT_CTRL_NONE  = 0,
    K_IRCUT_CTRL_LEVEL = 1,
    K_IRCUT_CTRL_PULSE = 2,
} k_ircut_ctrl_type;
```

**成员**

| 成员 | 取值 | 说明 |
|------|------|------|
| `K_IRCUT_CTRL_NONE` | 0 | 没有滤光片。此时 `isSupport` 为 0，其余接法字段忽略 |
| `K_IRCUT_CTRL_LEVEL` | 1 | 一根 GPIO，电平保持。使用 `level.gpio`、`level.color_level` |
| `K_IRCUT_CTRL_PULSE` | 2 | 两根 GPIO，脉冲后松开。使用 `pulse.open_gpio`、`pulse.close_gpio`、`pulse.pulse_ms`、`pulse.idle_level` |

#### k_sensor_ircut_caps

一块模组的滤光片能力。描述接法，不描述分辨率，也不写 ISP 数据库名。

**定义**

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

| 成员 | 取值 | 说明 |
|------|------|------|
| `isSupport` | 0 或不为 0 | 不为 0 表示这块模组有滤光片。为 0 时 `set` / `get` 失败，`get_ircut_caps` 仍成功 |
| `type` | 见 `k_ircut_ctrl_type` | 决定读 `level` 还是 `pulse`。两种接法共用这一块内存，另一组字段无效 |
| `level.gpio` | 板级 GPIO 号，须 `>= 0` | 电平保持型的唯一滤光片脚。当前 IMX415 为 10 |
| `level.color_level` | 0 或 1 | 彩色时写到 `level.gpio` 的电平，红外写相反电平。当前 IMX415 为 1 |
| `pulse.open_gpio` | 板级 GPIO 号，须 `>= 0`，且不能等于 `pulse.close_gpio` | 脉冲型里彩色时拉高的那根脚 |
| `pulse.close_gpio` | 板级 GPIO 号，须 `>= 0`，且不能等于 `pulse.open_gpio` | 脉冲型里红外时拉高的那根脚 |
| `pulse.pulse_ms` | `0` 或正数，单位毫秒 | 线圈通电时间。`0` 使用模块默认 200 ms |
| `pulse.idle_level` | 通常为 0 | 脉冲结束后两根脚回到的电平 |

#### k_isp_ir_meter

一次曝光和颜色采样。全部由 `kd_mpi_isp_ir_query` 或 `run_once` 内部填写，应用只读。

**定义**

```c
typedef struct {
    float exposure_index;
    float integration_time_s;
    float again;
    float dgain;
    float max_integration_time_s;
    float max_gain;
    float rg;
    float bg;
} k_isp_ir_meter;
```

**成员**

| 成员 | 取值 | 说明 |
|------|------|------|
| `exposure_index` | `0..1` | 当前曝光相对本模式 AE 上限的比例。越暗越接近 1。等于阈值不算越过 |
| `integration_time_s` | 秒，大于 0 | 当前积分时间。接口原始值是微秒，这里已经换成秒 |
| `again` | 大于 0 | 当前模拟增益 |
| `dgain` | 大于 0 | 当前数字增益 |
| `max_integration_time_s` | 秒，大于 0 | 第 0 路积分时间上限，作分母的一部分 |
| `max_gain` | 大于 0 | 模拟增益上限乘数字增益上限 |
| `rg` | `0`，或大于 0 的比值 | 32×32 网格的 R/G。`0` 表示这一帧还没有统计，不能当成跑出窗口 |
| `bg` | `0`，或大于 0 的比值 | 32×32 网格的 B/G。含义与 `rg` 相同 |

#### k_isp_ir_switch

ISP 给出的一次建议。它不表示滤光片已经动作。

**定义**

```c
typedef enum {
    K_ISP_IR_SWITCH_NONE = 0,
    K_ISP_IR_SWITCH_TO_IR,
    K_ISP_IR_SWITCH_TO_COLOR,
} k_isp_ir_switch;
```

**成员**

| 成员 | 取值 | 说明 |
|------|------|------|
| `K_ISP_IR_SWITCH_NONE` | 0 | 保持当前模式 |
| `K_ISP_IR_SWITCH_TO_IR` | 1 | 建议从彩色切到红外 |
| `K_ISP_IR_SWITCH_TO_COLOR` | 2 | 建议从红外切回彩色 |

#### k_isp_ir_auto_attr

传给 `kd_mpi_isp_ir_auto_run_once` 的阈值和当前模式。除 `suggest` 外都由应用填写，函数不改这些输入。

**定义**

```c
typedef struct {
    k_bool enable;
    float day2night;
    float night2day;
    float rg_min;
    float rg_max;
    float bg_min;
    float bg_max;
    k_ircut_mode mode;
    k_isp_ir_switch suggest;
} k_isp_ir_auto_attr;
```

**成员**

| 成员 | 取值 | 说明 |
|------|------|------|
| `enable` | `K_TRUE` 或 `K_FALSE` | `K_FALSE` 时不读曝光，直接把 `suggest` 写成 `NONE` |
| `day2night` | `(0, 1]`，并且大于 `night2day` | 彩色进入红外的曝光比例。demo 使用 `0.75` |
| `night2day` | `(0, 1]`，并且小于 `day2night` | 红外回到彩色的曝光比例。demo 使用 `0.20` |
| `rg_min` | 大于 0，并且小于 `rg_max` | 红外灯 R/G 窗口下界。只用于红外回到彩色。demo 默认 `0.74` |
| `rg_max` | 大于 `rg_min` | 红外灯 R/G 窗口上界。demo 默认 `1.09` |
| `bg_min` | 大于 0，并且小于 `bg_max` | 红外灯 B/G 窗口下界。demo 默认 `0.74` |
| `bg_max` | 大于 `bg_min` | 红外灯 B/G 窗口上界。demo 默认 `1.09` |
| `mode` | `K_IRCUT_MODE_COLOR` 或 `K_IRCUT_MODE_IR` | 应用上次成功初始化时的实际模式。ISP 不读 GPIO |
| `suggest` | 见 `k_isp_ir_switch` | 输出。只在函数返回 0 时有效 |

`day2night`、`night2day` 不在 `(0, 1]`，或 `day2night <= night2day`，或颜色窗口不满足 `min > 0 && max > min`，函数返回 `K_ERR_VICAP_ILLEGAL_PARAM`，并且不写 `suggest`。

### kd_mpi_sensor_ircut_set

按该模组的接法拨滤光片，并记下模式。不加载 ISP 配置。

**函数原型**

```c
k_s32 kd_mpi_sensor_ircut_set(k_s32 fd, k_ircut_mode mode);
```

**参数**

| 参数 | 类型 | 说明 | 输入/输出 |
|------|------|------|-----------|
| `fd` | `k_s32` | `kd_mpi_sensor_open` 返回的传感器描述符，须 `>= 0` | 输入 |
| `mode` | `k_ircut_mode` | `0` 彩色，`1` 红外。其他值不拨脚并返回错误 | 输入 |

**返回值**

| 返回值 | 说明 |
|--------|------|
| `0` | 成功，滤光片已按 `mode` 动作 |
| 非 `0` | 描述符无效、模组不支持，或 `mode` 非法 |

**注意事项**

- 脉冲型在这个调用里阻塞 `pulse.pulse_ms`。不要在帧中断里调用。
- 应用要连同 ISP 配置一起切换时，用 `kd_mpi_vicap_set_ircut`，不要只调本函数。

### kd_mpi_sensor_ircut_get

读取上次成功设置后记下的模式。不读引脚。脉冲打完后两根脚都是空闲电平，读脚得不到当前模式。

**函数原型**

```c
k_s32 kd_mpi_sensor_ircut_get(k_s32 fd, k_ircut_mode *mode);
```

**参数**

| 参数 | 类型 | 说明 | 输入/输出 |
|------|------|------|-----------|
| `fd` | `k_s32` | 传感器描述符，须 `>= 0` | 输入 |
| `mode` | `k_ircut_mode *` | 输出 `0` 或 `1`。指针不能为空 | 输出 |

**返回值**

| 返回值 | 说明 |
|--------|------|
| `0` | 成功，`*mode` 已写入 |
| `K_ERR_VICAP_NULL_PTR` | `mode` 为空 |
| 非 `0` | 模组不支持滤光片，或描述符无效。此时不写 `*mode` |

### kd_mpi_sensor_get_ircut_caps

查询这块模组是否有滤光片，以及是电平保持还是脉冲。不拨脚。

**函数原型**

```c
k_s32 kd_mpi_sensor_get_ircut_caps(k_s32 fd, k_sensor_ircut_caps *caps);
```

**参数**

| 参数 | 类型 | 说明 | 输入/输出 |
|------|------|------|-----------|
| `fd` | `k_s32` | 传感器描述符，须 `>= 0` | 输入 |
| `caps` | `k_sensor_ircut_caps *` | 输出能力。没有滤光片时 `isSupport` 为 0，其余字段为 0。指针不能为空 | 输出 |

**返回值**

| 返回值 | 说明 |
|--------|------|
| `0` | 成功。没有滤光片也返回 0 |
| `K_ERR_VICAP_NULL_PTR` | `caps` 为空 |
| 非 `0` | 描述符无效 |

### kd_mpi_vicap_set_ircut

记下这一次初始化要使用的模式。调用本身不拨脚，也不加载 JSON。

**函数原型**

```c
k_s32 kd_mpi_vicap_set_ircut(k_vicap_dev dev_num, k_ircut_mode mode);
```

**参数**

| 参数 | 类型 | 说明 | 输入/输出 |
|------|------|------|-----------|
| `dev_num` | `k_vicap_dev` | VICAP 设备号。取值 `0`、`1`、`2`，对应 `VICAP_DEV_ID_0` 到 `VICAP_DEV_ID_2` | 输入 |
| `mode` | `k_ircut_mode` | `0` 彩色，初始化时不改数据库名。`1` 红外，初始化时给 `database_name` 追加 `-ir` | 输入 |

**返回值**

| 返回值 | 说明 |
|--------|------|
| `0` | 成功，请求已记下 |
| `K_ERR_VICAP_INVALID_DEVID` | `dev_num` 不在 `0..2` |
| `K_ERR_VICAP_ILLEGAL_PARAM` | `mode` 不是 `0` 或 `1` |

**注意事项**

- `kd_mpi_vicap_init` 才拨脚。没有滤光片，或没有对应的 `-ir` 配置时，初始化失败，数据库名保持彩色，滤光片不动。
- `kd_mpi_vicap_deinit` 清掉这次请求。下次初始化前必须再调用一次。
- 红外初始化成功时打印 `IR-Cut mode, isp database: <name>-ir`。

**举例**

```c
kd_mpi_vicap_set_ircut(VICAP_DEV_ID_0, K_IRCUT_MODE_IR);
kd_mpi_vicap_init(VICAP_DEV_ID_0);
```

### kd_mpi_isp_ir_query

读取当前曝光比例和 R/G、B/G。不看阈值，不产生建议，不拨滤光片。

**函数原型**

```c
k_s32 kd_mpi_isp_ir_query(k_isp_dev dev, k_isp_ir_meter *meter);
```

**参数**

| 参数 | 类型 | 说明 | 输入/输出 |
|------|------|------|-----------|
| `dev` | `k_isp_dev` | 已经出流的 ISP 设备。取值 `0`、`1`、`2`，并且该设备已经 `enable`、持有 ISP 句柄。和当前 VICAP 设备相同 | 输入 |
| `meter` | `k_isp_ir_meter *` | 输出本次采样。指针不能为空。失败时不修改调用者传入的内容 | 输出 |

**返回值**

| 返回值 | 说明 |
|--------|------|
| `0` | 成功，`meter` 已写入 |
| `K_ERR_VICAP_NULL_PTR` | `meter` 为空 |
| `K_ERR_VICAP_INVALID_DEVID` | `dev` 不在 `0..2` |
| `K_ERR_VICAP_NOTREADY` | 设备未出流，或读不到曝光、增益、积分时间上限 |

**注意事项**

- 在应用线程调用，不要求每帧调用。
- 网格还没准备好时函数仍然成功，`rg` 和 `bg` 为 0。
- 手动 AE 也能读到当前曝光。自动切换要有意义，预览应开着 AE，否则 `exposure_index` 到不了上限。

### kd_mpi_isp_ir_auto_run_once

按当前曝光和颜色窗口给出一次切换建议。只写 `attr->suggest`。连续确认、停流和重新初始化由应用完成。

**函数原型**

```c
k_s32 kd_mpi_isp_ir_auto_run_once(k_isp_dev dev, k_isp_ir_auto_attr *attr);
```

**参数**

| 参数 | 类型 | 说明 | 输入/输出 |
|------|------|------|-----------|
| `dev` | `k_isp_dev` | 已经出流的 ISP 设备，取值 `0`、`1`、`2`。`enable` 为 `K_FALSE` 时不读这个设备 | 输入 |
| `attr` | `k_isp_ir_auto_attr *` | 输入阈值、颜色窗口和当前模式，输出 `suggest`。指针不能为空。各字段取值见 `k_isp_ir_auto_attr` | 输入、输出 |

**返回值**

| 返回值 | 说明 |
|--------|------|
| `0` | 成功，`attr->suggest` 已写入 |
| `K_ERR_VICAP_NULL_PTR` | `attr` 为空 |
| `K_ERR_VICAP_ILLEGAL_PARAM` | 阈值、颜色窗口或 `mode` 不在允许范围内。不写 `suggest` |
| `K_ERR_VICAP_INVALID_DEVID` | `dev` 不在 `0..2` |
| `K_ERR_VICAP_NOTREADY` | 设备未出流，或读不到曝光 |

**注意事项**

- `enable == K_FALSE` 时直接写 `NONE` 并返回 0，不检查设备是否出流。
- 没有滤光片不会让本函数失败。拨脚发生在之后的 `kd_mpi_vicap_init`。
- 函数不记住上一次建议。demo 每 500 ms 调用一次，同一方向连续 3 次才切换。

**举例**

```c
k_isp_ir_auto_attr attr = {
    .enable = K_TRUE,
    .day2night = 0.75f,
    .night2day = 0.20f,
    .rg_min = 0.74f,
    .rg_max = 1.09f,
    .bg_min = 0.74f,
    .bg_max = 1.09f,
    .mode = K_IRCUT_MODE_COLOR,
};

kd_mpi_isp_ir_auto_run_once(ISP_DEV_ID_0, &attr);
```

## 代码位置

示例是 `sample_sensor_ircut`，预览链路为 Sensor → VICAP DEV0 → CHN1 → VO。

```text
src/rtsmart/examples/mpp/sample_sensor_ircut/
```

## 支持的参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `-c` | Connector 类型，必填 | 无 |
| `-s` | CSI 索引 0–2 | 0 |
| `-stype` | `k_vicap_sensor_type`，必填。在板端 `msh` 执行 `list_sensor`，使用输出中的 type 编号 | 无 |
| `-ir_cut <0\|1>` | 启动模式，必填。0 彩色，1 红外 | 无 |
| `-auto` | 按曝光自动切换 | 关闭 |
| `-rg <min> <max>` | 红外灯 R/G 窗口 | 0.74 1.09 |
| `-bg <min> <max>` | 红外灯 B/G 窗口 | 0.74 1.09 |

`-stype` 不要写死。编号会随固件里打开的 sensor 变化，以当前板子 `list_sensor` 打印的 `编号 -> 名称` 为准。`-c` 用 `list_connector` 查询。

`-auto` 的判据是 `day2night = 0.75`、`night2day = 0.20`，每 500 ms 查询一次，同一方向连续 3 次才切换。切换成功后空等 2000 ms。`q` 退出。

## 使用说明

### 开启 IR-Cut

在接滤光片的那个 CSI 口上打开。SDK 根目录执行 `make menuconfig`，进入 `MPP Configuration` → `Sensor Configuration` → `Enable CSI0`（或 CSI1、CSI2），找到 `CSI0 IR-Cut`。三个口各自一份，默认都是 `None`。

`None` 时这个口没有滤光片。sensor 仍能 probe 成功。`kd_mpi_sensor_get_ircut_caps` 返回成功且 `isSupport` 为 0，`set` / `get` 返回错误。请求红外时不会拨脚，也不会改用 `-ir` 数据库。启动时若这个口找到了 sensor，会打印 `IR-Cut not supported`。

选 `Level hold, one GPIO` 后出现两项目：

| 菜单项 | 填什么 |
|--------|--------|
| `CSI0 IR-Cut GPIO` | 滤光片那一根脚。小于 0 视为不支持 |
| `CSI0 IR-Cut color level` | 彩色电平，只能是 0 或 1。红外使用相反电平 |

当前 IMX415 板是这种。可以直接写进 `configs/k230_rtos_01studio_defconfig`：

```text
CONFIG_MPP_CSI_DEV0_IRCUT_LEVEL=y
CONFIG_MPP_CSI_DEV0_IRCUT_GPIO=10
CONFIG_MPP_CSI_DEV0_IRCUT_COLOR_LEVEL=1
```

选 `Pulse, two GPIOs` 后，电平保持的两项隐藏，改为这四项。下面的脚号只是写法示例，要换成原理图上的编号：

| 菜单项 | 填什么 |
|--------|--------|
| `CSI0 IR-Cut open GPIO` | 彩色时拉高的那根 |
| `CSI0 IR-Cut close GPIO` | 红外时拉高的那根。不能和打开脚相同 |
| `CSI0 IR-Cut pulse ms` | 线圈通电时间，单位毫秒。填 0 时驱动使用 200 ms |
| `CSI0 IR-Cut idle level` | 打完后两根脚的电平，只能是 0 或 1，一般填 0 |

```text
CONFIG_MPP_CSI_DEV0_IRCUT_PULSE=y
CONFIG_MPP_CSI_DEV0_IRCUT_OPEN_GPIO=12
CONFIG_MPP_CSI_DEV0_IRCUT_CLOSE_GPIO=13
CONFIG_MPP_CSI_DEV0_IRCUT_PULSE_MS=200
CONFIG_MPP_CSI_DEV0_IRCUT_IDLE_LEVEL=0
```

CSI1、CSI2 把菜单名和 `CONFIG_MPP_CSI_DEV0` 里的 `DEV0` 换成 `DEV1`、`DEV2`。没有滤光片的口不要写这些项。

滤光片脚不要写进 sensor 驱动，也不要填到 `CSI0 Reset GPIO`。复位是整模组上电用的，和滤光片不是一根线。哪颗 sensor 在这个口上 probe 成功，就使用这个口的接法，所以同一份 IMX415 驱动可以用于有滤光片和没有滤光片的板子。

接线打开之后，这块 sensor 还要有 `-ir` 配置，请求红外才会拨脚并加载红外 JSON。只有彩色配置时，即使 GPIO 已经配好，初始化请求红外也会在拨脚之前返回不支持。

改完 defconfig 后，用这份配置重新生成再编译固件，新的 `CONFIG_MPP_CSI_DEVn_IRCUT_*` 才会进头文件。

### 编译

在 SDK 根目录 `make menuconfig` 中打开 `RTSMART_MPP_ENABLE_SAMPLE_SENSOR_IRCUT`，再编译固件。板端还要放好彩色和 `-ir` 的 JSON。

### 手动指定启动模式

在 `kd_mpi_vicap_init` 之前调用一次。设备和通道属性要先设好。

```c
kd_mpi_vicap_set_dev_attr(dev, dev_attr);
kd_mpi_vicap_set_chn_attr(dev, chn, chn_attr);
kd_mpi_vicap_set_ircut(dev, K_IRCUT_MODE_COLOR);   /* 或 K_IRCUT_MODE_IR */
kd_mpi_vicap_init(dev);
kd_mpi_vicap_start_stream(dev);
```

初始化成功后，滤光片已经到位，ISP 已加载对应 JSON。VO 绑定可以在这次初始化之前完成，切换时不必解开。

### 运行中切换

`deinit` 会清掉 IR-Cut 请求和设备属性，所以顺序是停流、反初始化、重新设置属性、再次 `set_ircut`、初始化、开流。

```text
kd_mpi_vicap_stop_stream(dev)
kd_mpi_vicap_deinit(dev)
kd_mpi_vicap_set_dev_attr(dev, dev_attr)
kd_mpi_vicap_set_chn_attr(dev, chn, chn_attr)
kd_mpi_vicap_set_ircut(dev, new_mode)
kd_mpi_vicap_init(dev)
kd_mpi_vicap_start_stream(dev)
```

初始化失败时不要更新应用保存的模式。用原来的模式再走一遍上面的设置和初始化，把预览恢复回来。

### 自动切换

应用保存当前模式。出流之后大约每 500 ms 调用一次 `kd_mpi_isp_ir_auto_run_once`，把上次成功初始化的模式填进 `attr.mode`。同一个非 `NONE` 建议连续出现 3 次，才按上面的运行中切换顺序执行。方向一变就把计数清零。

```c
k_isp_ir_auto_attr attr = {
    .enable = K_TRUE,
    .day2night = 0.75f,
    .night2day = 0.20f,
    .rg_min = 0.74f,
    .rg_max = 1.09f,
    .bg_min = 0.74f,
    .bg_max = 1.09f,
    .mode = current,
};

kd_mpi_isp_ir_auto_run_once(isp, &attr);
```

切换成功后再把 `current` 改成新模式，并空等约 2 秒让 AE 收敛。这段等待不要放进 `run_once`。初始化失败时 `current` 保持旧值。

`0.75` 和 `0.20` 是 demo 初值。`0.74..1.09` 是灰度世界的起始窗口，不是某颗 sensor 在红外灯下的标定值。红外灯接上之后，用日志里的 `rg`、`bg` 收紧窗口，使灯亮着时两个比值落在窗口内。

### 运行示例

固定彩色预览：

```shell
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 0
```

直接进入红外：

```shell
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 1
```

从彩色启动并自动切换。红外灯接上后，把实测比值填进 `-rg` 和 `-bg`：

```shell
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 0 -auto
./sample_sensor_ircut.elf -c 605274432 -s 0 -stype <id> -ir_cut 0 -auto -rg 0.50 0.80 -bg 0.40 0.70
```

启动后会看到当前阈值。随后一行是当时的曝光和颜色比例：

```text
[ir] auto on, start=color (filter on) day2night=0.75 night2day=0.20 rg=0.74..1.09 bg=0.74..1.09
[ir] index=0.010 rg=1.090 bg=0.950 int=0.000332s again=1.000
```

确认和切换：

```text
[ir] confirm 1/3 to_ir index=0.812 rg=1.020 bg=0.980
[ir] switch color (filter on) -> ir (filter off)
[ir] switch ok, mode=ir (filter off), settle 2000 ms
```

红外模式下曝光已经低于 `night2day`，但两个比值仍在窗口内时，只打印一次：

```text
[ir] hold ir index=0.120 rg=0.820 bg=0.900
```

初始化失败时会打印 `restore`，并尝试用切换前的模式重新开流。恢复也失败时打印 `pipeline is down` 后退出。

```{admonition} 提示
- 先在对应 CSI 口打开 IR-Cut。默认 `None` 时请求红外不会拨脚。
- 红外 JSON 要和彩色 JSON 一起放在 `/bin`。缺少 `-ir` 文件时，红外初始化会失败。
- 自动切换期间保持 AE 打开。demo 默认打开 AE、AWB 和 DNR3。
- IMX415 启动时可能打印 `sensor_set_focus_power err`。这是对焦电源 ioctl，与滤光片无关。
```

## 相关文档

- [VICAP Sensor Demo](./vicap.md)
- [如何配置 Sensor](../../userguide/how_to_configure_sensor.md)
- [VICAP API](../../api_reference/mpp/vicap.md)
- [Sensor API](../../api_reference/mpp/sensor.md)
