# PUFS 安全引擎

头文件: `src/rtsmart/libs/rtsmart_hal/drivers/pufs/drv_pufs.h`

## 设备管理

```c
int drv_pufs_open(drv_pufs_inst *inst);
int drv_pufs_close(drv_pufs_inst *inst);
```

由调用方分配 `drv_pufs_inst`，将其地址传给 `drv_pufs_open`，打开 `/dev/pufs`。成功返回 `0`，失败返回 `-1`。设备实例必须在整个操作期间有效。所有操作结束后调用 `drv_pufs_close` 释放锁和文件描述符。

## 流式哈希

```c
int drv_pufs_hash_init(drv_pufs_hash_inst *inst, drv_pufs_inst *dev, pufs_hashtype_t hash);
int drv_pufs_hash_update(drv_pufs_hash_inst *inst, const uint8_t *msg, uint32_t msglen);
int drv_pufs_hash_final(drv_pufs_hash_inst *inst, uint8_t *dgst, uint32_t *dlen);
```

使用独立的 `drv_pufs_hash_inst` 保存本次计算的状态。每一步都应检查返回值，非零表示失败。

1. `drv_pufs_hash_init` 接收已打开的设备和算法，例如 `HASH_SHA_256`。
2. 按顺序调用 `drv_pufs_hash_update`，每次提交 `msglen` 字节。计算空消息的摘要时可跳过此步。
3. `drv_pufs_hash_final` 将摘要写入 `dgst`，实际字节数写入 `*dlen`。`dlen` 不是输入容量，调用方须为所选算法预留足够空间（SHA-256 为 32 字节）。

## 其他接口

| 功能 | 接口 |
| --- | --- |
| HMAC | `drv_pufs_hmac_init`, `drv_pufs_hmac_update`, `drv_pufs_hmac_final` |
| CMAC | `drv_pufs_cmac_init`, `drv_pufs_cmac_update`, `drv_pufs_cmac_final` |
| 分组密码 | `drv_pufs_cipher_init`, `drv_pufs_cipher_update`, `drv_pufs_cipher_final` |
| 随机数 | `drv_pufs_rng_read` |
| 签名与验签 | `drv_pufs_ecdsa_sign`, `drv_pufs_ecdsa_verify`, `drv_pufs_rsa_sign`, `drv_pufs_rsa_verify` |

完整声明及各模式的参数限制见 `drv_pufs.h`。用例见 [PUFS 测试](../../app_develop_guide/media/cipher.md)。
