# Audio Event Classification Using a USB Microphone on Raspberry Pi Zero 2 W  
### MFCC Feature Extraction and 1D CNN-Based Audio Classification

---

## 1. Overview

This project focuses on building an **audio event classification system** using a **USB microphone connected to a Raspberry Pi Zero 2 W**.  
The objective is to collect short audio signals, extract meaningful features, and classify different sound events using a **1D Convolutional Neural Network (CNN)**.

The complete workflow includes:
- USB microphone setup on Raspberry Pi
- Audio data collection for predefined sound classes
- MFCC-based feature extraction with fixed-length segmentation
- CNN model training and evaluation
- Performance analysis using confusion matrix and learning curves
- Exporting the trained model to TensorFlow Lite for embedded deployment

---

## 2. Experimental Environment

### 2.1 Hardware
- Raspberry Pi Zero 2 W  
- USB Microphone (USB Audio Device)  
- USB OTG Adapter  

### 2.2 Software
- Raspberry Pi OS (Linux)
- Python 3.x
- TensorFlow / Keras
- Librosa
- NumPy
- Scikit-learn
- Matplotlib / Seaborn

---

## 3. USB Microphone Configuration

Since the Raspberry Pi Zero 2 W does not include a built-in microphone, an external USB microphone was used as the primary audio input device.  
The operating system was configured to recognize and prioritize this USB audio device for sound capture.

Microphone sensitivity and capture gain were adjusted to ensure a clear input signal without saturation or clipping.  
A short test recording confirmed that the microphone setup was functioning correctly before proceeding with dataset collection.

![IMG_4815](https://github.com/user-attachments/assets/8835028c-44a0-4ff2-a95d-b4d58e638119)

---

## 4. Dataset Construction

All audio data used in this study were **directly recorded on the Raspberry Pi Zero 2 W** using an external USB microphone.  
The microphone was physically connected to the Raspberry Pi via a USB OTG interface, and audio signals were captured locally on the device using Python-based recording scripts.

This ensures that the dataset reflects **realistic input conditions of an embedded system**, including hardware limitations, ambient noise, and on-device audio capture characteristics, rather than studio-quality or PC-recorded audio.

![IMG_4812](https://github.com/user-attachments/assets/d4a4abea-09bc-4c81-9b5f-f5e7c23290ee)

### 4.1 Audio Classes

Five distinct audio event classes were defined:

| Class |
|------|
| clap |
| cough |
| knock |
| wave |
| whisle |

Each class contains **three raw audio recordings** captured using the USB microphone.

[Raw Dataset](https://github.com/yuyoung02/UNLV/tree/main/20260116/day9/dataset)

---

### 4.2 Segmentation Strategy

Because of the limited number of raw recordings, each audio file was divided into overlapping segments to increase the number of training samples.

- Segment duration: **0.5 seconds**
- Overlap between segments: **0.25 seconds**

After segmentation, a total of **105 audio samples** were generated.

---

## 5. Feature Extraction

### 5.1 MFCC Parameters

Each audio segment was converted into **Mel-Frequency Cepstral Coefficients (MFCCs)** using the following parameters:

- Sampling rate: **22,050 Hz**
- Number of MFCC coefficients: **40**
- Fixed time steps: **22 frames**

All MFCC matrices were resized or padded to maintain a consistent input shape of: (22, 40)


This fixed-size representation ensures compatibility with CNN-based models.

---

## 6. CNN Model Design

### 6.1 Network Architecture

A **1D Convolutional Neural Network** was implemented with the following structure:

- Two convolutional layers for temporal feature extraction
- Max-pooling layers to reduce dimensionality
- Dropout layers for regularization
- Fully connected layers for classification
- Softmax output layer for multi-class prediction

The input to the model is a `(22 × 40)` MFCC feature map.

---

### 6.2 Training Configuration

- Optimizer: Adam  
- Loss function: Categorical Cross-Entropy  
- Batch size: 32  
- Epochs: 30  
- Train/Test split: 80% / 20% (stratified)

---

## 7. Training and Validation Results

### 7.1 Accuracy and Loss Trends

<img width=100% alt="image" src="https://github.com/user-attachments/assets/1a1d794f-2cc7-48a9-91d8-bce9b7340580" />

The training process shows:
- Gradual improvement in training accuracy across epochs
- Validation accuracy stabilizing between **65% and 75%**
- Continuous decrease in both training and validation loss
- No severe overfitting, despite the small dataset size

These trends indicate that the model learned meaningful acoustic patterns from the MFCC features.

---

## 8. Confusion Matrix Analysis

<img width=100% alt="image" src="https://github.com/user-attachments/assets/5c099359-793e-472f-b3f7-c497a3b4dc03" />

The confusion matrix reveals:
- **Knock** and **wave** classes achieved high classification accuracy
- Some **clap** and **cough** samples were misclassified as **wave**
- **Whisle** occasionally overlapped with **wave**

This suggests that certain sound classes share similar temporal or spectral characteristics, particularly in short audio segments.

---

## 9. Model Export and Deployment Readiness

The trained CNN model was successfully converted to **TensorFlow Lite (TFLite)** format.  
This lightweight model format enables deployment on embedded and edge devices such as Raspberry Pi for real-time inference.

---

## 10. Limitations and Future Improvements

### 10.1 Limitations
- Very small number of original recordings per class
- Limited variation in speakers and recording environments
- No explicit data augmentation or normalization techniques applied

### 10.2 Future Work
- Increase dataset size with more recordings
- Apply audio data augmentation techniques
- Explore log-mel spectrograms and 2D CNN architectures
- Implement real-time inference on Raspberry Pi
- Evaluate lightweight TinyML models for performance comparison

---

## 11. Conclusion

This project demonstrates a complete **audio event classification pipeline** using a USB microphone on Raspberry Pi Zero 2 W.  
Despite a limited dataset, the CNN-based approach achieved reasonable performance and produced a deployable TFLite model.

The experiment confirms the feasibility of combining **MFCC feature extraction** with **CNN-based classification** for embedded audio recognition applications, forming a strong foundation for future real-time IoT and edge AI systems.

---

[Data Analysis Code](https://github.com/yuyoung02/UNLV/blob/main/20260116/day9/day9.ipynb)

