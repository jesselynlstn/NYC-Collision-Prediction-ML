# Leveraging Machine Learning for Borough-Level Accident Prediction in NYC

This project applies **machine learning and time-series modelling** to predict accident frequency and severity across **New York City boroughs**.  
Using data from the **NYC Open Data – Motor Vehicle Collisions** dataset (2014–2024), the project builds ARIMA and LSTM models to forecast future collision trends.  
These insights help **insurance companies** and **city planners** improve risk assessment, premium pricing, and resource allocation.

---

## 📘 Project Overview
The dataset includes over **2.1 million collision records** with variables such as crash date, time, location, contributing factors, and severity.

Key objectives:
- Predict borough-level accident frequency and severity.
- Compare ARIMA and LSTM performance.
- Provide actionable insights for insurers and policymakers.

---

## ⚙️ Methodology

### 🔹 Data Preparation
- Cleaned and filtered 2.1M records → 1.46M valid entries.
- Engineered new features:
  - `Severity` (Mild, Moderate, Severe)
  - `Reason` (Driver Behaviour, Distraction, Impairment, etc.)
  - `rush_hour`, `Weekend`, `Number of Vehicles`

### 🔹 Data Analysis
- Analysed temporal and geographic patterns of accidents.
- Compared **holiday vs non-holiday** collision rates.
- Visualised borough trends and top causes.

### 🔹 Prediction Models
- **ARIMA**: Time-series forecasting for borough-level accidents  
  → RMSE (Test): 5.93, R²: 0.82  
- **LSTM**: Captured sequential patterns in crash trends  
  → Comparable performance, more robust to non-linearities

---

## 🧠 Key Insights
- **Driver behaviour** is the leading cause of accidents.
- Non-holidays show **higher collision frequency** than holidays.
- **Brooklyn and Queens** are the most accident-prone boroughs.
- Temporal and geographic features enhance model interpretability.

---

## 🛠️ Tech Stack
- **Python**, **Pandas**, **NumPy**, **Matplotlib**, **Seaborn**
- **Statsmodels** (ARIMA)
- **TensorFlow / Keras** (LSTM)
- **Jupyter Notebook**

---

## 📚 Context
Developed as part of the **UCL MSc Business Analytics – MSIN0143 Predictive Analytics (Group Project)**.

---

## 👩‍💻 Team
- Jesselyn Lastantini  
- Gurmeet Kaur  
- Chris Talamo  
- Atin Dhawan

