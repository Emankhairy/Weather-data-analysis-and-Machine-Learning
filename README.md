# 🌦 Weather Data Analysis with Python

## 📌 Project Overview
This project analyzes weather data to explore patterns and trends in temperature, humidity, wind, and precipitation.  
The dataset contains hourly/daily weather information with columns such as:

- **Formatted Date**
- **Temperature (C)**
- **Apparent Temperature (C)**
- **Humidity**
- **Wind Speed (km/h)**
- **Wind Bearing (degrees)**
- **Visibility (km)**
- **Loud Cover**
- **Pressure (millibars)**
- **Precip Type**
- **Daily Summary**

The goal is to:
1. Clean and preprocess the dataset.
2. Perform **Exploratory Data Analysis (EDA)**.
3. Visualize important weather patterns.
4. Build machine learning models to **predict temperature** and **classify precipitation type**.

---

## ⚙️ Technologies Used
- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

---

## 🧹 Data Preprocessing
- Handling missing values:
  ```python
  df['Precip Type'].fillna("None", inplace=True)
