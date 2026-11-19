# 功耗管理（PM）工具

## 简介

PM 工具用于验证 K230 `/dev/pm` 用户态接口，可以查询和设置 DVFS governor 与档位、查看温控设置，以及验证时钟或电源域投票。

固件配置和产品低功耗流程请参考 [K230 低功耗配置](../../advanced_development_guide/how_to_use_low_power.md)。

## 代码位置

- `src/rtsmart/examples/peripheral/pm`

## 编译方法

先在编译主机的 SDK 根目录执行 `make rtsmart-menuconfig`，开启内核选项：

```text
RT-Thread Components
  Device Drivers
    [*] Using Power Management device drivers

Drivers Configuration
  InterDriver
    [*] Enable K230 DVFS policy layer and /dev/pm
```

对应配置名是 `RT_USING_PM` 和 `K230_PM_DVFS`。保存退出后，执行 **`make menuconfig`**，开启工具编译选项：

```text
[*] RT-Smart UserSpace Examples Configuration
  [*] Enable build peripheral examples
    [*] Enable Build pm
```

该示例菜单要求 `CanMV Components Configuration`（`SDK_ENABLE_CANMV`）关闭。完整配置和保存方法见 [K230 低功耗配置](../../advanced_development_guide/how_to_use_low_power.md)。

保存后，在编译主机重新编译并[烧录固件](../../userguide/how_to_flash.md)：

```shell
make clean
make
```

## 运行工具

以下命令在开发板的 RT-Smart 控制台执行：

```shell
cd /sdcard/app/examples/peripheral
./pm.elf help
```

查询域、governor 以及 CPU 或 KPU 的可用档位：

```shell
./pm.elf domains
./pm.elf governors
./pm.elf profiles cpu
./pm.elf profiles kpu
```

让 CPU 按负载动态调频，并将 KPU 设置为最低档位：

```shell
./pm.elf governor set cpu auto
./pm.elf governor set kpu energysaving
```

选择固定的 CPU 档位：

```shell
./pm.elf governor set cpu manual
./pm.elf profile set cpu 5
./pm.elf freq cpu
```

档位 0 是最高频率，最后一个档位是最低频率。不同 SDK 版本的档位表可能变化，选择索引前应始终执行 `profiles` 查询。`auto` governor 目前仅支持 CPU 域。

Governor 和档位属于运行时设置，重启后不会保存。温控保护也可能将实际频率限制在所选档位以下。

## 时钟和电源验证

`clock` 和 `power` 命令操作带引用计数的投票，计数由域共享，退出工具不会自动撤销。每次 `on` 都必须有对应的 `off`：

```shell
./pm.elf clock kpu on
./pm.elf power kpu on
./pm.elf power kpu off
./pm.elf clock kpu off
```

这些命令仅用于没有 AI 任务运行时的验证。`off` 只减少一次投票，不保证硬件立即关闭；投票数为零时再次执行 `off` 会返回 busy 错误。正常应用应由 AI 和 MPP API 申请及释放资源。
