# Display Write-Back (WBC) Capture Example

## Overview

This example binds camera images to a display video layer, then uses the VO Display Write-Back Controller (Write Back Controller, WBC) to capture the composited display result and save it as a YUV file in NV12 format. A virtual display device is used by default, so no physical screen needs to be connected.

Source code location: `src/rtsmart/examples/mpp/sample_vo_wbc_dump/sample_vo_wbc.c`.

## Building and Running

Refer to the [Firmware Build Guide](../../userguide/how_to_build.md) to enable and build the `sample_vo_wbc_dump` example. The build artifact is `src/rtsmart/examples/elf/mpp/sample_vo_wbc_dump.elf`.

After placing the program on the development board, run the following commands in the directory where the program is located:

```shell
./sample_vo_wbc_dump.elf -H
./sample_vo_wbc_dump.elf -n 10
```

An available image sensor should be connected before running, and the `/data` directory must be writable. By default, the program uses the CSI interface specified in the board-level configuration and probes the sensor at 1920×1080, 30 fps.

### Command-Line Parameters

| Parameter | Description | Default |
| --- | --- | --- |
| `-c, --connector <type>` | Display connector type; the type value for a physical screen can be queried using `list_connector` | Virtual display device |
| `-s, --csi <num>` | CSI interface number, ranging from 0 to 2 | Board-level configuration `CONFIG_MPP_SENSOR_DEFAULT_CSI` |
| `-w, --width <pixels>` | Preview image width, which must be a multiple of 8; must be specified together with the height | Determined by the logical display size for a physical screen; 1920 for a virtual display |
| `-h, --height <pixels>` | Preview image height, which must be even; must be specified together with the width | Determined by the logical display size for a physical screen; 1080 for a virtual display |
| `-r, --rotation <deg>` | Display rotation angle; 0, 90, 180, or 270 may be selected; virtual displays support only 0 | 0 |
| `-n, --frames <num>` | Number of frames to save, which must be greater than 0 | 10 |
| `-L, --lane <2\|4>` | Preferred MIPI lane count | Automatically selected |
| `-H, --help` | Displays help information | None |

## Run Results

The program automatically exits after capturing the specified number of frames and can also be interrupted with `Ctrl+C`. The output file is fixed as `/data/wbc_dump_out.yuv` and is overwritten on each run.

The file stores the Y plane and interleaved UV plane sequentially by frame, with no file header. Each frame is `width × height × 3 / 2` bytes; the actual writeback dimensions can be confirmed from the `Dumped frame` information printed by the program.

After copying the file to a computer, it can be played back at its actual dimensions. For example, the default virtual display size is 1920×1080:

```shell
ffplay -f rawvideo -pixel_format nv12 -video_size 1920x1080 wbc_dump_out.yuv
```

The program also prints the luminance range, average luminance, and content hash for the first, middle, and last frames, making it easy to check whether the image is updating.

## API Call Flow

1. Initialize the video buffer, image capture, and display devices, and bind the VICAP preview channel to the video layer.
1. Start capture and wait for the first frame to become ready.
1. Call `kd_display_wbc_configure(3)` and `kd_display_wbc_enable()` to enable display writeback.
1. Use `kd_display_wbc_dump_frame()` to obtain a frame, write it to the file, and then call `kd_display_wbc_release_frame()` to release it.
1. Disable writeback, unbind the channel, and release the capture and display resources.

For interface parameters and resource lifecycle, see the [Display Output API Manual](../../api_reference/mpp/display.md).
