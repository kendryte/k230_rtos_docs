# Audio Processing (AI/AO/AENC/ADEC) API Reference

## Overview

The audio module is a highly integrated module designed to meet the multimedia business requirements of the k230 platform. It consists of multiple collaborating submodules, including audio input (AI), audio output (AO), audio encoding (AENC), and audio decoding (ADEC), with a built-in audio codec. A loosely coupled architectural design is used between the submodules to enable efficient and stable data stream transmission.

### Detailed Submodule Functions

- **Audio Input Module (AI)**: This module offers flexible interface compatibility and supports two interface standards: I2S (Inter-IC Sound) and PDM (Pulse Density Modulation). In terms of data processing, it uses PDMA (Peripheral Direct Memory Access) technology for fast memory copying to ensure efficient audio data transmission. It can process input signals from different types of audio sources, including digital microphones using PDM or I2S interfaces and analog microphones connected through the I2S interface.

- **Built-in Audio Codec**: The module integrates one audio codec that not only performs basic audio signal conversion but also incorporates the software-implemented audio3a algorithm. The algorithm covers functions such as acoustic echo cancellation (AEC), automatic noise reduction (ANR), and automatic gain control (AGC), effectively improving audio quality and providing users with a clear, clean audio experience.

- **Audio Output Module (AO)**: It supports the I2S interface and likewise uses PDMA for memory copy operations. This module has broad device connectivity capabilities. It can connect to external digital speakers and directly output digital audio signals; it can also use the audio codec to convert digital audio signals into analog signals for output, thereby accommodating different types of audio playback devices.

- **Audio Encoding and Decoding Modules (AENC and ADEC)**: The audio codec modules (AENC/ADEC) provide standardized encoding and decoding capabilities for audio data processing. They natively support two mainstream audio formats, G711 and Opus, meeting audio encoding and decoding requirements in different scenarios while providing flexible extensibility to accommodate a diverse range of business application scenarios.
G711 is a classic general-purpose audio coding standard in the industry. It uses pulse-code modulation (PCM) for compression, featuring simple encoding and decoding algorithms, low processing latency, and strong compatibility. It is widely suitable for various basic audio communication, acquisition, and playback scenarios, offers high operational stability, and can be quickly integrated and used without complex configuration;
Opus is a new-generation open-source, high-efficiency audio coding format that balances low latency with a high compression ratio. It supports audio encoding from narrowband to full frequency band and maintains excellent audio quality even at low bitrates. It is also suitable for mid- to high-end application scenarios, such as real-time voice calls and audio stream transmission, that impose requirements on both latency and audio quality, offering outstanding flexibility and practicality.
The module design follows a scalable architecture and provides standardized, open extension interfaces. It supports users in registering custom external codecs according to business requirements, rapidly expanding codec capabilities to support more audio formats, breaking the limitations of native formats, fully meeting various differentiated and customized audio processing requirements, and adapting to a wider range of industry application scenarios.

### Application Scenarios

For example, in voice call scenarios, the audio module submodules work collaboratively to form a complete audio processing and transmission chain. The specific process is as follows:

1. **Audio Input Module (AI)**: This module is responsible for collecting local audio data. Signals from either digital microphones or analog audio codecs can be accurately captured. The audio input module also supports 3A processing (automatic gain control, acoustic echo cancellation, and noise suppression) to improve audio quality and ensure that the output audio signal is clear and clean.
1. **Audio Encoding Module (AENC)**: The collected audio data is encoded in the G711 format to reduce the data volume and facilitate efficient transmission over the network.
1. **Network Transmission**: The encoded audio data is sent over the network to the remote device.
1. **Audio Decoding Module (ADEC)**: After the remote device receives the encoded audio data, it transmits the data to the audio decoding module, which decodes the data and restores the original audio signal.
1. **Audio Output Module (AO)**: The decoded audio signal is played through the audio output module, enabling clear reproduction of the remote audio.

Through the operating mode described above, the audio module enables efficient and stable audio data processing and transmission in voice call services, providing users with a high-quality voice communication experience.

![img](https://download.kendryte.com/developer/pictures/b96e2ea6fe9536e76af33afe46b2069e.png)

### Feature Description

#### Audio Input Module (AI)

The core function of the audio input module (AI) is to configure and enable audio input devices and obtain audio frame data from them. This module supports two protocol interfaces, I2S and PDM, to meet different audio acquisition requirements.

##### I2S Audio Interface

- **Number of Channels**: Supports simultaneous acquisition of up to 2 stereo audio channels, enabling high-quality stereo audio acquisition.
- **Sampling Parameters**:
  - **Sampling Rate**: Supports 8kHz, 12kHz, 16kHz, 24kHz, 32kHz, 44.1kHz, 48kHz, 96kHz, and 192kHz. Users can select an appropriate sampling rate based on the actual application scenario.
  - **Sampling Precision**: Provides three options: 16bit, 24bit, and 32bit, suitable for scenarios with different audio quality requirements.
- **IO Configuration and Operating Mode**:
  - **IO Configuration**: Supports 2 groups of configurable input/output IO pins for transmitting I2S audio data.
  - **Operating Mode**: Supports full-duplex mode, allowing audio data input and output operations to be performed simultaneously.

##### PDM Audio Interface

- **Number of Channels**: Supports simultaneous acquisition of up to 8 mono audio channels, suitable for scenarios involving acquisition from multiple audio sources.
- **Sampling Parameters**:
  - **Bit Width and Sampling Clock Frequency**: Supports PDM audio input with a 1bit bit width and sampling clock frequencies of 0.256MHz, 0.384MHz, 0.512MHz, 0.768MHz, 1.024MHz, 1.4112MHz, 1.536MHz, 2.048MHz, 2.8224MHz, 3.072MHz, 4.096MHz, 5.6448MHz, 6.144MHz, 12.288MHz, and 24.576MHz. The supported PCM audio input sampling rates are 8kHz, 12kHz, 16kHz, 24kHz, 32kHz, 44.1kHz, 48kHz, 96kHz, and 192kHz.
  - **PCM Audio Sampling Rate**: Supports 8kHz, 12kHz, 16kHz, 24kHz, 32kHz, 44.1kHz, 48kHz, 96kHz, and 192kHz.
  - **Sampling Precision**: Supports three sampling precisions: 16bit, 24bit, and 32bit.
  - **Oversampling Ratio**: Supports 128x, 64x, and 32x oversampling to improve audio resolution and signal-to-noise ratio.
- **IO Configuration and Channel Mode**:
  - **Number of IOs**: Supports 1 - 4 IO pins for inputting PDM audio data.
  - **Channel Mode**: Supports 1 - 8 PDM channels, including PDM left/right single-channel mode and dual-channel mode.

#### Audio Output Module (AO)

The main function of the Audio Output Module (AO) is to enable audio output devices and send audio frame data to the corresponding output channels. This module supports only the I2S protocol interface.

##### I2S Audio Interface

- **Number of Channels**: Supports simultaneous output of up to 2 stereo audio streams, enabling high-quality stereo audio output.
- **Sampling Parameters**:
  - **Sampling Rate**: Supports 8kHz, 12kHz, 16kHz, 24kHz, 32kHz, 44.1kHz, 48kHz, 96kHz, and 192kHz, ensuring compatibility between the sampling rates of input and output audio data.
  - **Sampling Precision**: Supports three sampling precisions: 16bit, 24bit, and 32bit, ensuring the integrity and consistency of audio data.
- **IO Configuration and Operating Modes**:
  - **IO Configuration**: Supports 2 groups of configurable input/output IO pins for transmitting I2S audio data.
  - **Operating Mode**: Supports full-duplex mode, allowing audio data input and output operations to be performed simultaneously.

#### Audio Link

##### Audio Signal Conversion Fundamentals

The audio codec plays a key role in the audio link, and the K230 has one built-in audio codec. After an analog microphone receives an audio signal, the audio codec converts these analog signals into pulse-code modulation (PCM) data in I2S format and then inputs them to the audio module's I2S interface. Conversely, when the I2S interface outputs PCM data, the audio codec converts it back into an analog signal and outputs it. In this mode, data transmission always uses the I2S sdi0 and sdo0 interfaces, without using the digital IO interface.

##### I2S Interface Connection Methods

The I2S interface is highly flexible. It can connect directly to an off-chip digital microphone for audio signal acquisition, or connect to a power amplifier (PA) to amplify and output the processed audio signal. The I2S interface provides two groups of options: sdi0 and sdo0, and sdi1 and sdo1. Users can select the appropriate interface group according to actual hardware connection requirements and the system design plan.

##### PDM Microphone Input Method

For off-chip pulse density modulation (PDM) microphones, the audio module provides up to 4 input data interfaces and can simultaneously input up to 8 channels of PDM data, meeting the requirements for multichannel audio acquisition.

##### Available Audio Link Options

To meet the needs of different users, the system provides several audio link options:

- **Option 1: 3 PDM input groups + 1 I2S input group + 2 I2S output groups**
  - 3 PDM input channels can connect to multiple PDM microphones for audio acquisition.
  - 1 I2S input channel can use the built-in audio codec or connect to an off-chip I2S device.
  - 2 I2S output channels are used to output the processed audio signal.

- **Option 2: 4 PDM input groups + 2 I2S output groups**
  - 4 PDM input channels can connect to more PDM microphones for audio acquisition.
  - 2 I2S output channels are used to output the processed audio signal.

- **Option 3: 2 I2S input groups + 2 PDM input groups + 2 I2S output groups**
  - 2 I2S input channels and 2 PDM input channels can simultaneously connect to different types of audio input devices.
  - 2 I2S output channels are used to output the processed audio signal.

##### Hardware Usage Instructions

The K230 board is equipped with an onboard microphone and a 3.5mm headphone jack. Users can use the built-in audio codec to test the input and output functions of one group of I2S audio and the related audio codec functions. If richer audio input and output functions are needed, such as input and output for 2 groups of I2S audio and input for 4 groups of PDM audio, users must independently design and build an audio daughterboard.

## API Reference

### Audio Input

This functional module provides the following APIs:

- [kd_mpi_ai_set_pub_attr](#kd_mpi_ai_set_pub_attr)
- [kd_mpi_ai_get_pub_attr](#kd_mpi_ai_get_pub_attr)
- [kd_mpi_ai_enable](#kd_mpi_ai_enable)
- [kd_mpi_ai_disable](#kd_mpi_ai_disable)
- [kd_mpi_ai_enable_chn](#kd_mpi_ai_enable_chn)
- [kd_mpi_ai_disable_chn](#kd_mpi_ai_disable_chn)
- [kd_mpi_ai_get_frame](#kd_mpi_ai_get_frame)
- [kd_mpi_ai_release_frame](#kd_mpi_ai_release_frame)
- [kd_mpi_ai_set_vqe_attr](#kd_mpi_ai_set_vqe_attr)
- [kd_mpi_ai_get_vqe_attr](#kd_mpi_ai_get_vqe_attr)

#### kd_mpi_ai_set_pub_attr

**Description**

Sets the attributes of the AI device.

**Syntax**

```c
k_s32 kd_mpi_ai_set_pub_attr(k_audio_dev ai_dev, const k_aio_dev_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ai_dev | Audio device number. | Input |
| attr | Pointer to the AI device attributes. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure. For the value, refer to the error codes |

**Requirements**

- Header file: `mpi_ai_api.h`
- Library file: `libai.a`

**Example**

```c
k_aio_dev_attr aio_dev_attr;
memset(&aio_dev_attr,0,sizeof(aio_dev_attr));
aio_dev_attr.audio_type = KD_AUDIO_INPUT_TYPE_I2S;
aio_dev_attr.kd_audio_attr.i2s_attr.sample_rate = 44100;
aio_dev_attr.kd_audio_attr.i2s_attr.bit_width = KD_AUDIO_BIT_WIDTH_16
aio_dev_attr.kd_audio_attr.i2s_attr.chn_cnt = 2;
aio_dev_attr.kd_audio_attr.i2s_attr.i2s_mode = K_STANDARD_MODE;
aio_dev_attr.kd_audio_attr.i2s_attr.frame_num = 25;
aio_dev_attr.kd_audio_attr.i2s_attr.point_num_per_frame = 44100/25;
aio_dev_attr.kd_audio_attr.i2s_attr.i2s_type = K_AIO_I2STYPE_INNERCODEC;
if (K_SUCCESS != kd_mpi_ai_set_pub_attr(0, &aio_dev_attr))
{
printf("kd_mpi_ai_set_pub_attr failed\n");
return K_FAILED;
}
if (K_SUCCESS != kd_mpi_ai_enable(0))
{
printf("kd_mpi_ai_set_pub_attr failed\n");
return K_FAILED;
}
if (K_SUCCESS != kd_mpi_ai_enable_chn(0, 0))
{
printf("kd_mpi_ai_set_pub_attr failed\n");
return K_FAILED;
}
```

#### kd_mpi_ai_get_pub_attr

**Description**

Gets the attributes of the AI device.

**Syntax**

```c
k_s32 kd_mpi_ai_get_pub_attr(k_audio_dev ai_dev, k_aio_dev_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ai_dev | Audio device number. | Input |
| attr | Pointer to the AI device attributes. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure. For the value, refer to the error codes |

**Requirements**

- Header file: `mpi_ai_api.h`
- Library file: `libai.a`

#### kd_mpi_ai_enable

**Description**

Enables the AI device.

**Syntax**

```c
k_s32 kd_mpi_ai_enable(k_audio_dev ai_dev);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ai_dev | Audio device number. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure. For the value, refer to the error codes |

**Requirements**

- Header file: `mpi_ai_api.h`
- Library file: `libai.a`

#### kd_mpi_ai_disable

**Description**

Disables the AI device.

**Syntax**

```c
k_s32 kd_mpi_ai_disable(k_audio_dev ai_dev);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ai_dev | Audio device number. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure. For the value, refer to the error codes |

**Requirements**

- Header file: `mpi_ai_api.h`
- Library file: `libai.a`

#### kd_mpi_ai_enable_chn

**Description**

Enables the AI channel.

**Syntax**

```c
k_s32 kd_mpi_ai_enable_chn(k_audio_dev ai_dev, k_ai_chn ai_chn);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ai_dev | Audio device number. | Input |
| ai_chn | Audio channel number. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure. For the value, refer to the error codes |

**Requirements**

- Header file: `mpi_ai_api.h`
- Library file: `libai.a`

#### kd_mpi_ai_disable_chn

**Description**

Disables the AI channel.

**Syntax**

```c
k_s32 kd_mpi_ai_disable_chn(k_audio_dev ai_dev, k_ai_chn ai_chn);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ai_dev | Audio device number. | Input |
| ai_chn | Audio channel number. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure. For the value, refer to the error codes |

**Requirements**

- Header file: `mpi_ai_api.h`
- Library file: `libai.a`

#### kd_mpi_ai_get_frame

**Description**

Gets an audio frame.

**Syntax**

```c
k_s32 kd_mpi_ai_get_frame(k_audio_dev ai_dev, k_ai_chn ai_chn, k_audio_frame *frame, k_u32 milli_sec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ai_dev | Audio device number. | Input |
| ai_chn | Audio channel number. | Input |
| frame | Audio frame data. | Output |
| milli_sec | Timeout for obtaining data. -1 indicates blocking mode, where the call waits continuously when there is no data; 0 indicates non-blocking mode, where an error is returned when there is no data; >0 indicates blocking for milli_sec milliseconds, with an error returned on timeout. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure. For the value, refer to the error codes |

**Requirements**

- Header file: `mpi_ai_api.h`
- Library file: `libai.a`

**Notes**

- The value of milli_sec must be greater than or equal to -1. When it equals -1, data is obtained in blocking mode; when it equals 0, data is obtained in non

blocking mode; when it is greater than 0, the call blocks for milli_sec milliseconds and returns a timeout error if no data is available.

- Before obtaining audio frame data, the corresponding AI channel must be enabled.

**Example**

```c
k_audio_frame audio_frame;
while(true)
{
//get frame
if (K_SUCCESS != kd_mpi_ai_get_frame(dev_num, channel, &audio_frame, 1000))
{
printf("=========kd_mpi_ai_get_frame timeout\n");
continue ;
}
//process frame
process_frame(&audio_frame);
//release frame
kd_mpi_ai_release_frame(dev_num, channel, &audio_frame);
}
```

#### kd_mpi_ai_release_frame

**Description**

Releases an audio frame.

**Syntax**

```c
k_s32 kd_mpi_ai_release_frame(k_audio_dev ai_dev, k_ai_chn ai_chn, const k_audio_frame *frame);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ai_dev | Audio device number. | Input |
| ai_chn | Audio channel number. | Input |
| frame | Audio frame data. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure. For the value, refer to the error codes |

**Requirements**

- Header file: `mpi_ai_api.h`
- Library file: `libai.a`

#### kd_mpi_ai_set_vqe_attr

**Description**

Sets the attributes related to the voice quality enhancement feature of the AI.

**Syntax**

```c
k_s32 kd_mpi_ai_set_vqe_attr(k_audio_dev ai_dev, k_ai_chn ai_chn, const k_ai_vqe_enable vqe_enable);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ai_dev | Audio device number. | Input |
| ai_chn | Audio channel number. | Input |
| vqe_enable | Voice quality enhancement enable flag. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure. For the value, refer to the error codes |

**Requirements**

- Header file: `mpi_ai_api.h`

Library file: libai.a

**Notes**

The sampling precision supported by audio 3a is 16bit, and agc supports only 8k/16k/32k/48k.

#### kd_mpi_ai_get_vqe_attr

**Description**

Gets the attributes related to the voice quality enhancement feature of the AI.

**Syntax**

```c
k_s32 kd_mpi_ai_get_vqe_attr(k_audio_dev ai_dev, k_ai_chn ai_chn, k_ai_vqe_enable *vqe_enable);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ai_dev | Audio device number. | Input |
| ai_chn | Audio channel number. | Input |
| vqe_enable | Pointer to the voice quality enhancement enable flag. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure. For the value, refer to the error codes |

**Requirements**

- Header file: `mpi_ai_api.h`
- Library file: `libai.a`

#### AI Channel Parameters, File Descriptors, and Pitch Shifting

**Description**

Sets/reads AI channel parameters, obtains file descriptors, and provides echo reference frames and pitch shifting control.

**Syntax**

```c
k_s32 kd_mpi_ai_set_chn_param(k_audio_dev ai_dev, k_ai_chn ai_chn,
                            const k_ai_chn_param *chn_param);
k_s32 kd_mpi_ai_get_chn_param(k_audio_dev ai_dev, k_ai_chn ai_chn,
                            k_ai_chn_param *chn_param);
k_s32 kd_mpi_ai_get_fd(k_audio_dev ai_dev, k_ai_chn ai_chn);
k_s32 kd_mpi_ai_send_far_echo_frame(k_audio_dev ai_dev, k_ai_chn ai_chn,
                                  const k_audio_frame *frame, k_s32 milli_sec);
k_s32 kd_mpi_ai_set_pitch_shift_attr(k_audio_dev ai_dev, k_ai_chn ai_chn,
                                   const k_ai_chn_pitch_shift_param *param);
k_s32 kd_mpi_ai_get_pitch_shift_attr(k_audio_dev ai_dev, k_ai_chn ai_chn,
                                   k_ai_chn_pitch_shift_param *param);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ai_dev, ai_chn | Audio device number and channel number. | Input |
| chn_param | Channel parameters. `usr_frame_depth` specifies the user frame depth; it is an input when setting and an output when reading. | Input/Output |
| frame, milli_sec | Far-end reference audio frame and wait time in milliseconds. | Input |
| param | Pitch shift parameters. `semitones` specifies the number of semitones, with a range of `[-12, 12]`. | Input/Output |

**Return Value**

`get_fd()` returns a non-negative file descriptor on success and a negative value on failure; the other APIs return `0` on success and non-`0` on failure.

**Requirements**

- Header file: `mpi_ai_api.h`
- Library file: `libai.a`

### Audio Output

This functional module provides the following APIs:

- [kd_mpi_ao_set_pub_attr](#kd_mpi_ao_set_pub_attr)
- [kd_mpi_ao_get_pub_attr](#kd_mpi_ai_get_pub_attr)
- [kd_mpi_ao_enable](#kd_mpi_ao_enable)
- [kd_mpi_ao_disable](#kd_mpi_ao_disable)
- [kd_mpi_ao_enable_chn](#kd_mpi_ao_enable_chn)
- [kd_mpi_ao_disable_chn](#kd_mpi_ao_disable_chn)
- [kd_mpi_ao_send_frame](#kd_mpi_ao_send_frame)
- [kd_mpi_ao_get_play_pts](#kd_mpi_ao_get_play_pts)

#### kd_mpi_ao_set_pub_attr

**Description**

Sets the AO device attributes.

**Syntax**

```c
k_s32 kd_mpi_ao_set_pub_attr(k_audio_dev ao_dev, const k_aio_dev_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ao_dev | Audio device number. | Input |
| attr | Pointer to the AO device attributes. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes. |

**Requirements**

- Header file: `mpi_ao_api.h`
- Library file: `libao.a`

**Example**

```c
k_aio_dev_attr ao_dev_attr;
memset(&ao_dev_attr,0,sizeof(ao_dev_attr));
ao_dev_attr.audio_type = KD_AUDIO_OUTPUT_TYPE_I2S;
ao_dev_attr.kd_audio_attr.i2s_attr.sample_rate = 48000;
ao_dev_attr.kd_audio_attr.i2s_attr.bit_width = KD_AUDIO_BIT_WIDTH_24;
ao_dev_attr.kd_audio_attr.i2s_attr.chn_cnt = 2;
ao_dev_attr.kd_audio_attr.i2s_attr.i2s_mode = K_RIGHT_JUSTIFYING_MODE;
ao_dev_attr.kd_audio_attr.i2s_attr.frame_num = 15;
ao_dev_attr.kd_audio_attr.i2s_attr.point_num_per_frame = 48000/25;
ao_dev_attr.kd_audio_attr.i2s_attr.i2s_type = K_AIO_I2STYPE_EXTERN;
if (K_SUCCESS != kd_mpi_ao_set_pub_attr(0, &ao_dev_attr))
{
printf("kd_mpi_ao_set_pub_attr failed\n");
return K_FAILED;
}

if (K_SUCCESS != kd_mpi_ai_enable(0))
{
printf("kd_mpi_ai_enable failed\n");
return K_FAILED;
}

if (K_SUCCESS != kd_mpi_ai_enable_chn(0,1))
{
printf("kd_mpi_ai_enable_chn failed\n");
return K_FAILED;
}
```

#### kd_mpi_ao_get_pub_attr

**Description**

Gets the AO device attributes.

**Syntax**

```c
k_s32 kd_mpi_ao_get_pub_attr(k_audio_dev ao_dev, k_aio_dev_attr *attr);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ao_dev | Audio device number. | Input |
| attr | Pointer to the AO device attributes. | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes. |

**Requirements**

- Header file: `mpi_ao_api.h`
- Library file: `libao.a`

#### kd_mpi_ao_enable

**Description**

Enables the ao device.

**Syntax**

```c
k_s32 kd_mpi_ao_enable(k_audio_dev ao_dev);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ao_dev | Audio device number. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes. |

**Requirements**

- Header file: `mpi_ao_api.h`
- Library file: `libao.a`

#### kd_mpi_ao_disable

**Description**

Disables the ao device.

**Syntax**

```c
k_s32 kd_mpi_ao_disable(k_audio_dev ao_dev);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ao_dev | Audio device number. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes. |

**Requirements**

- Header file: `mpi_ao_api.h`
- Library file: `libao.a`

#### kd_mpi_ao_enable_chn

**Description**

Enables the ao channel.

**Syntax**

```c
k_s32 kd_mpi_ao_enable_chn(k_audio_dev ao_dev, k_ao_chn ao_chn);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ao_dev | Audio device number. | Input |
| ao_chn | Audio channel number. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes. |

**Requirements**

- Header file: `mpi_ao_api.h`
- Library file: `libao.a`

#### kd_mpi_ao_disable_chn

**Description**

Disables the ao channel.

**Syntax**

```c
k_s32 kd_mpi_ao_disable_chn(k_audio_dev ao_dev, k_ao_chn ao_chn);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ao_dev | Audio device number. | Input |
| ao_chn | Audio channel number. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes. |

**Requirements**

- Header file: `mpi_ao_api.h`
- Library file: `libao.a`

#### kd_mpi_ao_send_frame

**Description**

Sends ao frame data.

**Syntax**

```c
k_s32 kd_mpi_ao_send_frame(k_audio_dev ao_dev, k_ao_chn ao_chn, const k_audio_frame *frame, k_s32 milli_sec);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| ao_dev | Audio device number. | Input |
| ao_chn | Audio channel number. | Input |
| frame | Pointer to the audio frame data. | Input |
| milli_sec | Timeout for sending data. -1 indicates blocking mode and waits continuously when there is no data; 0 indicates non-blocking mode and returns an error when there is no data; >0 indicates blocking for milli_sec milliseconds and returns a timeout error if no data is available. | Input |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes. |

**Requirements**

- Header file: `mpi_ai_api.h`
- Library file: `libai.a`

**Notes**

- The value of milli_sec must be greater than or equal to -1. When it equals -1, blocking mode is used to obtain data; when it equals 0, non-blocking mode is used to obtain data; when it is greater than 0, it blocks for milli_sec milliseconds and returns a timeout error if no data is available.

- Before sending audio frame data, the corresponding AO channel must be enabled.

**Example**

```c
k_audio_frame audio_frame;
k_s32 ret = 0;
while (true)
{
//get ai frame
ret = kd_mpi_ai_get_frame(0, 0, &audio_frame, 1000);
if (K_SUCCESS != ret)
{
printf("=========kd_mpi_ai_get_frame timeout\n");
continue ;
}
//send ai frame to ao
ret = kd_mpi_ao_send_frame(0, 1, &audio_frame, 0);
if (K_SUCCESS != ret)
{
printf("=======kd_mpi_ao_send_frame failed\n");
}
//release ai frame
kd_mpi_ai_release_frame(0, 0, &audio_frame);
}
```

#### kd_mpi_ao_get_play_pts

**Description**

Gets the AO playback clock (microseconds) without specifying a channel. `avsync` is enabled when setting the output device attributes. When submitting an audio frame, set a non-zero `seq` and fill in `time_stamp` with the millisecond timestamp. The playback clock becomes valid only after the hardware starts playing a frame with a timestamp.

**Syntax**

```c
k_s32 kd_mpi_ao_get_play_pts(k_u64 *pts);
```

**Parameters**

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| `pts` | Pointer for storing the playback PTS (unit: microseconds). | Output |

**Return Value**

| Return Value | Description |
| --- | --- |
| 0 | Success |
| `K_ERR_AO_NOTREADY` | The pointer is null, the device is unavailable, or the playback clock is not yet ready |
| Other non-zero values | Failure. For the specific value, see the error codes. |

**Dependencies**

- Header file: `mpi_ao_api.h`
- Library file: `libao.a`

### Audio Encoding

Audio encoding primarily provides functions for creating encoding channels, sending audio frames for encoding, and obtaining encoded bitstreams. The audio encoding module provides g711a/u and opus encoding and currently supports only 16-bit sampling precision.

This functional module provides the following APIs:

- [kd_mpi_aenc_register_encoder](#kd_mpi_aenc_register_encoder): Register an encoder.
- [kd_mpi_aenc_unregister_encoder](#kd_mpi_aenc_unregister_encoder): Unregister an encoder.
- [kd_mpi_aenc_create_chn](#kd_mpi_aenc_create_chn): Create an encoding channel
- [kd_mpi_aenc_destroy_chn](#kd_mpi_aenc_destroy_chn): Destroy an encoding channel
- [kd_mpi_aenc_send_frame](#kd_mpi_aenc_send_frame): Send an audio frame for encoding
- [kd_mpi_aenc_get_stream](#kd_mpi_aenc_get_stream): Obtain the encoded bitstream
- [kd_mpi_aenc_release_stream](#kd_mpi_aenc_release_stream): Release the encoded bitstream

#### kd_mpi_aenc_register_encoder

- 【Description】

Register an encoder.

- 【Syntax】

k_s32 kd_mpi_aenc_register_encoder(k_s32 \*handle, const [k_aenc_encoder](#k_aenc_encoder) \*encoder);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| handle | Registration handle. | Output |
| encoder | Encoder attribute structure. | Input |

- 【Description】

The user passes an encoder attribute structure to register an encoder with the AENC module, and a registration

handle is returned. The user can ultimately use the registration handle to unregister the encoder.

The AENC module supports registering a maximum of 20 encoders and has already registered the G711.a, G711.u, and opus encoders.

Registering encoders of the same encoding protocol is not allowed. For example, if a G711 encoder has already been registered, registering another G711 encoder is not allowed.

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details. |

**Requirements**

- Header file: `mpi_aenc_api.h`
- Library file: `libaenc.a`

#### kd_mpi_aenc_unregister_encoder

- 【Description】

Unregister an encoder.

- 【Syntax】

k_s32 kd_mpi_aenc_unregister_encoder(k_s32 handle);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| handle | Unregistration handle. | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details. |

**Requirements**

- Header file: `mpi_aenc_api.h`
- Library file: `libaenc.a`

#### kd_mpi_aenc_create_chn

- 【Description】

Create an audio encoding channel.

- 【Syntax】

k_s32 kd_mpi_aenc_create_chn([k_aenc_chn](#k_aenc_chn) aenc_chn, const [k_aenc_chn_attr](#k_aenc_chn_attr) \*attr);

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| aenc_chn | Channel number. Value range: [0, [AENC_MAX_CHN_NUM](#aenc_max_chn_nums)). | Input |
| attr | Pointer to the audio encoding channel attributes. | Input |

- 【Description】

The buffer size is measured in frames. Its value range is [2, [K_MAX_AUDIO_FRAME_NUM](#k_max_audio_frame_num)], and a value of 10 or more is recommended. A buffer configuration that is too small may cause frame loss and other abnormalities. Each encoding channel configures its queue size according to the buffer size to cache encoded frame data.

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details. |

**Requirements**

- Header file: `mpi_aenc_api.h`
- Library file: `libaenc.a`

#### kd_mpi_aenc_destroy_chn

- 【Description】

Destroy an audio encoding channel.

- 【Syntax】

k_s32 kd_mpi_aenc_destroy_chn([k_aenc_chn](#k_aenc_chn) aenc_chn);

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| aenc_chn | Channel number. Value range: [0, [AENC_MAX_CHN_NUM](#aenc_max_chn_nums)). | Input |

- 【Description】

None

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details. |

**Requirements**

- Header file: `mpi_aenc_api.h`
- Library file: `libaenc.a`

#### kd_mpi_aenc_send_frame

- 【Description】

Send an audio frame for encoding.

- 【Syntax】

k_s32 kd_mpi_aenc_send_frame([k_aenc_chn](#k_aenc_chn) aenc_chn,const [k_audio_frame](#k_audio_frame) \*frame);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| aenc_chn | Channel number. Value range: [0, AENC_MAX_CHN_NUM). Input | Input |
| frame | Pointer to the audio frame structure. | Input |

- 【Description】

The audio encoding bitstream sending interface is non-blocking. If the audio bitstream buffer is full, failure is returned immediately. This interface is used to actively send audio frames for encoding by the user. If the AENC channel has already been bound to AI through the system binding interface, this interface does not need to be called and is not recommended. Before sending an audio frame for encoding through this interface, the corresponding encoding channel must be created.

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details. |

**Requirements**

- Header file: `mpi_aenc_api.h`
- Library file: `libaenc.a`

#### kd_mpi_aenc_get_stream

- 【Description】

Obtain the encoded audio bitstream.

- 【Syntax】

k_s32 kd_mpi_aenc_get_stream([k_aenc_chn](#k_aenc_chn) aenc_chn, [k_audio_stream](#k_audio_stream) \*stream, k_s32 milli_sec);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| aenc_chn | Channel number. Value range: [0, AENC_MAX_CHN_NUM). | Input |
| stream | Obtained audio bitstream. | Output |
| milli_sec | Data acquisition timeout. -1 indicates blocking mode and waits continuously when there is no data; 0 indicates non-blocking mode and returns an error when there is no data; \>0 indicates blocking for s32MilliSec milliseconds and returns an error upon timeout. | Input |

- 【Description】

A channel must be created before the bitstream can be obtained. Otherwise, failure is returned directly. If the channel is destroyed while the bitstream is being obtained, failure is returned immediately.

The value of s32MilliSec must be greater than or equal to -1. A value of -1 indicates blocking mode for data acquisition, and a value of

0 indicates non-blocking mode for data acquisition. When the value is greater than 0, the call blocks for s32MilliSec milliseconds and returns a timeout error if no data is available.

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details. |

**Requirements**

- Header file: `mpi_aenc_api.h`
- Library file: `libaenc.a`

#### kd_mpi_aenc_release_stream

- 【Description】

Release the encoded audio bitstream.

- 【Syntax】

k_s32 kd_mpi_aenc_release_stream([k_aenc_chn](#k_aenc_chn) aenc_chn, const [k_audio_stream](#k_audio_stream) \*stream);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| aenc_chn | Channel number. Value range: [0, AENC_MAX_CHN_NUM). | Input |
| stream | Obtained audio bitstream. | Output |

- 【Description】

None

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. See the error codes for details. |

**Requirements**

- Header file: `mpi_aenc_api.h`
- Library file: `libaenc.a`

### Audio Decoding

Audio decoding mainly implements the creation of decoding channels, sending audio streams for decoding, and obtaining decoded audio frames.

The audio codec module provides g711a/u and opus decoding, and currently supports 16-bit sampling precision.

This functional module provides the following APIs:

- [kd_mpi_adec_register_decoder](#kd_mpi_adec_register_decoder): Register a decoder
- [kd_mpi_adec_unregister_decoder](#kd_mpi_adec_unregister_decoder): Unregister a decoder
- [kd_mpi_adec_create_chn](#kd_mpi_adec_create_chn): Create an audio decoding channel
- [kd_mpi_adec_destroy_chn](#kd_mpi_adec_destroy_chn): Destroy an audio decoding channel
- [kd_mpi_adec_send_stream](#kd_mpi_adec_send_stream): Send an audio stream to an audio decoding channel
- [kd_mpi_adec_clr_chn_buf](#kd_mpi_adec_clr_chn_buf): Clear the current audio data buffer in an ADEC channel.
- [kd_mpi_adec_get_frame](#kd_mpi_adec_get_frame): Obtain audio decoding frame data
- [kd_mpi_adec_release_frame](#kd_mpi_adec_release_frame): Release audio decoding frame data

#### kd_mpi_adec_register_decoder

- 【Description】

Register a decoder.

- 【Syntax】

k_s32 kd_mpi_adec_register_decoder(k_s32 \*handle, const [k_adec_decoder](#k_adec_decoder) \*decoder);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| handle | Registration handle. | Output |
| decoder | Decoder attribute structure. | Input |

- 【Notes】

The user registers a decoder with the ADEC module by passing in a decoder attribute structure and receives a registration handle. The user can finally unregister the decoder through the registration handle. The ADEC module can register a maximum of 20 decoders and has already registered the G711a, G711u, and opus decoders. Registering decoders of the same decoding protocol is not allowed. For example, if a G711 decoder has already been registered, registering another G711 decoder is not allowed.

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes |

**Requirements**

Header file: mpi_adec_api.h

Library file: libadec.a

#### kd_mpi_adec_unregister_decoder

- 【Description】

Unregister a decoder.

- 【Syntax】

k_s32 kd_mpi_adec_unregister_decoder(k_s32 handle);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| handle | Unregistration handle. | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes |

- 【Requirements】
- Header file: mpi_adec_api.h
- Library file: libadec.a

#### kd_mpi_adec_create_chn

- 【Description】

Create an audio decoding channel.

- 【Syntax】

k_s32 kd_mpi_adec_create_chn([k_adec_chn](#k_adec_chn) adec_chn, const [k_adec_chn_attr](#k_adec_chn_attr) \*attr);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| adec_chn | Channel number. Value range: [0, [ADEC_MAX_CHN_NUM](#adec_max_chn_nums)). | Input |
| attr | Channel attribute pointer. | Input |

- 【Notes】

The protocol type specifies the decoding protocol for the channel. Currently, G711 and opus are supported. Some audio decoding attributes must match the output device attributes, such as the sampling rate, frame length (number of sampling points per frame), etc. The buffer size is measured in frames. The value range is [2, [K_MAX_AUDIO_FRAME_NUM](#k_max_audio_frame_num)). It is recommended to configure it to 10 or more, because an excessively small buffer configuration may cause frame loss and other exceptions. This interface can only be used before the channel is created (or after it is destroyed). If the channel has already been created, it returns the error indicating that the channel has already been created.

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes |

**Requirements**

Header file: mpi_adec_api.h

Library file: libadec.a

#### kd_mpi_adec_destroy_chn

- 【Description】

Destroy an audio decoding channel.

- 【Syntax】

k_s32 kd_mpi_adec_destroy_chn([k_adec_chn](#k_adec_chn) adec_chn);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| adec_chn | Channel number. Value range: [0, [ADEC_MAX_CHN_NUM](#adec_max_chn_nums)). | Input |

- 【Notes】

None

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes |

- 【Requirements】
- Header file: mpi_adec_api.h
- Library file: libadec.a

#### kd_mpi_adec_send_stream

- 【Description】

Send an audio stream to an audio decoding channel.

- 【Syntax】

k_s32 kd_mpi_adec_send_stream(k_adec_chn adec_chn,const k_audio_stream \*stream,k_bool block);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| adec_chn | Channel number. Value range: [0, [ADEC_MAX_CHN_NUM](#adec_max_chn_nums)). | Input |
| stream | Audio stream. | Input |
| block | Blocking flag. HI_TRUE: Blocking. HI_FALSE: Non-blocking. | Input |

- 【Notes】

When sending data, the channel must have been created. Otherwise, failure is returned directly. If the channel is destroyed while data is being sent, failure is returned immediately. Streams can be sent in either blocking or non-blocking mode. When sending a stream in blocking mode, if the Buffer used to cache decoded audio frames is full, this interface call is blocked until the decoded audio frame data is removed or the ADEC channel is destroyed.

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes |

- 【Requirements】

Header file: mpi_adec_api.h

Library file: libadec.a

#### kd_mpi_adec_clr_chn_buf

- 【Description】

Clear the current audio data buffer in the ADEC channel.

- 【Syntax】

k_s32 kd_mpi_adec_clr_chn_buf([k_adec_chn](#k_adec_chn) adec_chn);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| adec_chn | Channel number. Value range: [0, [ADEC_MAX_CHN_NUM](#adec_max_chn_nums)). | Input |

- 【Notes】

The decoding channel must have been created. If the channel has not been created, the error code indicating that the channel does not exist is returned.

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes |

- 【Requirements】

Header file: mpi_adec_api.h

Library file: libadec.a

#### kd_mpi_adec_get_frame

- 【Description】

Obtain audio decoding frame data.

- 【Syntax】

k_s32 kd_mpi_adec_get_frame([k_adec_chn](#k_adec_chn) adec_chn, [k_audio_frame](#k_audio_frame) \*frame, k_s32 milli_sec);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| adec_chn | Audio decoding channel. | Input |
| frame_info | Audio frame data structure  Output | Output |
| block | Whether to obtain in blocking mode | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes |

- 【Requirements】

Header file: mpi_adec_api.h

Library file: libadec.a

#### kd_mpi_adec_release_frame

- 【Description】

Release the obtained audio decoding frame data.

- 【Syntax】

k_s32 kd_mpi_adec_release_frame([k_adec_chn](#k_aenc_chn) adec_chn, const [k_audio_frame](#k_audio_frame) \*frame);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| adec_chn | Audio decoding channel. | Input |
| frame_info | Audio frame data structure  Output | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-zero | Failure. For the value, see the error codes |

- 【Requirements】

Header file: mpi_adec_api.h

Library file: libadec.a

### Built-in Audio Codec

The built-in Audio Codec primarily provides operations on hardware devices through ioctl. Among the provided ioctl cmds, some

cmds do not need to be called by the user and can directly use the default values from when the module is loaded. The ioctl calls implement reading from and writing to the built-in Audio Codec registers.

In the current version, control operations for the audio codec mainly include: adc digital and analog volume, dac digital/analog volume, and adc/dac mute control. Operations such as the sampling rate, sampling precision, and i2s alignment mode are automatically completed by the kernel through the ai and ao API calls (the kernel code automatically implements operations on the codec hardware device), and ioctl interfaces are no longer provided for control.

Built-in Audio Codec standard function cmds:

- [k_acodec_set_gain_micl](#k_acodec_set_gain_micl): Left-channel input analog gain control
- [k_acodec_set_gain_micr](#k_acodec_set_gain_micr): Right-channel input analog gain control
- [k_acodec_set_adcl_volume](#k_acodec_set_adcl_volume): Left-channel input digital volume control
- [k_acodec_set_adcr_volume](#k_acodec_set_adcr_volume): Right-channel input digital volume control
- [k_acodec_set_alc_gain_micl](#k_acodec_set_alc_gain_micl): alc left-channel input analog gain control
- [k_acodec_set_alc_gain_micr](#k_acodec_set_alc_gain_micr): alc right-channel input analog gain control
- [k_acodec_set_gain_hpoutl](#k_acodec_set_gain_hpoutl): Left-channel output analog volume control
- [k_acodec_set_gain_hpoutr](#k_acodec_set_gain_hpoutr): Right-channel output analog volume control
- [k_acodec_set_dacl_volume](#k_acodec_set_dacl_volume): Left-channel output digital volume control
- [k_acodec_set_dacr_volume](#k_acodec_set_dacr_volume): Right-channel output digital volume control
- [k_acodec_set_micl_mute](#k_acodec_set_micl_mute): Left-channel input mute control
- [k_acodec_set_micr_mute](#k_acodec_set_micr_mute): Right-channel input mute control
- [k_acodec_set_dacl_mute](#k_acodec_set_dacl_mute): Left-channel output mute control
- [k_acodec_set_dacr_mute](#k_acodec_set_dacr_mute): Right-channel output mute control
- [k_acodec_get_gain_micl](#k_acodec_get_gain_micl): Obtains the left-channel input analog gain value
- [k_acodec_get_gain_micr](#k_acodec_get_gain_micr): Obtains the right-channel input analog gain value
- [k_acodec_get_adcl_volume](#k_acodec_get_adcl_volume): Obtains the left-channel input digital volume value
- [k_acodec_get_adcr_volume](#k_acodec_get_adcr_volume): Obtains the right-channel input digital volume value
- [k_acodec_get_alc_gain_micl](#k_acodec_get_alc_gain_micl): Obtains the alc left-channel input analog gain value
- [k_acodec_get_alc_gain_micr](#k_acodec_get_alc_gain_micr): Obtains the alc right-channel input analog gain value
- [k_acodec_get_gain_hpoutl](#k_acodec_get_gain_hpoutl): Obtains the left-channel output analog volume value
- [k_acodec_get_gain_hpoutr](#k_acodec_get_gain_hpoutr): Obtains the right-channel output analog volume value
- [k_acodec_get_dacl_volume](#k_acodec_get_dacl_volume): Obtains the left-channel output digital volume value
- [k_acodec_get_dacr_volume](#k_acodec_get_dacr_volume): Obtains the right-channel output digital volume value
- [k_acodec_reset](#k_acodec_reset): Volume reset

#### k_acodec_set_gain_micl

- 【Description】

Left-channel input analog gain control

- 【Syntax】

int ioctl (int fd, k_acodec_set_gain_micl, k_u32 \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_gain_micl | ioctl number | Input |
| arg | Unsigned integer pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is 0db,6db,20db,30db.

#### k_acodec_set_gain_micr

- 【Description】

Right-channel input analog gain control

- 【Syntax】

int ioctl (int fd, k_acodec_set_gain_micr, k_u32 \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_gain_micr | ioctl number | Input |
| arg | Unsigned integer pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is 0db,6db,20db,30db.

#### k_acodec_set_adcl_volume

- 【Description】

Left-channel input digital gain control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_adcl_volume, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_adcl_volume | ioctl number | Input |
| arg | Signed floating-point pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-97,30]`. The larger the assigned value, the larger the volume, in increments of 0.5db.

#### k_acodec_set_adcr_volume

- 【Description】

Right-channel input digital gain control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_adcr_volume, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_adcr_volume | ioctl number | Input |
| arg | Signed floating-point pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-97,30]`. The larger the assigned value, the larger the volume, in increments of 0.5db.

#### k_acodec_set_alc_gain_micl

- 【Description】

Left-channel alc input analog gain control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_alc_gain_micl, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_alc_gain_micl | ioctl number | Input |
| arg | Signed floating-point pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-18,28.5]`. The larger the assigned value, the larger the volume, in increments of 1.5db.

#### k_acodec_set_alc_gain_micr

- 【Description】

Right-channel alc input analog gain control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_alc_gain_micr, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_alc_gain_micr | ioctl number | Input |
| arg | Signed floating-point pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-18,28.5]`. The larger the assigned value, the larger the volume, in increments of 1.5db.

#### k_acodec_set_gain_hpoutl

- 【Description】

Left-channel output analog gain control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_gain_hpoutl, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_gain_hpoutl | ioctl number | Input |
| arg | Signed floating-point pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-39,6]`. The larger the assigned value, the larger the volume, in increments of 1.5db.

#### k_acodec_set_gain_hpoutr

- 【Description】

Right-channel output analog gain control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_gain_hpoutr, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_gain_hpoutr | ioctl number | Input |
| arg | Signed floating-point pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-39,6]`. The larger the assigned value, the larger the volume, in increments of 1.5db.

#### k_acodec_set_dacl_volume

- 【Description】

Left-channel output digital gain control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_dacl_volume, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_dacl_volume | ioctl number | Input |
| arg | Signed floating-point pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-120,7]`. The larger the assigned value, the larger the volume, in increments of 0.5db.

#### k_acodec_set_dacr_volume

- 【Description】

Right-channel output digital gain control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_dacr_volume, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_dacr_volume | ioctl number | Input |
| arg | Signed floating-point pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-120,7]`. The larger the assigned value, the larger the volume, in increments of 0.5db.

#### k_acodec_set_micl_mute

- 【Description】

Left-channel input mute control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_micl_mute, k_bool \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_micl_mute | ioctl number | Input |
| arg | bool pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

Value range: K_TRUE for mute and K_FALSE for unmute.

#### k_acodec_set_micr_mute

- 【Description】

Right-channel input mute control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_micr_mute, k_bool \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_micr_mute | ioctl number | Input |
| arg | bool pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

Value range: K_TRUE for mute and K_FALSE for unmute.

#### k_acodec_set_dacl_mute

- 【Description】

Left-channel output mute control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_dacl_mute, k_bool \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_dacl_mute | ioctl number | Input |
| arg | bool pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

Value range: K_TRUE for mute and K_FALSE for unmute.

#### k_acodec_set_dacr_mute

- 【Description】

Right-channel output mute control.

- 【Syntax】

int ioctl (int fd, k_acodec_set_dacr_mute, k_bool \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_set_dacr_mute | ioctl number | Input |
| arg | bool pointer | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

Value range: K_TRUE for mute and K_FALSE for unmute.

#### k_acodec_get_gain_micl

- 【Description】

Obtains the left-channel input analog gain value.

- 【Syntax】

int ioctl (int fd, k_acodec_get_gain_micl, k_u32 \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_get_gain_micl | ioctl number | Input |
| arg | Unsigned integer pointer | Output |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The obtained analog gain range is 0db,6db,20db,30db.

#### k_acodec_get_gain_micr

- 【Description】

Obtains the right-channel input analog gain value.

- 【Syntax】

int ioctl (int fd, k_acodec_get_gain_micr, k_u32 \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_get_gain_micr | ioctl number | Input |
| arg | Unsigned integer pointer | Output |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The obtained analog gain range is 0db,6db,20db,30db.

#### k_acodec_get_adcl_volume

- 【Description】

Obtains the left-channel input digital volume value

- 【Syntax】

int ioctl (int fd, k_acodec_get_adcl_volume, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_get_adcl_volume | ioctl number | Input |
| arg | Signed floating-point pointer | Output |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-97,30]`. The larger the assigned value, the larger the volume, in increments of 0.5db.

#### k_acodec_get_adcr_volume

- 【Description】

Obtains the right-channel input digital gain control value.

- 【Syntax】

int ioctl (int fd, k_acodec_get_adcr_volume, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_get_adcr_volume | ioctl number | Input |
| arg | Signed floating-point pointer | Output |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-97,30]`. The larger the assigned value, the larger the volume, in increments of 0.5db.

#### k_acodec_get_alc_gain_micl

- 【Description】

Obtains the left-channel alc input analog gain value.

- 【Syntax】

int ioctl (int fd, k_acodec_set_alc_gain_micl, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_get_alc_gain_micl | ioctl number | Input |
| arg | Signed floating-point pointer | Output |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-18,28.5]`. The larger the assigned value, the larger the volume, in increments of 1.5db.

#### k_acodec_get_alc_gain_micr

- 【Description】

Obtains the right-channel alc input analog gain value.

- 【Syntax】

int ioctl (int fd, k_acodec_get_alc_gain_micr, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_get_alc_gain_micr | ioctl number | Input |
| arg | Signed floating-point pointer | Output |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-18,28.5]`. The larger the assigned value, the larger the volume, in increments of 1.5db.

#### k_acodec_get_gain_hpoutl

- 【Description】

Obtains the left-channel output analog gain value.

- 【Syntax】

int ioctl (int fd, k_acodec_get_gain_hpoutl, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_get_gain_hpoutl | ioctl number | Input |
| arg | Signed floating-point pointer | Output |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-39,6]`. The larger the assigned value, the larger the volume, in increments of 1.5db.

#### k_acodec_get_gain_hpoutr

- 【Description】

Obtains the right-channel output analog gain control.

- 【Syntax】

int ioctl (int fd, k_acodec_get_gain_hpoutr, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_get_gain_hpoutr | ioctl number | Input |
| arg | Signed floating-point pointer | Output |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-39,6]`. The larger the assigned value, the larger the volume, in increments of 1.5db.

#### k_acodec_get_dacl_volume

- 【Description】

Obtains the left-channel output digital gain value.

- 【Syntax】

int ioctl (int fd, k_acodec_get_dacl_volume, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_get_dacl_volume | ioctl number | Input |
| arg | Signed floating-point pointer | Output |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-120,7]`. The larger the assigned value, the larger the volume, in increments of 0.5db.

#### k_acodec_get_dacr_volume

- 【Description】

Obtains the right-channel output digital gain value.

- 【Syntax】

int ioctl (int fd, k_acodec_get_dacr_volume, float \*arg);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_get_dacr_volume | ioctl number | Input |
| arg | Signed floating-point pointer | Output |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- 【Notes】

The analog gain range is `[-120,7]`. The larger the assigned value, the larger the volume, in increments of 0.5db.

#### k_acodec_reset

- 【Description】

Volume reset: includes adc, dac, and alc digital and analog gains.

- 【Syntax】

int ioctl (int fd, k_acodec_reset, ...);

- 【Parameters】

| Parameter Name | Description | Input/Output |
| --- | --- | --- |
| fd | Audio Codec device file descriptor | Input |
| k_acodec_reset | ioctl number | Input |

- 【Return Value】

| Return Value | Description |
| --- | --- |
| 0 | Success |
| Non-0 | Failure; for the value, see the error codes |

- 【Requirements】

Header file: k_acodec_comm.h

Library file: libacodec.a

- ## Data Types

### 音频输入输出

The data types and data structures related to audio input and output are defined as follows:

- [k_audio_type](#k_audio_type): Defines the audio input and output type.
- [k_audio_dev](#k_audio_dev)：Defines an audio device.
- [k_ai_chn](#k_ai_chn)：Defines an AI channel.
- [k_ao_chn](#k_ao_chn)：Defines an AO channel.
- [K_MAX_AUDIO_FRAME_NUM](#k_max_audio_frame_num)：Defines the maximum number of audio decoding cache frames.
- [k_audio_bit_width](#k_audio_bit_width)：Defines the audio sampling precision.
- [k_audio_snd_mode](#k_audio_snd_mode)：Defines the audio channel mode.
- [k_audio_pdm_oversample](#k_audio_pdm_oversample): Defines PDM oversampling.
- [k_aio_dev_attr](#k_aio_dev_attr): Defines the audio input and output device attribute structure.
- [k_audio_pdm_attr](#k_audio_pdm_attr): Defines the PDM audio input attributes.
- [k_i2s_work_mode](#k_i2s_work_mode): Defines the I2S operating mode.
- [k_audio_i2s_attr](#k_audio_i2s_attr): Defines the I2S audio input attributes.
- [k_aio_i2s_type](#k_aio_i2s_type): Defines the type of device connected to I2S.
- [k_audio_frame](#k_audio_frame): Defines the audio frame structure.
- [k_ai_vqe_enable](#k_ai_vqe_enable)：Defines the audio input sound quality enhancement configuration information structure.

#### k_audio_type

**描述**

Defines the audio input and output type.

**语法**

```c
typedef enum {
KD_AUDIO_INPUT_TYPE_I2S = 0,//i2s in
KD_AUDIO_INPUT_TYPE_PDM = 1,//pdm in
KD_AUDIO_OUTPUT_TYPE_I2S = 2,//i2s out
} k_audio_type;
```

**注意事项**

Audio input includes two types, i2s and pdm, while audio output only supports i2s.

#### k_audio_dev

**描述**

Defines an audio device.

**语法**

```c
typedef k_u32 k_audio_dev;
```

**注意事项**

In the ai module, k_audio_dev takes values of 0 and 1, where 0 indicates i2s audio input and 1 indicates pdm audio input.

In the ao module, the value of k_audio_dev is fixed at 0, indicating i2s audio output.

#### k_ai_chn

**描述**

Defines an ai audio channel.

**语法**

```c
typedef k_u32 k_ai_chn;
```

**注意事项**

There are 2 groups of I2s audio input, with values ranging from`[0,1]`.

There are 4 groups of pdm audio input, with values ranging from`[0,3]`.

#### k_ao_chn

**描述**

Defines an ao audio channel.

**语法**

```c
typedef k_u32 k_ao_chn;
```

**注意事项**

There are 2 groups of I2s audio output, with values ranging from`[0,1]`.

#### K_MAX_AUDIO_FRAME_NUM

**描述**

Defines the maximum number of audio decoding cache frames.

**语法**

```c
#define K_MAX_AUDIO_FRAME_NUM 50
```

#### k_audio_bit_width

**描述**

- Defines the audio sampling precision.

**语法**

```c
typedef enum {
KD_AUDIO_BIT_WIDTH_16 = 0, /* 16bit width */
KD_AUDIO_BIT_WIDTH_24 = 1, /* 24bit width */
KD_AUDIO_BIT_WIDTH_32 = 2, /* 32bit width */
} k_audio_bit_width;
```

#### k_audio_snd_mode

**描述**

- Defines the channel mode.

**语法**

```c
typedef enum {
KD_AUDIO_SOUND_MODE_MONO = 0, /* mono */
KD_AUDIO_SOUND_MODE_STEREO = 1, /* stereo */
} k_audio_snd_mode;
```

#### k_audio_pdm_oversample

**描述**

Defines PDM oversampling.

**语法**

```c
typedef enum
{
KD_AUDIO_PDM_INPUT_OVERSAMPLE_32 = 0,
KD_AUDIO_PDM_INPUT_OVERSAMPLE_64 ,
KD_AUDIO_PDM_INPUT_OVERSAMPLE_128 ,
} k_audio_pdm_oversample;
```

#### k_audio_pdm_attr

**描述**

Defines the PDM audio input attributes.

**语法**

```c
typedef struct {
k_u32 chn_cnt; /* channle number on FS,i2s valid value:1/2,pdm valid value:1/2/3/4*/
k_audio_sample_rate rate;
k_audio_bit_width width;
k_audio_snd_mode mode;
k_audio_pdm_oversample oversample;
k_u32 frame_num; /* frame num in buf[2,K_MAX_AUDIO_FRAME_NUM] */
k_u32 point_num_per_frame;
} k_audio_pdm_attr;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| chn_cnt | Number of supported channels. Supports 1-4 channels, and enabled channels must be contiguous. |
| sample_rate | Sampling rate: supports 8k\~192k |
| bit_width | Sampling precision: supports 16/24/32 |
| snd_mode | Audio channel mode. Supports mono and stereo. |
| pdm_oversample | Oversampling: supports 32×, 64×, and 128× oversampling. |
| frame_num | Number of cache frames`[2,K_MAX_AUDIO_FRAME_NUM]`. |
| point_num_per_frame | Number of sampling points per frame. |

#### k_audio_i2s_attr

**描述**

Defines the I2S audio input attributes.

**语法**

```c
typedef struct
{
k_u32 chn_cnt; /* channle number on FS,i2s valid value:1/2,pdm valid value:1/2/3/4 */
k_u32 sample_rate; /* sample rate 8k ~192k */
k_audio_bit_width bit_width;
k_audio_snd_mode snd_mode; /* momo or stereo */
k_i2s_in_mono_channel  mono_channel;/* use mic input or headphone input */
k_i2s_work_mode   i2s_mode;  /*i2s work mode*/
k_u32 frame_num; /* frame num in buf[2,K_MAX_AUDIO_FRAME_NUM] */
k_u32 point_num_per_frame;
k_aio_i2s_type type;
} k_audio_i2s_attr;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| chn_cnt | Number of supported channels. Supports 1-2 channels. |
| sample_rate | Sampling rate: supports 8k~192k |
| bit_width | Sampling precision: supports 16/24/32 |
| snd_mode | Audio channel mode. Supports mono and stereo. |
| mono_channel | Mono source selection. 0: mic input,  1: headphone input |
| I2s_mode | I2S operating mode: supports Philips standard mode, left-aligned mode, and right-aligned mode. |
| frame_num | Number of cache frames`[2,K_MAX_AUDIO_FRAME_NUM]`. |
| point_num_per_frame | Number of sampling points per frame`[sample_rate/100,sample_rate]`. |
| i2s_type | Type of device connected to I2S: built-in codec or external device. |

**注意事项**

The values of the number of sampling points per frame, point_num_per_frame, and the sampling

rate, sample_rate, determine the frequency at which the hardware generates

interrupts. An excessively high frequency affects system performance and may also

affect other services. It is recommended that the values of these two parameters

satisfy the formula: (point_num_per_frame *1000)/ sample_rate >=10 (100 interrupts). For example, when the sampling

rate is 16000Hz, it is recommended to set the number of sampling points to greater than or equal to 160.

#### k_i2s_work_mode

**描述**

Defines the I2S operating mode.

**语法**

```c
typedef enum
{
K_STANDARD_MODE = 1,
K_RIGHT_JUSTIFYING_MODE = 2,
K_LEFT_JUSTIFYING_MODE = 4
} k_i2s_work_mode;
```

#### k_aio_dev_attr

**描述**

Defines the audio input and output device attribute structure.

**语法**

```c
typedef struct {
k_audio_type type;
union
{
k_audio_pdm_attr pdm_attr;
k_audio_i2s_attr i2s_attr;
} kd_audio_attr;
} k_aio_dev_attr;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| audio_type | Audio type. |
| kd_audio_attr | Audio attribute settings |

#### k_aio_i2s_type

**描述**

Defines the type of device connected to I2S.

**语法**

```c
typedef enum
{
K_AIO_I2STYPE_INNERCODEC = 0, /* AIO I2S connect inner audio CODEC */
K_AIO_I2STYPE_EXTERN,/* AIO I2S connect extern hardware */
} k_aio_i2s_type;
```

**注意事项**

The built-in audio codec always uses the first group of i2s channels, while the second group of i2s channels continues to use an external codec.

#### k_audio_frame

**描述**

Defines the audio frame structure.

**语法**

```c
typedef struct {
k_audio_bit_width bit_width;
k_audio_snd_mode snd_mode;
void* virt_addr;
k_u64 phys_addr;
k_u64 time_stamp; /* audio frame time stamp */
k_u32 seq; /* audio frame seq */
k_u32 len; /* data lenth per channel in frame */
k_u32 pool_id;
} k_audio_frame;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| bit_width | Sampling precision. |
| snd_mode | Audio channel mode. |
| virt_addr | Virtual address of the audio frame data. |
| phys_addr | Physical address of the audio frame data. |
| time_stamp | Audio frame timestamp, in μs. |
| seq | Audio frame sequence number. |
| len | Audio frame length, in bytes. |
| pool_id | Audio frame cache pool ID. |

#### k_ai_vqe_enable

**描述**

Defines the audio input sound quality enhancement configuration information structure.

**语法**

```c
typedef struct
{
    k_bool aec_enable;
    k_u32  aec_echo_delay_ms;//Time difference from speaker playback to mic recording (100-500ms)
    k_bool agc_enable;
    k_bool ans_enable;
}k_ai_vqe_enable;
```

**成员**

| 成员名称 | 描述 |
| --- | --- |
| aec_enable | Echo suppression enable. |
| aec_echo_delay_ms | Length of the echo cancellation filter, recommended at 100-500ms. This is also the time difference from speaker playback to mic recording. The specific value of this parameter requires fine-tuning, as improper adjustment directly affects the echo cancellation effect. |
| agc_enable | Automatic gain enable. |
| ans_enable | Audio noise suppression enable. |

#### k_i2s_in_mono_channel

**描述**

- Mono source.

**语法**

```c
typedef enum
{
    KD_I2S_IN_MONO_RIGHT_CHANNEL = 0,  //mic input
    KD_I2S_IN_MONO_LEFT_CHANNEL = 1,   //hp input
} k_i2s_in_mono_channel;
```

### Audio Encoding and Decoding

The audio encoding and decoding-related data types and data structures are defined as follows:

[k_payload_type](#k_payload_type)

[k_aenc_encoder](#k_aenc_encoder)

[k_aenc_chn_attr](#k_aenc_chn_attr)

[AENC_MAX_CHN_NUMS](#aenc_max_chn_nums)

[K_MAX_ENCODER_NAME_LEN](#k_max_encoder_name_len)

[k_aenc_chn](#k_aenc_chn)

[k_audio_stream](#k_audio_stream)

[k_adec_chn_attr](#k_adec_chn_attr)

[k_adec_decoder](#k_adec_decoder)

[K_MAX_DECODER_NAME_LEN](#k_max_decoder_name_len)

[ADEC_MAX_CHN_NUMS](#adec_max_chn_nums)

#### k_payload_type

**Description**

Defines the audio and video payload type enumeration.

**Syntax**

```c
typedef enum {
K_PT_PCMU = 0,
K_PT_1016 = 1,
K_PT_G721 = 2,
K_PT_GSM = 3,
K_PT_G723 = 4,
K_PT_DVI4_8K = 5,
K_PT_DVI4_16K = 6,
K_PT_LPC = 7,
K_PT_PCMA = 8,
K_PT_G722 = 9,
K_PT_S16BE_STEREO = 10,
K_PT_S16BE_MONO = 11,
K_PT_QCELP = 12,
K_PT_CN = 13,
K_PT_MPEGAUDIO = 14,
K_PT_G728 = 15,
K_PT_DVI4_3 = 16,
K_PT_DVI4_4 = 17,
K_PT_G729 = 18,
K_PT_G711A = 19,
K_PT_G711U = 20,
K_PT_G726 = 21,
K_PT_G729A = 22,
K_PT_LPCM = 23,
K_PT_CelB = 25,
K_PT_JPEG = 26,
K_PT_CUSM = 27,
K_PT_NV = 28,
K_PT_PICW = 29,
K_PT_CPV = 30,
K_PT_H261 = 31,
K_PT_MPEGVIDEO = 32,
K_PT_MPEG2TS = 33,
K_PT_H263 = 34,
K_PT_SPEG = 35,
K_PT_MPEG2VIDEO = 36,
K_PT_AAC = 37,
K_PT_WMA9STD = 38,
K_PT_HEAAC = 39,
K_PT_PCM_VOICE = 40,
K_PT_PCM_AUDIO = 41,
K_PT_MP3 = 43,
K_PT_ADPCMA = 49,
K_PT_AEC = 50,
K_PT_X_LD = 95,
K_PT_H264 = 96,
K_PT_D_GSM_HR = 200,
K_PT_D_GSM_EFR = 201,
K_PT_D_L8 = 202,
K_PT_D_RED = 203,
K_PT_D_VDVI = 204,
K_PT_D_BT656 = 220,
K_PT_D_H263_1998 = 221,
K_PT_D_MP1S = 222,
K_PT_D_MP2P = 223,
K_PT_D_BMPEG = 224,
K_PT_MP4VIDEO = 230,
K_PT_MP4AUDIO = 237,
K_PT_VC1 = 238,
K_PT_JVC_ASF = 255,
K_PT_D_AVI = 256,
K_PT_DIVX3 = 257,
K_PT_AVS = 258,
K_PT_REAL8 = 259,
K_PT_REAL9 = 260,
K_PT_VP6 = 261,
K_PT_VP6F = 262,
K_PT_VP6A = 263,
K_PT_SORENSON = 264,
K_PT_H265 = 265,
K_PT_VP8 = 266,
K_PT_MVC = 267,
K_PT_PNG = 268,
K_PT_AMR = 1001,
K_PT_MJPEG = 1002,
K_PT_AMRWB = 1003,
K_PT_PRORES = 1006,
K_PT_OPUS = 1007,
K_PT_BUTT
} k_payload_type;
```

#### k_aenc_encoder

**Description**

Defines the encoder attribute structure.

**Syntax**

```c
typedef struct {
k_payload_type k_u32 max_frame_len;
k_char name[K_MAX_ENCODER_NAME_LEN];
k_s32 (func_open_encoder)(void encoder_attr,void *encoder);
k_s32 (func_enc_frame)(void *encoder,const k_audio_frame *data,k_u8 *outbuf, k_u32 *out_len);
k_s32 (*func_close_encoder)(void *encoder);
} k_aenc_encoder;
```

**Members**

| Member Name | Description |
| --- | --- |
| type | Encoding protocol type. |
| max_frame_len | Maximum bitstream length. |
| name | Encoder name. |
| func_open_encoder | Function pointer for opening the encoder. |
| func_enc_frame | Function pointer for performing encoding. |
| func_close_encoder | Function pointer for closing the encoder. |

#### k_aenc_chn_attr

**Description**

Defines the encoder channel attribute structure.

**Syntax**

```c
typedef struct {
k_payload_type type;
k_u32 point_num_per_frame;
k_u32 buf_size; // buf size[2,K_MAX_AUDIO_FRAME_NUM]
} k_aenc_chn_attr;
```

**Members**

| Member Name | Description |
| --- | --- |
| type | Audio encoding protocol type. |
| point_num_per_frame | Frame length corresponding to the audio encoding protocol (when encoding, audio frames received with a length less than or  equal to this frame length can all be encoded). |
| buf_size | Audio encoding cache size.  Value range: `[2, K_MAX_AUDIO_FRAME_NUM]`, in  frames. |

#### AENC_MAX_CHN_NUMS

**Description**

Defines the maximum number of encoding channels.

**Syntax**

```c
#define AENC_MAX_CHN_NUMS 4
```

#### K_MAX_ENCODER_NAME_LEN

**Description**

Defines the maximum length of the audio encoder name.

**Syntax**

```c
#define K_MAX_ENCODER_NAME_LEN 25
```

#### k_aenc_chn

**Description**

Defines the encoding channel type.

**Syntax**

```c
typedef k_u32 k_aenc_chn;
```

#### k_audio_stream

**Description**

Defines the bitstream structure.

**Syntax**

```c
typedef struct {
void *stream; /* the virtual address of stream */
k_u64 phys_addr; /* the physics address of stream */
k_u32 len; /* stream lenth, by bytes */
k_u64 time_stamp; /* frame time stamp */
k_u32 seq; /* frame seq, if stream is not a valid frame,seq is 0 */
} k_audio_stream;
```

**Members**

| Member Name | Description |
| --- | --- |
| stream | Audio bitstream data pointer |
| phys_addr | Physical address of the audio bitstream. |
| len | Audio bitstream length. In bytes. |
| time_stamp | Audio bitstream timestamp. |
| seq | Audio bitstream sequence number. |

#### k_adec_chn_attr

**Description**

Defines the decoder channel attribute structure.

**Syntax**

```c
typedef struct {
k_payload_type payload_type;
k_u32 point_num_per_frame;
k_u32 buf_size; /* buf size[2~K_MAX_AUDIO_FRAME_NUM] */
} k_adec_chn_attr;
```

**Members**

| Member Name | Description |
| --- | --- |
| type | Audio decoding protocol type. |
| point_num_per_frame | Frame length corresponding to the audio decoding protocol |
| buf_size | Audio encoding cache size.  Value range: `[2, K_MAX_AUDIO_FRAME_NUM]`, in  frames. |

**Notes**

Some audio decoding attributes need to match the output device attributes, such as the sampling rate and frame length (number of sampling

points per frame).

#### k_adec_decoder

**Description**

Defines the decoder attribute structure.

**Syntax**

```c
typedef struct {
k_payload_type payload_type;
k_char name[K_MAX_DECODER_NAME_LEN];
k_s32 (func_open_decoder)(void *decoder_attr, void **decoder);
k_s32 (*func_dec_frame)(void *decoder, k_u8 **inbuf, k_s32 *left_byte, k_u16*outbuf, k_u32 *out_len, k_u32 *chns);
k_s32 (*func_get_frame_info)(void *decoder, void *info);
k_s32 (*func_close_decoder)(void *decoder);
k_s32 (*func_reset_decoder)(void *decoder);
} k_adec_decoder;
```

**Members**

| Member Name | Description |
| --- | --- |
| type | Decoding protocol type. |
| name | Decoder name. |
| func_open_decoder | Function pointer for opening the decoder. |
| func_get_frame_info | Function pointer for obtaining audio frame information. |
| func_close_decoder | Function pointer for closing the decoder. |
| func_reset_decoder | Function pointer for clearing the cache buffer and resetting the decoder. |

#### K_MAX_DECODER_NAME_LEN

**Description**

Defines the maximum length of the audio decoder name.

**Syntax**

```c
#define K_MAX_DECODER_NAME_LEN 25
```

#### ADEC_MAX_CHN_NUMS

**Description**

Defines the maximum number of decoding channels.

**Syntax**

```c
#define ADEC_MAX_CHN_NUMS 4
```

#### k_adec_chn

**Description**

Defines the decoding channel type.

**Syntax**

```c
typedef k_u32 k_adec_chn;
```

## Error Codes

### Audio Input API Error Codes

| Error Code | Macro Definition | Description |
| --- | --- | --- |
| 0xA0158001 | K_ERR_AI_INVALID_DEVID | Invalid audio input device ID |
| 0xA0158002 | K_ERR_AI_INVALID_CHNID | Invalid audio input channel ID |
| 0xA0158003 | K_ERR_AI_ILLEGAL_PARAM | Invalid audio input parameter settings |
| 0xA0158004 | K_ERR_AI_NOT_ENABLED | Audio input device or channel is not enabled |
| 0xA0158005 | K_ERR_AI_NULL_PTR | Null pointer error for input parameters |
| 0xA0158006 | K_ERR_AI_NOT_CFG | Audio input device attributes have not been set |
| 0xA0158007 | K_ERR_AI_NOT_SUPPORT | Operation is not supported |
| 0xA0158008 | K_ERR_AI_NOT_PERM | Operation is not permitted |
| 0xA0158009 | K_ERR_AI_NO_MEM | Failed to allocate memory |
| 0xA015800A | K_ERR_AI_NO_BUF | Insufficient audio input buffer |
| 0xA015800B | K_ERR_AI_BUF_EMPTY | Audio input buffer is empty |
| 0xA015800C | K_ERR_AI_BUF_FULL | Audio input buffer is full |
| 0xA015800D | K_ERR_AI_NOT_READY | Audio input system is not initialized |
| 0xA015800E | K_ERR_AI_BUSY | Audio input system is busy |
