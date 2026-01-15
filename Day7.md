# Microphone Audio Signal Analysis

## 1. What was completed in today’s class?

In today’s class, we studied sensor data processing techniques used in **Embedded Machine Learning**, focusing on **IMU** and **Microphone (Audio) signals**.

- **IMU**
  - RPI ZW2 and IMU analysis
- **Microphone**
  - Audio data collection using M5Core2
  - Audio signal characteristics analysis
  - FFT (Fast Fourier Transform)
  - Spectrogram analysis
  - MFCC (Mel-Frequency Cepstral Coefficients)
  - Frequency filtering (Low-pass, High-pass, Band-pass)

This report focuses on the **Microphone audio signal analysis** part.

---

## 2. Audio Data Collection Process

### 2.1 Hardware Setup

- **Device**: M5Stack Core2  
- **Sensor**: Built-in microphone  
- **Connection**: USB connection to host computer  

The M5Core2 was used as an embedded edge device to directly capture real-world audio signals, which is a common data acquisition approach in embedded machine learning systems.

---

### 2.2 Recording Procedure

1. Initialize the microphone on the M5Core2.
2. Record environmental audio signals.
3. Save the recorded signal as a **`.wav` file**.
4. Transfer the file to a host computer for signal processing.

The `.wav` format preserves raw waveform data and sampling rate information, making it suitable for FFT, spectrogram, and MFCC analysis.

<img src="https://github.com/user-attachments/assets/e008c12e-11de-4583-9464-a1695646f9be" width="80%">

**Raw Data** :

[Raw Data](https://github.com/yuyoung02/UNLV/tree/main/20260114/inmp441/raw%20data)

---

## 3. Audio Characteristics Analysis

The recorded audio file was analyzed using Librosa to understand its basic properties.

### 3.1 Audio File Information

- **File name**: `rec_4648.wav`
- **Sample Rate**: 16,000 Hz  
- **Duration**: 8.576 seconds  
- **Total Samples**: 137,216  
- **Channels**: Mono  

**Interpretation**
- A sample rate of 16 kHz is widely used for speech and environmental sound recognition.
- Mono audio reduces computational cost and is suitable for embedded systems.
- The signal length is sufficient for time–frequency analysis.

---

## 4. Time-Domain and Frequency-Domain Representation

### 4.1 Waveform and Spectrogram

<img width=100% alt="Waveform and Spectrogram" src="https://github.com/user-attachments/assets/fda846be-0d8e-4908-ad1f-fe62ab49372c" />

**Interpretation**
- The waveform shows alternating regions of silence and sound activity.
- The spectrogram visualizes how frequency components change over time.
- Most energy is concentrated in low to mid frequencies, typical for environmental sounds and speech.

---

## 5. Frequency Filtering and FFT Analysis

To analyze frequency characteristics more precisely, digital filters were applied.

### 5.1 Band-pass Filter

**FFT Result**
<img width=100% alt="Bandpass FFT" src="https://github.com/user-attachments/assets/7118ea03-bc89-4038-ad89-c97adf15f907" />

**Spectrogram Result**
<img width=100% alt="Bandpass Spectrogram" src="https://github.com/user-attachments/assets/672efb85-6ff9-4dda-bd10-41b9611b0b2b" />

**Interpretation**
- Frequency energy is concentrated within a specific band.
- Noise outside the target frequency range is effectively removed.
- Best suited for extracting features for audio classification.

---

### 5.2 Low-pass Filter

**FFT Result**
<img width=100% alt="Lowpass FFT" src="https://github.com/user-attachments/assets/b8b88fd0-1b3d-4f7b-b9f2-bdeec1fdde03" />

**Spectrogram Result**
<img width=100% alt="Lowpass Spectrogram" src="https://github.com/user-attachments/assets/36e82aee-28aa-406f-99cd-461d54b5d91e" />

**Interpretation**
- Low-frequency components dominate the signal.
- High-frequency details are suppressed.
- Useful for noise reduction and signal smoothing.

---

### 5.3 High-pass Filter

**FFT Result**
<img width=100% alt="Highpass FFT" src="https://github.com/user-attachments/assets/68e7b21c-261f-4217-a9da-dc4e8a8887a2" />

**Spectrogram Result**
<img width="821" height="547" alt="Highpass Spectrogram" src="https://github.com/user-attachments/assets/95cc91b3-53e7-42b8-b683-52b4cde8f6ea" />

**Interpretation**
- Low-frequency background noise is removed.
- High-frequency transient events are emphasized.
- Effective for detecting claps, taps, or knocks.

---

## 6. MFCC (Mel-Frequency Cepstral Coefficients) Analysis

MFCCs are compact features that represent the spectral envelope of audio signals and are widely used in speech and sound recognition tasks.

### 6.1 MFCC Characteristics

- **Number of coefficients**: 13  
- Captures perceptually meaningful frequency information
- Reduces dimensionality compared to raw spectrograms

### 6.2 MFCC Visualization

<img width=100% alt="MFCC Spectrogram" src="https://github.com/user-attachments/assets/c52ffbe5-3866-4bf1-bc84-3c278d7813bc" />

**Interpretation**
- MFCCs show how spectral features evolve over time.
- Lower coefficients capture overall spectral shape.
- Higher coefficients represent finer spectral details.
- MFCCs are well-suited for embedded ML models due to their efficiency.

---

## 7. Result Summary

- The waveform shows when sound events occur.
- The spectrogram and FFT reveal dominant frequency components.
- Band-pass filtering removes unnecessary noise and preserves key audio features.
- MFCC provides a compact and machine-learning-friendly representation of sound.
- This pipeline converts raw audio into meaningful features suitable for embedded ML.

---

## 8. Overall Comparison

| Method | Domain | Purpose |
|------|------|--------|
| Waveform | Time | Activity and silence detection |
| FFT | Frequency | Frequency component analysis |
| Spectrogram | Time–Frequency | Frequency evolution over time |
| MFCC | Feature | Compact ML-ready representation |

---

## 9. Conclusion

Using audio data recorded with **M5Stack Core2**, multiple signal analysis techniques were applied:

- Waveform analysis reveals temporal sound patterns.
- FFT and spectrogram highlight frequency characteristics.
- Band-pass filtering provides the clearest feature isolation.
- MFCCs offer an efficient representation for embedded machine learning.

These techniques form a complete pipeline for **audio-based embedded ML systems**.

---

