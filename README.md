# 🩺 SHRAVAN
### Smart Health Risk Assessment & Vital Anomaly Network

<p align="center">
  <img src="assets/logo.png" alt="SHRAVAN Logo" width="180"/>
</p>

<p align="center">
  <strong>AI-Powered Fall Detection & Elderly Healthcare Monitoring System</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue.svg">
  <img src="https://img.shields.io/badge/Platform-Windows-green.svg">
  <img src="https://img.shields.io/badge/License-MIT-yellow.svg">
  <img src="https://img.shields.io/badge/AI-Machine%20Learning-orange.svg">
  <img src="https://img.shields.io/badge/IoT-ESP32-red.svg">
</p>

---

# 📖 Overview

**SHRAVAN** is an AI and IoT powered healthcare monitoring system designed to improve the safety and independence of elderly individuals.

The system continuously monitors body movement using wearable sensors and applies Machine Learning algorithms to detect:

- Falls
- Abnormal movements
- High-impact events
- Activity recognition
- Sensor anomalies

A real-time desktop dashboard visualizes live sensor readings, historical data, alerts, and analytics, enabling caregivers to respond immediately during emergencies.

---

# ✨ Key Features

## 🚶 Real-Time Activity Recognition

- Walking
- Standing
- Sitting
- Running
- Lying Down

---

## 🚨 Intelligent Fall Detection

The system automatically detects:

- Forward Falls
- Backward Falls
- Side Falls
- Sudden Impact

Instant emergency alerts are generated whenever a fall is detected.

---

## 🤖 AI-Based Anomaly Detection

Machine Learning models identify abnormal body movements beyond normal human activity.

Examples include:

- Sudden jerks
- Irregular motion
- Abnormal acceleration
- Unexpected posture changes

---

## 📊 Live Health Dashboard

A modern PyQt dashboard provides:

- Live Accelerometer Data
- Live Gyroscope Data
- Current Activity
- Current Fall Status
- Sensor Health
- Alert Notifications

---

## 📁 Event Logging

All events are automatically stored locally for later review including:

- Falls
- Impacts
- Detected anomalies
- Timestamp
- Activity type

---

# 🛠️ Technology Stack

| Category | Technology |
|-----------|------------|
| Language | Python |
| GUI | PyQt6 |
| ML | Scikit-Learn |
| Data Processing | Pandas |
| Numerical Computing | NumPy |
| Visualization | Matplotlib |
| Database | SQLite |
| Hardware | ESP32 |
| Sensors | MPU6050 IMU |
| Communication | Serial / USB |

---

# 📂 Project Structure

```
SHRAVAN/
│
├── dashboard.py
├── main.py
├── models/
│   ├── anomaly_model.pkl
│   ├── activity_model.pkl
│
├── database/
│   └── events.db
│
├── assets/
│   ├── logo.png
│   └── icons/
│
├── sensor/
│   └── esp32_firmware.ino
│
├── utils/
│
├── README.md
│
└── requirements.txt
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/SHRAVAN.git
```

Move into project directory

```bash
cd SHRAVAN
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
python dashboard.py
```

---

# 📦 Requirements

```
PyQt6
numpy
pandas
matplotlib
scikit-learn
pyserial
sqlite3
joblib
```

Install manually

```bash
pip install PyQt6 numpy pandas matplotlib scikit-learn pyserial joblib
```

---

# 🖥️ Dashboard Features

## 📈 Live Monitoring

✔ Accelerometer Values

✔ Gyroscope Values

✔ Current Activity

✔ Fall Detection Status

✔ Sensor Connection Status

✔ Real-Time Alerts

---

## 📊 Analytics

- Activity Distribution
- Historical Event Timeline
- Alert Trends
- Daily Statistics
- Fall Frequency
- Anomaly Detection Summary

---

## 🚨 Alerts

The dashboard generates three types of alerts:

### 🟥 Fall Alerts

Immediate notification when a fall is detected.

---

### 🟧 Impact Alerts

High acceleration events indicating possible injury.

---

### 🟨 Anomaly Alerts

Machine learning detects unusual movement patterns.

---

# 🧠 Machine Learning Pipeline

The system processes incoming sensor data through the following stages:

```
Sensor Data
      │
      ▼
Feature Extraction
      │
      ▼
Activity Classification
      │
      ▼
Anomaly Detection
      │
      ▼
Fall Detection
      │
      ▼
Alert Generation
      │
      ▼
Dashboard Display
```

---

# 📊 Sample Dashboard Metrics

- Live Accelerometer (X, Y, Z)
- Live Gyroscope (X, Y, Z)
- Magnitude Graph
- Activity Timeline
- Alert History
- Daily Activity Distribution
- Fall Count
- Sensor Status

---

# 📷 Screenshots

## Dashboard

```
(Add dashboard screenshot here)

assets/dashboard.png
```

---

## Analytics

```
(Add analytics screenshot here)

assets/analytics.png
```

---

## Alert Window

```
(Add alert screenshot here)

assets/alerts.png
```

---

# 🎯 Future Improvements

- 📲 SMS Emergency Alerts
- 💬 WhatsApp Integration
- 📍 Live GPS Tracking
- 👨‍👩‍👧 Caregiver Mobile App
- ☁ Cloud Database Support
- 🧠 AI Predictive Risk Scoring
- ⌚ Smartwatch Integration
- 🎙 Voice Emergency Assistant
- 📡 IoT Cloud Dashboard
- 🌐 Remote Monitoring Portal
- 🩺 Integration with Wearable Health Sensors
- ❤️ Heart Rate & SpO₂ Monitoring
- 🔋 Low Power Optimization
- 📈 Predictive Health Analytics

---

# 🚀 Roadmap

## Version 1.0

- Live Dashboard
- Fall Detection
- Activity Recognition
- SQLite Logging

---

## Version 2.0

- ESP32 Wireless Streaming
- SMS Alerts
- GPS Tracking

---

## Version 3.0

- Mobile Application
- Cloud Synchronization
- Caregiver Portal

---

## Version 4.0

- AI Predictive Risk Engine
- Smartwatch Support
- Voice Assistant

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository

2. Create your feature branch

```bash
git checkout -b feature/NewFeature
```

3. Commit your changes

```bash
git commit -m "Added New Feature"
```

4. Push to the branch

```bash
git push origin feature/NewFeature
```

5. Open a Pull Request

---

# 👨‍💻 Authors

Developed with ❤️ to promote **elderly safety, independent living, and AI-assisted healthcare monitoring.**

### Team SHRAVAN

**AI • IoT • Machine Learning • Healthcare • Safety Technology**

---

# 📜 License

This project is licensed under the **MIT License**.

Feel free to:

- Use
- Modify
- Improve
- Distribute
- Contribute

while retaining the original license.

---

# ⭐ Support

If you found this project useful:

⭐ Star the repository

🍴 Fork the repository

🛠️ Contribute improvements

🐞 Report issues

📢 Share with others

---

# ❤️ Our Mission

> **Making elderly care smarter, safer, and more accessible through Artificial Intelligence and IoT.**

Together, we can build technology that saves lives.

---

## Releases

No releases published.

---

## Packages

No packages published.

---

<p align="center">
Made with ❤️ by Team SHRAVAN
</p>
