# MARIADB-HACKTHON
# 🚗 Smart Fuel Theft Detection & Monitoring System with ML  

![MariaDB](https://img.shields.io/badge/Database-MariaDB-blue)  
![RaspberryPi](https://img.shields.io/badge/Hardware-Raspberry%20Pi-red)  
![MachineLearning](https://img.shields.io/badge/AI-ML-green)  
![Status](https://img.shields.io/badge/Status-Prototype-success)  

## 📌 Overview  
This project is an **IoT + ML-based fuel theft detection and monitoring system** built using **Raspberry Pi 5, fuel-level sensors, MariaDB, and Machine Learning**.  
It continuously monitors vehicle fuel levels, detects abnormal drops, triggers on-site alarms, sends **real-time alerts to a mobile app**, and stores all data in MariaDB for analysis.  
Using ML, it predicts consumption patterns, detects anomalies, and provides **fuel analytics dashboards** for smarter decision-making.  

## 🎯 Objective  
To develop an **affordable, scalable, and intelligent solution** that prevents fuel theft, improves fuel management, and reduces financial losses for individuals, transport operators, and logistics companies.  

## ✨ Features  
- 📊 Real-time fuel monitoring with sensors  
- 🚨 Theft/leakage detection with threshold + ML anomaly detection  
- 🔔 On-site alarm + real-time mobile alerts  
- 🗄️ Data storage & analytics using MariaDB  
- 🤖 Machine Learning for predictive fuel consumption & anomaly detection  
- 📱 Dashboard with fuel usage trends and theft history  

## 🛠️ Tech Stack  
**Hardware:** Raspberry Pi 5, Fuel-Level Sensor (Ultrasonic/Float), Buzzer  
**Software:** Python, MariaDB, Machine Learning (scikit-learn / TensorFlow), Flask/React for dashboard, Firebase (optional hybrid)  
**Database:** MariaDB (local / SkySQL for cloud scaling)  

## ⚙️ Requirements  

### Hardware  
- Raspberry Pi 5  
- Fuel-Level Sensor  
- Buzzer/Alarm module  
- Optional: GPS module for future tracking  

### Software  
- Python 3  
- MariaDB Server / MariaDB SkySQL  
- Required libraries:  
  ```bash
  pip install mariadb RPi.GPIO scikit-learn flask

### Usage
 
Start Raspberry Pi and run the script.
Monitor fuel levels in real-time.
If theft or leakage occurs:
Alarm is triggered on-site.
Mobile app receives instant notification.
Data is stored in MariaDB for future analysis.
Dashboard displays fuel usage patterns, theft history, and ML-based predictions.

### Applications

 Fleet Management Companies – prevent losses across multiple vehicles
 Public Transport Systems – ensure accountability
 Private Vehicle Owners – affordable theft protection
 Industrial Logistics – track and optimize large fleets

### Final Result

The final prototype is a working IoT + ML system that:
Detects and prevents fuel theft in real-time
Stores and analyzes sensor data in MariaDb
Uses ML to predict consumption & detect anomalies
Provides a dashboard for fuel analytics and history

### Future Plans

Deploy on MariaDB SkySQL for large-scale cloud integration
Add GPS integration for location-based theft tracking
Expand ML models for driver behavior & advanced predictions
Build AI-powered dashboards with data visualization
Explore commercialization for logistics & transport industries



