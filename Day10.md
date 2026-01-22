# UNLV Embedded AI & ML  
## Tello Drone Control & Video Streaming Report

---

## Overview
This report documents the complete workflow for operating a **Ryze/DJI Tello (RoboMaster TT)** drone, including:

1. Connecting to the drone  
2. Manual flight using the official mobile application  
3. Creating a Python virtual environment  
4. Controlling the drone using Python scripts  
5. Streaming live video and attempting to save video data  

The experiment was conducted to understand both manual and programmatic drone control, as well as to analyze practical limitations encountered during video recording.

---

## TASK 0: Connecting to the Drone

### Step 1: Power On the Drone
1. Insert the battery into the Tello TT drone.  
2. Press the power button on the side once.  
3. Wait approximately 10–15 seconds for initialization.

**Status Indicators**
- During startup, the drone’s LED cycles through red, green, and yellow.
- Once ready:
  - The front LED blinks fast yellow (no vision positioning) or slow green.
  - The top LED matrix (if the extension module is attached) may display a default pattern such as “TT” or a battery icon.

---

### Step 2: Connect via Wi-Fi
The Tello drone behaves like a Wi-Fi access point and does not use Bluetooth for PC connections.

**On macOS**
1. Click the Wi-Fi icon in the menu bar.  
2. Select the `RMTT-XXXXXX` or `TELLO-XXXXXX` network.  
3. The Wi-Fi icon may show an exclamation mark, which is normal.

---

### Step 3: Verify the Connection
To verify communication between the computer and the drone:

`ping 192.168.10.1`

## Connection Verification Result
- **Success:** Replies such as `bytes=32 time=3ms` appear.
- **Failure:** Messages such as `Request timed out` appear.

---

## TASK 1: Manual Flight of the Tello Drone

### Installing the Tello App
- **iOS:** Install the **“Tello”** app by Ryze Tech from the App Store.
- **Android:**
  - Install from the Google Play Store if available, or
  - Download the APK from the official DJI Tello website if not listed.

---

### Connecting the Phone to the Drone
1. Power on the drone.
2. Open Wi-Fi settings on the phone.
3. Connect to the `TELLO-XXXXXX` network.
4. When prompted about **“No Internet,”** choose **Stay Connected**.

---

### Flying the Drone
1. Launch the Tello app.
2. Confirm that the live camera feed is visible.
3. Check the battery percentage displayed on the screen.
4. Use on-screen controls to take off, maneuver, and land the drone safely.

---

## TASK 2: Creating a Virtual Environment for Tello Programming (macOS)

To ensure dependency isolation and reproducibility, a dedicated Python virtual environment named **UAV** was created.

### Python venv (macOS)

`python3 -m venv UAV`

`source UAV/bin/activate`

---

## Conda Environment (macOS)

`conda create --name UAV python=3.9`

`conda activate UAV`

---

## TASK 3: Controlling the Tello Drone Using Python

With the **UAV** environment activated, the required libraries were installed:

`pip install djitellopy opencv-python`

A basic test script was executed to confirm connectivity and retrieve the battery level from the drone, verifying successful communication via Python.

---

## TASK 4: Video Streaming and Recording

### Live Video Streaming
Using **djitellopy** and **OpenCV**, live video frames from the Tello drone were streamed and displayed in real time. This confirmed that the video transmission pipeline was functioning correctly.

---

### Video Recording Attempt
An attempt was made to record the video stream using OpenCV’s `cv2.VideoWriter`. However, during the initial implementation, the recording process failed with the following error:

“Failed to write frame”

---

## Challenges Encountered and Resolution

### Initial Connection Issue: Battery Error
At the beginning of the experiment, establishing a stable connection with the Tello drone was difficult due to a **battery-related error**.  
When the battery level was unstable or not properly recognized during startup, the drone did not broadcast its Wi-Fi network reliably.  
This issue was resolved by securely reinserting the battery and restarting the drone until a normal LED initialization sequence was observed.

---

### Video Saving Failure: Failed to write frame Error

#### 1. Frame Size Mismatch
The initial frame retrieved using `tello.get_frame_read().frame` was used to configure the `cv2.VideoWriter`.  
During actual flight, the drone sometimes transmitted frames with **slightly different dimensions**.  
OpenCV’s `VideoWriter` requires exact frame size matching; even a **1-pixel difference** causes it to stop recording and raise a failure.

**Solution (Resolved on Day 11):**  
To guarantee consistency, the output video resolution was **explicitly fixed to width = 960 and height = 720**, and every incoming frame was resized accordingly:

`width, height = 960, 720`

`frame_resized = cv2.resize(frame_bgr, (width, height))`

This ensured that all frames matched the expected resolution exactly.

---

#### 2. Data Type Inconsistency
Occasionally, frames from the Tello drone were not in the expected `uint8` format.  
When frames arrive as floating-point data or in a non-standard color encoding, OpenCV may fail to write them.

**Solution (Resolved on Day 11):**  
A color conversion step was added to normalize the frame format:

`frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)`

This ensured that all frames were converted into a standard image format compatible with OpenCV.

---

#### 3. Video Codec Compatibility Issue (macOS)
Another cause of the recording failure on **macOS** was related to **video codec incompatibility**.  
The initial implementation used the default `mp4v` codec, which proved unstable on the MacBook environment and occasionally caused frame write failures.

**Solution (Resolved on Day 11):**  
The video codec was changed to a more stable and widely supported format on macOS by explicitly setting the FourCC code to **XVID** and switching the output file format to `.avi`:

`fourcc = cv2.VideoWriter_fourcc(*'XVID')`  
`video_writer = cv2.VideoWriter('tello_flight.avi', fourcc, 30, (width, height))`

This change significantly improved recording stability on macOS and prevented codec-related write errors.

---

## Final Outcome
After applying all fixes—**explicit resolution enforcement (960×720)**, **color/data type normalization**, and **macOS-stable codec selection (XVID)**—the video recording process functioned correctly.  
The drone’s flight video was successfully saved without triggering the **Failed to write frame** error.

---

## Conclusion
This project demonstrated both the accessibility and limitations of Tello drone video streaming.  
Reliable video recording requires strict control over frame size, data format, and codec compatibility—especially on macOS.  
Through systematic debugging and refinement, these issues were resolved, emphasizing the importance of data consistency and platform-aware configuration in real-time embedded vision systems.

---

## Process

<img src="https://github.com/user-attachments/assets/c75a3b02-461f-4554-9749-aaa276983265" width="50%"/>

<img src="https://github.com/user-attachments/assets/907968ef-1272-4460-af74-93fab033fa9b" width="50%"/>

<img src="https://github.com/user-attachments/assets/78f2e29c-036c-4bbf-a524-86b24004317b" width="50%"/>

<img src="https://github.com/user-attachments/assets/b818f6a9-bd29-425c-98b8-e59401fa58eb" width="50%"/>

<img src="https://github.com/user-attachments/assets/4d4e8119-bf32-49eb-9756-3c6358c03840" width="50%"/>






