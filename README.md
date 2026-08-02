# ⚡ Hourly Energy Price Forecasting

**An end-to-end, leakage-aware forecasting workflow for rolling one-hour-ahead electricity-price prediction.**

This project builds and evaluates an hourly energy-price forecasting pipeline using chronological data splits, strictly past-based features, validation-driven model selection, holdout testing, error analysis, and TreeSHAP explainability.

---

## 📌 Project Overview

The objective is to predict the electricity price for the next hour using information available before the prediction timestamp.

The workflow covers:

- Data schema and datetime validation
- Local-time normalization using `Europe/Madrid`
- Chronological train-validation-test splitting
- Strictly past-based lag and rolling features
- Validation-based XGBoost hyperparameter selection
- Rolling naive baselines for fair comparison
- Evaluation on an untouched chronological holdout
- Development-period stability diagnostics
- Error analysis by hour, weekend, and peak period
- TreeSHAP feature-attribution analysis
- Reproducible metrics and forecast artifacts

---

## 🎯 Forecasting Contract

The primary task is:

> **Rolling one-hour-ahead forecasting**

At each prediction timestamp, previously observed prices are available, including observations from earlier hours in the holdout period.

All target-derived features use strictly earlier values:

- `lag_1`
- `lag_24`
- `roll_mean_24`
- `roll_mean_168`

Rolling features are shifted before aggregation to prevent target leakage.

Prophet is retained as a long-horizon reference model, but it is not treated as a directly comparable rolling benchmark because it forecasts the complete holdout period without receiving updated price observations.

---

## 📊 Dataset

The dataset contains **35,064 hourly observations** covering:

```text
2015-01-01 00:00 → 2018-12-31 23:00
```

Timestamps are parsed safely and converted to the electricity market's local timezone:

```text
Europe/Madrid
```

### Chronological Split

| Dataset | Period | Rows |
|:--|:--|--:|
| Train | 2015-01-01 → 2017-05-26 | 21,038 |
| Validation | 2017-05-26 → 2018-03-14 | 7,013 |
| Test | 2018-03-14 → 2018-12-31 | 7,013 |

The validation set is used for hyperparameter selection. The test set remains untouched until final evaluation.

After generating features that require 168 hours of historical context, the supervised training set contains 20,870 rows.

---

## 🧠 Feature Engineering

The final model uses nine features:

### Calendar Features

- Hour of day
- Day of week
- Month
- Weekend indicator
- Peak-period indicator

### Historical Price Features

- Previous-hour price: `lag_1`
- Same-hour previous-day price: `lag_24`
- Previous 24-hour rolling mean
- Previous 168-hour rolling mean

All calendar features are generated using Madrid local time.

---

## ⚙️ Model Development

### XGBoost

XGBoost hyperparameters are selected using the validation period only.

The search evaluates **108 parameter combinations** across:

- Number of estimators
- Maximum tree depth
- Learning rate
- Row subsampling
- Feature subsampling

After parameter selection, the final model is refitted on the combined train and validation periods and evaluated once on the untouched test period.

### Rolling Baselines

Two directly comparable naive baselines are evaluated under the same rolling one-hour-ahead information contract:

- **Naive lag-1:** use the previous hour's observed price
- **Naive lag-24:** use the price from the same hour one day earlier

---

## 📈 Final Holdout Results

### Rolling One-Hour-Ahead Benchmarks

| Model | RMSE | MAPE |
|:--|--:|--:|
| **XGBoost** | **2.300** | **2.85%** |
| Naive lag-1 | 3.066 | 3.47% |
| Naive lag-24 | 6.993 | 8.86% |

XGBoost reduced RMSE by **25.0%** compared with the strongest directly comparable rolling baseline, Naive lag-1.

### Long-Horizon Reference

| Model | RMSE | MAPE |
|:--|--:|--:|
| Prophet | 18.138 | 26.89% |

Prophet is reported separately because it predicts the full holdout horizon without receiving updated observations. Its result is therefore not used to calculate the primary model-improvement percentage.

---

## 🔁 Development Stability

The selected XGBoost configuration was also assessed across four expanding time-series folds within the development period.

| Metric | Mean ± Standard Deviation |
|:--|--:|
| RMSE | 3.072 ± 0.955 |
| MAPE | 4.63% ± 2.49% |

These folds are supporting stability diagnostics. The untouched holdout metrics remain the final reported performance estimate.

---

## 🔍 Explainability

XGBoost's native TreeSHAP implementation is used to calculate global feature contributions.

The five most influential features are:

1. Previous-hour price (`lag_1`)
2. Hour of day
3. Previous-day price (`lag_24`)
4. Day of week
5. Month

The results indicate that immediate price persistence is the strongest signal, while daily and calendar patterns provide additional predictive value.

---

## 🧪 Error Analysis

Holdout errors are segmented by hour, weekend status, and peak-period status.

Key observations:

- The largest hourly errors occur around **21:00–23:00**
- Weekend observations have higher MAE than weekday observations
- Off-peak periods have higher MAE than peak periods

These slices identify periods in which additional market, weather, demand, or generation features could provide the greatest value.

---

## 📉 Forecast Visualization

![XGBoost forecast on the untouched test period](reports/forecast_xgb_test.png)

---

## 💡 Business Interpretation

More accurate short-horizon forecasts could support:

- Electricity-price monitoring
- Procurement planning
- Exposure and volatility assessment
- Identification of higher-risk operating periods

The reported improvement represents model performance on historical data. It is not evidence of realized financial savings.

---

## 🗂️ Project Structure

```text
Hourly-Energy-Price-Forecasting/
│
├── data/
│   └── raw/
│       └── energy_dataset.csv
│
├── notebooks/
│   └── 01_energy_forecast.ipynb
│
├── reports/
│   ├── energy_metrics.json
│   └── forecast_xgb_test.png
│
├── .gitignore
└── README.md
```

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Prophet
- TreeSHAP
- Jupyter Notebook

---

## ▶️ Running the Project

Create and activate a Python environment:

```bash
conda create -n energy python=3.10 pip ipykernel -y
conda activate energy
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn xgboost prophet shap jupyter
```

Open the notebook:

```bash
jupyter notebook notebooks/01_energy_forecast.ipynb
```

Run all cells in order to reproduce the model selection, holdout evaluation, error analysis, explainability output, and saved artifacts.

---

## 👤 Author

**Siyu Chen**

Project period: **September 2024 – January 2025**

---

`Python` · `Time Series` · `XGBoost` · `Prophet` · `TreeSHAP` · `Energy Analytics`