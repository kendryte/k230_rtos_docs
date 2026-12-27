# Single-Model Application Development Guide

## Overview

`aidemo` provides a wide variety of AI applications, so how do we develop a single-model inference AI application and run it on the k230? This document will take face detection as an example for a detailed introduction.

## Development Guide

### Converting kmodel

First, there's one. `kmodel` We'll use it for human face tests. `src/rtsmart/examples/ai/face_detection` Medium `utils` Under Directory `face_detection_320.kmodel` or `face_detection_640.kmodel`.

If you want to train the model yourself, you can refer to open-source materials to train a `pt/pth` model, then convert it to an `onnx/tflite` model/, and then convert it to a `kmodel`.

For the `kmodel` conversion part, please refer to the document: [nncase_compile.md](../../api_reference/nncase/nncase_compile.md).

nncase github official link: [nncase github](https://github.com/kendryte/nncase).
nncase gitee official link: [nncase gitee](https://gitee.com/kendryte/nncase).

### Developing Deployment Code

#### Module and Workflow Overview

After obtaining the `kmodel`, you can proceed with developing the on-board runtime code. First, we need to clarify the **involved modules** and the **scenario workflow**.

- **Involved Modules**:

1. **vicap (video input capture) module**: Configures the camera (Sensor) device properties and each channel's properties, including resolution, frame rate, data format, etc. It implements binding the camera data to the screen for display, and obtains camera frame data for AI inference.
1. **vo (video output) module**: Configures the display device (Display) and each display layer's properties, including position, resolution, frame rate, data format, etc. It implements real-time display of camera or other modules' display frames. It includes the video layer and osd layer, which are responsible for displaying video frames and overlaid text information, respectively. The video layer only supports yuv format, and the osd layer only supports rgb format.
1. **kpu module**: Loads `kmodel`, configures `kmodel` input output `tensor` and completes model reasoning.
1. **ai2d module**: Responsible for preprocessing the model input image, supporting five defined preprocessing scaling methods. For usage, see the document [usage_ai2d](./usage_ai2d.md).

- **Scenario Workflow**:

The basic development structure of an AI single-model application adopts a **single-camera dual-channel processing** approach. Its core idea is to divide the image captured by the camera into two paths for processing:

- **One path of image** is directly bound to the screen for display, ensuring that the picture can be presented **in real-time and with low latency**;
- **The other path of image** is used for **AI model inference**, i.e., the image is converted to a tensor, fed into the model for processing, and detection or recognition results are obtained.

After inference is complete, the program draws these results onto a **transparent layer (OSD)**, which is then **overlaid on top of** the real-time display image. Finally, what the user sees on the screen is **the rendered image that combines the original image with the AI recognition results**.

The reason we adopt this "dual-channel processing + layer overlay" approach is to solve the performance bottleneck issue.
If the traditional flow is followed:

```shell
Capture frame -> Create tensor -> Preprocess -> Run inference -> Postprocess -> Draw results -> Display
```

If **the model inference itself is time-consuming**, the entire flow will cause image lag, especially when using complex models or handling complex tasks, and the experience will be significantly degraded.

Therefore, we separate display from AI inference: **display takes priority in real-time, and inference results are drawn asynchronously and overlaid**, thereby ensuring smooth video while also presenting AI analysis results in real-time.

As shown in the figure below, it is the flow chart of the single-camera dual-channel processing logic:

![2_chn_process](https://www.kendryte.com/api/post/attachment?id=614)

#### Code Structure Introduction

Taking face detection single-model inference as an example, the following is the existing code structure:

```shell
face_detection
├── cmake
├── src
│    ├── ai_base.cc         # Model inference wrapper
│    ├── ai_base.h          # Model inference interface
│    ├── ai_utils.cc        # Inference utilities
│    ├── ai_utils.h         # Inference utility declarations
│    ├── anchors_320.cc     # Anchors for the 320-pixel face detection model
│    ├── anchors_640.cc     # Anchors for the 640-pixel face detection model
│    ├── face_detection.cc  # Face detection preprocessing, inference, postprocessing and drawing
│    ├── face_detection.h   # Face detection interface
│    ├── main.cc            # Application entry point using face_detection.h
│    ├── scoped_timing.h    # Timing utilities for debugging
│    ├── setting.h          # Display settings and inference image dimensions
│    ├── video_pipeline.cc  # Single-camera pipeline: capture, display and OSD composition
│    ├── video_pipeline.h   # Single-camera pipeline interface
│    └── CMakeLists.txt     # CMake configuration for the single-camera pipeline
├── utils                   # Ready-to-use kmodel and scripts
├── CMakeLists.txt          # Top-level CMake build (method 1)
├── build_app.sh            # Build script
└── Makefile                # Top-level Makefile (method 2)
```

#### Code Function Introduction

Taking face detection single-model inference as an example, the following introduces the role of different files in the existing code:

| File Name | Role |
| --- | --- |
| ai_base.h | Provides interfaces used during model inference |
| ai_bash.cc | Provides the interface implementation of the model inference methods defined in ai_bash.h |
| ai_utils.h | Provides common utility function interfaces |
| ai_utils.cc | Provides the implementation of the utility functions defined in ai_utils.h |
| scoped_timing.h | Provides timing utilities to help with development and debugging |
| setting.h | Provides interfaces for configuration parameters, implementing display device parameter configuration and AI inference image resolution configuration |
| video_pipeline.h | Provides the interface of the single-camera dual-channel development process, including initialization of camera, display device, OSD layer overlay, dumping one frame of AI inference image, etc. |
| video_pipeline.cc | Provides the implementation of the video processing interfaces defined in video_pipeline.h |
| face_detection.h | Provides the interfaces for preprocessing, inference, postprocessing, and result drawing of specific task scenarios (here, face detection) |
| face_detection.cc | Provides the implementation of the task scenario interfaces defined in face_detection.h |
| anchors_320.cc | Anchor data used for the face detection task |
| anchors_640.cc | Anchor data used for the face detection task |
| main.cc | Main function implementation, implementing specific AI application scenarios based on the interface provided by face_detection.h |

How should the above files be used and written when developing an AI application?

- `ai_base.h` and `ai_base.cc` implement the base class for model inference encapsulation, implementing the interfaces for `kmodel` initialization, model input/output initialization, running, and obtaining output. See the file comments for the code; `scoped_timing.h` provides timing utilities; **these files generally do not need to be modified**.

- `ai_utils.h` and `ai_utils.cc` provide general utility functions, mainly for data access and shared preprocessing methods. **If the provided methods cannot meet your needs, you can modify these two files to add new methods; if they are sufficient, no modification is needed**.

- `setting.h`, `video_pipeline.h`, and `video_pipeline.cc` implement the initialization configuration of the camera, display device, and OSD, as well as AI inference frame acquisition and OSD display overlay methods. They currently support `LT9611 HDMI 1920*1080` and `ST7701 LCD 800*480` two display modes; **if you need to add new screen support, you need to adjust this file; otherwise, you can leave it unchanged**.

- `face_detection.h`, `face_detection.cc` and `main.cc` It's a user developing a new AI application.**It's going to need to be done on its own.**, and prepare the corresponding document under `src/rtsmart/examples/ai/face_detection`. The header of the mission scenario and the main realization document are sufficient.**Pre-entry processing, reasoning (general direct call) of the mission model `ai_base.h` Medium `run`), code for the reprocessing part of the model**; The `main.cc` file needs to modify the logic of the reasoning of the model, including **Initialization of mission-specific scenario-type examples, call for pre-processing, model reasoning, reprocessing and results mapping interfaces**。

#### Code Detailed Explanation

##### `setting.h` Configuration Description

The macro definition parameters configured in `setting.h` are mainly used to set the camera output image, screen display, OSD layer, AI inference image resolution, etc.

| Macro Definition Parameter | Description |
| :-: | :-: |
| `ISP_WIDTH` | ISP output width |
| `ISP_HEIGHT` | ISP output height |
| `DISPLAY_MODE` | Display mode, 0 for 1920×1080 LT9611, 1 for 800×480 ST7701 |
| `DISPLAY_WIDTH` | Display screen width |
| `DISPLAY_HEIGHT` | Display screen height |
| `AI_FRAME_WIDTH` | AI inference frame width |
| `AI_FRAME_HEIGHT` | AI inference frame height |
| `AI_FRAME_CHANNEL` | AI inference frame channel count |
| `USE_OSD` | Whether to use OSD, 0 for not used, 1 for used |
| `OSD_WIDTH` | OSD layer width, used to display AI inference results |
| `OSD_HEIGHT` | OSD layer height, used to display AI inference results |
| `OSD_CHANNEL` | OSD layer channel count |

Detailed introduction as follows:

```cpp
#define ISP_WIDTH 1920
#define ISP_HEIGHT 1080
```

This is the resolution of the camera configuration. Based on this, the image is split into display and AI two channels (single-camera dual-channel). The image format and resolution for different paths can be adjusted during the split process.

```cpp
#define DISPLAY_MODE 1    //Display mode, 0 for 1920×1080 LT9611, 1 for 800×480 ST7701
#define DISPLAY_WIDTH 800
#define DISPLAY_HEIGHT 480
#define DISPLAY_ROTATE 1  // Rotation, 0 for no rotation, 1 for 90-degree rotation
```

This path splits the camera configuration image to the display channel data, which is configured differently depending on the screen resolution and orientation. Generally, `hdmi 1080P` can keep the current configuration unchanged, i.e., `lt9611`. The `st7701` screen is also supported, with a resolution of `800*480`.

`st7701` is essentially a `480*800` vertical screen, and a 90-degree rotation needs to be implemented for display. The rotation function has now been encapsulated in the underlying vo module, and users can ignore this feature and use it directly as a horizontal screen.

```cpp
#define AI_FRAME_WIDTH 640
#define AI_FRAME_HEIGHT 360
#define AI_FRAME_CHANNEL 3
```

This path splits the camera configuration image to the AI channel for model preprocessing data. You can set it according to AI requirements. Here, the output is `3*360*640` `PIXEL_FORMAT_RGB_888_PLANAR` format data. The data layout is `CHW`, which needs to meet the model's input.

> **Note:**
>
> Here you need to distinguish between the resolution of the AI channel and the resolution of the model input:
> **Resolution of the AI channel**: the resolution of the image data from the camera, **before** the AI model **preprocessing**;
> **Resolution of the model input**: the width and height of the data directly fed to the model **after model preprocessing**;
> The data of the AI channel can be accurately converted to the model input data only after preprocessing. For example, if the AI channel output from the camera has a resolution of 640×360 and the model requires an input of 320×320, the preprocessing process is required to meet the requirements.

```cpp
#define USE_OSD 1
#define OSD_WIDTH 800
#define OSD_HEIGHT 480
#define OSD_CHANNEL 4
```

This is the OSD drawing result channel configuration information, and its resolution needs to be consistent with the screen display resolution. There is no original image on the OSD frame, only the drawing result of the detection box. Overlaying this path with the screen display path produces the display effect. The created OSD frame data is a transparent image in `BGRA8888` format. After obtaining the AI results, detection boxes, key points, and other information are drawn on this frame, which is then inserted into the display channel to achieve the effect of two paths overlaid for display.

##### `ai_base.h` Partial Description

`ai_base.h` Medium `AIBase` It is the encapsulation category for model reasoning, including initialization of models, input outputshape, initialization of tensor, model reasoning, acquisition of output, etc.

```cpp
/**
 * @brief Base class for nncase inference
 * Handles loading, input setup, inference and output retrieval. Demos provide preprocessing and postprocessing.
 */
class AIBase
{
public:
    /**
     * @brief Load the kmodel and initialize inputs and outputs
     * @param kmodel_file Path to the kmodel file
     * @param debug_mode  0: off, 1: timing only, 2: verbose
     * @return None
     */
    AIBase(const char *kmodel_file,const string model_name, const int debug_mode = 1);

    /**
     * @brief Destroy the AI base object
     * @return None
     */
    ~AIBase();

    /**
     * @brief Get the kmodel input tensor by index
     * @param idx Input tensor index
     * @return None
     */
    runtime_tensor get_input_tensor(size_t idx);

    void set_input_tensor(size_t idx,runtime_tensor &input_tensor);

    /**
     * @brief Run kmodel inference
     * @return None
     */
    void run();

    /**
     * @brief Save kmodel outputs in the corresponding class members
     * @return None
     */
    void get_output();

    runtime_tensor get_output_tensor(int idx);


protected:
    string model_name_;                    // Model name
    int debug_mode_;                       // Debug level: 0 off, 1 timing, 2 verbose
    vector<float *> p_outputs_;            // Pointers to kmodel outputs
    vector<vector<int>> input_shapes_;     //{{N,C,H,W},{N,C,H,W}...}
    vector<vector<int>> output_shapes_;    //Shapes such as {{N,C,H,W},{N,C,H,W}} or {{N,C},{N,C}}
private:
    /**
     * @brief Initialize input tensors and read their shapes
     * @return None
     */
    void set_input_init();

    /**
     * @brief Initialize output tensors and read their shapes
     * @return None
     */
    void set_output_init();

    interpreter kmodel_interp_;        // Interpreter for loading the model, binding tensors and running inference
    vector<unsigned char> kmodel_vec_; // Model file contents passed to the interpreter
};
```

In the above encapsulation structure, the main things we may use in application development are the input and output `tensor`'s `shape`, which can be obtained from `input_shapes_` and `output_shapes_`. The output `tensor`'s data pointer can be obtained from `p_outputs_`, for example, to get the pointer to the model's first output:

```cpp
float *output0 = p_outputs_[0];
```

##### Task Scenario Header File and Implementation File

`face_detection.h` and `face_detection.cc` are the **core files that users need to implement themselves during secondary development**.

In actual projects, you can name the files according to your own application scenarios:

```bash
***.h  
***.cc
```

For example: `person_det.h`, `helmet_detect.cc`, `gesture_recog.h`, etc. In these two files, you need to implement a **task class**, which must:

```cpp
class YourTask : public AIBase
```

That is to say — **inherit AIBase and complete the specific task logic**.

This class is mainly responsible for 4 things:

| Module | Must write by yourself | Role |
| --- | --- | --- |
| **Preprocess** | ✅Must implement | Convert input image to format required by the model |
| **Inference** | ✅Directly call the interface in AIBase | Already encapsulated by AIBase |
| **Postprocess** | ✅ Must implement | Convert model output to interpretable results |
| **Draw** | ✅ Must implement | Draw results onto the image |

Here we assume the application scenario class header file and implementation are `myapp.h` and `myapp.cc`, where the structure of `myapp.h` can be written by referring to `face_detection.h`:

```cpp
#ifndef _MYAPP_H
#define _MYAPP_H

#include <iostream>
#include <vector>
#include "ai_utils.h"
#include "ai_base.h"

using std::vector;


/**
 * @brief Custom data structure used during post-processing. For example, a detection box needs to contain coordinates xywh, classification index, and confidence. Define it as needed.
 */
typedef struct ExampleResults
{
    //Define the data structures to be used as needed here
} ExampleResults;

/**
 * @brief Application class to be developed, inheriting AIBase
 * Mainly encapsulates the process of processing each frame image based on the specific application scenario, from preprocessing and execution to post-processing to produce results
 */
class MyApp : public AIBase
{
public:
    /**
     * @brief Video stream inference, MyApp constructor, loads kmodel, initializes kmodel input and output as well as other parameters used by the application such as thresholds, and configures the corresponding preprocessing method
     * @param kmodel_file kmodel file path
     * @param other_params Other parameters, such as various thresholds
     * @param image_size   Input shape for one frame of camera AI channel image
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
     * @brief Post-processing of kmodel inference results, using the passed-in image_size to restore coordinates and other information to the original image resolution, and storing the results in results
     * @param image_size  Shape of the input image
     * @param results Storage container for post-processing results
     * @return None
     */
    void post_process(FrameCHWSize image_size,vector<ExampleReults> &results);

     /**
     * @brief Draw results
     * @param draw_frame  Transparent image for drawing results (video OSD) or original image (single-image inference), of type cv::Mat
     * @param results     Post-processing results
     * @return None
     */
    void draw_result(cv::Mat& draw_frame,vector<ExampleReults>& results);


    std::unique_ptr<ai2d_builder> ai2d_builder_; // ai2d builder
    runtime_tensor ai2d_out_tensor_;             // ai2d output tensor
    FrameCHWSize image_size_;                    // Shape of the input image
    FrameCHWSize input_size_;                    // Shape of the model input

    //Other member variables used by the current task scenario can be defined here, such as classification drawings
    // ***
};

#endif
```

The interfaces defined above need to be specifically implemented in `myapp.cc`, which will not be repeated here. You can refer to the code in `src/rtsmart/examples/ai/face_detection/src/face_detection.cc` for imitation.

##### Modifying the `main.cc` File

- **Workflow Overview**

`main.cc` contains the logic of the entire task, including the steps of acquiring one frame of data from the camera/reading an image, creating tensors, calling the application class's preprocessing, inference, postprocessing, and drawing results to implement the complete process of handling one frame of data. The flow chart of this process is shown below:

![model_inference_rtos](https://www.kendryte.com/api/post/attachment?id=642)

- **Video Inference Code**

The video inference code in `main.cc` is shown below. You need to imitate this part of the code according to your own scenario. Pseudocode is given here. See the comments for specific introductions:

```cpp
FrameCHWSize image_size={AI_FRAME_CHANNEL,AI_FRAME_HEIGHT, AI_FRAME_WIDTH};
// Create an empty Mat for drawing.
cv::Mat draw_frame(OSD_HEIGHT, OSD_WIDTH, CV_8UC4, cv::Scalar(0, 0, 0, 0));
// Create an empty input tensor.
runtime_tensor input_tensor;
dims_t in_shape { 1, AI_FRAME_CHANNEL, AI_FRAME_HEIGHT, AI_FRAME_WIDTH };
// Create the video pipeline.
PipeLine pl(debug_mode);
// Initialize the pipeline.
pl.Create();
// Create a DumpRes object to hold frame data.
DumpRes dump_res;
// Initialize the model and output container.
MyApp my_app(argv[1], atof(argv[2]),atof(argv[3]), image_size, atoi(argv[5]));
vector<ExampleResults> results;

// Capture frames in a loop.
while (!isp_stop)
{
    // Measure total processing time.
    ScopedTiming st("total time", 1);
    // Get a frame from the pipeline and create its tensor.
    pl.GetFrame(dump_res);
    input_tensor = host_runtime_tensor::create(typecode_t::dt_uint8, in_shape, { (gsl::byte *)dump_res.virt_addr, compute_size(in_shape) },false, hrt::pool_shared, dump_res.phy_addr).expect("cannot create input tensor");
    hrt::sync(input_tensor, sync_op_t::sync_write_back, true).expect("sync write_back failed");
    //Preprocess, run inference and postprocess.
    my_app.pre_process(input_tensor);
    my_app.inference();
    my_app.post_process(image_size,results);
    // Clear the previous overlay.
    draw_frame.setTo(cv::Scalar(0, 0, 0, 0));
    my_app.draw_result(draw_frame,results);
    // Submit the annotated frame to the display pipeline.
    pl.InsertFrame(draw_frame.data);
    // Release the current frame.
    pl.ReleaseFrame();
}
pl.Destroy();
```

By running the video stream inference process in a separate thread, if the user inputs `q`, the variable `isp_stop` is set to `True` to implement the exit function.

- **Image Inference Code**

There is image inference code in `main.cc`, modified as follows:

```cpp

int debug_mode = atoi(argv[5]);
// Read the image.
cv::Mat ori_img = cv::imread(argv[4]);
//Set image_size from the image dimensions.
FrameCHWSize image_size={ori_img.channels(),ori_img.rows,ori_img.cols};
// Convert the HWC image to CHW data in a vector.
std::vector<uint8_t> chw_vec;
std::vector<cv::Mat> bgrChannels(3);
cv::split(ori_img, bgrChannels);
for (auto i = 2; i > -1; i--)
{
    std::vector<uint8_t> data = std::vector<uint8_t>(bgrChannels[i].reshape(1, 1));
    chw_vec.insert(chw_vec.end(), data.begin(), data.end());
}
// Create the input tensor.
dims_t in_shape { 1, 3, ori_img.rows, ori_img.cols };
runtime_tensor input_tensor = host_runtime_tensor::create(typecode_t::dt_uint8, in_shape, hrt::pool_shared).expect("cannot create input tensor");
auto input_buf = input_tensor.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_write).unwrap().buffer();
memcpy(reinterpret_cast<char *>(input_buf.data()), chw_vec.data(), chw_vec.size());
hrt::sync(input_tensor, sync_op_t::sync_write_back, true).expect("write back input failed");

// Initialize the model and output container.
MyApp my_app(argv[1], atof(argv[2]),atof(argv[3]), image_size, atoi(argv[5]));
vector<ExampleResults> results;
//Preprocess, run inference and postprocess.
my_app.pre_process(input_tensor);
my_app.inference();
my_app.post_process(image_size,results);
// Draw directly on the source image.
my_app.draw_result(ori_img,results);
cv::imwrite("result.jpg", ori_img);
```

When modifying the inference logic, pay attention to also modifying the input parameter description and input parameter count check:

```cpp
void print_usage(const char *name)
{
    cout << "Usage: " << name << "<kmodel_det> <obj_thres> <nms_thres> <input_mode> <debug_mode>" << endl
         << "Options:" << endl
         << "  kmodel_det      Path to the face detection kmodel\n"
         << "  other_params    Other parameters, such as thresholds\n"
         << "  input_mode      Image path or None for camera input\n"
         << "  debug_mode      0: off, 1: basic, 2: verbose\n"
         << "\n"
         << endl;
}
```

```cpp
// Check the argument count.
std::cout << "case " << argv[0] << " built at " << __DATE__ << " " << __TIME__ << std::endl;
if (argc != 5)
{
    print_usage(argv[0]);
    return -1;
}
```

##### Build File `CMakeLists.txt` and Build Script `build_app.sh`

For example, for `src/CMakeLists.txt` in the face detection task source directory, you need to modify and add the subdirectory to be compiled. Here the source code is split into two CMakeLists.txt, but they can also be combined into one. Users unfamiliar with this part can ignore it:

```cmake
add_subdirectory(src)
```

For `face_detection/src/CMakeLists.txt` in the face detection task subdirectory, you need to modify the files to be compiled and the generated executable file elf name:

```cmake
set(src main.cc face_detection.cc anchors_320.cc anchors_640.cc ai_base.cc ai_utils.cc video_pipeline.cc)
set(bin face_detection.elf)
```

The build script file `face_detection/build_app.h` defines the environment variables used for compilation. At the same time, you need to modify the elf file copy path:

```shell
# Copy the generated elf and kmodel files to the k230_bin directory
collect_outputs() {
    local elf_file="${BUILD_DIR}/bin/face_detection.elf"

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

Return to the `RTOS` root directory and view the supported development boards:

```shell
make list-def
```

Switch the development board to use and compile, switch to the development board you are using:

```shell
make ***_defconfig

make -j
```

After the execution is completed, the compiled image will be generated in the `output` directory. We hope that users can place the application code in the `src/rtsmart/examples/ai` directory, and you can refer to the `face_detection` implementation in that directory.

- **Compilation Method One**

After the code modifications described in the above sections are completed, enter the same-level directory as `build_app.sh` and execute:

```bash
build_app.sh
```

After the script execution is completed, the compilation intermediate products are located in the `build` directory, and the deployment summary file is located in the `k230_bin` directory.

- **Compilation Method Two**

Yes. `RTOS SDK` Execute under Root Directory `make menuconfig`, Select `RT-Smart UserSpace Examples Configuration` -> `Enable build ai examples` -> `Enable Build Face Detection Programs`, save and exit. The following figures are provided:

![rtos_facedet_menuconfig](https://www.kendryte.com/api/post/attachment?id=836)

Because it's attached.`Makefile file`, Direct execution

```bash
make -j
```

In this way, the deployment summary file will be directly compiled into the `/sdcard/app/examples/ai/face_detection` directory of the firmware during the compilation process. You can also **directly enter the corresponding directory** and execute:

```bash
make -j
```

This command can also achieve compilation, and the compiled products will be generated in the `k230_bin` directory. The compilation process implements incremental compilation.

### Development Board Deployment

Flash the firmware and power it on. For firmware flashing, refer to the documentation: [how_to_flash](../../userguide/how_to_flash.md).

You can see a virtual disk `CanMV` at the drive letter. Copy the compiled elf file under `k230_bin`, the kmodel file, and other used files (such as test images) to the `CanMV/sdcard` directory.

Then use a serial port tool to connect to the development board, and execute the `face_detect_isp.sh` or `face_detect_image.sh` script in the command line. Note that the parameters must match the position and type in the code.

### Debugging Guide

#### Check whether the model input/output shape is reasonable

By printing output `ai_base.h` Medium `AIBase` Group Members Variables `input_shapes_` and `output_shapes_` See if the dimensions of the input output are correct.

#### View data by dumping raw data

`ai_utils.h` provides three interfaces: `dump_binary_file`, `dump_binary_file`, and `dump_color_image`, which are used to dump binary files, grayscale images, and color images. View the dumped images to check whether the data meets the requirements. For example, `BGR` and `RGB` data are different.

#### Locate the specific location of runtime bugs by printing

Add `std::cout` statements or logging mechanisms in the code, recompile and run on the board repeatedly, and check the error location.

#### Add timing statistics tools to check anomalies

For demos where the overall runtime is obviously abnormal, you can add statements to print time and check whether the module runtime is abnormal. The source code provides the `scoped_timing.h` tool for time statistics. The example code is as follows:

```cpp
{
    ScopedTiming st("test", 1);
    /*
    * Add test code here.
    */
}
```

#### For memory issues, you can use the cat command to check the usage

There is a file for viewing memory usage information under `/proc` on the development board RTOS. The supported modules for viewing are shown in the figure below:

![cat_info](https://www.kendryte.com/api/post/attachment?id=512)

For example, you can check the memory of the multimedia part through the following command at the development board serial port:

```shell
cat /proc/media-mem
```

The returned result is shown in the figure below:

![cat_info](https://www.kendryte.com/api/post/attachment?id=513)

Other modules can also be checked using the `cat` command, for example:

```shell
cat /proc/umap/vicap

cat /proc/umap/vb

cat /proc/umap/vo
```

For system memory usage, you can use the `free -h`, `list_page`, or `list_heap` commands to check it:

```shell
free -h
list_page
```

`list_page` displays the `total`, `used`, `free`, and `peak` page counts of the 4 KiB buddy page pool in decimal, the number of free blocks, the largest contiguous free block, and the distribution by order (`Order`) (using `list_page -a` additionally prints the addresses of the first 64 free blocks); `free -h` can simultaneously compare the usage, peak usage, and largest free block of the heap and page pool. For more information on heap fragmentation and leak analysis, see the [Memory Layout and Configuration Guide](../../advanced_development_guide/memory.md).

#### Model performance does not meet requirements

If the model performance does not meet your requirements, you can optimize it from the following four aspects:

- Adjust the model parameters, such as confidence threshold, NMS threshold, etc.;
- Adjust the input resolution of the model, and confirm the reasonableness of the pre-processing, for example, adjust the resolution from `320*320` to `640*640`;
- Adjust the quantization method of model conversion, refer to the documentation: [Quantization Parameters](./nncase.md#ptqtensoroptions) for `calibrate_method`, `quant_type`, and `w_quant_type`. For example, change `w_quant_type` to `int6`;
- Replace with a more reasonable model. If the current model does not meet the requirements, you can try other models for the current task;
