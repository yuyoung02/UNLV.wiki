# BMI160 IMU Motion Analysis using Raspberry Pi

## 1. Introduction
The objective of this experiment is to collect and analyze inertial measurement data using a **BMI160 IMU sensor** connected to a **Raspberry Pi**.  
By fusing accelerometer and gyroscope signals with the **Madgwick filter**, orientation (quaternion and Euler angles) and motion intensity were estimated.  
Additionally, a simple rule-based motion classification was applied to analyze motion characteristics over time.

---

## 2. Hardware & Sensor Setup
- **Platform**: Raspberry Pi  
- **IMU Sensor**: Bosch BMI160  
- **Communication**: I2C (`0x69`)  
- **Sampling Rate**: approximately 100 Hz (software-timed)
- **Sensors Used**:
  - 3-axis Accelerometer
  - 3-axis Gyroscope

The BMI160 sensor was directly interfaced with the Raspberry Pi via I2C, and raw motion data were continuously streamed and logged.

<img width=50% alt="RPIW2-BMI160" src="https://github.com/user-attachments/assets/9527a2ed-c9a8-4a7c-8db6-93350f570464" />

---

## 3. Data Collection Pipeline

### 3.1 Raw Sensor Acquisition
Raw accelerometer and gyroscope data were obtained using the `BMI160_i2c` driver.

- Accelerometer raw values were converted to **m/s²**
- Gyroscope raw values were converted to **rad/s**

Each sample contains:
- Linear acceleration: `ax, ay, az`
- Angular velocity: `gx, gy, gz`

![IMG_4528](https://github.com/user-attachments/assets/3d5e916c-e7f7-4860-a1d5-62ea80c04b67)

---

### 3.2 Sensor Fusion (Orientation Estimation)
To estimate orientation robustly, the **Madgwick filter** was applied.

- **Input**: Accelerometer + Gyroscope
- **Output**:
  - Quaternion (`qw, qx, qy, qz`)
  - Euler angles (`roll`, `pitch`, `yaw`)

To reduce high-frequency noise, a simple low-pass filter was applied to the Euler angles.

---

### 3.3 Motion State Classification (Rule-Based)
A lightweight, real-time motion classifier was implemented using sliding windows.

- **Window size**: 20 samples (~0.2 s at 100 Hz)
- **Features**:
  - Acceleration magnitude
  - Gyroscope magnitude

Classification logic:
- **stationary**: acceleration close to gravity and very low angular velocity
- **slow**: moderate angular velocity
- **fast**: high angular velocity
- **unknown**: insufficient window length

This classifier is threshold-based and designed for interpretability rather than fine-grained gesture recognition.

---

### 3.4 Logged Dataset
The fused dataset was saved as: [Raw Data (.csv)](https://github.com/yuyoung02/UNLV/tree/main/20260114/bmi/raw%20data)

Each row includes:
- Timestamp
- Acceleration (x, y, z)
- Gyroscope (x, y, z)
- Quaternion
- Euler angles (degrees)
- Motion state label

---

## 4. Data Analysis & Visualization

The recorded dataset was analyzed using a Python-based visualization script.

<img width="100%" alt="bmi160_fusion_20260115_074626_analysis" src="https://github.com/user-attachments/assets/cef85fe7-c0bb-43e8-ae37-580bf2f9a3a7" />

---

### 4.1 Acceleration Magnitude Analysis
- Acceleration magnitude remains close to **9.81 m/s²** during low-motion periods, indicating gravity-dominated states.
- Significant deviations correspond to active movement and transitions between motion states.

---

### 4.2 Gyroscope Magnitude Analysis
- Gyroscope magnitude clearly separates **slow** and **fast** motion segments.
- High angular velocity regions align with dynamic motion intervals.

---

### 4.3 Orientation Analysis (Euler & Quaternion)
- Euler angles show smooth orientation transitions, confirming stable sensor fusion.
- Quaternion components remain continuous and normalized, validating correct Madgwick filter behavior.

---

### 4.4 Motion State Timeline
- Motion states change consistently with gyroscope magnitude.
- Transitions between **slow → fast → slow** motion are clearly observable.

---

### 4.5 Motion Distribution
The motion distribution indicates:
- **Fast motion**: dominates due to intentional user movement during data acquisition
- **Slow motion**: moderate portion
- **Unknown**: minimal portion (initial window warm-up)

This reflects intentional motion patterns during data acquisition.

---

## 5. Discussion
- The BMI160 sensor provides stable and reliable IMU data when proper unit conversion and fusion are applied.
- Madgwick filtering provides stable short-term orientation estimation using only accelerometer and gyroscope data, though yaw may drift over time without a magnetometer.
- Rule-based motion classification is computationally lightweight and suitable for embedded systems.
- However, it lacks the ability to distinguish fine-grained gestures compared to machine learning–based approaches.

---

## 6. Conclusion
This experiment demonstrated a complete IMU data acquisition and analysis pipeline using a **Raspberry Pi and BMI160 sensor**.  
By combining raw sensor data, sensor fusion, and simple motion classification, meaningful insights into motion intensity and orientation were obtained.

While threshold-based classification is effective for coarse motion analysis, future work may incorporate **machine learning models** to enable gesture-level recognition and improved robustness.

---

