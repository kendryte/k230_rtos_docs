# PDM Microphone Array Capture

Use the Tang Nano 9K microphone array connected over QSPI (requires an FPGA image with `MAP_VERSION 4` along with the matching kernel and HAL). Enable `BSP_USING_PDM_ARRAY` in the kernel, or use the preset `k230_canmv_01studio_pdm_array_defconfig` on CanMV K230 01Studio (preconfigured with the driver, GPIO47 IRQ, GPIO46 reset, 33.33 MHz SCK, and `RT_SPI1_RXSD=1`). See `src/rtsmart/examples/peripheral/pdm_array/README.md` for board wiring and link timing setup.

Under `RT-Smart UserSpace Examples Configuration` in `make menuconfig`, enable `Enable build peripheral examples` and select `Enable Build PDM microphone array capture test`. After rebuilding and flashing the firmware, run the following on the board:

```shell
cd /sdcard/app/examples/peripheral
./pdm_array.elf
```

A passing test indicates no dropped frames. To save samples from the first 8 microphones as individual mono WAV files, run:

```shell
./pdm_array.elf -m 0xff -n 80000 -w /sdcard/take1_mic
```

`-n` sets the frame count, `-w` sets the filename prefix, and `-D 0|1|2|3` selects the DC blocker mode (bypass / 10 / 20 / 80 Hz). Use `-o /sdcard/snapshot.pdmcap` instead of `-w` and its argument to save an array snapshot. With a V4 diagnostic FPGA image, `./pdm_array.elf -G -r 48000 -f s24` verifies live gain steps and 64/256/1024-frame ramps. The example directory also provides standalone User Flash and raw link probe tools (`pdm_flash.elf` and `pdm_probe.elf`); see the example `README.md` for details.

## USB CDC

To capture over USB, also enable the USB device CDC function and `Enable Build PDM microphone array USB capture server`. After stopping local capture, run `/sdcard/app/examples/peripheral/pdm_array_usb.elf &` on the board. The server uses `/dev/ttyGS0`; host tools and instructions are in `src/rtsmart/examples/peripheral/pdm_array_usb/`.

[PDM Array HAL Interface](../../api_reference/peripheral/pdm_array.md)
