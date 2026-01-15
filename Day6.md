# Report on Wiki – IMU Motion Classification (M5Core2)

## 1. What was completed in today’s class?

In today’s class, we collected motion data using the **IMU (accelerometer + gyroscope)** on **M5Stack Core2**, then applied multiple machine learning models to classify **five motions** and compare performance.

- **IMU**
  - Data collection on M5Core2 (CSV logging)
  - Preprocessing (smoothing + window-based feature extraction)
  - Model training & evaluation (Decision Tree, Random Forest, SVM, MLP, MLP-BP)
  - Result comparison using accuracy, log loss, and ROC-AUC

---

## 2. Data Collection & Preprocessing

### 2.1 Data Collection (M5Core2)

- **Device**: M5Stack Core2  
- **Sensor**: IMU (accelerometer + gyroscope)
- **Collection Code**: `IMU_SD_ST_AGEQ.ino`  
  - GitHub: https://github.com/yuyoung02/UNLV/blob/main/20260113/Raw%20Data/IMU_SD_ST_AGEQ.ino
- **Sampling Rate**: **100 Hz**
- **Smoothing**: Low Pass Filter applied for “smoothed” IMU signals  
  - Parameter: **α = 0.2**  
- **Motions Collected (5 classes)**:
  - `walking`, `circle`, `handShaking`, `updown`, `turnover`

**Raw/Smoothed data files (saved as CSV)**
<img src="https://github.com/user-attachments/assets/e008c12e-11de-4583-9464-a1695646f9be" style="width:100%; height:auto;"/>

(Example snapshot of data collection setup)
<img src="https://github.com/user-attachments/assets/115e0244-ec04-4092-8444-7c9068595be9" style="width:100%; height:auto;"/>

---

### 2.2 Dataset Construction (Windowing + Feature Extraction)

To convert time-series IMU streams into fixed-length vectors for ML models:

- **Window size**: 100 samples (**1 second**, because 100 Hz)
- **Stride**: 50 samples (**0.5 sec overlap**)
- **Channels (9)**: `ax, ay, az, gx, gy, gz, roll, pitch, yaw`
- **Features per channel (5)**:
  - mean, std, min, max, mean-square (msq)
- **Total feature dimension**:  
  - 9 channels × 5 features = **45-dimensional feature vector**

**Train/Val/Test split**
- **60% / 20% / 20%**, stratified split

---

## 3. Algorithm Evaluation

Five different classifiers were trained and evaluated on the same dataset and split strategy.

---

### 3.1 Decision Tree (DT)

**Key setup**
- Tuned `max_depth` by validation **log loss**
- Best depth found near **very shallow depth** (e.g., `max_depth=1`)

**Result**
- **Test accuracy: ~41.3%** (lowest among all models)

**Why performance was low (easy interpretation)**
- **Underfitting**: shallow tree cannot represent complex IMU patterns.
- **Too simple decision boundary**: relies on 1–2 features to separate 5 motions.
- **High bias**: ignores most of the 45D feature space → cannot distinguish similar hand motions.

(Visual outputs you included)
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/2c72427a-5bbb-4090-8998-faedf53e2283" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/1c131903-71a9-4fea-8485-a1cafbbf38bc" width="100%"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/80e655f2-8a5d-493c-a6fa-26ba83fe48fc" width="100%"></td>
  </tr>
</table>

---

### 3.2 Random Forest (RF)

**Key setup**
- Hyperparameter sweep with validation log loss
- Best combination used:
  - `n_estimators=200`, `max_depth=8` (as described)

**Result**
- **Test accuracy: 95.2%**
- Very stable, strong generalization

**Interpretation**
- Ensemble of many trees reduces overfitting risk compared to one tree.
- Can capture non-linear patterns using multiple splits.
- Also provides interpretability via feature importance / tree visualization.

**Figures**
<img src="https://github.com/user-attachments/assets/40567c9d-fb98-4b36-a654-296b77029e79" style="width:100%; height:auto;" />
<img src="https://github.com/user-attachments/assets/8e6b79c8-6f22-4ada-86bf-83b8ad63b8a9" style="width:100%; height:auto;" />
<img src="https://github.com/user-attachments/assets/2fb51306-9cce-4379-809c-d766634b4bd7" style="width:100%; height:auto;" />

---

### 3.3 SVM (Support Vector Machine)

**Key setup**
- RBF kernel
- Best parameters:
  - **C = 10**, **gamma = 'scale'**

**Result**
- **Test accuracy: 95.2%** (tied with Random Forest)

**Interpretation**
- RBF kernel makes curved/non-linear boundaries → good for IMU patterns.
- Works especially well when classes are separable in feature space.

**Figures**
<img src="https://github.com/user-attachments/assets/fda93aca-849c-41be-b630-0c180f46fd84" style="width:100%; height:auto;" />
<img src="https://github.com/user-attachments/assets/7f192583-4a4d-4a62-b203-15684f45a10d" style="width:100%; height:auto;" />
<img src="https://github.com/user-attachments/assets/88ad4c05-981e-4afa-b00e-0136a9a32fcf" style="width:100%; height:auto;" />

---

### 3.4 MLP NN (Multi-Layer Perceptron)

**Key setup**
- Learns complex non-linear relationships from 45D features
- Architecture (as you used): hidden layers such as (64, 32)

**Result**
- **Test accuracy: 99.6%** (best performance)

**Interpretation**
- Neural networks can combine many IMU features at once.
- Best at separating subtle differences between gestures (hand motions).
- Shows near-perfect ROC-AUC → strong separation among classes.

**Figures**
<img src="https://github.com/user-attachments/assets/973fd3a9-adbf-42cb-ab21-78e5276f7d1e" style="width:100%; height:auto;" />
<img src="https://github.com/user-attachments/assets/a7ff5bfb-78b3-46fc-9685-6fc66ce0faf6" style="width:100%; height:auto;" />
<img src="https://github.com/user-attachments/assets/bb99981c-6382-4acc-a56c-d5b9341b73df" style="width:100%; height:auto;" />

---

### 3.5 MLP-BP NN (MLP with Backprop Training Loop)

**Key setup**
- Explicit epoch-based loop (partial_fit)
- Best validation log loss around **epoch ~116**
- Includes early stopping logic (patience)

**Result**
- **Test accuracy: 94.2%**

**Interpretation**
- Also strong, but slightly lower than RF/SVM/MLP.
- Minor confusion likely occurred between similar motions (e.g., `turnover` vs `updown`).
- Training dynamics (log-loss curve) helps explain where the best epoch occurred.

**Figures**
<img src="https://github.com/user-attachments/assets/c6e81e97-ffe9-44df-bb23-7945cc67274c" style="width:100%; height:auto;" />
<img src="https://github.com/user-attachments/assets/9950533c-5016-4bc1-af78-5b615afaa054" style="width:100%; height:auto;" />
<img src="https://github.com/user-attachments/assets/a293de97-e62f-4c6e-85ea-ce53548555e0" style="width:100%; height:auto;" />
<img src="https://github.com/user-attachments/assets/4c0e1c42-32cc-43f2-b04c-5f4ccd8954c7" style="width:100%; height:auto;" />

---

## 4. Discussion & Conclusion

### 4.1 Performance Summary

| Classifier | Test Accuracy | Key Note |
| :--- | :---: | :--- |
| Decision Tree | 41.3% | Underfitting (too shallow) |
| Random Forest | 95.2% | Stable & strong ensemble performance |
| SVM (RBF) | 95.2% | Strong non-linear boundary |
| MLP NN | **99.6%** | **Best overall** (learns complex patterns) |
| MLP-BP NN | 94.2% | High performance, minor confusion |

---

### 4.2 Final Conclusion (easy interpretation)

- IMU motion classification needs models that handle **non-linear, high-dimensional patterns**.
- A simple Decision Tree fails because one split cannot represent complex motion signatures.
- Random Forest and SVM are strong “high-accuracy + stable” choices.
- **MLP achieved the highest accuracy (99.6%)**, showing that neural networks learn subtle differences between gestures best.

**Final recommendation**
- If the goal is **maximum accuracy** → **MLP NN**
- If you need **stable + interpretable model** → **Random Forest**
- If you want **compact strong classifier** → **SVM (RBF)**

---

## 5. Tools Used

- **Hardware**: M5Stack Core2 (IMU)
- **Firmware**: `IMU_SD_ST_AGEQ.ino`
- **Python Libraries**
  - NumPy, Pandas
  - Scikit-learn (DT, RF, SVM, MLP)
  - Matplotlib (plots)

---

## 6. Future Work

- Add more motion classes and test generalization.
- Try feature normalization + feature selection for lighter models.
- Evaluate real-time inference feasibility on embedded hardware.
