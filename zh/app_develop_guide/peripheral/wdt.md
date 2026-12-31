# 看门狗（WDT）示例

## 简介

本示例演示如何设置超时、启动看门狗、周期喂狗，并在退出时将喂狗任务交还给内核。

源码位置：`src/rtsmart/examples/peripheral/wdt/test_wdt.c`

## 示例行为

- 设置超时时间（1 至 60 秒），启动看门狗。实际超时时间可能因硬件限制而取整。
- 默认模式下，应用周期调用 `wdt_feed()`。指定 `--no-feed` 后，应用从启动看门狗起就不再喂狗。
- 上述两种模式下，超时前按 Ctrl+C 均会调用 `wdt_close()` 释放用户态句柄，由内核接管喂狗。此操作不会停止看门狗。
- 指定 `--exit-no-handoff` 后，应用禁用自动交还并立即退出。系统清理进程句柄时不会重置倒计时，内核也不会接管喂狗。

## 关键接口

- `wdt_set_timeout()` / `wdt_get_timeout()`
- `wdt_start()`
- `wdt_feed()`
- `wdt_set_auto_handoff()`
- `wdt_close()`

## 编译与运行

在 `make menuconfig` 的 `RT-Smart UserSpace Examples Configuration` 下启用 `Enable build peripheral examples` 和 `Enable Build wdt`。重新编译并烧录固件后，在开发板上运行：

```shell
cd /sdcard/app/examples/peripheral
./wdt.elf 5
```

> **超时复位测试：** 仅在允许开发板重启时执行以下命令。如果未及时按 Ctrl+C，超时后开发板将重启。

```shell
./wdt.elf 5 --no-feed
```

> **进程退出测试：** 以下命令会返回命令行，随后看门狗超时，开发板重启。进程退出后无法通过 Ctrl+C 取消复位。

```shell
./wdt.elf 5 --exit-no-handoff
```

```{admonition} 提示
WDT 接口细节请参考 [WDT API 文档](../../api_reference/peripheral/wdt.md)。
```
