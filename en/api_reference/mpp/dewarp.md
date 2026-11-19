# Distortion Correction and Scaling (Dewarp) API Reference

## Overview

Dewarp provides image distortion correction (DWE) and scaling processing (VSE). The header file is `mpi_dewarp_api.h`, type definitions are in `k_dewarp_comm.h`, and the relevant implementation is located in `libvicap.a`.

When configuring distortion correction for the capture pipeline, prioritize the VICAP coordination interface below. Ordinary capture and display applications do not need to directly manipulate DWE bus, interrupt, and register parameters.

## API Reference

### Coordination with VICAP

**Description**

Configures or exits distortion correction processing in the capture pipeline.

**Syntax**

```c
int kd_mpi_dw_init(struct k_dw_settings *settings);
int kd_mpi_dw_exit(unsigned dev_id);
int kd_mpi_vicap_dw_init(k_isp_dev dev_num);
void kd_mpi_vicap_dw_exit(k_isp_dev dev_num);
int kd_mpi_vicap_dw_load(struct k_dw_load_request *lr);
int kd_mpi_vicap_dw_dump_register(k_isp_dev dev_num, FILE *f);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| settings | Configuration such as input/output dimensions, format, cropping, partitioning, LUT address and size, device and VB pool. | Input |
| dev_id、dev_num | Device number. | Input |
| lr | Inputs `vb_info` and `output_vb_info` for each output channel. | Input |
| f | Opened file that receives register information. | Input |

**Return Values**

`int` status interfaces return `0` for success and non-`0` for failure; `void` interfaces have no return value.

**Requirements**

- Header file: `mpi_dewarp_api.h`
- Library file: `libvicap.a`

**Notes**

`kd_mpi_vicap_init()` must be called before `kd_mpi_dw_init()`, because VICAP initialization resets Dewarp. Release correction resources only after stopping upstream processing. Image and lookup table buffers must remain valid while in use.

### Low-Level Device Control

**Description**

Initializes/exits the device, controls the bus and interrupts, and queries interrupt status.

**Syntax**

```c
int kd_mpi_dewarp_init(void);
void kd_mpi_dewarp_exit(void);
int kd_mpi_dewarp_reset(void);
int kd_mpi_dewarp_dwe_enable_bus(void);
int kd_mpi_dewarp_dwe_disable_bus(void);
int kd_mpi_dewarp_dwe_disable_irq(void);
int kd_mpi_dewarp_clear_irq(bool select);
uint32_t kd_mpi_dewarp_read_irq(bool select);
int kd_mpi_dewarp_mask_irq(uint32_t mask);
int kd_mpi_dewarp_poll_irq(void);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | | --- |
| select | Interrupt source selection. | Input |
| mask | Interrupt mask. | Input |

**Return Values**

`read_irq()` returns the interrupt status word, and `exit()` has no return value; other status interfaces return `0` for success and non-`0` for failure.

**Requirements**

- Header file: `mpi_dewarp_api.h`
- Library file: `libvicap.a`

**Notes**

Direct operation is not required for ordinary capture and display applications. The compatible auxiliary interfaces `kd_mpi_dewarp_enable_bus()`, `kd_mpi_dewarp_disable_bus()`, and `kd_mpi_dewarp_disable_irq()` call the corresponding `dwe_*` interfaces, respectively.

### Low-Level Parameters and Buffers

**Description**

Configures correction/scaling parameters and hardware buffers.

**Syntax**

```c
int kd_mpi_dewarp_dwe_s_params(struct k_dwe_hw_info *params);
int kd_mpi_dewarp_set_map_lut_addr(uint32_t addr);
int kd_mpi_dewarp_start_dwe(void);
int kd_mpi_dewarp_vse_s_params(struct k_vse_params *params);
int kd_mpi_dewarp_update_buffer(uint32_t *addr);
int kd_mpi_dewarp_set_mi_info(void);
int kd_mpi_dewarp_set_dst_buffer_addr(uint32_t addr);
int kd_mpi_dewarp_start_dma_read(uint32_t addr);
int kd_mpi_dewarp_set_dma_buffer_info(uint32_t addr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| params | DWE or VSE parameters; see the data types for details. | Input |
| addr | Physical address of the LUT, image, or DMA buffer; `update_buffer` receives an array of addresses. | Input |

**Return Values**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. Refer to the corresponding module error codes. |

**Requirements**

- Header file: `mpi_dewarp_api.h`
- Library file: `libvicap.a`

**Notes**

The address parameter width is `uint32_t`; image and lookup table data must be prepared before calling.

## Data Types

**Members**

| Type | Description |
| --- | --- |
| `struct k_dw_settings` | Input/output image, cropping, partitioning, LUT, device, and VB pool configurations; the image format uses `enum k_dw_pix_format` and cannot be assigned a `k_pixel_format` value directly. |
| `struct k_dw_load_request` | Input `vb_info` and `output_vb_info` for each channel. |
| `struct k_dwe_hw_info` | Correction size, format, stride, lookup table size, and partitioning parameters. |
| `struct k_vse_params` | Cropping, scaling, and output parameters. |

See `k_dewarp_comm.h` for the structure definitions.
