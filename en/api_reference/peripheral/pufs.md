# PUFS Security Engine

Header file: `src/rtsmart/libs/rtsmart_hal/drivers/pufs/drv_pufs.h`

## Device Management

```c
int drv_pufs_open(drv_pufs_inst *inst);
int drv_pufs_close(drv_pufs_inst *inst);
```

The caller allocates a `drv_pufs_inst`, passes its address to `drv_pufs_open`, and opens `/dev/pufs`. It returns `0` on success and `-1` on failure. The device instance must remain valid throughout the entire operation. After all operations are complete, call `drv_pufs_close` to release the lock and file descriptor.

## Streaming Hash

```c
int drv_pufs_hash_init(drv_pufs_hash_inst *inst, drv_pufs_inst *dev, pufs_hashtype_t hash);
int drv_pufs_hash_update(drv_pufs_hash_inst *inst, const uint8_t *msg, uint32_t msglen);
int drv_pufs_hash_final(drv_pufs_hash_inst *inst, uint8_t *dgst, uint32_t *dlen);
```

Use a separate `drv_pufs_hash_inst` to store the state of the current calculation. The return value should be checked at each step; a non-zero value indicates failure.

1. `drv_pufs_hash_init` takes the opened device and algorithm, such as `HASH_SHA_256`.
2. Call `drv_pufs_hash_update` sequentially, submitting `msglen` bytes each time. This step may be skipped when calculating the digest of an empty message.
3. `drv_pufs_hash_final` writes the digest to `dgst` and the actual number of bytes to `*dlen`. `dlen` is not the input capacity; the caller must reserve enough space for the selected algorithm (32 bytes for SHA-256).

## Other Interfaces

| Function | Interface |
| --- | --- |
| HMAC | `drv_pufs_hmac_init`, `drv_pufs_hmac_update`, `drv_pufs_hmac_final` |
| CMAC | `drv_pufs_cmac_init`, `drv_pufs_cmac_update`, `drv_pufs_cmac_final` |
| Block cipher | `drv_pufs_cipher_init`, `drv_pufs_cipher_update`, `drv_pufs_cipher_final` |
| Random number | `drv_pufs_rng_read` |
| Signing and verification | `drv_pufs_ecdsa_sign`, `drv_pufs_ecdsa_verify`, `drv_pufs_rsa_sign`, `drv_pufs_rsa_verify` |

See `drv_pufs.h` for the complete declarations and the parameter restrictions for each mode. See [PUFS Test](../../app_develop_guide/media/cipher.md) for examples.
