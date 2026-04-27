# Household Energy Consumption & Smart Home Impact Analysis

## Project Overview

This project analyses household energy consumption using smart meter data, weather data, and household demographic information. Machine learning models are applied to predict energy usage and evaluate the financial and environmental impact of smart home technologies.

The study also simulates energy reduction scenarios to estimate cost savings, CO₂ emissions reduction, and payback period for smart home investments.

---

## Objectives

- Analyse household energy consumption patterns
- Identify seasonal and behavioural trends
- Develop machine learning models for prediction
- Evaluate smart home financial feasibility
- Estimate environmental impact of energy reduction

---

## Dataset

The project uses:

- Smart meter energy consumption data
- Household demographic data
- Weather data (temperature, humidity, wind, pressure)

---

## Data Processing

- Data cleaning and handling missing values
- Merging datasets using household ID and date
- Feature engineering:
  - Lag features (lag_1, lag_7)
  - Rolling mean (7-day average)
  - Seasonal variables
  - Weather-based features
  - Heating and cooling degree indicators

---

## Machine Learning Models

The following regression models were used:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- Extra Trees Regressor

---

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

The Extra Trees model achieved the best overall performance.

---

## Key Findings

- Energy consumption is highest in winter and lowest in summer
- Behavioural patterns (lagged usage) are strong predictors
- Weather has lower impact compared to historical usage
- Significant variation exists between households
- Smart home systems improve efficiency and reduce cost

---

## Smart Home Scenario Analysis

Energy savings were simulated for:

- 10% reduction
- 15% reduction
- 20% reduction

Outputs include:

- Annual financial savings
- CO₂ emissions reduction
- Payback period for investment

Higher savings lead to faster return on investment.

---

## Visualisations

- Monthly energy consumption trends
- Seasonal energy usage comparison
- Actual vs predicted energy values
- Feature importance ranking
- Financial and CO₂ savings comparison
- Payback period analysis

---

## Technologies Used

- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

---

## Future Work

- Include occupancy and appliance-level data
- Use deep learning models (LSTM)
- Improve tariff-based modelling
- Deploy as an interactive dashboard

---

## Author

Raja Rajeshwari Pitchaimani  
B01000851
University of Ulster
