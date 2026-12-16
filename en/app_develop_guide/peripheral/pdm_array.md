# PDM Microphone Array Capture

Use the Tang Nano 9K microphone array connected via QSPI. The kernel must enable `BSP_USING_PDM_ARRAY`. See `src/rtsmart/examples/peripheral/pdm_array/README.md` for board-level wiring and timing configuration.

Under `RT-Smart UserSpace Examples Configuration` in `make menuconfig`, enable `Enable build peripheral examples` and select `Enable Build PDM microphone array capture test`. After recompiling and flashing the firmware, run the following on the board:

```shell
cd /sdcard/app/examples/peripheral
./pdm_array.elf
```

A successful test indicates that no frames were dropped. To save the samples from the first 8 microphones as individual mono WAV files, run:

```shell
./pdm_array.elf -m 0xff -n 80000 -w /sdcard/take1_mic
```

`-n` specifies the number of frames to receive, and `-w` specifies the filename prefix. Use `-o /sdcard/snapshot.pdmcap` instead of `-w` and its argument to save an array snapshot.

## USB CDC

To capture via USB, the USB device CDC function and `Enable Build PDM microphone array USB capture server` must also be enabled. After exiting local capture, run `/sdcard/app/examples/peripheral/pdm_array_usb.elf &` on the board. The server uses `/dev/ttyGS0`. The host-side tool and instructions are located in `src/rtsmart/examples/peripheral/pdm_array_usb/`.

[PDM Array HAL Interface](../../api_reference/peripheral/pdm_array.md)
