# PDM 麦克风阵列采集

使用通过 QSPI 连接的 Tang Nano 9K 麦克风阵列。内核需启用 `BSP_USING_PDM_ARRAY`。板级接线与时序配置见 `src/rtsmart/examples/peripheral/pdm_array/README.md`。

在 `make menuconfig` 的 `RT-Smart UserSpace Examples Configuration` 下启用 `Enable build peripheral examples`，选择 `Enable Build PDM microphone array capture test`。重新编译并烧录固件后，在板端运行：

```shell
cd /sdcard/app/examples/peripheral
./pdm_array.elf
```

测试通过表示没有丢帧。要将前 8 个麦克风的采样分别保存为单声道 WAV 文件，运行：

```shell
./pdm_array.elf -m 0xff -n 80000 -w /sdcard/take1_mic
```

`-n` 指定接收的帧数，`-w` 指定文件名前缀。使用 `-o /sdcard/snapshot.pdmcap` 替代 `-w` 及其参数可保存阵列快照。

## USB CDC

使用 USB 采集还需启用 USB 设备 CDC 功能和 `Enable Build PDM microphone array USB capture server`。退出本地采集后，在板端运行 `/sdcard/app/examples/peripheral/pdm_array_usb.elf &`。服务使用 `/dev/ttyGS0`，主机端工具和说明位于 `src/rtsmart/examples/peripheral/pdm_array_usb/`。

[PDM 阵列 HAL 接口](../../api_reference/peripheral/pdm_array.md)
