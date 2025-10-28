# Data-Driven Forecasting for Ireland’s Nursing & Midwifery Workforce

*MSc Dissertation — Trinity College Dublin*  
**Author:** Abhishikt Edward Peters · **Supervisor:** Dr. Bahman Honari · **Date:** Aug 2025

This repository contains the **code, datasets, and report** for my dissertation:  
**“Data-Driven Forecasting for Ireland’s Nursing & Midwifery Workforce: A Comparative Time Series Study.”**

The project builds a **reproducible, policy-ready pipeline** using monthly HSE “Health Sector Employment” reports (Feb-2018 → Jul-2025).  
We evaluate **ARIMA/SARIMA, Holt–Winters (ETS), Prophet/NeuralProphet, XGBoost, LSTM**, and a **stacked ensemble** on a strict 12-month chronological holdout.

> **Highlights**
> - Prophet delivered the most consistent single-model accuracy on the aggregate series (RMSE ≈ 289; MAPE ≈ 0.56%).  
> - Holt–Winters often edged Prophet for stable seasonal subgroups (Managers, Specialists & AN/MP, Public Health Nurses).  
> - Forecasts produced for **24** and **60** months with clear uncertainty guidance.

