# PUFS Security Engine Tests

`src/rtsmart/examples/peripheral/pufs/Makefile` links `test_pufs.c`, `test_otp_cipher.c`, `test_hmac_long_key.c`, and `test_pkc_hw.c` into the same test program, `pufs.elf`.

## Compilation and Execution

In `make menuconfig`, enable the following options in order:

- `RT-Smart UserSpace Examples Configuration`
- `Enable build peripheral examples`
- `Enable Build pufs`

Rebuild and flash the firmware. After confirming that the development board provides `/dev/pufs`, run the default test suite on the board:

```shell
cd /sdcard/app/examples/peripheral
./pufs.elf
```

To run the long-key HMAC test separately, execute `./pufs.elf --hmac-long-keys`. See `main()` in `test_pufs.c` for the test entry point and other available arguments.

See [PUFS HAL Interface](../../api_reference/peripheral/pufs.md).
