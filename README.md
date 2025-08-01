# 🌠 PulseAI — The Star Classifier

## 🚀 Project Overview

**PulseAI** is an interactive web-based application that classifies **pulsar stars** vs **non-pulsars** using a suite of **Support Vector Machine (SVM)** models. Pulsars are rapidly rotating neutron stars emitting beams of electromagnetic radiation — and identifying them is critical in modern astrophysics.

Using features derived from **integrated pulse profiles** and **DM-SNR curves**, PulseAI enables dynamic model selection, live predictions, and insightful visual analytics for pulsar classification.

---

## ✨ Features

- 🔧 **Multiple Input Modes**  
  - Manual star entry with dynamic form
  - File upload (.csv)
  - Live API-based input (token-authenticated)
  - Live stream data

- 🤖 **Flexible Model Selection**  
  Choose from 10+ SVM models (RBF, Linear, Polynomial, Sigmoid kernels with varying `C` values)

- 📊 **Real-Time Data Stream Simulation**  
  Simulate continuous star classification and monitor live predictions

- 📉 **Live Metrics and Evaluation**  
  - Accuracy  
  - Precision  
  - Recall  
  - F1 Score  
  - Support  
  - Confusion Matrix (with heatmap visualization)

- 🖼️ **Interactive Visuals**  
  - Confusion matrix heatmaps (manual + data stream)
  - Stylized UI with dynamic form generation and sidebar metrics

- 💾 **Pretrained Models**  
  Models saved via Pickle and auto-loaded from `models/` directory

---

## 🧱 Technology Stack

- **Python** — Core language  
- **Streamlit** — UI framework for real-time web apps  
- **Scikit-learn** — Model training and evaluation  
- **Pandas** — Data manipulation  
- **Pickle** — Model serialization  
- **Seaborn / Matplotlib** — Data visualization  

---

## ⚙️ How to Run PulseAI

1. **Clone the repository**
   ```bash
   git clone https://github.com/prathameshc09/pulseai
   cd pulseai

2. **Install Dependencies**
   pip install -r requirements.txt

3. **Start the app**
   streamlit run app.py
