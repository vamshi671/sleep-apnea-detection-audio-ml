# 💤 Real-Time Sleep Apnea Detection using Audio (ML + Raspberry Pi)

## 📌 Overview

This project implements a **real-time sleep apnea detection system** using respiratory audio signals.

It uses **MFCC (Mel Frequency Cepstral Coefficients)** and a **Random Forest classifier** to detect apnea events and is designed for **low-cost real-time deployment on Raspberry Pi**.

---

## 🎯 Features

* 🎙️ Non-contact audio-based detection
* ⚡ Real-time processing
* 🧠 Machine Learning (Random Forest)
* 📊 MFCC feature extraction
* 🚨 Apnea alert system
* 💻 Fully offline system

---

## 📂 Project Structure

```
sleep-apnea-detection-audio-ml/
│
├── notebooks/
│   ├── apneafinal.ipynb
│   ├── dataset_explore.ipynb
│   ├── model_training.ipynb
│
├── model/                # (model not included)
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 📊 Dataset

Dataset used: **PSG-Audio – Apnea Dataset (Kaggle)**

⚠️ Note:

* Dataset is NOT included due to size and licensing
* Download manually from Kaggle

---

## 📦 Model File

The trained model (`apneadetection.joblib`) is NOT included due to GitHub size limits.

### 👉 To generate model:

1. Run:

```
model_training.ipynb
```

2. Model will be saved as:

```
model/apneadetection.joblib
```

---

## 🧠 Model Details

* Feature Extraction: **MFCC**
* Classifier: **Random Forest**
* Accuracy: ~85%
* Recall (Apnea): ~0.91

---

## ⚙️ Workflow

1. Capture breathing audio
2. Preprocess signal
3. Extract MFCC features
4. Classify using ML model
5. Trigger alert if apnea detected

---

## 📈 Performance

* Accuracy: ~85%
* Processing time: ~120 ms per frame
* Real-time capable on Raspberry Pi

---

## 🖥️ Tech Stack

* Python
* NumPy, Pandas
* Librosa
* Scikit-learn
* Matplotlib
* Joblib

---

## ▶️ How to Run (Local)

### Install dependencies

```
pip install -r requirements.txt
```

### Run notebook

```
apneafinal.ipynb
```

---

## 🍓 Running on Raspberry Pi

### 1️⃣ Setup Raspberry Pi

* Install Raspberry Pi OS
* Connect USB microphone

---

### 2️⃣ Install dependencies

```
sudo apt update
sudo apt install python3-pip -y
pip3 install -r requirements.txt
```

---

### 3️⃣ Copy project to Raspberry Pi

* Use USB / Git clone / SCP

---

### 4️⃣ Generate model (if not available)

Run:

```
model_training.ipynb
```

---

### 5️⃣ Run real-time detection

```
python3 your_script.py
```

(Use code from `apneafinal.ipynb` converted to script)

---

### 🎙️ Notes

* Keep microphone ~30–50 cm from user
* Ensure low background noise
* Real-time inference ~120 ms/frame

---

## 📌 Future Improvements

* Deep learning models (CNN/LSTM)
* Noise reduction
* IoT monitoring
* SpO2 integration

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
