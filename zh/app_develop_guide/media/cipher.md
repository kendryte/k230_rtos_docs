# PUFS 安全引擎测试

`src/rtsmart/examples/peripheral/pufs/Makefile` 将 `test_pufs.c`、`test_otp_cipher.c`、`test_hmac_long_key.c` 和 `test_pkc_hw.c` 链接为同一个测试程序 `pufs.elf`。

## 编译与运行

在 `make menuconfig` 中依次启用以下选项：

- `RT-Smart UserSpace Examples Configuration`
- `Enable build peripheral examples`
- `Enable Build pufs`

重新编译并烧录固件。确认开发板提供 `/dev/pufs` 后，在板端运行默认测试集：

```shell
cd /sdcard/app/examples/peripheral
./pufs.elf
```

要单独运行长密钥 HMAC 测试，执行 `./pufs.elf --hmac-long-keys`。测试入口与其他可选参数见 `test_pufs.c` 中的 `main()`。

参见 [PUFS HAL 接口](../../api_reference/peripheral/pufs.md)。
