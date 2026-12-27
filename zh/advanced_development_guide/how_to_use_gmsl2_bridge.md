# GMSL2 传感器桥接（MIPI Bridge）使用指南

本文档介绍 K230 RTOS SDK 中的 **Sensor Bridge（传感器桥接）** 框架与 **GMSL2 MIPI 桥接**驱动，涵盖菜单配置、MAX96716A / MAX9296A 接收端与 MAX96717 / MAX96717F 串行端的链路与带宽参数、虚拟 I2C 总线与地址映射、板级接线配置、外设透传、板端调试命令、采集限制、自定义桥接驱动接入以及主机侧单元测试。

> 相关源码位置：
>
> - 传感器桥接核心框架：`src/rtsmart/mpp/kernel/sensor/bridge/sensor_bridge.h`、`sensor_bridge.c`、`Kconfig`、`Makefile`
> - GMSL2 桥接驱动：`src/rtsmart/mpp/kernel/sensor/bridge/gmsl2/`（`gmsl2.h`、`gmsl2.c`、`max9296a.c`、`max96717.c`、`Kconfig`）
> - 传感器探测与流控集成：`src/rtsmart/mpp/kernel/sensor/sensor_dev.c`、`sensor_comm.c`、`sensor_dev.h`
> - MIPI PHY 频段传递与 VICAP 适配：`src/rtsmart/mpp/include/comm/k_sensor_comm.h`、`src/rtsmart/mpp/userapps/src/vicap/src/mpi_vicap.c`
> - 桥接模块原始说明与主机侧单测：`src/rtsmart/mpp/kernel/sensor/bridge/README.md`、`src/rtsmart/mpp/unit_test/sensor/test_gmsl2_bridge.py`

---

## 概述与架构

Sensor Bridge 框架允许在 K230 MIPI CSI 接口与图像传感器之间插入 SerDes 等 MIPI 桥接芯片，同时对上层 Sensor 驱动和 VICAP 应用保持透明。

当前内置的 **GMSL2 桥接驱动** 参考 Linux `maxim-serdes` 驱动适配到 RT-Smart MPP 框架中：

- **支持芯片**：MAX96716A（Tunnel 模式）与 MAX9296A（Pixel 模式）双路 GMSL2 解串器（接收端），搭配 MAX96717 / MAX96717F 串行器（相机端）。
- **单路 / 双路相机**：支持任意 1 路或 2 路 K230 CSI 端口接入，支持自动发现上电时共享同一默认 I2C 地址的两颗串行器，并为每路相机注册独立的虚拟 I2C 总线（`gmsl0`、`gmsl1`），原有 Sensor 驱动无需修改即可继续使用其原生 7 位 I2C 地址。
- **自动检测与直连回退**：按 CSI 端口独立开启桥接开关；未勾选桥接的端口跳过桥接检测；未检测到支持桥接的端口自动回退为直连 Sensor 探测。
- **CSI-2 输出速率与 PHY 联动**：支持 800 / 1200 / 1500 Mbit/s 输出速率，并自动将桥接输出对应的 K230 MIPI PHY 频段传递给 VICAP。

```{mermaid}
flowchart LR
    subgraph CameraA["Camera A (Remote)"]
        SA["MIPI Sensor A"] --> SERA["MAX96717 / MAX96717F (Link A)"]
    end
    subgraph CameraB["Camera B (Remote)"]
        SB["MIPI Sensor B"] --> SERB["MAX96717 / MAX96717F (Link B)"]
    end
    subgraph Rx["GMSL2 Receiver Board"]
        DES["MAX96716A (Tunnel) or MAX9296A (Pixel)"]
    end
    subgraph Host["K230 SoC (RT-Smart MPP)"]
        CSI["CSI0 / CSI1 / CSI2 (D-PHY)"]
        I2C["Shared Host I2C"]
        VI2C["Virtual I2C (gmsl0 / gmsl1)"]
        DRV["Sensor Drivers & VICAP"]
    end

    SERA -- "GMSL2 Coax / STP (3G / 6G)" --> DES
    SERB -- "GMSL2 Coax / STP (3G / 6G)" --> DES
    DES -- "MIPI CSI-2 Output A/B" --> CSI
    DES <--> I2C
    I2C --> VI2C
    VI2C --> DRV
    CSI --> DRV
```

### MAX96716A 与 MAX9296A 特性对比

两颗解串器共享寄存器映射，由 `gmsl2/max9296a.c` 统一描述，但在视频传输与控制通道机制上有如下关键差异：

| 特性 | MAX96716A（Tunnel 模式） | MAX9296A（Pixel 模式） |
| --- | --- | --- |
| 默认 7 位 I2C 地址 | `0x28` | `0x48` |
| 视频传输方式 | CSI-2 Tunnel 透传全部数据包（含多 VC） | Pixel 模式重新打包，每链路仅转发单个源 VC 到输出 VC0 |
| GMSL2 链路速率 | 两条链路可独立协商速率（默认先试 3 Gbit/s，再试 6 Gbit/s） | 两条链路共享同一链路速率 |
| 反向控制通道 / I2C 隔离 | 按链路门控反向控制通道，直接透传传感器原生 I2C 地址 | 无分链路门控；使用串行器地址转换器（每链路 2 个槽位，需 4 个连续别名地址） |
| 相机复位方式 | 相机端复位跟随对应 FFC 的主机 `CAM_IO0` 隧道（不转发接收端 MFP0 FSYNC） | 启动时由串行器脉冲驱动相机复位；向 Sensor 驱动隐藏主机 `reset_gpio` / `pwd_gpio` |
| 连续时钟配置 | 忽略 `CONTINUOUS_CLOCK_A/B` | 须按每条同轴链路实际传感器配置连续 / 非连续 CSI 时钟 |
| 支持的数据类型 | 透传所有 CSI-2 数据包 | RAW8 / RAW10 / RAW12 / RAW14 / RAW16、YUV422 8-bit |
| HDR / 多通道解码 | 支持（透传多 VC） | 不支持，设置模式时返回 `-ENOTSUP` |
| 启动重试与降级 | 单链路未锁定时关闭该空链路以保证另一路正常输出 | 最多尝试 3 次（末次等待 1 秒）；单路失败仅暴露正常链路，双路无法同时锁定时保留其中一路 |

---

## 快速启用与 menuconfig 配置

所有桥接开关默认关闭。配置入口位于 SDK 根目录的 `make menuconfig`：

```text
MPP Configuration
  └── Sensor Configuration
        ├── [*] Sensor bridges  --->
        │     └── [*] MAX96716A / MAX9296A dual GMSL2 receiver (Rev C)  --->
        ├── [*] Enable CSI0  --->
        │     └── [*] Use sensor bridge on CSI0
        ├── [*] Enable CSI1  --->
        │     └── [*] Use sensor bridge on CSI1
        ├── [*] Enable CSI2  --->
        │     └── [*] Use sensor bridge on CSI2
        └── Sensor Drivers Configuration  --->
              └── [*] Enable <目标传感器>
```

配置步骤：

1. 在 `MPP Configuration > Sensor Configuration` 中勾选 **Sensor bridges**（`CONFIG_MPP_ENABLE_SENSOR_BRIDGE`），进入子菜单并勾选 **MAX96716A / MAX9296A dual GMSL2 receiver (Rev C)**（`CONFIG_MPP_SENSOR_BRIDGE_GMSL2`）。
2. 在所接端口对应的 **Enable CSI0**、**Enable CSI1** 或 **Enable CSI2** 下，勾选 **Use sensor bridge on CSIx**（`CONFIG_MPP_CSI_DEV{0,1,2}_USE_BRIDGE`）。
3. 确保在 **Sensor Drivers Configuration** 下勾选实际连接的远端传感器型号（例如 IMX335、GC2093、OV5647、IMX290 等）。
4. 若使用主机侧供电或外设引脚，确认所选 CSI 端口的 I2C 总线、PowerDown / Reset GPIO 配置与硬件一致。

### 检测与回退规则

- **仅选择桥接驱动不会自动开启各 CSI 端口的桥接开关**，必须显式打开对应端口的 `Use sensor bridge`。
- 未开启 `Use sensor bridge` 的端口直接走传感器直连探测，跳过桥接检测。
- 若勾选了 `Use sensor bridge`，但没有任何已启用的桥接驱动支持该端口或检测到桥接芯片（返回 `-ENODEV`），该端口会自动回退到直连传感器探测。
- **一旦检测到桥接芯片，即使某条 GMSL 链路建链失败，桥接仍会保留其请求的端口，这些端口不会挂接传感器**（防止直连探测向共享控制通道广播原始 I2C 访问）。

### CSI 端口与链路映射

Rev C GMSL2 接收板支持连接任意 1 路或 2 路 CSI 端口（同时选择 3 路会在初始化时报错拒绝）：

- **默认顺序**：按 CSI 编号从小到大分配——编号最小的已选 CSI 提供共享主机 I2C 总线并映射到 **Link A**，另一个已选 CSI 映射到 **Link B**。
- **反转顺序或单用 Link B**：勾选 **Assign link B to the first selected CSI port**（`CONFIG_MPP_SENSOR_BRIDGE_GMSL2_LINK_B_FIRST`），可将首个已选 CSI 分配给 Link B（双路时次选 CSI 分配给 Link A）。
- **交叉 FFC 排线**：勾选 **Swap receiver outputs A and B (crossed FFCs)**（`CONFIG_MPP_SENSOR_BRIDGE_GMSL2_CROSSED_FFC`），将同轴 Link A 路由到接收端输出 B、Link B 路由到输出 A；该选项同时切换视频和 GPIO 的物理输出路由，不改变哪路 CSI 对应哪颗相机。

---

## GMSL2 配置项详解

下表汇总 `kernel/sensor/bridge/gmsl2/Kconfig` 中的所有配置项及其默认值与适用场景。

### 链路速率、超时与 CSI-2 输出速率

| Kconfig 宏 | 菜单项 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `MPP_SENSOR_BRIDGE_GMSL2_LINK_B_FIRST` | Assign link B to the first selected CSI port | `n` | 首个已选 CSI 绑定 Link B（反转双路顺序或仅使用 Link B） |
| `MPP_SENSOR_BRIDGE_GMSL2_CROSSED_FFC` | Swap receiver outputs A and B (crossed FFCs) | `n` | 交换接收端输出 A/B 的视频与 GPIO 路由 |
| `MPP_SENSOR_BRIDGE_GMSL2_RATE_AUTO` / `_RATE_3G` / `_RATE_6G` | GMSL2 forward link rate | `RATE_AUTO` | 前向链路速率：`AUTO` 先尝试 3 Gbit/s 再尝试 6 Gbit/s；MAX96717F 仅支持 3 Gbit/s |
| `MPP_SENSOR_BRIDGE_GMSL2_LOCK_MS` | Link lock timeout per rate (ms) | `100`（范围 `100`–`2000`） | 每个速率档位的建链锁定等待超时 |
| `MPP_SENSOR_BRIDGE_GMSL2_I2C_WRITE_DELAY_MS` | Remote I2C write delay (ms) | `0`（范围 `0`–`10`） | 远端串行器 / 相机每次成功写传输后的附加延时（见下文说明） |
| `MPP_SENSOR_BRIDGE_GMSL2_TX_800M` / `_TX_1200M` / `_TX_1500M` | CSI-2 output lane rate | `TX_1200M` | 接收端双路 CSI-2 输出每 lane 速率（800 / 1200 / 1500 Mbit/s） |

#### CSI-2 输出速率与 K230 MIPI PHY 频段

接收端的两个 MIPI CSI-2 输出共用所选速率，驱动会通过 `k_sensor_mode.mipi_info.phy_freq` 将匹配的 K230 PHY 频段传递给 VICAP，替代传感器模式表中的默认频段：

| CSI-2 输出速率 | `MPP_SENSOR_BRIDGE_GMSL2_TX_RATE` | 对应 K230 PHY 频段 | 说明 |
| --- | --- | --- | --- |
| 800 Mbit/s | `8` | `VICAP_MIPI_PHY_891M` | 使用 795–905 Mbit/s 档位，避开旧版 2-lane `800M` 频表 |
| 1200 Mbit/s（默认） | `12` | `VICAP_MIPI_PHY_1200M` | 适用于多数 1080p / 2-lane 传感器模式 |
| 1500 Mbit/s | `15` | `VICAP_MIPI_PHY_1500M` | 自动开启接收端 D-PHY 初始 Deskew 校准（`2 × 32k UI`），已在双解串器双路 1080p30 下验证 |

选择输出速率时的注意事项：

- **必须不低于传感器自身的单 lane 速率**：接收端按该速率逐行转发图像，若单行发送时间超过传感器行周期，会在无报错的情况下丢帧或不出帧（例如 IMX335 2-lane 1080p30 传感器侧约 1188 Mbit/s，在 800 Mbit/s 档位下无法收帧）。当桥接输出频段低于传感器原生频段时，`kd_mpi_vicap_init()` 会打印告警。
- **模式带宽校验**：驱动支持由传感器模式自动下发 1、2 或 4 条 MIPI 数据 lane（K230 端口、FFC 排线与传感器均需支持）。设置模式时，驱动按有效像素平均带宽检查是否超出 `lane 数 × 输出速率` 或 GMSL2 有效载荷（3 Gbit/s 约 2600 Mbit/s，6 Gbit/s 约 5200 Mbit/s），超限时直接返回 `-ENOTSUP` 并打印提示。

### Pixel 模式专用选项（仅 MAX9296A）

| Kconfig 宏 | 菜单项 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `MPP_SENSOR_BRIDGE_GMSL2_CONTINUOUS_CLOCK_A` | Continuous sensor clock on link A (pixel mode) | `n` | Link A 物理同轴对应的传感器是否使用连续 CSI 时钟；MAX96716A 忽略 |
| `MPP_SENSOR_BRIDGE_GMSL2_CONTINUOUS_CLOCK_B` | Continuous sensor clock on link B (pixel mode) | `n` | Link B 物理同轴对应的传感器是否使用连续 CSI 时钟；MAX96716A 忽略 |
| `MPP_SENSOR_BRIDGE_GMSL2_SOURCE_VC` | Pixel mode source virtual channel | `0`（范围 `0`–`3`） | 每条链路选取 1 个源虚拟通道并映射到对应输出的 VC0 |

- **连续时钟配置**：按物理同轴链路分别配置。IMX335、IMX290、GC2093 保持 CSI 时钟连续运行，**必须开启**；OV5647 在数据包间隙关闭时钟，**保持关闭（默认）**。配置错误可能导致无帧输出。
- **双路启动顺序**：在 MAX9296A 上，某条链路的视频通道仅在其传感器开流时开启，而任意通道有视频输出时两个 CSI-2 输出时钟都会运行；K230 PHY 在时钟已运行后再初始化接收容易收不到帧，因此**双摄场景下应在第一路相机开始出流之前，完成第二路相机的采集初始化（`vicap_init` / capture setup）**。

### 远端传感器参考时钟（MAX96717 MFP4）

| Kconfig 宏 | 菜单项 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `MPP_SENSOR_BRIDGE_GMSL2_CLK_OFF` | Off (camera has its own clock) | 默认选中 | 关闭串行器 MFP4 时钟输出（相机自带晶振） |
| `MPP_SENSOR_BRIDGE_GMSL2_CLK_24M` / `_25M` / `_27M` / `_37M125` / `_19M2` / `_13M5` / `_74M25` | 对应频率 | `n` | 由串行器 MFP4 向外时钟相机模组输出对应参考时钟（`25M` 为参考直通，其余通过 REFGEN PLL 产生），同时作用于两颗串行器 |

> 注意：仅在相机模组需要外部时钟且该网络上没有其他晶振时才启用 MFP4 时钟，**切勿与板载晶振冲突驱动**；同时应关闭对应传感器的 K230 片内 MCLK 选项（`*_USE_CHIP_CLK`）。寄存器配置细节可参考 Analog Devices *MAX96717 Datasheet* 中的 RCLKOUT / REFGEN 章节。

### I2C 地址规划与远端写延时

接收端与两颗 MAX96717/F 串行器共用主机侧同一个 I2C 控制器（来自编号最小的已选 CSI 端口），配置位于 **GMSL2 I2C addresses (7-bit)** 子菜单：

| Kconfig 宏 | 菜单项 | 默认值 | 预留范围与要求 |
| --- | --- | --- | --- |
| `MPP_SENSOR_BRIDGE_GMSL2_MAX96716A_ADDR` | MAX96716A receiver | `0x28` | 7 位地址，与硬件 strap 一致（范围 `0x08`–`0x77`） |
| `MPP_SENSOR_BRIDGE_GMSL2_MAX9296A_ADDR` | MAX9296A receiver | `0x48` | 7 位地址，与硬件 strap 一致（范围 `0x08`–`0x77`） |
| `MPP_SENSOR_BRIDGE_GMSL2_SER_ADDR` | MAX96717 / MAX96717F power-on address | `0x40` | 需连续预留 `SER_ADDR` 与 `SER_ADDR + 1`（默认 `0x40`、`0x41`），分别给 Link A 与 Link B 串行器 |
| `MPP_SENSOR_BRIDGE_GMSL2_ALIAS_ADDR` | First remote device alias in pixel mode | `0x32` | 仅 MAX9296A Pixel 模式使用；需连续预留 4 个地址（默认 `0x32`–`0x35`），每链路 2 个翻译槽位 |

地址规划与 I2C 访问说明：

- **禁止地址重叠**：接收端地址、串行器预留的 2 个地址、Pixel 模式预留的 4 个别名地址之间不能重叠，且不能与主机总线上的其他器件冲突。在 Pixel 模式下，别名地址会广播到两条远端链路，因此**远端相机侧的任何器件（Sensor、AF 马达、EEPROM 等）也不能使用这 4 个别名地址**；默认 `0x32`–`0x35` 避开了常见传感器（如 OV5647 `0x36`、GC2093 `0x37`）。
- **两槽位 LRU 翻译器（MAX9296A）**：每颗串行器拥有 2 个地址翻译槽位，足以同时稳定映射传感器与对焦马达；若访问第三个远端器件，将按最近最少使用（LRU）策略复用槽位。单次带 Repeated-Start 的组合 I2C 传输必须只针对同一个远端器件地址。
- **远端写延时（`MPP_SENSOR_BRIDGE_GMSL2_I2C_WRITE_DELAY_MS`）**：默认 `0`（禁用）。若连续向远端相机写入寄存器时出现串行器异常复位，可尝试设为 `1`（单位 ms）。该项仅为排障规避手段，并非芯片手册要求（MAX96717 仅在掉电、拉低 PWDNB 或 `RESET_ALL` 时复位，优先检查相机供电稳定性）。延时仅在每次成功写传输后生效（按传输而非按字节），也会影响运行期曝光和对焦写入；读操作（含 Repeated-Start 寄存器读）以及另一条链路不受阻塞。设为 `0` 时，驱动在翻译器或链路门控等配置写入后仍会遵循 SerDes 指南保持 10 us 稳定延时。

### 板级接线（GMSL2 board wiring）

**GMSL2 board wiring** 子菜单中的默认值对应 **Rev C** 接收板与相机板，定制载板可按原理图修改：

| Kconfig 宏 | 菜单项 | 默认值（Rev C） | 说明 |
| --- | --- | --- | --- |
| `MPP_SENSOR_BRIDGE_GMSL2_STP` | Shielded twisted-pair (STP) cable | `n`（同轴） | 设为 `n` 表示单端同轴线，设为 `y` 表示屏蔽双绞线（STP）。驱动在链路复位前显式配置 `CTRL1.CXTP_A/B` 并忽略接收端 CFG1 strap（因低电平在 MAX9296A 为同轴、在 MAX96716A 为 STP）；串行器仍使用自身 strap，需与线缆类型匹配 |
| `MPP_SENSOR_BRIDGE_GMSL2_RX_LANE_MAP_A` | Receiver output A lane map (MIPI_PHY3) | `0xe4` | 接收端输出 A 的物理到逻辑 lane 映射（每 lane 2 bit；`0x4e` 为直通，`0xe4` 交换 D0/D1 与 D2/D3） |
| `MPP_SENSOR_BRIDGE_GMSL2_RX_LANE_MAP_B` | Receiver output B lane map (MIPI_PHY4) | `0xe4` | 接收端输出 B 的 lane 映射（`0xe4` 为直通） |
| `MPP_SENSOR_BRIDGE_GMSL2_RX_POLARITY_A` | Receiver output A lane polarity (MIPI_PHY5) | `0x3f` | 输出 A 差分对极性反转掩码（bit 5:0，Rev C 全部反转） |
| `MPP_SENSOR_BRIDGE_GMSL2_RX_POLARITY_B` | Receiver output B lane polarity (MIPI_PHY6) | `0x3f` | 输出 B 差分对极性反转掩码（bit 5:0，Rev C 全部反转） |
| `MPP_SENSOR_BRIDGE_GMSL2_SER_LANE_MAP` | Serializer CSI-2 input lane map | `0x4e` | 串行器输入 lane 映射（高 4 位写 PHY1 `MIPI_RX2`，低 4 位写 PHY2 `MIPI_RX3`） |
| `MPP_SENSOR_BRIDGE_GMSL2_SER_LANE_POLARITY` | Serializer CSI-2 input lane polarity | `0x1f` | 串行器输入极性反转（bit 0 时钟，bit 1–4 为数据 lane 0–3；Rev C 全部反转） |
| `MPP_SENSOR_BRIDGE_GMSL2_CAMERA_RESET_MFP` | Serializer MFP driving the camera reset (-1: none) | `0`（范围 `-1`–`8`） | 串行器驱动相机复位的 MFP 编号（Rev C 为 MFP0；MFP9/10 为主 I2C 不可用；SPI 透传下不可用；与远端时钟 MFP4 或 UART MFP7/8 冲突时会触发编译错误） |
| `MPP_SENSOR_BRIDGE_GMSL2_CAM_IO_MFP_A` | MAX96716A MFP carrying CAM_IO0 of output A | `7`（范围 `0`–`10`） | 接收端对应输出 A FFC 上 `CAM_IO0` 的引脚（Rev C J1 为 MFP7）；MFP2/3（CFG0/1）仅输出，不可用 |
| `MPP_SENSOR_BRIDGE_GMSL2_CAM_IO_MFP_B` | MAX96716A MFP carrying CAM_IO0 of output B | `6`（范围 `0`–`10`） | 接收端对应输出 B FFC 上 `CAM_IO0` 的引脚（Rev C J3 为 MFP6）；不可与 `CAM_IO_MFP_A` 相同，MFP2/3 不可用 |

---

## 外设透传（仅限自定义接线）

> **警告**：在官方提供的 **Rev C** 接收板与相机板上，**必须保持 Peripheral forwarding 为 Disabled（关闭）**。Rev C 接收端将 MFP0 用于 FSYNC，相机端 MFP0 与 MFP7 用于复位与帧同步，且相机 FFC 未引出完整的 UART 或 SPI 接口。

在自定义硬件载板上启用外设透传（`MPP_SENSOR_BRIDGE_GMSL2_FORWARD_UART` 或 `MPP_SENSOR_BRIDGE_GMSL2_FORWARD_SPI`）需满足以下条件：

- 仅选择 **1 路** CSI 端口（同时选择 2 路会在接收端配置前报错拒绝）；若使用 Link B，配合勾选 `Assign link B to the first selected CSI port`。
- 保证两端 I/O 电平匹配，且上电期间 CFG 引脚维持正确的硬件 strap 电平。
- 切换透传模式（包括切回 Disabled）或更改接线后，**两端均需断电重启**（PoC 相机供电在 K230 软复位后可能不会掉电）。
- 主 I2C 控制通道在透传开启后仍保持可用。

引脚映射：

| 透传模式 | 接收端 / 主机侧引脚 | MAX96717/F / 相机侧引脚 |
| --- | --- | --- |
| UART1 透传（`FORWARD_UART`） | MFP0 RX、MFP1 TX（替代原 LOCK 输出） | MFP7 RX、MFP8 TX |
| SPI 透传（`FORWARD_SPI`，主机控制器 / 远端从机，Mode 0） | MFP0 SCLK、MFP5 MOSI、MFP6 MISO、MFP7 RO、MFP2 BNE | MFP0 SCLK、MFP7 MOSI、MFP8 MISO、MFP1 SS1（低有效） |

注意事项：

- GMSL2 驱动仅配置 SerDes 两端芯片，**不会**自动配置 K230 FPIOA 引脚复用或 RT-Smart UART/SPI 外设驱动。
- UART 透传下直接使用板端对应 UART 并配置相同波特率与串口参数即可（与 `CAM_IO_MFP_A/B` 为 0 或 1 冲突，与 `CAMERA_RESET_MFP` 为 7 或 8 冲突）。
- SPI 透传使用 Mode 0 与低有效远端 SS1；串行器 MFP0 变为 SCLK 而不再输出相机复位，需提供独立相机复位电路并断开主机 `CAM_IO0`。主机侧必须通过 RO 与 BNE 信号实现 GMSL SPI 协议以区分命令、写入和缓冲读，**不能直接当作全双工透传的 `spi_transfer` 使用**。协议细节请参考 Analog Devices *GMSL2 General User Guide*（SPI 协议章节）与 *MAX96716A/MAX96716F User Guide*。

---

## 板端验证与故障排查

### 使用 `gmsl2_status` 与 `list_sensor`

> 提示：在 `make rtsmart-menuconfig → K230 MSH commands → Media` 中，`MSH_CMD_LIST_SENSOR` 与 `MSH_CMD_GMSL2_STATUS` 默认关闭；若在串口执行这两条命令提示未找到，请先在内核配置中启用对应选项并重新编译固件（详见 [MSH 内置命令配置指南](how_to_use_msh.md)）。

固件启动进入 RT-Smart `msh` 后，可先用 `list_sensor` 查看挂载在各 CSI 上的传感器与模式，再用 `gmsl2_status` 检查 GMSL2 链路状态：

```bash
msh />gmsl2_status
MAX96716A link A -> CSI0: locked (3 Gbit/s), video locked, TX 1200 Mbit/s/lane, serializer ok
MAX96716A link B -> CSI2: locked (6 Gbit/s), video unlocked, TX 1200 Mbit/s/lane, serializer ok
```

输出字段说明：

- **`locked` / `unlocked`（`3 Gbit/s` / `6 Gbit/s`）**：GMSL2 双向链路锁定状态及当前协商速率。
- **`video locked` / `video unlocked`**：视频流锁定状态。**仅当传感器正在出流时预期为 `video locked`**，空闲未开流时为 `video unlocked` 属正常现象。
- **`TX <rate> Mbit/s/lane`**：接收端配置的 MIPI CSI-2 输出单 lane 速率。
- **`serializer ok` / `lost its setup` / `not attached` / `I2C error`**：通过检查串行器 ID 与初始化写入的 `CMU2.PFDDIV` 寄存器，判断远端串行器是否仍保持配置（若出现 `lost its setup`，说明串行器发生过掉电或复位）。
- 若开机链路仍在初始化过程中执行 `gmsl2_status`，会提示 `links are still being set up, try again` 而不会抢占 I2C 总线。

### 常见问题排查

| 现象 | 可能原因与排查建议 |
| --- | --- |
| 串口未打印 `MAX96716A` / `MAX9296A` 识别日志，端口回退直连探测 | 检查对应 CSI 是否勾选 `Use sensor bridge`；确认编号最小的已选 CSI 所配置的 I2C 总线与硬件一致；核对接收端 7 位 I2C 地址（默认 MAX96716A `0x28`、MAX9296A `0x48`） |
| 链路始终 `unlocked` | 检查同轴 / STP 配置（`MPP_SENSOR_BRIDGE_GMSL2_STP`）是否与线缆及串行器 strap 一致；MAX96717F 必须工作在 3 Gbit/s；适当增大 `LOCK_MS` |
| `list_sensor` 能识别传感器，但 MAX9296A 预览无帧 / 黑屏 | 1）检查 `CONTINUOUS_CLOCK_A/B`（IMX335 / IMX290 / GC2093 开，OV5647 关）；2）检查 CSI-2 输出速率是否低于传感器单 lane 速率（如 800 Mbit/s 跑 IMX335 1080p30）；3）双摄时确认在第一路开流前先完成第二路采集初始化 |
| `kd_mpi_sensor_init` / `mode_set` 返回 `-ENOTSUP` | 1）MAX9296A Pixel 模式不支持 HDR 模式或多通道解码，以及 RAW8–16 / YUV422 8-bit 之外的数据类型；2）目标分辨率与帧率超出当前 CSI-2 输出带宽或 GMSL2 有效载荷上限，请提高输出速率或选择更高链路速率 / 4-lane 模式 |
| `gmsl2_status` 或设置模式提示 `serializer ... lost its setup` | 远端串行器在运行或初始化期间发生复位。优先检查远端相机电源与 PoC 供电；若在连续写寄存器时复现，可尝试将 `MPP_SENSOR_BRIDGE_GMSL2_I2C_WRITE_DELAY_MS` 设为 `1` 并重新编译 |
| 双路采集时出现地址冲突或串行器初始化报错 | 检查 `SER_ADDR`（占 2 个地址）与 Pixel 模式 `ALIAS_ADDR`（占 4 个地址）是否与接收端、主机其他 I2C 器件或相机端任何器件重叠 |

---

## 采集限制

- **仅支持 D-PHY**：K230 CSI RX 仅支持 D-PHY，请勿在接收端选择 C-PHY。
- **单 CSI 多路相机**：VICAP 使用多虚拟通道（VC ID）区分 HDR 曝光帧；在单个 CSI 端口上复用多颗独立相机需要额外的采集路由与传感器注册支持，当前未启用。
- **MAX9296A 不支持多 VC / HDR**：MAX9296A 工作在 Pixel 模式，每链路仅转发单个 VC，因此 HDR 模式与多通道解码模式会被拒绝并返回 `-ENOTSUP`。MAX96716A 工作在 Tunnel 模式，透传全部数据包，不受此限制。
- **外部帧同步（FSYNC）**：需要支持触发模式的传感器以及配套的接收端 / 串行器 GPIO 路由，当前默认未开启。
- **无自动热插拔恢复**：桥接芯片与串行器仅在启动阶段完成探测与配置。若相机在运行期掉电，恢复工作需要重新初始化串行器、I2C 地址翻译、传感器模式与流状态，当前不支持自动热插拔恢复。

---

## 新增自定义传感器桥接驱动

如需接入其他 MIPI 桥接芯片，可基于 `src/rtsmart/mpp/kernel/sensor/bridge/sensor_bridge.h` 扩展驱动：

1. **目录与构建集成**：在 `src/rtsmart/mpp/kernel/sensor/bridge/` 下新建子目录存放驱动源码与 `Kconfig`，在 `bridge/Kconfig` 中 `source` 该配置，在 `bridge/Makefile` 中按条件添加源文件，并在 `bridge/sensor_bridge.c` 的 `drivers[]` 数组中注册 `struct sensor_bridge_driver` 实例（当多个驱动可识别同一端口硬件时，数组顺序决定优先级）。
2. **端口掩码与探测（`csi_mask` / `detect`）**：设置 `csi_mask` 为硬件支持的 CSI 掩码。框架仅对 `csi_mask` 与剩余请求端口的交集调用 `detect(ports, mask)`（`ports` 按 CSI 编号索引）。`detect` 只做硬件识别而不改写芯片配置；仅当硬件不存在时返回 `-ENODEV`（允许尝试下一个驱动或回退直连探测）。
3. **传感器过滤与共享初始化（`supports` / `init`）**：可选实现 `supports` 限制允许挂接的传感器驱动。仅当至少存在一个受支持的已启用传感器时，框架才会调用一次 `init(mask)`。已识别的桥接即便初始化失败也会保留其端口，避免在共享链路上发起原始 I2C 探测。
4. **单端口挂接（`attach`）**：在 `attach(port)` 中填写面向传感器驱动的 I2C 总线名称与 GPIO（如注册虚拟 I2C 总线设备并确保其名称与设备对象在传感器整个生命周期内有效）。成功返回 `0`，失败返回负错误码且仅影响当前端口。
5. **PHY 频段与模式同步（`phy_freq` / `set_mode`）**：将 `phy_freq` 设为桥接输出对应的 `k_vicap_mipi_phy_freq` 枚举值（框架在 `kd_mpi_sensor_mode_get` 时写入 `mode.mipi_info.phy_freq`）。可选实现 `set_mode(bus, mode)`，MPP 会先按已探测驱动的模式表解析目标模式后再调用，只需更新 `bus` 对应的单个端点。
6. **流控同步（`set_stream`）**：可选实现 `set_stream(bus, enable)`。MPP 会在传感器开流前调用 `enable=true`，在停流后（以及开流失败或断电时）调用 `enable=false`。若桥接芯片的 CSI-2 输出时钟可能在传感器停流后继续保持，**必须在此关闭输出时钟**，否则 K230 PHY 在下次建立接收时将无法收帧。

---

## 主机侧单元测试

GMSL2 桥接驱动提供主机侧寄存器与状态机单元测试（无需开发板硬件），需要 Python 3 及支持 AddressSanitizer / UndefinedBehaviorSanitizer 的主机 C 编译器。在 `src/rtsmart/mpp` 目录下执行：

```bash
python3 -B unit_test/sensor/test_gmsl2_bridge.py
```

脚本会针对多组桥接配置（链路顺序、自动速率、无相机复位、UART / SPI 透传、CAM_IO0 引脚、远端写延时等），直接编译未修改的 `kernel/sensor/bridge` 生产源码与 `unit_test/sensor/gmsl2/stubs` 桩文件，通过模拟 MAX9296A / MAX96716A 接收端、双 MAX96717 串行器及 RT-Thread 递归互斥 I2C 总线，验证 Rev C 默认寄存器值、保留位保护、输出 DPLL 复位顺序、链路锁定与重试、串行器地址重分配、两槽位 I2C 翻译、CAM_IO0 初始化顺序、稳定延时、串行器掉配置检测以及模式带宽限制。

> 注意：主机侧单测仅校验寄存器协议与驱动逻辑，不替代物理 GMSL2 / I2C / CSI-2 信号验证。

---

## 相关文档

- [图像传感器驱动配置指南](../userguide/how_to_configure_sensor.md)
- [图像传感器支持列表](../hardware_compatibility/sensor_list.md)
- [图像传感器驱动适配指南](./how_to_add_sensor.md)
- [Sensor API 参考](../api_reference/mpp/sensor.md)
- [VICAP API 参考](../api_reference/mpp/vicap.md)
