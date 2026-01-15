# IMU Motion Classification (M5Core2)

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
  - [code](https://github.com/yuyoung02/UNLV/blob/main/20260113/Raw%20Data/IMU_SD_ST_AGEQ.ino)
- **Sampling Rate**: **100 Hz**
- **Smoothing**: Low Pass Filter applied for “smoothed” IMU signals  
  - Parameter: **α = 0.2**  
- **Motions Collected (5 classes)**:
  - `walking`, `circle`, `handShaking`, `updown`, `turnover`

**Raw/Smoothed data files (saved as CSV)**

[Raw data](https://github.com/yuyoung02/UNLV/tree/main/20260113/Raw%20Data)

<img width=80% src="https://github.com/user-attachments/assets/115e0244-ec04-4092-8444-7c9068595be9" />

---

### 2.2 Dataset Construction (Windowing + Feature Extraction)

To convert time-series IMU streams into fixed-length vectors for ML models:

- **Window size**: 100 samples (**1 second**, because 100 Hz)
- **Stride**: 50 samples (**0.5 sec overlap**)
- **Channels (9)**: `ax, ay, az, gx, gy, gz, roll, pitch, yaw`
- **Features per channel (5)**:
  - mean, std, min, max, mean-square (msq)
- **Total window**: 518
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

**Result (Test Set)**
- **Accuracy: 0.41346153846153844(41.3%)** (lowest among all models)
- **Precision: 0.25121951219512195**
- **Recall   : 0.4**
- **F1-score : 0.2815533980582524**
- **Log Loss : 1.1229353626219387**

**Why performance was low**
- **Underfitting**: shallow tree cannot represent complex IMU patterns.
- **Too simple decision boundary**: relies on 1–2 features to separate 5 motions.
- **High bias**: ignores most of the 45D feature space → cannot distinguish similar hand motions.

**Figures**
<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/84da7ecc-f9c5-4d82-a7ca-0177f9c62f8e" />
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/40550690-0fcf-43e8-9b01-9c11aba60622" />
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="https://github.com/user-attachments/assets/abee44ef-177d-47a2-b61c-59557a910670" width="100%" />
    </td>
  </tr>
</table>


---

### Additional Hypothesis on Low Decision Tree Performance

One important factor affecting the low accuracy of the Decision Tree model is the **data collection condition**.

- The **walking motion** was recorded while standing and involved full-body movement.
- The other four motions (`circle`, `handShaking`, `turnover`, `updown`) were recorded while **sitting and moving only the hand**.

As a result:
- IMU signals for walking show significantly larger magnitude and clearer patterns.
- Hand-based motions share very similar signal ranges and distributions.

This makes it easy for a shallow Decision Tree to separate **walking vs. non-walking**,  
but very difficult to further distinguish among the four hand motions using simple axis-aligned splits.

Therefore, the low performance of the Decision Tree is partly due to the **imbalance in motion dynamics caused by different data collection postures**, rather than model weakness alone.

---

### 3.2 Random Forest (RF)

**Key setup**
- Hyperparameter sweep with validation log loss
- Best combination used:
  - `n_estimators=200`, `max_depth=8` (as described)

**Result (Test Set)**
- **Accuracy : 0.9519230769230769 (95.2%)**
- **Precision: 0.9568181818181818**
- **Recall   : 0.9514285714285714**
- **F1-score : 0.951231925968768**
- **Log Loss : 0.27447106606839206**
- **Very stable, strong generalization**

**Interpretation**
- Ensemble of many trees reduces overfitting risk compared to one tree.
- Can capture non-linear patterns using multiple splits.
- Also provides interpretability via feature importance / tree visualization.

**Figures**
<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/40567c9d-fb98-4b36-a654-296b77029e79"/>
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/2fb51306-9cce-4379-809c-d766634b4bd7" />
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="https://github.com/user-attachments/assets/8e6b79c8-6f22-4ada-86bf-83b8ad63b8a9"  width="50%" />
    </td>
  </tr>
</table>

---

### 3.3 SVM (Support Vector Machine)

**Key setup**
- RBF kernel
- Best parameters:
  - **C = 10**, **gamma = 'scale'**

**Result (Test Set)**
- **Accuracy : 0.9519230769230769 95.2%** (tied with Random Forest)
- **Precision: 0.958**
- **Recall   : 0.950952380952381**
- **F1-score : 0.9520823798627003**
- **Log Loss : 0.17583548018460313**

**Interpretation**
- RBF kernel makes curved/non-linear boundaries → good for IMU patterns.
- Works especially well when classes are separable in feature space.

**Figures**
<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/88ad4c05-981e-4afa-b00e-0136a9a32fcf" />
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/7f192583-4a4d-4a62-b203-15684f45a10d" />
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="https://github.com/user-attachments/assets/fda93aca-849c-41be-b630-0c180f46fd84" width="80%" />
    </td>
  </tr>
</table>

---

### 3.4 MLP NN (Multi-Layer Perceptron)

**Key setup**
- Learns complex non-linear relationships from 45D features
- Architecture (as you used): hidden layers such as (64, 32)

**Result (Test Set)**
- **Accuracy: 0.9960 (99.6%) (best performance)**
- **Precision: 0.9960**
- **Recall: 0.9960**
- **F1 Score: 0.9960**

**Interpretation**
- Neural networks can combine many IMU features at once.
- Best at separating subtle differences between gestures (hand motions).
- Shows near-perfect ROC-AUC → strong separation among classes.

**Figures**
<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/bb99981c-6382-4acc-a56c-d5b9341b73df" />
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/a7ff5bfb-78b3-46fc-9685-6fc66ce0faf6" />
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <img src="https://github.com/user-attachments/assets/973fd3a9-adbf-42cb-ab21-78e5276f7d1e"  width="70%"/>
    </td>
  </tr>
</table>

---

### 3.5 MLP-BP NN (MLP with Backprop Training Loop)

**Key setup**
- Explicit epoch-based loop (partial_fit)
- Best validation log loss around **epoch ~116**
- Includes early stopping logic (patience)

**Result (Test Set)**
- **Accuracy : 0.9423076923076923 (94.2%)**
- **Precision: 0.9488095238095239**
- **Recall   : 0.9414285714285715**
- **F1-score : 0.9414921341114342**

**Interpretation**
- Also strong, but slightly lower than RF/SVM/MLP.
- Minor confusion likely occurred between similar motions (e.g., `turnover` vs `updown`).
- Training dynamics (log-loss curve) helps explain where the best epoch occurred.

**Figures**
<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/4c0e1c42-32cc-43f2-b04c-5f4ccd8954c7" />
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/9950533c-5016-4bc1-af78-5b615afaa054" />
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/a293de97-e62f-4c6e-85ea-ce53548555e0" />
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/c6e81e97-ffe9-44df-bb23-7945cc67274c" />
    </td>
  </tr>
</table>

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

### 4.2 Final Conclusion

This experiment demonstrated that IMU-based motion classification requires models capable of handling **non-linear, high-dimensional temporal patterns** derived from multi-axis sensor data.

- The **Decision Tree (DT)** showed the lowest performance because its rule-based, axis-aligned splitting strategy is too simplistic for complex IMU signals.  
  Since walking data were collected in a standing posture while the other gestures were recorded in a seated position using mainly hand motions, DT easily separated walking but failed to distinguish subtle hand-based movements, leading to severe underfitting.

- **Random Forest (RF)** improved performance significantly by aggregating multiple decision trees.  
  This ensemble approach reduced variance and captured interactions between multiple features such as acceleration magnitude and orientation changes.  
  RF also provided interpretable feature importance, making it a robust and reliable model.

- **Support Vector Machine (SVM) with an RBF kernel** achieved similarly high accuracy by forming non-linear decision boundaries in the feature space.  
  The kernel trick enabled effective separation of motion classes after window-based feature extraction, though interpretability remained limited.

- The **MLP Neural Network (MLP)** achieved the highest accuracy (**99.6%**), demonstrating superior ability to learn complex, non-linear relationships across all 45 extracted features.  
  By jointly modeling accelerometer, gyroscope, and orientation signals, the MLP effectively captured subtle differences between hand gestures that other models struggled to separate.

- The **MLP with explicit Backpropagation training (MLPBP)** also showed strong performance (**94.2% accuracy**).  
  Although slightly lower than the standard MLP, MLPBP provided valuable insight into the learning dynamics through **log-loss curves and epoch-wise convergence analysis**.  
  Minor confusion between similar hand gestures (e.g., *turnover* vs. *updown*) indicates sensitivity to overlapping motion patterns, but overall performance confirms its effectiveness as a non-linear classifier.

**Final Recommendation**

- If the primary goal is **maximum classification accuracy** → **MLP Neural Network**
- If both **training behavior analysis and stable performance** are important → **MLPBP Neural Network**
- If a balance between **accuracy, robustness, and interpretability** is required → **Random Forest**
- If a **compact yet powerful non-linear classifier** is needed → **SVM (RBF kernel)**
- **Decision Tree** is suitable only as a **baseline reference model** for IMU motion classification

---