# USB Camera Face Detection Example

## Overview

UVC+AI application is a common application scenario in embedded systems. It combines UVC video streaming with AI inference capabilities to achieve detection and recognition of targets in the video stream. This document uses the face detection application as an example to introduce how to develop a UVC+AI-based face detection application.

The model inference part in this example is the same as the model inference part in the document [Single Model Inference](./single_model_example.md), only the PipeLine data source is replaced with a UVC camera. It should be noted here that the UVC camera does not support multiple channels, so this example is developed based on a single-channel UVC camera, which is the main difference from MIPI camera inference.

## Development Guide

### Involved Modules and Task Flow

- **Involved modules**:

1. **uvc module**: Used to obtain camera frame data from the UVC camera for AI inference. Only supports resolutions of `1920*1080` and `640*480`.
1. **vo (video output) module**: Configures the display device (Display) and the properties of each display layer, including position, resolution, frame rate, data format, etc. Used to display display frames sent from the camera or other modules. Includes video layer and osd layer, which are responsible for displaying video frames and overlaid text information respectively. The video layer only supports yuv format, and the osd layer only supports rgb format.
1. **vdec module**: Responsible for obtaining video stream data from the UVC camera and decoding it from JPEG to YUV420 data frames.
1. **noai_2d module**: Responsible for converting the YUV420 data frames decoded by the vdec module into RGB data frames for AI model inference, and converting the results drawn on the original frame into YUV420SP data frames for display.
1. **kpu module**: Loads `kmodel`, configures `kmodel` input output `tensor` and completes model reasoning.
1. **ai2d module**: Responsible for preprocessing the model input image, supports five defined preprocessing zooms, see the document [usage_ai2d](./usage_ai2d.md) for usage.

- **Scenario flow**:

The video stream data collected by the UVC camera is first decoded into YUV420 data frames through the vdec module, and then converted into RGB888 data frames through the noai_2d module. The RGB888 data frames are sent to the AI model for inference and the recognition results are drawn on the original image, while the RGB888 data frames are converted into YUV420SP data frames for display.

As shown in the figure below, it is a flow chart of the UVC camera processing logic:

![uvc_process](https://www.kendryte.com/api/post/attachment?id=652)

### Code Structure Introduction

Taking the UVC+face detection task as an example, the existing code structure is as follows:

```shell
uvc_face_detection
├── cmake
├── src
│    ├── ai_base.cc         # 模型推理封装实现
│    ├── ai_base.h          # 模型推理头文件
│    ├── ai_utils.cc        # 模型推理工具方法
│    ├── ai_utils.h         # 模型推理工具方法头文件
│    ├── anchors_320.cc     # 320输入人脸检测模型使用的anchor
│    ├── anchors_640.cc     # 640输入人脸检测模型使用的anchor
│    ├── face_detection.cc  # 人脸检测任务场景实现，包括适应该场景模型的前处理、推理、后处理、结果绘制等
│    ├── face_detection.h   # 人脸检测任务场景头文件
│    ├── main.cc            # 主函数实现，基于face_detection.h提供的接口实现具体的AI应用场景
│    ├── scoped_timing.h    # 提供计时工具，帮助开发调试
│    ├── setting.h          # 提供配置参数的宏定义，实现显示设备配置和AI推理图像分辨率的配置
│    ├── uvc_pipeline.cc    # UVC摄像头配置流程实现，包括JPEG帧数据、显示设备、解码器、格式转换noai_2d和dump一帧AI推理图像、插入一帧显示图像等
│    ├── uvc_pipeline.h     # UVC摄像头配置流程头文件
│    └── CMakeLists.txt     # UVC摄像头配置流程的CMakeLists.txt
├── utils                   # 可以直接使用的kmodel和脚本
├── CMakeLists.txt          # CMakeLists.txt，用于构建整个应用（方式一）
├── build_app.sh            # 编译脚本
└── Makefile                # Makefile，用于构建整个应用（方式二）
```

### Code Function Introduction

Taking the UVC+face detection task as an example, the functions of different files in the existing code are as follows:

| File Name | Function |
| --- | --- |
| ai_base.h | Provides the interfaces used in the model inference process |
| ai_bash.cc | Provides the implementation of the model inference methods defined in ai_bash.h |
| ai_utils.h | Provides common utility function interfaces |
| ai_utils.cc | Provides the implementation of the utility functions defined in ai_utils.h |
| scoped_timing.h | Provides timing tools to help development and debugging |
| setting.h | Provides interfaces for configuration parameters, implementing display device parameter configuration and AI inference image resolution configuration |
| uvc_pipeline.h | Provides interfaces for the UVC camera configuration flow, including JPEG frame data, display device, decoder, format conversion noai_2d, dumping one frame of AI inference image, inserting one frame of display image, etc. |
| uvc_pipeline.cc | Provides the implementation of the UVC camera configuration flow interfaces defined in uvc_pipeline.h |
| face_detection.h | Provides preprocessing, inference, postprocessing, result drawing and other interfaces for specific task scenarios (here is face detection) |
| face_detection.cc | Provides the implementation of the task scenario interfaces defined in face_detection.h |
| anchors_320.cc | Anchors data used by the face detection task |
| anchors_640.cc | Anchors data used by the face detection task |
| main.cc | Main function implementation, implementing specific AI application scenarios based on the interfaces provided by face_detection.h |

- `ai_base.h` and `ai_base.cc` implement the encapsulated base class for model inference, implementing the `kmodel` initialization, model input and output initialization, running, and output retrieval interfaces. See the file comments for the code; `scoped_timing.h` provides timing tools; **These files generally do not need to be modified**.

- `ai_utils.h` and `ai_utils.cc` provide general utility functions, mainly data access and common preprocessing methods. **If the provided methods cannot meet your needs, you can modify these two files to add new methods; if they are sufficient, no modification is needed**.

- `setting.h`, `uvc_pipeline.h`, and `uvc_pipeline.cc` implement the configuration and operations of the UVC camera, display device, decoder, noai2d format conversion, dump frames, and insert display frames, as well as AI inference frame acquisition and OSD display overlay methods. Currently, it supports two display modes: `LT9611 HDMI 1920*1080` and `ST7701 LCD 800*480`; **You only need to modify this file if you need to add new screen support; otherwise, it can remain unchanged**.

- `face_detection.h`, `face_detection.cc` and `main.cc` It's a user developing a new AI application.**It's going to need to be done on its own.**, and prepare the corresponding document under `src/rtsmart/examples/ai/uvc_face_detection`. The header of the mission scenario and the main realization document are sufficient.**Pre-entry processing, reasoning (general direct call) of the mission model `ai_base.h` Medium `run`), code for the reprocessing part of the model**; The `main.cc` file needs to modify the logic of the reasoning of the model, including **Initialization of mission-specific scenario-type examples, call for pre-processing, model reasoning, reprocessing and results mapping interfaces**。

### Code Details

#### `setting.h` Configuration Description

The macro definition parameters configured in `setting.h` are mainly used to set the camera output image, screen display, OSD layer, and the resolution of the AI inference image, etc.

| Macro Definition Parameter | Description |
| :-: | :-: |
| `UVC_WIDTH` | UVC camera output width |
| `UVC_HEIGHT` | UVC camera output height |
| `DISPLAY_MODE` | Display mode, 0 is 1920×1080 LT9611, 1 is 800×480 ST7701 |
| `DISPLAY_WIDTH` | Display screen width |
| `DISPLAY_HEIGHT` | Display screen height |
| `AI_FRAME_WIDTH` | AI inference frame width |
| `AI_FRAME_HEIGHT` | AI inference frame height |
| `AI_FRAME_CHANNEL` | AI inference frame number of channels |

The details are as follows:

```cpp
#define UVC_WIDTH 640
#define UVC_HEIGHT 480
```

This is the resolution configured for the UVC camera, which currently supports `1920*1080` and `640*480`, and can be displayed on HDMI and LCD screens.

```cpp
#define DISPLAY_MODE 1    //Display mode, 0 is 1920×1080 lt9611, 1 is 800×480 st7701
#define DISPLAY_WIDTH 640
#define DISPLAY_HEIGHT 480
#define DISPLAY_ROTATE 1  // Rotation, 0 is no rotation, 1 is 90-degree rotation
```

These parameters are mainly used to configure the resolution of the display screen.

```cpp
#define AI_FRAME_WIDTH 640
#define AI_FRAME_HEIGHT 480
#define AI_FRAME_CHANNEL 3
```

This path is the data that is diverted from the UVC camera configuration image to the AI channel for model preprocessing. The width and height must be consistent with the UVC camera output image resolution. The output here is data in `JPEG` format. The data needs to be decoded by the decoder into `YUV420` data, and converted into `RGB888` format data through noai2d. The data layout is `HWC`, which needs to meet the model input.

#### `ai_base.h` Part Description

`ai_base.h` Medium `AIBase` It is the encapsulation category for model reasoning, including initialization of models, input outputshape, initialization of tensor, model reasoning, acquisition of output, etc.

```cpp
/**
 * @brief AI基类，封装nncase相关操作
 * 主要封装了nncase的加载、设置输入、运行、获取输出操作，后续开发demo只需要关注模型的前处理、后处理即可
 */
class AIBase
{
public:
    /**
     * @brief AI基类构造函数，加载kmodel,并初始化kmodel输入、输出
     * @param kmodel_file kmodel文件路径
     * @param debug_mode  0（不调试）、 1（只显示时间）、2（显示所有打印信息）
     * @return None
     */
    AIBase(const char *kmodel_file,const string model_name, const int debug_mode = 1);

    /**
     * @brief AI基类析构函数
     * @return None
     */
    ~AIBase();

    /**
     * @brief 根据索引获取kmodel输入tensor
     * @param idx 输入数据指针
     * @return None
     */
    runtime_tensor get_input_tensor(size_t idx);

    void set_input_tensor(size_t idx,runtime_tensor &input_tensor);

    /**
     * @brief 推理kmodel
     * @return None
     */
    void run();

    /**
     * @brief 获取kmodel输出，结果保存在对应的类属性中
     * @return None
     */
    void get_output();

    runtime_tensor get_output_tensor(int idx);


protected:
    string model_name_;                    // 模型名字
    int debug_mode_;                       // 调试模型，0（不打印），1（打印时间），2（打印所有）
    vector<float *> p_outputs_;            // kmodel输出对应的指针列表
    vector<vector<int>> input_shapes_;     //{{N,C,H,W},{N,C,H,W}...}
    vector<vector<int>> output_shapes_;    //{{N,C,H,W},{N,C,H,W}...}} 或 {{N,C},{N,C}...}}等
private:
    /**
     * @brief 首次初始化kmodel输入，并获取输入shape
     * @return None
     */
    void set_input_init();

    /**
     * @brief 首次初始化kmodel输出，并获取输出shape
     * @return None
     */
    void set_output_init();

    interpreter kmodel_interp_;        // kmodel解释器，从kmodel文件构建，负责模型的加载、输入输出设置和推理
    vector<unsigned char> kmodel_vec_; // 通过读取kmodel文件得到整个kmodel数据，用于传给kmodel解释器加载kmodel
};
```

In the above encapsulation structure, the main things we may use in application development are the input and output `tensor`'s `shape`, which can be obtained from `input_shapes_` and `output_shapes_`. The output `tensor`'s data pointer can be obtained from `p_outputs_`, for example, to get the pointer to the model's first output:

```cpp
float *output0 = p_outputs_[0];
```

#### Task Scenario Header File and Implementation File

`face_detection.h` and `face_detection.cc` are the **core files that users need to implement themselves during secondary development**.

In actual projects, you can name the files according to your own application scenario:

```bash
***.h  
***.cc
```

For example: `person_det.h`, `helmet_detect.cc`, `gesture_recog.h`, etc. In these two files, you need to implement a **Task Class**, which must:

```cpp
class YourTask : public AIBase
```

That is to say —— **Inherit AIBase and complete the specific task logic**.

This class is mainly responsible for 4 things:

| Module | Whether Must Be Written by Yourself | Function |
| --- | --- | --- |
| **Preprocess** | ✅Must Implement | Convert the input image to the format required by the model |
| **Inference** | ✅Directly call the interface in AIBase | Already encapsulated by AIBase |
| **Postprocess** | ✅ Must Implement | Convert model output into understandable results |
| **Draw** | ✅ Must Implement | Draw the results on the image |

Here, assume the header file and implementation of the application scenario class are `myapp.h` and `myapp.cc`, where the structure of `myapp.h` can be written by imitating `face_detection.h`:

```cpp
#ifndef _MYAPP_H
#define _MYAPP_H

#include <iostream>
#include <vector>
#include "ai_utils.h"
#include "ai_base.h"

using std::vector;


/**
 * @brief Custom data structure used during post-processing. For example, detection boxes need to contain xywh coordinates, class indices, and confidence values. Define it as needed.
 */
typedef struct ExampleResults
{
    //Define the data structures needed as appropriate here
} ExampleResults;

/**
 * @brief Application class to be developed, inheriting from AIBase
 * Mainly encapsulates the process for each frame image based on a specific application scenario, from preprocessing and execution to postprocessing and producing results
 */
class MyApp : public AIBase
{
public:
    /**
     * @brief Video stream inference. The MyApp constructor loads the kmodel, initializes the kmodel inputs and outputs and other application parameters such as thresholds, and configures the corresponding preprocessing method
     * @param kmodel_file kmodel file path
     * @param other_params Other parameters, such as various thresholds
     * @param image_size   Input shape for one frame of camera AI channel images
     * @param debug_mode  0 (no debugging), 1 (display time only), 2 (display all printed information)
     * @return None
     */
    MyApp(char *kmodel_file, other_params, FrameCHWSize image_size, int debug_mode);

    /**
     * @brief MyApp destructor
     * @return None
     */
    ~MyApp();

    /**
     * @brief Preprocessing
     * @param input_tensor Input tensor
     * @return None
     */
    void pre_process(runtime_tensor &input_tensor);

    /**
     * @brief kmodel inference
     * @return None
     */
    void inference();

    /**
     * @brief Post-process the kmodel inference results, using the passed-in image_size to restore coordinates and other information to the original image resolution, and store the results in results
     * @param image_size  Shape of the input image
     * @param results Storage container for post-processing results
     * @return None
     */
    void post_process(FrameCHWSize image_size,vector<ExampleReults> &results);

     /**
     * @brief Draw the results
     * @param draw_frame  Transparent image on which to draw the results (video OSD) or original image (single-image inference); type is cv::Mat
     * @param results     Post-processing results
     * @return None
     */
    void draw_result(cv::Mat& draw_frame,vector<ExampleReults>& results);


    std::unique_ptr<ai2d_builder> ai2d_builder_; // ai2d builder
    runtime_tensor ai2d_out_tensor_;             // ai2d output tensor
    FrameCHWSize image_size_;                    // Shape of the input image
    FrameCHWSize input_size_;                    // Shape of the model input

    //Other member variables used in the current task scenario can be defined here, such as classification diagrams
    // ***
};

#endif
```

The interfaces defined above need to be implemented in `myapp.cc`, which will not be repeated here. You can refer to the code in `src/rtsmart/examples/ai/face_detection/src/face_detection.cc` and write accordingly.

##### Modification of `main.cc` File

- **Process Overview**

`main.cc` contains the logic of the entire task, including the steps of obtaining a frame of data from the UVC camera, creating a tensor, calling the application class's preprocessing, inference, postprocessing, and drawing results to implement the complete processing of one frame of data. The code for video inference in `main.cc` is as follows. You need to imitate this part of the code according to your own scenario. Pseudocode is given here, and the specific introduction is in the comments:

```cpp
FrameCHWSize image_size={AI_FRAME_CHANNEL,AI_FRAME_HEIGHT, AI_FRAME_WIDTH};
// 创建一个空的runtime_tensor对象，用于存储输入数据
dims_t in_shape { 1, AI_FRAME_CHANNEL, AI_FRAME_HEIGHT, AI_FRAME_WIDTH };
runtime_tensor input_tensor = host_runtime_tensor::create(typecode_t::dt_uint8,in_shape, hrt::pool_shared).expect("cannot create input tensor");
auto input_buf = input_tensor.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_write).unwrap().buffer();

// 创建一个UVC_PipeLine对象，用于处理视频流
UVC_PipeLine pl(debug_mode);
// 初始化PipeLine对象
pl.Create();
// 创建一个DumpRes对象，用于存储帧数据
DumpRes dump_res;
// 初始化任务场景类实例，并初始化后处理结果存储容器
MyApp my_app(argv[1], atof(argv[2]),atof(argv[3]), image_size, atoi(argv[5]));
vector<ExampleResults> results;

std::vector<uint8_t> chw_vec;
std::vector<cv::Mat> rgbChannels(3);
cv::Mat ori_img;
int ret=0;
// 进如while循环，不断地dump图片
while (!isp_stop)
{
    // 创建一个ScopedTiming对象，用于计算总时间
    ScopedTiming st("total time", 1);
    // 从PipeLine中获取一帧数据，并创建tensor
    ret=pl.GetFrame(dump_res);
    if(ret){
        printf("GetFrame fail\n");
        continue;
    }
    {
        ScopedTiming st("create tensor", debug_mode);
        // 获取当前帧的图像帧虚拟地址。并在此基础上创建cv::Mat对象ori_img
        void* vaddr=reinterpret_cast<void*>(dump_res.virt_addr);
        ori_img = cv::Mat(image_size.height, image_size.width, CV_8UC3, vaddr);
        // 将ori_img从hwc格式转换为chw格式，存储在chw_vec中
        chw_vec.clear();
        rgbChannels.clear();
        cv::split(ori_img, rgbChannels);
        for (auto i = 0; i < 3; i++)
        {
            std::vector<uint8_t> data = std::vector<uint8_t>(rgbChannels[i].reshape(1, 1));
            chw_vec.insert(chw_vec.end(), data.begin(), data.end());
        }
        memcpy(reinterpret_cast<char *>(input_buf.data()), chw_vec.data(), chw_vec.size());
        hrt::sync(input_tensor, sync_op_t::sync_write_back, true).expect("write back input failed");
    }
    // usleep(30000);
    results.clear();
    //前处理，推理，后处理
    my_app.pre_process(input_tensor);
    my_app.inference();
    my_app.post_process(image_size,results);
    //这里和MIPI摄像头不同的是直接在原图上绘制，而不是在透明图像上绘制
    my_app.draw_result(ori_img,results);
    // 释放帧数据
    pl.ReleaseFrame(dump_res);
}
pl.Destroy();
```

The video stream inference process is run by opening a separate thread. If the user inputs `q`, the variable `isp_stop` is set to `True` to implement the exit function.

#### Build File `CMakeLists.txt` and Compilation Script `build_app.sh`

For `src/CMakeLists.txt` in the source code directory, you need to modify it to add subdirectories to be compiled. Here the source code is split into two `CMakeLists.txt` files, but they can also be combined into one. Users unfamiliar with this part can ignore it:

```cmake
add_subdirectory(src)
```

For `uvc_face_detection/src/CMakeLists.txt` in the face detection task subdirectory, you need to modify the files to be compiled and the name of the generated executable elf:

```cmake
set(src main.cc face_detection.cc anchors_320.cc anchors_640.cc ai_base.cc ai_utils.cc uvc_pipeline.cc)
set(bin uvc_face_detection.elf)
```

The compilation script file `uvc_face_detection/build_app.h` defines the environment variables used for compilation, and you also need to modify the elf file copy path:

```shell
# Copy the generated elf, kmodel, and other files to the k230_bin directory
collect_outputs() {
    local elf_file="${BUILD_DIR}/bin/uvc_face_detection.elf"

    if [ -f "${elf_file}" ]; then
        echo "[INFO] Collecting ELF and utility files to ${K230_BIN_DIR}..."
        cp -u "${elf_file}" "${K230_BIN_DIR}/"
        cp -u utils/* "${K230_BIN_DIR}/" 2>/dev/null || true
    else
        echo "[WARN] ELF file not found: ${elf_file}"
    fi
}
```

### Compile Code

#### Switch Development Board and Compile Application

Return to the `RTOS` root directory and check the supported development boards:

```shell
make list-def
```

Switch the development board in use and compile, switch to the development board you are using:

```shell
make ***_defconfig

make -j
```

After execution, the compiled image will be generated in the `output` directory. We hope users can place application code under the `src/rtsmart/examples/ai` directory, you can refer to the `uvc_face_detection` implementation in that directory.

- **Compilation Method One**

After the code modifications described in the above sections are completed, go to the same level directory as `build_app.sh` and execute:

```bash
build_app.sh
```

After the script execution is completed, the compilation intermediate products are located in the `build` directory, and the deployment summary file is located in the `k230_bin` directory.

- **Compilation Method Two**

Yes. `RTOS SDK` Execute under Root Directory `make menuconfig`, Select `RT-Smart UserSpace Examples Configuration` -> `Enable build ai examples` -> `Enable Build UVC+AI Programs`, save and exit. The following figures are provided:

![rtos_uvc_facedet_menuconfig](https://www.kendryte.com/api/post/attachment?id=842)

Because it's attached.`Makefile file`, Direct execution

```bash
make -j
```

This way the deployment summary file will be directly compiled into the `/sdcard/app/examples/ai/uvc_face_detection` directory in the firmware during the compilation process. You can also **directly go to the corresponding directory** and execute:

```bash
make -j
```

This command can also achieve compilation, and the compilation product will be generated in the `k230_bin` directory. The compilation process implements incremental compilation.

### Development Board Deployment

Flash the firmware and power on. For firmware flashing, refer to the document: [how_to_flash](../../userguide/how_to_flash.md).

A virtual disk `CanMV` can be seen in the drive letter. Copy the compiled elf file, kmodel file, and other used files (such as test images) under `k230_bin` to the `CanMV/sdcard` directory.

Then use a serial port tool to connect to the development board, and execute `uvc_face_detect_isp.sh` in the command line. Note that the parameters must match the position and type in the code.

The deployment effect is shown in the figure below:

![uvc_deploy_res](https://www.kendryte.com/api/post/attachment?id=843)
