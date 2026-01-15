# [Lab Report] Machine Learning Motion Classification using IMU Data

## 1. Introduction
The objective of this practical session is to collect data for five motions of practical importance using the IMU (accelerometer and gyroscope) sensors of the M5Stack device. Subsequently, various machine learning algorithms are applied to compare and analyze their classification accuracy.

## 2. Data Collection & Preprocessing
* **Collection Code**: `IMU_SD_ST_AGEQ.ino`.
https://github.com/yuyoung02/UNLV/blob/main/20260113/Raw%20Data/IMU_SD_ST_AGEQ.ino
* **Sensor Configuration**: 100Hz sampling rate with a Low Pass Filter ($\alpha=0.2$) applied to extract smoothed data.
* **Collected Motions**: A total of 5 actions (walking, circle, handShaking, updown, turnover).
* **Dataset Construction**: Collected CSV files were processed in a Python workspace, extracting features through windowing to create a 45-dimensional feature vector.

![IMG_4299](https://github.com/user-attachments/assets/115e0244-ec04-4092-8444-7c9068595be9)


## 3. Algorithm Evaluation
Five different classifiers were evaluated and compared.

### 3.1 Decision Tree
* **Analysis**: Optimal validation loss was achieved at `max_depth=1`, but the structure was too simplistic to distinguish motions other than 'walking'.
* **Result**: Recorded the lowest performance with an accuracy of approximately **41.3%**.
* **Reason for Low Performance**:
    * **Underfitting due to Shallow Depth**: The model was limited to a single split (`max_depth=1`), meaning it relied on only one feature (e.g., `ay_max`) to classify all five complex motions.
    * **Linear Decision Boundaries**: Decision Trees split data using axis-parallel lines. This is insufficient for IMU data, which involves complex, non-linear relationships between multiple axes that are better captured by non-linear models like MLP or SVM.
    * **High Bias**: By ignoring the majority of the 45 features, the model exhibited high bias, failing to capture the subtle nuances between hand-based gestures like 'circle' and 'turnover'.

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/2c72427a-5bbb-4090-8998-faedf53e2283" width="100%"></td>
    <td><img src="https://github.com/user-attachments/assets/1c131903-71a9-4fea-8485-a1cafbbf38bc" width="100%" /></td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/80e655f2-8a5d-493c-a6fa-26ba83fe48fc" width="100%" /></td>
  </tr>
</table>

### 3.2 Random Forest
* **Analysis**: Optimized using a combination of 200 estimators and a depth of 8. Features like `ay_max` and `pitch_max` served as key indicators.
* **Result**: Demonstrated very stable performance with **95.2%** accuracy.
<img width="1280" height="960" alt="logloss_rf_sweep" src="https://github.com/user-attachments/assets/40567c9d-fb98-4b36-a654-296b77029e79" />
<img width="4400" height="2000" alt="one_tree_rf" src="https://github.com/user-attachments/assets/8e6b79c8-6f22-4ada-86bf-83b8ad63b8a9" />
<img width="1280" height="960" alt="roc_auc_rf_test" src="https://github.com/user-attachments/assets/2fb51306-9cce-4379-809c-d766634b4bd7" />


### 3.3 SVM (Support Vector Machine)
* **Analysis**: Used an RBF kernel with optimal parameters $C=10$ and $gamma='scale'$ to form the decision boundary.
* **Result**: Recorded **95.2%** accuracy, performing on par with Random Forest.
<img width="1600" height="1200" alt="decision_regions_svm_pca_svm" src="https://github.com/user-attachments/assets/fda93aca-849c-41be-b630-0c180f46fd84" />
<img width="1400" height="800" alt="logloss_svm_heatmap" src="https://github.com/user-attachments/assets/7f192583-4a4d-4a62-b203-15684f45a10d" />
<img width="1280" height="960" alt="roc_auc_svm_test" src="https://github.com/user-attachments/assets/88ad4c05-981e-4afa-b00e-0136a9a32fcf" />

### 3.4 MLP NN (Multi-Layer Perceptron)
* **Analysis**: Trained on 45 inputs to learn complex non-linear patterns. Achieved an AUC of 1.0 across all classes, showing perfect separation.
* **Result**: Recorded the highest accuracy of **99.6%**.
<img width="1000" height="800" alt="architecture_visualization_mlp" src="https://github.com/user-attachments/assets/973fd3a9-adbf-42cb-ab21-78e5276f7d1e" />
<img width="1000" height="600" alt="log_loss_curve_mlp" src="https://github.com/user-attachments/assets/a7ff5bfb-78b3-46fc-9685-6fc66ce0faf6" />
<img width="1000" height="800" alt="roc_auc_curve_mlp" src="https://github.com/user-attachments/assets/bb99981c-6382-4acc-a56c-d5b9341b73df" />



### 3.5 MLPBP NN (MLP with Backpropagation)
* **Analysis**: Reached optimal loss at epoch 116. High performance was achieved, though minor confusion occurred between specific hand motions like 'turnover' and 'updown'.
* **Result**: Recorded **94.2%** accuracy.
<img width="2000" height="800" alt="first_layer_weights_mlpBP" src="https://github.com/user-attachments/assets/c6e81e97-ffe9-44df-bb23-7945cc67274c" />
<img width="1280" height="960" alt="logloss_mlpBP_epochs" src="https://github.com/user-attachments/assets/9950533c-5016-4bc1-af78-5b615afaa054" />
<img width="1800" height="800" alt="mlpBP_architecture_mlpBP" src="https://github.com/user-attachments/assets/a293de97-e62f-4c6e-85ea-ce53548555e0" />
<img width="1280" height="960" alt="roc_auc_mlpBP_test" src="https://github.com/user-attachments/assets/4c0e1c42-32cc-43f2-b04c-5f4ccd8954c7" />

---

## 4. Discussion & Conclusion

### Algorithm Performance Summary
| Classifier | Test Accuracy | Note |
| :--- | :--- | :--- |
| **Decision Tree** | 41.3% | Significant Underfitting |
| **Random Forest** | 95.2% | High reliability; Feature importance identifiable |
| **SVM** | 95.2% | Stable boundary-based classification |
| **MLP NN** | **99.6%** | **Best model for this dataset** |
| **MLPBP NN** | 94.2% | Good performance with minor confusion |

### Final Conclusion
The experimental results indicate that the rule-based Decision Tree has clear limitations in classifying complex IMU patterns. In contrast, the **Artificial Neural Network (MLP)** effectively learned the high-dimensional features of the sensor data, demonstrating near-perfect classification performance. While **Random Forest** and **SVM** are excellent alternatives if model lightness is required, **MLP** is recommended when maximum precision is the priority.

**Author:** [yuyoung Hwang]
**Date:** 2026-01-13