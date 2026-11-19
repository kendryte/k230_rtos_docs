# Deep Processing (DPU) API Reference

## Overview

The DPU is primarily responsible for depth calculation for 3D structured light, providing depth information for 3D facial recognition.

### Functional Description

#### Bound Mode Invocation Flow

![Diagram; the description has been automatically generated](https://download.kendryte.com/developer/pictures/b85b814d3911bf8b3802ba97751ff941.png)

#### Unbound Mode Invocation Flow

![Diagram; the description has been automatically generated](https://download.kendryte.com/developer/pictures/dca3cfa887a526c493abced31b59afd2.png)

## API Reference

### DPU Usage

This functional module provides the following APIs:

- [kd_mpi_dpu_init](#kd_mpi_dpu_init)
- [kd_mpi_dpu_delete](#kd_mpi_dpu_delete)
- [kd_mpi_dpu_parse_file](#kd_mpi_dpu_parse_file)
- [kd_mpi_dpu_set_dev_attr](#kd_mpi_dpu_set_dev_attr)
- [kd_mpi_dpu_get_dev_attr](#kd_mpi_dpu_get_dev_attr)
- [kd_mpi_dpu_set_ref_image](#kd_mpi_dpu_set_ref_image)
- [kd_mpi_dpu_set_processed_ref_image](#kd_mpi_dpu_set_processed_ref_image)
- [kd_mpi_dpu_set_template_image](#kd_mpi_dpu_set_template_image)
- [kd_mpi_dpu_start_dev](#kd_mpi_dpu_start_dev)
- [kd_mpi_dpu_set_chn_attr](#kd_mpi_dpu_set_chn_attr)
- [kd_mpi_dpu_get_chn_attr](#kd_mpi_dpu_get_chn_attr)
- [kd_mpi_dpu_start_chn](#kd_mpi_dpu_start_chn)
- [kd_mpi_dpu_stop_chn](#kd_mpi_dpu_stop_chn)
- [kd_mpi_dpu_send_frame](#kd_mpi_dpu_send_frame)
- [kd_mpi_dpu_get_frame](#kd_mpi_dpu_get_frame)
- [kd_mpi_dpu_release_frame](#kd_mpi_dpu_release_frame)

#### kd_mpi_dpu_init

**Description**

Initializes the DPU device.

**Syntax**

```c
k_s32 kd_mpi_dpu_init(k_dpu_init_t *init);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| init | Pointer to the structure used to initialize the DPU device. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Related Topics**

[k_dpu_init_t](#k_dpu_init_t)

#### kd_mpi_dpu_delete

**Description**

Deletes an initialized DPU device.

**Syntax**

```c
k_s32 kd_mpi_dpu_delete();
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| None | None | None |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

This function can only be called after the DPU device has been initialized to delete the DPU.

#### kd_mpi_dpu_parse_file

**Description**

Parses DPU configuration parameters from a DPU configuration file.

**Syntax**

```c
k_s32 kd_mpi_dpu_parse_file(const k_char *param_path, k_dpu_dev_param_t *param, k_dpu_lcn_param_t *lcn_param, k_dpu_ir_param_t *ir_param, k_dpu_user_space_t *g_temp_space);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| param_path | Path to the configuration file | Input |
| param | Pointer to the DPU device parameter structure. The device parameters parsed from the configuration file are saved in this structure. | Output |
| lcn_param | Pointer to the LCN channel parameter structure. The channel parameters parsed from the configuration file are saved in this structure. | Output |
| ir_param | Pointer to the IR channel parameter structure. The channel parameters parsed from the configuration file are saved in this structure. | Output |
| g_temp_space | Pointer to the template image structure. The starting address of the template image parsed from the configuration file is saved in this structure. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

- DPU device parameters include long-period parameters and short-period parameters.
- lcn_param and ir_param are subsets of the DPU device parameters. If the DPU device parameters have already been configured, these two channel parameters can be ignored. To modify the parameters in these two channel parameter structures, either modify the channel parameters and then call kd_mpi_dpu_set_chn_attr to make the changes take effect, or modify the device parameters and then call kd_mpi_dpu_set_dev_attr to make the changes take effect. If only the channel parameters are modified, calling kd_mpi_dpu_set_chn_attr is more efficient.
- The template image structure contains the virtual and physical addresses of the template image parsed from the configuration file, as well as the size of the template image.

**Related Topics**

[k_dpu_dev_param_t](#k_dpu_dev_param_t)

#### kd_mpi_dpu_set_dev_attr

**Description**

Configures DPU device attributes.

**Syntax**

```c
k_s32 kd_mpi_dpu_set_dev_attr(k_dpu_dev_attr_t *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| attr | DPU device attributes | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

- This function can only be called to configure DPU device attributes after the DPU device has been initialized.
- When configuring the DPU device attributes for the first time, tytz_temp_recfg and align_depth_recfg in attr should be configured as K_TRUE so that the DPU loads the corresponding parameters. When subsequently changing the DPU device attributes, if the corresponding long-period parameters have not changed, these two members can be configured as K_FALSE to save the time required for the DPU to reload the long-period parameters.

**Related Topics**

[k_dpu_dev_attr_t](#k_dpu_dev_attr_t)

#### kd_mpi_dpu_get_dev_attr

**Description**

Gets DPU device attributes.

**Syntax**

```c
k_s32 kd_mpi_dpu_get_dev_attr(k_dpu_dev_attr_t *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| attr | DPU device attributes | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Related Topics**

[k_dpu_dev_attr_t](#k_dpu_dev_attr_t)

#### kd_mpi_dpu_set_ref_image

**Description**

Configures the DPU reference image.

**Syntax**

```c
k_s32 kd_mpi_dpu_set_ref_image(const k_char *ref_path);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ref_path | Reference image path | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

- This function must be called to configure the reference image after the DPU device attributes have been configured.

#### kd_mpi_dpu_set_processed_ref_image

**Description**

Configures the DPU reference image after offline processing.

**Syntax**

```c
k_s32 kd_mpi_dpu_set_processed_ref_image(const k_char *ref_path);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ref_path | Path to the processed reference image | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

- This function must be called to configure the reference image after the DPU device attributes have been configured. The configured reference image must be processed offline. Calling this function can save approximately 70 ms compared with [kd_mpi_dpu_set_ref_image](#kd_mpi_dpu_set_ref_image).

#### kd_mpi_dpu_set_template_image

**Description**

Configures the DPU template image.

**Syntax**

```c
k_s32 kd_mpi_dpu_set_template_image(k_dpu_user_space_t *temp_space);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| temp_space | Template image structure. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

- This function must be called to configure the reference image after the DPU device attributes have been configured.
- temp_space must be passed as a parameter when calling [kd_mpi_dpu_parse_file](#kd_mpi_dpu_parse_file) to obtain the template image information from the configuration file.

**Related Topics**

[k_dpu_user_space_t](#k_dpu_user_space_t)
[kd_mpi_dpu_parse_file](#kd_mpi_dpu_parse_file)

#### kd_mpi_dpu_start_dev

**Description**

Starts the DPU device.

**Syntax**

```c
k_s32 kd_mpi_dpu_start_dev();
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| None | None | None |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

#### kd_mpi_dpu_set_chn_attr

**Description**

Configures DPU channel attributes.

**Syntax**

```c
k_s32 kd_mpi_dpu_set_chn_attr(k_dpu_chn_lcn_attr_t *lcn_attr, k_dpu_chn_ir_attr_t *ir_attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| lcn_attr | Speckle image channel attributes. | Input |
| ir_attr | Infrared image channel attributes. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

- The current DPU device has two channels: 0 and 1. Configure lcn_attr-\>chn_num and ir_attr-\>chn_num (if the infrared image channel is enabled) to specify the input and output channels for the speckle image and infrared image, respectively.
- After the DPU device is started for the first time using [kd_mpi_dpu_start_dev](#kd_mpi_dpu_start_dev), this function should be called to configure the channel attributes. The speckle image channel must be configured, while the infrared image channel may be left unconfigured (set to NULL) if it is not enabled.
- If only the attributes of a certain channel need to be changed during operation, only the structure parameter for that channel can be passed, and the parameter for the other channel can be NULL. The parameters for both channels can also be passed at the same time. If the parameters for both channels are NULL, the configuration will not take effect.

**Related Topics**

[k_dpu_chn_lcn_attr_t](#k_dpu_chn_lcn_attr_t)
[k_dpu_chn_ir_attr_t](#k_dpu_chn_ir_attr_t)

#### kd_mpi_dpu_get_chn_attr

**Description**

Gets DPU channel attributes.

**Syntax**

```c
k_s32 kd_mpi_dpu_get_chn_attr(k_dpu_chn_lcn_attr_t *lcn_attr, k_dpu_chn_ir_attr_t *ir_attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| lcn_attr | Speckle image channel attributes. | Output |
| ir_attr | Infrared image channel attributes. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Related Topics**

[k_dpu_chn_lcn_attr_t](#k_dpu_chn_lcn_attr_t)
[k_dpu_chn_ir_attr_t](#k_dpu_chn_ir_attr_t)

#### kd_mpi_dpu_start_chn

**Description**

Starts a DPU channel.

**Syntax**

```c
k_s32 kd_mpi_dpu_start_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

- The channel number must be 0 or 1.

#### kd_mpi_dpu_stop_chn

**Description**

Stops a DPU channel.

**Syntax**

```c
k_s32 kd_mpi_dpu_stop_chn(k_u32 chn_num);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

- The channel number must be 0 or 1.

#### kd_mpi_dpu_send_frame

**Description**

Sends a frame of data to the DPU in non-binding mode.

**Syntax**

```c
k_s32 kd_mpi_dpu_send_frame(k_u32 chn_num, k_u64 addr, k_s32 s32_millisec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number | Input |
| addr | Physical address of the data to send | Input |
| s32_millisec | Wait time. When this parameter is set to -1, blocking mode is used, and the function does not return until the data is sent successfully. When this parameter is set to 0, non-blocking mode is used, and the function immediately returns zero upon successful transmission or another value upon failure. See [DPU Error Codes](#error-code) for failure details. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

- If both the speckle image and infrared image paths are enabled, the infrared image and speckle image must be input in strict alternating order.

#### kd_mpi_dpu_get_frame

**Description**

Gets a frame of data from the DPU.

**Syntax**

```c
k_s32 kd_mpi_dpu_get_frame(k_u32 chn_num, k_dpu_chn_result_u *result, k_s32 s32_millisec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| chn_num | Channel number | Input |
| result | DPU output result union, whose member variables are k_dpu_chn_lcn_result_t and k_dpu_chn_ir_result_t, respectively. The user determines which member is used as the output result for the channel according to the configuration of [kd_mpi_dpu_set_chn_attr](#kd_mpi_dpu_set_chn_attr). | Output |
| s32_millisec | Wait time. When this parameter is set to -1, blocking mode is used, and the function does not return until the data is obtained successfully. When this parameter is set to 0, non-blocking mode is used, and the function immediately returns zero upon successful retrieval or another value upon failure. See [DPU Error Codes](#error-code) for failure details. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

- If both the infrared image and speckle image are enabled, promptly retrieve the output results from both channels. Otherwise, the results in the buffer will overflow, making it impossible to continue inputting data.

**Related Topics**

[k_dpu_chn_result_u](#k_dpu_chn_result_u)
[k_dpu_chn_lcn_result_t](#k_dpu_chn_lcn_result_t)
[k_dpu_chn_ir_result_t](#k_dpu_chn_ir_result_t)
[k_dpu_disp_out_t](#k_dpu_disp_out_t)
[k_dpu_depth_out_t](#k_dpu_depth_out_t)
[k_dpu_ir_out_t](#k_dpu_ir_out_t)
[k_dpu_qlt_out_t](#k_dpu_qlt_out_t)

#### kd_mpi_dpu_release_frame

**Description**

Releases an obtained result in non-binding mode.

**Syntax**

```c
k_s32 kd_mpi_dpu_release_frame();
```

**Parameters**

None

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

**Notes**

- This function releases the data in the buffer in sequence, starting with the result generated first. The current DPU buffer size is 3. Release the result obtained by using [kd_mpi_dpu_get_frame](#kd_mpi_dpu_get_frame) as soon as possible after use.

#### kd_mpi_dpu_set_aligned_ref_image

**Description**

Sets a 64-bit-aligned reference image.

**Syntax**

```c
k_s32 kd_mpi_dpu_set_aligned_ref_image(const k_char *ref_path);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ref_path | Reference image file path. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

#### kd_mpi_dpu_stop_dev

**Description**

Stops a started DPU device.

**Syntax**

```c
k_s32 kd_mpi_dpu_stop_dev();
```

**Parameters**

None.

**Return Value**

| Return Value | Description |
| --- | --- |
| `0` | Success. |
| Non-`0` | Failure. See the error codes for the corresponding module. |

**Requirements**

- Header file: `mpi_dpu_api.h`
- Library file: `libdpu.a`

## Data Types

### Common Data Types

This module has the following data types:

- [k_dpu_init_t](#k_dpu_init_t)
- [k_dpu_dev_param_t](#k_dpu_dev_param_t)
- [k_dpu_lcn_param_t](#k_dpu_lcn_param_t)
- [k_dpu_ir_param_t](#k_dpu_ir_param_t)
- [k_dpu_user_space_t](#k_dpu_user_space_t)
- [k_dpu_dev_attr_t](#k_dpu_dev_attr_t)
- [k_dpu_chn_lcn_attr_t](#k_dpu_chn_lcn_attr_t)
- [k_dpu_chn_ir_attr_t](#k_dpu_chn_ir_attr_t)
- [k_dpu_chn_result_u](#k_dpu_chn_result_u)
- [k_dpu_chn_lcn_result_t](#k_dpu_chn_lcn_result_t)
- [k_dpu_chn_ir_result_t](#k_dpu_chn_ir_result_t)
- [k_dpu_disp_out_t](#k_dpu_disp_out_t)
- [k_dpu_depth_out_t](#k_dpu_depth_out_t)
- [k_dpu_ir_out_t](#k_dpu_ir_out_t)
- [k_dpu_qlt_out_t](#k_dpu_qlt_out_t)

#### k_dpu_init_t

**Description**

DPU device initialization structure

**Syntax**

```c
typedef struct {
    k_u32 start_num;
    k_u32 buffer_num;
} k_dpu_init_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| start_num | Starting frame number of the DPU device (that is, the frame number of the first frame calculated by the DPU). |
| buffer_num | Number of DPU cache buffers. The minimum value is 1 |

**Related Topics**

[kd_mpi_dpu_init](#kd_mpi_dpu_init)

#### k_dpu_dev_param_t

**Description**

DPU device parameter structure.

**Syntax**

```c
typedef struct
{
    k_dpu_long_parameter_t lpp;
    k_dpu_short_parameter_t spp;
} k_dpu_dev_param_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| lpp | DPU long-period parameter structure |
| spp | DPU short-period parameter structure |

**Notes**

- When a user needs to change a value in the long-period parameters, the virtual address member variable should be used.

**Related Topics**

[k_dpu_long_parameter_t](#k_dpu_long_parameter_t)
[kd_mpi_dpu_parse_file](#kd_mpi_dpu_parse_file)

#### k_dpu_lcn_param_t

**Description**

Speckle pattern channel parameter structure.

**Syntax**

```c
typedef struct {
    k_u8 matching_length_left_p0;
    k_u8 matching_length_right_p0;

    float image_check_match_threshold;
    float depth_p1;
    float depth_p2;
    float depth_precision;
} k_dpu_lcn_param_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| matching_length_left_p0 | Coarse search: leftward search range for disparity calculation. Value range: 0~256, integer |
| matching_length_right_p0 | Coarse search: rightward search range for disparity calculation. Value range: 0~256, integer |
| image_check_match_threshold | Speckle pattern quality assessment: template matching threshold. Value range: 0.0~1.0, floating-point with 0.01 precision |
| depth_p1 | Disparity-to-depth conversion: depth value calculation coefficient p1. Value range: 0.0~50000.0, floating-point with 0.01 precision |
| depth_p2 | Disparity-to-depth conversion: depth value calculation coefficient p2. Value range: -5.0~100.0, floating-point with 0.01 precision |
| depth_precision | Disparity-to-depth conversion: depth value precision (multiple). Value range: 0.0~100.0, floating-point with 0.1 precision |

**Notes**

- This channel structure parameter is a subset of the device structure parameters. If the device parameters have already been configured and the channel parameters are identical to the device parameters, the channel parameters do not need to be configured.

**Related Topics**

[kd_mpi_dpu_parse_file](#kd_mpi_dpu_parse_file)

#### k_dpu_ir_param_t

**Description**

Infrared image channel parameter structure.

**Syntax**

```c
typedef struct {
    float depth_k1;
    float depth_k2;
    float tz;
} k_dpu_ir_param_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| depth_k1 | Directly and entirely corresponds to one register. Three-image alignment: depth value calculation coefficient k1. Value range: 2e-4~1e-2, floating-point with 1e-5 precision |
| depth_k2 | Directly and entirely corresponds to one register. Three-image alignment: depth value calculation coefficient k2. Value range: 0.5~1.5, floating-point with 0.001 precision |
| tz | Directly and entirely corresponds to one register. Three-image alignment: projector offset in the z direction (millimeters). Value range: -5.0~5.0, floating-point with 0.001 precision |

**Notes**

- This channel structure parameter is a subset of the device structure parameters. If the device parameters have already been configured and the channel parameters are identical to the device parameters, the channel parameters do not need to be configured.

**Related Topics**

[kd_mpi_dpu_parse_file](#kd_mpi_dpu_parse_file)

#### k_dpu_user_space_t

**Description**

User-acquired template image structure parameters.

**Syntax**

```c
typedef struct {
    k_bool used;
    k_u32 size;
    k_u64 phys_addr;
    void *virt_addr;
} k_dpu_user_space_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| used | Users do not need to pay attention to this |
| size | Size of the template image acquired by the user |
| phys_addr | Physical address of the template image |
| virt_addr | Virtual address of the template image |

**Related Topics**

[kd_mpi_dpu_parse_file](#kd_mpi_dpu_parse_file)

#### k_dpu_dev_attr_t

**Description**

Structure for configuring DPU device attributes.

**Syntax**

```c
typedef struct {
    k_dpu_mode_e mode;
    k_bool tytz_temp_recfg;
    k_bool align_depth_recfg;
    k_bool ir_never_open;
    k_u32 param_valid;
    k_dpu_dev_param_t dev_param;
} k_dpu_dev_attr_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| mode | DPU operating mode, including bind mode and unbind mode. |
| tytz_temp_recfg | Whether to update and load the SAD temperature compensation parameters and the TyTz row compensation calculation. When this flag is K_FALSE, it indicates that no update is performed; when this flag is K_TRUE, it indicates that an update is performed. |
| align_depth_recfg | Whether to update and load the three-image alignment/depth conversion calculation parameters. When this flag is K_FALSE, it indicates that no update is performed; when this flag is K_TRUE, it indicates that an update is performed. |
| ir_never_open | The VB pool is configured when the DPU device starts and is released when the DPU device is suspended. Its size is initialized when the device starts. Therefore, space for five parts is reserved when the device starts: depth/disparity map, infrared output, quality inspection, coarse-to-fine column disparity, and initial row-column disparity. Users can select whether to enable three-image alignment during the usage period through dev_param.spp.flag_align. If no infrared image output occurs throughout the entire usage period, there is no need to reserve space for the infrared image. Configuring it to K_TRUE indicates that no space needs to be reserved for infrared image output, while configuring it to K_FALSE indicates that space needs to be reserved for infrared image output. |
| param_valid | When configuring DPU device attributes, the user sets this member to any non-zero value. When the device attributes take effect, that arbitrary value is returned in the output result of the corresponding frame where they take effect. |
| dev_param | DPU device parameter structure. |

**Notes**

- When configuring DPU device attributes for the first time, tytz_temp_recfg and align_depth_recfg should be configured to K_TRUE so that the DPU loads the corresponding parameters.

**Related Topics**

[k_dpu_dev_param_t](#k_dpu_dev_param_t)
[kd_mpi_dpu_set_dev_attr](#kd_mpi_dpu_set_dev_attr)

#### k_dpu_chn_lcn_attr_t

**Description**

Structure for configuring speckle pattern channel attributes

**Syntax**

```c
typedef struct {
    k_u8 param_valid;
    k_s32 chn_num;
    k_dpu_lcn_param_t lcn_param;
} k_dpu_chn_lcn_attr_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| param_valid | When configuring speckle pattern channel attributes, the user sets this member to any non-zero value. When the device attributes take effect, that arbitrary value is returned in the output result of the corresponding frame where they take effect. |
| chn_num | Channel number. The current DPU device has two channels in total. The user can set this channel number to 0 or 1, and the speckle pattern channel will input and output in the corresponding channel. If the infrared image channel is enabled, this channel number should differ from the infrared image channel number. |
| lcn_param | Speckle pattern channel parameters. |

**Related Topics**

[kd_mpi_dpu_set_chn_attr](#kd_mpi_dpu_set_chn_attr)

#### k_dpu_chn_ir_attr_t

**Description**

Structure for configuring infrared image channel attributes

**Syntax**

```c
typedef struct {
    k_u8 param_valid;
    k_s32 chn_num;
    k_dpu_ir_param_t ir_param;
} k_dpu_chn_ir_attr_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| param_valid | When configuring speckle pattern channel attributes, the user sets this member to any non-zero value. When the device attributes take effect, that arbitrary value is returned in the output result of the corresponding frame where they take effect. |
| chn_num | Channel number. The current DPU device has two channels in total. The user can set this channel number to 0 or 1, and the infrared image channel will input and output in the corresponding channel. This channel number should differ from the speckle pattern channel number. |
| ir_param | Infrared image channel parameters. |

**Related Topics**

[kd_mpi_dpu_set_chn_attr](#kd_mpi_dpu_set_chn_attr)

#### k_dpu_chn_result_u

**Description**

Union for obtaining DPU output results

**Syntax**

```c
typedef union {
    k_dpu_chn_lcn_result_t lcn_result;
    k_dpu_chn_ir_result_t ir_result;
} k_dpu_chn_result_u;
```

**Members**

| Member Name | Description |
| --- | --- |
| lcn_result | Speckle pattern channel output result structure. [k_dpu_chn_lcn_result_t](#k_dpu_chn_lcn_result_t) |
| ir_result | Infrared image channel output result structure. [k_dpu_chn_ir_result_t](#k_dpu_chn_ir_result_t) |

**Notes**

- The user must select the member to be used as the output result according to the user's own configuration. In [kd_mpi_dpu_set_chn_attr](#kd_mpi_dpu_set_chn_attr), the user configures the correspondence between the channel number and the channel type.

**Related Topics**

[k_dpu_chn_lcn_result_t](#k_dpu_chn_lcn_result_t)
[k_dpu_chn_ir_result_t](#k_dpu_chn_ir_result_t)
[kd_mpi_dpu_get_frame](#kd_mpi_dpu_get_frame)

#### k_dpu_chn_lcn_result_t

**Description**

Structure for the DPU speckle pattern channel output result

**Syntax**

```c
typedef struct {
    k_u32 time_ref;
    k_u64 pts;
    k_dpu_disp_out_t disp_out;
    k_dpu_depth_out_t depth_out;
    k_dpu_qlt_out_t qlt_out;
    k_dpu_param_flag_t flag;
} k_dpu_chn_lcn_result_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| pts | Timestamp. Valid in bind mode. |
| disp_out | Disparity map output result structure. |
| depth_out | Depth map output result structure. |
| qlt_out | Quality inspection output result structure. It includes the quality inspection result, coarse-to-fine column disparity (initial resolution) result, and initial row-column disparity result. |
| flag | This structure indicates the frame in which the user-configured parameters take effect. The structure contains the param_valid variables in [k_dpu_dev_attr_t](#k_dpu_dev_attr_t), [k_dpu_chn_lcn_attr_t](#k_dpu_chn_lcn_attr_t), and [k_dpu_chn_ir_attr_t](#k_dpu_chn_ir_attr_t). |

**Related Topics**

[k_dpu_disp_out_t](#k_dpu_disp_out_t)
[k_dpu_depth_out_t](#k_dpu_depth_out_t)
[k_dpu_qlt_out_t](#k_dpu_qlt_out_t)
[kd_mpi_dpu_get_frame](#kd_mpi_dpu_get_frame)

#### k_dpu_chn_ir_result_t

**Description**

Structure for the DPU infrared image channel output result

**Syntax**

```c
typedef struct {
    k_u32 time_ref;
    k_u64 pts;
    k_dpu_ir_out_t ir_out;
    k_dpu_param_flag_t flag;
} k_dpu_chn_ir_result_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| pts | Timestamp. Valid in bind mode. |
| ir_out | Infrared image output result structure. |
| flag | This structure indicates the frame in which the user-configured parameters take effect. The structure contains the param_valid variables in [k_dpu_dev_attr_t](#k_dpu_dev_attr_t), [k_dpu_chn_lcn_attr_t](#k_dpu_chn_lcn_attr_t), and [k_dpu_chn_ir_attr_t](#k_dpu_chn_ir_attr_t). |

**Related Topics**

[k_dpu_ir_out_t](#k_dpu_ir_out_t)
[kd_mpi_dpu_get_frame](#kd_mpi_dpu_get_frame)

#### k_dpu_disp_out_t

**Description**

Structure for the disparity map output result

**Syntax**

```c
typedef struct {
    k_bool valid;
    k_u32 length;
    k_u64 disp_phys_addr;
    k_u64 disp_virt_addr;
} k_dpu_disp_out_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| valid | K_TRUE: indicates that the output result is valid; K_FALSE: indicates that the output result is invalid. |
| length | Output result length. |
| disp_phys_addr | Physical address of the disparity map output result. |
| disp_virt_addr | Virtual address of the disparity map output result. |

**Related Topics**

[k_dpu_chn_lcn_result_t](#k_dpu_chn_lcn_result_t)
[kd_mpi_dpu_get_frame](#kd_mpi_dpu_get_frame)

#### k_dpu_depth_out_t

**Description**

Structure for the depth map output result

**Syntax**

```c
typedef struct {
    k_bool valid;
    k_u32 length;
    k_u64 depth_phys_addr;
    k_u64 depth_virt_addr;
} k_dpu_depth_out_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| valid | K_TRUE: indicates that the output result is valid; K_FALSE: indicates that the output result is invalid. |
| length | Output result length. |
| depth_phys_addr | Physical address of the depth map output result. |
| depth_virt_addr | Virtual address of the depth map output result. |

**Related Topics**

[k_dpu_chn_lcn_result_t](#k_dpu_chn_lcn_result_t)
[kd_mpi_dpu_get_frame](#kd_mpi_dpu_get_frame)

#### k_dpu_ir_out_t

**Description**

Structure for the infrared image output result

**Syntax**

```c
typedef struct {
    k_bool valid;
    k_u32 length;
    k_u64 ir_phys_addr;
    k_u64 ir_virt_addr;
} k_dpu_ir_out_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| valid | K_TRUE: indicates that the output result is valid; K_FALSE: indicates that the output result is invalid. |
| length | Output result length. |
| ir_phys_addr | Physical address of the infrared image output result. |
| ir_virt_addr | Virtual address of the infrared image output result. |

**Related Topics**

[k_dpu_chn_ir_result_t](#k_dpu_chn_ir_result_t)
[kd_mpi_dpu_get_frame](#kd_mpi_dpu_get_frame)

#### k_dpu_qlt_out_t

**Description**

Structure for the quality inspection output result

**Syntax**

```c
typedef struct {
    k_bool valid;
    k_u32 qlt_length;
    k_u32 sad_disp_length;
    k_u32 init_sad_disp_length;
    k_u64 qlt_phys_addr;
    k_u64 qlt_virt_addr;
    k_u64 sad_disp_phys_addr;
    k_u64 sad_disp_virt_addr;
    k_u64 init_sad_disp_phys_addr;
    k_u64 init_sad_disp_virt_addr;
} k_dpu_qlt_out_t;
```

**Members**

| Member Name | Description |
| --- | --- |
| valid | K_TRUE: indicates that the output result is valid; K_FALSE: indicates that the output result is invalid. |
| qlt_length | Quality inspection output result length. |
| sad_disp_length | Coarse-to-fine column disparity (initial resolution) output result length. |
| init_sad_disp_length | Initial row-column disparity output result length. |
| qlt_phys_addr | Physical address of the quality inspection output result. |
| qlt_virt_addr | Virtual address of the quality inspection output result. |
| sad_disp_phys_addr | Physical address of the coarse-to-fine column disparity (initial resolution) output result. |
| sad_disp_virt_addr | Virtual address of the coarse-to-fine column disparity (initial resolution) output result. |
| init_sad_disp_phys_addr | Physical address of the initial row-column disparity output result. |
| init_sad_disp_virt_addr | Virtual address of the initial row-column disparity output result. |

**Related Topics**

[k_dpu_chn_lcn_result_t](#k_dpu_chn_lcn_result_t)
[kd_mpi_dpu_get_frame](#kd_mpi_dpu_get_frame)

### Long- and Short-Cycle Parameter Types

This module provides the following data types:

- [k_dpu_long_parameter_t](#k_dpu_long_parameter_t)
- [k_dpu_short_parameter_t](#k_dpu_short_parameter_t)

#### k_dpu_long_parameter_t

**Description**

DPU long-cycle parameter structure

**Syntax**

The long-cycle parameter has too many members to display here. For the k_dpu_long_parameter_t structure, see k_dpu_comm.h in K230_SDK.

**Notes**

- When users need to change values in the long-cycle parameters, they should use virtual address member variables.

**Related Topics**

[k_dpu_dev_param_t](#k_dpu_dev_param_t)
[kd_mpi_dpu_parse_file](#kd_mpi_dpu_parse_file)
[kd_mpi_dpu_set_dev_attr](#kd_mpi_dpu_set_dev_attr)

#### k_dpu_short_parameter_t

**Description**

DPU short-cycle parameter structure

**Syntax**

The short-cycle parameter has too many members to display here. For the k_dpu_short_parameter_t structure, see k_dpu_comm.h in K230_SDK.

**Related Topics**

[k_dpu_dev_param_t](#k_dpu_dev_param_t)
[kd_mpi_dpu_set_dev_attr](#kd_mpi_dpu_set_dev_attr)
[kd_mpi_dpu_get_dev_attr](#kd_mpi_dpu_get_dev_attr)

<a id="error-code"></a>

## Error Codes

<a id="dpu-error-code"></a>

### dpu Error Codes

Table 41

| Error Code | Macro Definition | Description |
| --- | --- | --- |
| 0xa0118001 | K_ERR_DPU_INVALID_DEVID | Invalid device number |
| 0xa0118002 | K_ERR_DPU_INVALID_CHNID | Invalid channel number |
| 0xa0118003 | K_ERR_DPU_ILLEGAL_PARAM | Invalid parameter |
| 0xa0118004 | K_ERR_DPU_EXIST | The DPU device already exists |
| 0xa0118005 | K_ERR_DPU_UNEXIST | The DPU device does not exist |
| 0xa0118006 | K_ERR_DPU_NULL_PTR | Null pointer error |
| 0xa0118007 | K_ERR_DPU_NOT_CONFIG | The DPU has not been configured |
| 0xa0118008 | K_ERR_DPU_NOT_SUPPORT | Unsupported feature |
| 0xa0118009 | K_ERR_DPU_NOT_PERM | Operation not permitted |
| 0xa011800c | K_ERR_DPU_NOMEM | Failed to allocate memory, such as when system memory is insufficient |
| 0xa011800d | K_ERR_DPU_NOBUF | Insufficient BUFF |
| 0xa011800e | K_ERR_DPU_BUF_EMPTY | BUFF is empty |
| 0xa011800f | K_ERR_DPU_BUF_FULL | BUFF is full |
| 0xa0118010 | K_ERR_DPU_NOTREADY | The device is not ready |
| 0xa0118011 | K_ERR_DPU_BADADDR | Invalid address |
| 0xa0118012 | K_ERR_DPU_BUSY | The DPU is busy |

## Debug Information

### Overview

The debug information uses the proc filesystem to reflect the current system's operating status in real time. The recorded information can be used for problem location and analysis.

**File Directory**

/proc/

**File List**

| File Name | Description |
| --- | --- |
| umap/dpu | Records some information about the current dpu module |

### Debug Information

**Debug Information**

```shell
----------------------DPU Device Information----------------------
--------------------Pathway Switch Information--------------------
downScale: false align: false
align_ir: false align_rgbCoord: false
depthout: false denoise: false
median_p0: false median_denoise: false
median_post: false median_ir: false
check: false

----------------------Image Size Information----------------------
width_speckle: 0 height_speckle: 0
width_color: 0 height_color: 0
width_output: 0 height_output: 0

---------------------Result Length Information--------------------
sad_disp_x: 0 init_sad_disp_xy: 0
quanlity_check: 0 ir: 0
disp/depth: 0

----------------------------Frame Count---------------------------
from open to close, dpu has send 0 frames
```

**Pathway Selection Information**

| Parameter | Description |
| --- | --- |
| downScale | Whether to use reduced resolution for coarse search |
| align | Whether to align the three images |
| align_ir | Whether to align the infrared image |
| align_rgbCoord | Whether to align the disparity values to the color image coordinate system |
| depthout | Whether to output the depth image |
| denoise | Whether to denoise the disparity image |
| median_p0 | Whether to apply median filtering during coarse search |
| median_denoise | Whether to apply internal median filtering for disparity denoising |
| median_post | Whether to apply median filtering to the disparity image in disparity post-processing/three-image alignment |
| median_ir | Whether to apply median filtering to the infrared image in three-image alignment |
| check | Whether to perform speckle pattern quality detection and initial search |

**Image Size Information**

| Parameter | Description |
| --- | --- |
| width_speckle | Number of pixels in the width of the original speckle image/infrared image |
| height_speckle | Number of pixels in the height of the original speckle image/infrared image |
| width_color | Number of pixels in the width of the original color image |
| height_color | Number of pixels in the height of the original color image |
| width_output | Number of pixels in the width of the output disparity image/depth image/infrared image |
| height_output | Number of pixels in the height of the output disparity image/depth image/infrared image |

**Result Length Information**

| Parameter | Description |
| --- | --- |
| sad_disp_x | Result length of coarse column disparity (initial resolution) |
| init_sad_disp_xy | Result length of initial row/column disparity output |
| quanlity_check | Quality detection result length |
| ir | Infrared image result length |
| disp/depth | Disparity image/depth image result length |

The debugging information needs to be viewed while dpu is running. After dpu finishes running, all current information will be reset to zero.

## demo Description

### dpu demo Overview

The dpu demo implements two modes: unbound and bound. Enter /bin/sample_dpu.elf in msh to run in unbound mode; it ends after running ten frames. Enter /bin/sample_dpu.elf BOUND in msh to run in bound mode, with vvi acting as the simulated upstream device continuously providing data to the dpu. After the dpu finishes computation, the information is displayed.

### Feature Description

The demo includes initializing and deleting the dpu, parsing parameters from configuration files, configuring device properties, configuring channel properties, starting and pausing the device, starting and pausing channels, inputting and outputting data, and pipeline binding.

#### Unbound Mode

The dpu device is initialized by calling an API, parameters are parsed from a configuration file, device properties are configured based on the parsed parameters, the reference image and template image are set by calling an API, the dpu device is started, speckle image and infrared image channel properties are configured, the channel is started, ten frames are input in a loop and compared with the results before stopping, the channel is stopped, the device is stopped, and the device is deleted.

#### Bound Mode

The dpu device is initialized by calling an API, parameters are parsed from a configuration file, the vvi and dpu channels are bound, device properties are configured based on the parsed parameters, the reference image and template image are set by calling an API, the dpu device is started, speckle image and infrared image channel properties are configured, the dpu channel is started, and the vvi channel is started. As the simulated upstream data source, vvi continuously inputs data to the dpu. After the user enters e, the channels and device are stopped.

#### Compilation and Execution

For compilation and execution, refer to the document 《K230 SDK Demo User Guide》.
