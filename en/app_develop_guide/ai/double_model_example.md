# Dual-Model Application Development Guide

## Overview

In the document [Single-Model Application Development Guide](./single_model_example.md), we introduced how to develop an AI application with single-model inference and run it on the k230. For multi-model inference scenarios, you can also refer to the single-model development guide for development. Here, face recognition is used as an example to introduce the development of a dual-model inference application. The difference from a single-model application is that it requires multi-model loading and configuration.

## Development Guide

### Converting to kmodel

First, you need to have a `kmodel`. For face recognition, you can use the `face_detection_320.kmodel` and `face_recognition.kmodel` files in the `utils` directory under the prepared `src/rtsmart/examples/ai/face_recognition` directory.

If you want to train the model yourself, you can refer to open-source materials to train a `pt/pth` model, convert the model into an `onnx/tflite` model/, and then convert the model into a `kmodel`.

For the `kmodel` conversion, please refer to the document: [nncase_compile.md](../../api_reference/nncase/nncase_compile.md).

Official nncase GitHub link: [nncase github](https://github.com/kendryte/nncase).
Official nncase Gitee link: [nncase gitee](https://gitee.com/kendryte/nncase).

### Developing and Deploying Code

#### Module and Process Overview

After obtaining the `kmodel`, you can begin developing the code for running it on the board. First, you need to clarify the **modules involved** and the **scenario process**.

- **Modules involved**:

1. **vicap (video input capture) module**: Configures camera (Sensor) device attributes and attributes for each channel, including resolution, frame rate, data format, etc. Implements binding camera data to the display screen and obtaining camera frame data for AI inference.
1. **vo (video output) module**: Configures display device (Display) and display layer attributes, including position, resolution, frame rate, data format, etc. Implements real-time display of camera frames or frames sent by other modules. It includes the video layer and OSD layer, which are responsible for displaying video frames and overlaid text information, respectively. The video layer supports only the yuv format, while the OSD layer supports only the rgb format.
1. **kpu module**: Responsible for loading `kmodel`, configuring the input and output `tensor` of the `kmodel`, and performing model inference.
1. **ai2d module**: Responsible for preprocessing input images for the model. It supports five types of defined preprocessing scaling. For usage, see the document [usage_ai2d](./usage_ai2d.md).

- **Scenario process**:

The basic development structure of an AI dual-model application can likewise adopt the **single-camera, dual-channel processing** approach. Its core idea is to split the images captured by the camera into two processing paths:

- **One image path** is directly bound to the screen for display to ensure that the image can be presented **in real time and with low latency**;
- **The other image path** is used for **AI model inference**, that is, converting the image into a tensor and feeding it into the model for processing to obtain detection and recognition results.

After inference is complete, the program draws these results onto a **transparent layer (OSD)** and overlays them with the real-time display image path. Ultimately, what the user sees on the screen is **an image combining the original image with the AI recognition results**.

We use this “dual-channel processing + layer overlay” approach to address performance bottlenecks.
If the traditional process is used:

```shell
Obtain camera image → Create tensor → Input preprocessing → Model inference → Output postprocessing → Draw inference results → Display on screen
```

If **model inference itself takes a long time**, the entire process will cause image stuttering, especially when using complex models or processing complex tasks, significantly reducing the user experience.

Therefore, we separate display from AI inference: **real-time display takes priority, while inference results are drawn asynchronously and overlaid**, thereby ensuring smooth images while also presenting AI analysis results in real time.

As shown below, this is the flowchart for single-camera, dual-channel processing logic during dual-model serial inference:

![double_model_pipeline](https://www.kendryte.com/api/post/attachment?id=840)

As shown below, this is the flowchart for single-camera, dual-channel processing logic during dual-model parallel inference:

![double_model_pipeline](https://www.kendryte.com/api/post/attachment?id=841)

> Note: It should be noted here that KPU inference is an exclusive process. If multithreading is used to implement parallel inference, synchronization locks must be added to prevent multiple threads from accessing the KPU simultaneously and causing conflicts.

#### Code Structure Introduction

Using dual-model inference for face recognition as an example, the existing code structure is as follows:

```shell
face_recognition
├── cmake
├── src
│    ├── ai_base.cc         # Model inference wrapper implementation
│    ├── ai_base.h          # Model inference header file
│    ├── ai_utils.cc        # Model inference utility methods
│    ├── ai_utils.h         # Model inference utility method header file
│    ├── anchors_320.cc     # Anchors used by the 320-input face detection model
│    ├── anchors_640.cc     # Anchors used by the 640-input face detection model
│    ├── face_detection.cc  # Face detection task scenario implementation, including preprocessing, inference, postprocessing, result drawing, etc. adapted to the models in this scenario
│    ├── face_detection.h   # Face detection task scenario header file
│    ├── face_recognition.cc  # Face recognition task scenario implementation, including preprocessing, inference, postprocessing, result drawing, etc. adapted to the models in this scenario, as well as face database initialization, adding faces, face counting, face matching, and other interfaces
│    ├── face_recognition.h   # Face recognition task scenario header file
│    ├── main.cc            # Main function implementation, implementing a specific AI application scenario based on the interfaces provided by face_detection.h
│    ├── scoped_timing.h    # Provides timing utilities to facilitate development and debugging
│    ├── setting.h          # Provides macro definitions for configuration parameters, implementing display device configuration and AI inference image resolution configuration
│    ├── video_pipeline.cc  # Single-camera, dual-channel development flow implementation, including initialization of the camera, display device, and OSD layer overlay, as well as dumping one frame of AI inference image, inserting one frame of OSD image, etc.
│    ├── video_pipeline.h   # Single-camera, dual-channel development flow header file
│    └── CMakeLists.txt     # CMakeLists.txt for the single-camera, dual-channel development flow
├── utils                   # Directly usable kmodel files and scripts
├── CMakeLists.txt          # CMakeLists.txt for building the entire application (Method 1)
├── build_app.sh            # Build script
└── Makefile                # Makefile for building the entire application (Method 2)
```

#### Code Function Introduction

Using single-model inference for face detection as an example, the functions of the different files in the existing code are described below:

| File Name | Function |
| --- | --- |
| ai_base.h | Provides the interfaces used during model inference |
| ai_bash.cc | Provides interface implementations for the model inference methods defined in ai_bash.h |
| ai_utils.h | Provides common utility function interfaces |
| ai_utils.cc | Provides implementations of the utility functions defined in ai_utils.h |
| scoped_timing.h | Provides timing utilities to facilitate development and debugging |
| setting.h | Provides configuration parameter interfaces, implementing display device parameter configuration and AI inference image resolution configuration |
| video_pipeline.h | Provides interfaces for the single-camera, dual-channel development flow, including initialization of the camera, display device, and OSD layer overlay, as well as dumping one frame of AI inference image, etc. |
| video_pipeline.cc | Provides implementations of the video processing interfaces defined in video_pipeline.h |
| face_detection.h | Provides interfaces for preprocessing, inference, postprocessing, result drawing, etc. for a specific task scenario (face detection here) |
| face_detection.cc | Provides implementations of the task scenario interfaces defined in face_detection.h |
| face_recognition.h | Provides interfaces for preprocessing, inference, postprocessing, result drawing, etc. for a specific task scenario (face recognition here), as well as face database initialization, adding faces, face counting, face matching, and other interfaces |
| face_recognition.cc | Provides implementations of the task scenario interfaces defined in face_recognition.h |
| anchors_320.cc | Anchors data used by the face detection task |
| anchors_640.cc | Anchors data used by the face detection task |
| main.cc | Main function implementation, implementing a specific AI application scenario based on the interfaces provided by face_detection.h |

When developing an AI application, how should the above files be used and written?

- `ai_base.h` and `ai_base.cc` implement the wrapper base class for model inference, providing interfaces for `kmodel` initialization, model input and output initialization, execution, and output retrieval. See the file comments for the code; `scoped_timing.h` provides timing utilities. **These files generally do not need to be changed**.

- `ai_utils.h` and `ai_utils.cc` provide general utility functions, mainly for data access and common preprocessing methods. **If the provided methods cannot meet your needs, you can modify these two files to add new methods. If they already meet your needs, no modification is required**.

- `setting.h`, `video_pipeline.h`, and `video_pipeline.cc` implement initialization and configuration for the camera, display device, OSD, etc., as well as AI inference frame acquisition and OSD display overlay methods. The two display modes `LT9611 HDMI 1920*1080` and `ST7701 LCD 800*480` are currently supported. **Only adjust these files if you need to add support for a new screen; otherwise, they can remain unchanged**.

- `face_detection.h`, `face_detection.cc`, `face_recognition.h`, `face_recognition.cc`, and `main.cc` are files that users **need to write themselves** when developing a new AI application. You can refer to the corresponding files under `src/rtsmart/examples/ai/face_recognition` when writing them. The task scenario header and implementation files mainly **implement the input preprocessing, inference (generally by directly calling the `run` method in `ai_base.h`), and model postprocessing code for the task model**; the `main.cc` file needs to modify the model inference logic, including **instantiation of the specific task scenario class and calls to the preprocessing, model inference, postprocessing, and result drawing interfaces**.

#### Detailed Code Explanation

##### `setting.h` Configuration Notes

The macro definition parameters configured in `setting.h` are mainly used to set the camera output resolution, screen display, OSD layer, and resolution for obtaining AI inference images.

| Macro Parameter | Description |
| :-: | :-: |
| `ISP_WIDTH` | ISP output width |
| `ISP_HEIGHT` | ISP output height |
| `DISPLAY_MODE` | Display mode, 0 for 1920×1080 LT9611, 1 for 800×480 ST7701 |
| `DISPLAY_WIDTH` | Display screen width |
| `DISPLAY_HEIGHT` | Display screen height |
| `AI_FRAME_WIDTH` | AI inference frame width |
| `AI_FRAME_HEIGHT` | AI inference frame height |
| `AI_FRAME_CHANNEL` | Number of AI inference frame channels |
| `USE_OSD` | Whether to use OSD, 0 for no, 1 for yes |
| `OSD_WIDTH` | OSD layer width, used to display AI inference results |
| `OSD_HEIGHT` | OSD layer height, used to display AI inference results |
| `OSD_CHANNEL` | Number of OSD layer channels |

Detailed descriptions are provided below:

```cpp
#define ISP_WIDTH 1920
#define ISP_HEIGHT 1080
```

This is the camera configuration resolution. On this basis, the data is split into the display and AI channels (single-camera, dual-channel). During splitting, the image format and resolution of different paths can be adjusted.

```cpp
#define DISPLAY_MODE 1    //Display mode, 0 for 1920×1080 LT9611, 1 for 800×480 ST7701
#define DISPLAY_WIDTH 800
#define DISPLAY_HEIGHT 480
#define DISPLAY_ROTATE 1  // Rotation, 0 for no rotation, 1 for 90-degree rotation
```

This path contains data split from the camera configuration for the display channel. The configuration varies depending on the screen resolution and portrait or landscape orientation. Generally, `hdmi 1080P` can retain the current configuration, namely `lt9611`. The `st7701` screen is also supported, with a resolution of `800*480`.

`st7701` is essentially a `480*800` portrait screen, so a 90-degree rotation must be implemented during display. The rotation function has now been encapsulated in the underlying vo module, and users can ignore this function and use it directly as a landscape screen.

```cpp
#define AI_FRAME_WIDTH 640
#define AI_FRAME_HEIGHT 360
#define AI_FRAME_CHANNEL 3
```

This path contains data split from the camera configuration for the AI channel to perform model preprocessing. You can configure it according to the requirements of the AI. The output here is data in the `PIXEL_FORMAT_RGB_888_PLANAR` format in the `3*360*640` layout. The data is arranged in `CHW` order and must satisfy the model input requirements.

> **Note:**
>
> You need to distinguish between the AI channel resolution and the model input resolution here:
> **AI channel resolution**: The resolution of the image data from the camera before AI model **preprocessing**;
> **Model input resolution**: The width and height of the data passed directly to the model after model **preprocessing**;
> Only after preprocessing can the AI channel data be converted into model input data. For example, if the camera AI channel output resolution is 640×360 and the model requires an input of 320×320, the data must undergo preprocessing before it can meet the requirements.

```cpp
#define USE_OSD 1
#define OSD_WIDTH 800
#define OSD_HEIGHT 480
#define OSD_CHANNEL 4
```

This is the OSD drawing result channel configuration. Its resolution must be consistent with the screen display resolution. The OSD frame contains no original image and only holds the drawing results for detection boxes. Only after overlaying this path with the screen display path will the displayed effect be produced. The created OSD frame data is a transparent image in the `BGRA8888` format. After obtaining the AI results, detection boxes, key points, and other information are drawn onto the frame, which is then inserted into the display channel to achieve an overlaid display of the two paths.

##### `ai_base.h` Description

`AIBase` in `ai_base.h` is a wrapper class that implements model inference. It includes model initialization, input and output shapes, tensor initialization, model inference, output retrieval, and other functions.

```cpp
/**
 * @brief AI base class that encapsulates nncase-related operations
 * Mainly encapsulates loading nncase, setting inputs, running, and retrieving outputs. Subsequent demo development only needs to focus on model preprocessing and postprocessing.
 */
class AIBase
{
public:
    /**
     * @brief AI base class constructor that loads the kmodel and initializes the kmodel inputs and outputs
     * @param kmodel_file kmodel file path
     * @param debug_mode  0 (no debugging), 1 (display time only), 2 (display all printed information)
     * @return None
     */
    AIBase(const char *kmodel_file,const string model_name, const int debug_mode = 1);

    /**
     * @brief AI base class destructor
     * @return None
     */
    ~AIBase();

    /**
     * @brief Gets the kmodel input tensor by index
     * @param idx Input data pointer
     * @return None
     */
    runtime_tensor get_input_tensor(size_t idx);

    void set_input_tensor(size_t idx,runtime_tensor &input_tensor);

    /**
     * @brief Runs kmodel inference
     * @return None
     */
    void run();

    /**
     * @brief Gets the kmodel output, with the result saved in the corresponding class attributes
     * @return None
     */
    void get_output();

    runtime_tensor get_output_tensor(int idx);


protected:
    string model_name_;                    // Model name
    int debug_mode_;                       // Model debugging, 0 (no printing), 1 (print time), 2 (print all)
    vector<float *> p_outputs_;            // List of pointers corresponding to kmodel outputs
    vector<vector<int>> input_shapes_;     //{{N,C,H,W},{N,C,H,W}...}
    vector<vector<int>> output_shapes_;    //{{N,C,H,W},{N,C,H,W}...}} or {{N,C},{N,C}...}}, etc.
private:
    /**
     * @brief Initializes the kmodel input for the first time and obtains the input shape
     * @return None
     */
    void set_input_init();

    /**
     * @brief Initializes the kmodel output for the first time and obtains the output shape
     * @return None
     */
    void set_output_init();

    interpreter kmodel_interp_;        // kmodel interpreter constructed from the kmodel file, responsible for model loading, input and output configuration, and inference
    vector<unsigned char> kmodel_vec_; // Entire kmodel data obtained by reading the kmodel file, used to pass the kmodel to the kmodel interpreter for loading
};
```

In the wrapper structure above, the main elements used during application development are the input and output `tensor` `shape`. This part can be obtained from `input_shapes_` and `output_shapes_`, while the output `tensor` data pointers can be obtained from `p_outputs_`. For example, to obtain the pointer to the first model output:

```cpp
float *output0 = p_outputs_[0];
```

##### Task Scenario Header and Implementation Files

`face_detection.h`, `face_detection.cc`, `face_recognition.h`, and `face_recognition.cc` are the **core files that users need to implement themselves during secondary development**.

In an actual project, you can name the files according to your own application scenario:

```bash
***.h  
***.cc
```

In these two files, you need to implement a **task scenario class (Task Class)**, which must:

```cpp
class YourTask : public AIBase
```

In other words — **inherit from AIBase and complete the specific task logic**.

This class is mainly responsible for four things:

| Module | Must Be Written by User | Function |
| --- | --- | --- |
| **Preprocessing (Preprocess)** | ✅Must be implemented | Converts the input image into the format required by the model |
| **Model Inference (Inference)** | ✅Directly call the interface in AIBase | Already encapsulated by AIBase |
| **Postprocessing (Postprocess)** | ✅ Must be implemented | Converts the model output into understandable results |
| **Result Drawing (Draw)** | ✅ Must be implemented | Draws the results onto the image |

Assume that the application scenario header and implementation files are `myapp.h` and `myapp.cc`. The structure of `myapp.h` can be modeled after `face_detection.h` and `face_recognition.h`. The following pseudocode uses serial inference as an example:

```cpp
#ifndef _MYAPP_H
#define _MYAPP_H

#include <iostream>
#include <vector>
#include "ai_utils.h"
#include "ai_base.h"

using std::vector;


/**
 * @brief Custom data structures used during postprocessing. For example, detection boxes need to contain coordinates xywh, class indices, and confidence. Define them as needed.
 */
typedef struct ExampleResults
{
    //Define the data structures to be used as needed here
} ExampleResults;

/**
 * @brief Application class to be developed, inheriting from AIBase
 * Mainly encapsulates the process of obtaining results for each frame in a specific application scenario, from preprocessing and execution to postprocessing.
 */
class MyApp : public AIBase
{
public:
    /**
     * @brief Video stream inference. MyApp constructor that loads the kmodel, initializes the kmodel inputs and outputs and other application parameters such as thresholds, and configures the corresponding preprocessing method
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
     * @brief Postprocessing of kmodel inference results. Uses the passed-in image_size to restore coordinates and other information to the original image resolution and stores the results in results.
     * @param image_size  Shape of the input image
     * @param results Storage container for postprocessing results
     * @return None
     */
    void post_process(FrameCHWSize image_size,vector<ExampleReults> &results);

     /**
     * @brief Draws results
     * @param draw_frame  Transparent image to draw results on (video OSD) or original image (single-image inference), of type cv::Mat
     * @param results     Postprocessing results
     * @return None
     */
    void draw_result(cv::Mat& draw_frame,vector<ExampleReults>& results);


    std::unique_ptr<ai2d_builder> ai2d_builder_; // ai2d builder
    runtime_tensor ai2d_out_tensor_;             // ai2d output tensor
    FrameCHWSize image_size_;                    // Shape of the input image
    FrameCHWSize input_size_;                    // Shape of the model input

    //Other member variables used by the current task scenario can be defined here, such as classification diagrams
    // ***
};

#endif
```

The interfaces defined above need to be implemented in `myapp.cc`, and are not described further here. You can refer to the code under `src/rtsmart/examples/ai/face_recognition/src` and write your own implementation accordingly.

##### Modifying the `main.cc` File

- **Process Overview**

`main.cc` contains the logic for the entire task, including the complete process of processing one frame of data by obtaining one frame of data from the camera/reading one image, creating a tensor, and calling the application's preprocessing, inference, postprocessing, and result drawing steps. The flowchart for this process is shown below:

![double_model_inference_rtos](https://www.kendryte.com/api/post/attachment?id=838)

- **Video Inference Code**

The video inference code in `main.cc` is shown below. You need to write this part of the code according to your own scenario. The following pseudocode provides an introduction in the comments:

```cpp
FrameCHWSize image_size={AI_FRAME_CHANNEL,AI_FRAME_HEIGHT, AI_FRAME_WIDTH};
// Create an empty Mat object to store the drawn frame
cv::Mat draw_frame(OSD_HEIGHT, OSD_WIDTH, CV_8UC4, cv::Scalar(0, 0, 0, 0));
// Create an empty runtime_tensor object to store input data
runtime_tensor input_tensor;
dims_t in_shape { 1, AI_FRAME_CHANNEL, AI_FRAME_HEIGHT, AI_FRAME_WIDTH };
// Create a PipeLine object to process the video stream
PipeLine pl(debug_mode);
// Initialize the PipeLine object
pl.Create();
// Create a DumpRes object to store frame data
DumpRes dump_res;
// Initialize the task scenario class instance and the storage container for postprocessing results
MyApp_1 my_app_1(argv[1], atof(argv[2]),atof(argv[3]), image_size, atoi(argv[8]));
vector<ExampleResults> results_1;

MyApp_2 my_app_2(argv[5], atof(argv[6]),atof(argv[7]), image_size, atoi(argv[8]));
vector<ExampleResults> results_2;

// Enter the while loop and continuously dump images
while (!isp_stop)
{
    // Create a ScopedTiming object to calculate the total time
    ScopedTiming st("total time", 1);
    // Obtain one frame of data from PipeLine and create a tensor
    pl.GetFrame(dump_res);
    input_tensor = host_runtime_tensor::create(typecode_t::dt_uint8, in_shape, { (gsl::byte *)dump_res.virt_addr, compute_size(in_shape) },false, hrt::pool_shared, dump_res.phy_addr).expect("cannot create input tensor");
    hrt::sync(input_tensor, sync_op_t::sync_write_back, true).expect("sync write_back failed");
    //Preprocessing, inference, and postprocessing
    my_app_1.pre_process(input_tensor);
    my_app_1.inference();
    my_app_1.post_process(image_size,results_1);

    for (auto &result : results_1)
    {
        my_app_2.pre_process(input_tensor);
        my_app_2.inference();
        my_app_2.post_process(image_size,results_2);
    }
    // Clear the results drawn for the previous frame
    draw_frame.setTo(cv::Scalar(0, 0, 0, 0));
    my_app_1.draw_result(draw_frame,results_1);
    my_app_2.draw_result(draw_frame,results_2);
    // Insert the drawn frame into the display video stream of PipeLine
    pl.InsertFrame(draw_frame.data);
    // Release the current frame data
    pl.ReleaseFrame();
}
pl.Destroy();
```

By running the video stream inference process in a separate thread, you can set the variable `isp_stop` to `True` when the user enters `q`, thereby implementing the exit function.

- **Image Inference Code**

The code for image inference exists in `main.cc` and should be modified as follows:

```cpp

int debug_mode = atoi(argv[5]);
// Read the image
cv::Mat ori_img = cv::imread(argv[4]);
//Use the image to initialize image_size
FrameCHWSize image_size={ori_img.channels(),ori_img.rows,ori_img.cols};
// Create an empty vector to store CHW image data and convert the read HWC data into CHW data
std::vector<uint8_t> chw_vec;
std::vector<cv::Mat> bgrChannels(3);
cv::split(ori_img, bgrChannels);
for (auto i = 2; i > -1; i--)
{
    std::vector<uint8_t> data = std::vector<uint8_t>(bgrChannels[i].reshape(1, 1));
    chw_vec.insert(chw_vec.end(), data.begin(), data.end());
}
// Create the input tensor
dims_t in_shape { 1, 3, ori_img.rows, ori_img.cols };
runtime_tensor input_tensor = host_runtime_tensor::create(typecode_t::dt_uint8, in_shape, hrt::pool_shared).expect("cannot create input tensor");
auto input_buf = input_tensor.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_write).unwrap().buffer();
memcpy(reinterpret_cast<char *>(input_buf.data()), chw_vec.data(), chw_vec.size());
hrt::sync(input_tensor, sync_op_t::sync_write_back, true).expect("write back input failed");

// Initialize the task scenario class instance and the storage container for postprocessing results
MyApp_1 my_app_1(argv[1], atof(argv[2]),atof(argv[3]), image_size, atoi(argv[8]));
vector<ExampleResults> results_1;

MyApp_2 my_app_2(argv[5], atof(argv[6]),atof(argv[7]), image_size, atoi(argv[8]));
vector<ExampleResults> results_2;

//Preprocessing, inference, and postprocessing
my_app_1.pre_process(input_tensor);
my_app_1.inference();
my_app_1.post_process(image_size,results_1);

for (auto &result : results_1)
{
    my_app_2.pre_process(input_tensor);
    my_app_2.inference();
    my_app_2.post_process(image_size,results_2);
}
// Clear the results drawn for the previous frame
draw_frame.setTo(cv::Scalar(0, 0, 0, 0));
my_app_1.draw_result(ori_img,results_1);
my_app_2.draw_result(ori_img,results_2);
cv::imwrite("result.jpg", ori_img);
```

When modifying the inference logic, be sure to also modify the parameter descriptions and the parameter count validation:

```cpp
void print_usage(const char *name)
{
    cout << "Usage: " << name << "<kmodel_det> <det_thres> <nms_thres> <kmodel_recg> <recg_thres> <db_dir> <debug_mode>" << endl
         << "Options:" << endl
         << "  kmodel_det               Face detection kmodel path\n"
         << "  det_thres                Face detection threshold\n"
         << "  nms_thres                Face detection NMS threshold\n"
         << "  kmodel_recg              Face recognition kmodel path\n"
         << "  recg_thres               Face recognition threshold\n"
         << "  db_dir                   Database directory\n"
         << "  debug_mode               Whether debugging is needed. 0, 1, and 2 respectively indicate no debugging, simple debugging, and detailed debugging\n"
         << "\n"
         << endl;
}
```

```cpp
// Validate the number of input parameters
std::cout << "case " << argv[0] << " built at " << __DATE__ << " " << __TIME__ << std::endl;
std::cout << "Press 'q+Enter'  to exit." << std::endl;
if (argc != 8)
{
    print_usage(argv[0]);
    return -1;
}
```

##### Build File `CMakeLists.txt` and Build Script `build_app.sh`

For example, in the `src/CMakeLists.txt` of the face recognition task source directory, you need to modify it to add the subdirectory to be compiled. Here, the source code has been split into two CMakeLists.txt files, but they can also be combined into one. Users unfamiliar with this part can ignore it:

```cmake
add_subdirectory(src)
```

For `face_recognition/src/CMakeLists.txt` in the face detection task subdirectory, you need to modify the files to be compiled and the name of the generated executable elf:

```cmake
set(src main.cc ai_utils.cc video_pipeline.cc ai_base.cc face_detection.cc face_recognition.cc anchors_320.cc anchors_640.cc)
set(bin face_recognition.elf)
```

The build script file `face_recognition/build_app.h` defines the environment variables used for building. You also need to modify the elf file copy path:

```shell
# Copy the generated elf, kmodel, and other files to the k230_bin directory
collect_outputs() {
    local elf_file="${BUILD_DIR}/bin/face_recognition.elf"

    if [ -f "${elf_file}" ]; then
        echo "[INFO] Collecting ELF and utility files to ${K230_BIN_DIR}..."
        cp -u "${elf_file}" "${K230_BIN_DIR}/"
        cp -u utils/* "${K230_BIN_DIR}/" 2>/dev/null || true
    else
        echo "[WARN] ELF file not found: ${elf_file}"
    fi
}
```

### Compile the Code

#### Switch the Development Board and Compile the Application

Return to the `RTOS` root directory and view the supported development boards:

```shell
make list-def
```

Switch the development board in use and compile it. Switch to the development board you are using:

```shell
make ***_defconfig

make -j
```

After execution is complete, the compiled image will be generated in the `output` directory. Users can place application code in the `src/rtsmart/examples/ai` directory. You can refer to the `face_recognition` implementation in that directory.

- **Compilation Method 1**

After completing the code modifications described in the preceding section, enter the directory at the same level as `build_app.sh` and execute:

```bash
build_app.sh
```

After the script finishes executing, the intermediate build artifacts are located in the `build` directory, and the deployment package file is located in the `k230_bin` directory.

- **Compilation Method 2**

At the `RTOS SDK` root directory, execute `make menuconfig`, select `RT-Smart UserSpace Examples Configuration`->`Enable build ai examples`->`Enable Build Face Recognition Programs`, and save and exit. As shown below:

![rtos_facerec_menuconfig](https://www.kendryte.com/api/post/attachment?id=839)

Build with the supplied `Makefile`:

```bash
make -j
```

In this way, the deployment package file will be compiled directly into the `/sdcard/app/examples/ai/face_recognition` directory in the firmware during the compilation process. You can also **directly enter the corresponding directory** and execute:

```bash
make -j
```

This command can also perform the compilation, and the build artifacts will be generated in the `k230_bin` directory. The compilation process supports incremental compilation.

#### Development Board Deployment

Flash the firmware and power it on. For firmware flashing, refer to the document: [how_to_flash](../../userguide/how_to_flash.md).

A virtual disk named `CanMV` can be seen under the drive letter. Copy the elf files compiled under `k230_bin`, the kmodel files, and other used files, such as test images, to the `CanMV/sdcard` directory.

Then use a serial port tool to connect to the development board, execute the `run.sh` script on the command line, and ensure that the parameters match the positions and types in the code.

Runtime parameters:

```bash
Usage: face_recognition.elf <kmodel_det> <det_thres> <nms_thres> <kmodel_recg> <recg_thres> <db_dir> <debug_mode>
```

| Parameter | Description | Value Range |
| --- | --- | --- |
| kmodel_det | Face detection kmodel path | kmodel path |
| det_thres | Face detection threshold | 0.0~1.0 |
| nms_thres | Face detection nms threshold | 0.0~1.0 |
| kmodel_recg | Face recognition kmodel path | kmodel path |
| recg_thres | Face recognition threshold | 0~100 |
| db_dir | Database directory | Database directory path |
| debug_mode | Whether debugging is needed; 0、1、2 respectively indicate no debugging, simple debugging, and detailed debugging | 0、1、2 |

## Feature Support

| Feature | Support | Command |
| --- | --- | --- |
| Print help instructions | ✔ | h/help |
| Dump registration frames | ✔ | i |
| Clear the face database | ✔ | d |
| Face registration | ✔ | Enter the face name |
| Query the number of registered users | ✔ | n |
| Exit the program | ✔ | q |

> Note:
> When capturing the registration screenshot, ensure that only one clearly visible face is present in the frame.
> Names should use recognizable English characters and avoid special symbols.

### Debugging Guide

#### Check Whether the Model Input and Output Shapes Are Reasonable

Print the member variables `input_shapes_` and `output_shapes_` of the `AIBase` class in `ai_base.h` to check whether the input and output dimensions are correct.

#### View the Data by Dumping Raw Data

`ai_utils.h` provides three interfaces: `dump_binary_file`, `dump_binary_file`, and `dump_color_image`, for dumping binary files, grayscale images, and color images. Use the dumped images to check whether the data meets the requirements. For example, `BGR` and `RGB` data are different.

#### Locate the Specific Location of a Runtime Bug by Printing

Add `std::cout` statements or a logging mechanism to the code, repeatedly compile and run it on the board, and check the location of the error.

#### Add a Timing Tool to Investigate Abnormalities

For demos whose overall runtime is clearly abnormal, you can add statements to print timing information and check for abnormal module execution times. The source code provides the `scoped_timing.h` tool for timing statistics. The example code is as follows:

```cpp
{
    ScopedTiming st("test", 1);
    /*
    * Write the test code here
    */
}
```

#### Use the cat Command to Check Memory Usage for Memory Issues

Under `/proc` on the development board's RTOS, there are files for viewing memory usage information. The supported modules are shown in the figure below:

![cat_info](https://www.kendryte.com/api/post/attachment?id=512)

For example, memory usage in the multimedia section can be viewed through the following command at the development board's serial port:

```shell
cat /proc/media-mem
```

The result is shown in the figure below:

![cat_info](https://www.kendryte.com/api/post/attachment?id=513)

Other modules can also be viewed using the `cat` command, for example:

```shell
cat /proc/umap/vicap

cat /proc/umap/vb

cat /proc/umap/vo
```

For system memory usage, you can run `free -h`, `list_page`, or `list_heap`:

```shell
free -h
list_page
```

`list_page` displays the 4 KiB buddy page pool in decimal (`total`, `used`, `free`, `peak` pages, free block count, largest contiguous block, and per-order distribution; pass `-a` to also print up to 64 free block addresses). `free -h` compares the heap and buddy page pools side by side, including peak usage and largest free blocks. See the [Memory Layout and Configuration Guide](../../advanced_development_guide/memory.md) for heap fragmentation and leak analysis details.

#### Model Performance Does Not Meet the Requirements

If the model performance does not meet your requirements, you can tune it from the following four aspects:

- Adjust the model parameters, such as the confidence threshold and NMS threshold;
- Adjust the model input resolution and confirm the reasonableness of preprocessing, for example, changing the resolution from `320*320` to `640*640`;
- Adjust the quantization method used for model conversion. Refer to the `calibrate_method`, `quant_type`, and `w_quant_type` parameters in [Quantization Parameters](./nncase.md#ptqtensoroptions). For example, change `w_quant_type` to `int6`;
- Replace the model with a more suitable one. If the current model does not meet the requirements, you can try other models for the current task;
