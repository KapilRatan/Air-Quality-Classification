# 🌬️ Air Quality Classification using GRU (Deep Learning)

A research-driven project that utilizes **Recurrent Neural Networks (RNN)**—specifically **Gated Recurrent Units (GRU)**—to classify air quality levels based on environmental indicators. This system transforms raw pollutant data into readable air quality classes to assist in environmental monitoring.

## 📌 Project Overview
Air pollution is a global health crisis. This project focuses on **Environmental Monitoring** by tracking pollutants like Ozone ($O_3$) and Sulfur Dioxide ($SO_2$). Unlike traditional machine learning, this approach uses **Deep Learning (GRU)** to capture temporal dependencies in air quality data, providing highly accurate classifications ranging from "Good" to "Hazardous."

## 🚀 Features
* **Deep Learning Engine:** Built using a GRU architecture for efficient time-series classification.
* **Flask Web Interface:** A simple web app allowing users to input sensor data values and receive instant air quality class predictions.
* **Automated Preprocessing:** Includes custom scalers and label encoders to handle data normalization and categorical mapping.

## 🛠️ Methodology
The system follows a Deep Learning pipeline:
1. **Data Normalization:** Uses `MinMaxScaler` to scale pollutant values between 0 and 1.
2. **GRU Architecture:** A Sequential model with GRU layers, Dropout for regularization, and Dense layers for multi-class classification.
3. **Deployment:** The trained model (`.h5`) is served via a Flask backend (`app.py`).



## ⚙️ Installation & Setup

### 1. Install Dependencies
```bash
pip install pandas numpy tensorflow flask scikit-learn joblib matplotlib seaborn

### Run the Web Application
Bash
python app.py

### Open your browser and navigate to http://127.0.0.1:5000 to use the classifier.

📁 File Structureapp.py: 
Flask application for real-time prediction.GRUModel.py: The training script for the Deep Learning model.Air_Quality_Classified_Updated.csv: The primary dataset.model/: Directory containing air_quality_gru_model.h5, scaler.pkl, and label_encoder.pkl.templates/index.html: The web frontend.

📊 Dataset Pollutants: 
Ozone ($O_3$), Sulfur Dioxide ($SO_2$), etc.Target Classes: Class 1 (Good) to Class 5 (Hazardous).