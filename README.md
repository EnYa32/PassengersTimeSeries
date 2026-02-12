---
title: PassengersTimeSeries
emoji: ✈️
colorFrom: red
colorTo: red
sdk: docker
app_port: 8501
tags:
- streamlit
pinned: false
short_description: Airline passengers forecasting using LSTM.
license: mit
---

# ✈️ Airline Passengers Forecast (LSTM)

This project predicts monthly airline passenger numbers using an LSTM (Long Short-Term Memory) neural network.

## Dataset
- Monthly airline passengers (1949–1960)
- Columns: `Month`, `Passengers`

## Approach
1. Chronological split:
   - Train: up to 1958
   - Test: 1959–1960
2. Scaling:
   - MinMaxScaler fitted on train data only (to avoid leakage)
3. Sliding window:
   - Lookback = 12 months
4. Model:
   - LSTM + Dense output (regression)

## Evaluation Metrics
Regression metrics were used (accuracy is not suitable for continuous forecasting):
- RMSE
- MAE
- MAPE

## Files
- `app.py` → Streamlit app
- `lstm_airline_model.keras` → trained LSTM model
- `scaler.pkl` → fitted MinMaxScaler
- `metrics.json` (optional) → saved RMSE/MAE/MAPE
- `airline-passengers.csv` (optional) → local dataset copy for offline use

## How to run locally
```bash
pip install -r requirements.txt
streamlit run app.py