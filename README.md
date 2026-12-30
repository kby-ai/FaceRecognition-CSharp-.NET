<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Face Recognition SDK for C# and .NET

This repository demonstrates face recognition in C# and .NET using the KBY-AI Server SDK for Windows. It extracts face features and compares face templates, and includes a demo of 1:N face matching (face identification).

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/r/kbyai/face-recognition)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### Face SDK (Server) Features

  | Face Liveness Detection      | Face Recognition (this repository) |
  |------------------|------------------|
  | Face Detection        | <b>Face Detection</b>    |
  | Face Liveness Detection        | <b>Face Recognition (Face Matching)</b>    |
  | Pose Estimation        | <b>Pose Estimation</b>    |
  | 68-Point Face Landmark Detection        | <b>68-Point Face Landmark Detection</b>    |
  | Face Quality Calculation        | <b>Face Quality Calculation</b>        |
  | Face Occlusion Detection        | <b>Face Occlusion Detection</b>        |
  | Eye Closure Detection        | <b>Eye Closure Detection</b>       |
  | Mouth Opening Check        | <b>Mouth Opening Check</b>        |

### Face SDK (Server) Repositories

  | No.      | Repository | SDK Details |
  |------------------|------------------|------------------|
  | 1        | [Face Liveness Detection - Linux](https://github.com/kby-ai/FaceLivenessDetection-Docker)    | Face Liveness Detection |
  | 2        | [Face Liveness Detection - Windows](https://github.com/kby-ai/FaceLivenessDetection-Windows)    | Face Liveness Detection |
  | 3        | [Face Liveness Detection - C#](https://github.com/kby-ai/FaceLivenessDetection-CSharp-.Net)    | Face Liveness Detection |
  | 4        | [Face Recognition - Linux](https://github.com/kby-ai/FaceRecognition-Docker)    | Face Recognition |
  | 5        | [Face Recognition - Windows](https://github.com/kby-ai/FaceRecognition-Windows)    | Face Recognition |
  | ➡️        | <b>[Face Recognition - C#](https://github.com/kby-ai/FaceRecognition-CSharp-.NET)</b>    | <b>Face Recognition</b> |

> Looking for the mobile version? See the [KBY-AI product catalog](https://github.com/kby-ai/Product).

## Screenshots

<p float="left">
  <img alt="C# face recognition screenshot 1" src="https://github.com/user-attachments/assets/75025b62-c1aa-4451-a0dd-d5e660057f2c" width=600/>
  <img alt="C# face recognition screenshot 2" src="https://github.com/user-attachments/assets/838768ac-48df-41e4-8020-0aafc2b3d70e" width=300/>
</p>

## SDK License

This SDK requires a license for each machine it runs on.

- Download the [latest version of the project](https://drive.google.com/file/d/1d3lT-iQc-7EJUJ_U6WYl16Pz2C37yBtZ/view?usp=sharing) to get the most recent update.
- Send us the machine code returned by `getMachineCode` to request a license.

- Copy the `license.txt` file to the `bin/x64/Debug` folder, as shown below:
![C# face recognition example](https://github.com/user-attachments/assets/f3573d88-12c2-4d1f-8fcb-1d202be7e132)

## 📞 Contact Us

For licensing, integration support, or custom development, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## About SDK

### 1. Initializing the SDK

**Step 1**

  Get the machine code and use it to request a license.
  ```c#
  textBoxMachineCode.Text = FaceSDK.GetMachineCode();
  ```

**Step 2**

  Activate the SDK with the license you received.
  ```c#
  int ret = FaceSDK.SetActivation(license);
  ```  
  Returns `SDK_SUCCESS` if activation succeeds, or an error code otherwise.

**Step 3**

  After activation, initialize the SDK.
  ```c#
  ret = FaceSDK.InitSDK("data");
  ```
  The parameter is the path to the model.

  Returns `SDK_SUCCESS` if initialization succeeds, or an error code otherwise.

### 2. Enumerations and Structures

  - SDK_ERROR

    Return values of the `initSDK` and `setActivation` functions.

    | Feature| Value | Name |
    |------------------|------------------|------------------|
    | Successful activation or initialization        | 0    | SDK_SUCCESS |
    | License key error        | -1    | SDK_LICENSE_KEY_ERROR |
    | App ID error (not used in the server SDK)       | -2    | SDK_LICENSE_APPID_ERROR |
    | License expiration        | -3    | SDK_LICENSE_EXPIRED |
    | Not activated      | -4    | SDK_NO_ACTIVATED |
    | Failed to initialize SDK       | -5    | SDK_INIT_ERROR |

- FaceBox

    The output of the face detection function.

    | Feature| Type | Name |
    |------------------|------------------|------------------|
    | Face rectangle        | int    | x1, y1, x2, y2 |
    | Face angles (-45 ~ 45)        | float    | yaw, roll, pitch |
    | Face quality (0 ~ 1)        | float    | face_quality |
    | Face luminance (0 ~ 255)       | float    | face_luminance |
    | Eye distance (pixels)       | float    | eye_dist |
    | Eye closure (0 ~ 1)       | float    | left_eye_closed, right_eye_closed |
    | Face occlusion (0 ~ 1)       | float    | face_occlusion |
    | Mouth opening (0 ~ 1)       | float    | mouth_opened |
    | 68-point facial landmarks        | float [68 * 2]    | landmarks_68 |
    | Face templates        | unsigned char [2048]    | templates |

    > 68-point facial landmarks

    <img alt="68-point facial landmark diagram" src="https://user-images.githubusercontent.com/125717930/235560305-ee1b6a39-5dab-4832-a214-732c379cabfd.png" width=500/>

### 3. APIs

  All APIs are implemented in `FaceSDK.cs`.
  - Face Detection

    A single function detects faces and returns face orientation (yaw, roll, pitch), face quality, facial occlusion, eye closure, mouth opening, and facial landmarks.

    Example:

    ```c#
    FaceBox[] faceBoxes = new FaceBox[10];
    int faceCount = FaceSDK.FaceDetection(pixels, imgBmp.Width, imgBmp.Height, faceBoxes, 10);
    ```

    Parameters:

    * Byte array of the RGB image buffer.
    * Width of the image.
    * Height of the image.
    * The `FaceBox` array allocated with `maxFaceCount` for storing the detected faces.
    * Maximum number of `FaceBox` objects.

    It returns the number of detected faces.

  - Create Template

    This function creates a face template from RGB data. Use templates to compare two faces.

    Example:

    ```c#    
    FaceSDK.TemplateExtraction(pixels, imgBmp.Width, imgBmp.Height, ref faceBoxes[0]);
    ```

    Parameters:

    * Byte array of the RGB image buffer.
    * Width of the image.
    * Height of the image.
    * The `FaceBox` object obtained from the `faceDetection` function.

    It returns `0` on success and `-1` on failure.

  - Calculate Similarity

    The `FaceSDK.SimilarityCalculation` function compares two face templates.

    ```c#
    float similarity = FaceSDK.SimilarityCalculation(faceBoxes[0].templates, personList[i].Templates);
    ```

    It returns a similarity score that indicates how likely it is that both templates belong to the same person.

### 4. Thresholds

  Default thresholds:

  https://github.com/kby-ai/FaceRecognition-CSharp-.NET/blob/0b55245a2edc2d14f3b20bd460b1a2d1cb678f17/FaceRecognition/Form1.cs#L25-L26
