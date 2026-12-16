# USB Camera Face Detection Example

## Overview

UVC+AI applications are a common application scenario in embedded systems. They combine UVC video streams with AI inference capabilities to detect and recognize targets in video streams. Taking face detection as an example, this document introduces how to develop a UVC+AI-based face detection application.

The model inference section in this example is the same as the model inference section in the [Single-Model Inference](./single_model_example.md) document. The only difference is that the data source of PipeLine has been replaced with a UVC camera. It should be noted that UVC cameras do not support multiple channels. Therefore, this example is developed based on a single-channel UVC camera, which is the main difference from MIPI camera inference.

## Development Guide

### Involved Modules and Task Flow

- **Involved modules**:

1. **uvc module**: Used to obtain camera frame data from a UVC camera for AI inference. Only `1920*1080` and `640*480` resolutions are supported.
1. **vo (video output) module**: Configures the display device and the attributes of each display layer, including position, resolution, frame rate, and data format. It is used to display frames sent from the camera or other modules. It includes the video layer and the osd layer, which are responsible for displaying video frames and overlaid text information, respectively. The video layer supports only the yuv format, while the osd layer supports only the rgb format.
1. **vdec module**: Responsible for obtaining video stream data from the UVC camera and decoding it from JPEG into YUV420 data frames.
1. **noai_2d module**: Responsible for converting YUV420 data frames decoded by the vdec module into RGB data frames for AI model inference, and converting the results drawn on the original frames into YUV420SP data frames for display.
1. **kpu module**: Responsible for loading the `kmodel`, configuring the input and output `tensor` of the `kmodel`, and performing model inference.
1. **ai2d module**: Responsible for preprocessing model input images and supporting five predefined preprocessing scaling methods. See the document [usage_ai2d](./usage_ai2d.md) for usage instructions.

- **Scenario flow**:

The video stream data captured by the UVC camera is first decoded by the vdec module into YUV420 data frames, which are then converted by the noai_2d module into RGB888 data frames. The RGB888 data frames are sent to the AI model for inference, and the recognition results are drawn on the original image. Meanwhile, the RGB888 data frames are converted into YUV420SP data frames for display.

As shown in the figure below, this is the flowchart of the UVC camera processing logic:

![uvc_process](https://www.kendryte.com/api/post/attachment?id=652)

### Code Structure Introduction

Taking the UVC+face detection task as an example, the existing code structure is as follows:

```shell
uvc_face_detection
├── src
│    ├── ai_base.cc         # Model inference wrapper implementation
│    ├── ai_base.h          # Model inference header file
│    ├── ai_utils.cc        # Model inference utility methods
│    ├── ai_utils.h         # Model inference utility method header file
│    ├── anchors_320.cc     # Anchors used by the 320-input face detection model
│    ├── anchors_640.cc     # Anchors used by the 640-input face detection model
│    ├── face_detection.cc  # Implementation of the face detection task scenario, including preprocessing, inference, postprocessing, and result drawing adapted to the model in this scenario
│    ├── face_detection.h   # Header file for the face detection task scenario
│    ├── main.cc            # Main function implementation, which implements a specific AI application scenario based on the interface provided by face_detection.h
│    ├── scoped_timing.h    # Provides timing utilities to facilitate development and debugging
│    ├── setting.h          # Provides macro definitions for configuration parameters, implementing display device configuration and AI inference image resolution configuration
│    ├── uvc_pipeline.cc    # Implementation of the UVC camera configuration flow, including JPEG frame data, display device, decoder, format conversion noai_2d, dumping one AI inference image frame, and inserting one display image frame
│    └── uvc_pipeline.h     # Header file for the UVC camera configuration flow
├── utils                   # Directly usable kmodels and scripts
└── Makefile                # Makefile used to build the entire application
```

### Code Function Introduction

Taking the UVC+face detection task as an example, the functions of the different files in the existing code are introduced below:

| File Name | Function |
| --- | --- |
| ai_base.h | Provides the interfaces used during model inference |
| ai_bash.cc | Provides the interface implementations for the model inference methods defined in ai_bash.h |
| ai_utils.h | Provides interfaces for common utility functions |
| ai_utils.cc | Provides implementations of the utility functions defined in ai_utils.h |
| scoped_timing.h | Provides timing utilities to facilitate development and debugging |
| setting.h | Provides interfaces for configuration parameters, implementing display device parameter configuration and AI inference image resolution configuration |
| uvc_pipeline.h | Provides interfaces for the UVC camera configuration flow, including JPEG frame data, display device, decoder, format conversion noai_2d, dumping one AI inference image frame, and inserting one display image frame |
| uvc_pipeline.cc | Provides implementations of the UVC camera configuration flow interfaces defined in uvc_pipeline.h |
| face_detection.h | Provides interfaces for preprocessing, inference, postprocessing, result drawing, etc. in a specific task scenario (face detection here) |
| face_detection.cc | Provides implementations of the task scenario interfaces defined in face_detection.h |
| anchors_320.cc | Anchors data used by the face detection task |
| anchors_640.cc | Anchors data used by the face detection task |
| main.cc | Main function implementation, which implements a specific AI application scenario based on the interface provided by face_detection.h |

- `ai_base.h` and `ai_base.cc` implement the wrapper base class for model inference, providing interfaces for `kmodel` initialization, model input and output initialization, execution, and output retrieval. See the file comments for the code; `scoped_timing.h` provides timing utilities. **These files generally do not need to be modified**.

- `ai_utils.h` and `ai_utils.cc` provide general utility functions, primarily for data access and common preprocessing methods. **If the provided methods cannot meet your requirements, you can modify these two files to add new methods. If they already meet your requirements, no modification is necessary**.

- `setting.h`, `uvc_pipeline.h`, and `uvc_pipeline.cc` implement configuration and operations for the UVC camera, display device, decoder, noai2d format conversion, frame dumping, and display frame insertion, as well as AI inference frame acquisition and OSD display overlay methods. Two display modes are currently supported: `LT9611 HDMI 1920*1080` and `ST7701 LCD 800*480`. **Only adjust these files if you need to add support for a new screen; otherwise, they can remain unchanged**.

- `face_detection.h`, `face_detection.cc`, and `main.cc` are files that users **need to write themselves** when developing a new AI application. For reference, see the corresponding files under `src/rtsmart/examples/ai/uvc_face_detection`. The task scenario header and implementation files primarily **implement the model input preprocessing, inference (generally by directly calling the `run` method in `ai_base.h`), and model postprocessing code for the task**; the `main.cc` file needs to modify the model inference logic, including **initialization of the specific task scenario class and calls to the preprocessing, model inference, postprocessing, and result drawing interfaces**.

### Detailed Code Explanation

#### `setting.h` Configuration Description

The macro definition parameters configured in `setting.h` are mainly used to set the camera output, screen display, OSD layer, and the resolution of the AI inference image.

| Macro Parameter | Description |
| :-: | :-: |
| `UVC_WIDTH` | UVC camera output width |
| `UVC_HEIGHT` | UVC camera output height |
| `DISPLAY_MODE` | Display mode: 0 for 1920×1080 LT9611, 1 for 800×480 ST7701 |
| `DISPLAY_WIDTH` | Display screen width |
| `DISPLAY_HEIGHT` | Display screen height |
| `AI_FRAME_WIDTH` | AI inference frame width |
| `AI_FRAME_HEIGHT` | AI inference frame height |
| `AI_FRAME_CHANNEL` | Number of AI inference frame channels |

A detailed introduction is provided below:

```cpp
#define UVC_WIDTH 640
#define UVC_HEIGHT 480
```

This is the resolution configured for the UVC camera. Two resolutions, `1920*1080` and `640*480`, are currently supported and can be displayed on HDMI and LCD screens.

```cpp
#define DISPLAY_MODE 1    //Display mode: 0 for 1920×1080 lt9611, 1 for 800×480 st7701
#define DISPLAY_WIDTH 640
#define DISPLAY_HEIGHT 480
#define DISPLAY_ROTATE 1  // Rotation: 0 for no rotation, 1 for 90-degree rotation
```

These parameters are mainly used to configure the display screen resolution.

```cpp
#define AI_FRAME_WIDTH 640
#define AI_FRAME_HEIGHT 480
#define AI_FRAME_CHANNEL 3
```

This path splits image data from the UVC camera to the AI channel for model preprocessing. The width and height must match the UVC camera output resolution. The output here is in `JPEG` format. The data must be decoded into `YUV420` data by the decoder and converted into `RGB888` format data by noai2d. The data is arranged in `HWC` format and must satisfy the model input requirements.

#### `ai_base.h` Description

`AIBase` in `ai_base.h` is a wrapper class that implements model inference, including model initialization, input/output shape and tensor initialization, model inference, output retrieval, etc.

```cpp
/**
 * @brief AI base class that encapsulates nncase-related operations
 * Mainly encapsulates nncase loading, input setting, execution, and output retrieval operations. During subsequent demo development, only model preprocessing and postprocessing need to be considered
 */
class AIBase
{
public:
    /**
     * @brief AI base class constructor. Loads the kmodel and initializes the kmodel inputs and outputs
     * @param kmodel_file kmodel file path
     * @param debug_mode  0 (no debugging), 1 (display timing only), 2 (display all printed information)
     * @return None
     */
    AIBase(const char *kmodel_file,const string model_name, const int debug_mode = 1);

    /**
     * @brief AI base class destructor
     * @return None
     */
    ~AIBase();

    /**
     * @brief Obtains the kmodel input tensor by index
     * @param idx Input data pointer
     * @return None
     */
    runtime_tensor get_input_tensor(size_t idx);

    void set_input_tensor(size_t idx,runtime_tensor &input_tensor);

    /**
     * @brief Infers the kmodel
     * @return None
     */
    void run();

    /**
     * @brief Obtains the kmodel output. The results are stored in the corresponding class attributes
     * @return None
     */
    void get_output();

    runtime_tensor get_output_tensor(int idx);


protected:
    string model_name_;                    // Model name
    int debug_mode_;                       // Debug model: 0 (do not print), 1 (print timing), 2 (print everything)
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

    interpreter kmodel_interp_;        // kmodel interpreter constructed from the kmodel file, responsible for model loading, input/output setting, and inference
    vector<unsigned char> kmodel_vec_; // The entire kmodel data obtained by reading the kmodel file, used to pass the kmodel to the kmodel interpreter for loading
};
```

In the wrapper structure above, the `shape` of the input and output `tensor` may be primarily used during application development. This information can be obtained from `input_shapes_` and `output_shapes_`, and the data pointers of the output `tensor` can be obtained from `p_outputs_`. For example, to obtain the pointer to the first model output:

```cpp
float *output0 = p_outputs_[0];
```

#### Task Scenario Header and Implementation Files

`face_detection.h` and `face_detection.cc` are the **core files that users need to implement themselves during secondary development**.

In an actual project, you can name the files according to your own application scenario:

```bash
***.h  
***.cc
```

For example: `person_det.h`, `helmet_detect.cc`, `gesture_recog.h`, etc. In these two files, you need to implement a **task scenario class (Task Class)**, which must:

```cpp
class YourTask : public AIBase
```

In other words — **inherit from AIBase and complete the specific task logic**.

This class is primarily responsible for four tasks:

| Module | Must Be Written by User | Function |
| --- | --- | --- |
| **Preprocess** | ✅Must be implemented | Converts the input image into the format required by the model |
| **Model Inference** | ✅Directly call the interface in AIBase | Already encapsulated by AIBase |
| **Postprocess** | ✅ Must be implemented | Converts model output into understandable results |
| **Result Drawing** | ✅ Must be implemented | Draws the results onto the image |

Assume that the header and implementation of the application scenario class are `myapp.h` and `myapp.cc`. The structure of `myapp.h` can be modeled after `face_detection.h`:

```cpp
#ifndef _MYAPP_H
#define _MYAPP_H

#include <iostream>
#include <vector>
#include "ai_utils.h"
#include "ai_base.h"

using std::vector;


/**
 * @brief Custom data structures used during postprocessing. For example, detection boxes need to include xywh coordinates, class indices, and confidence values. Define them as needed
 */
typedef struct ExampleResults
{
    //Define the data structures needed here as required
} ExampleResults;

/**
 * @brief Application class to be developed. Inherits from AIBase
 * Mainly encapsulates the process from preprocessing and execution to postprocessing and generating results for each frame image in a specific application scenario
 */
class MyApp : public AIBase
{
public:
    /**
     * @brief Video stream inference. MyApp constructor loads the kmodel and initializes the kmodel inputs, outputs, and other application parameters such as thresholds, and configures the corresponding preprocessing method
     * @param kmodel_file kmodel file path
     * @param other_params Other parameters, such as various thresholds
     * @param image_size   Shape of one input frame in the camera AI channel
     * @param debug_mode  0 (no debugging), 1 (display timing only), 2 (display all printed information)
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
     * @brief Postprocesses the kmodel inference results, restores coordinates and other information to the original image resolution using the passed image_size, and stores the results in results
     * @param image_size  Shape of the input image
     * @param results Postprocessing result storage container
     * @return None
     */
    void post_process(FrameCHWSize image_size,vector<ExampleReults> &results);

     /**
     * @brief Draws the results
     * @param draw_frame  Transparent image on which results are to be drawn (video OSD) or original image (single-image inference), of type cv::Mat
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

The interfaces defined above must be specifically implemented in `myapp.cc`, which will not be elaborated here. You can refer to and imitate the code in `src/rtsmart/examples/ai/face_detection/src/face_detection.cc`.

##### Modifications to the `main.cc` File

- **Flow Overview**

`main.cc` contains the logic for the entire task, including the complete process of processing one frame of data by obtaining a frame from the UVC camera, creating a tensor, and calling the application class's preprocessing, inference, postprocessing, and result drawing steps. The video inference code in `main.cc` is shown below. You need to imitate this code according to your own scenario. Pseudocode is provided here, with detailed descriptions available in the comments:

```cpp
FrameCHWSize image_size={AI_FRAME_CHANNEL,AI_FRAME_HEIGHT, AI_FRAME_WIDTH};
// Create an empty runtime_tensor object to store input data
dims_t in_shape { 1, AI_FRAME_CHANNEL, AI_FRAME_HEIGHT, AI_FRAME_WIDTH };
runtime_tensor input_tensor = host_runtime_tensor::create(typecode_t::dt_uint8,in_shape, hrt::pool_shared).expect("cannot create input tensor");
auto input_buf = input_tensor.impl()->to_host().unwrap()->buffer().as_host().unwrap().map(map_access_::map_write).unwrap().buffer();

// Create a UVC_PipeLine object to process the video stream
UVC_PipeLine pl(debug_mode);
// Initialize the PipeLine object
pl.Create();
// Create a DumpRes object to store frame data
DumpRes dump_res;
// Initialize the task scenario class instance and initialize the postprocessing result storage container
MyApp my_app(argv[1], atof(argv[2]),atof(argv[3]), image_size, atoi(argv[5]));
vector<ExampleResults> results;

std::vector<uint8_t> chw_vec;
std::vector<cv::Mat> rgbChannels(3);
cv::Mat ori_img;
int ret=0;
// Enter the while loop and continuously dump images
while (!isp_stop)
{
    // Create a ScopedTiming object to calculate the total time
    ScopedTiming st("total time", 1);
    // Obtain one frame of data from PipeLine and create a tensor
    ret=pl.GetFrame(dump_res);
    if(ret){
        printf("GetFrame fail\n");
        continue;
    }
    {
        ScopedTiming st("create tensor", debug_mode);
        // Obtain the virtual address of the current image frame. Based on this, create the cv::Mat object ori_img
        void* vaddr=reinterpret_cast<void*>(dump_res.virt_addr);
        ori_img = cv::Mat(image_size.height, image_size.width, CV_8UC3, vaddr);
        // Convert ori_img from hwc format to chw format and store it in chw_vec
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
    //Preprocessing, inference, and postprocessing
    my_app.pre_process(input_tensor);
    my_app.inference();
    my_app.post_process(image_size,results);
    //Unlike a MIPI camera, the results are drawn directly on the original image rather than on a transparent image
    my_app.draw_result(ori_img,results);
    // Release the frame data
    pl.ReleaseFrame(dump_res);
}
pl.Destroy();
```

Run the video stream inference process in a separate thread. If the user enters `q`, set the variable `isp_stop` to `True` to implement the exit function.

### Compile Code

#### Switch Development Boards and Compile the Application

Return to the `RTOS` root directory and view the supported development boards:

```shell
make list-def
```

Switch the development board being used and compile it. Switch to the development board you are using:

```shell
make ***_defconfig

make -j
```

After execution completes, the compiled image will be generated in the `output` directory.

- **Compile via menuconfig**

At the `RTOS SDK` root directory, run `make menuconfig`, select `RT-Smart UserSpace Examples Configuration`->`Enable build ai examples`->`Enable Build UVC+AI Programs`, then save and exit. As shown below:

![rtos_uvc_facedet_menuconfig](https://www.kendryte.com/api/post/attachment?id=842)

Then run `make -j` to recompile the firmware. During compilation, the example will be packaged into the firmware's `/sdcard/app/examples/ai/uvc_face_detection` directory.

- **Compile Directly in the Example Directory**

You can also enter the example directory and compile directly:

```bash
cd src/rtsmart/examples/ai/uvc_face_detection
make -j
```

This command only updates the `src/rtsmart/examples/elf/ai/uvc_face_detection/` directory in the SDK, which contains `uvc_face_detection.elf` and the resources in `utils/`. It does not update the firmware image.

### Development Board Deployment

If the example is enabled through menuconfig, please [flash the recompiled firmware](../../userguide/how_to_flash.md). If compiling it separately, copy the entire `uvc_face_detection` output directory to the development board under `/sdcard/app/examples/ai/`.

Execute the following commands in the development board's serial terminal:

```bash
cd /sdcard/app/examples/ai/uvc_face_detection
./uvc_face_detect_isp.sh
```

Note that the arguments must match the positions and types in the code.

The deployment result is shown in the figure below:

![uvc_deploy_res](https://www.kendryte.com/api/post/attachment?id=843)
