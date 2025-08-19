# 🩺 IoT-Based Remote Healthcare Monitoring System

## 🔹 Overview
This project is an IoT-based **remote healthcare monitoring platform** that continuously measures vital health parameters and applies **machine learning algorithms** for anomaly detection.  

Built using **ESP8266, MAX30100, and AD8232 sensors**, the system monitors:
- Heart Rate (HR)  
- Oxygen Saturation (SpO₂)  
- ECG  
- Blood Pressure (via PTT estimation)  

## 🔹 System Architecture
![IoT Healthcare Monitoring Architecture](docs/iot_healthcare_architecture.png)

## 🔹 Features
- 📡 Real-time data collection with ESP8266 → **ThingSpeak Cloud**  
- 🤖 ML models for anomaly detection: **SVM, Random Forest, Naive Bayes, CatBoost**  
- 🩺 **KNN-based imputation** to fix noisy sensor values  
- 📊 Visualization & analysis via Google Colab notebooks  
- 🚑 Supports early detection and preventive healthcare  

## 🔹 Repository Structure
```
/hardware     # Circuit diagrams, sensor setup images
/firmware     # Arduino/ESP8266 source code
/notebooks    # Google Colab ML notebooks
/docs         # Report, flowcharts, and diagrams
```

## 🔹 Author
👨‍💻 **Sai Sudarshan S**  
B.Tech CSE | IoT & ML Enthusiast | Published Author (CRC Press)
