# Machine Buddy – Predictive Maintenance for Industrial Equipment

## Project Overview
Machine Buddy is a predictive maintenance solution for industrial equipment built using machine learning techniques to predict equipment failures and maintenance requirements in advance. The project was developed during the 3-day **Hack Celestia Hackathon** at :contentReference[oaicite:0]{index=0}, where the focus was on creating an intelligent system capable of reducing downtime through proactive maintenance scheduling.

The system combines machine learning models with a full-stack interactive web application to provide real-time monitoring, Remaining Useful Life (RUL) prediction, maintenance alerts, and scheduling support for industrial environments.

---

## Problem Statement
**Predictive Maintenance for Industrial Equipment Using Machine Learning**

---

## Objectives
- Develop a predictive maintenance solution for industrial equipment.
- Predict equipment failures and maintenance needs in advance.
- Enable proactive maintenance scheduling to minimize downtime.

---

## Dataset Source
The dataset used for this project is the **NASA CMAPSS Jet Engine Simulated Dataset**.  
It contains multiple multivariate time-series datasets, where each series represents sensor readings from different engines operating under varying conditions.

---

## Data Preprocessing
The following preprocessing techniques were applied before model training:

- Feature Reduction
- Handling Missing Values
- Min-Max Scaling

---

## Model Training (RUL Prediction)
The following machine learning models were trained for Remaining Useful Life (RUL) prediction:

- XGBoost Regressor
- Random Forest Regressor
- Decision Tree Regressor

---

## Interactive Web Application Features

### Real-Time Monitoring & Prediction
- Real-time sensor data visualization
- Remaining Useful Life (RUL) prediction dashboard

### User Management
- User authentication and access control

### Alerts & Notifications
- Browser-based alerts
- Telegram notification integration

### Maintenance Scheduling
- Personalized maintenance calendar
- Maintenance planning and tracking

### Analytics & Reporting
- Static plots and performance dashboards
- Feedback and reporting system

---

## Technology Stack
- React.js
- Flask
- Node.js
- MongoDB
- Telegram Bot API
- React Chart.js

---

## Model Performance
Among all trained models, **XGBoost** achieved the best performance with an **R² Score of 0.65**, demonstrating strong predictive capability for industrial maintenance forecasting.

---

## Conclusion
- XGBoost delivered the highest predictive accuracy among the tested models.
- The web application provides an end-to-end predictive maintenance workflow including monitoring, prediction, scheduling, and alerts.
- Continuous improvements and user feedback can further enhance system reliability and industrial adaptability.

---

## Repository Contents
The repository contains:
- Machine Learning Model Code
- Backend APIs
- Frontend Web Application
- Documentation
- Experimental Results

---

## Note
Detailed implementation, documentation, and project results are available in the repository.  
Contributions, suggestions, and feedback are always welcome.
