# Multi-Object Tracking (MOT) Application Development Guide

```{attention}
The development logic of the sample code uses a single-camera, dual-channel implementation. For the development logic of bytetrack and ocsort, see the document: [Single-Model Development Application Guide](./single_model_example.md). For the development logic of deepsort and botsort, see the document: [Dual-Model Development Application Guide](./double_model_example.md).
```

## Multi-Object Tracking Overview

The goal of Multi-Object Tracking (MOT) is to detect multiple objects in a video sequence and maintain a consistent identity (ID) for each object across consecutive frames. A typical MOT pipeline includes:

1. **Object Detection** —— Use detectors such as YOLO to detect objects (such as pedestrians and vehicles) in each frame.
1. **State Prediction** —— Predict object motion between adjacent frames, typically using a Kalman filter.
1. **Data Association** —— Match current detections with existing tracks based on motion information, appearance features, or a combination of both.
1. **Track Management** —— Initialize new tracks, update existing tracks, and delete lost tracks.

This example supports four algorithms: **DeepSORT, ByteTrack, OCSort, and BoTSORT**. They reflect different design trade-offs in terms of accuracy, robustness, computational overhead, and reliance on appearance features.

## Algorithm Introduction

### DeepSORT

DeepSORT is an extension of the classic SORT (Simple Online and Realtime Tracking) algorithm. SORT relies solely on motion information (bounding-box geometry and Kalman filter predictions), whereas DeepSORT introduces **deep appearance features (ReID)**, significantly improving identity consistency in occlusion and re-identification scenarios.

**Core components**:

* **Motion Model**:

  * Constant-velocity Kalman filter
  * The state typically includes position, scale, aspect ratio, and their velocities

* **Appearance Model**:

  * Use a deep CNN to extract a feature embedding vector for each detected object
  * Features are typically L2-normalized vectors (such as 512-dimensional)

* **Data Association**:

  * First stage: Apply Mahalanobis distance gating using Kalman filter predictions
  * Second stage: Use the Hungarian algorithm to perform matching based on a combined cost:

    * Motion distance (Mahalanobis distance)
    * Appearance distance (cosine similarity)

* **Track Lifecycle**:

  * Track states include *Tentative*, *Confirmed*, and *Deleted*
  * A track is confirmed only after multiple consecutive successful matches

### ByteTrack

ByteTrack is a modern MOT algorithm designed to maximize tracking performance **without using appearance features**. Its core idea is: **Although low-confidence detections are often discarded, they still contain valuable motion information**. Traditional trackers generally use only high-confidence detections for association and ignore low-confidence detections. ByteTrack instead divides detections into:

* **High-score detections**: Used for reliable matching;
* **Low-score detections**: Used to recover potentially lost tracks;

Matching process:

1. **High-score matching stage**:

   * Match predicted tracks with high-confidence detections using IoU distance
   * Use the Hungarian algorithm to solve the matching

1. **Low-score matching stage**:

   * Further match unmatched tracks with low-confidence detections
   * Helps recover objects under occlusion or motion blur

1. **Track Management**:

   * New tracks are initialized only by high-score detections
   * Low-score detections are never used to create new tracks

The main characteristics of ByteTrack include:

* Pure motion modeling (Kalman filter + IoU matching)
* No ReID model required
* Extremely fast and easy to deploy

### OCSort

OCSort improves on SORT/ByteTrack-style trackers by optimizing for inaccurate Kalman filter motion predictions **during rapid motion or camera movement**. OCSort introduces **Observation-Centric Motion Modeling**, placing greater emphasis on recent observations rather than long-term velocity estimation.

Key techniques include:

* **Velocity estimation based on recent observations**, rather than relying entirely on Kalman states
* **Adaptive association strategies**, which are more robust under the following conditions:

  * Sudden acceleration
  * Camera shake or rapid panning

OCSort uses IoU matching similar to SORT/ByteTrack and introduces an orientation consistency constraint, focusing on geometric consistency rather than appearance features.

### BoTSORT

BoTSORT combines the advantages of **ByteTrack** and **DeepSORT**, with the goal of achieving stronger identity consistency while maintaining high speed. BoTSORT integrates:

* **ByteTrack-style detection association strategies** (high-score and low-score detections)
* **Optional appearance-based ReID features** (similar to DeepSORT)
* **Improved motion modeling compared with classic SORT**

Data association strategy:

1. **Primary association stage**:

   * Match high-confidence detections with tracks
   * The cost function may include:

     * IoU distance
     * Appearance distance (cosine distance), if ReID is enabled

1. **Secondary association stage**:

   * Use low-confidence detections to match remaining tracks
   * Helps reduce erroneous track deletions

### Comparison and Application Scenarios

| Algorithm | Uses ReID | Motion Model Focus | Complexity | Core Characteristics |
| --- | --- | --- | --- | --- |
| **DeepSORT** | Yes | Kalman filter + appearance features | High | Introduces deep appearance features (ReID), significantly improving identity consistency in occlusion and object re-identification scenarios, with strong ID stability. |
| **ByteTrack** | No | Kalman filter + IoU | Low | Fast and structurally simple. Maximizes tracking performance without using appearance features; uses not only high-confidence detections but also valid motion information in low-confidence detections to recover potentially lost tracks. |
| **OCSort** | No | Observation-centric motion model | Medium | Introduces **Observation-Centric** motion modeling, estimating velocity based on recent observations rather than relying entirely on Kalman predictions, providing greater stability under detection jitter and short-term loss. |
| **BoTSORT** | Yes | Kalman filter + IoU + ReID | High | Introduces camera motion compensation (CMC) and improved Kalman state modeling for more precise bounding-box localization; combines motion and appearance information through multi-stage matching and an IoU + ReID distance fusion strategy, delivering excellent performance in complex scenarios. |

K230 integrates these algorithms into the same type of application. There is no need to reconstruct the underlying code; simply switching the object detection model and adjusting tracking algorithm parameters enables rapid adaptation, accelerates development and deployment, and greatly reduces development costs.

## Compiling the Code

Return to the `RTOS` root directory and check the supported development boards:

```shell
make list-def
```

Switch to the development board you are using and compile:

```shell
make ***_defconfig

make -j
```

After the command finishes, the compiled image will be generated in the `output` directory.

### Deploying with the Firmware

In the SDK root directory, run `make menuconfig` and enable the following options in sequence:

`RT-Smart UserSpace Examples Configuration` → `Enable build ai examples` → `Enable Build MOT(Multi-Object Tracking) Programs` → `Botsort tracking algorithm`

![rtos_facedet_menuconfig](https://www.kendryte.com/api/post/attachment?id=849)

Save the configuration, run `make -j`, and then [flash the firmware](../../userguide/how_to_flash.md). In the development board's serial terminal, run:

```shell
cd /sdcard/app/examples/ai/multi_object_tracking/botsort_track_app
./run.sh
```

### Compiling and Deploying Separately

You can also run the following commands in the configured SDK root directory:

```bash
cd src/rtsmart/examples/ai/multi_object_tracking/botsort_track_app
./build_app.sh
```

Copy the entire generated `k230_bin` directory to the development board's `/sdcard/` directory. The script loads files through relative paths, so enter this directory in the serial terminal before running:

```shell
cd /sdcard/k230_bin
./run.sh
```

After the program starts, you should see the video output on the screen. The deployment result is shown below:

![multi_object_tracking](https://www.kendryte.com/api/post/attachment?id=851)

If you want to use an HDMI display, modify the source file `~/canmv_k230/src/rtsmart/examples/ai/multi_object_tracking/botsort_track_app/src/setting.h` and change:

```c
#define DISPLAY_TYPE 'st7701'
```

to:

```c
#define DISPLAY_TYPE 'lt9611'
```

Then rerun the application compilation process described above.
