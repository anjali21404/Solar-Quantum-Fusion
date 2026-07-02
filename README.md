# ☀️ Solar Quantum Fusion

An AI-powered hybrid deep learning framework for accurate solar radiation prediction using environmental and temporal features.

# 📖 Overview

**Solar Quantum Fusion** is a hybrid Artificial Intelligence framework designed to accurately predict **solar radiation** using meteorological and temporal parameters.

The project combines **CNN, BiLSTM, Attention Mechanism, Transformer, and XGBoost Residual Learning** to capture complex weather patterns and improve prediction accuracy.

The application features an interactive **Streamlit dashboard** where users can enter environmental parameters, visualize feature contributions, and download prediction history.

---

# ✨ Features

- ☀️ Accurate Solar Radiation Prediction
- 🤖 Hybrid Deep Learning Architecture
- 📊 Interactive Streamlit Dashboard
- 🌡️ Real-Time Weather Parameter Inputs
- 📈 Feature Importance Visualization
- 📁 Download Prediction History
- ⚙️ Automated Data Preprocessing
- 🎨 Modern Responsive UI

---

# 🏗️ Project Architecture

```text
                 Weather Parameters
                         │
                         ▼
              Data Preprocessing Pipeline
     ───────────────────────────────────────
     • Feature Engineering
     • Outlier Handling
     • Date-Time Processing
     • Cyclical Encoding
     ───────────────────────────────────────
                         │
                         ▼
                 Hybrid AI Framework
     ───────────────────────────────────────
              CNN Feature Extractor
                      │
                  BiLSTM Layer
                      │
              Attention Mechanism
                      │
                 Transformer Encoder
                      │
            XGBoost Residual Learner
     ───────────────────────────────────────
                         │
                         ▼
           Solar Radiation Prediction
                         │
                         ▼
             Interactive Streamlit Dashboard
```

---

# 🧠 Technologies Used

| Category | Technology |
|-----------|------------|
| Language | Python |
| Framework | Streamlit |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow / Keras |
| Models | CNN, BiLSTM, Attention, Transformer, XGBoost |
| Visualization | Matplotlib |
| Data Processing | Pandas, NumPy |
| Model Storage | Pickle |

---

# 📂 Project Structure

```text
Solar-Quantum-Fusion/
│
├── app.py
├── solar_pipeline.pkl
├── requirements.txt
├── README.md
│
├── dataset/
│   └── SolarPrediction.csv
│
├── notebooks/
│   └── model_training.ipynb
│
└── assets/
```

---

# ⚙️ Data Preprocessing

The preprocessing pipeline performs:

- Date-Time Feature Extraction
- Day Length Calculation
- Hour, Month & Day of Year Extraction
- Cyclical Feature Encoding using Sine & Cosine Transformations
- IQR-Based Outlier Handling
- Feature Engineering
- Data Preparation for Model Prediction

---

# 📥 Input Parameters

The model accepts the following environmental parameters:

- 🌡️ Temperature
- 🌬️ Pressure
- 💧 Humidity
- 💨 Wind Speed
- 🧭 Wind Direction
- 📅 Date
- 🕒 Time
- 🌅 Sunrise Time
- 🌇 Sunset Time

---

# 📤 Output

The application generates:

- ☀️ Predicted Solar Radiation (W/m²)
- 📊 Feature Importance Visualization
- 📁 Downloadable Prediction History (CSV)

---

# 🚀 Installation

### Clone the repository

```bash
git clone https://github.com/yourusername/Solar-Quantum-Fusion.git
```

### Navigate into the project

```bash
cd Solar-Quantum-Fusion
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the application

```bash
streamlit run app.py
```

---

# 📊 Dashboard Modules

## 🏠 Home

- Project Overview
- Feature Highlights
- Dashboard Introduction

---

## ☀️ Prediction

- Weather Parameter Input
- Real-Time Prediction
- Prediction Summary

---

## 📈 Insights

- Feature Importance Chart
- Prediction Analysis

---


# 🎯 Applications

- Renewable Energy Forecasting
- Solar Power Plant Optimization
- Smart Grid Systems
- Weather Forecasting
- Sustainable Energy Planning
- Energy Management Systems

---




# 📸 Screenshots

## 🏠 Home Page
<img width="1280" height="562" alt="image" src="https://github.com/user-attachments/assets/6c670529-4ff8-4c01-a723-a672de927c8a" />


---

## ☀️ Prediction Page
<img width="1280" height="498" alt="image" src="https://github.com/user-attachments/assets/20f57404-56bb-4415-94aa-0b17ee9ef0b3" />

---

## 📊 Insights
<img width="1280" height="550" alt="image" src="https://github.com/user-attachments/assets/e2053c60-0d7e-47e8-b9ba-6dfe01a8fafe" />

---


