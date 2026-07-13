# Air Quality Index (AQI) Prediction Model & Dashboard

Machine learning model to forecast AQI trends from environmental data, visualized in an interactive Power BI dashboard.

🏆 1st Prize — Data Vision Hackathon, Avishkar 2025 Tech Fest

## Overview

This project predicts Air Quality Index (AQI) using historical pollutant data (PM2.5, PM10, NO2, SO2, CO, O3, etc.) from Indian cities. It cleans the raw data, engineers time-series features, trains a RandomForest model, and forecasts AQI 30 days into the future. Results are visualized in a Power BI dashboard.

## Tech Stack

Python · pandas · NumPy · scikit-learn · Matplotlib · Power BI

## Approach

1. **Data Cleaning** — handled missing values and outliers using IQR clipping
2. **Feature Engineering** — created lag features, rolling averages, and trend/seasonality estimates
3. **Model** — RandomForestRegressor trained on engineered features
4. **Forecasting** — recursive 30-day AQI forecast
5. **Dashboard** — results visualized in Power BI for easy interpretation

## Results

| Metric | Value |
|---|---|
| Test RMSE | ~0.31 |
| Test MAE | ~0.43 |
| Forecast Horizon | 30 days |

## Dashboard Preview

![Dashboard Overview](images/dashboard_overview.png)

![Pollutant Trends](images/dashboard_pollutant_trends.jpg)

![KPI Summary](images/dashboard_kpi_summary.jpg)

## Demo Video


https://github.com/user-attachments/assets/60ec1d7e-9c36-475c-ae0d-96272e538d35



## Project Structure

```
AQI_Prediction_Model.ipynb
images/
├── dashboard_overview.png
├── dashboard_pollutant_trends.jpg
└── dashboard_kpi_summary.jpg
data/
├── city_day.csv
├── city_day_processed.csv
└── city_day_forecast.csv
```

## How to Run

pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook AQI_Prediction_Model.ipynb
