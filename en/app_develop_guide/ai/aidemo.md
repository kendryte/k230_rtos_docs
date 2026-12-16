# AI Application Example Guide

```{attention}
The development logic of AI Demo deployment code is implemented using a single-camera dual-channel approach. For the development logic, please refer to the document: [Single Model Development Application Guide](./single_model_example.md).
```

## Overview

The K230 AI Demo integrates modules such as face, human body, hand, license plate, word continuation, voice, and dms, covering various functions including classification, detection, segmentation, recognition, tracking, and monocular distance measurement. It provides customers with references on how to use the K230 to develop AI-related applications. The above applications are used to verify the capabilities of the K230 and enrich application scenarios. Actual application scenarios require targeted optimization to achieve better results. Reference optimization directions include adjusting thresholds, code optimization, quantization optimization, model optimization, training data optimization, etc.

## Supported Development Boards

- CanMV-K230-V1.1 / CanMV-K230-V3.0 / 01Studio CanMV K230/ Bpi-CanMV-K230D-Zero/ Lushan Pai-K230, etc.

## Source Code Description

### File Tree

The source code path is located at `src/rtsmart/examples/ai/ai_demo`, and the directory structure is as follows:

```shell
# See README.md in each AI demo directory, such as bytetrack or face_detection.
.
├── anomaly_det
├── bytetrack
├── cmake
├── common_files
├── crosswalk_detect
├── distraction_reminder
├── dms_system
├── dynamic_gesture
├── eye_gaze
├── face_alignment
├── face_detection
├── face_emotion
├── face_gender
├── face_glasses
├── face_landmark
├── face_mask
├── face_mesh
├── face_parse
├── face_pose
├── face_verification
├── falldown_detect
├── finger_guessing
├── fitness
├── head_detection
├── helmet_detect
├── kws
├── licence_det
├── licence_det_rec
├── nanotracker
├── object_detect_yolov8n
├── ocr
├── person_attr
├── person_detect
├── person_distance
├── pose_detect
├── pphumanseg
├── puzzle_game
├── segment_yolov8n
├── self_learning
├── shell
├── smoke_detect
├── space_resize
├── sq_hand_det
├── sq_handkp_class
├── sq_handkp_det
├── sq_handkp_flower
├── sq_handkp_ocr
├── sq_handreco
├── traffic_light_detect
├── tts_zh
├── vehicle_attr
├── virtual_keyboard
├── yolop_lane_seg
├── CMakeLists.txt
├── Makefile
└── build_app.sh
```

The files in the `common_files` directory are shared by all Demos. The directory structure is as follows:

```shell
.
├── ai_base.cc        # nncase wrapper for model loading, input setup and output retrieval
├── ai_base.h         # Model inference interface
├── ai_utils.cc       # Color palettes, image saving and preprocessing utilities
├── ai_utils.h        # Utility interfaces
├── scoped_timing.h   # Execution timer
├── setting.h         # Display and inference resolution settings
├── video_pipeline.cc # Single-camera, dual-channel capture, display and OSD pipeline
└── video_pipeline.h  # Single-camera, dual-channel video interface
```

The kmodel, image, and related dependency paths are located at `src/rtsmart/libs/kmodel/ai_poc`, which provides the kmodel, test images, and other necessary files required for ai_demo to run. During the ai_demo compilation process, the `build_app.sh` script will automatically copy them to the product directory according to the demo name.

### Demo Description

| Demo subdirectory | Scenario | Description |
| :-- | --- | --- |
| anomaly_det | Anomaly Detection | The model provided by the anomaly detection example is trained using the patchcore anomaly detection method and can identify whether an anomaly is present at the mouth of a glass bottle in the input image. Anomaly detection is commonly used in areas such as industrial image inspection, medical image analysis, and security monitoring. |
| bytetrack | Multi-Object Tracking | The ByteTrack multi-object tracking example uses YOLOv5 as its object detection algorithm, the Kalman filter algorithm for bounding box prediction, and the Hungarian algorithm to match objects with trajectories. |
| crosswalk_detect | Crosswalk Detection | Crosswalk detection uses the YOLOV5 network to detect crosswalks in images or videos and can be used in scenarios such as driver assistance. |
| distraction_reminder | Off-View Detection | The off-view detection example primarily uses face pose estimation as its foundation and uses logical judgments to remind drivers when their attention is not focused on the road ahead. Face detection uses the retina-face model, and face orientation estimation fits 98 2D keypoints. |
| dms_system | Driver Monitoring System | The dms example uses palm detection and face detection as its foundation and uses logical judgments to remind drivers of violations such as smoking, making phone calls, and drinking water. Face detection uses the retina-face network structure with a 0.25-mobilenet backbone. Palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone. |
| dynamic_gesture | Visual Dynamic Gesture Recognition | Visual dynamic gesture recognition can recognize five actions: waving up, down, left, and right, and pinching all five fingers. It is used in remote control scenarios. Palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone, palm keypoint detection uses the resnet50 network structure, and dynamic gesture recognition uses the tsm structure with a mobilenetV2 backbone. |
| eye_gaze | Gaze Estimation | The gaze estimation example predicts where a person is looking based on their face. For video frames or images, it first performs face detection and then estimates the gaze for each face, predicts the gaze vector, and displays it on the screen as an arrow. This application uses the retina-face network for face detection and L2CS-Net for gaze estimation. Gaze estimation can be applied in the automotive safety field. |
| face_alignment | Face Alignment | The face alignment example can obtain a depth map or normalized projected coordinate encoding map for each face in an image or video. Face detection uses the retina-face network structure with a 0.25-mobilenet backbone, and the face alignment network is implemented based on 3DDFA (3D Dense Face Alignment). |
| face_detection | Face Detection | The face detection example can obtain the detection box and the positions of five keypoints—the left eyeball, right eyeball, nose tip, left corner of the mouth, and right corner of the mouth—for each face in an image or video. Face detection uses the retina-face network structure with a 0.25-mobilenet backbone. |
| face_emotion | Facial Expression Recognition | Facial expression recognition uses two models to recognize each person's expression in an image or video. Recognizable expression categories include Neutral, Happiness, Sadness, Anger, Disgust, Fear, and Surprise. Face detection uses the retina-face network structure; expression classification uses mobilenet as the backbone for classification to obtain the person's expression. |
| face_gender | Gender Classification | The facial gender classification example uses two models to determine each person's gender in an image or video. Each person's gender is represented by M or F, where M indicates male (Male) and F indicates female (Female). Face detection uses the retina-face network structure; gender classification uses EfficientNetB3 as the backbone for classification to obtain the person's gender. |
| face_glasses | Glasses-Wearing Classification | The glasses-wearing classification example uses two models to determine whether each person in an image or video is wearing glasses. The face detection model uses the retina-face network structure; the facial glasses classification model uses SqueezeNet-1.1 as the backbone to determine whether glasses are worn for each face box. |
| face_landmark | Dense Facial Keypoints | The dense facial keypoint detection application uses two models to detect 106 keypoints on each face in an image or video and draws contours of the face and facial features based on the 106 keypoints, with different contours represented in different colors. Face detection uses the retina-face network structure; dense keypoint detection uses 0.5-mobilenet as the backbone to detect 106 keypoints on each face. The 106 keypoints cover the cheeks, mouth, eyes, nose, and eyebrow regions of the face. |
| face_mask | Mask-Wearing Classification | The mask-wearing classification application uses two models to determine whether each person in an image or video is wearing a mask. In application scenarios where masks are required, a reminder can be issued when someone is found not to be wearing a mask. The face detection model uses the retina-face network structure; the facial mask classification model uses mobilenet-v2 as the backbone to determine whether a mask is worn for each face box. |
| face_mesh | 3D Face Mesh | The 3D face mesh can obtain the three-dimensional mesh structure of each face in an image or video. Face detection uses the retina-face network structure with a 0.25-mobilenet backbone, and the face alignment network is implemented based on 3DDFA (3D Dense Face Alignment). |
| face_parse | Face Segmentation | The face segmentation example uses two models to segment each face in an image or video. Face segmentation distinguishes areas such as the eyes, nose, and mouth pixel by pixel, with different regions represented in different colors. Face detection uses the retina-face network structure, face-part segmentation uses the DeepNetV3 network structure, and the backbone is mobilenet-1.0. |
| face_pose | Face Pose Estimation | Face pose estimation uses two models to estimate the angle of each person's face orientation in an image or video. Face orientation is generally represented using Euler angles (roll/yaw/pitch), where roll represents the degree to which a face shakes from side to side, yaw represents the degree to which a face rotates from side to side, and pitch represents the degree to which a face lowers or raises the head. Face detection uses the retina-face model, and face orientation estimation fits 98 2D keypoints. |
| face_verification | Facial Identity Verification | Facial identity verification is an identity verification technology based on facial biometric features, designed to confirm whether an individual is the identity they claim. This technology verifies identity by analyzing and comparing a user's facial features, typically by comparing two images in a face verification system to determine whether the faces in the two images belong to the same person. Face detection uses the retina-face model, and facial feature extraction uses ResNet50 to output 512-dimensional features. |
| falldown_detect | Fall Detection | Fall detection can detect whether a person in an image or video has fallen. This example is implemented using the yolov5n model. |
| finger_guessing | Rock-Paper-Scissors Game | The rock-paper-scissors game example uses hand gesture recognition to distinguish rock, paper, and scissors. It includes two models: palm detection and 21-keypoint hand recognition, which determines the gesture category based on positional constraints among the 21 keypoints. Palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone, and palm keypoint detection uses the resnet50 network structure. |
| fitness | Squat Rep Count | The squat rep counting example counts squat repetitions performed by a person in a video and is suitable for scenarios such as fitness status monitoring. It is implemented using the yolov8n-pose model. |
| head_detection | Head Detection and Counting | The head detection and counting example obtains the coordinates and number of heads appearing in images or videos. It is implemented using the yolov8 model. |
| helmet_detect | Safety Helmet Detection | The safety helmet detection example detects whether people appearing in images or videos are wearing safety helmets and is suitable for safety prevention scenarios in the construction and manufacturing industries. It is implemented using the yolov5 model. |
| kws | Keyword Spotting | Keyword spotting uses an audio recognition model to detect whether an audio stream contains a keyword configured during training and provides a voice response if the corresponding keyword is detected. The model provided in this example was trained with WeNet. The positive and negative samples respectively use the “xiaonan” audio collected on the k230 development board and the open-source speech_commands dataset. |
| licence_det | License Plate Detection | License plate detection can detect license plates appearing in images or videos. License plate detection uses the retinanet network structure. |
| licence_det_rec | License Plate Recognition | License plate recognition can recognize the locations and information of license plates appearing in images or videos. License plate detection uses the retinanet network structure, and license plate recognition uses the RLNet network structure with MobileNetV3 as the backbone. |
| nanotracker | Single-Object Tracking | Single-object tracking first tracks an object with distinctive features by registering it in the registration box during the first few seconds, and then visually tracks the object in real time. The tracking algorithm uses NanoTrack. |
| object_detect_yolov8n | YOLOV8 Multi-Object Detection | The YOLOv8 multi-object detection example implements detection of the 80 categories in the COCO dataset. It uses the yolov8n model. |
| ocr | OCR Detection and Recognition | The OCR recognition example can detect the locations of text in images or videos and the corresponding text content. The OCR recognition task uses the CRNN network structure, and the OCR detection task uses the DBnet network structure. |
| person_attr | Person Attributes | Person attribute detection can identify the position coordinates and attributes of a person in an image or video, including gender, age, whether glasses are worn, and whether the person is holding an object. Person detection is implemented using the YOLOv5 model, and person attribute detection uses the PULC person model. |
| person_detect | Person Detection | Person detection can detect the position coordinate information of people in images or videos and mark them with detection boxes. This example is implemented using the yolov5 model. |
| person_distance | Pedestrian Distance Measurement | Pedestrian distance measurement first detects pedestrians and then estimates the distance to the target based on the size of the detection box in the image. Pedestrian detection uses the yolov5n network structure. This application can obtain the detection box and estimated distance for each pedestrian in an image or video. This technology can be applied in areas such as vehicle driver assistance systems and intelligent transportation. This application needs to adjust the calculation data according to the camera, and the existing example may have inaccurate recognition results. |
| pose_detect | Human Keypoint Detection | The output of the human keypoint detection model is a set of keypoints (17 in total) representing a human object in an image or video, along with a confidence score for each point. Lines of different colors connect the keypoints to form the shape of the human body. This example is implemented using the yolov8n-pose model. |
| pphumanseg | Portrait Segmentation | Portrait segmentation identifies the outline range of a person in an image or video, separates it from the background, and returns the segmented binary image, grayscale image, foreground portrait image, etc., enabling background image replacement and compositing. It can be applied to portrait cutout, photo compositing, portrait effects, background effects, and other scenarios, greatly improving the efficiency of image and video tools. This example is implemented using the pphumanseg model. |
| puzzle_game | Puzzle Game | The puzzle game can obtain the positions of 21 skeletal keypoints for each palm in an image or video. It can also implement the puzzle game function: spread the thumb and middle finger, place the midpoint of the two fingers next to a non-empty space, fit the two fingers together, and the current non-empty space moves into the empty space. In the example, palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone, and palm keypoint detection uses the resnet50 network structure. |
| segment_yolov8n | YOLOV8 Multi-Object Segmentation | The YOLOv8 multi-object segmentation example implements segmentation masks for the 80 categories in the COCO dataset. It uses the yolov8n-seg model. |
| self_learning | Self-Learning (Metric Learning Classification) | Self-learning registers object features within a registration box and then recognizes the objects within the box without retraining. After the program starts, input i to interrupt operation, input n to create a new feature, and input d to delete a feature. After feature registration is complete, it resumes recognizing the similarity between the objects within the detection box and the registered objects and performs classification. Press the esc key to exit the program. The feature extraction model uses the ppshitu_lite model. |
| smoke_detect | Smoking Detection | Smoking detection performs real-time monitoring and recognition of smoking behavior in images or videos. This example is implemented using the yolov5 model. |
| space_resize | Gesture-Based Remote Resizing | Gesture-based remote resizing can obtain the positions of 21 skeletal keypoints for each palm in an image or video, and the thumb and middle finger are used to resize images remotely. Palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone, and palm keypoint detection uses the resnet50 network structure. |
| sq_hand_det | Palm Detection | Palm detection can obtain the detection box for each palm in an image or video. Palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone. |
| sq_handkp_class | Palm Keypoint Gesture Classification | Palm keypoint gesture classification can obtain the positions of 21 skeletal keypoints for each palm in an image or video and obtain static gestures based on two-dimensional positional constraints among the keypoints. A total of 9 gestures are supported: clenched fist, five fingers spread, one-hand gesture, yeah gesture, three gesture, eight gesture, six gesture, thumbs-up, and thumb, index finger, and little finger spread. In this example, palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone, and palm keypoint detection uses the resnet50 network structure. |
| sq_handkp_det | Palm Keypoint Detection | The palm keypoint detection example can obtain the positions of 21 skeletal keypoints for each palm in an image or video. Palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone, and palm keypoint detection uses the resnet50 network structure. |
| sq_handkp_flower | Finger-Tip Region Flower Classification | Finger-tip region flower recognition can obtain the flower category within the region enclosed by the index fingertips of two palms in an image or video. It supports recognition of 102 flower categories. In this example, palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone, and palm keypoint detection uses the resnet50 network structure. The flower classification backbone uses 1.0-mobilenetV2. |
| sq_handkp_ocr | Finger Region OCR Recognition | Finger region OCR recognition can recognize the text detected within the upper-left index finger region of each palm in an image or video. Palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone, and palm keypoint detection uses the resnet50 network structure. Text detection uses the retinanet network structure, and text recognition uses the RLnet network structure with MobileNetV3 as the backbone. |
| sq_handreco | Gesture Recognition | Gesture recognition can obtain the category of each gesture in an image or video. Only three gestures are supported: five fingers spread, eight gesture, and yeah gesture. In this example, palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone, and gesture recognition uses a 1.0-mobilenetV2 backbone. |
| traffic_light_detect | Traffic Light Detection | Red, green, and yellow traffic lights in images or videos can be detected. This example is implemented using the yolov5 model. |
| translate_en_ch | English-to-Chinese Translation | English-to-Chinese translation can perform simple English-to-Chinese translation tasks, with generally average results. The machine translation model uses the transformer structure. |
| tts_zh | Chinese Text-to-Speech | Chinese text-to-speech (text to chinese speech, tts_zh) uses three models. By default, the user enters text three times and generates a wav file corresponding to the text. This example splits the FastSpeech2 model into two models: Encoder+Variance Adaptor is fastspeech1, Decoder is fastspeech2, and the vocoder is hifigan. The duration feature is added after fastspeech1. |
| vehicle_attr | Vehicle Attribute Recognition | Vehicle attribute recognition can identify each vehicle in an image or video and return its position coordinates, vehicle type, and body color. This example uses the yolov5 network structure for vehicle detection, and vehicle attribute detection uses the PULC model. |
| virtual_keyboard | Remote Virtual Keyboard | The remote virtual keyboard can output characters using the virtual keyboard on the screen. Pinching the thumb and index finger is the input action. In this example, palm detection uses the yolov5 network structure with a 1.0-mobilenetV2 backbone, and palm keypoint detection uses the resnet50 network structure. |
| yolop_lane_seg | Road Lane Segmentation | Road lane segmentation can segment roads in images or videos, that is, detect lane lines and drivable areas and distinguish them with colors. This example is implemented using the yolop model. |

## Build and Run the Program

### Switch Development Board and Build the Application

Go back to the `RTOS` root directory and check the supported development boards:

```shell
mkdir -p ~/.bin
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/.bin/repo
chmod a+rx ~/.bin/repo
echo 'export PATH="${HOME}/.bin:${PATH}"' >> ~/.bashrc
source ~/.bashrc
```

#### Download Source Code and Build Firmware

```shell
cd ~
mkdir rtos_k230_sdk
cd rtos_k230_sdk

# Generate an SSH key and register it with GitHub or Gitee.
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
cat ~/.ssh/id_rsa.pub

# Use GitHub.
repo init -u https://github.com/canmv-k230/manifest -b master --repo-url=https://github.com/canmv-k230/git-repo.git

# Use Gitee.
repo init -u https://gitee.com/canmv-k230/manifest -b master --repo-url=https://gitee.com/canmv-k230/git-repo.git

repo sync
# Download the toolchain.
make dl_toolchain
# List available configurations.
make list-def
```

Switch the development board in use and build, switch to the development board you are using:

```shell
make ***_defconfig

make -j
```

After execution, the compiled image will be generated in the `output` directory.

- **Build Method One**

After the code modifications described in the above sections are completed, enter the `src/rtsmart/examples/ai/ai_demo` directory and execute:

```bash
# Build only the face detection example.
./build_app.sh face_detection

#Build all AI demos.
./build_app.sh
```

After the script execution is completed, the build intermediate artifacts are located in the `build` directory, and the deployment summary file is located in the `k230_bin` directory.

- **Build Method Two**

Yes. `RTOS SDK` Execute under Root Directory `make menuconfig`, Select `RT-Smart UserSpace Examples Configuration` -> `Enable build ai examples` -> `Enable Build AI Demo Programs` ->`Select the demo to compile`, Saves and exits. The following graphs are available:

![rtos_ai_demo_menuconfig](https://www.kendryte.com/api/post/attachment?id=858)

Because it's attached.`Makefile file`, Direct execution

```bash
make -j
```

This way the deployment summary file will be directly compiled into the firmware's `/sdcard/app/examples/ai/ai_demo/<demo_name>` directory during the build process. You can also enter the `/sdcard/app/examples/ai/ai_demo` directory and execute:

```bash
make -j
```

This command can also compile the selected demo, and the build artifacts will be generated in the `k230_bin` directory. The build process implements incremental compilation.

### Development Board Deployment

Flash the firmware and power on. For firmware flashing, refer to the document: [how_to_flash](../../userguide/how_to_flash.md).

You can see a virtual disk `CanMV` at the drive letter. Copy the compiled elf files, kmodel files, and other used files (such as test images) of the corresponding demo under `k230_bin` to the `CanMV/sdcard` directory.

Then use a serial port tool to connect to the development board, and execute the `***_isp.sh` or `***_image.sh` script corresponding to the Demo in the command line. For example:

```shell
#Enter the sharefs directory on the board's main core.
cd /sdcard/face_detection
#Run the face detection script.
#See the sources and scripts in src/rtsmart/examples/ai/face_detection for details.
./face_detect_isp.sh
```
