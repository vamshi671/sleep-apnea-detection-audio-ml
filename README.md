# 💤 Real-Time Sleep Apnea Detection using Audio (ML + Raspberry Pi)

## 📌 Overview

This project implements a **real-time sleep apnea detection system** using respiratory audio signals.

It uses **MFCC feature extraction + Random Forest classifier** to detect apnea events and is designed to run on **Raspberry Pi for real-time monitoring**.

---

## 🎯 Features

* 🎙️ Audio-based (non-contact detection)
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
├── model/
│   └── apneadetection.joblib
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 📊 Dataset

Dataset used: **PSG-Audio – Apnea Dataset (Kaggle)**

⚠️ Not included in this repository due to size and licensing.

---

## 🧠 Model

* Feature Extraction: MFCC
* Classifier: Random Forest
* Accuracy: ~85%
* Recall (Apnea): ~0.91

---

## ⚙️ Workflow

1. Audio capture (microphone)
2. Preprocessing
3. MFCC extraction
4. Classification
5. Alert generation

---

## 📈 Performance

* Accuracy: ~85%
* Processing time: ~120 ms per frame
* Real-time capable

---

## 🖥️ Tech Stack

* Python
* Librosa
* Scikit-learn
* NumPy, Pandas
* Matplotlib

---

## ▶️ How to Run

### Install dependencies

```
pip install -r requirements.txt
```

### Run notebook

```
apneafinal.ipynb
```

---

## 📌 Future Scope

* Deep learning models (CNN)
* Noise handling
* IoT integration
* SpO2 sensor fusion

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
