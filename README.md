# ⚡️ Energy Forecasting Project

**A production-style time series forecasting pipeline — from clean temporal splits to actionable business insights.**

This project simulates a real-world forecasting workflow used by data teams to ensure reproducibility, temporal integrity, and decision-ready analytics.

---

## 🚀 Overview

The notebook performs:
- ✅ **Data Schema & Temporal Validation**
- ✅ **Time-Based Train/Test Split (No Leakage)**
- ✅ **Baseline Models (Naive, Seasonal, XGBoost/Prophet)**
- ✅ **Forecast Evaluation (MAE, RMSE, MAPE)**
- ✅ **Business Translation & Next-Step Recommendations**

---

## 📈 Results Summary

| Model | RMSE | MAPE | Δ RMSE vs Prophet |
|:--|--:|--:|--:|
| Prophet (single split) | 19.262 | 28.69% | — |
| XGBoost (single split) | **2.217** | **2.76%** | ↓ 88.5% |
| Prophet (cross split mean ± std) | 12.174 ± 4.452 | 18.1% ± 6.8% | |
| XGBoost (cross split mean ± std) | 2.500 ± 0.592 | 3.2% ± 1.0% | |

✅ *Switching from Prophet → XGBoost reduced RMSE by 88.5%,  
improving short-term forecast stability and lowering potential procurement cost volatility.*


---

## 💡 Tech Stack
`Python`, `Pandas`, `NumPy`, `Matplotlib`, `Scikit-learn`, `Prophet`, `XGBoost`

---

📍 **Author:** Siyu Chen  
📅 *October 2025 — personal project*  
🏷️ *#DataScience #Forecasting #TimeSeries #MachineLearning #EnergyAnalytics #PortfolioProject*
