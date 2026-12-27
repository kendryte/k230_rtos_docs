# PDM 麦克风阵列采集

使用通过 QSPI 连接的 Tang Nano 9K 麦克风阵列（需搭配 `MAP_VERSION 4` 的 FPGA 镜像与匹配的内核/HAL）。内核需启用 `BSP_USING_PDM_ARRAY`；CanMV K230 01Studio 也可直接使用预设内核配置 `k230_canmv_01studio_pdm_array_defconfig`（已启用驱动、GPIO47 IRQ、GPIO46 Reset、33.33 MHz SCK 与 `RT_SPI1_RXSD=1`）。板级接线与链路时序配置见 `src/rtsmart/examples/peripheral/pdm_array/README.md`。

在 `make menuconfig` 的 `RT-Smart UserSpace Examples Configuration` 下启用 `Enable build peripheral examples`，选择 `Enable Build PDM microphone array capture test`。重新编译并烧录固件后，在板端运行：

```shell
cd /sdcard/app/examples/peripheral
./pdm_array.elf
```

测试通过表示没有丢帧。要将前 8 个麦克风的采样分别保存为单声道 WAV 文件，运行：

```shell
./pdm_array.elf -m 0xff -n 80000 -w /sdcard/take1_mic
```

`-n` 指定接收的帧数，`-w` 指定文件名前缀，`-D 0|1|2|3` 可选择直流抑制高通档位（旁路 / 10 / 20 / 80 Hz）。使用 `-o /sdcard/snapshot.pdmcap` 替代 `-w` 及其参数可保存阵列快照；在 V4 诊断镜像下还可运行 `./pdm_array.elf -G -r 48000 -f s24` 验证在线增益阶跃与 64/256/1024 帧斜坡。示例目录同时提供独立的 User Flash 管理与链路探测工具（`pdm_flash.elf`、`pdm_probe.elf`），详见示例 `README.md`。

## USB CDC

使用 USB 采集还需启用 USB 设备 CDC 功能和 `Enable Build PDM microphone array USB capture server`。退出本地采集后，在板端运行 `/sdcard/app/examples/peripheral/pdm_array_usb.elf &`。服务使用 `/dev/ttyGS0`，主机端工具和说明位于 `src/rtsmart/examples/peripheral/pdm_array_usb/`。

[PDM 阵列 HAL 接口](../../api_reference/peripheral/pdm_array.md)
