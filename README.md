# Time Series Forecasting with LSTM + Attention (Google Colab)

This project implements a complete end-to-end **Time Series Forecasting** pipeline using:

- SARIMA (Statistical Baseline)
- LSTM + Attention (Deep Learning Model)
- Preprocessing, Training, Evaluation
- Forecast Visualization + Attention Plots
- Auto-generated Metrics + Report

This is the same code executed and tested in **Google Colab**.

---

## 🚀 Features

### ✔ Data Pipeline
- Load or generate time series data  
- Scaling (MinMax)  
- Convert to supervised learning using windowing  

### ✔ Baseline Models
- **Persistence Model**
- **SARIMA Model** (statsmodels)

### ✔ Deep Learning Model
- LSTM network with attention  
- Teacher forcing  
- Best model weights saved as `.pth` file  

### ✔ Evaluation
All results stored in the **results/** folder:

- `metrics.csv` — RMSE / MAE for all models  
- `forecast_example_0.png`  
- `forecast_example_1.png`  
- `forecast_example_2.png`  
- `attention_example_0.png`  
- `best_model.pth`  
- `report.md`  

### ✔ Auto Generated Report
Code automatically generates a project summary report inside `results/report.md`.

---

## 📁 Folder Structure

